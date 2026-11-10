# CKS 실습 문제 이론 정리

## 목차

1. [kube-apiserver 장애 트러블슈팅](#1-kube-apiserver-장애-트러블슈팅)
2. [NodeRestriction Admission Controller](#2-noderestriction-admission-controller)
3. [Secret 생성과 사용](#3-secret-생성과-사용)
4. [Secret 암호화 (EncryptionConfiguration)](#4-secret-암호화-encryptionconfiguration)
5. [gVisor와 RuntimeClass](#5-gvisor와-runtimeclass)
6. [privileged 컨테이너](#6-privileged-컨테이너)
7. [allowPrivilegeEscalation](#7-allowprivilegeescalation)
8. [Dockerfile 보안 (USER, 시크릿, 캐시, 버전)](#8-dockerfile-보안)
9. [수동 정적 분석 (매니페스트, Dockerfile)](#9-수동-정적-분석)
10. [Trivy 이미지 스캔](#10-trivy-이미지-스캔)
11. [ImagePolicyWebhook](#11-imagepolicywebhook)
12. [이미지 다이제스트](#12-이미지-다이제스트)
13. [strace와 syscall](#13-strace와-syscall)
14. [Falco 규칙 수정](#14-falco-규칙-수정)
15. [readOnlyRootFilesystem과 emptyDir](#15-readonlyrootfilesystem과-emptydir)
16. [Audit Logging](#16-audit-logging)
17. [AppArmor](#17-apparmor)
18. [불필요한 프로세스, 패키지, 서비스 정리](#18-불필요한-프로세스-패키지-서비스-정리)
19. [공통 팁과 자주 하는 실수](#19-공통-팁과-자주-하는-실수)

---

## 1. kube-apiserver 장애 트러블슈팅

### 문제 유형

- apiserver 매니페스트에 존재하지 않는 플래그(`--this-is-very-wrong`) 추가
- 유효한 플래그에 잘못된 값(`--etcd-servers=this-is-very-wrong`)
- 잘못된 YAML 문법
- 3곳이 잘못 설정되어 apiserver가 안 뜸

### 이론: apiserver는 static pod임

- `/etc/kubernetes/manifests/kube-apiserver.yaml`을 kubelet이 감시함
- 파일 수정 시 kubelet이 자동으로 컨테이너를 재생성함
- apiserver가 죽으면 `kubectl`도 먹통이 되므로 노드에서 직접 확인해야 함
- 매니페스트 밖의 파일(예: 암호화 설정, admission 설정)을 고쳐도 kubelet은 감지 못함 → 수동 재기동 필요

### 오설정 종류별 증상과 로그 위치

| 오설정                    | 컨테이너 생성                       | 볼 곳                                  |
| ------------------------- | ----------------------------------- | -------------------------------------- |
| 존재하지 않는 플래그      | 생성 후 즉시 Exited                 | `crictl logs`                          |
| 유효한 플래그에 잘못된 값 | 생성 후 기동 실패, CrashLoopBackOff | `crictl logs`                          |
| 잘못된 YAML 문법          | 아예 생성 안 됨                     | `journalctl -u kubelet`                |
| 볼륨 마운트/경로 오류     | ContainerCreating 또는 기동 실패    | `journalctl -u kubelet`, `crictl logs` |

로그 위치 판단 순서:

1. `kubectl logs` : apiserver가 살아 있을 때만 가능
2. `crictl ps -a` / `crictl logs <ID>` : 컨테이너가 한 번이라도 생성됐을 때
3. `journalctl -u kubelet` : 컨테이너 생성 전 단계(YAML 파싱 등)
4. `/var/log/pods`, `/var/log/containers` : 파일로 직접 확인 (문제에서 `/var` 사용 금지면 제외)

### 풀이 절차

```bash
# 백업은 manifests 디렉토리 밖에
cp /etc/kubernetes/manifests/kube-apiserver.yaml /root/kube-apiserver.yaml.bak

# 가장 최근 apiserver 컨테이너 로그
crictl ps -a --name kube-apiserver
crictl logs $(crictl ps -a --name kube-apiserver -q | head -n 1) 2>&1 | tail -n 20

# 컨테이너가 없을 때
journalctl -u kubelet --no-pager | grep -iE "manifest|yaml|kube-apiserver" | tail -n 20

# 복구 후 확인
watch crictl ps | grep kube-apiserver
kubectl get nodes
```

### 알아둘 점

- `crictl logs`는 컨테이너 ID가 필수임 (`ID cannot be empty` 에러)
- 가장 최근(맨 위, ATTEMPT 큰) 컨테이너 로그를 봐야 이미 고친 오류가 또 보이지 않음
- 로그의 `W`는 Warning, `E`는 Error, `I`는 Info. `I` 줄은 정상 진행 로그임
- `mirror pod ... connection refused`는 apiserver가 죽어서 생긴 결과이지 원인이 아님
- CrashLoopBackOff의 back-off(최대 5분) 때문에 고쳐도 늦게 뜰 수 있음 → 매니페스트를 `/root`로 옮겼다가 20초 뒤 되돌리면 즉시 재생성됨
- 3곳 오류는 하나 고칠 때마다 로그를 다시 확인하는 루프로 찾음

---

## 2. NodeRestriction Admission Controller

### 문제

`node01`의 kubelet이 `node-restriction.kubernetes.io/*` 레이블을 설정하지 못하게 NodeRestriction을 활성화하고 검증함.

### 이론

- kubelet은 apiserver에 직접 요청을 보냄 (Node 상태, Pod 상태 갱신 등)
- 노드는 워크로드가 도는 곳이라 침해 가능성이 높고, kubelet 인증서가 탈취될 수 있음
- NodeRestriction이 없으면 탈취한 인증서로 다른 노드/다른 노드의 Pod까지 수정 가능 → 피해가 클러스터 전체로 확산

NodeRestriction이 막는 것:

| 동작                                           | 결과 |
| ---------------------------------------------- | ---- |
| kubelet이 자기 Node 오브젝트 일반 필드 수정    | 허용 |
| 다른 노드의 Node 오브젝트 수정                 | 차단 |
| `node-restriction.kubernetes.io/*` 레이블 설정 | 차단 |
| `node-role.kubernetes.io/*` 레이블 설정        | 차단 |
| 다른 노드의 Pod 수정/삭제                      | 차단 |

### 왜 자기 노드여도 제한 접두사는 못 붙이나

- 이 접두사는 관리자가 "이 노드는 신뢰할 수 있다"고 보증하는 스케줄링 격리용 레이블임
- 침해된 kubelet이 스스로 "나는 안전한 노드"라고 레이블을 붙이면 민감한 Pod가 침해된 노드로 스케줄링됨

### Node authorizer와의 관계

| 구성 요소       | 단계      | 역할                                          |
| --------------- | --------- | --------------------------------------------- |
| Node authorizer | 인가      | kubelet이 접근 가능한 리소스 종류 제한        |
| NodeRestriction | Admission | kubelet의 수정 내용이 자기 노드 범위인지 검사 |

둘 다 설정해야 함:

```
--authorization-mode=Node,RBAC
--enable-admission-plugins=NodeRestriction
```

### 풀이

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
# --enable-admission-plugins=NodeRestriction   (기존 값이 있으면 쉼표로 이어 붙임)
```

### 검증 (kubelet 신분으로 시도)

```bash
ssh node01
export KUBECONFIG=/etc/kubernetes/kubelet.conf
kubectl label node node01 node-restriction.kubernetes.io/two=123   # 차단되어야 함
kubectl label node controlplane killercoda/two=123                 # 다른 노드 → 차단
kubectl label node node01 test/two=123                             # 일반 레이블, 자기 노드 → 성공
```

- `kubelet.conf`의 인증서 CN이 `system:node:node01`이라 kubelet 신분으로 요청됨
- 3가지 케이스는 "필요한 것만 정확히 막는다"는 걸 보여주는 대조 실험임

---

## 3. Secret 생성과 사용

### 문제 유형

- literal로 Secret 생성, 파일로 Secret 생성
- Secret을 환경 변수, 볼륨으로 Pod에 전달
- 네임스페이스의 Opaque Secret 값을 디코딩하여 파일에 저장
- ServiceAccount를 쓰는 Pod에 Secret 연결

### 이론

- Secret의 `data`는 암호화가 아니라 base64 인코딩임. 누구나 디코딩 가능
- 보호는 RBAC 접근 제한, etcd 암호화(4번 항목), 볼륨 마운트 사용으로 함
- Pod와 Secret은 같은 네임스페이스에 있어야 함

### 생성 방법

```bash
# literal
kubectl create secret generic holy --from-literal=creditcard=1111222233334444

# 파일 내용을 값으로 (키 이름은 파일명)
kubectl create secret generic sec-a2 --from-file=/etc/hosts

data:
  hosts: MTI3LjAuMC4xIGxvY2FsaG9zdAo...     # 파일 내용이 base64로 인코딩됨

# 파일이 Secret 매니페스트(kind: Secret)인 경우
kubectl create -f /opt/ks/secret-diver.yaml
```

파일 처리 시 주의:

- `--from-file`로 매니페스트 파일을 넣으면 매니페스트 전체가 값이 되고 키는 파일명(`secret-diver.yaml`)이 됨
- 파일이 `kind: Secret` 매니페스트면 `create -f`로 만들어야 매니페스트 안의 키(`hosts`)가 생김
- 항상 `cat`으로 파일 내용을 먼저 확인함

### 환경 변수로 전달 (env 3가지 이름)

```yaml
env:
  - name: HOLY # ① Pod 안에서 쓸 환경 변수 이름 (내가 정함, 대소문자 구분)
    valueFrom:
      secretKeyRef:
        name: holy # ② Secret 오브젝트 이름
        key: creditcard # ③ Secret 안의 키 이름
```

- ②③이 틀리면 Pod가 `CreateContainerConfigError`
- `envFrom`은 키 이름이 그대로 변수명이 되므로 변수명을 지정하는 문제에는 부적합함

### 볼륨으로 마운트

```yaml
volumeMounts:
  - name: diver
    mountPath: /etc/diver # 디렉토리. 키 이름이 파일명이 됨
    readOnly: true
volumes:
  - name: diver
    secret:
      secretName: diver
```

- `mountPath: /etc/diver/hosts`로 쓰면 `hosts`가 디렉토리가 되어 경로가 어긋남
- 키 이름이 요구하는 파일명과 다르면 `items`로 매핑:

```yaml
secret:
  secretName: diver
  items:
    - key: <실제 키>
      path: hosts
```

### 테스트

```bash
kubectl exec pod1 -- env | grep HOLY
kubectl exec pod1 -- cat /etc/diver/hosts
```

Pod의 env/volume은 수정이 안 되므로 고치려면 삭제 후 재생성함.

### 네임스페이스의 Opaque Secret 값을 파일로 저장

```bash
kubectl get secret -n one --field-selector type=Opaque -o json \
  | jq -r '.items[].data | to_entries[] | .value' \
  | while read v; do echo "$v" | base64 -d; echo; done > /opt/ks/one
```

- 타입 필터: `Opaque`만 대상 (service-account-token, tls 등 제외)
- `base64 -d` 결과 끝에 개행이 없어서 `echo`로 줄바꿈을 넣어야 값마다 한 줄이 됨
- jq가 없으면 `kubectl get secret <이름> -n one -o jsonpath='{.data.<키>}' | base64 -d`
- 키 이름에 `.`이 있으면 jsonpath에서 `\.`로 이스케이프

### ServiceAccount를 쓰는 Pod

```bash
kubectl create ns ns-secure
kubectl create sa secret-manager -n ns-secure
kubectl create secret generic sec-a1 -n ns-secure --from-literal=k=v
kubectl create secret generic sec-a2 -n ns-secure --from-file=/etc/hosts
```

Pod는 `serviceAccountName: secret-manager`, env는 `SEC_A1`, 볼륨 `/etc/sec-a2`는 `readOnly: true`.

### echo와 echo -n 차이 (base64 인코딩 시)

```bash
echo "abc" | base64       # abc\n 이 인코딩됨 (개행 포함)
echo -n "abc" | base64    # abc 만 인코딩됨
```

Secret 값에 개행이 섞이면 비밀번호 비교가 실패함. 인코딩할 때는 `-n`을 쓰거나 kubectl이 인코딩하게 함.

---

## 4. Secret 암호화 (EncryptionConfiguration)

### 문제

`/etc/kubernetes/etcd/ec.yaml`에 EncryptionConfiguration을 만들고 apiserver에 적용. `aesgcm`(키 `this-is-very-sec`)으로 새 Secret 암호화, `identity`로 기존 평문 읽기. 이후 네임스페이스별 기존 Secret 재암호화.

### 이론

- 기본적으로 etcd에는 Secret이 평문(base64)으로 저장됨 → etcd 파일/백업 탈취 시 노출
- EncryptionConfiguration으로 apiserver가 etcd에 쓰기 전에 암호화함
- providers 순서가 핵심:

| 동작 | 사용 provider          |
| ---- | ---------------------- |
| 쓰기 | 리스트의 첫 번째       |
| 읽기 | 위에서부터 차례로 시도 |

- `identity`가 첫 번째면 암호화가 꺼진 것과 같음. 공식 문서 예시 중 `identity` 먼저 나오는 예는 "암호화 안 되는 설정"임
- aesgcm 키는 base64로 인코딩하며 디코딩 후 16/24/32바이트여야 함 (`this-is-very-sec`은 16바이트)
- 여러 키: 쓰기는 첫 키, 읽기는 모든 키 시도 → 키 교체 시 새 키를 맨 앞에 추가 → 전체 재암호화 → 옛 키 삭제

### 설정 파일

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aesgcm:
          keys:
            - name: key1
              secret: dGhpcy1pcy12ZXJ5LXNlYw== # echo -n "this-is-very-sec" | base64
      - identity: {}
```

### apiserver 적용: 플래그 + 마운트 둘 다 필요

```yaml
- --encryption-provider-config=/etc/kubernetes/etcd/ec.yaml
...
volumeMounts:
  - name: etcd-enc
    mountPath: /etc/kubernetes/etcd
    readOnly: true
volumes:
  - name: etcd-enc
    hostPath:
      path: /etc/kubernetes/etcd
      type: DirectoryOrCreate
```

마운트 없이 플래그만 넣으면 apiserver가 파일을 못 찾아 죽음.

### 설정 파일 수정 후 재시작 필요

- apiserver는 시작 시 한 번만 설정 파일을 읽음
- `ec.yaml`은 manifests 밖의 파일이라 kubelet이 변경을 감지하지 못함 → 수동 재기동

```bash
mv /etc/kubernetes/manifests/kube-apiserver.yaml /root/
sleep 20
mv /root/kube-apiserver.yaml /etc/kubernetes/manifests/
```

### 기존 Secret 재암호화

설정은 새로 쓰는 데이터에만 적용되므로 기존 Secret은 다시 써야 함.

```bash
for ns in one two three; do
  kubectl get secrets -n $ns -o json | kubectl replace -f -
done
```

재시작 전에 replace하면 평문 그대로임.

### 검증

```bash
ETCDCTL_API=3 etcdctl \
  --cert /etc/kubernetes/pki/apiserver-etcd-client.crt \
  --key /etc/kubernetes/pki/apiserver-etcd-client.key \
  --cacert /etc/kubernetes/pki/etcd/ca.crt \
  get /registry/secrets/one/s1 | hexdump -C | head
```

- 암호화됨: `k8s:enc:aesgcm:v1:key1:` 접두사 + 알아볼 수 없는 바이너리
- 평문: `Secret`, `data`, `Opaque` 같은 필드명이 읽힘
- 터미널에서 그냥 출력하면 글자가 깨져 접두사 일부(`enc:aesg`, `key1:`)만 보일 수 있음

---

## 5. gVisor와 RuntimeClass

### 문제

node01에 gVisor 설치 스크립트 실행 → RuntimeClass 생성 → `nginx:1.21.5-alpine` Pod `sec`을 gVisor로 실행 → `dmesg`로 검증.

### 이론

- 일반 컨테이너(runc)는 호스트 커널을 공유함. namespace/cgroup은 "보이지 않게" 할 뿐 커널은 하나
- 커널 취약점이 있으면 컨테이너 탈출 → 호스트 장악 가능
- gVisor는 유저스페이스 커널(Sentry)이 앱의 syscall을 가로채 대신 처리하고, 호스트 커널에는 최소한만 전달
  - 일반: 앱 → syscall → 호스트 커널
  - gVisor: 앱 → syscall → gVisor → (최소한만) → 호스트 커널
- 탈출 경로가 한 단계 늘어남. 대신 syscall이 많은 워크로드는 성능 저하
- 신뢰할 수 없는 코드, 멀티테넌시에 선택적으로 적용 (격리 강도와 성능의 트레이드오프)

### 호출 체인

```
Pod (runtimeClassName: gvisor)
  → RuntimeClass (handler: runsc)       ← handler 문자열이 그대로 containerd에 전달됨
  → containerd (config.toml의 runtimes.runsc)
  → runsc (gVisor 바이너리)
```

- RuntimeClass의 `name`은 자유, `handler`는 containerd에 등록된 이름과 정확히 일치해야 함
- handler가 항상 `runsc`인 건 아님. 관례일 뿐이고 `config.toml`의 `runtimes.<이름>`이 기준
- 그 이름이 실제 gVisor인지는 `runtime_type = "io.containerd.runsc.v1"`이 결정함

### 풀이

```bash
# node01에서 handler 이름 확인
grep -A2 "runtimes\." /etc/containerd/config.toml
```

```yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sec
spec:
  runtimeClassName: gvisor
  containers:
    - name: sec
      image: nginx:1.21.5-alpine
```

### 검증

```bash
kubectl get pod sec -o wide          # Running, NODE=node01
kubectl exec sec -- dmesg            # "Starting gVisor..." 같은 가짜 부팅 메시지
```

일반 runc 컨테이너라면 호스트 커널 로그가 나오거나 권한 에러가 남.

### 막혔을 때

| 증상                       | 원인                                        |
| -------------------------- | ------------------------------------------- |
| ContainerCreating에서 멈춤 | handler 이름 불일치, 해당 노드에 runsc 없음 |
| RuntimeClass not found     | RuntimeClass 미생성                         |
| dmesg가 실제 커널 로그     | `runtimeClassName` 누락                     |

gVisor가 일부 노드에만 있으면 RuntimeClass에 `scheduling.nodeSelector`를 넣어 해당 노드로 보낼 수 있음.

### 관련 개념

- OCI: 이미지/런타임 표준 규격. 도구 간 호환성 확보
- CRI: kubelet과 런타임의 표준 인터페이스
- 계층: kubelet → CRI → containerd(고수준) → runc/runsc(저수준)
- kubelet과 containerd의 cgroup driver는 일치해야 함 (`SystemdCgroup = true` ↔ `cgroupDriver: systemd`)

---

## 6. privileged 컨테이너

### 문제

- `nginx:alpine` Pod `prime`을 privileged로 실행하고 iptables 설치 후 `iptables -L` 테스트
- StatefulSet yaml에서 privileged 적용이 안 되는 오류 수정

### 이론

`privileged: true`는 컨테이너 격리를 사실상 해제함.

| 항목             | 일반 컨테이너      | privileged                                 |
| ---------------- | ------------------ | ------------------------------------------ |
| capability       | 기본 세트(약 14개) | 전부 (NET_ADMIN, SYS_ADMIN, SYS_MODULE 등) |
| 호스트 디바이스  | 제한               | 접근 가능                                  |
| seccomp/AppArmor | 적용               | 사실상 무력화                              |
| 커널 모듈 로드   | 불가               | 가능                                       |

- 탈출 시 노드 전체 장악, 그 노드의 다른 Pod까지 위험
- 정당한 사용처는 CNI, CSI, 모니터링 에이전트 같은 시스템 컴포넌트뿐
- `iptables`는 `NET_ADMIN` capability가 필요하므로 privileged에서는 되고 일반 컨테이너에서는 `Permission denied`
- `iptables -L`만 필요하면 `capabilities.add: ["NET_ADMIN"]`만 줘도 되고 이게 최소 권한에 가까움
- ping은 `NET_RAW`가 필요 (기본 세트에 포함, `drop: ALL`하면 다시 add해야 함)

### Pod 풀이

```yaml
spec:
  containers:
    - name: prime
      image: nginx:alpine
      securityContext:
        privileged: true
```

```bash
kubectl exec prime -- apk add iptables    # alpine은 apk
kubectl exec prime -- iptables -L
```

### StatefulSet 오류: privileged 위치

에러:

```
strict decoding error: unknown field "spec.template.spec.securityContext.privileged"
```

- `privileged`는 Pod 레벨이 아니라 컨테이너 레벨(`containers[].securityContext`)에만 있음
- Pod 레벨 블록의 다른 필드(`runAsUser`, `fsGroup`)는 남기고 `privileged` 줄만 컨테이너로 옮김

| 필드                        | Pod 레벨 | 컨테이너 레벨 |
| --------------------------- | -------- | ------------- |
| runAsUser, runAsNonRoot     | O        | O             |
| fsGroup, supplementalGroups | O        | X             |
| privileged, capabilities    | X        | O             |
| allowPrivilegeEscalation    | X        | O             |
| readOnlyRootFilesystem      | X        | O             |

### 예방

- Pod Security Admission의 `baseline`/`restricted`가 privileged Pod를 거부함
- `hostPID`, `hostNetwork`, `hostIPC`, `hostPath`, docker.sock 마운트도 함께 점검 대상

---

## 7. allowPrivilegeEscalation

### 문제

Deployment `logger`가 계속 `NoNewPrivs`를 출력함. 권한 상승을 비활성화하고 로그에서 값 변경을 확인.

### 이론

- `allowPrivilegeEscalation: false`는 프로세스에 커널 `no_new_privs` 플래그를 켬
- setuid 바이너리 등으로 부모보다 높은 권한을 얻는 것을 차단

| 설정                   | `/proc/<pid>/status`의 NoNewPrivs |
| ---------------------- | --------------------------------- |
| true 또는 미설정(기본) | 0                                 |
| false                  | 1                                 |

- `privileged: true`이거나 `CAP_SYS_ADMIN`이 있으면 false로 써도 무시되고 true로 강제됨
  - 그래서 `allowPrivilegeEscalation: false`만 보고 안전하다고 판단하면 안 됨

### 풀이

```yaml
spec:
  template:
    spec:
      containers:
        - name: logger
          securityContext:
            allowPrivilegeEscalation: false # 컨테이너 레벨
```

```bash
kubectl rollout status deploy logger
kubectl logs deploy/logger --tail=3     # NoNewPrivs: 1
```

- Pod 템플릿이 바뀌면 새 Pod가 생기므로 새 Pod의 로그를 봐야 함
- `create`로 만든 리소스에 처음 `apply`하면 `missing last-applied-configuration` 경고가 나오지만 적용은 성공함 (`configured`)
- `kubectl apply`에는 `--save-config`가 없음 (그건 `create`의 옵션)

---

## 8. Dockerfile 보안

### 8-1. USER 지시어 (root 실행 문제)

#### 문제

`/opt/ks/Dockerfile`로 이미지 빌드, 컨테이너의 `sleep` 프로세스 사용자 확인, `appuser`로 실행하도록 수정 후 재빌드.

#### 이론

- `USER`가 없으면 컨테이너 프로세스는 root(UID 0)로 실행됨
- 컨테이너 탈출 시 호스트에서도 권한이 커질 수 있음
- Kubernetes의 `runAsNonRoot: true`는 이미지에 비root `USER`가 있어야 통과함

#### 풀이

```bash
cd /opt/ks
docker build -t base-image .
docker run -d --name c1 base-image
docker exec c1 ps aux            # USER 열 확인 (또는 docker top c1)
```

```dockerfile
FROM alpine:3.19
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
CMD ["sleep", "1d"]
```

- `USER`는 root 권한이 필요한 `RUN`(패키지 설치) 뒤, `CMD` 앞에 둠
- 같은 이름으로 재빌드하면 태그가 새 이미지로 이동 (옛 이미지는 `<none>`으로 남음)
- 기존 `c1`은 옛 이미지 기반이라 계속 root. 새 컨테이너 `c2`로 확인

### 8-2. 하드닝 문제 (버전, apt 캐시, 시크릿, bash exec 차단)

#### 원본

```dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get -y install curl
ENV URL https://google.com/this-will-fail?secret-token=
CMD ["sh", "-c", "curl --head $URL=2e064aad-3a90-4cde-ad86-16fad1f8943e"]
```

#### 수정본

```dockerfile
FROM ubuntu:20.04
RUN apt-get update && apt-get -y install curl
ENV URL https://google.com/this-will-fail?secret-token=
RUN rm /bin/bash
CMD ["sh", "-c", "curl --head $URL$TOKEN"]
```

| 요구사항         | 수정                               | 이유                                                                                        |
| ---------------- | ---------------------------------- | ------------------------------------------------------------------------------------------- |
| 베이스 버전 고정 | `ubuntu:20.04`                     | 태그 없으면 latest라 빌드마다 달라지고 재현성/취약점 관리가 안 됨                           |
| apt 캐시 문제    | `update && install`을 한 `RUN`으로 | `update`만 별도 레이어면 캐시되어 나중에 `install`을 추가해도 오래된 패키지 목록으로 설치됨 |
| 시크릿 제거      | CMD의 하드코딩 값을 `$TOKEN`으로   | 이미지 레이어와 `docker history`에 값이 남아 누구나 추출 가능                               |
| bash 차단        | `RUN rm /bin/bash`                 | exec 대상 실행 파일이 없어 `docker/podman/kubectl exec ... bash` 실패                       |

- 시크릿은 런타임에 주입: `docker run -e TOKEN=...`, Kubernetes는 `secretKeyRef`
- `sh`는 지우면 안 됨 (CMD가 `sh -c`를 사용)
- `$URL$TOKEN`은 `...token=값`, `$URL=$TOKEN`은 `...token==값`(`=` 중복). 원본 동작 그대로 유지하려면 후자, URL 문법상 올바른 건 전자. 404가 나는 가짜 API라 채점에는 영향이 적음
- 검증: `docker history <이미지> --no-trunc | grep <시크릿>` 결과가 없어야 함

### 8-3. 기타 Dockerfile 모범 사례

- 최소 베이스 이미지 (alpine, distroless)
- 멀티스테이지 빌드로 컴파일러/소스 제거
- 비root `USER`
- 불필요한 도구(curl, wget, nc, vim) 미설치
- `COPY`를 `ADD`보다 우선
- 시크릿을 이미지에 넣지 않음

---

## 9. 수동 정적 분석

### 문제

`/root/apps/app{1,2,3}-*` 파일 쌍을 보안 관점에서 분석하여 덜 안전한 파일을 `/root/insecure`로 이동.

### 이론: 정적 분석

- 실행하지 않고 파일 내용만으로 문제를 찾음 (shift-left: 배포 전에 걸러냄)
- 도구: kubesec, kube-score, Checkov, Conftest(OPA)
- 이 문제는 "manual"이라 직접 읽고 판단하는 능력을 봄

### 판단 순서

1. 결정적 위험: `privileged: true`, `hostPath`(특히 `/`, docker.sock), `hostNetwork/PID/IPC`, 평문 시크릿
2. 강화 설정: `runAsNonRoot`, `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem`, `seccompProfile`
3. 기타: `latest`/태그 없음, 멀티스테이지 여부, 비root `USER`

### 비교에서 제외할 것

- `livenessProbe`, `readinessProbe`, `replicas`, `ports`, 볼륨, 프로브의 `scheme: HTTPS`는 보안 설정이 아님
- 블록이 있다는 것과 보안 효과가 있다는 것은 다름
  - `capabilities.drop: []` 는 아무것도 안 뺌
  - `allowPrivilegeEscalation: true` 는 오히려 허용
- 두 파일에 공통인 약점은 상쇄되므로 차이가 나는 항목이 기준

### 이번 문제들의 판단 결과

| 쌍                 | 덜 안전한 쪽                                                         | 결정 이유                                                        |
| ------------------ | -------------------------------------------------------------------- | ---------------------------------------------------------------- |
| app1 (Pod)         | `readOnlyRootFilesystem` 없는 파일                                   | 다른 차이는 livenessProbe뿐 (보안 무관)                          |
| app2 (Deployment)  | `allowPrivilegeEscalation: true`, `drop: []`, root, 태그 없는 이미지 | 반대쪽은 `runAsNonRoot` + 비root UID + 버전 고정                 |
| app3 (StatefulSet) | `privileged: true` 파일                                              | 반대쪽은 `privileged: false` + `secretKeyRef`                    |
| app1 (Dockerfile)  | 단일 스테이지 파일                                                   | 최종 이미지에 컴파일러와 소스가 남음 (멀티스테이지는 바이너리만) |
| app2 (Dockerfile)  | `USER` 없고 `ubuntu`(latest), 더 오래된 alpine                       | 반대쪽은 비root `USER` + 버전 고정                               |
| app3 (Dockerfile)  | 토큰을 파일(`/tmp/token`)로 쓰고 다른 `RUN`에서 `rm`                 | 삭제는 새 레이어에서 가릴 뿐이라 이전 레이어에 남아 추출 가능    |

### Dockerfile 레이어와 시크릿

- 레이어는 누적됨. 이후 레이어의 `rm`은 파일을 "가릴" 뿐 이전 레이어에서 지우지 않음
- 같은 `RUN` 안에서 생성과 삭제를 `&&`로 묶으면 레이어에 남지 않음
- 올바른 방법: BuildKit 시크릿 마운트(`RUN --mount=type=secret`) 또는 런타임 환경 변수 주입

### 이동

```bash
mkdir -p /root/insecure
mv /root/apps/<덜 안전한 파일> /root/insecure/
```

---

## 10. Trivy 이미지 스캔

### 문제

Namespace `applications`, `infra`의 이미지를 trivy로 스캔하여 `CVE-2021-28831`, `CVE-2016-9841`을 가진 Deployment를 replicas 0으로 스케일 다운.

### 이론

- 취약점(Vulnerability) → 익스플로잇(Exploit) → 페이로드(Payload) 순서로 공격이 진행됨
- 이미지 스캔은 취약점 단계를 사전에 찾아냄 (CVE: 공통 식별 번호, CVSS: 0~10 심각도)
- 스캔은 탐지, 스케일 다운/차단은 정책(대응)임. 둘을 분리해서 이해함
- 취약점은 베이스 이미지와 라이브러리에서 오는 경우가 많음 (`CVE-2016-9841`은 zlib 관련)

### 풀이

```bash
kubectl get deploy -n applications -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image

trivy image <이미지> | grep -E "CVE-2021-28831|CVE-2016-9841"

kubectl scale deploy <이름> -n <ns> --replicas=0
```

- 두 CVE 중 하나만 있어도 대상 (or 조건)
- 컨테이너가 여러 개면 모두 확인, initContainers도 확인
- `--severity`로 거르면 해당 CVE가 빠질 수 있으니 grep으로만 거름

### 유용한 trivy 옵션

```bash
trivy image --severity CRITICAL,HIGH nginx:1.25
trivy image --severity CRITICAL --exit-code 1 nginx:1.25    # CI/CD 게이트
trivy fs ./dir
```

---

## 11. ImagePolicyWebhook

### 문제

반쯤 완성된 ImagePolicyWebhook 설정을 완성. kubeconfig 경로 수정, `allowTTL: 100`, 외부 서비스 불가 시 Pod 생성 차단, `kubeconf`의 서버를 `https://localhost:1234`로, apiserver에 플러그인 등록.

### 이론

- Pod 생성 시 이미지를 외부 웹훅 서버에 보내 허용/거부를 판단하게 하는 Admission Controller
- 공급망 보안: 승인된 레지스트리, 스캔 통과, 서명된 이미지만 허용하는 용도

### 구성 파일과 역할

```
kubectl run → apiserver
  ① --enable-admission-plugins=...,ImagePolicyWebhook   플러그인 켜기
  ② --admission-control-config-file=.../admission_config.json   설정 위치
       → admission_config.json   (③ 동작 규칙)
            → kubeconf           (④ 웹훅 서버 주소와 인증 정보)
                 ├ external-cert.pem            서버를 검증할 CA
                 ├ apiserver-client-cert.pem    apiserver의 클라이언트 인증서
                 └ apiserver-client-key.pem     그 개인키
  → https://localhost:1234 (외부 이미지 검사 서비스)
```

- mTLS 구조: apiserver는 클라이언트 인증서를 제시하고 서버 인증서는 `external-cert.pem`으로 검증
- `external-key.pem`은 웹훅 서버 측 키라 apiserver 설정에서 참조하지 않음

### admission_config.json

```json
{
  "apiVersion": "apiserver.config.k8s.io/v1",
  "kind": "AdmissionConfiguration",
  "plugins": [
    {
      "name": "ImagePolicyWebhook",
      "configuration": {
        "imagePolicy": {
          "kubeConfigFile": "/etc/kubernetes/policywebhook/kubeconf",
          "allowTTL": 100,
          "denyTTL": 50,
          "retryBackoff": 500,
          "defaultAllow": false
        }
      }
    }
  ]
}
```

| 필드             | 의미                                                        |
| ---------------- | ----------------------------------------------------------- |
| `kubeConfigFile` | kubeconfig의 파일 경로 (디렉토리가 아니라 파일명까지)       |
| `allowTTL`       | 허용 응답을 캐시하는 시간(초)                               |
| `denyTTL`        | 거부 응답을 캐시하는 시간(초)                               |
| `retryBackoff`   | 재시도 대기(ms)                                             |
| `defaultAllow`   | 웹훅에 연결 못 할 때 기본 동작. `false`면 거부(fail-closed) |

- `defaultAllow: true`면 웹훅이 죽었을 때 모든 Pod가 통과해 검사가 무력화됨 (앞서 배운 `failurePolicy: Ignore`와 같은 위험)
- JSON에는 주석(`#`)을 쓸 수 없음. 남아 있으면 파싱 실패

### apiserver 매니페스트

```yaml
- --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
- --admission-control-config-file=/etc/kubernetes/policywebhook/admission_config.json
volumeMounts:
- mountPath: /etc/kubernetes/policywebhook
  name: policywebhook
  readOnly: true
volumes:
- hostPath:
    path: /etc/kubernetes/policywebhook
    type: DirectoryOrCreate
  name: policywebhook
```

- 플러그인 활성화 + 설정 파일 지정 + 디렉토리 마운트, 3가지가 모두 필요

### 이번 문제에서 만난 에러

```
couldn't init admission plugin "ImagePolicyWebhook":
error loading config file "/etc/kubernetes/policywebhook": read ...: is a directory
```

- 설정 경로가 파일이 아니라 디렉토리를 가리킴 → 파일명까지 정확히 지정

### 수동 재기동과 검증

`admission_config.json`은 manifests 밖의 파일이라 수정 후 apiserver를 수동 재기동함.
웹훅 서비스가 아직 없으므로 Pod 생성이 거부되는 게 정상:

```bash
kubectl run test --image=nginx
# Forbidden: ... dial tcp ... connection refused
```

---

## 12. 이미지 다이제스트

### 문제

- 다이제스트로 Pod `crazy-pod` 생성
- Deployment `crazy-deployment`를 현재 태그의 다이제스트로 변경

### 이론

- 태그(`nginx:1.21.5`)는 가변: 같은 태그에 다른 이미지를 다시 푸시할 수 있음
- 다이제스트(`nginx@sha256:...`)는 이미지 내용의 해시라 불변. "태그는 이름표, 다이제스트는 지문"

| 장점             | 설명                                                                      |
| ---------------- | ------------------------------------------------------------------------- |
| 공급망 공격 방어 | 레지스트리 계정이 탈취되어 태그가 악성 이미지로 덮여도 원래 이미지만 받음 |
| 일관성           | 모든 노드가 같은 이미지를 실행                                            |
| 재현성/감사      | 그 시점에 어떤 이미지가 돌았는지 증명 가능                                |
| 스캔 일치        | 스캔한 이미지와 배포 이미지가 같다는 보장                                 |

단점: 가독성 낮음, 보안 패치 반영이 수동 (Renovate/Dependabot 같은 도구로 자동화).

### 풀이

```bash
kubectl run crazy-pod --image=nginx@sha256:<64자리 해시>

# 현재 태그의 다이제스트: 실행 중인 Pod의 imageID
kubectl get pod <pod> -o jsonpath='{.status.containerStatuses[0].imageID}'
kubectl set image deploy/crazy-deployment <컨테이너이름>=nginx@sha256:<다이제스트>
```

- 멀티 아키텍처 이미지는 `imageID`에서 나온 값을 그대로 쓰는 게 안전
- `ErrImagePull`이면 다이제스트 오타 또는 레지스트리에 없음

---

## 13. strace와 syscall

### 문제

- `kill -9 1234`, `kill -15 1234`, `uname`, `nc -l -p 8080`이 쓰는 syscall 확인
- 실행 중인 kube-apiserver가 어떤 syscall을 쓰는지 확인

### 이론

- 프로세스의 모든 행동(파일, 네트워크, 시그널, 메모리)은 syscall로 커널에 요청됨 → 이 경계를 지키면 프로세스를 통제할 수 있음

| 도구    | syscall에 대한 역할                  |
| ------- | ------------------------------------ |
| strace  | 호출을 보여줌 (관찰만, 차단 안 함)   |
| Falco   | 호출을 감시하여 이상하면 알림 (탐지) |
| seccomp | 허용 목록 밖의 syscall 차단 (제한)   |
| gVisor  | syscall을 가로채 대신 처리 (격리)    |

- strace로 관찰 → 필요한 syscall 목록 확보 → seccomp 허용 프로파일 작성

### 결과

| 명령            | 핵심 syscall                          |
| --------------- | ------------------------------------- |
| `kill -9 1234`  | `kill(1234, SIGKILL)`                 |
| `kill -15 1234` | `kill(1234, SIGTERM)`                 |
| `uname`         | `uname(...)`                          |
| `nc -l -p 8080` | `socket`, `bind`, `listen`, `accept4` |

- 출력 앞쪽의 `execve`, `openat`, `mmap`, `brk` 등은 모든 프로그램의 공통 시작 작업
- PID 1234가 없으면 `ESRCH`로 실패하지만 syscall이 호출된 사실이 답
- 서버 소켓 순서: `socket → bind → listen → accept`. `nc`는 구현에 따라 `accept4`가 나옴
- `nc -l` 같은 리스닝 패턴은 백도어/리버스 셸 준비 동작으로도 의심됨

### 자주 쓰는 옵션

| 옵션                       | 의미                                          |
| -------------------------- | --------------------------------------------- |
| `strace <명령>`            | 명령 실행하며 추적                            |
| `-p <PID>`                 | 실행 중 프로세스에 붙기 (root)                |
| `-f`                       | 스레드/자식 포함 (Go 프로그램은 필수)         |
| `-e trace=<syscall\|그룹>` | 특정 syscall만 (`network`, `file`, `process`) |
| `-c`                       | syscall별 호출 횟수/시간 요약                 |
| `-w`                       | `-c`의 시간을 실제 경과 시간(wall clock)으로  |
| `-o <파일>`                | 파일로 저장                                   |
| `-yy`                      | 소켓의 IP/포트 표시                           |

- `-e trace=` 뒤에는 syscall 이름이나 그룹명이 와야 함 (`trace=nc`는 에러)
- 출력은 stderr라 파이프할 때 `2>&1`

### kube-apiserver 요약

```bash
strace -f -c -p $(pidof kube-apiserver)      # 10초 후 Ctrl+C
```

- 네트워크 서버 동작: `accept4`, `epoll_pwait`, `epoll_ctl`, `read`, `write`, `setsockopt`, `getsockname`, `close`
- Go 런타임: `futex`, `nanosleep`, `sched_yield`, `sched_getaffinity`
- 기타: `getrandom`(TLS), `pread64`(파일 읽기)
- `errors` 열의 `EAGAIN`/`ETIMEDOUT`은 논블로킹 I/O와 락 대기의 정상 에러
- 중간에 붙었기 때문에 `execve`, `bind`, `listen`은 안 보임
- `-c`와 `-cw`는 시간 해석만 다르고 syscall 종류는 같음. 대기 syscall(`futex`, `epoll_pwait`)이 시간 비중이 큰 건 병목이 아니라 요청을 기다리는 것

---

## 14. Falco 규칙 수정

### 문제

- `Terminal shell in container` 규칙이 syslog에 남도록 Pod에서 셸 실행 후 확인
- 규칙 `output`을 수정: 맨 앞 `NEW SHELL!!!`, `user_id=%user.uid`, `repo=%container.image.repository` 포함

### 이론

- Falco: 커널 syscall을 실시간 관찰하여 규칙에 맞으면 알림을 내는 런타임 보안(탐지) 도구
- RBAC, NetworkPolicy, 이미지 스캔이 예방이라면 Falco는 침투가 일어나는 순간을 잡는 탐지 계층
- Audit Logging은 API 요청, Falco는 노드/컨테이너 안의 실제 행위를 봄 (서로 보완)
- 규칙 구성: `rule`, `desc`, `condition`, `output`, `priority`, `tags`
- `spawned_process`는 새 프로세스가 실행되는 이벤트(`execve`)를 가리키는 내장 매크로. 다른 내장: `open_read`, `open_write`, `inbound`, `outbound`

### Terminal shell in container 규칙

```yaml
condition: >
  spawned_process
  and container
  and shell_procs
  and proc.tty != 0
  and container_entrypoint
  and not user_expected_terminal_shell_in_container_conditions
```

- 컨테이너 안에서 tty가 붙은 셸이 실행되면 발동. 그래서 `kubectl exec -it`(tty 필수)
- `nginx:alpine`에는 bash가 없어 `sh`

### 풀이

```bash
kubectl run falco-test --image=nginx:alpine
kubectl exec -it falco-test -- sh
exit                                  # 로그는 호스트에서 확인
grep -a "shell was spawned" /var/log/syslog
```

- 프롬프트가 `/ #`면 컨테이너 안이라 호스트 syslog가 없음. 반드시 호스트(controlplane)에서 확인
- Falco는 Pod가 실행되는 노드의 syscall을 감시하므로 Pod가 다른 노드면 그 노드의 로그를 봐야 함

### output 수정

원본이 한 줄 형태일 때:

```yaml
output: NEW SHELL!!! A shell was spawned in a container with an attached terminal | user_id=%user.uid repo=%container.image.repository evt_type=%evt.type user=%user.name ...
```

- `NEW SHELL!!!`은 output의 맨 처음
- 필드명은 점(.)으로 연결. `%container,image.repository`(쉼표)나 `%container image.repository`(공백)는 `invalid formatting token`으로 로딩 실패
- `condition:` 줄 끝에 `output:`을 붙이면 안 됨. `output:`은 새 줄에서 시작하는 별도 키
- 백업 파일이 아니라 Falco가 읽는 실제 파일을 수정

### 로딩 실패 시 동작

- 재시작/핫리로드 중 규칙 오류가 나면 `hot restart failure` / `LOAD_ERR_COMPILE_OUTPUT`이 syslog에 남고 이전 규칙을 계속 사용
- 검색 시 에러 줄에도 `NEW SHELL!!!`이 포함되므로 `grep -v "hot restart failure"`로 제외

### 수정이 재시작 후 사라질 때

- `falcoctl-artifact-follow.service`가 `falco_rules.yaml`을 레지스트리에서 자동 갱신하며 덮어쓸 수 있음
- 해결: 덮어써지지 않는 `falco_rules.local.yaml`에 같은 규칙을 재정의 (`falco.yaml`의 `rules_files`에서 `falco_rules.yaml` 뒤에 로드됨), 또는 `systemctl stop falcoctl-artifact-follow` 후 원본 수정
- 서비스 실제 이름이 `falco-modern-bpf`(별칭 `falco`)일 수 있음. `journalctl -u falco-modern-bpf`

### 검증

```bash
journalctl -u falco-modern-bpf --no-pager | tail -n 10    # LOAD_ERR 없는지
kubectl exec -it nginx -- sh ; exit
grep -a "NEW SHELL" /var/log/syslog | grep -v "hot restart failure"
```

성공 예: `Notice NEW SHELL!!! A shell was spawned ... | user_id=0 repo=docker.io/library/nginx ...`

---

## 15. readOnlyRootFilesystem과 emptyDir

### 문제

- Pod `pod-ro` (ns `sun`, `busybox:1.32.0`, `sleep 1d`)를 루트 파일시스템 읽기 전용으로 생성
- Deployment `web4.0` (ns `moon`)이 `readOnlyRootFilesystem`과 함께 동작하지 않아 emptyDir 추가

### 이론

- 루트 파일시스템을 쓰기 불가로 만들어 침해된 컨테이너가 악성 파일을 심거나 시스템 파일을 변조하는 것을 막음
- 하지만 앱은 캐시, pid 파일, 임시 파일을 써야 해서 읽기 전용이면 실패함
- 해결: 쓰기가 필요한 경로만 `emptyDir`로 마운트. 루트는 여전히 읽기 전용 유지 (설정을 끄는 게 목적이 아님)
- `readOnlyRootFilesystem`은 컨테이너 레벨 필드

### 풀이: pod-ro

```bash
kubectl run pod-ro -n sun --image=busybox:1.32.0 --dry-run=client -o yaml --command -- sleep 1d > pod-ro.yaml
```

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

- `--command`가 없으면 `sleep 1d`가 args로 들어가 busybox가 실행되지 않음
- 검증: `kubectl exec -n sun pod-ro -- touch /test` → `Read-only file system`

### 풀이: web4.0

```bash
kubectl logs -n moon deploy/web4.0      # 에러 경로 확인
```

```yaml
containers:
  - name: <이름>
    securityContext:
      readOnlyRootFilesystem: true
    volumeMounts:
      - name: cache
        mountPath: /var/cache/nginx
      - name: run
        mountPath: /var/run
volumes: # Pod spec 아래
  - name: cache
    emptyDir: {}
  - name: run
    emptyDir: {}
```

- nginx 계열의 흔한 쓰기 경로: `/var/cache/nginx`, `/var/run`, `/tmp`
- `volumeMounts.name`과 `volumes.name`은 일치해야 함
- 에러가 경로별로 순차적으로 나올 수 있으니 고친 뒤 로그를 다시 확인
- 검증: 루트 쓰기 실패, 마운트한 경로 쓰기 성공

---

## 16. Audit Logging

### 문제

apiserver에 감사 로그 설정. 로그 `/etc/kubernetes/audit-logs/audit.log`, 정책 `/etc/kubernetes/audit-policy/policy.yaml`(호스트/컨테이너 경로 동일), `--audit-log-maxsize=7`, `--audit-log-maxbackup=2`.

### 이론

- "누가, 언제, 무엇을, 어떤 결과로" 요청했는지 기록. 보안 사고 후 추적에 필수
- 인가 결과와 무관하게(403이어도) 요청 시도 자체를 기록

| Level           | 기록                                   |
| --------------- | -------------------------------------- |
| None            | 기록 안 함                             |
| Metadata        | 요청자, 시각, 리소스, verb (본문 제외) |
| Request         | Metadata + 요청 본문                   |
| RequestResponse | Metadata + 요청과 응답 본문            |

- 정책 규칙은 위에서부터 평가하여 첫 번째 매칭 규칙이 적용됨 → 노이즈성 요청(`level: None`)은 맨 위에 둠
- Secret은 `Metadata` 수준 권장(본문에 값이 남을 수 있음)

### 플래그

| 플래그                    | 의미                                    |
| ------------------------- | --------------------------------------- |
| `--audit-policy-file`     | 정책 파일. 없으면 감사 기능 자체가 꺼짐 |
| `--audit-log-path`        | 로그 파일. 없으면 파일로 안 남음        |
| `--audit-log-maxsize=7`   | 7MB 초과 시 로테이션                    |
| `--audit-log-maxbackup=2` | 보관할 이전 로그 파일 최대 2개          |
| `--audit-log-maxage`      | 보관 일수                               |

### 풀이: 플래그 + 마운트 모두 필요

```yaml
- --audit-policy-file=/etc/kubernetes/audit-policy/policy.yaml
- --audit-log-path=/etc/kubernetes/audit-logs/audit.log
- --audit-log-maxsize=7
- --audit-log-maxbackup=2
volumeMounts:
- mountPath: /etc/kubernetes/audit-policy/policy.yaml
  name: audit
  readOnly: true
- mountPath: /etc/kubernetes/audit-logs
  name: audit-log
  readOnly: false
volumes:
- name: audit
  hostPath:
    path: /etc/kubernetes/audit-policy/policy.yaml
    type: File
- name: audit-log
  hostPath:
    path: /etc/kubernetes/audit-logs
    type: DirectoryOrCreate
```

- 정책은 파일 하나(`type: File`), 로그는 디렉토리 마운트 (로테이션으로 새 파일이 생기므로)
- 로그 마운트가 `readOnly: true`면 쓸 수 없음
- 호스트 경로와 컨테이너 경로를 같게

### 검증

```bash
tail -n 3 /etc/kubernetes/audit-logs/audit.log
cat /etc/kubernetes/audit-logs/audit.log | jq 'select(.verb=="create")' | head
```

---

## 17. AppArmor

### 문제

- 프로파일 `docker-default`, `snap.lxd.lxc`, `ftpd`, `tcpdump`가 node01에 있는지 확인하여 `/root/profiles.txt` 작성
- Deployment `spacecow` (ns `moon`)가 `docker-default`를 쓰도록 수정
- `/root/profile`을 이름 `docker-nginx-custom`으로 `controlplane`, `node01`에 설치

### 이론

- AppArmor: 프로세스별 허용 목록(profile)으로 파일/네트워크/능력을 제한하는 MAC(강제 접근 제어). root라도 규칙 밖은 불가
- namespace는 "안 보이게" 하는 착시, AppArmor는 "못 하게" 막는 실질적 제약
- 프로파일은 노드 커널 설정이라 Kubernetes가 자동 배포하지 않음. Pod가 스케줄될 노드마다 미리 로드해야 하고, 없으면 Pod 생성 실패
- 모드: `enforce`(차단), `complain`(로그만)
- 프로파일의 이름은 파일명이 아니라 파일 안 `profile <이름> {` 줄

### 프로파일 가용 확인

```bash
ssh node01
aa-status                                      # 커널에 로드된 프로파일 목록
cat /sys/kernel/security/apparmor/profiles
```

- 기준은 `/etc/apparmor.d/`에 파일이 있는지가 아니라 커널에 로드되어 있는지
- enforce든 complain이든 로드돼 있으면 가용
- 확인 후 controlplane으로 돌아와서 `/root/profiles.txt`에 한 줄에 하나씩 작성

### Deployment에 적용

K8s 1.30+ 권장 방식:

```yaml
containers:
  - name: spacecow
    securityContext:
      appArmorProfile:
        type: Localhost
        localhostProfile: docker-default
```

구 방식(annotation): Pod template의 `metadata.annotations`에 `container.apparmor.security.beta.kubernetes.io/<컨테이너이름>: localhost/docker-default`

자주 틀리는 부분:

- annotation을 Deployment가 아닌 Pod template에 붙여야 함
- annotation 키의 컨테이너 이름이 실제와 다름
- 값 형식 오류 (`localhost/` 접두사 필요)
- 프로파일 이름 오타, 해당 노드에 로드 안 됨
- 구 방식과 신 방식을 동시에 쓰면 충돌

검증:

```bash
kubectl exec -n moon deploy/spacecow -- cat /proc/1/attr/current     # docker-default (enforce)
```

### 프로파일 설치

```bash
grep -n "^profile" /root/profile
sed -i 's/^profile [^ ]*/profile docker-nginx-custom/' /root/profile
apparmor_parser -q /root/profile                 # controlplane
scp /root/profile node01:/root/profile
ssh node01 apparmor_parser -q /root/profile      # node01
aa-status | grep docker-nginx-custom
```

- 노드마다 각각 로드. 재부팅하면 사라짐 (이미 있으면 `-r`로 갱신)

---

## 18. 불필요한 프로세스, 패키지, 서비스 정리

### 원칙

시스템 하드닝: 불필요한 서비스, 열린 포트, 패키지는 공격 표면이므로 제거/중지함.

### 포트 1234에서 리스닝하는 프로세스

```bash
ss -lntp | grep 1234                 # PID 확인
ls -l /proc/<PID>/exe                # 바이너리 경로를 kill 전에 기록
kill -9 <PID>
rm <바이너리 경로>
ss -lntp | grep 1234                 # 없어야 함
```

- 순서: 경로 확인 → kill → 삭제 (죽이면 `/proc/<PID>`가 사라져 경로를 못 찾음)
- 다시 살아나면 systemd 서비스, cron, 부모 프로세스가 재시작시키는 것 (`systemctl list-units`, `crontab -l`)

### kube-bench 패키지 제거

```bash
apt show kube-bench                  # 패키지 정보 조회 (Status: install ok installed)
dpkg -l | grep kube-bench
apt-get remove -y kube-bench         # 설정까지 지우려면 purge
dpkg -l | grep kube-bench            # 출력 없어야 함
```

- `apt show`는 조회만 함. `APT-Manual-Installed: yes`는 사람이 직접 설치, `APT-Sources: /var/lib/dpkg/status`는 저장소가 아니라 로컬 설치 기록(직접 `.deb` 설치 가능성)
- 팀이 DaemonSet 방식(`job.yaml`처럼 호스트 마운트 사용)으로 전환. 호스트 접근 권한이 높은 Pod라는 점도 인지

### vsftpd 서비스 중지 (패키지는 유지)

```bash
systemctl stop vsftpd                # 문제 요구는 stop
systemctl disable vsftpd             # 재부팅 후에도 꺼두려면 추가
systemctl is-active vsftpd           # inactive
dpkg -l | grep vsftpd                # 패키지는 그대로
```

- `apt remove`는 하면 안 됨 (제거 금지 조건)
- FTP는 평문 전송이라 필요 없으면 꺼두는 게 좋음

---

## 19. 공통 팁과 자주 하는 실수

### static pod 수정 공통 규칙

| 변경 대상                                              | kubelet 자동 재시작 | 해야 할 일                                       |
| ------------------------------------------------------ | ------------------- | ------------------------------------------------ |
| `kube-apiserver.yaml` 자체                             | 됨                  | 없음                                             |
| 매니페스트 밖 파일 (ec.yaml, admission_config.json 등) | 안 됨               | 매니페스트를 `/root`로 옮겼다가 20초 후 되돌리기 |

- apiserver에 새 파일을 쓰게 하려면 **플래그 + volumeMounts + volumes** 3가지가 세트
- 백업은 항상 `/etc/kubernetes/manifests/` 밖(`/root`)에 둠. 안에 두면 kubelet이 읽으려 함
- 수정 후 `watch crictl ps | grep kube-apiserver`, `kubectl get nodes`

### 로그 읽는 법

- `W`/`E`/`I`: Warning/Error/Info. 원인은 대개 `E`와 컨테이너 로그에 있음
- `connection refused`는 결과일 수 있음. 컨테이너 로그에서 원인을 찾음
- 파일에 `NEW SHELL` 같은 문자열을 검색할 때 에러 메시지에도 같은 문자열이 들어갈 수 있으니 `grep -v`로 제외

### 필드 위치 헷갈림

- 컨테이너 레벨에만: `privileged`, `capabilities`, `allowPrivilegeEscalation`, `readOnlyRootFilesystem`
- Pod 레벨에만: `fsGroup`, `supplementalGroups`
- 양쪽 모두: `runAsUser`, `runAsNonRoot`, `seccompProfile`
- `volumes`는 Pod spec 아래, `volumeMounts`는 컨테이너 아래

### 방어 계층(Defense in Depth)

```
1층 RBAC/인증          누가 Pod를 만들 수 있는가
2층 Pod Security       Pod 스펙이 안전한 모양인가
3층 SecurityContext    프로세스 권한 제한 (capabilities, runAsNonRoot, readOnlyRootFilesystem)
4층 AppArmor/seccomp   파일 접근, syscall 제한
5층 gVisor             호스트 커널 노출 최소화
+  Falco/Audit         뚫렸을 때 탐지와 추적
+  이미지 스캔/다이제스트/ImagePolicyWebhook   공급망 방어
```

### 시험 대응 팁

- 문제를 풀기 전 항상 `cat`으로 기존 파일 내용 확인
- 한 번에 하나만 수정하고 즉시 검증
- 수정 전 백업
- `kubectl`이 죽으면 `crictl`, `journalctl -u kubelet`
- 필드/경로 오타(쉼표 vs 점, 파일 vs 디렉토리, 대소문자)가 가장 흔한 실패 원인

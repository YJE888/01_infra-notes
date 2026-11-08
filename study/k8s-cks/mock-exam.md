# Foundation - Containers under the hood

## Container Namespaces Docker

다음 속성을 가진 두 개의 Docker 컨테이너 `app1`과 `app2`를 실행하세요:

- `nginx:alpine` 이미지를 실행해야 합니다
- 동일한 PID 커널 네임스페이스를 공유해야 합니다
- `sleep infinity` 명령을 실행해야 합니다
- 백그라운드(detached 모드)에서 실행되어야 합니다

그런 다음 각 컨테이너가 어떤 프로세스를 볼 수 있는지 확인하고, 그 이유를 이해해 보세요.

```bash
# $ docker run --help
# Usage:  docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

$ docker run --name app1 -d nginx:alpine sleep infinity

# app1 단독 실행
$ docker exec app1 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity # app1의 프로세스
    7 root      0:00 ps aux

$ $ocker run --name app2 --pid=container:app1 -d nginx:alpine sleep infinity

$ docker exec app1 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity
   13 root      0:00 sleep infinity
   19 root      0:00 ps aux

$ docker exec app2 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity # app1의 sleep infinity
   13 root      0:00 sleep infinity # app2의 sleep infinity
   25 root      0:00 ps aux # 각각의 docker exec로 띄운 ps aux
```

- app1만 실행
  - app1은 자기만의 새 PID 네임스페이스를 만들었고, 그 안에서 `sleep`이 PID가 1이 됨
  - 호스트의 다른 프로세스는 보이지 않음
- app2를 `--pid=container:app1`로 실행
  - 새 PID 네임스페이스를 만들지 말고 app1의 네임스페이스에 들어가라는 의미
  - `app2`의 `sleep`은 PID 1이 되지 못하고, app1 네임스페이스 안에서 다음 번호인 PID 13을 받음
- 사용자가 `kill`로 상대 컨테이너 프로세스를 종료할 수 있는 문제 발생

## Container Namespaces Podman

다음 속성을 가진 두 개의 Podman 컨테이너 `app1`과 `app2`를 실행하세요:

- `nginx:alpine` 이미지를 실행해야 합니다
- 동일한 PID 커널 네임스페이스를 공유해야 합니다
- `sleep infinity` 명령을 실행해야 합니다
- 백그라운드(detached 모드)에서 실행되어야 합니다

그런 다음 각 컨테이너가 어떤 프로세스를 볼 수 있는지 확인하고, 그 이유를 이해해 보세요.

```bash
$ podman run -d --name app1 nginx:alpine sleep infinity

$ podman ps
CONTAINER ID  IMAGE                           COMMAND         CREATED         STATUS         PORTS       NAMES
dcd30e8afab8  docker.io/library/nginx:alpine  sleep infinity  56 seconds ago  Up 56 seconds              app1
$ podman exec app1 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity
    5 root      0:00 ps aux

$ podman run --help | grep -i pid
      --pid string                               PID namespace to use

$ podman run -d --name app2 --pid=container:app1 nginx:alpine sleep infinity

$ podman exec app1 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity
    9 root      0:00 sleep infinity
   13 root      0:00 ps aux

$ podman exec app2 ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sleep infinity
    9 root      0:00 sleep infinity
   18 root      0:00 ps aux
```

# Cluster Setup - Network Policies

## NetworkPolicy Create Default Deny

Namespace `app`에 기존 Pod들이 있습니다.
Namespace `app`에 있는 Pod들에서 나가는 모든 트래픽(egress)에 대해 `deny-out`이라는 이름의 새로운 기본 거부(default-deny) NetworkPolicy가 필요합니다.
단, 포트 `53`의 TCP 및 UDP DNS 트래픽은 계속 허용되어야 합니다.

```yaml
# netpol.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-out
  namespace: app
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - ports:
        - protocol: TCP
          port: 53
        - protocol: UDP
          port: 53
```

- ports는 리스트 형식으로 UDP와 TCP를 분리하여 작성(대시 두 개)
- 확인

```bash
# these should fail
k -n app exec app1-0 -- curl www.google.com
k -n app exec microservice1-0 -- curl www.google.com
k -n app exec app1-0 -- curl microservice1
k -n app exec microservice1-0 -- curl app1

# DNS should still work
k -n app exec app1-0 -- nslookup www.google.com
k -n app exec microservice1-0 -- nslookup www.google.com
k -n app exec app1-0 -- nslookup microservice1
k -n app exec microservice1-0 -- nslookup app1

# ingress
# these should still work
k -n default run nginx --image=nginx:1.21.5-alpine --restart=Never -i --rm  -- curl app1.app.svc.cluster.local
k -n default run nginx --image=nginx:1.21.5-alpine --restart=Never -i --rm  -- curl microservice1.app.svc.cluster.local
```

## NetworkPolicy Namespace Selector

Namespace `space1`과 `space2`에 기존 Pod들이 있습니다.

Namespace `space1`에 있는 모든 Pod가 오직 Namespace `space2`에 있는 Pod로만 나가는 트래픽(outgoing)을 가지도록 제한하는 `np`라는 이름의 새로운 NetworkPolicy가 필요합니다. 들어오는 트래픽(incoming)은 영향을 받지 않아야 합니다.

또한 Namespace `space2`에 있는 모든 Pod가 오직 Namespace `space1`에 있는 Pod로부터만 들어오는 트래픽(incoming)을 받도록 제한하는 `np`라는 이름의 새로운 NetworkPolicy가 필요합니다. 나가는 트래픽(outgoing)은 영향을 받지 않아야 합니다.

이 NetworkPolicy들은 포트 `53`의 TCP 및 UDP DNS 트래픽은 계속 모두 허용해야 합니다.

```bash
$ k get ns --show-labels
NAME                 STATUS   AGE     LABELS
space1               Active   44m     kubernetes.io/metadata.name=space1
space2               Active   44m     kubernetes.io/metadata.name=space2
```

```yaml
# netpol-1.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: np
  namespace: space1
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: space2
    - ports:
        - port: 53
          protocol: TCP
        - port: 53
          protocol: UDP
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: np
  namespace: space2
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: space1
```

```bash
# these should work
k -n space1 exec app1-0 -- curl -m 1 microservice1.space2.svc.cluster.local
k -n space1 exec app1-0 -- curl -m 1 microservice2.space2.svc.cluster.local
k -n space1 exec app1-0 -- nslookup tester.default.svc.cluster.local
k -n kube-system exec -it validate-checker-pod -- curl -m 1 app1.space1.svc.cluster.local

# these should not work
k -n space1 exec app1-0 -- curl -m 1 tester.default.svc.cluster.local
k -n kube-system exec -it validate-checker-pod -- curl -m 1 microservice1.space2.svc.cluster.local
k -n kube-system exec -it validate-checker-pod -- curl -m 1 microservice2.space2.svc.cluster.local
k -n default run nginx --image=nginx:1.21.5-alpine --restart=Never -i --rm  -- curl -m 1 microservice1.space2.svc.cluster.local
```

# Cluster Setup - Secure Ingress

## Ingress Create

Namespace `world`에 Ingress를 통해 접근할 수 있도록 만들어야 하는 기존 Deployment 두 개가 있습니다.
먼저: 두 Deployment 모두에 대해 포트 `80`용 ClusterIP Service를 생성하세요. Service 이름은 Deployment와 동일해야 합니다.

```bash
$ k get deployments.apps -n world
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
asia     2/2     2            2           81s
europe   2/2     2            2           81s

$ k expose deployment -n world asia --port 80
service/asia exposed

$ k expose deployment -n world europe --port 80
service/europe exposed

$ k get svc -n world
NAME     TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
asia     ClusterIP   10.109.61.12    <none>        80/TCP    17s
europe   ClusterIP   10.98.201.127   <none>        80/TCP    6s
```

Nginx Ingress Controller가 설치되어 있습니다.
도메인 이름 `world.universe.mine`에 대해 `world`라는 이름의 새로운 Ingress 리소스를 생성하세요. 이 도메인은 `/etc/hosts`를 통해 K8s 노드 IP를 가리킵니다.

Ingress 리소스는 기존 Service들을 가리키는 두 개의 라우트를 가져야 합니다:
`http://world.universe.mine:30080/europe/`
그리고
`http://world.universe.mine:30080/asia/`

```bash
$ k get ingressclasses.networking.k8s.io
NAME    CONTROLLER             PARAMETERS   AGE
nginx   k8s.io/ingress-nginx   <none>       5m35s
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: world
  namespace: world
spec:
  ingressClassName: nginx
  rules:
    - host: "world.universe.mine"
      http:
        paths:
          - pathType: Prefix
            path: "/europe"
            backend:
              service:
                name: europe
                port:
                  number: 80
          - pathType: Prefix
            path: "/asia"
            backend:
              service:
                name: asia
                port:
                  number: 80
```

## Ingress Secure

이전 시나리오 [Ingress Create](https://killercoda.com/killer-shell-cks/scenario/ingress-create)를 먼저 해결했는지 확인하세요.

Nginx Ingress Controller가 설치되어 있고, Namespace `world`에 Ingress 리소스가 구성되어 있습니다.
다음 명령으로 애플리케이션에 접근할 수 있습니다:
`curl http://world.universe.mine:30080/europe`

다음 명령으로 새로운 TLS 인증서를 생성하세요:
`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout cert.key -out cert.crt -subj "/CN=world.universe.mine/O=world.universe.mine"`

Ingress가 새 인증서를 사용하도록 설정하여 다음 명령을 호출할 수 있도록 하세요:
`curl -kv https://world.universe.mine:30443/europe`

curl의 verbose 출력에서 기본 Ingress 인증서가 아닌 새 인증서가 사용되고 있음을 보여줘야 합니다.

```bash
$ k get all -n world
NAME                          READY   STATUS    RESTARTS   AGE
pod/asia-6c47dd4c59-cb7pj     1/1     Running   0          2m59s
pod/asia-6c47dd4c59-t5cjf     1/1     Running   0          2m59s
pod/europe-6d4c9695b7-v7mcd   1/1     Running   0          2m59s
pod/europe-6d4c9695b7-zcqdt   1/1     Running   0          2m59s

NAME             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)   AGE
service/asia     ClusterIP   10.102.70.11     <none>        80/TCP    2m59s
service/europe   ClusterIP   10.106.100.203   <none>        80/TCP    2m59s

NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/asia     2/2     2            2           3m
deployment.apps/europe   2/2     2            2           3m

NAME                                DESIRED   CURRENT   READY   AGE
replicaset.apps/asia-6c47dd4c59     2         2         2       2m59s
replicaset.apps/europe-6d4c9695b7   2         2         2       2m59s

$ curl http://world.universe.mine:30080/europe
hello, you reached EUROPE

$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout cert.key -out cert.crt -subj "/CN=world.universe.mine/O=world.universe.mine"
...........+.........+....+.................+.............+..+...+.......+.....+...+.......+...+.....+..........+..+.......+.....+......+......+.+..............+.+.........+.....+......+...+.+...+......+.....+.+...+...........+......+.........+...................+..+.+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*...+...+..+.......+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..........+..+...+....+...+...+..+...+.+.......................+......+......+...+............+....+.....+......+......+.........+...+.+.....+.+..................+..+.+..+.+.....+...............................+......+...+.........+..+.+...+.........+..+...+...+.......+...+...+......+...+......+......+...........+..........+..+................+..+.......+............+.....+.........+.......+..+.+..+...+.+......+..+..................+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
..+............+..+...+....+........+.+..+.......+.....+.......+...+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*..+....+.....+......+...+.+............+.....+...+..........+.........+..+..........+.....+...+......+....+...+..+......+.+...+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++*........+...+.+.....+.+.....+...+...+....+...+..+.+..+......+...............+...................+......+.........+........+....+...+..+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

$ ls
cert.crt  cert.key  filesystem

$ k create secret tls ssl -n world --cert=./cert.crt --key=./cert.key
secret/ssl created

$ k get secrets -n world
NAME   TYPE                DATA   AGE
ssl    kubernetes.io/tls   2      9s
```

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: world
  namespace: world
rules:
spec:
  tls: # 추가
    - hosts: # 추가
        - world.universe.mine # 추가
      secretName: ssl # secret 이름 설정
  ingressClassName: nginx
  rules:
    - host: world.universe.mine
      http:
        paths:
          - backend:
              service:
                name: europe
                port:
                  number: 80
            path: /europe
            pathType: Prefix
          - backend:
              service:
                name: asia
                port:
                  number: 80
            path: /asia
            pathType: Prefix
```

```bash
$ curl -m1 -kvI https://world.universe.mine:30443/europe 2>&1 | grep subject | grep world.universe.mine
```

- `-m1` : 최대 1초 타임아웃 (응답이 없으면 바로 실패 처리)
- `-k` : 인증서 검증 무시 (self-signed 인증서라 CA 신뢰 체인이 없어도 진행)
- `-v` : verbose — TLS 핸드셰이크 상세 정보(인증서 subject 포함)를 출력
- `-I` : HEAD 요청만 보내고 응답 본문은 받지 않음 (헤더만 필요하므로 빠름)

# Cluster Setup - Node Metadata Protection

## NetworkPolicy Metadata Protection

클라우드 제공업체들은 중요한 정보를 노출하는 메타데이터 서버(Metadata Server)를 가지고 있을 수 있습니다. 예를 들어 [GCP](https://cloud.google.com/compute/docs/metadata/overview)나 [AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instancedata-data-retrieval.html)가 있습니다.

이 과제에서는 `1.1.1.1`에 메타데이터 서버가 있다고 가정합니다.
`nc -v 1.1.1.1 53` 명령으로 해당 IP로의 연결을 테스트할 수 있습니다.

Namespace `default`에 `metadata-server`라는 이름의 NetworkPolicy를 생성하세요. 이 정책은 `1.1.1.1`을 제외한 모든 IP(`0.0.0.0/0`)로 나가는 트래픽(egress)을 허용해야 합니다.

이 NetworkPolicy는 오직 label `trust=nope`가 있는 Pod에만 영향을 미쳐야 합니다.

```bash
# np.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: metadata-server
  namespace: default
spec:
  podSelector:
    matchLabels:
      trust: nope
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 1.1.1.1/32

# 확인
# these should work
k exec trust-0 -- nc -v -w 1 1.1.1.1 53
k exec trust-0 -- nc -v -w 1 8.8.8.8 53
k exec no-trust-0 -- nc -v -w 1 8.8.8.8 53

# these should not work
k exec no-trust-0 -- nc -v -w 1 1.1.1.1 53
```

# Cluster Setup - CIS Benchmarks

## Cluster Setup - CIS Benchmarks

`kube-bench`를 사용하여 1.2.15 항목의 상태가 PASS인지 확인하세요.

```bash
$ k get node
NAME           STATUS   ROLES           AGE     VERSION
controlplane   Ready    control-plane   7d18h   v1.35.1

# controlplane으로 실행 시 1.2.15 항목이 없음
$ kube-bench run --targets controlplane --check 1.2.15
[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

```bash
$ kube-bench version
0.10.3

$ cd /etc/kube-bench/cfg/

# 쿠버네티스 버전 1.31이 cis-1.10을 사용한다는데 노드는 1.35이므로 가장 최신인 cis-1.10을 사용
$ grep -ir -A18 'version' config.yaml
version_mapping:
  "1.15": "cis-1.5"
  "1.16": "cis-1.6"
  "1.17": "cis-1.6"
  "1.18": "cis-1.6"
  "1.19": "cis-1.20"
  "1.20": "cis-1.20"
  "1.21": "cis-1.20"
  "1.22": "cis-1.23"
  "1.23": "cis-1.23"
  "1.24": "cis-1.24"
  "1.25": "cis-1.7"
  "1.26": "cis-1.8"
  "1.27": "cis-1.9"
  "1.28": "cis-1.9"
  "1.29": "cis-1.9"
  "1.30": "cis-1.10"
  "1.31": "cis-1.10" # 여기서 사용하고 있는 버전
  "eks-1.0.1": "eks-1.0.1"

$ pwd
/etc/kube-bench/cfg/cis-1.10

$ ls
config.yaml  controlplane.yaml  etcd.yaml  master.yaml  node.yaml  policies.yaml

# 1.2.15 id가 명시되어 있는 파일이 master.yaml인지 controlplane.yaml인지 확인
$ grep -ir '1.2.15' .
./master.yaml:      - id: 1.2.15
```

`1.2.15` 항목은 `master.yaml`에 명시되어 있으므로 target은 master로 실행해야됨

```bash
# target 지정 없이 실행 시 해당 버전의 모든 파일을 대상으로 실행
$ kube-bench run --check 1.2.15
[INFO] 1 Control Plane Security Configuration
[INFO] 1.2 API Server
[FAIL] 1.2.15 Ensure that the --profiling argument is set to false (Automated)

== Remediations master ==
1.2.15 Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml
on the control plane node and set the below parameter.
--profiling=false

$ kube-bench run --targets master --check 1.2.15
[INFO] 1 Control Plane Security Configuration
[INFO] 1.2 API Server
[FAIL] 1.2.15 Ensure that the --profiling argument is set to false (Automated)

== Remediations master ==
1.2.15 Edit the API server pod specification file /etc/kubernetes/manifests/kube-apiserver.yaml
on the control plane node and set the below parameter.
--profiling=false


== Summary master ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO
```

파일 수정

```bash
$ grep -ir 'profiling' -B3 /etc/kubernetes/manifests/kube-apiserver.yaml
  containers:
  - command:
    - kube-apiserver
    - --profiling=false
```

apiserver 재시작 및 확인

```bash
$ ps -ef | grep kube-api
root        8785    8735  3 11:16 ?        00:00:04 kube-apiserver --profiling=false --advertise-address=172.30.1.2 --allow-privileged=true --authorization-mode=Node,RBAC...

$ kill -9 8785

$ crictl ps
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                       NAMESPACE
8feb2ab26b271       6f9eeb0cff981       3 seconds ago       Running             kube-apiserver            1                   308fa5aaa7e51       kube-apiserver-controlplane               kube-system
...

$ kube-bench run --targets master --check 1.2.15
[INFO] 1 Control Plane Security Configuration
[INFO] 1.2 API Server
[PASS] 1.2.15 Ensure that the --profiling argument is set to false (Automated)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

`kube-bench`를 사용하여 1.3.2 항목의 상태가 PASS인지 확인하세요.

```bash
$ kube-bench run --targets master --check 1.3.2
[INFO] 1 Control Plane Security Configuration
[INFO] 1.3 Controller Manager
[FAIL] 1.3.2 Ensure that the --profiling argument is set to false (Automated)

== Remediations master ==
1.3.2 Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml
on the control plane node and set the below parameter.
--profiling=false


== Summary master ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

$ grep -ir 'profiling' -B3 /etc/kubernetes/manifests/kube-controller-manager.yaml
  containers:
  - command:
    - kube-controller-manager
    - --profiling=false

$ kube-bench run --targets master --check 1.3.2
[INFO] 1 Control Plane Security Configuration
[INFO] 1.3 Controller Manager
[PASS] 1.3.2 Ensure that the --profiling argument is set to false (Automated)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

`kube-bench`를 사용하여 1.1.19 항목의 상태가 PASS인지 확인하세요.

```bash
$ kube-bench run --targets master --check 1.1.19
[INFO] 1 Control Plane Security Configuration
[INFO] 1.1 Control Plane Node Configuration Files
[FAIL] 1.1.19 Ensure that the Kubernetes PKI directory and file ownership is set to root:root (Automated)

== Remediations master ==
1.1.19 Run the below command (based on the file location on your system) on the control plane node.
For example,
chown -R root:root /etc/kubernetes/pki/


== Summary master ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

root@controlplane:~$ chown -R root:root /etc/kubernetes/pki
root@controlplane:~$ kube-bench run --targets master --check 1.1.19
[INFO] 1 Control Plane Security Configuration
[INFO] 1.1 Control Plane Node Configuration Files
[PASS] 1.1.19 Ensure that the Kubernetes PKI directory and file ownership is set to root:root (Automated)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

# Cluster Setup - Verify Platform Binaries

## Cluster Setup - Verify Platform Binaries

설치된 것과 동일한 버전의 `kubelet` 바이너리를 다운로드하세요.

`wget https://dl.k8s.io/vX.Y.Z/kubernetes-server-linux-amd64.tar.gz`

두 바이너리의 sha 해시를 비교한 뒤 다음과 같이 답하세요:

`echo SAME > /answer` 또는 `echo DIFFERENT > /answer`

```bash
$ which kubelet
/usr/bin/kubelet

$ sha512sum /usr/bin/kubelet
631468b7152cf5da78d6b1b2bc6ffd1ea64b29264aadabdfb2934475e5657db937c882a843e585344a380398414bae9f89643fa2728fc8fe00194661c6ed20ca  /usr/bin/kubelet

$ kubelet --version
Kubernetes v1.35.1

$ wget https://dl.k8s.io/v1.35.1/kubernetes-server-linux-amd64.tar.gz

$ tar xfz kubernetes-server-linux-amd64.tar.gz

$ cd kubernetes/
$ sha512sum server/bin/kubelet
2434f4822134cf810699a745ccb5cec3f0d2d366239a3776c585081c6247c66e1b8c373d01b76487f608a61ee66272d38cfb86d55674d60be5e4098f548cf6bf  server/bin/kubelet


$ HASH1=$(sha512sum /usr/bin/kubelet | awk '{print $1}')
$ echo $HASH1
631468b7152cf5da78d6b1b2bc6ffd1ea64b29264aadabdfb2934475e5657db937c882a843e585344a380398414bae9f89643fa2728fc8fe00194661c6ed20ca

$ HASH2=$(sha512sum server/bin/kubelet | awk '{print $1}')
$ echo $HASH2
2434f4822134cf810699a745ccb5cec3f0d2d366239a3776c585081c6247c66e1b8c373d01b76487f608a61ee66272d38cfb86d55674d60be5e4098f548cf6bf

$ [ "$HASH1" = "$HASH2" ] && echo SAME > /answer || echo DIFFERENT > /answer
DIFFERENT
```

# Cluster Hardening - RBAC

## RBAC ServiceAccount Permissions

`ns1`과 `ns2` 네임스페이스가 이미 존재합니다.
두 네임스페이스 모두에 ServiceAccount `pipeline`을 생성하세요.
이 SA들은 클러스터 전체에서 거의 모든 것을 조회(view)할 수 있어야 합니다. 이를 위해 기본 ClusterRole인 `view`를 사용할 수 있습니다.
이 SA들은 자신의 네임스페이스에서 Deployment를 생성하고 삭제할 수 있어야 합니다.
`kubectl auth can-i`를 사용하여 모든 것을 검증하세요.

```bash
# role verb 확인
$ kubectl api-resources -o wide

$ k get ns ns1 ns2
NAME   STATUS   AGE
ns1    Active   4m39s
ns2    Active   4m39s

$ k create sa pipeline -n ns1
serviceaccount/pipeline created

$ k create sa pipeline -n ns2
serviceaccount/pipeline created

$ k get clusterrole view
NAME   CREATED AT
view   2026-10-03T16:36:59Z

$ k auth can-i delete deployments --as system:serviceaccount:ns1:pipeline -n ns1
no

$ k create clusterrolebinding pipeline-view --clusterrole view --serviceaccount ns1:pipeline --serviceaccount ns2:pipeline

# ClusterRole을 하나 만들고 각 네임스페이스에서 RoleBinding으로 연결하면 재사용할 수 있음
$ k create clusterrole pipeline-deployment --verb create,delete --resource deployments

$ k create rolebinding pipeline-deployment --clusterrole pipeline-deployment --serviceaccount ns1:pipeline -n ns1

$ k create rolebinding pipeline-deployment --clusterrole pipeline-deployment --serviceaccount ns2:pipeline -n ns2
```

- 확인

```bash
# namespace ns1 deployment manager
k auth can-i delete deployments --as system:serviceaccount:ns1:pipeline -n ns1 # YES
k auth can-i create deployments --as system:serviceaccount:ns1:pipeline -n ns1 # YES
k auth can-i update deployments --as system:serviceaccount:ns1:pipeline -n ns1 # NO
k auth can-i update deployments --as system:serviceaccount:ns1:pipeline -n default # NO

# namespace ns2 deployment manager
k auth can-i delete deployments --as system:serviceaccount:ns2:pipeline -n ns2 # YES
k auth can-i create deployments --as system:serviceaccount:ns2:pipeline -n ns2 # YES
k auth can-i update deployments --as system:serviceaccount:ns2:pipeline -n ns2 # NO
k auth can-i update deployments --as system:serviceaccount:ns2:pipeline -n default # NO

# cluster wide view role
k auth can-i list deployments --as system:serviceaccount:ns1:pipeline -n ns1 # YES
k auth can-i list deployments --as system:serviceaccount:ns1:pipeline -A # YES
k auth can-i list pods --as system:serviceaccount:ns1:pipeline -A # YES
k auth can-i list pods --as system:serviceaccount:ns2:pipeline -A # YES
k auth can-i list secrets --as system:serviceaccount:ns2:pipeline -A # NO (default view-role doesn't allow)
```

## RBAC User Permissions

`applications` 네임스페이스가 이미 존재합니다.

1. User `smoke`는 `applications` 네임스페이스에서 Pod, Deployment, StatefulSet을 `create`하고 `delete`할 수 있어야 합니다.
2. User `smoke`는 모든 네임스페이스에서 `view` 권한(기본 ClusterRole인 `view`의 권한과 동일)을 가져야 하지만, `kube-system`에서는 가지면 안 됩니다.
3. User `smoke`는 `applications` 네임스페이스에서 사용 가능한 Secret 이름 목록을 조회할 수 있어야 합니다. Secret 이름만 조회 가능해야 하며, 데이터는 조회할 수 없어야 합니다.
4. `kubectl auth can-i`를 사용하여 모든 것을 검증하세요.

5. role 생성

```bash
$ k get ns applications
NAME           STATUS   AGE
applications   Active   10m

$ k api-resources -o wide | grep -iE 'pods|deploy|sts'
pods                                po                                  v1                                true         Pod                                create,delete,deletecollection,get,list,patch,update,watch   all
deployments                         deploy                              apps/v1                           true         Deployment                         create,delete,deletecollection,get,list,patch,update,watch   all
statefulsets                        sts                                 apps/v1                           true         StatefulSet                        create,delete,deletecollection,get,list,patch,update,watch   all
certificatesigningrequests          csr                                 certificates.k8s.io/v1            false        CertificateSigningRequest          create,delete,deletecollection,get,list,patch,update,watch

$ k create role smoke --verb create,delete --resource pods,deployments,statefulsets -n applications
role.rbac.authorization.k8s.io/smoke created

$ k create rolebinding smoke --role smoke --user smoke -n applications
rolebinding.rbac.authorization.k8s.io/smoke created
```

2. kube-system만 제외해야되므로, clusterrole인 `view`를 RoleBinding으로 kube-system 네임스페이스를 제외한 각각의 네임스페이스에 RoleBinding

```bash
$ k get ns
NAME                 STATUS   AGE
applications         Active   5m40s
cilium-secrets       Active   20h
default              Active   20h
kube-node-lease      Active   20h
kube-public          Active   20h
kube-system          Active   20h
local-path-storage   Active   20h

# kube-system 제외하고 view 마운트
k create rolebinding smoke-view --clusterrole view --user smoke -n applications
k create rolebinding smoke-view --clusterrole view --user smoke -n default
k create rolebinding smoke-view --clusterrole view --user smoke -n kube-node-lease
k create rolebinding smoke-view --clusterrole view --user smoke -n kube-public
k create rolebinding smoke-view --clusterrole view --user smoke -n cilium-secrets
k create rolebinding smoke-view --clusterrole view --user smoke -n local-path-storage
```

3. 시크릿의 내용은 볼 수 없고, 리스트만 볼 수 있는 롤 생성

```bash
$ k create role smoke-secret --verb list --resource secrets -n applications
role.rbac.authorization.k8s.io/smoke-secret created
```

- 확인

```bash
# applications
k auth can-i create deployments --as smoke -n applications # YES
k auth can-i delete deployments --as smoke -n applications # YES
k auth can-i delete pods --as smoke -n applications # YES
k auth can-i delete sts --as smoke -n applications # YES
k auth can-i delete secrets --as smoke -n applications # NO
k auth can-i list deployments --as smoke -n applications # YES
k auth can-i list secrets --as smoke -n applications # NO
k auth can-i get secrets --as smoke -n applications # NO

# view in all namespaces but not kube-system
k auth can-i list pods --as smoke -n default # YES
k auth can-i list pods --as smoke -n applications # YES
k auth can-i list pods --as smoke -n kube-public # YES
k auth can-i list pods --as smoke -n kube-node-lease # YES
k auth can-i list pods --as smoke -n kube-system # NO
```

## CertificateSigningRequests sign manually

첫 번째 단계에서는 CSR을 생성하고, 두 번째 단계에서는 K8s CA 파일로 CSR에 직접 서명합니다.
여기서의 목적은 K8s와 통신할 수 있는 새로운 "user"를 만드는 것입니다.
이를 위해 이제:

1. `60099@internal.users`라는 이름의 user를 위해 `/root/60099.key`에 새 KEY를 생성하세요.
2. 해당 KEY에 대한 CSR을 `/root/60099.csr`에 생성하세요.

- [키 생성](https://kubernetes.io/docs/tasks/tls/certificate-issue-client-csr/#create-x.509-certificatessigningrequest)

```bash
$ openssl genrsa -out 60099.key 3072

$ openssl req -new -key 60099.key -out 60099.csr
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:60099@internal.users
Email Address []:60099@internal.users

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```

K8s CA 파일로 CSR에 직접 서명하여 `/root/60099.crt`에 CRT를 생성하세요.
이 CRT를 사용해 K8s에 연결하는 `60099@internal.users`라는 이름의 새로운 `kubectl` context를 생성하세요.

```bash
# CRT 생성
$ openssl x509 -req -in 60099.csr -CA /etc/kubernetes/pki/ca.crt -CAkey /etc/kubernetes/pki/ca.key -CAcreateserial -out 60099.crt -days 500
Certificate request self-signature ok
subject=C = AU, ST = Some-State, O = Internet Widgits Pty Ltd, CN = 60099@internal.users, emailAddress = 60099@internal.users
```

- kubeconfig에 사용자 등록
  - kubeconfig의 users 항목에 60099@internal.users를 추가하고, 인증에 쓸 키와 인증서 파일 경로를 지정
  - 이름을 kubeconfig로 했지만 별칭일 뿐이고, 실제 k8s 사용자 이름은 인증서의 CN으로 결정됨

```bash
$ k config set-credentials 60099@internal.users --client-key=60099.key --client-certificate=60099.crt
User "60099@internal.users" set.
```

- context 생성
  - context는 cluster + user (+ namespace) 조합

```bash
$ k config set-context 60099@internal.users --cluster=kubernetes --user=60099@internal.users
Context "60099@internal.users" modified.
```

- 확인 및 전환

```bash
$ k config get-contexts
CURRENT   NAME                          CLUSTER      AUTHINFO               NAMESPACE
*         60099@internal.users          kubernetes   60099@internal.users
          kubernetes-admin@kubernetes   kubernetes   kubernetes-admin

$ k config use-context 60099@internal.users
Switched to context "60099@internal.users".
```

- 접속 테스트
  - 인증(Authentication)은 성공
    - API 서버가 인증서를 받아들이고 사용자를 60099@internal.users로 인식(401)
  - 인가(Authorization)는 실패
    - 이 사용자에게 RBAC 권한을 하나도 안 줬으니 Forbidden이 정상(403)

```bash
$ k get ns # fails because no permissions, but shows the correct username returned
Error from server (Forbidden): namespaces is forbidden: User "60099@internal.users" cannot list resource "namespaces" in API group "" at the cluster scope
```

## CertificateSigningRequests sign via API

여기서는 먼저 CSR을 생성한 다음, K8s API를 사용해 서명합니다.
여기서의 목적은 K8s와 통신할 수 있는 새로운 "user"를 만드는 것입니다.
이를 위해 이제:

1. `60099@internal.users`라는 이름의 user를 위해 `/root/60099.key`에 새 KEY를 생성하세요.
2. 해당 KEY에 대한 CSR을 `/root/60099.csr`에 생성하세요.

```bash
$ openssl genrsa -out 60099.key 2048

$ ls
60099.key  filesystem

$ openssl req -new -key 60099.key -out 60099.csr
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [AU]:
State or Province Name (full name) [Some-State]:
Locality Name (eg, city) []:
Organization Name (eg, company) [Internet Widgits Pty Ltd]:
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:60099@internal.users
Email Address []:60099@internal.users

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
```

`/root/60099.csr`을 API로 보내는 `60099@internal.users`라는 이름의 K8s CertificateSigningRequest 리소스를 생성하세요.
K8s API가 CertificateSigningRequest에 서명하도록 하세요.
CRT 파일을 `/root/60099.crt`로 다운로드하세요.
이 CRT를 사용해 K8s에 연결하는 `60099@internal.users`라는 이름의 새로운 `kubectl` context를 생성하세요.

```yaml
# CertificateSigningRequest Template
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: { { NAME } } # ADD
spec:
  groups:
    - system:authenticated
  request: { { BASE_64_ENCODED_CSR } } # ADD
  signerName: kubernetes.io/kube-apiserver-client
  usages:
    - client auth
```

```bash
$ cat 60099.csr | base64 -w 0
LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0KTUlJQ3p6Q0NBYmNDQVFBd2dZa3hDekFKQmdOVkJBWVRBa0ZWTVJNd0VRWURWUVFJREFwVGIyMWxMVk4wWVhSbApNU0V3SHdZRFZRUUtEQmhKYm5SbGNtNWxkQ0JYYVdSbmFYUnpJRkIwZVNCTWRHUXhIVEFiQmdOVkJBTU1GRFl3Ck1EazVRR2x1ZEdWeWJtRnNMblZ6WlhKek1TTXdJUVlKS29aSWh2Y05BUWtCRmhRMk1EQTVPVUJwYm5SbGNtNWgKYkM1MWMyVnljekNDQVNJd0RRWUpLb1pJaHZjTkFRRUJCUUFEZ2dFUEFEQ0NBUW9DZ2dFQkFNQjgraWl2bndlTQpoaFVKcDNwNEM5R0o4b016NzI0TVBPWXIyVm0raCtxM011SjFiN1F5WlRHQlIzejluNjVVdmN4ajdHVjBCY3pyCkh6b1F0c3lCZmNKQzhQSEorZXhhaXhXVUxKczJ2bDNtdCtsb0VYRW5jaVM5L0s0cW42STFJdG9XdVJqUEhoLzAKZlEycXFsQVJpZWxYQjZjOUx4NDk5VDYrNDN6YncyQTVUc1BFWFk4eGlJekg0SnRiUUczSDRybUpYWnR0NVJibwpXZ2F1S05NN3BUQkRFUm83S0FZQXhLVlZiQmJzQ0xZdk4weDM4M1loaTFNQngvUGRCMENJY1ZsZWZ6ZTN6WU1FCnZZQlFaQ1FaSS9QV3VYNE5sVkxmT0F4L25wT1Q4QjM3Q3FQbXFFOGdBVjE0RGpFcHRCSlZJUVZHWWhwczdBNkUKRUpUdkdXVHVzek1DQXdFQUFhQUFNQTBHQ1NxR1NJYjNEUUVCQ3dVQUE0SUJBUUEvRGdMN1JSZFZLVHVRL1FDUAplYm12bXFvandDL1VsRHhGLzFrb1oydmRNREVYUDlTL1AzUDE1TW5DMkdPZy9JMjBlc1V4TS84VmwyRkZhM0VkCjZiTDA2V3d6QWhta29Id1U3N3J6ajlZUVk3OXpyNjJGRU9sKyt1eWZuYVZ2TzNzcEJnR3g3ei8zUVlsMnVBcDMKeHd5Mk91Nzl2WXpvdnRJSWtzSHJJK3VMUFZ5RjRBbTAvUnVmcjUyQnRxaUt5TjZIaFpsalg5NTQzek52c0ViUgp4cmVnWWdMY2djci9NeVRuN2w2cW5meFJWa0ZRYU5reHRmYnJRc0tBNEg1NGhKYVp6NElVdktyTjBTd2k1VFMrCkdHMFlGNGFhUjNQc2VUKzJ0NSs0NCt2S2VuM1IvN0dVRElhOTRPaGVhSU5wazRzSkdVbnZxUzd3bVlnTE9ZWVcKWG1vawotLS0tLUVORCBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0K
$ vi csr.yaml
```

```yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: 60099@internal.users # ADD
spec:
  groups:
    - system:authenticated
  request: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0KTUlJQ3p6Q0NBYmNDQVFBd2dZa3hDekFKQmdOVkJBWVRBa0ZWTVJNd0VRWURWUVFJREFwVGIyMWxMVk4wWVhSbApNU0V3SHdZRFZRUUtEQmhKYm5SbGNtNWxkQ0JYYVdSbmFYUnpJRkIwZVNCTWRHUXhIVEFiQmdOVkJBTU1GRFl3Ck1EazVRR2x1ZEdWeWJtRnNMblZ6WlhKek1TTXdJUVlKS29aSWh2Y05BUWtCRmhRMk1EQTVPVUJwYm5SbGNtNWgKYkM1MWMyVnljekNDQVNJd0RRWUpLb1pJaHZjTkFRRUJCUUFEZ2dFUEFEQ0NBUW9DZ2dFQkFNQjgraWl2bndlTQpoaFVKcDNwNEM5R0o4b016NzI0TVBPWXIyVm0raCtxM011SjFiN1F5WlRHQlIzejluNjVVdmN4ajdHVjBCY3pyCkh6b1F0c3lCZmNKQzhQSEorZXhhaXhXVUxKczJ2bDNtdCtsb0VYRW5jaVM5L0s0cW42STFJdG9XdVJqUEhoLzAKZlEycXFsQVJpZWxYQjZjOUx4NDk5VDYrNDN6YncyQTVUc1BFWFk4eGlJekg0SnRiUUczSDRybUpYWnR0NVJibwpXZ2F1S05NN3BUQkRFUm83S0FZQXhLVlZiQmJzQ0xZdk4weDM4M1loaTFNQngvUGRCMENJY1ZsZWZ6ZTN6WU1FCnZZQlFaQ1FaSS9QV3VYNE5sVkxmT0F4L25wT1Q4QjM3Q3FQbXFFOGdBVjE0RGpFcHRCSlZJUVZHWWhwczdBNkUKRUpUdkdXVHVzek1DQXdFQUFhQUFNQTBHQ1NxR1NJYjNEUUVCQ3dVQUE0SUJBUUEvRGdMN1JSZFZLVHVRL1FDUAplYm12bXFvandDL1VsRHhGLzFrb1oydmRNREVYUDlTL1AzUDE1TW5DMkdPZy9JMjBlc1V4TS84VmwyRkZhM0VkCjZiTDA2V3d6QWhta29Id1U3N3J6ajlZUVk3OXpyNjJGRU9sKyt1eWZuYVZ2TzNzcEJnR3g3ei8zUVlsMnVBcDMKeHd5Mk91Nzl2WXpvdnRJSWtzSHJJK3VMUFZ5RjRBbTAvUnVmcjUyQnRxaUt5TjZIaFpsalg5NTQzek52c0ViUgp4cmVnWWdMY2djci9NeVRuN2w2cW5meFJWa0ZRYU5reHRmYnJRc0tBNEg1NGhKYVp6NElVdktyTjBTd2k1VFMrCkdHMFlGNGFhUjNQc2VUKzJ0NSs0NCt2S2VuM1IvN0dVRElhOTRPaGVhSU5wazRzSkdVbnZxUzd3bVlnTE9ZWVcKWG1vawotLS0tLUVORCBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0K # ADD
  signerName: kubernetes.io/kube-apiserver-client
  usages:
    - client auth
```

```bash
$ k apply -f csr.yaml
certificatesigningrequest.certificates.k8s.io/60099@internal.users created

$ k get csr
NAME                   AGE   SIGNERNAME                                    REQUESTOR                  REQUESTEDDURATION   CONDITION
60099@internal.users   24s   kubernetes.io/kube-apiserver-client           kubernetes-admin           <none>              Pending

# k8s가 승인(API)
$ k certificate approve 60099@internal.users
certificatesigningrequest.certificates.k8s.io/60099@internal.users approved
$ k get csr
NAME                   AGE   SIGNERNAME                                    REQUESTOR                  REQUESTEDDURATION   CONDITION
60099@internal.users   53s   kubernetes.io/kube-apiserver-client           kubernetes-admin           <none>              Approved,Issued


$ k get csr 60099@internal.users -ojsonpath="{.status.certificate}" | base64 -d > 60099.crt

$ cat 60099.crt
-----BEGIN CERTIFICATE-----
MIIDSjCCAjKgAwIBAgIRAKXCz0F1NLG7HRiYUgLgUAcwDQYJKoZIhvcNAQELBQAw
FTETMBEGA1UEAxMKa3ViZXJuZXRlczAeFw0yNjEwMDQxMzMzMjJaFw0yNzEwMDQx
MzMzMjJaMGQxCzAJBgNVBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYD
VQQKExhJbnRlcm5ldCBXaWRnaXRzIFB0eSBMdGQxHTAbBgNVBAMMFDYwMDk5QGlu
dGVybmFsLnVzZXJzMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAwHz6
KK+fB4yGFQmnengL0YnygzPvbgw85ivZWb6H6rcy4nVvtDJlMYFHfP2frlS9zGPs
ZXQFzOsfOhC2zIF9wkLw8cn57FqLFZQsmza+Xea36WgRcSdyJL38riqfojUi2ha5
GM8eH/R9DaqqUBGJ6VcHpz0vHj31Pr7jfNvDYDlOw8RdjzGIjMfgm1tAbcfiuYld
m23lFuhaBq4o0zulMEMRGjsoBgDEpVVsFuwIti83THfzdiGLUwHH890HQIhxWV5/
N7fNgwS9gFBkJBkj89a5fg2VUt84DH+ek5PwHfsKo+aoTyABXXgOMSm0ElUhBUZi
GmzsDoQQlO8ZZO6zMwIDAQABo0YwRDATBgNVHSUEDDAKBggrBgEFBQcDAjAMBgNV
HRMBAf8EAjAAMB8GA1UdIwQYMBaAFA6dCRJZCQMsq1KoliQ8SReKF6yjMA0GCSqG
SIb3DQEBCwUAA4IBAQAU7n0Zv3RVFRo/Dx9D6/TE69BZbhIcdOYvPIuGEW6So84A
j+agwBknKKXc+af8rULdDCAeGhijGNi3VNzvqMzgVZMFKsLHNls5RwFSVmWb80Uu
HCLH/B0fIfrvIpqMVZqHRFhRGPVoleOCa34bztevRFj15MwXqhnyWi3zqchoHCzN
G/QPA2Non9wYgmKoe/h23g9Zw6OoS2SacrJgA0Opp8Y2of/NWnDdVeOaNVwmyA1E
UubMEHtBTaxrBSB4seu6sEbOTAAeZyWQVy2RS6menN23b5bDvdkQmb1DtAqPyYnv
ySGC8CVbrY16HMrp042A7cK4Vz+RyukmuL1YYQVd
-----END CERTIFICATE-----
```

- CRT 사용

```bash
$ k config set-credentials 60099@internal.users --client-key=60099.key --client-certificate=60099.crt
User "60099@internal.users" set.

$ k config set-context 60099@internal.users --cluster=kubernetes --user=60099@internal.users
Context "60099@internal.users" created.

$ k config get-contexts
CURRENT   NAME                          CLUSTER      AUTHINFO               NAMESPACE
          60099@internal.users          kubernetes   60099@internal.users
*         kubernetes-admin@kubernetes   kubernetes   kubernetes-admin

$ k config use-context 60099@internal.users
Switched to context "60099@internal.users".

$ k get ns # fails because no permissions, but shows the correct username returned
Error from server (Forbidden): namespaces is forbidden: User "60099@internal.users" cannot list resource "namespaces" in API group "" at the cluster scope
```

- 실무에서는 CA 개인키를 직접 다루지 않는 API 방식이 더 안전하고 승인 이력도 남아 권장됨

## Cluster Hardening - Exercise caution in using ServiceAccounts

### ServiceAccount Token Mounting

1. 설정 파일 `/opt/ks/pod-one.yaml`을 수정하여 해당 Pod에 ServiceAccount 토큰이 마운트되지 않도록 비활성화하세요.
2. 수정한 파일 `/opt/ks/pod-one.yaml`을 `one` 네임스페이스에 적용하세요.
3. ServiceAccount 토큰이 Pod에 마운트되지 않았는지 검증하세요.

```yaml
# /opt/ks/pod-one.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-one
  namespace: one
spec:
  serviceAccountName: custom
  automountServiceAccountToken: false # Add
  containers:
    - name: webserver
      image: nginx:1.19.6-alpine
      ports:
        - containerPort: 80
```

```bash
$ k apply -f /opt/ks/pod-one.yaml -n one
pod/pod-one created

$ k get pods -n one
NAME      READY   STATUS    RESTARTS   AGE
pod-one   1/1     Running   0          6s

# pod 내부에서 확인
$ k exec -it -n one pod-one -- sh
/ # mount | grep -i serviceaccount
```

1. `two` 네임스페이스의 `default` ServiceAccount를 수정하여, 이를 사용하는 모든 Pod가 기본적으로 해당 토큰을 마운트하지 않도록 하세요.
2. Pod 설정 파일 `/opt/ks/pod-two.yaml`을 `two` 네임스페이스에 적용하세요.
3. ServiceAccount 토큰이 Pod에 마운트되지 않았는지 검증하세요.

```bash
$ k get sa -n two
NAME      AGE
default   8m32s

$ k edit sa -n two
```

```yaml
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: v1
kind: ServiceAccount
metadata:
  creationTimestamp: "2026-10-05T07:57:56Z"
  name: default
  namespace: two
  resourceVersion: "5715"
  uid: b5d1abc3-caec-4619-906f-ff5a19414d4b
automountServiceAccountToken: false
```

```bash
$ k get sa -n two -o yaml
apiVersion: v1
items:
- apiVersion: v1
  automountServiceAccountToken: false
  kind: ServiceAccount
  metadata:
    creationTimestamp: "2026-10-05T07:57:56Z"
    name: default
    namespace: two
...
$ cat /opt/ks/pod-two.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-two
  namespace: two
spec:
  containers:
  - name: webserver
    image: nginx:1.19.6-alpine
    ports:
    - containerPort: 80

$ k apply -f /opt/ks/pod-two.yaml
pod/pod-two created

$ k exec -it -n two pod-two -- sh
/ # mount | grep -i serviceaccount
```

## Cluster Hardening - Restrict API Access

### apiserver Crash

여기서의 아이디어는 Apiserver를 여러 가지 방식으로 잘못 설정한 다음, 오류가 기록될 수 있는 로그 위치들을 확인해보는 것임.
Apiserver가 다시 올라오지 않는 상황에 매우 익숙해져야 함.
Apiserver 매니페스트에 `--this-is-very-wrong`이라는 새 인자를 추가하여 설정함.
Pod가 다시 올라오는지, 그리고 이로 인해 어떤 로그가 남는지 확인함.
Apiserver를 다시 정상으로 복구함.

```bash
# 원본 파일 백업
$ cp /etc/kubernetes/manifests/kube-apiserver.yaml ~

$ grep -i -B2 wrong kube-apiserver.yaml
  - command:
    - kube-apiserver
    - --this-is-very-wrong

$ cat /var/log/pods/kube-system_kube-apiserver-controlplane_c130c47187dfe5e4eeeeff210327ba6e/kube-apiserver/4.log
2026-10-10T05:52:32.583924844Z stderr F Error: unknown flag: --this-is-very-wrong

$ k get pods -n kube-system
E1010 05:54:30.830479    6225 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://172.30.1.2:6443/api?timeout=32s\": dial tcp 172.30.1.2:6443: connect: connection refused"

# 원복 파일로 복구
$ cp ~/kube-apiserver.yaml /etc/kubernetes/manifests/

$ kubectl get pods -n kube-system
```

기존 Apiserver 매니페스트의 인자를 `--etcd-servers=this-is-very-wrong`으로 변경함.
`/var` 아래의 어떤 것도 사용하지 않고 로그가 무엇이라고 말하는지 확인함.
Apiserver를 다시 정상으로 복구함.

```bash

# 확인 및 복구
$ cat /var/log/pods/kube-system_kube-apiserver-controlplane_2ebad3b5d3275ca963796567310f02a3/kube-apiserver/4.log | grep -i wrong
2026-10-10T06:04:14.693519979Z stderr F W1010 06:04:14.693481       1 logging.go:55] [core] [Channel #1 SubChannel #3]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"

# 이전 pod 로그가 아직 살아있음
# kube-system_kube-apiserver-controlplane_[POD UID]/
$ ls /var/log/pods/kube-system_kube-apiserver-controlplane_
kube-system_kube-apiserver-controlplane_1353433a429ac874f96c45a61f16da4e/
kube-system_kube-apiserver-controlplane_2ebad3b5d3275ca963796567310f02a3/

# pod UID 확인하는 방법
# pod PID
$ crictl pods --name kube-apiserver
POD ID              CREATED             STATE               NAME                          NAMESPACE           ATTEMPT             RUNTIME
b43ef9c28fc4a       12 minutes ago      Ready               kube-apiserver-controlplane   kube-system         0                   (default)

$ crictl inspectp b43ef9c28fc4a | grep -w "uid"
"uid": "2ebad3b5d3275ca963796567310f02a3"

$ ls -l /var/log/pods/ | grep -i 2ebad3b5d3275ca963796567310f02a3
drwxr-xr-x 3 root root 4096 Oct 10 06:09 kube-system_kube-apiserver-controlplane_2ebad3b5d3275ca963796567310f02a3

$ cat /var/log/pods/kube-system_kube-apiserver-controlplane_2ebad3b5d3275ca963796567310f02a3/kube-apiserver/7.log | grep -i wrong
2026-10-10T06:22:50.956337584Z stderr F W1010 06:22:50.956103       1 logging.go:55] [core] [Channel #1 SubChannel #4]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"
```

## Apiserver Misconfigured

kube-apiserver가 실행되고 있지 않음. `/etc/kubernetes/manifests/kube-apiserver.yaml`의 static Pod 매니페스트가 3곳에서 잘못 설정되어 있음.
3개의 오류를 모두 찾아서 수정하여 kube-apiserver가 정상적으로 시작되도록 함.
유용한 로그 위치:

- `/var/log/pods`
- `/var/log/containers`
- `crictl ps` 및 `crictl logs`
- `journalctl -u kubelet`

```bash
# 1. 컨테이너가 생성되었는지 확인
$ crictl ps -a | grep kube-apiserver # 컨테이너 없음

$ pwd
/var/log/pods/kube-system_kube-apiserver-controlplane_1353433a429ac874f96c45a61f16da4e/kube-apiserver

$ ls # 로그 없음

# 2. 컨테이너가 아예 없으면 (YAML 문법 오류 등)
journalctl -u kubelet --no-pager | grep -i apiserver | tail -n 20

# 2-A. 컨테이너가 있으면 로그 확인 (Exited 포함)
crictl logs <컨테이너ID> 2>&1 | tail -n 20

```

- kubelet 로그 확인

```bash
$ journalctl -u kubelet.service --no-pager | grep -i kube-api | tail -n 20
# api-server가 죽어서 생긴 로그로 원인이 되지 않음
Oct 10 07:08:39 controlplane kubelet[2012]: E1010 07:08:39.903774    2012 mirror_client.go:139] "Failed deleting a mirror pod" err="Delete \"https://172.30.1.2:6443/api/v1/namespaces/kube-system/pods/kube-apiserver-controlplane\": dial tcp 172.30.1.2:6443: connect: connection refused" pod="kube-system/kube-apiserver-controlplane"
...

# api-server.yaml 4번째 줄에 오타 수정
Oct 10 07:08:49 controlplane kubelet[2012]: E1010 07:08:49.796918    2012 file.go:187] "Could not process manifest file" err="/etc/kubernetes/manifests/kube-apiserver.yaml: couldn't parse as pod(yaml: line 4: could not find expected ':'), please check config file" path="/etc/kubernetes/manifests/kube-apiserver.yaml"

$ journalctl -u kubelet.service --no-pager | grep -i kube-api | tail -n 20

# I1010 : Info 수준의 로그
Oct 10 07:12:46 controlplane kubelet[6492]: I1010 07:12:46.777316    6492 reconciler_common.go:251] "operationExecutor.VerifyControllerAttachedVolume started for volume \"etc-ca-certificates\" (UniqueName: \"kubernetes.io/host-path/d14f29a1aabee5555f4951a0fb77a3ca-etc-ca-certificates\") pod \"kube-apiserver-controlplane\" (UID: \"d14f29a1aabee5555f4951a0fb77a3ca\") " pod="kube-system/kube-apiserver-controlplane"

# E1010 : Error 수준의 로그
Oct 10 07:18:05 controlplane kubelet[6492]: E1010 07:18:05.078471    6492 pod_workers.go:1324] "Error syncing pod, skipping" err="failed to \"StartContainer\" for \"kube-apiserver\" with CrashLoopBackOff: \"back-off 5m0s restarting failed container=kube-apiserver pod=kube-apiserver-controlplane_kube-system(d14f29a1aabee5555f4951a0fb77a3ca)\"" pod="kube-system/kube-apiserver-controlplane" podUID="d14f29a1aabee5555f4951a0fb77a3ca

# pod 생성 확인
$ crictl ps -a | grep -i kube-apiserver
4090412d5dbfe       6f9eeb0cff981       15 seconds ago      Exited              kube-apiserver            8                   8113be9c3a708       kube-apiserver-controlplane               kube-system

# 파드 로그 확인
$ cat /var/log/pods/kube-system_kube-apiserver-controlplane_d14f29a1aabee5555f4951a0fb77a3ca/kube-apiserver/8.log
2026-10-10T07:23:10.498266635Z stderr F Error: unknown flag: --authorization-mode-wrong

$ grep -i 'authorization-mode' /etc/kubernetes/manifests/kube-apiserver.yaml
    - --authorization-mode=Node,RBAC

# 최신의 파드 로그 확인
$ ls -ltd /var/log/pods/kube-system_kube-apiserver-controlplane_*
drwxr-xr-x 3 root root 4096 Oct 10 07:27 /var/log/pods/kube-system_kube-apiserver-controlplane_31b5450c49a061d4686f95e92e0aa2b6
drwxr-xr-x 3 root root 4096 Oct 10 07:12 /var/log/pods/kube-system_kube-apiserver-controlplane_d14f29a1aabee5555f4951a0fb77a3ca

cat /var/log/pods/kube-system_kube-apiserver-controlplane_31b5450c49a061d4686f95e92e0aa2b6/kube-apiserver/3.log
2026-10-10T07:28:28.172805502Z stderr F I1010 07:28:28.172679       1 options.go:263] external host was not specified, using 172.30.1.2
2026-10-10T07:28:28.17447968Z stderr F I1010 07:28:28.174412       1 server.go:150] Version: v1.35.1
2026-10-10T07:28:28.174536467Z stderr F I1010 07:28:28.174523       1 server.go:152] "Golang settings" GOGC="" GOMAXPROCS="" GOTRACEBACK=""
2026-10-10T07:28:28.174843063Z stderr F E1010 07:28:28.174816       1 run.go:72] "command failed" err="open /etc/kubernetes/pki/apiserver-wrong.crt: no such file or directory"

# 인증서 확인
ls /etc/kubernetes/pki/apiserver*
/etc/kubernetes/pki/apiserver-etcd-client.crt
/etc/kubernetes/pki/apiserver-etcd-client.key
/etc/kubernetes/pki/apiserver-kubelet-client.crt
/etc/kubernetes/pki/apiserver-kubelet-client.key
/etc/kubernetes/pki/apiserver.crt
/etc/kubernetes/pki/apiserver.key

# 수정
$ grep -i 'tls-cert-file' /etc/kubernetes/manifests/kube-apiserver.yaml

    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt

# kube-apiserver 실행 확인
$ crictl ps | grep -i api
8b1c6b4d7babc       6f9eeb0cff981       4 minutes ago       Running             kube-apiserver            0                   78a1c6f48155c       kube-apiserver-controlplane
```

## Apiserver NodeRestriction

`node01`의 Kubelet은 `node-restriction.kubernetes.io/*`로 시작하는 Node 레이블을 설정할 수 없어야 함.
현재는 이것이 제한되어 있지 않음을 확인하기 위해, `node01` Node에서 `node01` Node로 `node-restriction.kubernetes.io/one=123` 레이블을 추가해봄.

```bash
$ ssh node01
# node01 kubelet의 클라이언트 인증서가 들어있음(system:node:node01 신분)
$ export KUBECONFIG=/etc/kubernetes/kubelet.conf
$ k label node node01 node-restriction.kubernetes.io/one=123
node/node01 labeled
```

> node-restriction.kubernetes.io/\*
> = 스케줄링 격리를 위해 관리자만 설정할 수 있게 예약된 접두사
> = kubelet(침해 가능성이 있는 주체)이 스스로 "나는 신뢰할 만한 노드"라고 주장하지 못하게 막는 장치

NodeRestriction Admission Controller를 활성화하고 문제가 사라졌는지 확인함.
`node01` Node에서 `node01` Node로 `node-restriction.kubernetes.io/two=123` 레이블을 추가해봄.

```bash
# controlplane으로 돌아가기
$ exit

$ grep -i noderestriction /etc/kubernetes/manifests/kube-apiserver.yaml
    - --enable-admission-plugins=NodeRestriction

# kube-apiserver 재시작되었는지 확인
$ crictl ps
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                       NAMESPACE
08ccd4fb3c81e       6f9eeb0cff981       11 seconds ago      Running             kube-apiserver            0                   c08676cb6bc0d       kube-apiserver-controlplane               kube-system

$ ssh node01
$ export KUBECONFIG=/etc/kubernetes/kubelet.conf

# node-restriction.kubernetes.io/* 은 관리자 전용 접두사
$ kubectl label node node01 node-restriction.kubernetes.io/two=123
Error from server (Forbidden): nodes "node01" is forbidden: is not allowed to modify labels: node-restriction.kubernetes.io/two

# 일반 레이블이지만 다른 노드에 설정 불가능
$ k label node controlplane killercoda/two=123 # restricted by default on different node

# 일반 레이블이고 자기 노드이므로 설정 가능
$ k label node node01 test/two=123 # works because not restricted
node/node01 labeled
```

# Cluster Hardening - Exercise caution in using ServiceAccounts

## ServiceAccount Token Mounting

1. 설정 파일 `/opt/ks/pod-one.yaml`을 수정하여 해당 Pod에 ServiceAccount 토큰이 마운트되지 않도록 비활성화하세요.
2. 수정한 파일 `/opt/ks/pod-one.yaml`을 `one` 네임스페이스에 적용하세요.
3. ServiceAccount 토큰이 Pod에 마운트되지 않았는지 검증하세요.

```yaml
# /opt/ks/pod-one.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-one
  namespace: one
spec:
  serviceAccountName: custom
  automountServiceAccountToken: false # Add
  containers:
    - name: webserver
      image: nginx:1.19.6-alpine
      ports:
        - containerPort: 80
```

```bash
$ k apply -f /opt/ks/pod-one.yaml -n one
pod/pod-one created

$ k get pods -n one
NAME      READY   STATUS    RESTARTS   AGE
pod-one   1/1     Running   0          6s

# pod 내부에서 확인
$ k exec -it -n one pod-one -- sh
/ # mount | grep -i serviceaccount
```

1. `two` 네임스페이스의 `default` ServiceAccount를 수정하여, 이를 사용하는 모든 Pod가 기본적으로 해당 토큰을 마운트하지 않도록 하세요.
2. Pod 설정 파일 `/opt/ks/pod-two.yaml`을 `two` 네임스페이스에 적용하세요.
3. ServiceAccount 토큰이 Pod에 마운트되지 않았는지 검증하세요.

```bash
$ k get sa -n two
NAME      AGE
default   8m32s

$ k edit sa -n two
```

```yaml
# Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
apiVersion: v1
kind: ServiceAccount
metadata:
  creationTimestamp: "2026-10-05T07:57:56Z"
  name: default
  namespace: two
  resourceVersion: "5715"
  uid: b5d1abc3-caec-4619-906f-ff5a19414d4b
automountServiceAccountToken: false
```

```bash
$ k get sa -n two -o yaml
apiVersion: v1
items:
- apiVersion: v1
  automountServiceAccountToken: false
  kind: ServiceAccount
  metadata:
    creationTimestamp: "2026-10-05T07:57:56Z"
    name: default
    namespace: two
...
$ cat /opt/ks/pod-two.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-two
  namespace: two
spec:
  containers:
  - name: webserver
    image: nginx:1.19.6-alpine
    ports:
    - containerPort: 80

$ k apply -f /opt/ks/pod-two.yaml
pod/pod-two created

$ k exec -it -n two pod-two -- sh
/ # mount | grep -i serviceaccount
```

# Cluster Hardening - Restrict API Access

## apiserver-Crash

여기서의 아이디어는 Apiserver를 여러 가지 방식으로 잘못 설정한 다음, 오류가 기록될 수 있는 로그 위치들을 확인해보는 것임
Apiserver가 다시 올라오지 않는 상황에 매우 익숙해져야 함
Apiserver 매니페스트에 `--this-is-very-wrong`이라는 새 인자를 추가하여 설정함
Pod가 다시 올라오는지, 그리고 이로 인해 어떤 로그가 남는지 확인함
Apiserver를 다시 정상으로 복구함

```bash
# 백업
$ cp /etc/kubernetes/manifest/kube-apiserver.yaml ~

# 설정 변경
$ grep -C3 'this' /etc/kubernetes/manifests/kube-apiserver.yaml
  containers:
  - command:
    - kube-apiserver
    - --this-is-very-wrong # 추가
    - --advertise-address=172.30.1.2
    - --allow-privileged=true
    - --authorization-mode=Node,RBAC

$ ps -ef | grep kube-api
root        2241    2049  1 09:50 ?        00:02:38 kube-apiserver --advertise-address=172.30.1.2 --allow-privileged=true --authorization-mode=Node,RBAC --client-ca-file=/etc/kubernetes/pki/ca.crt --enable-admission-plugins=NodeRestriction --enable-bootstrap-token-auth=true --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key --etcd-servers=https://127.0.0.1:2379 --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key --requestheader-allowed-names=front-proxy-client --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt --requestheader-extra-headers-prefix=X-Remote-Extra- --requestheader-group-headers=X-Remote-Group --requestheader-username-headers=X-Remote-User --secure-port=6443 --service-account-issuer=https://kubernetes.default.svc.cluster.local --service-account-key-file=/etc/kubernetes/pki/sa.pub --service-account-signing-key-file=/etc/kubernetes/pki/sa.key --service-cluster-ip-range=10.96.0.0/12 --tls-cert-file=/etc/kubernetes/pki/apiserver.crt --tls-private-key-file=/etc/kubernetes/pki/apiserver.key

$ kill -9 2241

$ tail -f /var/log/pods/kube-system_kube-apiserver-controlplane_c130c47187dfe5e4eeeeff210327ba6e/kube-apiserver/3.log
2026-10-20T12:05:19.856403626Z stderr F Error: unknown flag: --this-is-very-wrong

# 원복
$ cp ~/kube-apiserver.yaml /etc/kubernetes/manifest/
```

## apiserver-Misconfigured

기존 Apiserver 매니페스트의 인자를 `--etcd-servers=this-is-very-wrong`으로 변경함.
`/var` 아래의 어떤 것도 사용하지 않고 로그가 무엇이라고 말하는지 확인함.
Apiserver를 다시 정상으로 복구함

```bash
$ grep -C2 'this' /etc/kubernetes/manifests/kube-apiserver.yaml
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=this-is-very-wrong
    - --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt
    - --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key

$ tail -n 3 /var/log/pods/kube-system_kube-apiserver-controlplane_2ebad3b5d3275ca963796567310f02a3/kube-apiserver/2.log
2026-10-20T12:17:03.568099889Z stderr F W1020 12:17:03.568000       1 logging.go:55] [core] [Channel #2 SubChannel #7]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"
2026-10-20T12:17:04.016946982Z stderr F W1020 12:17:04.016804       1 logging.go:55] [core] [Channel #1 SubChannel #5]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"
2026-10-20T12:17:08.378232613Z stderr F F1020 12:17:08.378125       1 instance.go:233] Error creating leases: error creating storage factory: context deadline exceeded

$ tail -n 3 /var/log/containers/kube-apiserver-controlplane_kube-system_kube-apiserver-3ed44e90dcf9cbdb4f9e9a5830d829a287a019404261a60aee27d81abc63f600.log
2026-10-20T12:17:50.965139014Z stderr F W1020 12:17:50.965035       1 logging.go:55] [core] [Channel #1 SubChannel #5]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"
2026-10-20T12:17:51.714372383Z stderr F W1020 12:17:51.714258       1 logging.go:55] [core] [Channel #3 SubChannel #9]grpc: addrConn.createTransport failed to connect to {Addr: "this-is-very-wrong", ServerName: "this-is-very-wrong", BalancerAttributes: {"<%!p(pickfirstleaf.managedByPickfirstKeyType={})>": "<%!p(bool=true)>" }}. Err: connection error: desc = "transport: Error while dialing: dial tcp: address this-is-very-wrong: missing port in address"
2026-10-20T12:17:55.139406525Z stderr F F1020 12:17:55.139093       1 instance.go:233] Error creating leases: error creating storage factory: context deadline exceeded

# log를 보기 위해 container id 확인
$ crictl ps -a --name kube-apiserver
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                           NAMESPACE
f3a93b7346eb8       6f9eeb0cff981       4 minutes ago       Exited              kube-apiserver      8                   831e32937b0f6       kube-apiserver-controlplane   kube-system

$ crictl logs --tail 10 f3a93b7346eb8
E1020 12:40:37.060344   10541 remote_runtime.go:657] "ContainerStatus from runtime service failed" err="rpc error: code = NotFound desc = an error occurred when try to find container \"f3a93b7346eb8\": not found" containerID="f3a93b7346eb8"
ERRO[0000] rpc error: code = NotFound desc = an error occurred when try to find container "f3a93b7346eb8": not found
```

## apiserver-node-restriction

Apiserver 매니페스트를 수정해서 잘못된 YAML을 추가함.

```yaml
예시:
apiVersionTHIS IS VERY ::::: WRONG v1
kind: Pod
metadata:
```

로그가 무엇이라고 말하는지 확인하고 다시 고침.
Apiserver를 다시 정상으로 복구함.

```bash
$ grep -A2  'THIS' /etc/kubernetes/manifests/kube-apiserver.yaml
apiVersionTHIS IS VERY ::::: WRONG
kind: Pod
metadata:

$ ps -ef | grep api
root       10693   10644  2 12:41 ?        00:00:05 kube-apiserver --advertise-address=172.30.1.2 --allow-privileged=true --authorization-mode=Node,RBAC --client-ca-file=/etc/kubernetes/pki/ca.crt --enable-admission-plugins=NodeRestriction --enable-bootstrap-token-auth=true --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key --etcd-servers=https://127.0.0.1:2379 --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key --requestheader-allowed-names=front-proxy-client --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt --requestheader-extra-headers-prefix=X-Remote-Extra- --requestheader-group-headers=X-Remote-Group --requestheader-username-headers=X-Remote-User --secure-port=6443 --service-account-issuer=https://kubernetes.default.svc.cluster.local --service-account-key-file=/etc/kubernetes/pki/sa.pub --service-account-signing-key-file=/etc/kubernetes/pki/sa.key --service-cluster-ip-range=10.96.0.0/12 --tls-cert-file=/etc/kubernetes/pki/apiserver.crt --tls-private-key-file=/etc/kubernetes/pki/apiserver.key

$ kill -9 10693

# kube-apiserver 가 없음
$ crictl ps -a --name kube-apiserver
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD                 NAMESPACE

# exit된 kube-apiserver가 없다보니 로그도 사라짐
$ ls /var/log/pods/
kube-system_cilium-envoy-gvf26_ad55cb46-9f03-4e4c-9d5e-90dd5cfc0cbc/
kube-system_cilium-hsqz7_7e09878d-9554-46ec-a973-c41c2cc268f3/
kube-system_cilium-operator-78cc4f8d5c-879hn_965a9977-ca3d-44bc-af83-903a047f28e6/
kube-system_coredns-5f68d5bd7f-9z7t2_7ff7d31e-b441-4532-8fe1-4e8a22998708/
kube-system_coredns-5f68d5bd7f-qxc25_66fba616-2fd4-48a0-842b-2d9b522c4a7d/
kube-system_etcd-controlplane_e9372758075579e63217f5b050ad88f3/
kube-system_kube-controller-manager-controlplane_9558a8794fd8531b32223b3190c0423c/
kube-system_kube-scheduler-controlplane_99f727e1f9eff311e4b8b8637ae53fda/
local-path-storage_local-path-provisioner-644f8b49d7-tqvt5_ab796d36-b41a-40a9-b5f8-681042060ab7/

$ ls /var/log/pods/ | grep api

$ ls /var/log/containers/ | grep -i api

$ tail -f /var/log/syslog | grep -i kube-apiserver
...
# kube-apiserver.yaml 매니페스트에서 apiVersion이 잘못되었다는 로그
2026-10-20T12:50:18.162761+00:00 controlplane kubelet[10609]: E1020 12:50:18.162457   10609 file.go:187] "Could not process manifest file" err="/etc/kubernetes/manifests/kube-apiserver.yaml: couldn't parse as pod(Object 'apiVersion' is missing in '{\"apiVersionTHIS IS VERY ::::\":\"WRONG\",\"kind\":\"Pod\",\"metadata\":{\"annotations\":{\"kubeadm.kubernetes.io/kube-apiserver.advertise-address.endpoint\":\"172.30.1.2:6443\"},\"labels\":{\"component\":\"kube-apiserver\",\"tier\":\"control-plane\"},\"name\":\"kube-apiserver\",\"namespace\":\"kube-system\"},\"spec\":{\"containers\":[{\"command\":[\"kube-apiserver\",\"--advertise-address=172.30.1.2\",\"--allow-privileged=true\",\"--authorization-mode=Node,RBAC\",\"--client-ca-file=/etc/kubernetes/pki/ca.crt\",\"--enable-admission-plugins=NodeRestriction\",\"--enable-bootstrap-token-auth=true\",\"--etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt\",\"--etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt\",\"--etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key\",\"--etcd-servers=https://127.0.0.1:2379\",\"--kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt\",\"--kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key\",\"--kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname\",\"--proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt\",\"--proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key\",\"--requestheader-allowed-names=front-proxy-client\",\"--requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt\",\"--requestheader-extra-headers-prefix=X-Remote-Extra-\",\"--requestheader-group-headers=X-Remote-Group\",\"--requestheader-username-headers=X-Remote-User\",\"--secure-port=6443\",\"--service-account-issuer=https://kubernetes.default.svc.cluster.local\",\"--service-account-key-file=/etc/kubernetes/pki/sa.pub\",\"--service-account-signing-key-file=/etc/kubernetes/pki/sa.key\",\"--service-cluster-ip-range=10.96.0.0/12\",\"--tls-cert-file=/etc/kubernetes/pki/apiserver.crt\",\"--tls-private-key-file=/etc/kubernetes/pki/apiserver.key\"],\"image\":\"registry.k8s.io/kube-apiserver:v1.35.1\",\"imagePullPolicy\":\"IfNotPresent\",\"livenessProbe\":{\"failureThreshold\":8,\"httpGet\":{\"host\":\"172.30.1.2\",\"path\":\"/livez\",\"port\":\"probe-port\",\"scheme\":\"HTTPS\"},\"initialDelaySeconds\":10,\"periodSeconds\":10,\"timeoutSeconds\":15},\"name\":\"kube-apiserver\",\"ports\":[{\"containerPort\":6443,\"name\":\"probe-port\",\"protocol\":\"TCP\"}],\"readinessProbe\":{\"failureThreshold\":3,\"httpGet\":{\"host\":\"172.30.1.2\",\"path\":\"/readyz\",\"port\":\"probe-port\",\"scheme\":\"HTTPS\"},\"periodSeconds\":1,\"timeoutSeconds\":15},\"resources\":{\"requests\":{\"cpu\":\"50m\"}},\"startupProbe\":{\"failureThreshold\":24,\"httpGet\":{\"host\":\"172.30.1.2\",\"path\":\"/livez\",\"port\":\"probe-port\",\"scheme\":\"HTTPS\"},\"initialDelaySeconds\":10,\"periodSeconds\":10,\"timeoutSeconds\":15},\"volumeMounts\":[{\"mountPath\":\"/etc/ssl/certs\",\"name\":\"ca-certs\",\"readOnly\":true},{\"mountPath\":\"/etc/ca-certificates\",\"name\":\"etc-ca-certificates\",\"readOnly\":true},{\"mountPath\":\"/etc/kubernetes/pki\",\"name\":\"k8s-certs\",\"readOnly\":true},{\"mountPath\":\"/usr/local/share/ca-certificates\",\"name\":\"usr-local-share-ca-certificates\",\"readOnly\":true},{\"mountPath\":\"/usr/share/ca-certificates\",\"name\":\"usr-share-ca-certificates\",\"readOnly\":true}]}],\"hostNetwork\":true,\"priority\":2000001000,\"priorityClassName\":\"system-node-critical\",\"securityContext\":{\"seccompProfile\":{\"type\":\"RuntimeDefault\"}},\"volumes\":[{\"hostPath\":{\"path\":\"/etc/ssl/certs\",\"type\":\"DirectoryOrCreate\"},\"name\":\"ca-certs\"},{\"hostPath\":{\"path\":\"/etc/ca-certificates\",\"type\":\"DirectoryOrCreate\"},\"name\":\"etc-ca-certificates\"},{\"hostPath\":{\"path\":\"/etc/kubernetes/pki\",\"type\":\"DirectoryOrCreate\"},\"name\":\"k8s-certs\"},{\"hostPath\":{\"path\":\"/usr/local/share/ca-certificates\",\"type\":\"DirectoryOrCreate\"},\"name\":\"usr-local-share-ca-certificates\"},{\"hostPath\":{\"path\":\"/usr/share/ca-certificates\",\"type\":\"DirectoryOrCreate\"},\"name\":\"usr-share-ca-certificates\"}]},\"status\":{}}'), please check config file" path="/etc/kubernetes/manifests/kube-apiserver.yaml"
...
```

# Microservice Vulnerabilities - Manage Kubernetes Secrets

## secret-pod-Access

1. `holy`라는 이름의 Secret을 생성하고, 내용은 `creditcard=1111222233334444`로 함.
2. `/opt/ks/secret-diver.yaml` 파일로부터 Secret을 생성함.

```bash
$ k create secret generic holy --from-literal creditcard=1111222233334444
secret/holy created

$ cat /opt/ks/secret-diver.yaml
apiVersion: v1
data:
  hosts: MTI3LjAuMC4xCWxvY2FsaG9zdAoxMjcuMC4xLjEJaG9zdDAxCgojIFRoZSBmb2xsb3dpbmcgbGluZXMgYXJlIGRlc2lyYWJsZSBmb3IgSVB2NiBjYXBhYmxlIGhvc3RzCjo6MSAgICAgbG9jYWxob3N0IGlwNi1sb2NhbGhvc3QgaXA2LWxvb3BiYWNrCmZmMDI6OjEgaXA2LWFsbG5vZGVzCmZmMDI6OjIgaXA2LWFsbHJvdXRlcnMKMTI3LjAuMC4xIGhvc3QwMQoxMjcuMC4wLjEgaG9zdDAxCjEyNy4wLjAuMSBob3N0MDEKMTI3LjAuMC4xIGNvbnRyb2xwbGFuZQoxNzIuMTcuMC4zNSBub2RlMDEKMTcyLjE3LjAuMjMgY29udHJvbHBsYW5lCg==
kind: Secret
metadata:
  name: diver

$ k apply -f /opt/ks/secret-diver.yaml
secret/diver created

$ k get secrets diver -o yaml
apiVersion: v1
data:
  hosts: MTI3LjAuMC4xCWxvY2FsaG9zdAoxMjcuMC4xLjEJaG9zdDAxCgojIFRoZSBmb2xsb3dpbmcgbGluZXMgYXJlIGRlc2lyYWJsZSBmb3IgSVB2NiBjYXBhYmxlIGhvc3RzCjo6MSAgICAgbG9jYWxob3N0IGlwNi1sb2NhbGhvc3QgaXA2LWxvb3BiYWNrCmZmMDI6OjEgaXA2LWFsbG5vZGVzCmZmMDI6OjIgaXA2LWFsbHJvdXRlcnMKMTI3LjAuMC4xIGhvc3QwMQoxMjcuMC4wLjEgaG9zdDAxCjEyNy4wLjAuMSBob3N0MDEKMTI3LjAuMC4xIGNvbnRyb2xwbGFuZQoxNzIuMTcuMC4zNSBub2RlMDEKMTcyLjE3LjAuMjMgY29udHJvbHBsYW5lCg==
kind: Secret
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"hosts":"MTI3LjAuMC4xCWxvY2FsaG9zdAoxMjcuMC4xLjEJaG9zdDAxCgojIFRoZSBmb2xsb3dpbmcgbGluZXMgYXJlIGRlc2lyYWJsZSBmb3IgSVB2NiBjYXBhYmxlIGhvc3RzCjo6MSAgICAgbG9jYWxob3N0IGlwNi1sb2NhbGhvc3QgaXA2LWxvb3BiYWNrCmZmMDI6OjEgaXA2LWFsbG5vZGVzCmZmMDI6OjIgaXA2LWFsbHJvdXRlcnMKMTI3LjAuMC4xIGhvc3QwMQoxMjcuMC4wLjEgaG9zdDAxCjEyNy4wLjAuMSBob3N0MDEKMTI3LjAuMC4xIGNvbnRyb2xwbGFuZQoxNzIuMTcuMC4zNSBub2RlMDEKMTcyLjE3LjAuMjMgY29udHJvbHBsYW5lCg=="},"kind":"Secret","metadata":{"annotations":{},"name":"diver","namespace":"default"}}
  creationTimestamp: "2026-10-24T15:01:35Z"
  name: diver
  namespace: default
  resourceVersion: "32144"
  uid: fa719117-2bbc-4a69-ba27-b8f2f2c72587
type: Opaque
```

1. 이미지가 `nginx`인 `pod1`이라는 이름의 Pod를 생성함.
2. Secret `holy`를 환경 변수 `HOLY`로 사용할 수 있게 함(Secret에 저장해둔 값을 Pod 안에서 $HOLY라는 이름으로 읽을 수 있게 만들라)
3. Secret `diver`를 볼륨으로 마운트함. 파일은 `/etc/diver/hosts` 경로에서 사용 가능해야 함.
4. 실행 중인 Pod에서 환경 변수와 볼륨 접근을 테스트함.

```bash
$ export dr="--dry-run=client -o yaml"
$ k run pod1 --image nginx $dr > pod1.yaml

$ $ cat pod1.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: pod1
  name: pod1
spec:
  volumes:
    - name: diver
      secret:
        secretName: diver
  containers:
  - image: nginx
    name: pod1
    env:
    - name: HOLY
      valueFrom:
        secretKeyRef:
          name: holy
          key: creditcard
    volumeMounts:
        - name: diver
          readOnly: true
          mountPath: "/etc/diver/"
          # "/etc/diver/hosts"로 작성 시 hosts가 "디렉토리"가 됨
          # diver Secret에 hosts 키가 있다는 전제로 "/etc/diver"가 맞음
```

```text
mountPath: /etc/diver/hosts  →  실제 파일: /etc/diver/hosts/hosts   (경로가 어긋남)
mountPath: /etc/diver        →  실제 파일: /etc/diver/hosts         (정답)
```

## secret-read-secrets

1. Namespace `one`에 생성된 `Opaque` 타입의 Secret들을 조회함.
2. `/opt/ks/one`이라는 새 파일을 만들고, base64 디코딩된 값들을 그 파일에 저장함. 각 값은 새 줄에 하나씩 저장해야 함.

```bash
$ k get secrets -n one s1 -o yaml
apiVersion: v1
data:
  data: c2VjcmV0
kind: Secret
metadata:
  creationTimestamp: "2026-10-25T11:28:41Z"
  name: s1
  namespace: one
  resourceVersion: "9463"
  uid: 29ad2e76-7a03-46ff-b751-71b729b8345b
type: Opaque

$ k get secrets -n one s1 -o jsonpath='{.data.data}'
c2VjcmV0

$ k get secrets -n one s1 -o jsonpath='{.data.data}' | base64 -d
secret

$ k get secrets -n one s2 -o yaml
apiVersion: v1
data:
  data: YWRtaW4=
kind: Secret
metadata:
  creationTimestamp: "2026-10-25T11:28:41Z"
  name: s2
  namespace: one
  resourceVersion: "9466"
  uid: 1f1a7e7f-d373-49ce-bf8f-52ae5b582ef1
type: Opaque

$ k get secrets -n one s2 -o jsonpath='{.data.data}'
YWRtaW4=

$ k get secrets -n one s2 -o jsonpath='{.data.data}' | base64 -d
admin

$ cat /opt/ks/one
secret
admin
```

1. Namespace `two`에 생성된 `Opaque` 타입의 Secret들을 조회함.
2. `/opt/ks/two`라는 새 파일을 만들고, base64 디코딩된 값들을 그 파일에 저장함. 각 값은 새 줄에 하나씩 저장해야 함.

```bash
$ k get secrets -n two -o yaml s3
apiVersion: v1
data:
  data: bmV3c2VjcmV0
kind: Secret
metadata:
  creationTimestamp: "2026-10-25T11:28:41Z"
  name: s3
  namespace: two
  resourceVersion: "9467"
  uid: 23e7904e-2053-4cdf-91e5-e1e599c0ac87
type: Opaque

$ k get secrets -n two s3 -o jsonpath='{.data.data}'
bmV3c2VjcmV0

$ k get secrets -n two s3 -o jsonpath='{.data.data}' | base64 -d
newsecret

$ k get secrets -n two s3 -o jsonpath='{.data.data}' | base64 -d > /opt/ks/two

$ cat /opt/ks/two
newsecret
```

## secret-serviceaccount-pod

Distribute Credentials Securely Using Secrets 페이지 참고

1. 새 Namespace `ns-secure`를 생성하고, 이후의 모든 작업을 그 안에서 수행함.
2. ServiceAccount `secret-manager`를 생성함.
3. 원하는 리터럴 내용으로 Secret `sec-a1`을 생성함.
4. 원하는 파일 내용(예: `/etc/hosts`)으로 Secret `sec-a2`를 생성함.

```bash
$ k create ns ns-secure
namespace/ns-secure created

$ k create sa -n ns-secure secret-manager
serviceaccount/secret-manager created

$ k create secret generic sec-a1 -n ns-secure --from-literal secret=test1
secret/sec-a1 created
root@controlplane:~$ k create secret generic sec-a2 -n ns-secure --from-file /etc/hosts
secret/sec-a2 created
```

1. Namespace `ns-secure`에 이미지 `httpd:alpine`을 사용하는 Pod `secret-manager`를 생성하며, 이 Pod는 새로 만든 ServiceAccount를 사용함.
2. Secret `sec-a1`을 환경 변수 `SEC_A1`으로 사용할 수 있게 함.
3. Secret `sec-a2`를 Pod 안의 `/etc/sec-a2` 경로에 읽기 전용으로 마운트함.
4. 솔루션이 제대로 동작했는지 검증함.

```bash
$ k run secret-manager -n ns-secure --image httpd:alpine $dr
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: secret-manager
  name: secret-manager
  namespace: ns-secure
spec:
  containers:
  - image: httpd:alpine
    name: secret-manager
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}

$ k run secret-manager -n ns-secure --image httpd:alpine $dr > secret-manager.yaml

$ cat secret-manager.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: secret-manager
  name: secret-manager
  namespace: ns-secure
spec:
  serviceAccountName: secret-manager
  volumes:
    - name: secret-volume
      secret:
        secretName: sec-a2
  containers:
  - image: httpd:alpine
    name: secret-manager
    env:
    - name: SEC_A1
      valueFrom:
        secretKeyRef:
          name: sec-a1
          key: secret
    volumeMounts:
      - name: secret-volume
        readOnly: true
        mountPath: "/etc/sec-a2"

$ k apply -f secret-manager.yaml
```

## secret-etcd-encryption

1. `/etc/kubernetes/etcd/ec.yaml` 경로에 `EncryptionConfiguration` 파일을 생성하고, apiserver가 이 파일을 사용하도록 설정함.
2. provider 중 하나는 `aesgcm` 타입이어야 하며, 비밀번호(키)는 `this-is-very-sec`으로 함. 새로 생성되는 모든 Secret은 이 provider로 암호화되어야 함.
3. provider 중 하나는 `identity`여야 하며, 기존에 암호화되지 않은 Secret도 계속 읽을 수 있게 함.

```bash
$ mkdir /etc/kubernetes/etcd

# $ echo "this-is-very-sec"      # 문자열 + 줄바꿈(\n)도 출력
# dGhpcy1pcy12ZXJ5LXNlYwo=

$ echo -n "this-is-very-sec"   # -n: 줄바꿈 없이 문자열만 출력
dGhpcy1pcy12ZXJ5LXNlYw==

$ cat /etc/kubernetes/etcd/ec.yaml
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources: # 암호화 대상 지정
      - secrets
    providers:
      - aesgcm: # 1번째 → 새 데이터는 이걸로 암호화
          keys:
            - name: key1
              secret: dGhpcy1pcy12ZXJ5LXNlYw==
      - identity: {}  # 2 번째 → 기존 평문 데이터를 읽기 위한 호환용(identity를 맨 위에 두면 암호화 비활성화와 동일하게 동작함)
```

kube-apiserver 수정

- `--encryption-provider-config`=<경로> 로 파일을 컨테이너에 hostPath로 마운트

```bash
$ grep -C2 "# add" /etc/kubernetes/manifests/kube-apiserver.yaml
    - kube-apiserver
    - --advertise-address=172.30.1.2
    - --encryption-provider-config=/etc/kubernetes/etcd/ec.yaml  # add this line
--
    volumeMounts:
    - name: enc                           # add this line
      mountPath: /etc/kubernetes/etcd      # add this line
      readOnly: true                      # add this line
--
      type: RuntimeDefault
  volumes:
  - name: enc                             # add this line
    hostPath:                             # add this line
      path: /etc/kubernetes/etcd          # add this line
      type: DirectoryOrCreate             # add this line

# apiserver 재시작
$ ps -ef | grep api
root        2239    2083  1 08:22 ?        00:04:56 kube-apiserver --advertise-address=172.30.1.2 --allow-privileged=true --authorization-mode=Node,RBAC --client-ca-file=/etc/kubernetes/pki/ca.crt --enable-admission-plugins=NodeRestriction --enable-boo

$ kill -9 2239

$ systemctl restart kubelet

$ ps -ef | grep api
root       10820   10772 25 12:43 ?        00:00:01 kube-apiserver --advertise-address=172.30.1.2 --encryption-provider-config=/etc/kubernetes/etcd/ec.yaml --allow-privil
```

1. Namespace `one`에 있는 모든 기존 Secret을 새 provider를 사용해 암호화함.
2. Namespace `two`에 있는 모든 기존 Secret을 새 provider를 사용해 암호화함.
3. Namespace `three`에 있는 모든 기존 Secret을 새 provider를 사용해 암호화함.

```bash
$ k get secrets -n one
NAME   TYPE     DATA   AGE
s1     Opaque   1      41m
s2     Opaque   1      41m

$ k get secrets -n one -o yaml
apiVersion: v1
items:
- apiVersion: v1
  data:
    data: c2VjcmV0
  kind: Secret
  metadata:
    creationTimestamp: "2026-10-25T12:14:27Z"
    name: s1
    namespace: one
    resourceVersion: "27786"
    uid: 17ccf3f5-0785-4a18-b521-552c7eeeee67
  type: Opaque
- apiVersion: v1
  data:
    data: YWRtaW4=
  kind: Secret
  metadata:
    creationTimestamp: "2026-10-25T12:14:27Z"
    name: s2
    namespace: one
    resourceVersion: "27789"
    uid: f3fc9b99-e177-46ea-bfb5-39a7bc8f41f6
  type: Opaque
kind: List
metadata:
  resourceVersion: ""

$ echo -n "c2VjcmV0" | base64 -d
secret

$ ETCDCTL_API=3 etcdctl --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key --cacert /etc/kubernetes/pki/etcd/ca.crt get /registry/secrets/one/s1

/registry/secrets/one/s1
k8s # 평문


v1Secret # 평문

s1one"*$17ccf3f5-0785-4a18-b521-552c7eeeee672aB
kubectl-createUpdatevFieldsV1:-
+{"f:data":{".":{},"f:data":{}},"f:type":{}}B
datasecretOpaque" # 평문

$ k get secrets -n one -o yaml | k replace -f -
secret/s1 replaced
secret/s2 replaced

$ ETCDCTL_API=3 etcdctl --cert /etc/kubernetes/pki/apiserver-etcd-client.crt --key /etc/kubernetes/pki/apiserver-etcd-client.key --cacert /etc/kubernetes/pki/etcd/ca.crt get /registry/secrets/one/s1
/registry/secrets/one/s1
Ѫ:EVoR^Q{-y- # 암호화
$:t:enc:aesg_nENQ:key1:vzՏBSO6a˾c)~2+߆1M7Myb # 암호화
sojtI$G{Q!ImjEsZU|(я|&/

$ k get secrets -n two -o yaml | k replace -f -
secret/secret1 replaced
secret/secret2 replaced

$ k get secrets -n three -o yaml | k replace -f -
secret/con1 replaced
secret/con2 replaced
```

# Microservice Vulnerabilities - Container Runtime Sandboxes

## sandbox-gvisor

Node `node01`에 gVisor를 설치하고, containerd가 이를 사용하도록 설정해야 함.
모든 설정을 해주는 설치 스크립트 `/root/gvisor-install.sh`가 있으며, 이를 Node `node01`에서 실행함.

```bash
scp gvisor-install.sh node01:/root
ssh node01
./gvisor-install.sh
systemctl status kubelet
```

이제 gVisor가 설정되었을 것이므로, 이를 위한 새 RuntimeClass를 생성함.
그런 다음 이미지 `nginx:1.21.5-alpine`을 사용하는 `sec`라는 이름의 새 Pod를 생성함.
Pod 안에서 `dmesg`를 실행하여 설정을 검증함.

```bash
root@controlplane:~$ cat runtimeclass.yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: gvisor
handler: runsc

root@controlplane:~$ k run sec --image nginx:1.21.5-alpine $dr > sec.yaml

root@controlplane:~$ cat sec.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: sec
  name: sec
spec:
  runtimeClassName: gvisor
  containers:
  - image: nginx:1.21.5-alpine
    name: sec

root@controlplane:~$ k get pods -o wide
NAME   READY   STATUS    RESTARTS   AGE     IP             NODE     NOMINATED NODE   READINESS GATES
sec    1/1     Running   0          3m14s   192.168.1.76   node01   <none>           <none>

# 검증
root@controlplane:~$ k exec sec -- dmesg
[   0.000000] Starting gVisor...
[   0.141339] Checking naughty and nice process list...
[   0.204220] Granting licence to kill(2)...
[   0.683047] Reading process obituaries...
[   0.972370] Accelerating teletypewriter to 9600 baud...
[   1.342552] Gathering forks...
[   1.694114] Constructing home...
[   2.001566] Searching for needles in stacks...
[   2.001904] Forking spaghetti code...
[   2.214165] Moving files to filing cabinet...
[   2.294472] Generating random numbers by fair dice roll...
[   2.336523] Setting up VFS...
[   2.482077] Setting up FUSE...
[   2.857812] Ready!
```

# Microservice Vulnerabilities - OS Level Security Domains

## privileged-containers

이미지 `nginx:alpine`을 사용하는 `prime`이라는 이름의 Pod를 생성함.
컨테이너는 `privileged`로 실행되어야 함.
Pod 안에 iptables를 설치함 (`apk add iptables`).
`iptables -L`을 사용하여 권한(capabilities)을 테스트함.

```bash
$ k run prime --image nginx:alpine $dr > prime.yaml

$ cat prime.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: prime
  name: prime
spec:
  containers:
  - image: nginx:alpine
    name: prime
    securityContext:
      privileged: true
  dnsPolicy: ClusterFirst
  restartPolicy: Always

$ alias ka='kubectl apply -f'
$ ka prime.yaml
pod/prime created

# pod 내부에서 iptables 설치
$ k exec -it prime -- sh
/ # apk add iptables
(1/4) Installing libmnl (1.0.5-r2)
(2/4) Installing libnftnl (1.3.1-r0)
(3/4) Installing libxtables (1.8.13-r0)
(4/4) Installing iptables (1.8.13-r0)
Executing busybox-1.37.0-r31.trigger
OK: 61.8 MiB in 76 packages
/ # iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
```

`/application/sts.yaml`에 기존 StatefulSet yaml이 있음.
이 StatefulSet은 privileged로 실행되어야 하지만, 적용(apply)할 수 없는 것으로 보임.
문제를 수정하고 StatefulSet을 생성함.

```bash
$ cat /application/sts.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: habanero
spec:
  selector:
    matchLabels:
      app: habanero
  serviceName: habanero
  replicas: 1
  template:
    metadata:
      labels:
        app: habanero
    spec:
      securityContext:
        privileged: true
      containers:
        - name: habanero
          image: nginx:alpine
          command:
            - sh
            - -c
            - apk add iptables && sleep 1d

# Pod 레벨 securityContext(PodSecurityContext)에는 privileged 필드가 없음
# 컨테이너 레벨(containers[].securityContext)에만 존재함
$ ka /application/sts.yaml
Error from server (BadRequest): error when creating "/application/sts.yaml": StatefulSet in version "v1" cannot be handled as a StatefulSet: strict decoding error: unknown field "spec.template.spec.securityContext.privileged"

$ cat /application/sts.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: habanero
spec:
  selector:
    matchLabels:
      app: habanero
  serviceName: habanero
  replicas: 1
  template:
    metadata:
      labels:
        app: habanero
    spec:
      containers:
        - name: habanero
          securityContext:
            privileged: true
          image: nginx:alpine
          command:
            - sh
            - -c
            - apk add iptables && sleep 1d

$ ka /application/sts.yaml
statefulset.apps/habanero created
$ k get pods
NAME         READY   STATUS    RESTARTS   AGE
habanero-0   1/1     Running   0          4s
```

## privilege-escalation-containers

`logger`라는 Deployment가 있으며, 이 Deployment는 `NoNewPrivs` 플래그를 계속 출력함.
이 Deployment의 Pod들이 권한 상승(Privilege Escalation)이 비활성화된 상태로 실행되도록 함.
로그에서 해당 필드의 변경을 확인할 수 있어야 함.

```bash
$ k get deployments.apps
NAME     READY   UP-TO-DATE   AVAILABLE   AGE
logger   3/3     3            3           8m11s

$ k logs deployments/logger -f | head
Found 3 pods, using pod/logger-b856f958-2hcqk
NoNewPrivs:     0
NoNewPrivs:     0
NoNewPrivs:     0

$ k get deployments.apps logger -o yaml > logger.yaml

$ cat logger.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
...
  name: logger
spec:
  template:
    metadata:
      labels:
        app: logger
    spec:
      containers:
      - command:
        - sh
        - -c
        - while true; do cat /proc/1/status | grep NoNewPrivs; sleep 1; done
        image: bash:5.0.18-alpine3.14
        name: httpd
        securityContext:
          allowPrivilegeEscalation: false
...
```

# Supply Chain Security - Image Footprint

## container-image-footprint-user

`/opt/ks/Dockerfile` 경로에 주어진 Dockerfile이 있음.
Docker를 사용하여 다음을 수행함:

- 해당 Dockerfile로 `base-image`라는 이름의 이미지를 빌드함.
- 그 이미지로 `c1`이라는 이름의 컨테이너를 실행함.
- 컨테이너 안에서 `sleep` 프로세스가 어떤 사용자로 실행되고 있는지 확인함.

```bash
$ cd /opt/ks/

$ cat Dockerfile
FROM alpine:3.12.3
RUN adduser -D -g '' appuser
CMD sh -c 'sleep 1d'

$ docker build -t base-image .

$ docker images base-image
                                                                       i Info →   U  In Use
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
base-image:latest   420d51d9489c       5.58MB             0B

$ docker run --name c1 -d base-image
6e7b6ba0b4d7ce8363b88a954bc9de03b4955c8403fd41024ea1c29a016fcf30

$ docker exec c1 ps
PID   USER     TIME  COMMAND
    1 root      0:00 sleep 1d
    7 root      0:00 ps
```

- Dockerfile `/opt/ks/Dockerfile`을 수정하여 프로세스가 `appuser` 사용자로 실행되도록 함.
- 변경 사항을 반영하여 이미지 `base-image`를 업데이트함.
- 그 이미지로 새 컨테이너 `c2`를 생성함.

```bash
$ cd /opt/ks

$ cat Dockerfile
FROM alpine:3.12.3
RUN adduser -D -g '' appuser
USER appuser
CMD sh -c 'sleep 1d'

$ docker build -t base-image .
$ docker images base-image
                                                                       i Info →   U  In Use
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
base-image:latest   1f23cc92578f       5.58MB             0B

$ docker exec 58962236aae9 ps
PID   USER     TIME  COMMAND
    1 appuser   0:00 sleep 1d
    7 appuser   0:00 ps
```

## container-hardening

`/root/image/Dockerfile` 경로에 Dockerfile이 있음.
상상의 API에 비밀 토큰을 사용해 `curl` 호출을 시도하는 간단한 컨테이너이며, 호출은 `404`가 나지만 괜찮음.

1. 베이스 이미지에 특정 버전 `20.04`를 사용함.
2. `apt-get`의 레이어 캐시 문제를 제거함.
3. 하드코딩된 비밀 값 `2e064aad-3a90–4cde-ad86–16fad1f8943e`를 제거함. 비밀 값은 런타임에 환경 변수 `TOKEN`으로 컨테이너에 전달되어야 함.
4. `podman exec`, `docker exec`, `kubectl exec`로 `bash`를 사용해 컨테이너에 들어갈 수 없게 만듦.

다음 방법으로 이미지를 빌드할 수 있음.

```bash
cd /root/image
podman build .
```

```bash
$ cd /root/image/
$ cat Dockerfile
```

```Dockerfile
FROM ubuntu
RUN apt-get update
RUN apt-get -y install curl
ENV URL https://google.com/this-will-fail?secret-token=
CMD ["sh", "-c", "curl --head $URL=2e064aad-3a90-4cde-ad86-16fad1f8943e"]
```

```bash
$ cat Dockerfile
```

```Dockerfile
FROM ubuntu:20.04
RUN apt-get update && apt-get -y install curl
ENV URL https://google.com/this-will-fail?secret-token=
CMD ["sh", "-c", "curl --head $URL$TOEKN"]
```

```bash
$ podman build .
```

# Supply Chain Security - Static Analysis

## static-manual-analysis-k8s

`/root/apps/app1-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
# cat app1-30b5eba5.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "999999"]
    securityContext:
      readOnlyRootFilesystem: true
  dnsPolicy: ClusterFirst
  restartPolicy: Always

# cat app1-510d6362.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod
spec:
  containers:
  - name: main
    image: alpine
    command: ["/bin/sleep", "999999"]
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```

```bash
$ mv app1-510d6362.yaml /root/insecure/
```

- 보안 관점에서는 readOnlyRootFilesystem: true가 없는 510d6362가 덜 안전

`/root/apps/app2-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
# cat app2-b917e60e.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        securityContext:
          capabilities:
            drop: []
          allowPrivilegeEscalation: true
        image: httpd
        readinessProbe:
          exec:
            command:
            - cat
            - /tmp/healthy
          initialDelaySeconds: 5
          periodSeconds: 5

# cat app2-f720cbb4.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
      containers:
      - name: nginx
        image: nginx:1.21.6
        ports:
        - containerPort: 80
```

```bash
$ mv app2-b917e60e.yaml /root/insecure/
```

- allowPrivilegeEscalation true (명시적으로 허용)
- capabilities.drop [] (빈 목록, 아무것도 안 뺌)
- 이미지 태그 httpd (태그 없음 = latest)

`/root/apps/app3-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
cat app3-819f4686.yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  ports:
  - port: 80
    name: web
  clusterIP: None
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx
  serviceName: "nginx"
  replicas: 3
  minReadySeconds: 10
  template:
    metadata:
      labels:
        app: nginx
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: nginx
        image: registry.k8s.io/nginx-slim:0.8
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
        readinessProbe:
          httpGet:
            scheme: HTTPS
            path: /index.html
            port: 8443
          initialDelaySeconds: 10
          periodSeconds: 5
        startupProbe:
          httpGet:
            scheme: HTTPS
            path: /index.html
            port: 8443
          initialDelaySeconds: 10
          periodSeconds: 5
        securityContext:
          privileged: true
        livenessProbe:
          httpGet:
            scheme: HTTPS
            path: /index.html
            port: 8443
          initialDelaySeconds: 10
          periodSeconds: 5
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "my-storage-class"
      resources:
        requests:
          storage: 1Gi

# cat app3-905fe637.yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql-set
spec:
  selector:
    matchLabels:
      app: mysql
  serviceName: "mysql"
  replicas: 3
  template:
    metadata:
      labels:
        app: mysql
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: mysql
        image: mysql:5.7
        ports:
        - containerPort: 3306
        volumeMounts:
        - name: mysql-store
          mountPath: /var/lib/mysql
        securityContext:
          privileged: false
        env:
          - name: MYSQL_ROOT_PASSWORD
            valueFrom:
              secretKeyRef:
                name: mysql-password
                key: MYSQL_ROOT_PASSWORD
        readinessProbe:
          tcpSocket:
            port: 3306
          initialDelaySeconds: 10
          periodSeconds: 5
        startupProbe:
          tcpSocket:
            port: 3306
          initialDelaySeconds: 10
          periodSeconds: 5
        livenessProbe:
          tcpSocket:
            port: 3306
          initialDelaySeconds: 10
          periodSeconds: 5
  volumeClaimTemplates:
  - metadata:
      name: mysql-store
    spec:
      accessModes: ["ReadWriteOnce"]
      storageClassName: "linode-block-storage-retain"
      resources:
        requests:
          storage: 5Gi
```

```bash
$ mv app3-905fe637.yaml /root/insecure/
```

- app3-819f4686.yaml (nginx)
  - privileged: **true**
  - 시크릿 처리: 해당 없음
  - 이미지: nginx-slim:0.8 (구버전, 태그는 고정)
  - 프로브, 볼륨, replicas: 보안과 무관

- app3-905fe637.yaml (mysql)
  - privileged: false
  - 시크릿 처리: secretKeyRef로 안전하게 주입
  - 이미지: mysql:5.7 (구버전, 태그는 고정)
  - 프로브, 볼륨, replicas: 보안과 무관

## static-manual-analysis-docker

`/root/apps/app1-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
# cat app1-214422c7-Dockerfile
FROM ubuntu
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go
FROM alpine
COPY --from=0 /app .
CMD ["./app"]

# cat app1-9df32ce3-Dockerfile
FROM ubuntu
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go
CMD ["./app"]
```

```bash
$ mv /root/apps/app1-9df32ce3-Dockerfile /root/insecure
```

- app1-214422c7-Dockerfile
  - 빌드 방식: **멀티스테이지** (빌드 단계 + 최종 단계)
  - 최종 이미지: alpine (경량)
  - 최종 이미지에 golang-go/컴파일러: 없음
  - 최종 이미지에 소스(app.go): 없음
  - 베이스 태그: ubuntu, alpine (둘 다 태그 없음)
  - USER 지시어: 없음 (root)

- app1-9df32ce3-Dockerfile
  - 빌드 방식: 단일 스테이지
  - 최종 이미지: ubuntu (빌드 도구 포함)
  - 최종 이미지에 golang-go/컴파일러: **남아 있음**
  - 최종 이미지에 소스(app.go): **남아 있음**
  - 베이스 태그: ubuntu (태그 없음)
  - USER 지시어: 없음 (root)

`/root/apps/app2-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
# cat app2-2782517e-Dockerfile
FROM ubuntu:20.04
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go=2:1.13~1ubuntu2
COPY app.go .
RUN CGO_ENABLED=0 go build app.go
FROM alpine:3.12.0
RUN addgroup -S appgroup && adduser -S appuser -G appgroup -h /home/appuser
COPY --from=0 /app /home/appuser/
USER appuser
CMD ["/home/appuser/app"]

# cat app2-5cde5c3d-Dockerfile
FROM ubuntu
ARG DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y golang-go
COPY app.go .
RUN CGO_ENABLED=0 go build app.go
FROM alpine:3.11.6
COPY --from=0 /app .
CMD ["./app"]
```

```bash
mv /root/apps/app2-5cde5c3d-Dockerfile /root/insecure
```

- app2-2782517e-Dockerfile
  - 빌드 방식: 멀티스테이지
  - 빌드 단계 베이스: ubuntu:20.04 (버전 고정)
  - 패키지 버전: golang-go=2:1.13~1ubuntu2 (고정)
  - 최종 이미지: alpine:3.12.0
  - 비root 사용자: **USER appuser** (전용 사용자 생성)

- app2-5cde5c3d-Dockerfile
  - 빌드 방식: 멀티스테이지
  - 빌드 단계 베이스: ubuntu (태그 없음 = latest)
  - 패키지 버전: golang-go (고정 안 함)
  - 최종 이미지: alpine:3.11.6 (더 오래됨)
  - 비root 사용자: **없음 (root로 실행)**

`/root/apps/app3-*` 파일들에 대해 보안 관점에서 수동 정적 분석을 수행함.
보안이 더 취약한 파일을 `/root/insecure`로 이동함.

```yaml
# cat app3-1c8650b1-Dockerfile
FROM ubuntu
COPY my.cnf /etc/mysql/conf.d/my.cnf
COPY mysqld_charset.cnf /etc/mysql/conf.d/mysqld_charset.cnf
RUN apt-get update && \
    apt-get -yq install mysql-server-5.6 &&
COPY import_sql.sh /import_sql.sh
COPY run.sh /run.sh
RUN /etc/register.sh $SECRET_TOKEN
EXPOSE 3306
CMD ["/run.sh"]

# cat app3-4049a117-Dockerfile
FROM ubuntu
COPY my.cnf /etc/mysql/conf.d/my.cnf
COPY mysqld_charset.cnf /etc/mysql/conf.d/mysqld_charset.cnf
RUN apt-get update && \
    apt-get -yq install mysql-server-5.6 &&
COPY import_sql.sh /import_sql.sh
COPY run.sh /run.sh
RUN echo $SECRET_TOKEN > /tmp/token
RUN /etc/register.sh /tmp/token
RUN rm /tmp/token
EXPOSE 3306
CMD ["/run.sh"]
```

```bash
$ mv /root/apps/app3-4049a117-Dockerfile /root/insecure
```

- app3-1c8650b1-Dockerfile
  - 시크릿 처리: `RUN /etc/register.sh $SECRET_TOKEN` (인자로 전달)
  - 토큰 파일 기록: 없음
  - 나머지: 동일

- app3-4049a117-Dockerfile
  - 시크릿 처리: `echo $SECRET_TOKEN > /tmp/token` → 사용 → `rm /tmp/token`
  - 다른 RUN에서 삭제하면 이미지에서 사라지지 않음
    - 같은 RUN 안에서 생성과 삭제를 &&로 묶었다면 레이어에 남지 않지만, 여기서는 별도 RUN이라 남게 됨
  - 토큰 파일 기록: **있음 (이미지 레이어에 남음)**
  - 나머지: 동일

# Supply Chain Security - Image Vulnerability Scanning

## image-Vulnerability-scanning-trivy

`trivy`를 사용하여:
Namespace `applications`와 `infra`에 있는 이미지들을 스캔하여 취약점 `CVE-2021-28831`과 `CVE-2016-9841`을 찾음.
이 취약점 중 하나라도 포함하고 있는 Deployment들을 `0`으로 스케일 다운함.

```bash
$ k get deployments.apps -n applications
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web1   2/2     2            2           12m
web2   1/1     1            1           12m

$ k get deployments.apps -n applications web1 -o yaml | grep -i image:
      - image: nginx:1.19.1-alpine-perl
$ k get deployments.apps -n applications web2 -o yaml | grep -i image:
      - image: nginx:1.20.2-alpine

$ k get deployments.apps -n infra
NAME      READY   UP-TO-DATE   AVAILABLE   AGE
inf-hjk   3/3     3            3           13m

$ k get deployments.apps -n infra inf-hjk -o yaml | grep -i image:
      - image: httpd:2.4.39-alpine

$ trivy image nginx:1.19.1-alpine-perl | grep -i CVE-2021-28831
| busybox      | CVE-2021-28831   |          | 1.31.1-r9         | 1.31.1-r10    | busybox: invalid free or segmentation |
|              |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-28831 |
| ssl_client   | CVE-2021-28831   | HIGH     | 1.31.1-r9         | 1.31.1-r10    | busybox: invalid free or segmentation |
|              |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-28831 |

$ trivy image nginx:1.19.1-alpine-perl | grep -i CVE-2016-9841

# scale down
$ k scale deployment -n applications web1 --replicas 0
deployment.apps/web1 scaled

$ trivy image nginx:1.20.2-alpine | grep -i CVE-2021-28831
$ trivy image nginx:1.20.2-alpine | grep -i CVE-2016-9841

$ trivy image httpd:2.4.39-alpine | grep -i CVE-2021-28831
| busybox                 | CVE-2021-28831   |          | 1.30.1-r2         | 1.30.1-r5     | busybox: invalid free or segmentation |
|                         |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-28831 |
| ssl_client              | CVE-2021-28831   | HIGH     | 1.30.1-r2         | 1.30.1-r5     | busybox: invalid free or segmentation |
|                         |                  |          |                   |               | -->avd.aquasec.com/nvd/cve-2021-28831 |
$ trivy image httpd:2.4.39-alpine | grep -i CVE-2016-9841

$ k scale deployment -n infra --replicas 0 inf-hjk
deployment.apps/inf-hjk scaled
```

# Supply Chain Security - Secure Supply Chain

## image-policy-webhook-Setup

ImagePolicyWebhook 설정이 반쯤 완료된 상태이며, 이를 완성함:
설정 디렉토리는 `/etc/kubernetes/policywebhook`이며, `admission_config.json`과 `kubeconf` 같은 파일들이 있음.

- `admission_config.json`이 올바른 kubeconfig를 가리키도록 함.
- `allowTTL`을 100으로 설정함.
- 외부 서비스에 접근할 수 없는 경우 모든 Pod 생성이 차단되어야 함.
- 외부 서비스는 향후 `https://localhost:1234`에서 접근 가능해질 예정임. 이에 맞게 kubeconf를 구성함. 아직 존재하지 않으므로, 그때까지는 어떤 Pod도 생성할 수 없어야 함.
- apiserver에 올바른 admission 플러그인을 등록함.

```bash
$ pwd
/etc/kubernetes/policywebhook

$ ls
admission_config.json  apiserver-client-cert.pem  apiserver-client-key.pem  external-cert.pem  external-key.pem  kubeconf

$ cat admission_config.json
{
   "apiVersion": "apiserver.config.k8s.io/v1",
   "kind": "AdmissionConfiguration",
   "plugins": [
      {
         "name": "ImagePolicyWebhook",
         "configuration": {
            "imagePolicy": {
            # kubeconf 파일의 위치 정확히 기입
               "kubeConfigFile": "/etc/kubernetes/policywebhook/kubeconf",
               "allowTTL": 100,
               "denyTTL": 50,
               "retryBackoff": 500,
               "defaultAllow": false # true인지 false 인지 확인 필요
            }
         }
      }
   ]
}
$ cat kubeconf
apiVersion: v1
kind: Config

# clusters refers to the remote service.
clusters:
- cluster:
    certificate-authority: /etc/kubernetes/policywebhook/external-cert.pem  # CA for verifying the remote service.
    server: https://localhost:1234 # server 위치 정확히 기입
  name: image-checker

contexts:
- context:
    cluster: image-checker
    user: api-server
  name: image-checker
current-context: image-checker
preferences: {}

# users refers to the API server's webhook configuration.
users:
- name: api-server
  user:
    client-certificate: /etc/kubernetes/policywebhook/apiserver-client-cert.pem     # cert for the webhook admission controller to use
    client-key:  /etc/kubernetes/policywebhook/apiserver-client-key.pem             # key matching the cert

$ grep -i -A2 policywebhook /etc/kubernetes/manifests/kube-apiserver.yaml
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook # ImagePolicyWebhook 플러그인 활성화
    - --admission-control-config-file=/etc/kubernetes/policywebhook/admission_config.json # admission 파일 위치 지정
--
    - mountPath: /etc/kubernetes/policywebhook
      name: policywebhook
      readOnly: true
--
      path: /etc/kubernetes/policywebhook
      type: DirectoryOrCreate
    name: policywebhook

$ crictl ps | grep api

$ k run nginx --image nginx
Error from server (Forbidden): pods "nginx" is forbidden: Post "https://localhost:1234/?timeout=30s": dial tcp 127.0.0.1:1234: connect: connection refused
```

## image-use-digest

이미지 태그는 덮어쓰기가 가능하지만, 다이제스트(digest)는 불가능함.
이미지 다이제스트 `nginx@sha256:eb05700fe7baa6890b74278e39b66b2ed1326831f9ec3ed4bdc6361a4ac2f333`를 사용하는 `crazy-pod`라는 이름의 Pod를 생성함.

```bash
$ k run crazy-pod --image nginx@sha256:eb05700fe7baa6890b74278e39b66b2ed1326831f9ec3ed4bdc6361a4ac2f333
pod/crazy-pod created

$ k get pods crazy-pod
NAME        READY   STATUS    RESTARTS   AGE
crazy-pod   1/1     Running   0          18m
```

기존 Deployment `crazy-deployment`가 태그 대신 현재 태그의 이미지 다이제스트를 사용하도록 변환함.

```bash
$ k get deployments.apps crazy-deployment -o yaml | grep -i image:
      - image: httpd:2.4.52-alpine

$ k get pods crazy-deployment-5d9dc969f6-kcqls -o yaml | grep -i image
  - image: httpd:2.4.52-alpine
    imagePullPolicy: IfNotPresent
    image: docker.io/library/httpd:2.4.52-alpine
    imageID: docker.io/library/httpd@sha256:c7b8040505e2e63eafc82d37148b687ff488bf6d25fc24c8bf01d71f5b457531

# image를 digest 값으로 변경
$ k edit deployments.apps crazy-deployment
deployment.apps/crazy-deployment edited

$ k get deployments.apps crazy-deployment -o yaml | grep -i image:
      - image: httpd@sha256:c7b8040505e2e63eafc82d37148b687ff488bf6d25fc24c8bf01d71f5b457531
```

- digest로 이미지를 지정하면 항상 똑같은 이미지가 보장됨
  - nginx:1.21.5
    - 태그를 사용하면 가리키는 대상이 나중에 바뀔 수 있음(가변)
  - nginx@sha256:eb0...
    - 이미지 내용의 해시값이라 바뀔 수 없음(불변)
- 단점으로는 sha256:eb와 같은 형태를 사용하므로 가독성이 낮음
- 따라서 실무에서는 `이름:태그@sha256:digest` 형식을 사용함

# Runtime Security - Behavioral Analytics at host and container level

## syscall-activity-strace

`strace`를 사용하여 다음 명령어들이 어떤 시스템 콜(syscall)을 수행하는지 확인함:

1. `kill -9 1234`
2. `kill -15 1234`
3. `uname`
4. `nc -l -p 8080`

- `strace`란
  - 프로세스가 호출하는 시스템 콜을 추적해서 보여주는 도구
  - Falco, seccomp, gVisor 모두 결국 이 syscall을 감시하거나 제한하는 도구
    - strace = syscall을 눈으로 확인하는 도구
    - Falco = syscall을 감시해서 알림
    - seccomp = syscall을 허용/차단
    - gVisor = syscall을 대신 처리

```bash
$ strace kill -9 1234
execve("/usr/bin/kill", ["kill", "-9", "1234"], 0x7fff4dabdc30 /* 17 vars */) = 0
brk(NULL)                               = 0x576a1d3c8000
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x732c143bf000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=67311, ...}) = 0
mmap(NULL, 67311, PROT_READ, MAP_PRIVATE, 3, 0) = 0x732c143ae000
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\220\243\2\0\0\0\0\0"..., 832) = 832
pread64(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784
fstat(3, {st_mode=S_IFREG|0755, st_size=2129424, ...}) = 0
pread64(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784
mmap(NULL, 2174352, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x732c14000000
mmap(0x732c14028000, 1609728, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x28000) = 0x732c14028000
mmap(0x732c141b1000, 323584, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x1b1000) = 0x732c141b1000
mmap(0x732c14200000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x1ff000) = 0x732c14200000
mmap(0x732c14206000, 52624, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x732c14206000
close(3)                                = 0
mmap(NULL, 12288, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x732c143ab000
arch_prctl(ARCH_SET_FS, 0x732c143ab740) = 0
set_tid_address(0x732c143aba10)         = 175330
set_robust_list(0x732c143aba20, 24)     = 0
rseq(0x732c143ac060, 0x20, 0, 0x53053053) = 0
mprotect(0x732c14200000, 16384, PROT_READ) = 0
mprotect(0x576a01eb8000, 4096, PROT_READ) = 0
mprotect(0x732c143f7000, 8192, PROT_READ) = 0
prlimit64(0, RLIMIT_STACK, NULL, {rlim_cur=8192*1024, rlim_max=RLIM64_INFINITY}) = 0
munmap(0x732c143ae000, 67311)           = 0
getrandom("\x9c\x68\x28\xa7\x4e\xd6\xd4\xdb", 8, GRND_NONBLOCK) = 8
brk(NULL)                               = 0x576a1d3c8000
brk(0x576a1d3e9000)                     = 0x576a1d3e9000
kill(1234, SIGKILL)                     = -1 ESRCH (No such process) # strace 출력
write(2, "kill: ", 6kill: )                   = 6
write(2, "(1234)", 6(1234))                   = 6
write(2, ": No such process", 17: No such process)       = 17
write(2, "\n", 1
)                       = 1
exit_group(1)                           = ?
+++ exited with 1 +++

# -e 옵션 사용 시 kill syscall만 나와서 깔끔함

$ strace -e trace=kill kill -9 1234
kill(1234, SIGKILL)                     = -1 ESRCH (No such process)
kill: (1234): No such process
+++ exited with 1 +++
```

- kill : 호출된 syscall 이름
- 1234 : 시그널을 보낼 대상 PID
- SIGKILL : 보낼 시그널(9번)
- = -1 : 반환값 -1(실패)
- ESRCH (No such process) : 에러 원인 : 1234번 프로세스가 없음
- PID 1234가 없어서 실패했지만, kill syscall이 호출됨

```bash
$ strace -e trace=kill kill -15 1234
kill(1234, SIGTERM)                     = -1 ESRCH (No such process)
kill: (1234): No such process
+++ exited with 1 +++

$ strace -e trace=uname uname
uname({sysname="Linux", nodename="controlplane", ...}) = 0
Linux
+++ exited with 0 +++
```

```bash
$ strace nc -l -p 8080 2>&1
execve("/usr/bin/nc", ["nc", "-l", "-p", "8080"], 0x7ffe21a44108 /* 17 vars */) = 0
brk(NULL)                               = 0x6133f4633000
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x792470642000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=67311, ...}) = 0
mmap(NULL, 67311, PROT_READ, MAP_PRIVATE, 3, 0) = 0x792470631000
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libbsd.so.0", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\0\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\0\0\0\0\0\0\0\0"..., 832) = 832
fstat(3, {st_mode=S_IFREG|0644, st_size=80888, ...}) = 0
mmap(NULL, 86208, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x79247061b000
mmap(0x79247061f000, 49152, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x4000) = 0x79247061f000
mmap(0x79247062b000, 12288, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x10000) = 0x79247062b000
mmap(0x79247062e000, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x12000) = 0x79247062e000
mmap(0x792470630000, 192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x792470630000
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libresolv.so.2", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\0\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\0\0\0\0\0\0\0\0"..., 832) = 832
fstat(3, {st_mode=S_IFREG|0644, st_size=64008, ...}) = 0
mmap(NULL, 71816, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x792470609000
mmap(0x79247060c000, 36864, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x3000) = 0x79247060c000
mmap(0x792470615000, 8192, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0xc000) = 0x792470615000
mmap(0x792470617000, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0xe000) = 0x792470617000
mmap(0x792470619000, 6280, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x792470619000
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\220\243\2\0\0\0\0\0"..., 832) = 832
pread64(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784
fstat(3, {st_mode=S_IFREG|0755, st_size=2129424, ...}) = 0
pread64(3, "\6\0\0\0\4\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0@\0\0\0\0\0\0\0"..., 784, 64) = 784
mmap(NULL, 2174352, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x792470200000
mmap(0x792470228000, 1609728, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x28000) = 0x792470228000
mmap(0x7924703b1000, 323584, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x1b1000) = 0x7924703b1000
mmap(0x792470400000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x1ff000) = 0x792470400000
mmap(0x792470406000, 52624, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x792470406000
close(3)                                = 0
openat(AT_FDCWD, "/lib/x86_64-linux-gnu/libmd.so.0", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\0\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\0\0\0\0\0\0\0\0"..., 832) = 832
fstat(3, {st_mode=S_IFREG|0644, st_size=55536, ...}) = 0
mmap(NULL, 57448, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x7924705fa000
mmap(0x7924705fc000, 36864, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x2000) = 0x7924705fc000
mmap(0x792470605000, 8192, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0xb000) = 0x792470605000
mmap(0x792470607000, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0xc000) = 0x792470607000
close(3)                                = 0
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7924705f8000
arch_prctl(ARCH_SET_FS, 0x7924705f9140) = 0
set_tid_address(0x7924705f9410)         = 207281
set_robust_list(0x7924705f9420, 24)     = 0
rseq(0x7924705f9a60, 0x20, 0, 0x53053053) = 0
mprotect(0x792470400000, 16384, PROT_READ) = 0
mprotect(0x792470607000, 4096, PROT_READ) = 0
mprotect(0x792470617000, 4096, PROT_READ) = 0
mprotect(0x79247062e000, 4096, PROT_READ) = 0
mprotect(0x6133c9a97000, 4096, PROT_READ) = 0
mprotect(0x79247067a000, 8192, PROT_READ) = 0
prlimit64(0, RLIMIT_STACK, NULL, {rlim_cur=8192*1024, rlim_max=RLIM64_INFINITY}) = 0
munmap(0x792470631000, 67311)           = 0
rt_sigaction(SIGPIPE, {sa_handler=SIG_IGN, sa_mask=[PIPE], sa_flags=SA_RESTORER|SA_RESTART, sa_restorer=0x792470245330}, {sa_handler=SIG_IGN, sa_mask=[], sa_flags=0}, 8) = 0
getrandom("\xce\xdf\x9e\xde\x67\x9a\x9b\x31", 8, GRND_NONBLOCK) = 8
brk(NULL)                               = 0x6133f4633000
brk(0x6133f4654000)                     = 0x6133f4654000
## 여기서부터 의미있는 답변
socket(AF_INET, SOCK_STREAM, IPPROTO_TCP) = 3
setsockopt(3, SOL_SOCKET, SO_REUSEADDR, [1], 4) = 0
setsockopt(3, SOL_SOCKET, SO_REUSEPORT, [1], 4) = 0
bind(3, {sa_family=AF_INET, sin_port=htons(8080), sin_addr=inet_addr("0.0.0.0")}, 16) = 0
listen(3, 1)                            = 0
accept4(3,



^Cstrace: Process 207281 detached
 <detached ...>

# -e 옵션으로 간략히 확인
$ strace -e trace=socket,bind,listen,accept4 nc -l -p 8080
socket(AF_INET, SOCK_STREAM, IPPROTO_TCP) = 3
bind(3, {sa_family=AF_INET, sin_port=htons(8080), sin_addr=inet_addr("0.0.0.0")}, 16) = 0
listen(3, 1)                            = 0
accept4(3,
```

- 서버 소켓 순서

```text
socket → bind → listen → accept
생성      포트 지정   대기 시작   접속 수락
```

| 명령            | 핵심 syscall                          |
| --------------- | ------------------------------------- |
| `kill -9 1234`  | `kill(1234, SIGKILL)`                 |
| `kill -15 1234` | `kill(1234, SIGTERM)`                 |
| `uname`         | `uname(...)`                          |
| `nc -l -p 8080` | `socket`, `bind`, `listen`, `accept4` |

`strace`를 사용하여 `kube-apiserver` 프로세스가 어떤 종류의 시스템 콜(syscall)을 수행하는지 확인함.

- 이미 실행 중인 프로세스는 PID에 붙는 `-p` 옵션을 써야됨

```bash
$ pidof kube-apiserver
2174

$ ps -ef | grep kube-apiserver

# strace -p <PID>
$ strace -p 2208 -f -cw
strace: Process 2208 attached with 7 threads
^Cstrace: Process 2252 detached
strace: Process 2460 detached
strace: Process 2270 detached
strace: Process 2267 detached
strace: Process 2253 detached
strace: Process 2266 detached
strace: Process 2208 detached
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ------------------
 65.37   16.711098       18283       914       568 futex
 26.83    6.859497        2134      3213           epoll_pwait
  7.67    1.961619         605      3241           nanosleep
  0.07    0.018737          60       310           write
  0.03    0.008607          11       772       374 read
  0.02    0.004453         212        21           sched_yield
  0.00    0.000534           9        58           getrandom
  0.00    0.000473           9        49           setsockopt
  0.00    0.000239          17        14         7 accept4
  0.00    0.000176          12        14           epoll_ctl
  0.00    0.000118          16         7           sched_getaffinity
  0.00    0.000085          12         7           close
  0.00    0.000064           9         7           pread64
  0.00    0.000044           6         7           getsockname
  0.00    0.000043          42         1         1 restart_syscall
------ ----------- ----------- --------- --------- ------------------
100.00   25.565785        2960      8635       950 total

# 전체 합계 : 8635 호출, 25초, 950회 에러
```

- `-p 2208` : 실행 중인 kube-apiserver(PID 2208)에 붙음
- `-f` : 스레드까지 추적(attached with 7 threads)
- `-c` : 종료 시 요약 표 출력(Ctrl+c)로 detach 하면서 표가 나오게 됨
- 어떤 syscall을 쓰는지 확인하는 용도라면 `-c`로 충분(calls 열이 핵심)
- 어디서 시간이 오래 걸리나 확인하는 용도라면 `-cw`(대기 시간 포함)
- 순수 CPU 사용 분석의 용도라면 `-c`로 충분

## falco-change-rule

Falco가 Node `controlplane`에 설치되어 있으며 서비스로 실행 중임.
Falco는 syslog로 로그를 남도록 설정되어 있고, 이 시나리오의 검증도 syslog를 확인함.
다음을 수행하여 `Terminal shell in container` 규칙이 로그를 남기도록 함:

1. 이미지 `nginx:alpine`으로 새 Pod를 생성함.
2. `kubectl exec -it POD -- sh`로 Pod 안에 들어감.
3. Falco 로그에 관련 출력이 포함되어 있는지 확인함.

```bash
$ k run nginx --image nginx:alpine
pod/nginx created

$ grep -a falco /var/log/syslog | grep -i shell
2026-11-08T07:06:04.548250+00:00 controlplane falco: 07:06:04.546440234: Notice A shell was spawned in a container with an attached terminal | evt_type=execve user=root user_uid=0 user_loginuid=-1 process=sh proc_exepath=/bin/busybox parent=containerd-shim command=sh terminal=34816 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=ffbc805d6c96 container_name=nginx container_image_repository=docker.io/library/nginx container_image_tag=alpine k8s_pod_name=nginx k8s_ns_name=default
2026-11-08T07:07:49.700850+00:00 controlplane falco: 07:07:49.699429871: Notice A shell was spawned in a container with an attached terminal | evt_type=execve user=root user_uid=0 user_loginuid=-1 process=sh proc_exepath=/bin/busybox parent=containerd-shim command=sh terminal=34816 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=ffbc805d6c96 container_name=nginx container_image_repository=docker.io/library/nginx container_image_tag=alpine k8s_pod_name=nginx k8s_ns_name=default

# 또는

$ grep -a "shell was spawned" /var/log/syslog
2026-11-08T07:06:04.548250+00:00 controlplane falco: 07:06:04.546440234: Notice A shell was spawned in a container with an attached terminal | evt_type=execve user=root user_uid=0 user_loginuid=-1 process=sh proc_exepath=/bin/busybox parent=containerd-shim command=sh terminal=34816 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=ffbc805d6c96 container_name=nginx container_image_repository=docker.io/library/nginx container_image_tag=alpine k8s_pod_name=nginx k8s_ns_name=default
2026-11-08T07:07:49.700850+00:00 controlplane falco: 07:07:49.699429871: Notice A shell was spawned in a container with an attached terminal | evt_type=execve user=root user_uid=0 user_loginuid=-1 process=sh proc_exepath=/bin/busybox parent=containerd-shim command=sh terminal=34816 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=ffbc805d6c96 container_name=nginx container_image_repository=docker.io/library/nginx container_image_tag=alpine k8s_pod_name=nginx k8s_ns_name=default
```

Falco 규칙 `Terminal shell in container`의 `output`을 다음과 같이 변경함:

- 맨 앞에 `NEW SHELL!!!`을 포함함
- 임의의 위치에 `user_id=%user.uid`를 포함함
- 임의의 위치에 `repo=%container.image.repository`를 포함함

해당 Pod에서 셸을 다시 생성하여 syslog 출력을 발생시킴.
syslog에 새 데이터가 포함되어 있는지 검증함.

```bash
$ cd /etc/falco
$ pwd
/etc/falco

# 수정 전
$ grep -A20 "rule: Terminal shell in container" falco_rules.yam
l
- rule: Terminal shell in container
  desc: >
...
  output: A shell was spawned in a container with an attached terminal | evt_type=%evt.type user=%user.name user_uid=%user.uid user_loginuid=%user.loginuid process=%proc.name proc_exepath=%proc.exepath parent=%proc.pname command=%proc.cmdline terminal=%proc.tty exe_flags=%evt.arg.flags
...

# 수정 후
# falco_rules.yaml에 있는 Terminal shell in container 규칙을 복사하여
# falco_rules.local.yaml 에 붙여넣어서 수정
$ cat falco_rules.local.yaml
# Your custom rules!
- rule: Terminal shell in container
  desc: >
...
  condition: >
...
  output: NEW SHELL!!! A shell was spawned in a container with an attached terminal | user_id=%user.uid repo=%container.image.repository evt_type=%evt.type user=%user.name user_uid=%user.uid user_loginuid=%user.loginuid process=%proc.name proc_exepath=%proc.exepath parent=%proc.pname command=%proc.cmdline terminal=%proc.tty exe_flags=%evt.arg.flags
...

# 적용
$ systemctl restart falco
$ systemctl status falco

# 검증
# 새로운 shell 실행
$ kubectl exec -it nginx -- sh
exit

$ grep -a "NEW SHELL" /var/log/syslog
2026-11-08T07:49:42.436994+00:00 controlplane falco: 07:49:42.435174038: Notice NEW SHELL!!! A shell was spawned in a container with an attached terminal | user_id=0 repo=docker.io/library/nginx evt_type=execve user=root user_uid=0 user_loginuid=-1 process=sh proc_exepath=/bin/busybox parent=containerd-shim command=sh terminal=34816 exe_flags=EXE_WRITABLE|EXE_LOWER_LAYER container_id=ffbc805d6c96 container_name=nginx container_image_repository=docker.io/library/nginx container_image_tag=alpine k8s_pod_name=nginx k8s_ns_name=default
```

- 맨 앞에 `NEW SHELL!!!` 추가
- `user_id=%user.uid` 추가(위치는 자유)
- `repo=%container.image.repository` 추가(위치는 자유)

# Runtime Security - Immutability of containers at runtime

## Immutability-readonly-fs

Namespace `sun`에 이미지 `busybox:1.32.0`을 사용하는 `pod-ro`라는 이름의 Pod를 생성함.
컨테이너가 계속 실행되도록 함 (예: `sleep 1d` 사용).
컨테이너의 루트 파일시스템은 읽기 전용이어야 함.

```bash
$ export dr="--dry-run=client -o yaml"
$ k run pod-ro -n sun --image busybox:1.32.0 --command sleep 1d -o yaml $dr > pod-ro.yaml

$ cat pod-ro.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: pod-ro
  name: pod-ro
  namespace: sun
spec:
  containers:
  - command:
    - sleep
    - 1d
    image: busybox:1.32.0
    name: pod-ro
    resources: {}
    securityContext:
      readOnlyRootFilesystem: true
  dnsPolicy: ClusterFirst
  restartPolicy: Always

$ k apply -f pod-ro.yaml
```

Namespace `moon`의 Deployment `web4.0`이 `readOnlyRootFilesystem`과 함께 제대로 동작하지 않는 것으로 보임.
emptyDir 볼륨을 추가하여 이를 해결함.

```bash
$ k get pods -n moon
NAME                      READY   STATUS             RESTARTS        AGE
web4.0-696cc7c9f5-fw2vx   0/1     CrashLoopBackOff   6 (4m7s ago)    9m47s
web4.0-696cc7c9f5-z4kvb   0/1     CrashLoopBackOff   6 (3m47s ago)   9m47s

$ k logs -n moon -f web4.0-696cc7c9f5-z4kvb
sh: can't create /etc/date.log: Read-only file system
```

```bash
$ k get deployments.apps -n moon web4.0 -o yaml > web.yaml

$ cat web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: web4.0
  name: web4.0
  namespace: moon
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web4.0
  template:
    metadata:
      labels:
        app: web4.0
    spec:
      containers:
      - command:
        - sh
        - -c
        - date > /etc/date.log && sleep 1d
        image: busybox:1.32.0
        imagePullPolicy: IfNotPresent
        name: container
        securityContext:
          readOnlyRootFilesystem: true
        volumeMounts:
        - mountPath: /etc
          name: tmp
      volumes:
      - name: tmp
        emptyDir: {}
...

$ k apply -f web.yaml
$ k get pods -n moon
NAME                      READY   STATUS    RESTARTS   AGE
web4.0-748699b598-cqrz8   1/1     Running   0          18s
web4.0-748699b598-xhbcm   1/1     Running   0          19s
```

# Runtime Security - Auditing

## Auditing-enable-audit-logs

Apiserver에 Audit Logging을 설정함.
로그 경로는 호스트와 컨테이너 안 모두 `/etc/kubernetes/audit-logs/audit.log`여야 함.
사용할 기존 Audit Policy는 `/etc/kubernetes/audit-policy/policy.yaml`에 있음. 이 경로는 호스트와 컨테이너 안에서 동일해야 함.
인자 `--audit-log-maxsize=7`을 설정함.
인자 `--audit-log-maxbackup=2`를 설정함.

```bash
# 로그 경로는 없지만, kube-apiserver.yaml에서 볼륨 타입을 DirectoryOrCreate로 지정하여 자동으로 생성되게끔 설정

$ ls /etc/kubernetes/audit-log/audit.log
ls: cannot access '/etc/kubernetes/audit-log/audit.log': No such file or directory

$ cat /etc/kubernetes/audit-policy/policy.yaml
# /etc/kubernetes/audit/policy.yaml
apiVersion: audit.k8s.io/v1
kind: Policy
rules:

# log Secret resources audits, level Metadata
- level: Metadata
  resources:
  - group: ""
    resources: ["secrets"]

# log node related audits, level RequestResponse
- level: RequestResponse
  userGroups: ["system:nodes"]

# for everything else don't log anything
- level: None

$ grep -A2 'audit' /etc/kubernetes/manifests/kube-apiserver.yaml
    - --audit-policy-file=/etc/kubernetes/audit-policy/policy.yaml
    - --audit-log-path=/etc/kubernetes/audit-logs/audit.log
    - --audit-log-maxsize=7
    - --audit-log-maxbackup=2
--
    - mountPath: /etc/kubernetes/audit-policy/policy.yaml
      name: audit
      readOnly: true
    - mountPath: /etc/kubernetes/audit-logs/
      name: audit-log
      readOnly: false
--
  - name: audit
    hostPath:
      path: /etc/kubernetes/audit-policy/policy.yaml
      type: File
  - name: audit-log
    hostPath:
      path: /etc/kubernetes/audit-logs/
      type: DirectoryOrCreate

# 로그 확인
$ head -n 1 /etc/kubernetes/audit-logs/audit.log
{"kind":"Event","apiVersion":"audit.k8s.io/v1","level":"RequestResponse","auditID":"da1c6b8d-253b-4138-b2b0-331ee54fb093","stage":"RequestReceived","requestURI":"/apis/storage.k8s.io/v1/csinodes/controlplane?resourceVersion=0","verb":"get","user":{"username":"system:node:controlplane","groups":["system:nodes","system:authenticated"],"extra":{"authentication.kubernetes.io/credential-id":["X509SHA256=cdbca18925b4afbf685708f77c1451cc5877a39046989ea15477306908c4e59a"]}},"sourceIPs":["172.30.1.2"],"userAgent":"kubelet/v1.37.1 (linux/amd64) kubernetes/f78e722","objectRef":{"resource":"csinodes","name":"controlplane","apiGroup":"storage.k8s.io","apiVersion":"v1"},"requestReceivedTimestamp":"2026-11-08T08:26:25.538849Z","stageTimestamp":"2026-11-08T08:26:25.538849Z"}
```

# System Hardening - Kernel Hardening Tools

## apparmor

다음 AppArmor 프로파일들이 `node01`에서 사용 가능한지 확인하라는 요청을 받음:

docker-default
snap.lxd.lxc
ftpd
tcpdump

노드 `controlplane`에 `/root/profiles.txt` 파일을 생성함. 이 파일에는 `node01`에서 사용 가능한 프로파일 이름만 포함되어야 함.

```bash
# controlplane
$ ssh node01
Last login: Wed Jun 17 06:26:38 2026 from 10.244.0.152

# node01
root@node01:~$ aa-status | grep docker-default
   docker-default
root@node01:~$ aa-status | grep snap.lxd.lxc
root@node01:~$ aa-status | grep ftpd
root@node01:~$ aa-status | grep tcpdump
   tcpdump
root@node01:~$ exit

# controlplane
$ echo "docker-default" > /root/profiles.txt
$ echo -e "tcpdump" >> /root/profiles.txt

$ cat /root/profiles.txt
docker-default
tcpdump
```

Namespace `moon`에 `spacecow`라는 이름의 기존 Deployment가 있음.
이 Deployment는 AppArmor 프로파일 `docker-default`를 사용하도록 설정되어야 하지만, 뭔가 잘못된 것으로 보임.
이를 수정함.

```bash
$ k get pods -n moon
NAME                        READY   STATUS                 RESTARTS   AGE
spacecow-698b75b957-g68mz   0/1     CreateContainerError   0          4m59s
spacecow-698b75b957-p7lks   0/1     CreateContainerError   0          4m59s
spacecow-698b75b957-t78wk   0/1     CreateContainerError   0          4m59s

$ k describe pods -n moon spacecow-698b75b957-g68mz
Name:             spacecow-698b75b957-g68mz
Namespace:        moon
Node:             node01/172.30.2.2
...
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  5m8s               default-scheduler  Successfully assigned moon/spacecow-698b75b957-g68mz to node01
  Normal   Pulled     10s (x25 over 5m)  kubelet            spec.containers{httpd}: Container image "httpd:2.4.52-alpine" already present on machine and can be accessed by the pod
  Warning  Failed     10s (x25 over 5m)  kubelet            spec.containers{httpd}: Error: failed to get container spec opts: failed to generate apparmor spec opts: apparmor profile not found docker

$ k get deployments.apps -n moon spacecow -o yaml > spacecow.yaml

# profile 변경 전
$ grep -i -C2 docker spacecow.yaml
      securityContext:
        appArmorProfile:
          localhostProfile: docker
          type: Localhost
      terminationGracePeriodSeconds: 30

# profile 변경 후
$ grep -i -C2 docker spacecow.yaml
      securityContext:
        appArmorProfile:
          localhostProfile: docker-default
          type: Localhost
      terminationGracePeriodSeconds: 30

$ k apply -f spacecow.yaml
Warning: resource deployments/spacecow is missing the kubectl.kubernetes.io/last-applied-configuration annotation which is required by kubectl apply. kubectl apply should only be used on resources created declaratively by either kubectl create --save-config or kubectl apply. The missing annotation will be patched automatically.
deployment.apps/spacecow configured

$ k get pods -n moon
NAME                        READY   STATUS    RESTARTS   AGE
spacecow-5dd695bf89-9968p   1/1     Running   0          11s
spacecow-5dd695bf89-9tw9r   1/1     Running   0          10s
spacecow-5dd695bf89-rfgsk   1/1     Running   0          12s
```

`/root/profile`에 AppArmor 프로파일이 있음.
이 프로파일은 이름 `docker-nginx-custom`으로 참조되어야 하며, 필요하면 프로파일을 변경함.
이를 노드 `controlplane`과 `node01`에 설치함.

```bash
# 수정 전
$ grep "docker-nginx" /root/profile
profile docker-nginx flags=(attach_disconnected,mediate_deleted) {

# 수정 후
$ grep "docker-nginx" /root/profile
profile docker-nginx-custom flags=(attach_disconnected,mediate_deleted) {

$ apparmor_parser /root/profile

$ aa-status | grep nginx
   docker-nginx-custom

$ scp /root/profile root@node01:/root/profile
profile                                                  100% 1650     2.3MB/s   00:00

$ ssh node01
Last login: Sun Nov  8 08:40:12 2026 from 10.244.5.174

root@node01:~$ grep "docker-nginx" /root/profile
profile docker-nginx-custom flags=(attach_disconnected,mediate_deleted) {

root@node01:~$ apparmor_parser /root/profile
root@node01:~$ aa-status | grep nginx
   docker-nginx-custom
```

# System Hardening - Reduce Attack Surface

## system-hardening-close-open-ports

포트 `1234`에서 리스닝하는 원치 않는 프로세스가 실행 중임.
해당 프로세스를 종료(kill)하고 바이너리를 삭제함.

```bash
$ ps -ef | grep 1234
root       14970       1  0 08:50 ?        00:00:00 /bin/app1 -l -v -p 1234
root       19483   14996  0 08:52 pts/1    00:00:00 grep --color=auto 1234

$ which app1
/usr/bin/app1

$ ls -l /proc/14970/exe
lrwxrwxrwx 1 root root 0 Nov  8 08:50 /proc/14970/exe -> /usr/bin/app1

# 프로세스 종료
$ kill -9 14970
$ ps -ef | grep 1234
root       25649   14996  0 08:55 pts/1    00:00:00 grep --color=auto 1234

# 바이너리 삭제
$ rm -rf /usr/bin/app1
$ ls /usr/bin/app1
ls: cannot access '/usr/bin/app1': No such file or directory
```

## system-hardening-manage-packages

팀이 패키지 매니저로 설치하는 대신 DaemonSet을 통해 `kube-bench`를 사용하기로 결정함.
기본 패키지 매니저를 사용하여 `kube-bench` 패키지를 제거함.

```bash
$ cat /etc/os-release
PRETTY_NAME="Ubuntu 24.04.5 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.5 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=noble
LOGO=ubuntu-logo

$ dpkg -l | grep kube-bench
ii  kube-bench                              0.6.5                                            amd64        The Kubernetes Bench for Security is a Go application that checks whether Kubernetes is deployed according to security best practices

$ which kube-bench
/usr/local/bin/kube-bench

# kube-bench 패키지 정보 확인
$ apt show kube-bench
Package: kube-bench
Version: 0.6.5
Status: install ok installed
Maintainer: Yoav Rotem <yoav.rotem@aquasec.com>
Installed-Size: 24.5 MB
Homepage: https://github.com/aquasecurity/kube-bench
Vendor: Aqua Security
Download-Size: unknown
APT-Manual-Installed: yes
APT-Sources: /var/lib/dpkg/status
Description: The Kubernetes Bench for Security is a Go application that checks whether Kubernetes is deployed according to security best practices

# 패키지 제거
$ apt-get remove -y kube-bench
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages will be REMOVED:
  kube-bench
0 upgraded, 0 newly installed, 1 to remove and 3 not upgraded.
After this operation, 24.5 MB disk space will be freed.
(Reading database ... 177591 files and directories currently installed.)
Removing kube-bench (0.6.5) ...
dpkg: warning: while removing kube-bench, directory '/usr/local/bin' not empty so not removed

# 패키지 제거 확인
$ which kube-bench
```

`vsftpd` 패키지가 설치되어 있음.
삭제(uninstall)하지 말고, 서비스만 중지함.

```bash
$ systemctl status vsftpd
● vsftpd.service - vsftpd FTP server
     Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-11-08 08:58:51 UTC; 4min 56s ago
    Process: 16958 ExecStartPre=/bin/mkdir -p /var/run/vsftpd/empty (code=exited, stat>
   Main PID: 16960 (vsftpd)
      Tasks: 1 (limit: 2649)
     Memory: 712.0K (peak: 964.0K)
        CPU: 8ms
     CGroup: /system.slice/vsftpd.service
             └─16960 /usr/sbin/vsftpd /etc/vsftpd.conf

Nov 08 08:58:51 controlplane systemd[1]: Starting vsftpd.service - vsftpd FTP server...
Nov 08 08:58:51 controlplane systemd[1]: Started vsftpd.service - vsftpd FTP server.

$ systemctl stop vsftpd
$ systemctl status vsftpd
○ vsftpd.service - vsftpd FTP server
     Loaded: loaded (/usr/lib/systemd/system/vsftpd.service; enabled; preset: enabled)
     Active: inactive (dead) since Sun 2026-11-08 09:03:54 UTC; 4s ago
   Duration: 5min 2.869s
    Process: 16958 ExecStartPre=/bin/mkdir -p /var/run/vsftpd/empty (code=exited, stat>
    Process: 16960 ExecStart=/usr/sbin/vsftpd /etc/vsftpd.conf (code=killed, signal=TE>
   Main PID: 16960 (code=killed, signal=TERM)
        CPU: 8ms

Nov 08 08:58:51 controlplane systemd[1]: Starting vsftpd.service - vsftpd FTP server...
Nov 08 08:58:51 controlplane systemd[1]: Started vsftpd.service - vsftpd FTP server.
Nov 08 09:03:54 controlplane systemd[1]: Stopping vsftpd.service - vsftpd FTP server...
Nov 08 09:03:54 controlplane systemd[1]: vsftpd.service: Deactivated successfully.
Nov 08 09:03:54 controlplane systemd[1]: Stopped vsftpd.service - vsftpd FTP server.
```

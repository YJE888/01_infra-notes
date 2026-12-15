# Lab

## CIS(Center for Internet Security)

/root 아래에 CIS-CAT Pro 평가 도구(Assessor)인 Assessor-CLI가 설치되어 있습니다.

/root 아래의 Assessor 폴더 안에 도구를 실행하는 Assessor-CLI.sh 스크립트가 있습니다. 이 스크립트로 index.html이라는 보고서를 만들어 /var/www/html/ 디렉터리에 저장하세요.

완료하면 터미널 위쪽의 평가 보고서(Assessment Report) 탭에서 보고서를 볼 수 있습니다.

도구에서 쓸 수 있는 파라미터를 보려면 다음을 실행하세요.

```bash
sh /root/Assessor/Assessor-CLI.sh -h
```

대화형 모드(Interactive Mode)로 테스트를 실행하고 다음 설정을 사용하세요.

- 벤치마크/데이터 스트림 모음(Benchmarks/Data-Stream Collections): CIS Ubuntu Linux 24.04 LTS Benchmark v2.0.0
- 프로필(Profile): Level 1 - Server

> 해설

```bash
$ pwd
/root/Assessor

$ ./Assessor-CLI.sh -h
 -i,--interactive                                  Proceed interactively
  -rd,--reports-dir <REPORTS-DIR>                   Path to a directory specifying the location to
                                                   which output reports are saved
 -rp,--report-prefix <REPORT-PREFIX>               Override the default report name.  Timestamp
                                                   information will be appended to the report
                                                   prefix, except when the -nts option is included
                                                   as well.
 -nts,--no-timestamp                               Do not include the auto-generated timestamp as
                                                   part of the report name.

# timestamp 비활성화 옵션을 추가하지 않아 파일명이 지저분해짐
# $ ls /var/www/html/
# index-20261128T230400Z.html  index.html

$ ./Assessor-CLI.sh -i -rd /var/www/html -rp index -nts

Loading Benchmarks/Data-Stream Collections

Available Benchmarks/Data-Stream Collections:
 1. CIS Google Chrome Group Policy Benchmark v1.1.0
 2. CIS Microsoft Windows 10 Enterprise Benchmark v5.0.0
 3. CIS Microsoft Windows 10 Stand-alone Benchmark v5.0.0
 4. CIS Microsoft Windows 11 Enterprise Benchmark v5.1.0
 5. CIS Ubuntu Linux 24.04 LTS Benchmark v2.0.0
 > Select Content # (max 5): 5
Assessment File CIS_Ubuntu_Linux_24.04_LTS_Benchmark_v2.0.0-xccdf.xml has a valid Signature.
Profiles:
1. Level 1 - Server
2. Level 2 - Server
3. Level 1 - Workstation
4. Level 2 - Workstation

Selected 'CIS Ubuntu Linux 24.04 LTS Benchmark'

 > Select Profile # (max 4): 1


-----------------------------------------------------------------------------
 ***** Assessment Results Summary *****
-----------------------------------------------------------------------------
   Total # of Results: 332
 Total Scored Results: 246
           Total Pass: 144
           Total Fail: 102
          Total Error: 0
        Total Unknown: 0
 Total Not Applicable: 0
    Total Not Checked: 10
   Total Not Selected: 74
  Total Informational: 2
-----------------------------------------------------------------------------
 ***** Assessment Scoring *****
-----------------------------------------------------------------------------
         Score Earned: 144.0
    Maximum Available: 246.0
                Total: 58.54%
-----------------------------------------------------------------------------

- Generating Checklist Results...

Ending Assessment - Date & Time: 11-28-2026 23:04:00
Total Assessment Time: 42 seconds
- Generating Asset Reporting Format.
  - Generating Report Request.
- Generating Data-Stream Collection.
- Data-Stream Collection Generated.
  - Collecting Checklist Results.
  - Combining Results.
  - Saving Results.
- Asset Reporting Format Generated.

 ***** Writing Assessment Results *****
 - Reports saving to /var/www/html
 -- index-20261128T230400Z.html
Assessment Complete for Checklist: CIS Ubuntu Linux 24.04 LTS Benchmark
-----------------------------------------------------------
Disconnecting Session.
Finished Assessment 1/1
Exiting; Exit Code: 0
```

## Kube-bench

모든 대상(target)에 대해 kube-bench 점검을 실행하고 결과를 확인하세요.

```bash
# --target=all 같은 옵션은 없음
# 모든 대상에 대해 실행하려면 kube-bench run을 실행
$ kube-bench run
unable to get benchmark version. error: config file is missing 'version_mapping' section

$kube-bench version
0.12.0

# version_mapping이 없는 것으로 봐서 제대로된 config를 참조하고 있지 않은것으로 보여 파일 경로 지정
$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml
```

`Etcd Node Configuration`(etcd 노드 구성) 항목에서 통과(PASS)한 테스트는 몇 개입니까?

```bash
# 잘못된 값을 넣으면 어떤 값을 넣어야되는지 확인할 수 있음
$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --targets test

# The specified --targets "test" are not configured for the CIS Benchmark cis-1.10\n Valid targets [master node controlplane etcd policies]

$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --targets etcd
[INFO] 2 Etcd Node Configuration
[INFO] 2 Etcd Node Configuration
[PASS] 2.1 Ensure that the --cert-file and --key-file arguments are set as appropriate (Automated)
[PASS] 2.2 Ensure that the --client-cert-auth argument is set to true (Automated)
[PASS] 2.3 Ensure that the --auto-tls argument is not set to true (Automated)
[PASS] 2.4 Ensure that the --peer-cert-file and --peer-key-file arguments are set as appropriate (Automated)
[PASS] 2.5 Ensure that the --peer-client-cert-auth argument is set to true (Automated)
[PASS] 2.6 Ensure that the --peer-auto-tls argument is not set to true (Automated)
[PASS] 2.7 Ensure that a unique Certificate Authority is used for etcd (Manual)

== Summary etcd ==
7 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
7 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

"1.3.1 --terminated-pod-gc-threshold 인자가 적절히 설정되어 있는지 확인 테스트의 경고(WARN)를 해결하세요. 해당 테스트의 Remediation(조치 방법) 섹션에 나온 절차를 그대로 따르세요.

kube-bench로 특정 테스트만 실행하려면 --check 파라미터를 쓰면 됩니다. 예를 들어 1.3.1 테스트만 점검하려면 다음 명령을 실행합니다.

```bash
kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.3.1"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.3 Controller Manager
[WARN] 1.3.1 Ensure that the --terminated-pod-gc-threshold argument is set as appropriate (Manual)

== Remediations master ==
1.3.1 Edit the Controller Manager pod specification file /etc/kubernetes/manifests/kube-controller-manager.yaml
on the control plane node and set the --terminated-pod-gc-threshold to an appropriate threshold,
for example, --terminated-pod-gc-threshold=10


== Summary master ==
0 checks PASS
0 checks FAIL
1 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
0 checks FAIL
1 checks WARN
0 checks INFO

$ grep -ir 'threshold' /etc/kubernetes/manifests/kube-controller-manager.yaml
    - --terminated-pod-gc-threshold=10

$ crictl ps
CONTAINER           IMAGE               CREATED             STATE               NAME                      ATTEMPT             POD ID              POD                                    NAMESPACE
7c2424a64bf61       364b3c3d9ec19       4 seconds ago       Running             kube-controller-manager   0                   7cf9792066a25       kube-controller-manager-controlplane   kube-system

$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.3.1"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.3 Controller Manager
[PASS] 1.3.1 Ensure that the --terminated-pod-gc-threshold argument is set as appropriate (Manual)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

실패(FAIL)한 테스트 1.1.12 etcd 데이터 디렉터리의 소유자가 etcd:etcd로 설정되어 있는지 확인을 해결하세요. 해당 테스트의 Remediation(조치 방법) 섹션에 나온 절차를 그대로 따르세요.

```bash
$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.1.12"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.1 Control Plane Node Configuration Files
[FAIL] 1.1.12 Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)

== Remediations master ==
1.1.12 On the etcd server node, get the etcd data directory, passed as an argument --data-dir,
from the command 'ps -ef | grep etcd'.
Run the below command (based on the etcd data directory found above).
For example, chown etcd:etcd /var/lib/etcd


== Summary master ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

$ chown etcd:etcd /var/lib/etcd

$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.1.12"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.1 Control Plane Node Configuration Files
[PASS] 1.1.12 Ensure that the etcd data directory ownership is set to etcd:etcd (Automated)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

실패(FAIL)한 테스트 1.4.1: --profiling 인자가 false로 설정되어 있는지 확인을 해결하세요. 해당 테스트의 Remediation(조치 방법) 섹션에 나온 절차를 그대로 따르세요.

```bash
$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.4.1"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.4 Scheduler
[FAIL] 1.4.1 Ensure that the --profiling argument is set to false (Automated)

== Remediations master ==
1.4.1 Edit the Scheduler pod specification file /etc/kubernetes/manifests/kube-scheduler.yaml file
on the control plane node and set the below parameter.
--profiling=false


== Summary master ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
0 checks PASS
1 checks FAIL
0 checks WARN
0 checks INFO

$ grep -ir 'profiling' /etc/kubernetes/manifests/kube-scheduler.yaml
    - --profiling=false

$ kube-bench run --config-dir ~/cfg --config ~/cfg/config.yaml --check="1.4.1"
[INFO] 1 Control Plane Security Configuration
[INFO] 1.4 Scheduler
[PASS] 1.4.1 Ensure that the --profiling argument is set to false (Automated)

== Summary master ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 2 Etcd Node Configuration

== Summary etcd ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 3 Control Plane Configuration

== Summary controlplane ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 4 Worker Node Security Configuration

== Summary node ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

[INFO] 5 Kubernetes Policies

== Summary policies ==
0 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO

== Summary total ==
1 checks PASS
0 checks FAIL
0 checks WARN
0 checks INFO
```

kube-bench를 다시 실행해서, 조치한 아래 테스트들이 모두 [PASS]로 나오는지 확인할 수 있습니다.

1.3.1 --terminated-pod-gc-threshold 인자가 적절히 설정되어 있는지 확인
1.1.12 etcd 데이터 디렉터리의 소유자가 etcd:etcd로 설정되어 있는지 확인
1.4.1: --profiling 인자가 false로 설정되어 있는지 확인

이 테스트들은 모두 kube-controller-manager, kube-scheduler, etcd 같은 컨트롤 플레인 쿠버네티스 구성요소에 대한 테스트입니다. kube-bench에서는 이것들이 master라는 대상(target) 그룹으로 묶여 있습니다. 이 그룹의 테스트만 실행하려면 다음 명령을 씁니다.

kube-bench run --targets="master"

사용할 수 있는 대상 목록은 [master node controlplane etcd policies]입니다. 여러 대상을 쉼표로 구분해서 한 번에 실행할 수도 있습니다.

kube-bench run --targets="master,etcd"

## Service Accounts

매번 토큰을 복사해서 붙여 넣을 필요는 없습니다. Dashboard 애플리케이션은 파드 안에 마운트된 ServiceAccount 자격 증명에서 토큰을 자동으로 읽도록 만들어져 있습니다.

web-dashboard Deployment에는 아직 serviceAccountName이 설정되어 있지 않아서, 파드가 default ServiceAccount를 사용하고 있습니다. Deployment를 수정해서 파드가 새로 만든 dashboard-sa ServiceAccount를 사용하게 하세요. 파드 템플릿(spec.template.spec)에 serviceAccountName: dashboard-sa를 설정하면 됩니다.

그러면 쿠버네티스가 파드를 교체합니다. 새 파드가 Running 상태가 될 때까지 기다린 뒤 Dashboard 애플리케이션 화면을 새로고침하세요. 파드 목록이 자동으로 보일 것입니다.

```bash
$ k get pods -o yaml | grep -i service
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
    enableServiceLinks: true
    serviceAccount: dashboard-sa
    serviceAccountName: dashboard-sa
        - serviceAccountToken:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
```

보안 감사 결과, web-dashboard Deployment의 ServiceAccount 토큰 설정이 규정에 맞지 않아 보안 취약점으로 이어질 수 있다는 점이 발견되었습니다.
기본 자동 토큰 마운트 방식은 자격 증명을 불필요하게 노출합니다. 다음 단계에서는 ServiceAccount의 자동 토큰 마운트를 비활성화한 뒤, projected volume을 사용해 Deployment에 토큰을 직접 주입하는 방식으로 이 문제를 해결합니다.

default 네임스페이스에 있는 기존 ServiceAccount dashboard-sa를 수정해서 API 자격 증명의 자동 마운트를 비활성화하세요(automountServiceAccountToken: false).
그다음 기존 web-dashboard Deployment를 수정해서, token이라는 이름의 projected volume으로 ServiceAccount 토큰을 주입하세요. 그러면 토큰 파일을 다시 아래 경로에서 사용할 수 있습니다.
/var/run/secrets/kubernetes.io/serviceaccount/token
볼륨은 /var/run/secrets/kubernetes.io/serviceaccount 디렉터리에 읽기 전용으로 마운트하고, 토큰은 token 파일에 기록되도록 하세요(path: token).

참고: Deployment 매니페스트 파일은 ~/web-dashboard/deployment.yaml에 있습니다.

```bash
$ k get sa -o yaml dashboard-sa
apiVersion: v1
automountServiceAccountToken: false
kind: ServiceAccount
metadata:
  creationTimestamp: "2026-11-29T06:51:04Z"
  name: dashboard-sa
  namespace: default
  resourceVersion: "2523"
  uid: ca7143c4-1dfc-4aed-9071-758d48480b88

$ deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-dashboard
  namespace: default
  labels:
    name: web-dashboard
spec:
  replicas: 1
  selector:
    matchLabels:
      name: web-dashboard
  template:
    metadata:
      labels:
        name: web-dashboard
    spec:
      containers:
      - name: web-dashboard
        image: gcr.io/kodekloud/customimage/my-kubernetes-dashboard
        ports:
        - containerPort: 8080
        env:
        - name: PYTHONUNBUFFERED
          value: "1"
        volumeMounts:
        - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
          readOnly: true
          name: token
      volumes:
      - name: token
        projected:
          sources:
          - serviceAccountToken:
              path: token
              expirationSeconds: 7200
              audience: vault
      serviceAccountName: dashboard-sa
```

## View Certificates

kubectl이 갑자기 명령에 응답하지 않습니다. 확인해 보세요! 누군가 최근에 /etc/kubernetes/manifests/etcd.yaml 파일을 수정했습니다.

문제를 조사하고 해결하세요. 해결한 뒤에는 kubectl이 응답할 때까지 잠시 기다리세요. ETCD 컨테이너의 로그를 확인하세요.

이 실습 환경은 Docker가 아니라 containerd를 사용합니다. crictl ps -a | grep etcd와 crictl logs <container-id>를 실행하세요. crictl logs에서 컨테이너를 찾을 수 없다고 나오면, 새로 재시도한 컨테이너로 교체된 것입니다. 컨테이너 목록을 다시 조회해서 가장 최신 ID를 쓰거나, /var/log/pods/kube-system*etcd-controlplane*\*/etcd/ 아래의 로그 파일을 읽으세요.
/etc/kubernetes/manifests/ 디렉터리에 매니페스트 백업 파일을 두지 마세요. kubelet은 이 디렉터리에 있는 모든 매니페스트를 실행합니다.

```bash
$ crictl ps -a | grep etcd
34ecbcdd1fecf       270fbeb697171       About a minute ago   Exited              etcd                      5                   8649c8d36a507       etcd-controlplane                      kube-system

# 파일이 없다는 에러 확인
$ crictl logs 34ecbcdd1fecf
2026-11-29T07:48:45.918080989Z stderr F {"level":"error","ts":"2026-11-29T07:48:45.918051Z","caller":"embed/etcd.go:908","msg":"setting up serving from embedded etcd failed.","error":"open /etc/kubernetes/pki/etcd/server-certificate.crt: no such file or directory","stacktrace":"go.etcd.io/etcd/server/v3/embed.(*Etcd).errHandler\n\tgo.etcd.io/etcd/server/v3/embed/etcd.go:908\ngo.etcd.io/etcd/server/v3/embed.(*Etcd).startHandler.func1\n\tgo.etcd.io/etcd/server/v3/embed/etcd.go:902"}
2026-11-29T07:48:45.91817428Z stderr F {"level":"info","ts":"2026-11-29T07:48:45.918093Z","caller":"etcdmain/main.go:44","msg":"notifying init daemon"}
2026-11-29T07:48:45.918185723Z stderr F {"level":"info","ts":"2026-11-29T07:48:45.918121Z","caller":"etcdmain/main.go:50","msg":"successfully notified init daemon"}
2026-11-29T07:48:45.91819835Z stderr F {"level":"fatal","ts":"2026-11-29T07:48:45.918128Z","caller":"etcdmain/etcd.go:172","msg":"listener failed","error":"open /etc/kubernetes/pki/etcd/server-certificate.crt: no such file or directory","stacktrace":"go.etcd.io/etcd/server/v3/etcdmain.startEtcdOrProxyV2\n\tgo.etcd.io/etcd/server/v3/etcdmain/etcd.go:172\ngo.etcd.io/etcd/server/v3/etcdmain.Main\n\tgo.etcd.io/etcd/server/v3/etcdmain/main.go:40\nmain.main\n\tgo.etcd.io/etcd/server/v3/main.go:31\nruntime.main\n\truntime/proc.go:290"}

# /var/log/pods/etcd명 로그 확인
$ tail /var/log/pods/kube-system_etcd-controlplane_0539575890a6ece36478b4fd03decd7e/etcd/5.log
# 파일이 없다는 에러 확인
2026-11-29T07:48:45.918026609Z stderr F {"level":"error","ts":"2026-11-29T07:48:45.917966Z","caller":"embed/serve.go:156","msg":"registerGateway failed","error":"open /etc/kubernetes/pki/etcd/server-certificate.crt: no such file or directory", "stacktrace":"go.etcd.io/etcd/server/v3/embed.(*serveCtx).serve\n\tgo.etcd.io/etcd/server/v3/embed/serve.go:156\ngo.etcd.io/etcd/server/v3/embed.(*Etcd).serveClients.func1\n\tgo.etcd.io/etcd/server/v3/embed/etcd.go:803\ngo.etcd.io/etcd/server/v3/embed.(*Etcd).startHandler.func1\n\tgo.etcd.io/etcd/server/v3/embed/etcd.go:902"}

# 파일명 확인
$ ls /etc/kubernetes/pki/etcd/server.crt

# etcd 파일 수정
$ grep -ir 'server.crt' etcd.yaml
    - --cert-file=/etc/kubernetes/pki/etcd/server.crt

$ ps -ef | grep etcd
root       27302   27160  0 07:53 ?        00:00:00 etcd --advertise-client-urls=https://192.168.141.160:2379 --cert-file=/etc/kubernetes/pki/etcd/server.crt --client-cert-auth=true --data-dir=/var/lib/etcd --feature-gates=InitialCorruptCheck=true --initial-advertise-peer-urls=https://192.168.141.160:2380 --initial-cluster=controlplane=https://192.168.141.160:2380 --key-file=/etc/kubernetes/pki/etcd/server.key --listen-client-urls=https://127.0.0.1:2379,https://192.168.141.160:2379 --listen-metrics-urls=http://127.0.0.1:2381 --listen-peer-urls=https://192.168.141.160:2380 --name=controlplane --peer-cert-file=/etc/kubernetes/pki/etcd/peer.crt --peer-client-cert-auth=true --peer-key-file=/etc/kubernetes/pki/etcd/peer.key --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt --snapshot-count=10000 --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt --watch-progress-notify-interval=5s
```

kube-api server가 또 멈췄습니다! 확인해 보세요. kube-api server 로그를 살펴보고 근본 원인을 찾아서 문제를 해결하세요.

crictl ps -a 명령으로 kube-api server 컨테이너를 찾고, crictl logs container-id 명령으로 로그를 확인하세요.
POD ID가 아니라 CONTAINER ID(crictl ps -a 출력의 첫 번째 열)를 쓰세요. 컨테이너가 계속 죽고 새 시도로 교체되기 때문에, crictl logs에서 컨테이너를 찾을 수 없다고 나오면 목록을 다시 조회해서 가장 최신 ID를 쓰세요. 또는 /var/log/pods/kube-system*kube-apiserver-controlplane*\*/kube-apiserver/ 아래의 로그 파일을 읽으세요.

```bash
$ crictl ps -a | grep api
6a48272f7ce98       bec5f0e1e2eeb       About a minute ago   Exited              kube-apiserver            5                   b255f0eadcaea       kube-apiserver-controlplane            kube-system

# apiserver가 etcd(127.0.0.1:2379)에 TLS로 접속을 시도
# 그런데 etcd 서버 인증서를 검증할 CA가 맞지 않아서 x509: certificate signed by unknown authority 에러 발생
# 결국 etcd에 연결하지 못하고 error creating storage factory로 종료

$ crictl logs --tail 3 cdd641e48bb21
W1129 08:03:16.219575       1 logging.go:55] [core] [Channel #1 SubChannel #4] grpc: addrConn.createTransport failed to connect to {Addr: "127.0.0.1:2379", ServerName: "127.0.0.1:2379", }. Err: connection error: desc = "transport: authentication handshake failed: tls: failed to verify certificate: x509: certificate signed by unknown authority"
W1129 08:03:16.604199       1 logging.go:55] [core] [Channel #2 SubChannel #3] grpc: addrConn.createTransport failed to connect to {Addr: "127.0.0.1:2379", ServerName: "127.0.0.1:2379", }. Err: connection error: desc = "transport: authentication handshake failed: tls: failed to verify certificate: x509: certificate signed by unknown authority"
E1129 08:03:19.560643       1 run.go:72] "command failed" err="error creating storage factory: etcd grpc connection not ready: context deadline exceeded"

$ ls /etc/kubernetes/pki/etcd/
ca.crt  healthcheck-client.crt  peer.crt  server.crt
ca.key  healthcheck-client.key  peer.key  server.key

$ grep -ir etcd ../manifests/kube-apiserver.yaml
    - --etcd-cafile=/etc/kubernetes/pki/ca.crt
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=https://127.0.0.1:2379

# etcd ca 경로 수정
$ grep -ir etcd ../manifests/kube-apiserver.yaml
    - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=https://127.0.0.1:2379
```

## Certificates API

새 팀원 akshay가 합류했습니다. 그가 우리 클러스터에 접근할 수 있어야 합니다. 인증서 서명 요청(CSR) 파일은 /root 경로에 있습니다.

akshay.csr 파일의 내용으로 akshay라는 이름의 CertificateSigningRequest 오브젝트를 만드세요.

쿠버네티스 1.19부터 CSR에는 certificates.k8s.io/v1 API를 사용합니다.
CSR의 spec에 다음 필드를 설정하세요.

request: /root/akshay.csr의 내용을 base64로 인코딩해서 한 줄로 넣은 값 (cat /root/akshay.csr | base64 | tr -d "\n" 또는 base64 -w 0 /root/akshay.csr)
signerName: kubernetes.io/kube-apiserver-client (API server에 대한 클라이언트 인증용 기본 제공 signer)
usages: client auth

[CSR 매니페스트 예시](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/#normal-user)는 쿠버네티스 공식 문서에 있습니다:

```bash
# -w 0 으로 줄바꿈 없이 한줄로 출력
$ cat akshay.csr | base64 -w 0
LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0KTUlJQ1ZqQ0NBVDRDQVFBd0VURVBNQTBHQTFVRUF3d0dZV3R6YUdGNU1JSUJJakFOQmdrcWhraUc5dzBCQVFFRgpBQU9DQVE4QU1JSUJDZ0tDQVFFQWtBL00vSjFuRUE4VG5saFNwcVFyeHMvdUZLSmxSMEdnRURJS0NESGFOUFFrCktGcDlkdXFkaEJ3L0VBNW8xdllBK3BVRVQ0RHJtajB0QmxxTVlaWGV3S2hFVnBkSURBQm5xMTBhU09JRHlScUUKKzlSL2Ivb0xXcHZjS1dCT3pySGE4TC9UV2RDU1BXcVJGbEpueTlWVXlPaW5iMDkxVjI5bENlRHBaby9kdjU0ZQpncmtCajluWkorN3k0bmplUDUrT0x4bGlhZVF0ZW0ya0xRemRUc1VxSE9Idy9NRUdVZG5CU3N3UlpkeS9WaEFvCmxtSGlBYStQTXQ5M3g3WFZhMjhRd0RRaStxVWVuV2QwZS92MDBNRDBrcm9uY1g1dUdISmQ0Tmc1a1NwRElMRk0KdW8wbzZpb1NkNURKdUl5NDlDTGp0ZTBlTzNNSm9zNFRJZktTSzdUaC9RSURBUUFCb0FBd0RRWUpLb1pJaHZjTgpBUUVMQlFBRGdnRUJBQms1N1FZak5rWTM5UWRXL1BGU0xvdWN0TTlieVRZSUx6MEEyMGgwMEduT3lCbHJWMUZUCnlwTXhUZFRWQlJWNlN4YlhMNXJydmpCdFQ5MWQ2a1lBVUppU1U0WVN1R0dvSHJEYmF6KzVnbXZ5Tnp0cStFaTkKMTIyTXpicGRaUDVYeDQ3aXBaWS93Y0lGUW01dHhtRHhZYTY0WHJoeG45RkRiTEpuZUFKS1NuMzJyR3RkTTFxUwp5cElkeFRHbVdDckxvd3ZRS1lKQkIyVXowY3loYnk0QmFDazgybnluZ1g3Y1pFNGowaHNvSkdFdDkvelVkVEVOCkYxNUlIZ0FHQjdDRnptSUJ4TDJzSUJHQzcyTzVGbnhtRWhleGdvVEdJVGNmZzc0dmRMcXIzUkQ2ejhVakZKOUYKYWp1d1Y0dVA0VmxmM3EvVUQ5dVB0eENwOTlaMXhPeDdJRnM9Ci0tLS0tRU5EIENFUlRJRklDQVRFIFJFUVVFU1QtLS0tLQo=

$ cat csr.yaml
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: akshay # example
spec:
  # This is an encoded CSR. Change this to the base64-encoded contents of myuser.csr
  request: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURSBSRVFVRVNULS0tLS0KTUlJQ1ZqQ0NBVDRDQVFBd0VURVBNQTBHQTFVRUF3d0dZV3R6YUdGNU1JSUJJakFOQmdrcWhraUc5dzBCQVFFRgpBQU9DQVE4QU1JSUJDZ0tDQVFFQWtBL00vSjFuRUE4VG5saFNwcVFyeHMvdUZLSmxSMEdnRURJS0NESGFOUFFrCktGcDlkdXFkaEJ3L0VBNW8xdllBK3BVRVQ0RHJtajB0QmxxTVlaWGV3S2hFVnBkSURBQm5xMTBhU09JRHlScUUKKzlSL2Ivb0xXcHZjS1dCT3pySGE4TC9UV2RDU1BXcVJGbEpueTlWVXlPaW5iMDkxVjI5bENlRHBaby9kdjU0ZQpncmtCajluWkorN3k0bmplUDUrT0x4bGlhZVF0ZW0ya0xRemRUc1VxSE9Idy9NRUdVZG5CU3N3UlpkeS9WaEFvCmxtSGlBYStQTXQ5M3g3WFZhMjhRd0RRaStxVWVuV2QwZS92MDBNRDBrcm9uY1g1dUdISmQ0Tmc1a1NwRElMRk0KdW8wbzZpb1NkNURKdUl5NDlDTGp0ZTBlTzNNSm9zNFRJZktTSzdUaC9RSURBUUFCb0FBd0RRWUpLb1pJaHZjTgpBUUVMQlFBRGdnRUJBQms1N1FZak5rWTM5UWRXL1BGU0xvdWN0TTlieVRZSUx6MEEyMGgwMEduT3lCbHJWMUZUCnlwTXhUZFRWQlJWNlN4YlhMNXJydmpCdFQ5MWQ2a1lBVUppU1U0WVN1R0dvSHJEYmF6KzVnbXZ5Tnp0cStFaTkKMTIyTXpicGRaUDVYeDQ3aXBaWS93Y0lGUW01dHhtRHhZYTY0WHJoeG45RkRiTEpuZUFKS1NuMzJyR3RkTTFxUwp5cElkeFRHbVdDckxvd3ZRS1lKQkIyVXowY3loYnk0QmFDazgybnluZ1g3Y1pFNGowaHNvSkdFdDkvelVkVEVOCkYxNUlIZ0FHQjdDRnptSUJ4TDJzSUJHQzcyTzVGbnhtRWhleGdvVEdJVGNmZzc0dmRMcXIzUkQ2ejhVakZKOUYKYWp1d1Y0dVA0VmxmM3EvVUQ5dVB0eENwOTlaMXhPeDdJRnM9Ci0tLS0tRU5EIENFUlRJRklDQVRFIFJFUVVFU1QtLS0tLQo=
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400  # one day
  usages:
  - client auth

$ k apply -f csr.yaml
certificatesigningrequest.certificates.k8s.io/akshay created

$ k get csr
NAME        AGE   SIGNERNAME                                    REQUESTOR                  REQUESTEDDURATION   CONDITION
akshay      6s    kubernetes.io/kube-apiserver-client           kubernetes-admin           24h                 Pending

# kubectl certificate approve csr명
$ kubectl certificate approve akshay
certificatesigningrequest.certificates.k8s.io/akshay approved

$ k get csr
NAME        AGE     SIGNERNAME                                    REQUESTOR                  REQUESTEDDURATION   CONDITION
akshay      2m45s   kubernetes.io/kube-apiserver-client           kubernetes-admin           24h                 Approved,Issued
```

## KubeConfig

dev-user로 test-cluster-1에 접근하고 싶습니다. /root/my-kube-config 파일의 현재 컨텍스트를, 이 사용자와 클러스터를 쓰는 기존 컨텍스트로 설정하세요.

kubectl config get-contexts --kubeconfig=/root/my-kube-config로 컨텍스트 목록을 확인한 뒤 kubectl config use-context를 사용하세요. 새 컨텍스트를 만들 필요는 없습니다.
중요: 기본 ~/.kube/config 파일을 덮어쓰거나 수정하지 말고, /root/my-kube-config 파일을 옮기지도 마세요.

```bash
$ k config get-contexts --kubeconfig my-kube-config
CURRENT   NAME                         CLUSTER             AUTHINFO    NAMESPACE
          aws-user@kubernetes-on-aws   kubernetes-on-aws   aws-user
          research                     test-cluster-1      dev-user
*         test-user@development        development         test-user
          test-user@production         production          test-user

$ k config use-context research --kubeconfig my-kube-config
Switched to context "research".

$ k config current-context --kubeconfig my-kube-config
research

$ k config get-contexts --kubeconfig my-kube-config
CURRENT   NAME                         CLUSTER             AUTHINFO    NAMESPACE
          aws-user@kubernetes-on-aws   kubernetes-on-aws   aws-user
*         research                     test-cluster-1      dev-user
          test-user@development        development         test-user
          test-user@production         production          test-user
```

kubectl 명령을 실행할 때마다 kubeconfig 파일 옵션을 지정하고 싶지 않습니다.
my-kube-config 파일을 기본 kubeconfig 파일로 설정하고, 기존 ~/.kube/config를 덮어쓰지 않으면서 모든 세션에 계속 적용되도록 하세요. 설정 변경이 재부팅 후와 새 셸 세션에서도 유지되어야 합니다.

참고: ~/.kube/config를 덮어쓰지 말고, 대신 KUBECONFIG 환경 변수를 설정하세요. 현재 세션에도 바로 적용되도록 파일을 source하는 것을 잊지 마세요(예: source ~/.bashrc). my-kube-config 파일은 지금 위치 그대로 두세요.

```bash
$ grep KUBECONFIG ~/.bashrc
export KUBECONFIG=/root/my-kube-config

$ source ~/.bashrc
```

현재 컨텍스트를 research로 설정한 상태에서 클러스터에 접근하려고 합니다. 그런데 뭔가 잘못된 것 같습니다. 문제를 찾아서 해결하세요.

셸이 my-kube-config를 사용하고 있는지 확인하세요(이전 작업 이후 새 세션을 열었다면 source ~/.bashrc를 실행하세요). 현재 컨텍스트가 research인지도 확인하세요. 그다음 kubectl get pods를 실행해서 에러를 확인하세요. 모든 사용자의 인증서는 /etc/kubernetes/pki/users 아래에 저장되어 있습니다. research 컨텍스트로 kubectl get pods가 동작하기만 하면 어떤 방식으로 고쳐도 정답으로 인정됩니다.

```bash
$ echo $KUBECONFIG
/root/my-kube-config

$ k get pods
error: unable to read client-cert /etc/kubernetes/pki/users/dev-user/developer-user.crt for dev-user due to open /etc/kubernetes/pki/users/dev-user/developer-user.crt: no such file or directory

$ ls /etc/kubernetes/pki/users/dev-user/
dev-user.crt  dev-user.csr  dev-user.key

$ grep -i dev-user.crt my-kube-config
    client-certificate: /etc/kubernetes/pki/users/dev-user/dev-user.crt

$ k get pods
No resources found in default namespace.
```

## Accessing API Server

이 작업에서는 kubectl proxy를 사용해 Kubernetes API에 접근합니다.
지시 사항:

kubectl proxy로 8090 포트에서 프록시 서버를 시작하세요.
curl을 사용해 프록시 주소 http://localhost:8090/api/로 Kubernetes API에 접근하세요.

```bash
$ curl http://localhost:8090/api
curl: (7) Failed to connect to localhost port 8090 after 1 ms: Connection refused

$ kubectl proxy --port=8090 &
[1] 14944
 Starting to serve on 127.0.0.1:8090


$ curl http://localhost:8090/api
{
  "kind": "APIVersions",
  "versions": [
    "v1"
  ],
  "serverAddressByClientCIDRs": [
    {
      "clientCIDR": "0.0.0.0/0",
      "serverAddress": "192.168.122.41:6443"
    }
  ]
}
```

프록시 없이 Kubernetes API에 접근하기
이 작업에서는 API server 주소와 인증 토큰을 구해서, 프록시를 쓰지 않고 Kubernetes API에 직접 접근합니다.
지시 사항:

클러스터 설정을 확인해서 클러스터 이름과 서버 주소를 찾으세요.
클러스터 이름으로 CLUSTER_NAME 환경 변수를 설정하세요.
kubectl config를 사용해 API server 주소를 가져오세요.
kube-system 네임스페이스에서 이름이 bootstrap-token-\* 형태인 Secret을 사용해 기본 토큰 Secret을 구하세요.
기본 토큰 Secret을 디코딩해서 인증 토큰을 얻으세요.
curl로 토큰 인증을 사용해 Kubernetes API에 직접 접근하세요.
예: curl -X GET $APISERVER/api --header "Authorization: Bearer $TOKEN" --insecure

토큰은 반드시 Secret을 디코딩해서 구해야 합니다. 토큰 형식은 <token-id>.<token-secret>입니다.
테스트 검증을 위해 토큰을 /root/token.txt 파일에 저장하세요.

```bash
# 클러스터 이름과 서버 주소 확인
$ k config view | grep -A4 clusters
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://controlplane:6443 # 서버 주소
  name: kubernetes # 클러스터 이름

# bootstrap token Secret 이름 확인
$ kubectl get secrets -n kube-system
NAME                     TYPE                            DATA   AGE
bootstrap-token-2lw6w2   bootstrap.kubernetes.io/token   6      25m

# Secret 내용 보기
$ k get secrets -n kube-system bootstrap-token-2lw6w2 -o yaml
apiVersion: v1
data:
  auth-extra-groups: c3lzdGVtOmJvb3RzdHJhcHBlcnM6a3ViZWFkbTpkZWZhdWx0LW5vZGUtdG9rZW4=
  expiration: MjAyNi0xMi0wMlQxMjo0OToyMFo=
  token-id: Mmx3Nncy # 조각 1
  token-secret: djIwZ2VkN2FvOTYzdDd1bw== # 조각 2
  usage-bootstrap-authentication: dHJ1ZQ==
  usage-bootstrap-signing: dHJ1ZQ==
kind: Secret
metadata:
  creationTimestamp: "2026-12-01T12:49:20Z"
  name: bootstrap-token-2lw6w2
  namespace: kube-system
  resourceVersion: "265"
  uid: 3362cf63-4aa8-4b8a-896a-dd7a96f34023
type: bootstrap.kubernetes.io/token

# 조각 1
$ k get secrets -n kube-system bootstrap-token-2lw6w2 -o jsonpath='{.data.token-id}' | base64 -d
2lw6w2

# 조각 2
$ k get secrets -n kube-system bootstrap-token-2lw6w2 -o jsonpath='{.data.token-secret}' | base64 -d
v20ged7ao963t7uo

# 토큰을 조합하여 파일에 저장(두 값을 .으로 이어서 저장)
echo '2lw6w2.v20ged7ao963t7uo' > /root/token.txt
cat /root/token.txt

# curl로 API 호출(-X는 GET과 함께 써야되므로 -X -k GET으로 쓰면 에러 발생)
$ curl -k -X GET https://controlplane:6443/api --header "Authorization: Bearer $(cat /root/token.txt)" --insecure
{
  "kind": "APIVersions",
  "versions": [
    "v1"
  ],
  "serverAddressByClientCIDRs": [
    {
      "clientCIDR": "0.0.0.0/0",
      "serverAddress": "192.168.24.110:6443"
    }
  ]
}
```

## Use Bootstrap token for authentication

kube-system 네임스페이스에 Kubernetes Secret을 만들어서, bootstrap-token-07401b라는 이름의 bootstrap token을 다음 사양으로 정의하세요.

토큰 ID: 07401b
토큰 Secret: f395accd246ae52d
용도(Usages):
usage-bootstrap-authentication: "true": API server 인증에 사용 가능
usage-bootstrap-signing: "true": cluster-info ConfigMap 서명에 사용 가능
추가 그룹(Extra Groups):
auth-extra-groups: system:bootstrappers:kubeadm:default-node-token: 이 토큰으로 인증하면 이 그룹에 속한 것으로 처리됨

```bash
# bootstrap으로 동작하기 위해서 --type 옵션 추가 필요 (bootstrap.kubernetes.io/token)
$ k create secret generic bootstrap-token-07401b -n kube-system \
  --type=bootstrap.kubernetes.io/token \
  --from-literal=token-id=07401b \
  --from-literal=token-secret=f395accd246ae52d \
  --from-literal=usage-bootstrap-authentication=true \
  --from-literal=usage-bootstrap-signing=true \
  --from-literal=auth-extra-groups=system:bootstrappers:kubeadm:default-node-token \
  -o yaml --dry-run=client

apiVersion: v1
data:
  auth-extra-groups: c3lzdGVtOmJvb3RzdHJhcHBlcnM6a3ViZWFkbTpkZWZhdWx0LW5vZGUtdG9rZW4=
  token-id: MDc0MDFi
  token-secret: ZjM5NWFjY2QyNDZhZTUyZA==
  usage-bootstrap-authentication: dHJ1ZQ==
  usage-bootstrap-signing: dHJ1ZQ==
kind: Secret
metadata:
  name: bootstrap-token-07401b
  namespace: kube-system
type: bootstrap.kubernetes.io/token

$ k create secret generic bootstrap-token-07401b -n kube-system \
  --type=bootstrap.kubernetes.io/token \
  --from-literal=token-id=07401b \
  --from-literal=token-secret=f395accd246ae52d \
  --from-literal=usage-bootstrap-authentication=true \
  --from-literal=usage-bootstrap-signing=true \
  --from-literal=auth-extra-groups=system:bootstrappers:kubeadm:default-node-token

secret/bootstrap-token-07401b created
```

bootstrap token Secret은 쿠버네티스 공식 사양에 따라 정해진 키 이름을 써야됨
| 키 | 의미 |
| ------------------------------ | ---------------------------------- |
| token-id | 토큰 ID(6자리, 소문자와 숫자) |
| token-secret | 토큰 시크릿(16자리, 소문자와 숫자) |
| usage-bootstrap-authentication | 인증에 사용 가능 여부 |
| usage-bootstrap-signing | 서명에 사용 가능 여부 |
| auth-extra-groups | 추가 그룹 |
| expiration | 만료 시각(선택) |
| description | 설명(선택) |

컨트롤 플레인 노드에서 kubeadm을 사용해, 임의의 bootstrap token이 들어간 join 명령을 생성하세요.

```bash
kubeadm token create [임의의-token-id].[임의의-secret] --dry-run --print-join-command --ttl 2h
```

이 명령은 kubeadm join 명령의 예시를 출력합니다. 나중에 참고할 수 있도록 인증서 해시를 ~/ca-cert-hash에 저장하세요.

참고: kubeadm token create를 실행할 때 이전 단계에서 만든 토큰을 쓰지 마세요. 이전 단계에서 직접 만든 토큰과 충돌해서 다음 에러로 실패합니다.

```bash
a token with id "07401b" already exists
```

```bash
$ kubeadm token generate
kwi7lx.0ij95jzifgf1wnps

$ kubeadm token create kwi7lx.0ij95jzifgf1wnps --dry-run --print-join-command --ttl 2h
[dryrun] Would perform action GET on resource "secrets" in API group "core/v1"
[dryrun] Resource name "bootstrap-token-kwi7lx", namespace "kube-system"
[dryrun] Real object does not exist. Attempting to GET from followup reactors or from the fake client tracker
[dryrun] Would perform action CREATE on resource "secrets" in API group "core/v1"
[dryrun] Attached object:
apiVersion: v1
data:
  auth-extra-groups: c3lzdGVtOmJvb3RzdHJhcHBlcnM6a3ViZWFkbTpkZWZhdWx0LW5vZGUtdG9rZW4=
  expiration: MjAyNi0xMi0wMVQxNjoxMDowNlo=
  token-id: a3dpN2x4
  token-secret: MGlqOTVqemlmZ2Yxd25wcw==
  usage-bootstrap-authentication: dHJ1ZQ==
  usage-bootstrap-signing: dHJ1ZQ==
kind: Secret
metadata:
  name: bootstrap-token-kwi7lx
  namespace: kube-system
type: bootstrap.kubernetes.io/token

kubeadm join 192.168.57.139:6443 --token kwi7lx.0ij95jzifgf1wnps --discovery-token-ca-cert-hash sha256:9b016dde7a087f82b4ad34f533eec03b802e491c0547ff6688e3cd698e45c0f6

$ echo -n 'sha256:9b016dde7a087f82b4ad34f533eec03b802e491c0547ff
6688e3cd698e45c0f6' > ~/ca-cert-hash

$ cat ca-cert-hash
sha256:9b016dde7a087f82b4ad34f533eec03b802e491c0547ff6688e3cd698e45c0f6
```

새 워커 노드에 SSH로 접속하세요.

```bash
ssh node01
```

bootstrap-token-07401b bootstrap token과 이전 단계에서 생성한 join 명령 예시를 사용해 클러스터에 안전하게 조인하세요.
생성된 예시 명령에서 <TOKEN_ID>.<TOKEN_SECRET> 부분을 앞에서 만든 bootstrap-token-07401b Secret의 값으로 바꾸세요.

```bash
kubeadm join controlplane:6443 \
  --token 07401b.f395accd246ae52d \
  --discovery-token-ca-cert-hash sha256:9b016dde7a087f82b4ad34f533eec03b802e491c0547ff6688e3cd698e45c0f6

[preflight] Running pre-flight checks
[preflight] Reading configuration from the "kubeadm-config" ConfigMap in namespace "kube-system"...
[preflight] Use 'kubeadm init phase upload-config kubeadm --config your-config-file' to re-upload it.
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/instance-config.yaml"
[patches] Applied patch of type "application/strategic-merge-patch+json" to target "kubeletconfiguration"
[kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
[kubelet-start] Writing kubelet environment file with flags to file "/var/lib/kubelet/kubeadm-flags.env"
[kubelet-start] Starting the kubelet
[kubelet-check] Waiting for a healthy kubelet at http://127.0.0.1:10248/healthz. This can take up to 4m0s
[kubelet-check] The kubelet is healthy after 1.001622892s
[kubelet-start] Waiting for the kubelet to perform the TLS Bootstrap

This node has joined the cluster:
* Certificate signing request was sent to apiserver and a response was received.
* The Kubelet was informed of the new secure connection details.

Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

default 네임스페이스에 my-service-account라는 이름의 Service Account를 만드세요.
그다음 default 네임스페이스에 my-service-account-token이라는 이름의 Secret을 만드세요. 이 Secret에는 해당 Service Account의 장기(만료 없는) API 토큰이 저장됩니다.

Type: kubernetes.io/service-account-token
Annotation: kubernetes.io/service-account.name: my-service-account

그러면 컨트롤 플레인이 이 Secret에 토큰을 기록합니다. 쿠버네티스 1.24부터는 이 Secret이 Service Account의 secrets 필드에 추가되지 않습니다. 이 실습에서는 그 필드가 필요하지 않습니다.

```bash
$ k create secret generic my-service-account-token --type=kubernetes.io/service-account-token --dry-run=client -o yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-service-account-token
type: kubernetes.io/service-account-token

$ k create secret generic my-service-account-token --type=kubernetes.io/service-account-token --dry-run=client -o yaml > secret.yaml

$ cat secret.yaml
apiVersion: v1
kind: Secret
metadata:
  annotations:
    kubernetes.io/service-account.name: my-service-account
  name: my-service-account-token
type: kubernetes.io/service-account-token
```

컨트롤 플레인이 my-service-account-token Secret에 저장한 API 토큰을 읽어서 디코딩하세요. 이 토큰은 5단계에서 사용합니다.

```bash
$ k get secrets my-service-account-token -o jsonpath='{.data.token}' | base64 -d > token.txt

$ cat token.txt
eyJhbGciOiJSUzI1NiIsImtpZCI6Imh6VEtBLVpRMEx6NFNwZXdvVHRfLXlvTWtlZUdKdUJVVDlTY0otbVhqNDQifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6Im15LXNlcnZpY2UtYWNjb3VudC10b2tlbiIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJteS1zZXJ2aWNlLWFjY291bnQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiJhZjE1YWYzMC1mODc5LTQ4NzQtYTQ3NC1mNGZiNzBjNDQxMzkiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpteS1zZXJ2aWNlLWFjY291bnQifQ.WzqFbXhHk6BhnUOPm68PrncdeA0-OW7PJlebXCW552CwUleoFSlOt3iGr4dEWAtShwRtqfoa1luR_qr_vuPteP4LECB5wfleH4TA1SBPJ_pLzMueo0dWTGelK1azejAe_N7RstzVHLSrXk6BPgqEAp4jRy6B7cFleJwx3HSqJR8c22mOlOMdUhhlF9qTc0qrseL071bRICzPyyj6QyidQRgzZCSEAZ5nTd3L4ThfROoXg2kay9ftWsfXhtfKu15aFt7gL30wvHm_X5um02cekad_MDidN8pzGFVNyIDkPhNQNp68L5P6pOz6xgZMT9Of9hMSr6cjKH6E31KjgzwYpg
```

Role과 RoleBinding을 만들어서, Service Account에 default 네임스페이스의 파드에 접근할 수 있는 특정 권한을 부여하세요.

[Role]
Role 이름: pod-reader
네임스페이스: default
규칙:
리소스: pods
동작(Verbs): get, list, watch

[Role Binding]
Role binding 이름: read-pods
네임스페이스: default
대상(Subject): default 네임스페이스의 ServiceAccount my-service-account
연결할 Role(RoleRef): pod-reader라는 이름의 Role

```bash
$ k create role pod-reader --verb get,list,watch --resource pods
role.rbac.authorization.k8s.io/pod-reader created

$ k create rolebinding read-pods --role pod-reader --serviceaccount default:my-service-account
rolebinding.rbac.authorization.k8s.io/read-pods created
```

3단계에서 구한 토큰을 사용해 curl로 Kubernetes API server를 호출하고, default 네임스페이스의 파드 목록을 조회하세요.

토큰은 Authorization: Bearer 헤더에 담아서 보내세요.
클러스터의 CA 인증서로 API server의 인증서를 검증하세요(--insecure를 쓰지 마세요).

4단계에서 만든 Role은 default 네임스페이스에서만 접근 권한을 줍니다.

```bash
curl --cacert /etc/kubernetes/pki/ca.crt -X GET $APISERVER/api --header "Authorization: Bearer $(cat token.txt)"
{
  "kind": "APIVersions",
  "versions": [
    "v1"
  ],
  "serverAddressByClientCIDRs": [
    {
      "clientCIDR": "0.0.0.0/0",
      "serverAddress": "192.168.229.69:6443"
    }
  ]
}
```

## RBAC

dev-user라는 사용자가 생성되었고, 사용자 정보가 kubeconfig 파일에 추가되었습니다.
이 사용자에게 부여된 권한을 확인하세요.
이 사용자가 default 네임스페이스에서 Pod 목록을 조회(list)할 수 있는지 확인하세요.

kubectl에 --as dev-user 옵션을 사용해 dev-user로서 명령을 실행하세요.

```bash
$ k auth can-i list pods --as dev-user -n default
no
```

dev-user가 default 네임스페이스에서 Pod를 생성(create), 조회(list), 삭제(delete)할 수 있도록
필요한 Role과 RoleBinding을 만드세요.

다음 사양을 사용하세요:

- Role 이름: developer, 네임스페이스: default, 리소스: pods, 동사(verbs): list, create, delete
- RoleBinding 이름: dev-user-binding, 네임스페이스: default, 연결 대상 사용자: dev-user

```bash
$ k create role developer --resource pods --verb list,create,delete
role.rbac.authorization.k8s.io/developer created

$ k create rolebinding dev-user-binding --role developer --user=dev-user
rolebinding.rbac.authorization.k8s.io/dev-user-binding created

$ k auth can-i list pods --as dev-user
yes
```

blue 네임스페이스에 있는 기존 Role인 developer에 새 규칙(rule)을 추가해서,
dev-user가 blue 네임스페이스에서 Deployment를 생성(create)할 수 있는 권한을 부여하세요.

API 그룹 "apps"를 추가하는 것을 잊지 마세요.

```bash
$ kubectl edit role developer -n blue
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
  namespace: blue
rules:
- apiGroups:
  - ""
  resourceNames:
  - dark-blue-app
  resources:
  - pods
  verbs:
  - list
  - get
  - watch
  - create
  - delete
- apiGroups: # deployment 항목 추가(resourceNames은 추가하지 않음)
  - apps
  resources:
  - deployments
  verbs:
  - create

$ kubectl auth can-i create deployments --as dev-user -n blue
yes
```

## Cluster Roles and Role Bindings

새 사용자 michelle이 팀에 합류했습니다. michelle은 클러스터의 nodes를 주로 담당할 예정입니다.
michelle이 nodes를 get, list, watch, create, delete할 수 있도록
ClusterRole과 ClusterRoleBinding을 만드세요.

이름은 자유롭게 정해도 됩니다 (예: node-admin, michelle-binding).
michelle 사용자를 따로 만들 필요는 없습니다. --as michelle로 테스트하세요.

```bash
$ k create clusterrole michelle --verb get,list,watch,create,delete --resource=nodes
clusterrole.rbac.authorization.k8s.io/michelle created

$ k create clusterrolebinding michelle-binding --clusterrole michelle --user michelle
clusterrolebinding.rbac.authorization.k8s.io/michelle-binding created

# auth can-i는 네임스페이스 제한되는 커맨드로 경고가 뜨는거라 무시해도 됨
$ k auth can-i create nodes --as michelle
Warning: resource 'nodes' is not namespace scoped

yes
```

michelle의 담당 업무가 늘어나서, 이제 스토리지도 담당하게 되었습니다.
storage-admin이라는 이름의 ClusterRole과, 이를 사용자 michelle에게 연결하는
michelle-storage-admin이라는 이름의 ClusterRoleBinding을 만드세요.
michelle이 persistentvolumes와 storageclasses를 get, list, watch, create, delete할 수 있어야 합니다.

API 그룹과 리소스 이름은 kubectl api-resources 명령으로 확인하세요.
규칙(rule)에서 apiGroups에는 버전 없이 그룹 이름만 씁니다
(core 그룹은 "", 그 외에는 storage.k8s.io처럼).
resources에는 소문자 복수형 이름을 씁니다.
pv, sc 같은 줄임말이나 PersistentVolume 같은 Kind 이름은 RBAC 규칙에서 동작하지 않습니다.

```bash
# --resource=resource.group
# 리소스명을 면저 쓰고 그 이후 그룹을 적어야됨 storageclasses.storage.k8s.io
$ k create clusterrole storage-admin --verb get,list,watch,create,delete --resource persistentvolumes --resource storageclasses.storage.k8s.io
clusterrole.rbac.authorization.k8s.io/storage-admin created

$ k create clusterrolebinding michelle-storage-admin --clusterrole storage-admin --user michelle
clusterrolebinding.rbac.authorization.k8s.io/michelle-storage-admin created

$ k auth can-i create persistentvolumes --as michelle
Warning: resource 'persistentvolumes' is not namespace scoped

yes
```

## kubelet Security

- `/var/lib/kubelet/config.yaml`

```yaml
authentication:
  anonymous:
    enabled: false # → 401 (인증 단계에서 차단)
  webhook:
    enabled: true
authorization:
  mode: Webhook # → 403 (인가 단계에서 차단)
readOnlyPort: 0
```

| 설정                           | 결과                                     |
| ------------------------------ | ---------------------------------------- |
| anonymous: true + AlwaysAllow  | 누구나 모든 작업 가능 (가장 위험)        |
| anonymous: true + Webhook      | RBAC에 실수로 anonymous 권한을 주면 노출 |
| anonymous: false + AlwaysAllow | 인증서만 있으면 누구나 모든 작업 가능    |
| anonymous: false + Webhook     | 권장 (인증 + 인가 모두 적용)             |

1. 전체 그림: kubelet은 양방향으로 통신합니다

```text
                    ① API 서버 → kubelet (10250)
                    kubectl logs / exec / port-forward
   kube-apiserver ─────────────────────────────────▶ kubelet
         ▲                                              │
         └──────────────────────────────────────────────┘
                    ② kubelet → API 서버 (6443)
                    노드 상태 보고, Pod/Secret 조회
```

| 방향                 | kubelet의 역할 | 보호 장치                                           |
| -------------------- | -------------- | --------------------------------------------------- |
| ① API 서버 → kubelet | 서버           | kubelet의 인증·인가 설정, readOnlyPort 차단         |
| ② kubelet → API 서버 | 클라이언트     | 클라이언트 인증서, Node Authorizer, NodeRestriction |

kubelet 보안은 "kubelet을 지키는 것(①)"과 "kubelet이 뚫렸을 때 피해를 줄이는 것(②)" 두 가지입니다.

2. 포트
   | 포트 | 용도 | 프로토콜 | 인증·인가 | 보안 권장 |
   |--------|----------------------|---------|---------|-------------------------|
   | 10250 | full access API | HTTPS | 적용 | 인증·인가 반드시 설정 |
   | 10255 | read-only API | HTTP | 없음 | readOnlyPort: 0 으로 차단 |
   | 10248 | 헬스체크 (healthz) | HTTP | 없음 | 127.0.0.1에서만 리슨 (기본) |

- 10250으로 할 수 있는 일: Pod 조회, exec(컨테이너 안에서 명령 실행), 로그 조회, port-forward → 뚫리면 노드 장악
- 10255는 인증 자체가 없어서, 10250을 아무리 잠가도 Pod 스펙과 metrics가 그대로 노출됨

3. 인증

```yaml
authentication:
  anonymous:
    enabled: false # 익명 접근 차단
  x509:
    clientCAFile: /etc/kubernetes/pki/ca.crt # 이 CA가 서명한 클라이언트 인증서만 인정
  webhook:
    enabled: true # Bearer 토큰은 API 서버에 확인 (TokenReview)
```

| 설정              | 역할                                                          |
| ----------------- | ------------------------------------------------------------- |
| anonymous.enabled | true면 인증 없는 요청을 system:anonymous로 통과시킴           |
| x509.clientCAFile | API 서버의 apiserver-kubelet-client 인증서를 검증하는 데 사용 |
| webhook.enabled   | ServiceAccount 토큰 등을 API 서버에 물어서 검증               |

4. 인가

```yaml
authorization:
  mode: Webhook # API 서버에 SubjectAccessReview로 물어봄 (RBAC 적용)
```

| mode        | 동작                           | 보안      |
| ----------- | ------------------------------ | --------- |
| AlwaysAllow | 인증만 통과하면 모든 작업 허용 | 사용 금지 |
| Webhook     | API 서버의 RBAC로 판단         | 권장      |

| kubelet 경로       | RBAC 리소스   |
| ------------------ | ------------- |
| /pods, /run, /exec | nodes/proxy   |
| /metrics           | nodes/metrics |
| /stats             | nodes/stats   |
| /logs              | nodes/log     |

| 설정                       | curl -sk https://localhost:10250/pods 결과                       |
| -------------------------- | ---------------------------------------------------------------- |
| anonymous: true + Webhook  | Forbidden (user=system:anonymous ...) → 인가 단계에서 차단 (403) |
| anonymous: false + Webhook | Unauthorized → 인증 단계에서 차단 (401)                          |

| 인증서            | 용도                       | 위치 (kubeadm)                                  | 자동 갱신 설정           |
| ----------------- | -------------------------- | ----------------------------------------------- | ------------------------ |
| 클라이언트 인증서 | kubelet → API 서버         | /var/lib/kubelet/pki/kubelet-client-current.pem | rotateCertificates: true |
| 서버 인증서       | API 서버 → kubelet (10250) | /var/lib/kubelet/pki/kubelet.crt                | serverTLSBootstrap: true |

## kubectl Proxy & Port forward

| 명령어               | 연결 대상        | 한 줄 설명                                 |
| -------------------- | ---------------- | ------------------------------------------ |
| kubectl proxy        | API 서버         | API 서버로 가는 로컬 통로 (인증 자동 처리) |
| kubectl port-forward | Pod (Deployment) | 특정 Pod의 포트로 가는 로컬 통로           |

- kubectl Proxy

```bash
kubectl proxy &                                    # 127.0.0.1:8001
curl localhost:8001/version                        # API 서버 호출
```

- kubectl port forward

```bash
kubectl port-forward deployment/nginx 8005:80 &    # 로컬 8005 → Pod 80
curl localhost:8005                                # nginx 응답
```

Service나 Ingress로 외부에 노출하지 않고도 Pod 안의 앱에 직접 접속할 수 있습니다. Deployment를 지정하면 그중 Pod 하나에 연결됩니다.

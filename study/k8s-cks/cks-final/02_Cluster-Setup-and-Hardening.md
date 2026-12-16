# CIS 벤치마크란?

> 이 글은 시스템 보안에서 CIS 벤치마크가 갖는 중요성과, IT 환경을 보호하기 위한 모범 사례를 살펴봅니다.

이번 강의에서는 CIS 벤치마크를 다룹니다. 시스템 보안에서 CIS 벤치마크가 왜 중요한지 알아보고, IT 환경을 보호하는 데 사용되는 모범 사례를 하나씩 살펴보겠습니다.

## 보안 벤치마크 이해하기

CIS 벤치마크를 살펴보기 전에, 보안 벤치마크가 무엇인지부터 이해해야 합니다. 시스템 관리자로 일했거나 보안 감사를 수행해 본 적이 있다면 시스템 하드닝(Hardening) 과정에 익숙할 것입니다. 예를 들어 데이터센터에 새 Ubuntu 18.04 서버를 배포했다고 가정해 보겠습니다. 그 위에 프로덕션 애플리케이션을 올리기 전에, 시스템을 보호하는 것이 가장 먼저 해야 할 중요한 단계입니다.

시스템에는 수많은 취약점이 존재합니다. 예를 들어 권한 없는 사람이 서버에 USB 드라이브를 꽂아 악성코드를 심을 수 있습니다. 이런 위험에 대응하려면 사용하지 않는 USB 포트와 주변기기 슬롯을 비활성화해야 합니다. 마찬가지로 강력한 접근 제어도 필요합니다. root 직접 로그인을 허용하는 대신, 관리자별로 개별 사용자 계정을 만들고 sudo 권한을 부여해야 합니다. 이렇게 하면 책임 소재가 명확해지고, 실수나 무단 변경의 위험을 줄일 수 있습니다.

고려해야 할 주요 보안 모범 사례는 다음과 같습니다.

- 지정된 사용자에게만 상승된 권한이 주어지도록 sudo를 설정합니다.
- 필수 네트워크 트래픽만 허용하도록 엄격한 방화벽 또는 IPTables 규칙을 적용합니다.
- 불필요한 서비스는 모두 비활성화하되, 시간 동기화를 위한 NTP처럼 핵심적인 서비스는 계속 동작하도록 합니다.
- 적절한 파일 권한을 설정하고 불필요한 파일 시스템은 비활성화합니다.
- 감사(Auditing)와 로깅(Logging)을 활성화해 변경 사항이나 침입 시도를 모니터링합니다.

![디바이스 아이콘을 중심으로 접근(Access), 네트워크(Network), 서비스(Services), 물리 장치(USB), 로깅(Logging), 감사(Auditing), 파일 시스템(Filesystems) 카테고리로 구성된 "보안 벤치마크"를 보여주는 이미지](https://kodekloud.com/kk-media/image/upload/v1752871619/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-What-are-CIS-Benchmarks/frame_140.jpg)

새로운 취약점은 끊임없이 등장합니다. 잠재적인 공격을 막으려면 시스템을 꾸준히 업그레이드하고, 패치하고, 재구성하며 최신 상태를 유지하는 것이 중요합니다.

## CIS 벤치마크 소개

CIS(Center for Internet Security)는 커뮤니티 기반의 모범 사례를 통해 사이버 보안을 강화하는 데 집중하는 비영리 단체입니다. CIS의 미션은 실행 가능한 보안 권고 사항을 개발·검증·확산하여 더 안전한 연결된 세상을 만드는 것입니다. [CIS 웹사이트](https://www.cisecurity.org)에서 25개 이상의 기술 카테고리에 걸친 보안 벤치마크를 확인할 수 있습니다. 예를 들면 다음과 같습니다.

- 운영체제 (Linux, Windows, macOS)
- 퍼블릭 클라우드 플랫폼 (Google Cloud, Azure, AWS)
- 모바일 플랫폼 (iOS, Android)
- 네트워크 장비 (Check Point, Cisco, Juniper, Palo Alto Networks)
- 데스크톱 소프트웨어 (웹 브라우저, MS Office, Zoom)
- 서버 소프트웨어 (Tomcat, Nginx 같은 웹 서버)
- 가상화 기술 (VMware, Docker, Kubernetes)

CIS 웹사이트에 회원가입하면 자신의 환경에 맞는 벤치마크를 다운로드할 수 있습니다.

![OS, 클라우드, 모바일, 네트워크, 데스크톱, 서버 등 다양한 기술 카테고리와 각 카테고리별 예시를 나열한 Center for Internet Security의 표](https://kodekloud.com/kk-media/image/upload/v1752871620/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-What-are-CIS-Benchmarks/frame_250.jpg)

각 CIS 벤치마크에는 다음과 같은 상세한 보안 권고 사항이 포함되어 있습니다.

- 규정에 맞지 않는 설정과 관련된 위험에 대한 설명
- 보안 위험이 존재하는지 확인하는 단계별 방법과 필요한 명령어
- 발견된 문제를 해결하는 절차

예를 들어 USB 스토리지 설정을 확인하려면 다음 명령어를 실행합니다.

```bash
# modprobe -n -v usb-storage
```

CIS는 이러한 모범 사례뿐 아니라 자동화된 평가 도구도 제공합니다. [CIS CAT](https://www.cisecurity.org/cis-cat-pro/)(Configuration Assessment Tool)은 서버 설정을 CIS 벤치마크와 비교하는 과정을 자동화하고, 종합적인 HTML 보고서를 생성합니다.

CIS CAT 보고서는 어떤 보안 권고 사항이 적용되었는지 요약하고, 조치가 필요한 영역을 알려줍니다.

![설정 및 서비스 카테고리별 테스트 결과(Pass, Fail)와 점수 비율을 보여주는 Center for Internet Security의 보안 설정 요약](https://kodekloud.com/kk-media/image/upload/v1752871621/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-What-are-CIS-Benchmarks/frame_310.jpg)

이 평가 결과에는 통과한 테스트와 실패한 테스트, 그리고 카테고리별 점수가 표시됩니다. 각 그룹을 클릭하면 결과를 상세하게 확인할 수 있습니다.

![여러 벤치마크 항목에 대해 파일 시스템 설정 점검 결과를 "Fail"과 "Pass"로 나열한 CIS 평가 결과 표](https://kodekloud.com/kk-media/image/upload/v1752871623/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-What-are-CIS-Benchmarks/frame_330.jpg)

이후 실습에서는 Ubuntu 시스템에 대해 CIS 벤치마크 평가를 직접 수행합니다. 생성된 보고서를 검토하고, 결과에 따라 특정 문제를 조치한 뒤, 평가를 다시 실행해 모든 보안 문제가 해결되었는지 확인합니다.

---

# Kubernetes용 CIS 벤치마크

> 이 글은 Kubernetes용 CIS 벤치마크를 살펴보며, Kubernetes 1.16~1.18 버전에 대한 모범 사례와 보안 권고 사항을 중심으로 다룹니다.

이번 강의에서는 Kubernetes용 CIS 벤치마크를 살펴봅니다. CIS 웹사이트는 운영체제, 퍼블릭 클라우드 플랫폼, 네트워크 장비, 서버 소프트웨어 등 다양한 벤더에 대한 보안 벤치마크를 제공합니다. 여기서는 Kubernetes에 집중합니다.

먼저 CIS 웹사이트에 회원가입하고 최신 Kubernetes용 CIS 벤치마크를 다운로드합니다. 이번 강의에서 다루는 최신 버전은 Kubernetes 1.16~1.18 버전에 대한 모범 사례를 다룹니다. 이 문서는 시스템 관리자, 애플리케이션 관리자, 보안 전문가, 감사자 등 Kubernetes 환경을 개발·배포·평가·보호하는 모든 사람에게 매우 유용합니다.

![Kubernetes 1.16~1.18 버전에 대한 보안 가이드를 제공하는 CIS Kubernetes Benchmark v1.6.0 문서 발췌](https://kodekloud.com/kk-media/image/upload/v1752871341/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-CIS-benchmark-for-Kubernetes/frame_40.jpg)

벤치마크 문서에는 컨트롤 플레인과 워커 노드 구성 요소를 모두 다루는 수백 개의 권고 사항이 담겨 있습니다. 예를 들어 마스터 노드 파일 보호에 대한 상세한 가이드를 제공합니다. 그중 하나는 API 서버 Pod 명세 파일의 권한을 644로 설정해 관리자만 파일을 수정할 수 있도록 하라는 권고입니다.

![CIS Kubernetes Benchmark v1.6.0의 Kubernetes 마스터 노드 설정 파일에 대한 보안 권고 사항 목록](https://kodekloud.com/kk-media/image/upload/v1752871343/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-CIS-benchmark-for-Kubernetes/frame_60.jpg)

또한 문서는 현재 파일 권한을 확인하는 방법과, 잘못된 설정을 바로잡는 데 필요한 명령어도 알려줍니다. 다음 명령어를 참고하세요.

```bash
# 현재 파일 권한 확인
stat -c %a /etc/kubernetes/manifests/kube-apiserver.yaml
```

```bash
# 파일 권한을 644로 변경
chmod 644 /etc/kubernetes/manifests/kube-apiserver.yaml
```

그 밖의 중요한 권고 사항으로는 Kube API 서버를 배포할 때의 커맨드라인 인자에 관한 내용이 있습니다. 가이드라인은 다음을 요구합니다.

- 익명 인증(Anonymous Authentication)을 비활성화합니다.
- Basic 인증 파일과 Token 인증 파일을 지정하지 않습니다.
- HTTPS를 사용하고 인증서를 올바르게 설정합니다.

![CIS Kubernetes Benchmark v1.6.0의 Kubernetes API 서버 보안 설정 가이드라인 목록](https://kodekloud.com/kk-media/image/upload/v1752871344/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-CIS-benchmark-for-Kubernetes/frame_100.jpg)

이 권고 사항들은 이후 섹션에서 더 깊이 다룹니다.

여기서는 CIS 벤치마크 평가 도구를 개략적으로 소개합니다. 앞서 CIS CAT 도구를 다뤘는데, 이 도구는 평가를 자동화하고 HTML 형식의 보고서를 생성합니다. 다만 CIS CAT의 무료 Lite 버전은 일부 벤치마크(예: Windows, Ubuntu, Google Chrome, macOS)만 지원하며 Kubernetes는 포함하지 않습니다.

Kubernetes의 경우, 무료로 사용할 수 있는 별도의 오픈소스 도구를 이 과정의 뒷부분에서 소개합니다. 이 도구는 Kubernetes에 특화된 CIS 벤치마크 평가를 수행하도록 설계되어, 클러스터 설정이 정립된 모범 사례를 따르고 있는지 점검할 수 있습니다.

---

# Kube-bench

> 이 글은 CIS 벤치마크 준수 여부를 검증하는 오픈소스 도구인 Kube-bench를 사용해 Kubernetes 보안 설정을 평가하는 방법을 살펴봅니다.

이 글에서는 Kube-bench를 사용해 Kubernetes 보안 설정을 평가하는 방법을 알아봅니다. Kube-bench는 Aqua Security가 개발한 오픈소스 도구로, Kubernetes 배포가 CIS 벤치마크에 정리된 모범 사례를 따르고 있는지 자동으로 검증합니다.

아래 이미지는 CIS Kubernetes 벤치마크의 일부로, Kube-bench가 판정한 마스터 노드 설정의 여러 보안 점검 항목과 통과/실패 결과를 보여줍니다.

![Kube-bench로 점검한 마스터 노드 설정의 통과/실패 결과를 보여주는 CIS Kubernetes 벤치마크 발췌](https://kodekloud.com/kk-media/image/upload/v1752871365/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Kube-bench/frame_30.jpg)

## 모범 사례와 자동화된 평가

Kube-bench는 Kubernetes용 CIS 권장 모범 사례 목록에 맞춰 평가를 수행합니다. 각 CIS 권고 사항마다 도구가 수행하는 점검 항목이 하나씩 대응됩니다. 이런 체계적인 방식 덕분에 클러스터 설정의 잠재적인 보안 문제를 빠르게 찾아낼 수 있습니다.

## Kube-bench 배포 및 사용

Kube-bench를 배포하고 실행하는 방법은 여러 가지가 있습니다.

- **Docker 컨테이너로 실행:** Docker를 사용해 Kube-bench를 격리된 환경에서 실행합니다.
- **Kubernetes Job으로 실행:** 클러스터 안에 Job으로 배포해 규정 준수 여부를 정기적으로 모니터링합니다.
- **바이너리 사용 또는 소스 컴파일:** 마스터 노드에 직접 설치하거나, 필요에 맞게 소스에서 컴파일해 사용합니다.

운영 방식과 클러스터 관리 전략에 가장 잘 맞는 배포 방법을 선택하세요. Kube-bench를 Kubernetes Job으로 실행하면 정기적인 평가를 더 간단하게 운영할 수 있습니다.

## 단계별 진행 과정

1. **안정 버전 확인:**\
   [GitHub의 Kube-bench 저장소](https://github.com/aquasecurity/kube-bench)에서 클러스터와 호환되는 안정 릴리스 버전을 선택합니다.

2. **마스터 노드에 설치:**\
   적절한 버전을 골랐다면 마스터 노드 중 하나에 Kube-bench를 설치합니다.

3. **보안 평가 실행:**\
   도구를 실행해 Kubernetes 설정을 CIS 벤치마크 기준으로 평가합니다.

4. **결과 검토:**\
   Kube-bench는 각 CIS 권고 사항에 대한 통과/실패 상태를 담은 보고서를 생성합니다. 보고서를 분석해 잠재적인 보안 취약점을 찾아냅니다.

5. **발견된 문제 조치:**\
   Kube-bench가 제시하는 조치 방법(Remediation)에 따라 보안 허점을 해결합니다. 수정 후에는 평가를 다시 실행해 규정을 준수하는지 확인합니다.

Kubernetes와 보안 모범 사례는 계속 발전하므로, Kube-bench를 꾸준히 업데이트하고 클러스터 설정을 주기적으로 다시 평가하는 것이 강력한 보안 준수 상태를 유지하는 데 중요합니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Docker Hub](https://hub.docker.com/)
- [Terraform Registry](https://registry.terraform.io/)

---

# Kubernetes 보안 기본 요소 (Security Primitives)

> 이 글은 Kubernetes의 핵심 보안 조치를 개략적으로 소개하며, 클러스터 호스트 보호, API 서버 접근, 클러스터 내부 통신, 네트워크 정책을 중심으로 다룹니다.

Kubernetes 보안 기본 요소에 대한 가이드입니다. Kubernetes가 프로덕션급 애플리케이션을 호스팅하는 업계 표준이 되면서, 견고한 보안 관행은 그 어느 때보다 중요해졌습니다. 이 글에서는 Kubernetes의 핵심 보안 조치를 개략적으로 살펴보고, 자세한 내용은 이후 글에서 다룹니다.

## 클러스터 호스트 보호

Kubernetes 보안의 세부 사항을 다루기 전에, 먼저 기반 인프라를 보호해야 합니다. Kubernetes 클러스터의 모든 호스트는 다음과 같이 보호해야 합니다.

- root 접근과 비밀번호 기반 인증을 비활성화합니다.
- SSH 키 기반 인증을 활성화합니다.
- Kubernetes를 호스팅하는 물리 또는 가상 인프라를 보호하기 위한 추가 보안 조치를 적용합니다.

기반 인프라가 침해되면 Kubernetes 클러스터 전체의 보안이 위험해집니다.

## Kubernetes API 서버: 진입점

Kubernetes 운영의 중심에는 kube-apiserver가 있습니다. 사용자는 `kubectl` 유틸리티나 API 직접 호출을 통해 클러스터와 상호작용합니다. 거의 모든 클러스터 작업이 이 상호작용을 통해 이루어지므로 매우 중요합니다. 따라서 두 가지 근본적인 질문이 생깁니다.

1. 누가 클러스터에 접근할 수 있는가?
2. 그들은 어떤 작업을 수행할 수 있는가?

### 인증 (Authentication)

API 서버 접근은 강력한 인증 메커니즘으로 통제됩니다. Kubernetes는 다음과 같은 여러 방식을 지원합니다.

- 사용자 ID와 비밀번호가 담긴 정적 파일
- 토큰
- 인증서
- LDAP 같은 외부 제공자와의 연동
- 머신 간 통신을 위한 서비스 어카운트(Service Account)

이처럼 다양한 방식을 통해 모든 연결을 검증하며, 유연성과 보안을 동시에 확보합니다.

![접근 방식으로 사용자명/비밀번호, 사용자명/토큰, 인증서, LDAP, 서비스 어카운트를 나열한 "Authentication" 슬라이드](https://kodekloud.com/kk-media/image/upload/v1752871371/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Kubernetes-Security-Primitives/frame_120.jpg)

### 인가 (Authorization)

사용자나 서비스가 인증되면, 인가 메커니즘이 클러스터에서 허용되는 작업을 결정합니다. Kubernetes는 주로 역할 기반 접근 제어(RBAC)를 사용해 사용자를 특정 권한을 가진 그룹에 매핑합니다. 그 밖에 사용할 수 있는 인가 모듈은 다음과 같습니다.

- 속성 기반 접근 제어(ABAC)
- Node 인가(Node Authorization)
- Webhook 기반 인가

이 시스템들이 함께 동작하면서 클러스터 내 모든 작업을 검사하고, 정의된 권한에 부합하는 경우에만 허용합니다.

!["Authorization: What can they do?" 제목 아래 RBAC, ABAC, Node Authorization, Webhook Mode 등 인가 유형을 나열한 슬라이드](https://kodekloud.com/kk-media/image/upload/v1752871373/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Kubernetes-Security-Primitives/frame_140.jpg)

## 클러스터 내부 통신 보호

Kubernetes 보안의 핵심 요소 중 하나는 클러스터 구성 요소 간 통신을 보호하는 것입니다. etcd 클러스터, kube-controller-manager, scheduler, API 서버, 그리고 워커 노드 구성 요소(kubelet, kube-proxy) 사이의 모든 상호작용은 TLS 암호화로 보호됩니다.

보안 통신을 위한 인증서 설정 방법은 별도 섹션에서 자세히 다룹니다.

![Kube ApiServer를 중심으로 ETCD 클러스터, Kubelet, Kube Proxy, Kube Controller Manager, Kube Scheduler가 TLS 인증서로 연결된 관계를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871374/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Kubernetes-Security-Primitives/frame_160.jpg)

## 클러스터 내 네트워크 정책

기본적으로 Kubernetes 클러스터 안의 Pod들은 서로 자유롭게 통신할 수 있습니다. 원치 않는 접근을 제한하고 보안을 강화하려면 네트워크 정책(Network Policy)을 적용할 수 있습니다. 네트워크 정책을 사용하면 Pod 간 트래픽 흐름을 제어할 수 있으며, 이는 클러스터 내 애플리케이션 간 통신을 보호하는 핵심 요소입니다.

![점선으로 서로 연결된 네 개의 장치와 각 장치 안의 색깔 원으로 네트워크 정책을 표현한 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871375/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Kubernetes-Security-Primitives/frame_190.jpg)

## 요약

이 글에서는 Kubernetes의 핵심 보안 기본 요소를 개략적으로 살펴보았습니다.

- 클러스터 호스트 보호
- API 서버에 대한 강력한 인증 및 인가 방식
- 클러스터 내부 통신에 TLS 암호화 사용
- Pod 간 통신에 네트워크 정책 적용

각 주제는 이후 글에서 훨씬 더 자세히 다룹니다.

---

# 인증 (Authentication)

> 이 글은 인증 메커니즘을 통해 Kubernetes 클러스터 접근을 보호하는 방법을 다루며, 사용자와 서비스 어카운트를 위한 정적 비밀번호 파일과 토큰 파일을 중심으로 설명합니다.

이번 강의에서는 Kubernetes 클러스터의 인증을 자세히 살펴봅니다. 일반적인 Kubernetes 환경에서는 여러 노드(물리 또는 가상)가 함께 동작하며, 견고하고 확장 가능한 시스템을 이루는 다양한 구성 요소를 지원합니다. 사용자는 각기 다른 역할로 클러스터와 상호작용합니다. 관리자와 개발자는 클러스터를 관리하고, 최종 사용자는 배포된 애플리케이션에 접근하며, 서드파티 서비스는 시스템과 연동됩니다.

![여러 노드로 연결된 네트워크에서 관리자, 개발자, 최종 사용자, 봇 간의 상호작용을 보여주는 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871332/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authentication/frame_30.jpg)

이번 강의에서는 보안 통신과 강력한 인증 메커니즘을 적용해 클러스터 관리 접근을 보호하는 데 집중합니다. 애플리케이션 최종 사용자의 보안은 애플리케이션 자체가 내부적으로 관리하므로, 여기서는 관리 및 자동화 목적의 Kubernetes 클러스터 접근 인증을 중심으로 다룹니다. 여기에는 관리자, 개발자 같은 사람 사용자와 봇 또는 자동화 프로세스가 사용하는 서비스 어카운트가 포함됩니다.

Kubernetes는 로컬 사용자 계정을 직접 관리하지 않습니다. 대신 사용자 정보가 담긴 파일, 인증서 기반 인증, LDAP나 Kerberos 같은 서드파티 ID 서비스 등 외부 소스에 의존합니다. Kubernetes에서 사용자 계정을 직접 조회하거나 생성할 수는 없지만, 서비스 어카운트는 Kubernetes API를 통해 직접 관리합니다.

![계정을 "User"(관리자, 개발자)와 "Service Accounts"(봇)로 분류하고 각각 아이콘으로 표시한 이미지](https://kodekloud.com/kk-media/image/upload/v1752871333/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authentication/frame_90.jpg)

kubectl 도구로 보낸 요청이든 API로 직접 보낸 요청이든, 모든 요청은 kube-apiserver가 처리합니다. kube-apiserver는 다음과 같은 다양한 방식으로 각 요청을 인증합니다.

- 정적 비밀번호 파일(Static Password File)
- 정적 토큰 파일(Static Token File)
- 인증서(Certificates)
- LDAP, Kerberos 같은 서드파티 인증 프로토콜 연동

아래에서는 Kubernetes의 기본 인증을 이해하고 구현하기 가장 쉬운 방식인 정적 비밀번호 파일과 토큰 파일을 소개합니다.

## 정적 비밀번호(Static Password) 파일과 토큰 파일(Static Token)

가장 간단한 인증 방식은 사용자 목록과 함께 자격 증명(비밀번호), 사용자명, 사용자 ID를 담은 CSV 파일을 만드는 것입니다. 선택적으로 네 번째 열에 그룹 정보를 지정할 수 있습니다. 이 CSV 파일을 kube-apiserver의 인증 옵션으로 전달합니다.

### 정적 비밀번호 파일 예시

정적 비밀번호 파일을 사용하려면 다음 형식으로 CSV 파일(예: `user-details.csv`)을 만듭니다.

형식: `비밀번호,사용자명,사용자ID,그룹`

```csv
password123,user1,u0001,group1
password123,user2,u0002,group1
password123,user3,u0003,group2
password123,user4,u0004,group2
password123,user5,u0005,group2
```

그다음 kube-apiserver가 이 파일을 사용하도록 다음 옵션을 추가합니다.

```bash
kube-apiserver --basic-auth-file=user-details.csv
```

> **참고:** `--basic-auth-file`(정적 비밀번호 파일)은 Kubernetes 1.19에서 제거되어 현재 버전에서는 사용할 수 없습니다. 정적 토큰 파일 방식(`--token-auth-file`)은 아직 지원됩니다.

kubeadm 같은 도구를 사용한다면 kube-apiserver Pod 정의 파일을 수정합니다. 변경 후에는 kubeadm이 kube-apiserver를 자동으로 재시작합니다. 수정된 kube-apiserver 시작 명령어는 다음과 같습니다.

```bash
ExecStart=/usr/local/bin/kube-apiserver \
  --advertise-address=${INTERNAL_IP} \
  --allow-privileged=true \
  --apiserver-count=3 \
  --authorization-mode=Node,RBAC \
  --bind-address=0.0.0.0 \
  --enable-swagger-ui=true \
  --etcd-servers=https://127.0.0.1:2379 \
  --event-ttl=1h \
  --runtime-config=api/all \
  --service-cluster-ip-range=10.32.0.0/24 \
  --service-node-port-range=30000-32767 \
  -v=2 \
  --basic-auth-file=user-details.csv
```

다음은 kube-apiserver의 Pod 매니페스트 예시입니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
    - name: kube-apiserver
      image: k8s.gcr.io/kube-apiserver-amd64:v1.11.3
      command:
        - kube-apiserver
        - --authorization-mode=Node,RBAC
        - --advertise-address=172.17.0.107
        - --allow-privileged=true
        - --enable-admission-plugins=NodeRestriction
        - --enable-bootstrap-token-auth=true
        - --basic-auth-file=user-details.csv
```

### 정적 토큰 파일 예시

마찬가지로 정적 토큰 파일로도 인증할 수 있습니다. CSV 형식은 거의 같고, **비밀번호 대신 토큰**이 들어갑니다. 예를 들어 `user-token-details.csv`는 다음과 같습니다.

```csv
KpjCVbI7cFAHYPkByTIzRb7gulcUc4B,user10,u0010,group1
rJjncHmvtXHc6MlWQddhtvNyvhgTdXSC,user11,u0011,group1
mjpOFTEiF0kL9toikaRNTt59ePtczZSq,user12,u0012,group2
PG41IXhs7QjqWkmBkgvGT9gIoyUqZiJ,user13,u0013,group2
```

토큰 파일 옵션을 지정해 kube-apiserver를 시작합니다.

```bash
kube-apiserver --token-auth-file=user-token-details.csv
```

토큰 인증으로 요청을 보낼 때는 헤더에 토큰을 포함합니다.

```bash
curl -v -k https://master-node-ip:6443/api/v1/pods --header "Authorization: Bearer KpjCVbI7cFAHYPkByTIzRb7gulcUc4B"
```

- JWT는 Bearer로 보낼 수 있는 토큰 중 하나
- 모든 Bearer 토큰이 JWT인 것은 아니고, JWT가 반드시 Bearer로만 쓰이는 것도 아님
- **JWT(JSON Web Token)** 는 사용자 정보를 JSON으로 담고 전자서명을 붙인 토큰 형식입니다. 점(.)으로 구분된 세 부분으로 이루어짐

```text
eyJhbGciOiJSUzI1NiJ9 . eyJzdWIiOiJzeXN0ZW06c2Vydm... . Xk3j9dK2...
└──── Header ──────┘   └──────── Payload ─────────┘   └ Signature ┘
```

| 부분      | 내용                                      | 예시                        |
| --------- | ----------------------------------------- | --------------------------- |
| Header    | 서명 알고리즘, 토큰 타입                  | {"alg":"RS256","kid":"..."} |
| Payload   | 누구인지, 언제 만료되는지 등 정보(Claims) | sub, iss, aud, exp          |
| Signature | Header+Payload를 발급자의 개인키로 서명   | 위조 여부 검증용            |

![kube-apiserver와 관련된 Kubernetes 인증 메커니즘(정적 비밀번호 파일, 정적 토큰 파일, 인증서, ID 서비스)을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871334/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authentication/frame_180.jpg)

사용자명, 비밀번호, 토큰을 평문으로 저장하는 것은 본질적으로 안전하지 않습니다. 프로덕션 환경에서는 인증서 기반 인증을 사용하거나 신뢰할 수 있는 서드파티 ID 제공자와 연동하는 것을 고려하세요.

![해당 인증 메커니즘을 권장하지 않는다는 안내와 함께, 볼륨 마운트 고려 사항 및 kubeadm에서 새 사용자를 위한 역할 기반 인가 설정을 설명하는 노트](https://kodekloud.com/kk-media/image/upload/v1752871335/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authentication/frame_290.jpg)

kubeadm으로 클러스터를 구성할 때는 인증 파일을 볼륨으로 안전하게 마운트하고, 새 사용자에 대한 적절한 인가 정책을 배포해 클러스터를 무단 접근으로부터 보호해야 합니다.

이번 강의에서는 정적 비밀번호 파일과 토큰 파일로 Kubernetes 요청을 인증하는 방법을 다뤘습니다. 이후 섹션에서는 인증서 기반 인증과, Kubernetes가 인증서를 사용해 구성 요소 간 통신을 보호하는 방법을 자세히 살펴봅니다.

## 실습: Kubernetes 기본 인증 설정 (1.19에서 Deprecated)

> **참고:** 이 방식은 프로덕션 환경에서 권장되지 않으며, 학습 목적으로만 사용합니다. Kubernetes 1.19에서 deprecated 되었고 이후 릴리스에서는 더 이상 사용할 수 없습니다.

kubeadm 환경에서 기본 인증을 설정하려면 아래 절차를 따릅니다. 먼저 로컬에 사용자 정보 파일을 `/tmp/users/user-details.csv` 경로로 만듭니다.

```csv
password123,user1,u0001
password123,user2,u0002
password123,user3,u0003
password123,user4,u0004
password123,user5,u0005
```

kubeadm이 구성한 kube-apiserver Static Pod를 수정해 사용자 정보 파일을 전달합니다. 파일 위치는 `/etc/kubernetes/manifests/kube-apiserver.yaml`입니다. 먼저 사용자 파일이 있는 디렉터리를 볼륨으로 마운트합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
    - command:
        - kube-apiserver
      # ... 기존 옵션 생략
      image: k8s.gcr.io/kube-apiserver-amd64:v1.11.3
      name: kube-apiserver
      volumeMounts:
        - mountPath: /tmp/users
          name: usr-details
          readOnly: true
  volumes:
    - hostPath:
        path: /tmp/users
        type: DirectoryOrCreate
      name: usr-details
```

kube-apiserver 시작 옵션에 basic-auth 파일을 추가합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  name: kube-apiserver
  namespace: kube-system
spec:
  containers:
    - command:
        - kube-apiserver
        - --authorization-mode=Node,RBAC
        # ... 기존 옵션 생략
        - --basic-auth-file=/tmp/users/user-details.csv
```

이 사용자들에게 필요한 Role과 RoleBinding을 생성합니다.

```yaml
---
kind: Role
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""] # ""는 core API 그룹을 의미
    resources: ["pods"]
    verbs: ["get", "watch", "list"]

---
# 이 RoleBinding은 "user1"이 "default" 네임스페이스의 Pod를 읽을 수 있도록 허용
kind: RoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: user1 # 이름은 대소문자를 구분함
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role # Role 또는 ClusterRole이어야 함
  name: pod-reader # 바인딩할 Role 또는 ClusterRole의 이름과 일치해야 함
  apiGroup: rbac.authorization.k8s.io
```

생성이 끝나면 사용자 자격 증명으로 kube-apiserver에 인증할 수 있습니다.

```bash
curl -v -k https://localhost:6443/api/v1/pods -u "user1:password123"
```

## 참고 자료

- [Kubernetes 기본 개념](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)
- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Docker Hub](https://hub.docker.com/)
- [Terraform Registry](https://registry.terraform.io/)

---

# 서비스 어카운트 (Service Accounts)

> 이 글은 Kubernetes 서비스 어카운트의 생성, 관리, 보안 기능을 종합적으로 다룹니다.

이 글에서는 Kubernetes 서비스 어카운트를 다루는 방법을 설명합니다. 서비스 어카운트는 애플리케이션과 머신이 Kubernetes API와 안전하게 상호작용할 수 있게 해 주는 핵심 메커니즘입니다. Kubernetes에는 인증, 인가, 역할 기반 접근 제어 등 다양한 보안 기능이 있지만, 이 글은 애플리케이션 개발을 지원하는 서비스 어카운트에 집중합니다. 더 넓은 보안 주제는 [CKA 자격증 과정](https://learn.kodekloud.com/user/courses/cka-certification-course-certified-kubernetes-administrator)을 참고하세요.

## Kubernetes의 계정 유형

Kubernetes는 두 가지 유형의 계정을 지원합니다.

- **사용자 계정(User Account):** 사람이 사용합니다(예: 관리자, 개발자).
- **서비스 어카운트(Service Account):** 애플리케이션이나 머신이 사용합니다(예: Prometheus 같은 모니터링 도구, Jenkins 같은 CI/CD 시스템).

Python으로 작성한 간단한 Kubernetes 대시보드를 예로 들어 보겠습니다. 이 대시보드는 Kubernetes API에 질의해 모든 Pod 목록을 가져오고, 그 결과를 웹 화면에 보여줍니다. 대시보드는 Kubernetes API 인증에 서비스 어카운트를 사용합니다.

![kube-api를 통해 노드 3개짜리 Kubernetes 클러스터에 연결된 Kubernetes 대시보드 화면](https://kodekloud.com/kk-media/image/upload/v1752871397/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Service-Accounts/frame_110.jpg)

## 서비스 어카운트 생성 및 관리

애플리케이션용 서비스 어카운트를 만들려면 다음 명령어를 실행합니다. 이 예시에서는 `dashboard-sa`라는 서비스 어카운트를 만듭니다.

```bash
kubectl create serviceaccount dashboard-sa
```

생성 후 현재 네임스페이스의 모든 서비스 어카운트를 조회합니다.

```bash
kubectl get serviceaccount
# NAME           SECRETS   AGE
# default        1         218d
# dashboard-sa   1         4d
```

(1.24 이전 버전 기준) 서비스 어카운트를 만들면 Kubernetes가 자동으로 토큰을 생성해 Secret 오브젝트로 저장합니다. 애플리케이션은 이 토큰을 API 인증에 사용합니다.

토큰을 포함한 서비스 어카운트의 상세 정보는 다음 명령어로 확인합니다.

```bash
kubectl describe serviceaccount dashboard-sa
```

```text
Name:                dashboard-sa
Namespace:           default
Labels:              <none>
Annotations:         <none>
Image pull secrets:  <none>
Mountable secrets:   dashboard-sa-token-kbbdm
Tokens:              dashboard-sa-token-kbbdm
Events:              <none>
```

연결된 토큰(예: `dashboard-sa-token-kbbdm`)은 Secret에 저장되어 있습니다. 상세 내용을 보려면 다음을 실행합니다.

```bash
kubectl describe secret dashboard-sa-token-kbbdm
```

```text
Name:         dashboard-sa-token-kbbdm
Namespace:    default
Labels:       <none>
Type:         kubernetes.io/service-account-token

Data
====
ca.crt:     1025 bytes
namespace:  7 bytes
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6Ij...
```

이 토큰은 API 요청 시 Bearer 토큰으로 사용됩니다. 예를 들어 `curl`로 다음과 같이 호출합니다.

```bash
curl https://192.168.56.70:6443/api --insecure \
  --header "Authorization: Bearer eyJhbgG..."
```

서드파티 애플리케이션(예: 커스텀 대시보드, Prometheus)이 Kubernetes 클러스터 안에 배포되어 있다면, Kubernetes가 서비스 어카운트 토큰을 Pod 내부에 볼륨으로 자동 마운트해 줍니다. 별도 작업 없이 바로 토큰을 사용할 수 있어 토큰 관리가 간단해집니다.

## 기본(default) 서비스 어카운트 동작

모든 Kubernetes 네임스페이스에는 기본적으로 `default` 서비스 어카운트가 있습니다. 서비스 어카운트를 지정하지 않고 Pod를 만들면, Kubernetes가 default 서비스 어카운트의 토큰을 자동으로 마운트합니다. 다음은 커스텀 대시보드 애플리케이션의 Pod 정의입니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-kubernetes-dashboard
spec:
  containers:
    - name: my-kubernetes-dashboard
      image: my-kubernetes-dashboard
```

이 Pod가 실행되면 default 서비스 어카운트 토큰이 자동으로 마운트됩니다. 다음 명령어로 확인할 수 있습니다.

```bash
kubectl describe pod my-kubernetes-dashboard
```

출력에 다음과 같은 볼륨 마운트가 포함됩니다.

```text
Name:           my-kubernetes-dashboard
Namespace:      default
Annotations:    <none>
Status:         Running
IP:             10.244.0.15
Containers:
  my-kubernetes-dashboard:
    Image:      my-kubernetes-dashboard
Mounts:
  /var/run/secrets/kubernetes.io/serviceaccount from default-token-j4hkv (ro)
Volumes:
  default-token-j4hkv:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  default-token-j4hkv
    Optional:    false
```

마운트된 토큰 디렉터리의 내용을 확인합니다.

```bash
kubectl exec -it my-kubernetes-dashboard -- ls /var/run/secrets/kubernetes.io/serviceaccount
# ca.crt  namespace  token
```

토큰 내용을 확인합니다.

```bash
kubectl exec -it my-kubernetes-dashboard -- cat /var/run/secrets/kubernetes.io/serviceaccount/token
```

## 커스텀 서비스 어카운트 사용

앞서 만든 `dashboard-sa` 서비스 어카운트를 사용하려면 Pod 명세를 아래처럼 수정합니다. 실행 중인 Pod의 서비스 어카운트는 변경할 수 없으므로 Pod를 삭제 후 다시 만들어야 합니다. 반면 Deployment는 수정하면 자동으로 롤아웃이 진행됩니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-kubernetes-dashboard
spec:
  serviceAccountName: dashboard-sa
  containers:
    - name: my-kubernetes-dashboard
      image: my-kubernetes-dashboard
```

배포 후 Pod가 새 서비스 어카운트를 사용하는지 확인합니다.

```bash
kubectl describe pod my-kubernetes-dashboard
```

이제 볼륨 마운트가 `dashboard-sa-token-kbbdm`을 참조해야 합니다.

서비스 어카운트 토큰이 자동으로 마운트되지 않게 하려면 `automountServiceAccountToken: false`를 설정합니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-kubernetes-dashboard
spec:
  automountServiceAccountToken: false
  containers:
    - name: my-kubernetes-dashboard
      image: my-kubernetes-dashboard
```

## Kubernetes 버전별 변경 사항: 1.22와 1.24

Kubernetes v1.22 이전에는 모든 서비스 어카운트에 만료 기간이 없는(unbounded) 토큰을 담은 Secret이 자동으로 연결되었습니다.

v1.22에서는 TokenRequest API(KEP 1205)가 도입되었습니다. 이 API로 생성한 토큰은 다음 특성을 가집니다.

- 대상 제한(Audience-bound)
- 시간 제한(Time-bound)
- 오브젝트 제한(Object-bound)

이제 Pod를 만들면 Kubernetes가 토큰 컨트롤러 API와 통신해 유효 기간이 정해진 토큰을 생성합니다. 다음은 Projected 볼륨을 사용하는 Pod 정의 예시입니다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  namespace: default
spec:
  containers:
    - name: nginx
      image: nginx
      volumeMounts:
        - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
          name: kube-api-access-6mtg8
          readOnly: true
  volumes:
    - name: kube-api-access-6mtg8
      projected:
        defaultMode: 420
        sources:
          - serviceAccountToken:
              expirationSeconds: 3607
              path: token
          - configMap:
              name: kube-root-ca.crt
              items:
                - key: ca.crt
                  path: ca.crt
          - downwardAPI:
              items:
                - fieldRef:
                    apiVersion: v1
                    fieldPath: metadata.namespace
```

예전에는 서비스 어카운트 토큰이 일반 Secret으로 마운트되었지만, 이제는 토큰 컨트롤러 API와 동적으로 연동되는 Projected 볼륨으로 제공됩니다.

v1.24부터는 서비스 어카운트를 만들어도 만료 없는 토큰을 담은 Secret이 더 이상 자동 생성되지 않습니다. 대신 TokenRequest API로 토큰을 명시적으로 생성해야 합니다.

```bash
kubectl create token dashboard-sa
```

이 명령어는 만료 기간이 있는 토큰을 출력합니다(별도 설정이 없으면 기본 1시간). 토큰 내용은 JWT.io 같은 도구나 다음 명령어로 디코딩해 확인할 수 있습니다.

```bash
jq -R 'split(".") | select(length > 0) | .[0],.[1] | @base64d | fromjson' <<< <토큰>
```

![왼쪽에 인코딩된 데이터, 오른쪽에 디코딩된 JSON 데이터를 보여주는 JWT 디코딩 화면](https://kodekloud.com/kk-media/image/upload/v1752871398/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Service-Accounts/frame_560.jpg)

만료 없는 토큰은 보안과 확장성 측면에서 문제가 될 수 있으며, TokenRequest API가 이 문제를 해결합니다.

![서비스 어카운트 토큰으로 쓰이는 JWT의 보안 및 확장성 문제를 다룬 Kubernetes v1.22의 KEP 1205 슬라이드](https://kodekloud.com/kk-media/image/upload/v1752871400/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Service-Accounts/frame_580.jpg)

v1.22 이후 토큰은 대상과 시간이 제한되어, 무기한 유효한 토큰의 문제가 사라졌습니다. v1.24는 여기서 더 나아가 만료 없는 Secret 기반 토큰을 최소화하고, TokenRequest API로 생성한 토큰을 사용하도록 했습니다.

![Audience-bound, Time-bound 특성을 갖는 TokenRequestAPI를 소개하는 Kubernetes v1.22 KEP 1205(Bound Service Account Tokens) 슬라이드](https://kodekloud.com/kk-media/image/upload/v1752871401/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Service-Accounts/frame_620.jpg)

### 만료 없는 토큰 Secret 수동 생성

보안상 영향을 이해한 상태에서 만료 없는 토큰이 꼭 필요하다면, 예전 방식처럼 Secret을 직접 만들 수 있습니다. 타입을 `kubernetes.io/service-account-token`으로 지정하고 어노테이션을 추가합니다.

```yaml
apiVersion: v1
kind: Secret
type: kubernetes.io/service-account-token
metadata:
  name: mysecretname
  annotations:
    kubernetes.io/service-account.name: dashboard-sa
```

Secret이 올바르게 연결되도록 서비스 어카운트를 먼저 만든 뒤 Secret을 생성해야 합니다. 다만 보안과 토큰 관리 측면에서 TokenRequest API(`kubectl create token`) 사용을 강력히 권장합니다.

![v1.22부터 안전한 토큰 관리를 위해 TokenRequest API 사용을 권장하는 서비스 어카운트 토큰 Secret 설명](https://kodekloud.com/kk-media/image/upload/v1752871402/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Service-Accounts/frame_830.jpg)

## 참고 자료

- [Kubernetes Enhancement Proposals](https://github.com/kubernetes/enhancements)
- [서비스 어카운트 및 Secret 공식 문서](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)

---

# TLS 소개 (TLS Introduction)

> 이번 강의에서는 TLS 인증서로 Kubernetes 클러스터를 보호하는 방법과, 인증서와 관련해 자주 발생하는 문제의 해결 방법을 다룹니다.

이번 강의에서는 Kubernetes의 TLS 인증서를 다룹니다. TLS 인증서로 Kubernetes 클러스터를 보호하는 방법을 살펴보고, 자주 발생하는 문제의 해결 방법도 함께 다룹니다. 많은 사용자가 TLS 인증서를 다루는 데 어려움을 느끼기 때문에, 이 강의 시리즈는 Kubernetes에서 인증서를 효과적으로 다루는 데 필요한 이해와 자신감을 갖추도록 구성되어 있습니다.

이 섹션을 마치면 일반 환경과 Kubernetes 클러스터 모두에서 인증서를 구성하고 문제를 해결할 수 있게 됩니다. 이 주제를 익히려면 먼저 TLS 인증서가 어떻게 동작하는지, 그리고 인증 기관(CA, Certificate Authority)이 어떤 핵심 역할을 하는지 확실히 이해해야 합니다.

![Kubernetes 환경에서 TLS 인증서를 이해하고, 생성하고, 구성하고, 조회하고, 문제를 해결하는 것 등 TLS 인증서 관련 학습 목표를 나열한 이미지](https://kodekloud.com/kk-media/image/upload/v1752871418/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Introduction/frame_70.jpg)

먼저 인증서의 개요부터 시작해 인증 기관의 역할과 TLS 인증서의 기본 동작 원리를 설명합니다. 이미 이런 기초 개념에 익숙하다면, Kubernetes 전용 구현과 문제 해결 기법을 다루는 섹션으로 바로 넘어가도 됩니다.

TLS가 처음이라면 Kubernetes 관련 세부 내용으로 들어가기 전에 기본 개념부터 복습하세요. 기초가 탄탄하면 고급 주제도 훨씬 쉽게 이해할 수 있습니다.

---

# TLS 기초 (TLS Basics)

> 이 글은 SSL/TLS 인증서의 기본 개념, 웹 통신 보호에서의 역할, 그리고 SSH 접근을 위한 키 페어 설정을 다룹니다.

이번 강의에서는 SSL/TLS 인증서를 다룹니다. TLS 인증서의 기본 개념과 HTTPS 웹 통신 보호에서의 핵심 역할, 올바른 설정 방법을 배웁니다. 또한 키 페어로 서버의 SSH 접근을 보호하는 방법도 살펴봅니다.

사용자가 웹 서버에 접속하면 TLS 인증서가 통신을 암호화하고 서버의 신원을 검증합니다. 안전한 연결이 없으면 인터넷 뱅킹 자격 증명 같은 민감한 데이터가 평문으로 전송되어 가로채기와 악용에 취약해집니다. 암호화는 읽을 수 있는 데이터(평문, plaintext)를 암호문(ciphertext)으로 바꾸므로, 복호화 키만 안전하게 지켜진다면 데이터를 가로채더라도 읽을 수 없습니다.

데이터 암호화에는 보통 키가 사용됩니다. 키는 평문을 암호문으로 바꾸는 데 쓰이는 무작위 문자열입니다. 대칭키 암호화(Symmetric Encryption)에서는 **암호화와 복호화에 같은 키를 사용**합니다. 이 방식은 키가 데이터와 <u>같은 네트워크 경로로 전달</u>되면 키가 탈취될 위험이 있습니다.

이 위험을 줄이기 위해 비대칭키 암호화(Asymmetric Encryption)를 사용합니다. 이 방식은 키 페어를 사용합니다. 개인키(Private Key)는 비밀로 유지하고, 공개키(Public Key)는 누구나 데이터 암호화에 사용할 수 있습니다. 공개키로 암호화한 데이터는 개인키로만 복호화할 수 있으므로, 공개키가 알려져 있어도 안전하게 통신할 수 있습니다.

![개인키와 공개키를 각각의 아이콘으로 표현한 비대칭키 암호화 그림](https://kodekloud.com/kk-media/image/upload/v1752871404/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_150.jpg)

비대칭키 암호화는 공개키/개인키 페어를 사용합니다. 개인키는 비밀로 유지하고, 공개키는 데이터 암호화를 위해 공개적으로 배포합니다.

## 키 페어로 SSH 보호하기

서버 SSH 접근 보호는 키 페어의 대표적인 활용 사례입니다. 탈취되기 쉬운 기존 비밀번호 대신 키 페어를 생성합니다. 공개키는 서버에 두고 개인키는 본인이 보관하므로, 본인만 서버에 접근할 수 있습니다.

SSH 키를 생성하려면 다음 명령어를 실행합니다.

```bash
ssh-keygen
```

다음 두 파일이 생성됩니다.

- `id_rsa`: 개인키
- `id_rsa.pub`: 공개키

서버를 보호하려면 공개키 파일 내용을 서버의 `~/.ssh/authorized_keys` 파일에 추가합니다.

```bash
# 서버에 등록된 공개키 확인
cat ~/.ssh/authorized_keys
```

그다음 개인키로 서버에 접속합니다.

```bash
ssh -i id_rsa user1@server1
```

로그인에 성공하면 SSH 보안 접속이 설정된 것입니다. 여러 서버를 보호해야 한다면 각 서버에 공개키를 복사하면 됩니다. 마찬가지로 다른 사용자도 자신의 키 페어를 만들고, 공개키를 해당 서버의 `authorized_keys` 파일에 추가하면 됩니다.

## TLS로 웹 서버 보호하기

웹 서버에서 대칭키 암호화만 사용하면 암호화 키를 네트워크로 전송해야 하므로 위험합니다. 비대칭키 암호화는 클라이언트와 서버 사이에서 대칭키를 안전하게 전달하는 방식으로 이 문제를 해결합니다.

HTTPS에서는 사용자가 웹사이트에 접속하면 서버가 SSL/TLS 인증서에 담긴 공개키를 보냅니다. 공격자가 공개키를 가로채더라도, 대응하는 개인키는 서버만 가지고 있으므로 대칭키를 복호화할 수 없습니다.

OpenSSL로 웹 서버용 RSA 키 페어를 생성합니다.

```bash
# 개인키 생성
openssl genrsa -out my-bank.key 2048
# 개인키에서 공개키 추출
openssl rsa -in my-bank.key -pubout > mybank.pem
```

사용자가 접속하면 다음 순서로 진행됩니다.

1. 서버가 인증서에 담긴 공개키를 보냅니다.
2. 브라우저가 새로 생성한 대칭키를 이 공개키로 암호화합니다.
3. 서버가 개인키로 대칭키를 복호화합니다.
4. 이후 통신은 대칭키로 암호화됩니다.

이 방식 덕분에 암호화된 대칭키와 공개키를 모두 가로채더라도, 개인키를 가진 서버만 대칭키를 복호화해 안전한 통신을 유지할 수 있습니다.

```text
① 은행 → 나 : "여기 우리 은행 자물쇠(은행 공개키)야. 열린 상태로 줄게."
              (도둑도 이 자물쇠를 봄. 하지만 상관없음)

② 나       : 비밀 열쇠(대칭키)를 하나 새로 만들고,
              상자에 넣은 다음 은행 자물쇠로 '찰칵' 잠금

③ 나 → 은행 : 잠긴 상자를 보냄
              (도둑이 상자를 가로챔. 하지만 은행 자물쇠를 열 수 있는 열쇠(은행 개인키)가 없어서 못 엶)

④ 은행     : 자기만 가진 열쇠(개인키)로 상자를 열어 비밀 열쇠(대칭키)를 꺼냄

⑤ 이제 나와 은행만 같은 비밀 열쇠(대칭키)를 가짐
   → 이후 모든 대화는 이 비밀 열쇠로 암호화
```

- 비대칭키는 매우 느립니다. 그래서 역할을 나눕니다.
- 비대칭키: 처음에 대칭키를 안전하게 건네줄 때만 사용
- 대칭키: 실제 데이터를 주고받을 때 사용

## 디지털 인증서의 역할

디지털 인증서는 단순히 공개키를 담는 그릇이 아닙니다. 다음과 같은 중요한 정보를 제공합니다.

- 인증서 소유자의 신원(Subject)
- 발급자의 신원(Issuer)
- 유효 기간
- 여러 도메인을 지원하기 위한 주체 대체 이름(SAN, Subject Alternative Name)

예를 들어 인증서에는 다음과 같은 정보가 담겨 있습니다.

```text
Certificate:
    Data:
        Serial Number: 420327018966204255
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=kubernetes
        Validity
            Not After : Feb  9 13:41:28 2020 GMT
        Subject: CN=my-bank.com
        X509v3 Subject Alternative Name:
            DNS:mybank.com, DNS:i-bank.com,
            DNS:we-bank.com,
        Subject Public Key Info:
            00:b9:b0:55:24:fb:a4:ef:77:73:7c:9b
```

![일련번호, 서명 알고리즘, 발급자, 유효 기간, 주체 대체 이름 등이 담긴 "my-bank.com" 디지털 인증서](https://kodekloud.com/kk-media/image/upload/v1752871413/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_630.jpg)

인증서의 도메인 이름이 URL과 일치하지 않거나, 알 수 없는 주체가 자체 서명(Self-signed)한 인증서라면 브라우저가 경고를 표시합니다.

```text
① 도둑이 중간에서 은행의 자물쇠를 가로채고,
   대신 '도둑의 자물쇠'를 나에게 보냄 ("은행 자물쇠야~")

② 나는 속아서 비밀 열쇠(대칭키)를 '도둑 자물쇠'로 잠가서 보냄

③ 도둑이 자기 열쇠로 상자를 열고 비밀 열쇠를 훔침
   → 이후 모든 대화를 도둑이 엿볼 수 있음
```

- 이것을 **중간자 공격(MITM, Man-in-the-Middle)** 이라고 합니다. 암호화를 아무리 잘해도 상대가 누구인지 확인하지 못하면 소용이 없음
- 해결: 보증서(인증서)와 보증인(CA)

| 비유                         | 실제 용어                                       |
| ---------------------------- | ----------------------------------------------- |
| 은행의 자물쇠                | 서버의 공개키                                   |
| 인감증명서                   | 인증서 (Certificate)                            |
| 증명서를 발급하는 기관(나라) | CA (Certificate Authority, 인증기관)            |
| 기관의 공식 도장             | CA의 전자서명(CA의 Private key를 사용하여 서명) |

- 인증서 = 자물쇠(공개키) + 주인 정보("www.mybank.com") + CA의 도장(서명)

### 암호화와 전자서명

| 목적     | 무엇으로 하나      | 무엇으로 확인하나  |
| -------- | ------------------ | ------------------ |
| 암호화   | 공개키로 잠금      | 개인키로 열기      |
| 전자서명 | 개인키로 도장 찍기 | 공개키로 도장 확인 |

- 키 쌍을 반대 방향으로 사용
- CA의 개인키 = 진짜 도장. CA만 가지고 있으므로 아무도 위조할 수 없습니다.
- CA의 공개키 = 도장 견본. 누구나 가지고 있어서 도장이 진짜인지 대조할 수 있습니다.

그렇다면 도장 견본(CA 공개키)은 어디서 받을까요?

- 브라우저와 OS에 처음부터 설치되어 있습니다. DigiCert, Let's Encrypt 같은 신뢰할 수 있는 CA 목록이 미리 들어 있습니다.

## 인증 기관(CA)을 통한 신뢰 확보

누구나 인증서를 만들 수 있으므로(위조 인증서 포함), Symantec, DigiCert, Comodo, GlobalSign 같은 신뢰할 수 있는 인증 기관(CA)이 신뢰를 확보하는 데 중요한 역할을 합니다. 과정은 다음과 같습니다.

1. 개인키와 도메인 이름으로 인증서 서명 요청(CSR, Certificate Signing Request)을 생성합니다.

   ```bash
   openssl req -new -key my-bank.key -out my-bank.csr -subj "/C=US/ST=CA/O=MyOrg, Inc./CN=my-bank.com"
   ```

2. CSR을 CA에 제출합니다.

3. CA가 정보를 검증하고, 확인이 끝나면 인증서에 서명합니다.

4. 서명된 인증서를 돌려받아 서버에 설치하면, 브라우저가 웹사이트를 신뢰하게 됩니다.

![Symantec, GlobalSign, DigiCert 로고와 함께 "MY-BANK.COM"에 대한 인증서 서명, 검증, 발급 단계를 보여주는 CA 프로세스 그림](https://kodekloud.com/kk-media/image/upload/v1752871414/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_790.jpg)

브라우저에는 주요 CA들의 공개키가 미리 내장되어 있어서, 이 CA들이 발급한 인증서를 기본적으로 신뢰합니다. 덕분에 브라우저는 인증서가 정상적인 것인지 검증할 수 있습니다.

공개 CA는 전자상거래 플랫폼 같은 외부 웹사이트를 보호하고, 사설 CA(Private CA)는 사내 인트라넷이나 급여 시스템 같은 내부 애플리케이션을 보호하는 데 사용할 수 있습니다.

![CA 로고, 안전한 인터넷 뱅킹 웹페이지, "MY-BANK.COM" 디지털 인증서로 인증 기관의 개념을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871415/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_900.jpg)

## TLS 통신 과정 요약

TLS 통신 과정을 정리하면 다음과 같습니다.

| 단계                | 설명                                                                         |
| ------------------- | ---------------------------------------------------------------------------- |
| **1. 키 페어 생성** | 관리자는 SSH용 키 페어를, 웹 서버는 HTTPS용 키 페어를 생성합니다.            |
| **2. CSR 생성**     | 웹 서버가 인증서 서명 요청(CSR)을 만들어 CA에 제출합니다.                    |
| **3. 인증서 서명**  | CA가 자신의 개인키로 인증서에 서명하고, 서명된 인증서를 서버에 돌려줍니다.   |
| **4. 인증서 전달**  | 사용자가 웹사이트에 접속하면, 서버가 공개키가 담긴 서명된 인증서를 보냅니다. |
| **5. 인증서 검증**  | 브라우저가 CA의 공개키로 인증서를 검증합니다.                                |
| **6. 대칭키 교환**  | 브라우저가 대칭키를 생성해 서버의 공개키로 암호화한 뒤 서버로 보냅니다.      |
| **7. 보안 통신**    | 서버가 개인키로 대칭키를 복호화하고, 이후 모든 통신은 암호화됩니다.          |

일부 고급 시나리오에서는 서버가 상호 인증(mTLS)을 위해 클라이언트 인증서를 요구하기도 하지만, 일반적인 웹 접속에서는 흔하지 않습니다.

CA, 키 페어, 디지털 인증서, 키 관리 관행을 모두 포함하는 이 전체 체계를 공개키 기반 구조(PKI, Public Key Infrastructure)라고 합니다.

![인증 기관, 클라이언트/서버 인증서, 키, 자물쇠 등의 요소로 보안 과정을 표현한 공개키 기반 구조(PKI) 그림](https://kodekloud.com/kk-media/image/upload/v1752871416/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_1100.jpg)

[준비단계] 은행이 인증서를 발급받는 과정

```text
① 은행: 개인키 생성                    (앞에서 한 그대로)
② 은행: CSR(인증서 서명 요청) 작성      "제 자물쇠와 정보입니다. 도장 찍어주세요"
③ CA:   은행이 진짜 mybank.com 주인인지 확인
④ CA:   CA 개인키로 도장을 찍어 인증서 발급
```

```bash
# ② CSR 생성 (공개키 + 도메인 정보)
openssl req -new -key my-bank.key -out my-bank.csr -subj "/CN=mybank.com"

# ④ CA가 서명해서 인증서 발급 (CA 입장에서 실행)
openssl x509 -req -in my-bank.csr -CA ca.crt -CAkey ca.key -out my-bank.crt
```

[접속 단계] 내가 은행에 접속할 때

```text
① 은행 → 나 : 인증서(자물쇠 + 정보 + CA 도장)를 보냄

② 나       : 브라우저에 있는 CA 도장 견본(CA 공개키)으로 도장 대조
              - 도장이 진짜인가?
              - 인증서의 도메인이 지금 접속한 주소와 같은가?
              - 유효기간이 지나지 않았나?

③ 모두 통과하면 → 진짜 은행 자물쇠임을 확신
   → 앞에서 배운 과정대로 대칭키를 잠가서 보냄
```

- 도둑이 가짜 자물쇠를 보내면 어떻게 될까요? 도둑은 CA 도장을 찍을 수 없습니다. CA 개인키가 없기 때문입니다. 그래서 브라우저가 "연결이 비공개로 설정되어 있지 않습니다" 경고를 띄웁니다.

## 키와 인증서 파일 이름 규칙

공개키가 담긴 인증서는 보통 `.crt` 또는 `.pem` 확장자를 사용합니다(예: `server.crt`, `server.pem`, `client.crt`, `client.pem`). 개인키는 보통 `.key` 확장자를 사용하거나 파일 이름에 "key"가 들어갑니다(예: `server.key`, `server-key.pem`). 이 이름 규칙을 지키면 공개 인증서와 개인키를 쉽게 구분할 수 있습니다.

![공개키와 개인키의 차이를 파일 확장자와 표현 방식으로 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871417/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-Basics/frame_1180.jpg)

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Docker Hub](https://hub.docker.com/)

---

# Kubernetes의 TLS (TLS in Kubernetes)

> 이 글은 TLS 인증서로 Kubernetes 클러스터를 보호하는 방법을 설명하며, 각 인증서의 역할과 이름 규칙, 그리고 Kubernetes 환경에서의 적용 방식을 다룹니다.

이번 강의에서는 TLS 인증서로 Kubernetes 클러스터를 보호하는 방법을 자세히 다룹니다. 여러 인증서의 역할과 이름 규칙을 설명한 뒤, 이 개념들이 Kubernetes 환경에 어떻게 적용되는지 살펴봅니다.

앞선 강의에서는 공개키(Public Key)와 개인키(Private Key)의 기본 개념과 연결 보호에서의 역할을 알아봤습니다. 함께 살펴본 인증서는 다음과 같습니다.

- **서버 인증서(Server Certificate):** 서버에 배포됩니다.
- **루트 인증서(Root Certificate):** 인증 기관(CA, Certificate Authority)이 보유하며, 서버 인증서에 서명하는 데 사용합니다.
- **클라이언트 인증서(Client Certificate):** 클라이언트가 서버에 자신을 인증할 때 사용합니다.

인증서 파일은 다음과 같은 이름 규칙을 따릅니다.

- 공개키가 담긴 인증서는 보통 `.crt` 또는 `.pem` 확장자를 사용합니다(예: `server.crt`, `client.pem`).
- 개인키는 확장자에 "key"가 들어가거나(예: `.key`) 파일 이름에 "key"가 들어갑니다(예: `server-key.pem`).

아래 이미지는 인증 기관(CA) 체계를 보여주며, 루트 인증서, 클라이언트 인증서, 서버 인증서와 각각의 공개키/개인키를 나타냅니다.

![루트 인증서, 클라이언트 인증서, 서버 인증서와 보안 통신을 위한 공개키/개인키를 보여주는 인증 기관(CA) 체계 그림](https://kodekloud.com/kk-media/image/upload/v1752871611/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes/frame_60.jpg)

## Kubernetes 클러스터의 TLS 구성 요소

안전한 Kubernetes 클러스터를 위해서는 마스터 노드(Master Node)와 워커 노드(Worker Node) 사이의 통신이 TLS로 암호화되어야 합니다. `kubectl`을 사용하는 관리자든 클러스터 내부 서비스든, 모든 상호작용은 TLS로 보호된 연결을 사용합니다. 주요 요구 사항은 두 가지입니다.

1. 서버 구성 요소(예: API 서버, etcd, kubelet)는 TLS 인증서로 통신을 보호해야 합니다.
2. 클라이언트 구성 요소(예: 관리자 사용자, 스케줄러, 컨트롤러 매니저, kube-proxy)는 인증을 위해 유효한 클라이언트 인증서를 제시해야 합니다.

### 서버 인증서 (Server Certificates)

주요 서버 구성 요소와 각각의 인증서는 다음과 같습니다.

- **Kube API 서버(Kube API Server):**\
  내부 구성 요소와 외부 사용자에게 HTTPS 서비스를 제공합니다. 이 통신을 보호하려면 서버 인증서와 개인키(`apiserver.crt`, `apiserver.key`)가 필요합니다.

- **etcd 서버(etcd Server):**\
  클러스터의 주 데이터 저장소 역할을 하며, 자체 인증서와 키 페어(`etcd-server.crt`, `etcd-server.key`)가 필요합니다.

- **Kubelet(워커 노드, Worker Nodes):**\
  모든 워커 노드에서 kubelet 서비스가 실행되며, API 서버와 통신하기 위한 HTTPS API 엔드포인트를 제공합니다. 이 엔드포인트에는 인증서와 키 페어(`kubelet.crt`, `kubelet.key`)를 사용합니다.

아래 그림은 Kube API 서버, etcd, kubelet 서비스가 사용하는 서버 인증서를 정리한 것입니다.

![Kube-API, ETCD, Kubelet 서버의 서버 인증서와 각각의 인증서 및 키 파일을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871613/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes/frame_240.jpg)

### 클라이언트 인증서 (Client Certificates)

이제 서버와 상호작용하는 클라이언트 구성 요소를 살펴봅니다.

- **관리자 사용자(Admin User):**\
  관리자는 `kubectl`이나 REST API 직접 호출로 Kubernetes 클러스터에 접속합니다. 관리자는 클라이언트 인증서(`admin.crt`)와 대응하는 키(`admin.key`)로 인증합니다.

- **스케줄러(Scheduler):**\
  API 서버에 스케줄링 대기 중인 Pod를 질의하고, 적절한 워커 노드에 배치합니다. 인증에는 인증서와 키 페어(`scheduler.crt`, `scheduler.key`)를 사용합니다.

- **Kube 컨트롤러 매니저(Kube Controller Manager):**\
  스케줄러와 마찬가지로 자체 인증서를 사용해 API 서버와 안전하게 인증하고 통신합니다.

- **Kube 프록시(Kube Proxy):**\
  워커 노드의 네트워크 규칙을 관리하며, 전용 클라이언트 인증서(`kube-proxy.crt`, `kube-proxy.key`)가 필요합니다.

서버가 다른 서비스와 통신할 때는 클라이언트 역할을 하기도 합니다. 예를 들어 Kube API 서버는 etcd 서버와 통신합니다. 이때 자신의 인증서(`apiserver.crt`/`apiserver.key`)를 그대로 사용하거나, etcd 인증 전용으로 별도 생성한 인증서 페어를 사용할 수 있습니다.

아래 그림은 Kubernetes 구성 요소 간 인증에 클라이언트 인증서와 키가 어떻게 사용되는지 보여줍니다.

![Kube-API 서버, ETCD 서버 등 Kubernetes 구성 요소 간 인증에 사용되는 클라이언트 인증서와 키를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871614/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes/frame_390.jpg)

### 인증서 그룹 분류

관리를 단순화하기 위해 Kubernetes 클러스터의 인증서는 두 그룹으로 나눌 수 있습니다.

| 인증서 그룹                            | 설명                                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------- |
| 클라이언트 인증서(Client Certificates) | 관리자, 스케줄러, 컨트롤러 매니저, kube-proxy가 Kube API 서버에 접근할 때 사용합니다. |
| 서버 인증서(Server Certificates)       | Kube API 서버, etcd 서버, kubelet이 들어오는 클라이언트 연결을 인증할 때 사용합니다.  |

### 인증 기관(Certificate Authority)의 역할

클라이언트 인증서와 서버 인증서 모두에 서명하려면 인증 기관(CA)이 필요합니다. Kubernetes는 클러스터마다 최소 하나의 CA가 필요합니다. 배포 환경에 따라 컨트롤 플레인(Control Plane)용 CA와 etcd용 CA를 따로 두기도 합니다. 이번 강의에서는 인증서와 키 이름이 `ca.crt`, `ca.key`인 단일 CA를 기준으로 설명합니다.

아래 그림은 CA가 서명한 여러 Kubernetes 구성 요소의 클라이언트 인증서와 서버 인증서를 한눈에 보여줍니다.

![admin, scheduler, controller-manager, kube-proxy, etcd 서버, kube-API 서버, kubelet 서버 등 Kubernetes 구성 요소의 클라이언트 인증서와 서버 인증서를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871615/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes/frame_420.jpg)

이상으로 Kubernetes 클러스터에서 사용하는 TLS 인증서와 각각의 역할을 살펴봤습니다. 다음 섹션에서는 CA로 이 인증서들을 생성하고 서명하는 방법을 알아봅니다.

---

# Kubernetes TLS 인증서 생성 (TLS in Kubernetes Certificate Creation)

> 이 글은 OpenSSL로 Kubernetes 클러스터용 인증서를 생성하는 방법을 설명하며, 보안 통신을 위한 CA 인증서, 클라이언트 인증서, 서버 인증서를 중심으로 다룹니다.

이 글에서는 OpenSSL로 Kubernetes 클러스터용 인증서를 생성하는 방법을 설명합니다. EasyRSA, CFSSL 같은 도구도 있지만 여기서는 OpenSSL을 사용합니다. 먼저 인증 기관(CA, Certificate Authority) 인증서를 만든 뒤, 사용자용 클라이언트 인증서(Client Certificate)와 핵심 구성 요소용 서버 인증서(Server Certificate)를 생성합니다.

## CA 인증서 생성

먼저 CA 개인키(Private Key)를 생성하고, 공통 이름(CN, Common Name)이 "KUBERNETES-CA"인 인증서 서명 요청(CSR, Certificate Signing Request)을 만든 뒤 자체 서명(Self-sign)합니다. CSR에는 인증서의 모든 정보가 담기지만, CA 키로 서명하기 전까지는 서명되지 않은 상태입니다.

다음 명령어로 CA 인증서를 생성합니다.

```bash
# 1. CA 개인키 생성
openssl genrsa -out ca.key 2048
# 2. CSR 생성
openssl req -new -key ca.key -subj "/CN=KUBERNETES-CA" -out ca.csr
# 3. 자신의 개인키로 자체 서명
openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt
```

이제 CA 인증서(`ca.crt`)와 대응하는 개인키(`ca.key`)가 만들어졌습니다.

## 클라이언트 인증서 생성

### 관리자 사용자(Admin User) 인증서

관리자 사용자는 먼저 개인키를 생성합니다. 그다음 공통 이름이 "kube-admin"인 CSR을 만들고, CA 인증서와 CA 개인키로 서명합니다. 이 이름은 감사 로그(Audit Log) 등 시스템 기능에서 사용되므로 중요합니다.

다음 명령어로 관리자 사용자 인증서를 생성합니다.

```bash
openssl genrsa -out admin.key 2048
openssl req -new -key admin.key -subj "/CN=kube-admin" -out admin.csr
# 자체 서명이 아니라 CA 인증서와 CA 키로 서명
openssl x509 -req -in admin.csr -CA ca.crt -CAkey ca.key -out admin.crt
```

관리자와 일반 사용자를 구분하려면 CSR에 그룹 정보를 넣습니다. 그룹은 조직(O, Organization) 필드로 지정합니다. 예를 들어 `system:masters` 그룹을 지정하면 관리자 권한이 부여됩니다.

```bash
openssl genrsa -out admin.key 2048
openssl req -new -key admin.key -subj "/CN=kube-admin/O=system:masters" -out admin.csr
openssl x509 -req -in admin.csr -CA ca.crt -CAkey ca.key -out admin.crt
```

위 명령어로 관리자 권한을 나타내는 서명된 인증서가 만들어집니다. Kube 스케줄러(Kube Scheduler), 컨트롤러 매니저(Controller Manager), Kube 프록시(Kube Proxy) 같은 다른 Kubernetes 구성 요소의 인증서도 같은 절차로 생성합니다. 이 인증서들로 kube-apiserver에 안전하게 인증할 수 있으며, 키, 클라이언트 인증서, CA 인증서를 사용해 REST API를 호출할 수 있습니다.

```bash
curl https://kube-apiserver:6443/api/v1/pods \
  --key admin.key --cert admin.crt --cacert ca.crt
```

다음과 같은 JSON 응답이 반환됩니다.

```json
{
  "kind": "PodList",
  "apiVersion": "v1",
  "metadata": {
    "selfLink": "/api/v1/pods"
  },
  "items": []
}
```

대부분의 Kubernetes 클라이언트는 이 값들을 KubeConfig라는 설정 파일에 모아 두고 사용합니다. KubeConfig에는 API 서버 엔드포인트와 사용할 인증서 정보가 담겨 있습니다.

## 인증 기관과 상호 신뢰

안전하게 통신하려면 클라이언트와 서버가 같은 CA 루트 인증서(Root Certificate)를 사용해야 합니다. 브라우저가 웹사이트 인증서를 검증하는 것처럼, 이 상호 신뢰 덕분에 양쪽이 제시하는 인증서가 신뢰할 수 있는 기관이 서명한 것임을 확인할 수 있습니다.

## 서버 인증서 생성

### etcd 서버(ETCD Server) 인증서

고가용성(HA) 구성에서 특히 중요한 etcd 서버의 인증서도 클라이언트 인증서와 같은 방식으로 생성합니다. etcd 서버는 클러스터 멤버 간 보안 통신을 위해 피어 인증서(Peer Certificate)가 추가로 필요할 수 있습니다.

etcd 서버의 키와 인증서를 만든 뒤 etcd 설정 파일에서 참조합니다.

```bash
cat etcd.yaml
```

`etcd.yaml`은 다음과 같습니다.

```yaml
etcd: --advertise-client-urls=https://127.0.0.1:2379
  --key-file=/path-to-certs/etcdserver.key
  --cert-file=/path-to-certs/etcdserver.crt
  --client-cert-auth=true
  --data-dir=/var/lib/etcd
  --initial-advertise-peer-urls=https://127.0.0.1:2380
  --initial-cluster=master=https://127.0.0.1:2380
  --listen-client-urls=https://127.0.0.1:2379
  --listen-peer-urls=https://127.0.0.1:2380
  --name=master
  --peer-cert-file=/path-to-certs/etcdpeer1.crt
  --peer-client-cert-auth=true
  --peer-key-file=/path/to/etcd/peer.key
  --peer-trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
  --snapshot-count=10000
  --trusted-ca-file=/etc/kubernetes/pki/etcd/ca.crt
```

CA 루트 인증서(`--trusted-ca-file`)는 유효한 클라이언트만 etcd 서버에 연결할 수 있도록 검증하는 데 꼭 필요합니다.

### Kube API 서버(Kube API Server) 인증서

kube-apiserver는 Kubernetes 컨트롤 플레인(Control Plane)의 중심 구성 요소입니다. 여러 DNS 이름과 IP 주소로 접근되므로, 인증서에 모든 대체 이름(Alternate Name)이 포함되어야 합니다.

1. kube-apiserver용 키와 CSR을 생성합니다. SAN을 넣으려면 2번의 설정 파일을 `-config`로 지정해야 합니다.

   ```bash
   openssl genrsa -out apiserver.key 2048
   openssl req -new -key apiserver.key -subj "/CN=kube-apiserver" -out apiserver.csr -config openssl.cnf
   ```

2. 주체 대체 이름(SAN, Subject Alternative Name)을 정의하는 OpenSSL 설정 파일(예: `openssl.cnf`)을 만듭니다.

   ```ini
   [req]
   req_extensions = v3_req
   distinguished_name = req_distinguished_name

   [req_distinguished_name]

   [ v3_req ]
   basicConstraints = CA:FALSE
   keyUsage = nonRepudiation, digitalSignature, keyEncipherment
   subjectAltName = @alt_names

   [alt_names]
   DNS.1 = kubernetes
   DNS.2 = kubernetes.default
   DNS.3 = kubernetes.default.svc
   DNS.4 = kubernetes.default.svc.cluster.local
   IP.1 = 10.96.0.1
   IP.2 = 172.17.0.87
   ```

3. CA 인증서와 키로 서명합니다. 서명할 때도 `-extfile`, `-extensions`로 SAN 설정을 지정해야 인증서에 SAN이 들어갑니다.

   ```bash
   openssl x509 -req -in apiserver.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
     -out apiserver.crt -extensions v3_req -extfile openssl.cnf -days 1000
   ```

kube-apiserver 설정은 통신 보호를 위해 이 인증서들을 참조합니다.

```bash
ExecStart=/usr/local/bin/kube-apiserver \
  --advertise-address=${INTERNAL_IP} \
  --allow-privileged=true \
  --apiserver-count=3 \
  --authorization-mode=Node,RBAC \
  --bind-address=0.0.0.0 \
  --enable-swagger-ui=true \
  --etcd-cafile=/var/lib/kubernetes/ca.pem \
  --etcd-certfile=/var/lib/kubernetes/apiserver-etcd-client.crt \
  --etcd-keyfile=/var/lib/kubernetes/apiserver-etcd-client.key \
  --etcd-servers=https://127.0.0.1:2379 \
  --event-ttl=1h \
  --kubelet-certificate-authority=/var/lib/kubernetes/ca.pem \
  --kubelet-client-certificate=/var/lib/kubernetes/apiserver-kubelet-client.crt \
  --kubelet-client-key=/var/lib/kubernetes/apiserver-kubelet-client.key \
  --kubelet-https=true \
  --runtime-config=api/all \
  --service-account-key-file=/var/lib/kubernetes/service-account.pem \
  --service-cluster-ip-range=10.32.0.0/24 \
  --service-node-port-range=30000-32767 \
  --client-ca-file=/var/lib/kubernetes/ca.pem \
  --tls-cert-file=/var/lib/kubernetes/apiserver.crt \
  --tls-private-key-file=/var/lib/kubernetes/apiserver.key \
  --v=2
```

| 옵션                                                                                      | 용도                                            |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------- |
| `--client-ca-file`                                                                        | 클라이언트 인증서를 검증할 CA                   |
| `--tls-cert-file`, `--tls-private-key-file`                                               | API 서버 자신의 서버 인증서와 키                |
| `--etcd-cafile`, `--etcd-certfile`, `--etcd-keyfile`                                      | etcd에 접속할 때 쓰는 CA와 클라이언트 인증서    |
| `--kubelet-certificate-authority`, `--kubelet-client-certificate`, `--kubelet-client-key` | kubelet에 접속할 때 쓰는 CA와 클라이언트 인증서 |

### Kubelet 서버 및 클라이언트 인증서

모든 Kubernetes 노드에서는 kubelet이 실행되며, kubelet은 노드 작업을 관리하는 HTTPS API 서버 역할을 합니다. 노드마다 자체 키와 인증서 페어가 있어야 하며, 보통 노드 이름을 따서 짓습니다(예: node-01, node-02, node-03).

노드별 인증서는 kubelet 설정 파일에서 참조합니다.

```yaml
kind: KubeletConfiguration
apiVersion: kubelet.config.k8s.io/v1beta1
authentication:
  x509:
    clientCAFile: "/var/lib/kubernetes/ca.pem"
authorization:
  mode: Webhook
clusterDomain: "cluster.local"
tlsCertFile: "/var/lib/kubelet/kubelet-node01.crt"
tlsPrivateKeyFile: "/var/lib/kubelet/kubelet-node01.key"
```

kubelet은 kube-apiserver에 인증하기 위한 클라이언트 인증서도 사용합니다. 이 인증서의 이름은 `system:node:` 접두사 뒤에 노드 이름을 붙이는 규칙(예: `system:node:node01`)을 따르고, 그룹은 `system:nodes`로 지정합니다. 그래야 API 서버가 올바른 권한을 부여할 수 있습니다.

![노드 01, 02, 03의 Kubernetes 노드 인증서와 보안 통신을 위한 kubelet 클라이언트 인증서 및 키의 관계를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871420/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes-Certificate-Creation/frame_630.jpg)

## 요약

이 글에서 다룬 핵심 단계는 다음과 같습니다.

1. **CA 인증서 생성:**\
   다른 모든 인증서에 서명할 자체 서명 CA를 만듭니다.

2. **클라이언트 인증서 생성:**\
   관리자 사용자와 컨트롤 플레인 구성 요소(Kube 스케줄러, 컨트롤러 매니저, Kube 프록시 등)의 인증서를 생성해 안전하게 인증합니다.

3. **Kube API 서버 보호:**\
   여러 DNS 이름과 IP 주소를 포함한 kube-apiserver 인증서를 만들어 신뢰를 보장합니다.

4. **서버 인증서 생성:**\
   etcd 서버 인증서와 노드별 kubelet 인증서를 만들어 구성 요소 간 보안 통신을 가능하게 합니다.

이 인증서들은 모두 공유된 CA 인증서를 통해 각 구성 요소의 신원을 검증하므로, Kubernetes 클러스터 내부 통신 보안에 핵심적인 역할을 합니다.

![Kube 스케줄러의 키, 인증서 서명 요청, 인증서를 통해 인증서 생성 및 서명 과정을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871604/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes-Certificate-Creation/frame_230.jpg)

![admin, scheduler, controller-manager, kube-proxy, etcd 서버, kube-api 서버, kubelet 서버 등 Kubernetes 구성 요소의 클라이언트 인증서와 서버 인증서를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871606/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes-Certificate-Creation/frame_300.jpg)

![인증서와 키를 포함한 etcd 서버 및 피어 구성과 "ETCD-SERVER" 인증서를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871607/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes-Certificate-Creation/frame_350.jpg)

![IP 주소와 도메인 이름 등의 정보가 담긴 Kube API 서버 인증서와 인증서 및 키 아이콘](https://kodekloud.com/kk-media/image/upload/v1752871610/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-TLS-in-Kubernetes-Certificate-Creation/frame_420.jpg)

다음 글에서는 인증서 정보를 조회하는 방법과 kubeadm이 인증서 설정을 자동화하는 방식을 살펴봅니다.

---

# 인증서 상세 정보 조회 (View Certificate Details)

> Kubernetes 컨트롤 플레인(Control Plane)의 TLS 인증서를 찾고, 조회하고, 검증하는 방법을 다룹니다. SAN과 만료일을 확인하고, 인증서 관련 장애를 해결하는 방법도 함께 살펴봅니다.

이번 강의에서는 Kubernetes 컨트롤 플레인 구성 요소가 사용하는 TLS 인증서를 찾고, 조회하고, 검증하는 방법을 배웁니다. 이를 통해 클러스터 전체의 인증서 상태 점검(Certificate Health Check)을 수행할 수 있습니다.

시나리오: 새로 합류한 관리자로서 기존 클러스터의 인증서를 감사하라는 요청을 받았습니다. 첫 번째 진단 단계는 클러스터가 어떻게 구축되었는지 파악하는 것입니다. 구축 방식에 따라 인증서 저장 위치와 구성 요소 실행 방식이 달라지기 때문입니다.

- 컨트롤 플레인이 네이티브 systemd 서비스로 실행된다면(처음부터 직접 설치한 경우), 인증서 파일 경로와 TLS 플래그는 유닛 파일이나 실행 중인 프로세스에서 확인할 수 있습니다.
- kubeadm으로 구축한 클러스터라면 컨트롤 플레인 구성 요소가 Static Pod로 실행됩니다. 매니페스트는 `/etc/kubernetes/manifests`에, 인증서는 보통 `/etc/kubernetes/pki`에 있습니다.

> **참고:** kubeadm은 기본적으로 Static Pod 매니페스트를 `/etc/kubernetes/manifests`에, 인증서를 `/etc/kubernetes/pki`에 둡니다.

인증서 상태를 점검할 때는 간단한 스프레드시트(경로, CN, SAN, 조직, 발급자, 만료일)를 만들어 모든 노드의 점검 결과를 기록하세요.

## 인증서를 점검하는 이유

- 각 구성 요소가 신원 확인에 맞는 주체 공통 이름(Subject CN, Common Name)을 제시하는지 확인합니다.
- 필요한 주체 대체 이름(SAN, Subject Alternative Name)인 DNS와 IP가 모두 들어 있는지 확인합니다.
- 발급자(Issuer)가 예상한 CA와 일치하는지 확인합니다.
- 만료되었거나 곧 만료될 인증서를 찾아 교체 계획을 세우고 장애를 예방합니다.

## 컨트롤 플레인 구성 요소가 사용하는 인증서 파일 찾기

### 1. systemd로 관리되는 컨트롤 플레인

컨트롤 플레인이 systemd로 관리된다면 유닛 파일(보통 `/etc/systemd/system` 또는 `/lib/systemd/system`)에서 인증서/키 파일을 가리키는 플래그를 찾습니다. 다음은 kube-apiserver 유닛 파일 예시입니다.

```bash
$ cat /etc/systemd/system/kube-apiserver.service
[Service]
ExecStart=/usr/local/bin/kube-apiserver \
  --advertise-address=172.17.0.32 \
  --allow-privileged=true \
  --apiserver-count=3 \
  --authorization-mode=Node,RBAC \
  --bind-address=0.0.0.0 \
  --client-ca-file=/var/lib/kubernetes/ca.pem \
  --enable-swagger-ui=true \
  --etcd-cafile=/var/lib/kubernetes/ca.pem \
  --etcd-certfile=/var/lib/kubernetes/kubernetes.pem \
  --etcd-keyfile=/var/lib/kubernetes/kubernetes-key.pem \
  --event-ttl=1h \
  --kubelet-certificate-authority=/var/lib/kubernetes/ca.pem \
  --kubelet-client-key=/var/lib/kubernetes/kubernetes-key.pem \
  --kubelet-https=true \
  --service-node-port-range=30000-32767 \
  --tls-cert-file=/var/lib/kubernetes/kubernetes.pem \
  --tls-private-key-file=/var/lib/kubernetes/kubernetes-key.pem \
  --v=2
```

### 2. kubeadm / Static Pod 컨트롤 플레인

`/etc/kubernetes/manifests`의 kube-apiserver Static Pod 매니페스트를 보면, 컨트롤 플레인 컨테이너가 사용하는 인증서의 정확한 경로와 파일 이름을 확인할 수 있습니다.

```bash
$ cat /etc/kubernetes/manifests/kube-apiserver.yaml
spec:
  containers:
  - command:
    - kube-apiserver
    - --authorization-mode=Node,RBAC
    - --advertise-address=172.17.0.32
    - --allow-privileged=true
    - --client-ca-file=/etc/kubernetes/pki/ca.crt
    - --disable-admission-plugins=PersistentVolumeLabel
    - --enable-admission-plugins=NodeRestriction
    - --enable-bootstrap-token-auth=true
    - --etcd-cafile=/etc/kubernetes/pki/etcd/ca.crt
    - --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
    - --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
    - --etcd-servers=https://127.0.0.1:2379
    - --insecure-port=0
    - --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt
    - --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key
    - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
    - --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt
    - --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key
    - --requestheader-allowed-names=front-proxy-client
    - --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt
    - --requestheader-extra-headers-prefix=X-Remote-Extra-
    - --requestheader-group-headers=X-Remote-Group
    - --requestheader-username-headers=X-Remote-User
    - --secure-port=6443
    - --service-account-key-file=/etc/kubernetes/pki/sa.pub
    - --service-cluster-ip-range=10.96.0.0/12
    - --tls-cert-file=/etc/kubernetes/pki/apiserver.crt
    - --tls-private-key-file=/etc/kubernetes/pki/apiserver.key
```

인증서 파일 목록을 확보했다면, 각 인증서를 열어 메타데이터(주체 CN, SAN, 발급자, 유효 기간 등)를 확인합니다.

## 인증서 디코딩 및 조회

openssl로 PEM 인증서를 읽어 각 필드를 확인합니다.

```bash
$ openssl x509 -in /etc/kubernetes/pki/apiserver.crt -text -noout
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number: 3147495682089747350 (0x2bae26a58f090396)
    Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN=kubernetes
        Validity
            Not Before: Feb 11 05:39:19 2019 GMT
            Not After : Feb 11 05:39:20 2020 GMT
        Subject: CN=kube-apiserver
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
            Public-Key: (2048 bit)
            Modulus:
                00:d9:69:38:80:68:3b:b7:2e:9e:25:00:e8:fd:01:
            Exponent: 65537 (0x10001)
    X509v3 extensions:
        X509v3 Key Usage: critical
            Digital Signature, Key Encipherment
        X509v3 Extended Key Usage:
            TLS Web Server Authentication
        X509v3 Subject Alternative Name:
            DNS:master, DNS:kubernetes, DNS:kubernetes.default,
            DNS:kubernetes.default.svc, DNS:kubernetes.default.svc.cluster.local, IP
            Address:10.96.0.1, IP Address:172.17.0.27
```

### 인증서마다 확인할 항목

- 주체 CN이 구성 요소와 일치하는지 (예: `CN=kube-apiserver`)
- 필요한 DNS, IP SAN이 들어 있는지
- 발급자가 예상한 CA인지 (kubeadm은 보통 `CN=kubernetes`인 CA를 사용)
- 유효 기간이 현재 유효한지 (`Not After` 날짜로 만료일 확인)

아래 첫 번째 그림의 표를 스프레드시트 양식으로 참고하세요. 인증서 경로, CN, SAN, 조직, 발급자, 만료일을 포함합니다.

![인증서 경로, CN 이름, ALT 이름(DNS/IP SAN), 조직, 발급자, 만료일 열로 구성된 Kubernetes 인증서 파일 표. /etc/kubernetes/pki/apiserver.crt, ca.crt, kubelet-client, etcd 클라이언트 인증서 등의 SAN과 만료 시각이 나열되어 있음](https://mintcdn.com/kodekloud-c4ac6d9a/1UnYm26nZTOghZP0/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/View-Certificate-Details/kubeadm-kubernetes-certs-table-paths-expiry.jpg?fit=max&auto=format&n=1UnYm26nZTOghZP0&q=85&s=e301b5beccd8413090ad8f9305a3af43)

권장 인증서 CN, 기본 경로, 구성 요소별 요구 사항은 [Kubernetes 공식 문서](https://kubernetes.io/docs/concepts/cluster-administration/certificates/)를 참고하세요. 기본 CN과 상위 CA 관계를 정리한 표가 있습니다.

![Kubernetes 구성 요소별 기본 CN, 상위 CA, 권장 키/인증서 경로, 명령어, 인증서/키 인자를 정리한 두 개의 표가 있는 "Kubernetes Documentation Page" 슬라이드](https://mintcdn.com/kodekloud-c4ac6d9a/1UnYm26nZTOghZP0/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/View-Certificate-Details/kubernetes-documentation-cert-paths.jpg?fit=max&auto=format&n=1UnYm26nZTOghZP0&q=85&s=97b66972eac2bb793f0c1f8557b85b92)

## 인증서 문제 발생 시 로그 확인

### systemd로 실행되는 경우

구성 요소가 systemd로 실행된다면 시스템 저널부터 확인해 TLS 핸드셰이크(Handshake) 오류와 인증서 오류를 찾습니다.

```bash
$ journalctl -u etcd.service -l
```

TLS 설정과 핸드셰이크 실패를 보여주는 etcd 로그 예시입니다.

```text
2019-02-13 02:53:28.144631 I | etcdmain: etcd Version: 3.2.18
2019-02-13 02:53:28.185588 I | embed: ClientTLS: cert = /etc/kubernetes/pki/etcd/server.crt, key = /etc/kubernetes/pki/etcd/server.key, ca = , trusted-ca = /etc/kubernetes/pki/etcd/old-ca.crt, client-cert-auth = true
2019-02-13 02:53:30.080130 I | etcdserver: published {Name:master ClientURLs:[https://127.0.0.1:2379]} to cluster
WARNING: 2019/02/13 02:53:30 Failed to dial 127.0.0.1:2379: connection error: desc = "transport: authentication handshake failed: remote error: tls: bad certificate"; please retry.
```

> 위 로그에서는 `trusted-ca`가 `old-ca.crt`를 가리키고 있어 `tls: bad certificate` 오류가 발생합니다.

### Static Pod로 실행되는 경우 (kubeadm)

컨트롤 플레인 구성 요소가 Static Pod로 실행된다면 kubectl로 Pod 로그를 확인합니다. `<etcd-pod>`를 실제 Pod 이름으로 바꾸고, 필요하면 `-n kube-system`을 붙입니다.

```bash
$ kubectl logs <etcd-pod> -n kube-system
```

위 systemd 예시와 비슷한 TLS/핸드셰이크 오류가 보일 수 있습니다.

### 컨트롤 플레인이 다운된 경우

컨트롤 플레인이 다운되어 kubectl이 API 서버에 접근할 수 없다면, 컨테이너 런타임 로그를 직접 확인합니다.

CRI 기반 런타임(containerd/CRI-O)은 crictl을 사용합니다.

```bash
$ crictl ps -a
$ crictl logs <container-id>
```

Docker 런타임은 다음을 사용합니다.

```bash
$ docker ps -a
$ docker logs <container-id>
```

## 점검 결과에 따른 조치

- **SAN 누락:** 올바른 DNS/IP SAN을 포함해 인증서를 재발급합니다.
- **인증서 만료:** 인증서를 교체(Rotate)하거나 재발급합니다. kubeadm은 인증서 관리 기능을 제공합니다(kubeadm certs 문서 참고).
- **예상과 다른 발급자:** 인증서가 수동으로 교체되었거나 알 수 없는 CA가 발급했는지 조사합니다.

## 빠른 점검 체크리스트

| 점검 항목                                | 명령어 / 방법                                          | 기대 결과                                                                            |
| ---------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| kube-apiserver 인증서 플래그 위치 확인   | systemd 유닛 파일 또는 Static Pod 매니페스트 확인      | 플래그가 `/etc/kubernetes` 또는 `/var/lib/kubernetes` 아래의 인증서/키 경로를 가리킴 |
| 인증서 메타데이터 조회                   | `openssl x509 -in /path/to/cert -text -noout`          | CN, SAN, 발급자, Not After가 존재하고 올바름                                         |
| 인증서 만료일 확인                       | `openssl x509 -in /path/to/cert -noout -dates`         | Not After가 미래 날짜여야 함                                                         |
| 구성 요소 TLS 오류 검색                  | `journalctl -u <service> -l` 또는 `kubectl logs <pod>` | TLS 핸드셰이크 오류나 bad certificate 메시지가 있으면 문제 있음                      |
| 컨트롤 플레인 다운 시 컨테이너 로그 확인 | `crictl logs` / `docker logs`                          | 컨트롤 플레인이 인증서를 제시하거나 검증하지 못하는 원인 파악                        |

> **팁:** kubeadm 클러스터라면 `kubeadm certs check-expiration`으로 kubeadm이 관리하는 모든 인증서의 만료일을 한 번에 확인할 수 있습니다.

## 마무리

- 점검 결과는 앞서 설명한 스프레드시트에 모아, 노드별 인증서 경로, CN, SAN, 발급자, 만료일을 추적합니다.
- 실수로 인한 장애를 막으려면 프로덕션 클러스터에 적용하기 전에 실습 환경에서 먼저 테스트하세요.

## 참고 자료

- [Kubernetes 인증서 개념](https://kubernetes.io/docs/concepts/cluster-administration/certificates/)
- [kubeadm 인증서 관리](https://kubernetes.io/docs/reference/setup-tools/kubeadm/kubeadm-certs/)

---

# 인증서 API (Certificates API)

> Kubernetes 인증서 API(Certificates API)로 인증서를 관리하는 방법을 다룹니다. 인증서 서명 요청(Certificate Signing Request) 처리 자동화와 클러스터 보안을 위한 인증서 교체(Certificate Rotation)를 함께 살펴봅니다.

이번 강의에서는 인증서를 관리하는 방법과 Kubernetes 인증서 API(Certificates API)를 살펴봅니다. Kubernetes가 인증서 서명과 교체를 어떻게 자동화하는지, 그리고 이것이 클러스터 보안과 어떻게 연결되는지 알아봅니다.

Kubernetes 클러스터를 구축할 때 관리자는 먼저 인증 기관(CA, Certificate Authority) 서버를 구성해 여러 구성 요소의 인증서를 생성합니다. 이 인증서들을 각 서비스에 할당하면 클러스터가 안전하게 동작합니다. 클러스터 관리자인 여러분은 이미 자신의 인증서와 키 쌍을 가지고 있습니다. 그런데 새로운 관리자가 팀에 합류하면, 그 사람도 클러스터에 접근하기 위한 자신만의 인증서와 키가 필요합니다. 절차는 다음과 같습니다. 새 사용자가 개인키(Private Key)를 생성하고, 인증서 서명 요청(CSR, Certificate Signing Request)을 만들어 여러분에게 보냅니다. 여러분은 CA 서버를 이용해 사용자의 인증서를 생성합니다. CA 서버는 자신의 개인키와 루트 인증서(Root Certificate)로 CSR에 서명합니다. 인증서에는 유효 기간이 있어 주기적으로 갱신해야 할 수 있는데, 이를 인증서 교체(Certificate Rotation)라고 합니다.

CA 서버는 매우 중요합니다. CA 서버는 클러스터 전체의 인증서에 서명할 수 있는 키 파일과 인증서 파일로 이루어져 있기 때문입니다. 이 파일들에 무단으로 접근할 수 있다면 누구든 Kubernetes 환경에서 권한을 부여할 수 있게 됩니다. 이 파일들은 반드시 안전하게 보관하고 적절히 관리하세요.

kubeadm으로 구축한 클러스터처럼 많은 Kubernetes 환경에서는 이 CA 파일들이 마스터 노드(Master Node)에 저장됩니다.

## 인증서 API로 인증서 관리 자동화

예전에는 서명 요청을 수동으로 처리했습니다. 하지만 팀과 클러스터의 규모가 커질수록 자동화가 필수가 됩니다. Kubernetes는 인증서 서명 요청(CSR) 처리와 인증서 교체를 자동화하기 위해 내장 인증서 API(Certificates API)를 제공합니다.

이제 관리자는 마스터 노드에 로그인해 인증서에 직접 서명하는 대신, CertificateSigningRequest라는 Kubernetes 오브젝트를 생성해 CSR을 API에 바로 제출할 수 있습니다. 이 오브젝트는 클러스터 관리자가 조회할 수 있으므로, 간단한 kubectl 명령으로 CSR을 검토·승인·관리할 수 있습니다.

다음 다이어그램은 자동화된 절차를 보여줍니다.

![인증서 API를 이용해 인증서 서명 요청을 생성, 검토, 승인하는 절차를 아이콘과 단계 라벨로 나타낸 그림](https://kodekloud.com/kk-media/image/upload/v1752871345/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Certificates-API/frame_200.jpg)

## 단계별 절차

1. **개인키와 CSR 생성**

   Jane 같은 사용자가 먼저 개인키를 만들고, 자신의 정보로 CSR을 생성합니다. 다음 명령을 실행합니다.

   ```bash
   openssl genrsa -out jane.key 2048
   openssl req -new -key jane.key -subj "/CN=jane" -out jane.csr
   ```

   생성된 CSR(jane.csr)은 다음과 비슷한 형태입니다.

   ```text
   -----BEGIN CERTIFICATE REQUEST-----
   MIICWDCCCAAwE...dhk
   -----END CERTIFICATE REQUEST-----
   ```

2. **관리자에게 CSR 제출**

   사용자가 생성한 CSR을 관리자에게 보냅니다. 관리자는 매니페스트 파일로 Kubernetes CSR 오브젝트를 생성합니다. spec 섹션에 사용자가 속할 그룹(groups)과 인증서의 용도(usages)를 지정합니다. CSR은 반드시 Base64로 인코딩한 뒤 request 필드에 넣어야 합니다. 매니페스트 예시는 다음과 같습니다.

   ```yaml
   apiVersion: certificates.k8s.io/v1beta1
   kind: CertificateSigningRequest
   metadata:
     name: jane
   spec:
     groups:
       - system:authenticated
     usages:
       - digital signature
       - key encipherment
       - server auth
     request: <base64-encoded-CSR>
   ```

   `<base64-encoded-CSR>`을 실제로 Base64 인코딩한 CSR 출력값으로 바꿉니다. 이 매니페스트를 적용하면 대기 중인 모든 CSR을 검토할 수 있습니다.

   > **참고 (v1 API):** `certificates.k8s.io/v1beta1`은 Kubernetes 1.22에서 제거되었습니다. 현재 버전(시험 환경 포함)에서는 `certificates.k8s.io/v1`을 사용하며, 다음 차이가 있습니다.
   >
   > - 서명자 이름(`spec.signerName`)이 필수입니다. 사용자 클라이언트 인증서는 `kubernetes.io/kube-apiserver-client`를 사용합니다.
   > - 사용자 인증용이므로 `usages`에는 `client auth`를 넣습니다. (`kube-apiserver-client` 서명자는 `server auth`를 허용하지 않습니다.)
   > - `spec.expirationSeconds`로 인증서 유효 기간을 지정할 수 있습니다. (선택 사항)
   > - CSR은 줄바꿈 없이 Base64로 인코딩합니다: `cat jane.csr | base64 | tr -d "\n"`
   >
   > ```yaml
   > apiVersion: certificates.k8s.io/v1
   > kind: CertificateSigningRequest
   > metadata:
   >   name: jane
   > spec:
   >   request: <base64-encoded-CSR>
   >   signerName: kubernetes.io/kube-apiserver-client
   >   expirationSeconds: 86400 # 1일
   >   usages:
   >     - client auth
   > ```
   >
   > 승인 후 인증서 추출: `kubectl get csr jane -o jsonpath='{.status.certificate}' | base64 -d > jane.crt`

3. **대기 중인 CSR 검토**

   대기 중인 인증서 서명 요청을 확인하려면 다음 명령을 사용합니다.

   ```bash
   kubectl get csr
   ```

   출력은 다음과 같습니다.

   ```bash
   NAME   AGE   REQUESTOR           CONDITION
   jane   10m   admin@example.com   Pending
   ```

4. **CSR 승인**

   충분히 검토한 뒤 다음 명령으로 요청을 승인합니다.

   ```bash
   kubectl certificate approve jane
   ```

   그러면 Kubernetes가 CA 키 쌍으로 인증서에 서명합니다.

5. **서명된 인증서 가져오기**

   서명된 인증서를 YAML 형식으로 확인하려면 다음 명령을 실행합니다.

   ```bash
   kubectl get csr jane -o yaml
   ```

   서명된 인증서는 YAML 출력에 Base64로 인코딩된 형태로 들어 있습니다. Base64 유틸리티로 디코딩한 뒤, 디코딩한 인증서를 최종 사용자에게 전달합니다.

   다음은 status 필드에 서명된 인증서가 들어 있는 CSR 오브젝트 예시입니다.

   ```yaml
   apiVersion: certificates.k8s.io/v1beta1
   kind: CertificateSigningRequest
   metadata:
     creationTimestamp: 2019-02-13T16:36:43Z
     name: new-user
   spec:
     groups:
       - system:masters
       - system:authenticated
     usages:
       - digital signature
       - key encipherment
       - server auth
     username: kubernetes-admin
   status:
     certificate: |
       L$0tS1CRUdJTiBDRVJUSUZJQ09FURS0tL0tCk1SURDakNDQWL
       Z0F3SUJBZ0lVRmwyQ2wxyXYoawl5M3JNVisreFRQUW0uJ3dnd0R
       Wplb1JaHZjTkFRRUkQlfBd0ZURVRNQkVHQTlRVU4FUtHMlZpw
       lKdVpMjkE9UQX1NVE14TmpNeU1QmFGd1dnY0ZFEl2ajNuSyX
       2dFsD1IRmS5u041c0tS0Z0vXUwzTFM5VZ96hlZ0dWCmIEZ2F
       OMWVRMFBXThJ9N0FvNjVwJclWk1weEVHTkVRU5tdulB1NiwH
       S1h6a61d9DwMEd1MGUQYFKWK1WkVmjbVRfcY3dd2xi0C1i9Dk
       L0tLS0tL1FkTQgOVSVELG5UNVE8=
     conditions:
       - lastUpdateTime: 2019-02-13T16:37:21Z
         message: This CSR was approved by kubectl certificate approve.
         reason: KubectlApprove
         type: Approved
   ```

## Kubernetes 컨트롤 플레인의 인증서 관리

kube-apiserver, 스케줄러(Scheduler), 컨트롤러 매니저(Controller Manager) 같은 Kubernetes 컨트롤 플레인(Control Plane) 구성 요소는 서로 협력해 클러스터를 운영합니다. CSR 승인과 서명 같은 인증서 관련 작업은 컨트롤러 매니저가 전용 컨트롤러를 통해 수행합니다.

다음 다이어그램은 Kubernetes 아키텍처의 일부인 컨트롤러 매니저를 보여줍니다.

![컨테이너 모양의 구조 안에 Kube API 서버, 스케줄러, 컨트롤러 매니저가 있는 Kubernetes 아키텍처 구성 요소 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871346/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Certificates-API/frame_330.jpg)

다음 다이어그램은 컨트롤러 매니저의 인증서 관련 작업을 자세히 보여줍니다.

![CSR-APPROVING과 CSR-SIGNING 두 버튼이 있는 "Controller Manager" 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871347/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Certificates-API/frame_340.jpg)

컨트롤러 매니저에는 CA의 루트 인증서와 개인키가 필요하며, 이는 설정에 지정되어 있습니다. 다음은 설정 파일의 일부입니다.

```yaml
spec:
  containers:
    - command:
        - kube-controller-manager
        - --address=127.0.0.1
        - --cluster-signing-cert-file=/etc/kubernetes/pki/ca.crt
        - --cluster-signing-key-file=/etc/kubernetes/pki/ca.key
        - --controllers=*,bootstrapsigner,tokencleaner
        - --kubeconfig=/etc/kubernetes/controller-manager.conf
        - --leader-elect=true
        - --root-ca-file=/etc/kubernetes/pki/ca.crt
        - --service-account-private-key-file=/etc/kubernetes/pki/sa.key
        - --use-service-account-credentials=true
```

이 설정 덕분에 컨트롤러 매니저가 인증서에 안전하게 서명하고 인증서 수명 주기(Lifecycle)를 관리할 수 있습니다.

---

# KubeConfig

> Kubernetes의 KubeConfig 파일이 무엇인지, 그리고 Kubernetes API 서버(API Server)와 안전하게 통신하는 데 어떻게 쓰이는지 설명합니다.

이번 글에서는 Kubernetes에서 KubeConfig 파일이 어떻게 동작하는지, 그리고 Kubernetes API 서버와의 안전한 통신을 어떻게 간편하게 만들어 주는지 살펴봅니다.

앞에서 사용자 인증서를 생성하는 방법과, 클라이언트가 인증서 파일과 키 파일로 Kubernetes REST API에 Pod 목록을 조회하는 방법을 다뤘습니다. 이 예시에서 클러스터 이름은 "my-kube-playground"입니다. curl로 API 서버에 요청하려면 클라이언트 키, 클라이언트 인증서, CA 인증서를 옵션으로 넣어야 합니다.

```bash
curl https://my-kube-playground:6443/api/v1/pods \
  --key admin.key \
  --cert admin.crt \
  --cacert ca.crt
```

API 서버는 이 자격 증명(Credential)을 검증한 뒤 다음과 같은 응답을 돌려줍니다.

```json
{
  "kind": "PodList",
  "apiVersion": "v1",
  "metadata": {
    "selfLink": "/api/v1/pods"
  },
  "items": []
}
```

kubectl 명령줄 도구를 쓸 때도 인증서와 키 정보를 옵션으로 넘길 수 있습니다.

```bash
kubectl get pods \
  --server my-kube-playground:6443 \
  --client-key admin.key \
  --client-certificate admin.crt \
  --certificate-authority ca.crt
```

출력은 다음과 같습니다.

```text
No resources found.
```

하지만 이 옵션을 매번 입력하는 것은 번거롭습니다. 대신 이 정보를 kubeconfig 파일이라는 설정 파일로 모아 둘 수 있습니다. 파일을 기본 위치(`$HOME/.kube/config`)에 두거나, `--kubeconfig` 옵션으로 다른 파일을 지정합니다. 예를 들어 kubeconfig 파일에는 다음 정보가 들어갑니다.

```text
--server my-kube-playground:6443
--client-key admin.key
--client-certificate admin.crt
--certificate-authority ca.crt

kubectl get pods
No resources found.
```

kubeconfig 파일을 `$HOME/.kube/config`에 저장하면 kubectl이 자동으로 읽어 들이므로, 명령마다 인증서 파일 경로를 지정할 필요가 없습니다.

kubeconfig 파일은 정해진 형식을 따르며 세 가지 주요 섹션으로 구성됩니다.

- **클러스터(Clusters):** 접근해야 하는 Kubernetes 클러스터입니다. (예: development, testing, production)
- **사용자(Users):** 클러스터와 상호작용하는 자격 증명입니다. (예: admin, dev-user, prod-user)
- **컨텍스트(Contexts):** 클러스터와 사용자를 묶어 어떤 사용자가 어떤 클러스터에 접근하는지 지정합니다. 예를 들어 "admin@production" 컨텍스트는 admin 계정이 production 클러스터에 접근한다는 뜻입니다.

다음 다이어그램은 KubeConfig 파일의 구조를 보여줍니다.

![클러스터, 컨텍스트, 사용자로 이루어진 KubeConfig 파일 구조와 Development, Admin@Production, Dev User 같은 예시](https://kodekloud.com/kk-media/image/upload/v1752871366/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-KubeConfig/frame_160.jpg)

실제 YAML 형식의 kubeconfig 파일을 살펴보겠습니다. apiVersion은 v1, kind는 Config입니다. 클러스터, 컨텍스트, 사용자는 각각 배열 요소로 지정하므로 한 파일에 여러 설정을 저장할 수 있습니다.

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: my-kube-playground # (값 생략…)
  - name: development
  - name: production
  - name: google
contexts:
  - name: my-kube-admin@my-kube-playground
  - name: dev-user@google
  - name: prod-user@production
users:
  - name: my-kube-admin
  - name: admin
  - name: dev-user
  - name: prod-user
```

이 파일을 구성한 뒤에는 Kubernetes 오브젝트를 따로 만들 필요가 없습니다. kubectl이 파일을 읽어 정의된 설정을 자동으로 사용합니다. 기본 컨텍스트를 지정하려면 `current-context` 필드를 수정합니다. 예를 들어 "dev-user@google" 컨텍스트를 기본으로 쓰려면 다음 줄을 추가합니다.

```yaml
current-context: dev-user@google
```

현재 설정은 다음 명령으로 확인합니다.

```bash
kubectl config view
```

이 명령은 클러스터, 컨텍스트, 사용자와 현재 컨텍스트를 출력합니다. kubeconfig 파일이 기본 위치에 있으면 kubectl이 자동으로 사용합니다. 다른 설정 파일을 쓰려면 다음과 같이 지정합니다.

```bash
kubectl config view --kubeconfig=my-custom-config
```

다음은 사용자 지정 kubeconfig 파일의 출력 예시입니다.

```yaml
apiVersion: v1
kind: Config
current-context: my-kube-admin@my-kube-playground
clusters:
  - name: my-kube-playground
  - name: development
  - name: production
contexts:
  - name: my-kube-admin@my-kube-playground
  - name: prod-user@production
users:
  - name: my-kube-admin
  - name: prod-user
```

현재 컨텍스트를 바꾸려면 다음 명령을 실행합니다. 예를 들어 "my-kube-admin@my-kube-playground"에서 "prod-user@production"으로 전환하려면 다음과 같이 합니다.

```bash
kubectl config use-context prod-user@production
```

명령을 실행하면 kubeconfig 파일의 `current-context`가 바뀝니다.

```yaml
apiVersion: v1
kind: Config
current-context: prod-user@production
clusters:
  - name: my-kube-playground
  - name: development
  - name: production
contexts:
  - name: my-kube-admin@my-kube-playground
  - name: prod-user@production
users:
  - name: my-kube-admin
  - name: prod-user
```

kubeconfig 파일의 또 다른 유용한 기능은 컨텍스트에 기본 네임스페이스(Namespace)를 지정하는 것입니다. 클러스터 하나에 여러 네임스페이스가 있을 수 있는데, 기본 네임스페이스를 지정해 두면 명령마다 `--namespace` 플래그를 붙이지 않아도 됩니다.

네임스페이스를 지정하지 않은 설정은 다음과 같습니다.

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: production
    cluster:
      certificate-authority: ca.crt
      server: https://172.17.0.51:6443
contexts:
  - name: admin@production
    context:
      cluster: production
      user: admin
users:
  - name: admin
    user:
      client-certificate: admin.crt
      client-key: admin.key
```

컨텍스트에 `namespace` 필드를 추가하면 kubectl이 자동으로 지정한 네임스페이스(이 예시에서는 "finance")를 사용합니다.

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: production
    cluster:
      certificate-authority: ca.crt
      server: https://172.17.0.51:6443
contexts:
  - name: admin@production
    context:
      cluster: production
      user: admin
      namespace: finance
users:
  - name: admin
    user:
      client-certificate: admin.crt
      client-key: admin.key
```

보안과 이식성을 높이려면 인증서 파일은 전체 경로로 지정하는 것이 좋습니다. 또는 `certificate-authority-data` 필드를 사용해 실제 인증서 내용을 Base64 형식으로 파일에 직접 넣을 수도 있습니다.

다음은 kubeconfig 파일에 인증서 데이터를 직접 넣는 예시입니다.

```yaml
apiVersion: v1
kind: Config
clusters:
  - name: production
    cluster:
      certificate-authority: /etc/kubernetes/pki/ca.crt
      certificate-authority-data: LS0tLS1CRUdJTiBDRVJU...
```

> **참고:** 실제 kubeconfig에서는 `certificate-authority`(파일 경로)와 `certificate-authority-data`(Base64로 인코딩한 내용) 중 **하나만** 사용합니다. 위 예시는 두 방식을 비교하려고 함께 적은 것입니다. 사용자 인증서도 같은 방식으로 `client-certificate` / `client-certificate-data`, `client-key` / `client-key-data` 중 하나를 고릅니다.
>
> - 파일 내용을 Base64로 넣기: `cat ca.crt | base64 | tr -d "\n"`
> - 들어 있는 값 디코딩하기: `echo "LS0tLS1CRUdJTiBDRVJU..." | base64 -d`

Base64로 인코딩된 인증서는 필요할 때 디코딩해서 확인할 수 있으므로 자격 증명을 유연하게 관리할 수 있습니다.

---

# API 그룹 (API Groups)

> Kubernetes API 그룹(API Group)의 구조와 동사(Verb)와의 관계를 설명하고, API에 직접 접근하는 방법과 프록시(Proxy) 사용법을 다룹니다.

인가(Authorization)를 살펴보기 전에 Kubernetes의 API 그룹을 이해해야 합니다. 이번 글에서는 Kubernetes API가 어떻게 구성되어 있는지, API 그룹과 동사가 어떻게 연결되는지 설명하고, API에 직접 접근하는 방법과 프록시 사용법도 살펴봅니다.

## Kubernetes API 이해하기

Kubernetes API는 클러스터와의 모든 상호작용의 기반입니다. Kubernetes 명령줄 도구(kubectl)를 쓰든 REST로 직접 요청하든, 모든 작업은 API 서버(API Server)와 통신합니다. 예를 들어 Kubernetes API 서버의 버전을 확인하려면 마스터 노드(Master Node)의 기본 포트인 6443으로 다음 명령을 실행합니다.

```bash
curl https://kube-master:6443/version
{
  "major": "1",
  "minor": "13",
  "gitVersion": "v1.13.0",
  "gitCommit": "ddf47ac13c1a9483ea035a79cd7c1005ff21a6d",
  "gitTreeState": "clean",
  "buildDate": "2018-12-03T20:56:12Z",
  "goVersion": "go1.11.2",
  "compiler": "gc",
  "platform": "linux/amd64"
}
```

마찬가지로 Pod 목록을 조회하려면 `/api/v1/pods` API 엔드포인트(Endpoint)를 사용합니다. 이번 글에서는 이런 API 경로와 버전, 그리고 Kubernetes API의 전체 구조를 다룹니다.

API는 기능에 따라 여러 그룹으로 나뉩니다. Pod, 네임스페이스(Namespace), 퍼시스턴트 볼륨(Persistent Volume) 같은 핵심 리소스를 위한 그룹도 있고, 메트릭(Metrics), 헬스 체크(Health), 로그(Logs)처럼 기능별로 묶인 그룹도 있습니다.

![/metrics, /healthz, /version, /api, /apis, /logs 등 API 엔드포인트를 나타내는 여섯 개의 색상 라벨](https://kodekloud.com/kk-media/image/upload/v1752871324/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-API-Groups/frame_70.jpg)

`/version` 엔드포인트는 클러스터 버전을 보여주고, `/metrics`와 `/healthz`는 클러스터 상태를 모니터링하는 데 쓰입니다. 또한 `/logs` API는 서드파티 로깅 애플리케이션과의 연동에 사용됩니다.

## 코어 API 그룹과 이름 있는 API 그룹 (Core API Group vs. Named API Group)

Kubernetes는 API 리소스를 크게 두 그룹으로 나눕니다.

1. **코어 API 그룹(Core API Group):** 클러스터 운영에 필수적인 리소스가 들어 있습니다.
   - 네임스페이스(Namespaces)
   - Pod(Pods)
   - 레플리케이션 컨트롤러(Replication Controllers)
   - 이벤트(Events)
   - 엔드포인트(Endpoints)
   - 노드(Nodes)
   - 바인딩(Bindings)
   - 퍼시스턴트 볼륨(Persistent Volumes)과 퍼시스턴트 볼륨 클레임(Persistent Volume Claims)
   - 컨피그맵(ConfigMaps)
   - 시크릿(Secrets)
   - 서비스(Services)

2. **이름 있는 API 그룹(Named API Group):** 새로운 기능과 추가 기능을 별도의 카테고리로 구성합니다.
   - apps (디플로이먼트(Deployments), 레플리카셋(ReplicaSets), 스테이트풀셋(StatefulSets))
   - extensions
   - networking (네트워크 정책(Network Policies))
   - storage
   - authentication
   - authorization

   예를 들어 인증서 서명 요청(Certificate Signing Request)은 certificates 그룹에 속합니다.

![/api/v1 엔드포인트 아래에 네임스페이스, Pod, 서비스 같은 코어 구성 요소가 배치된 Kubernetes API 계층 구조](https://kodekloud.com/kk-media/image/upload/v1752871325/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-API-Groups/frame_120.jpg)

각 API 그룹 안의 리소스는 list, get, create, delete, update, watch 같은 여러 작업을 지원하는데, 이를 흔히 동사(Verb)라고 부릅니다. 다음 다이어그램은 Kubernetes API 그룹, 리소스, 동사의 관계를 보여줍니다.

![Kubernetes API 그룹, 리소스, 그리고 list, get, create, delete, update, watch 같은 동작을 나타낸 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871326/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-API-Groups/frame_170.jpg)

이 관계와 사용 가능한 작업에 대한 자세한 내용은 Kubernetes API 레퍼런스 문서를 참고하세요. 예를 들어 "Pod v1 core" 문서에는 그룹 정보와 API 작업 정보가 들어 있습니다.

![컨트롤러를 통해 Pod를 생성하라는 경고와 API 세부 정보가 표시된 Kubernetes "Pod v1 core" 문서 페이지](https://kodekloud.com/kk-media/image/upload/v1752871327/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-API-Groups/frame_200.jpg)

## Kubernetes API 서버 탐색하기

사용 가능한 API 그룹을 직접 확인하려면 엔드포인트를 지정하지 않고 6443 포트로 Kubernetes API 서버에 요청합니다.

```bash
curl http://localhost:6443 -k
{
  "paths": [
    "/api",
    "/api/v1",
    "/apis",
    "/apis/",
    "/healthz",
    "/logs",
    "/metrics",
    "/openapi/v2",
    "/swagger-2.0.0.json"
  ]
}
```

이 명령은 사용 가능한 API 그룹 목록을 돌려줍니다. 이름 있는 API 그룹에는 클러스터의 여러 기능 영역에 해당하는 추가 리소스가 들어 있습니다.

### API 직접 접근 시 참고 사항

위처럼 인증 없이 curl로 API에 직접 접근하면 version API 같은 일부 엔드포인트에만 접근할 수 있습니다. 다른 API에 접근하려면 인증서 파일로 인증해야 합니다.

```bash
curl http://localhost:6443 -k --key admin.key --cert admin.crt --cacert <path-to-cacert>
```

> **참고:** 원문 예시의 `curl http://localhost:6443`은 잘못된 표기입니다. API 서버의 6443 포트는 HTTPS만 받으므로 `https://`로 요청해야 합니다. 또한 최근 버전에서는 익명 사용자(`system:anonymous`)가 `/` 같은 경로에 접근하면 경로 목록 대신 **403 Forbidden**이 반환됩니다. 익명으로 접근 가능한 경로는 기본적으로 `/version`, `/healthz`, `/livez`, `/readyz` 정도입니다.
>
> ```bash
> # 인증 없이 (일부 경로만 허용)
> curl -k https://localhost:6443/version
>
> # 클라이언트 인증서로 인증
> curl https://localhost:6443/apis \
>   --key admin.key --cert admin.crt --cacert /etc/kubernetes/pki/ca.crt
> ```
>
> `--cacert`로 CA 인증서를 지정하면 서버 인증서를 검증하므로 `-k`(검증 생략)는 필요 없습니다. 반대로 `kubectl proxy`(8001 포트)는 로컬에서 평문 HTTP로 열리므로 `http://`를 그대로 사용합니다.

`kubectl proxy` 명령을 쓰면 이 과정을 더 간단하게 처리할 수 있습니다. 이 프록시는 kubeconfig 파일의 자격 증명(Credential)을 사용하므로 요청할 때마다 인증서를 지정할 필요가 없습니다. 프록시를 시작하려면 다음을 실행합니다.

```bash
kubectl proxy
Starting to serve on 127.0.0.1:8001
```

프록시가 실행되면 프록시를 통해 API 서버에 접근할 수 있습니다.

```bash
curl http://localhost:8001 -k
{
  "paths": [
    "/api",
    "/api/v1",
    "/apis",
    "/apis/",
    "/healthz",
    "/logs",
    "/metrics",
    "/openapi/v2",
    "/swagger-2.0.0.json"
  ]
}
```

"kube proxy"와 "kubectl proxy"는 이름이 비슷하지만 역할이 다릅니다.

- **kube-proxy:** 여러 노드에 걸쳐 Pod와 서비스 간의 통신을 관리합니다.
- **kubectl proxy:** Kubernetes API 서버에 안전하게 접근하기 위한 HTTP 프록시입니다.

!["Kube proxy"와 "Kubectl proxy"가 서로 다른 개념이자 도구임을 나타내는 그림](https://kodekloud.com/kk-media/image/upload/v1752871328/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-API-Groups/frame_300.jpg)

## 요약

모든 Kubernetes 리소스는 API 그룹으로 구성됩니다. 코어 API 그룹에는 클러스터 운영에 필수적인 리소스가 있고, 이름 있는 API 그룹은 추가 기능을 체계적으로 구성합니다. 각 리소스는 list, get, create, delete, update, watch 같은 동작(동사)을 지원합니다. 다음 글에서는 인가(Authorization)가 이 API 그룹과 동사를 이용해 사용자 접근을 어떻게 제어하는지 살펴봅니다.

---

# 인가 (Authorization)

이 글에서는 Kubernetes가 인가(Authorization)를 처리하는 방식을 설명합니다. 앞 글에서 다룬 인증(Authentication)으로 클러스터 접근이 확인되면, 인가는 사용자(사람이든 기계든)가 클러스터 안에서 어떤 작업을 수행할 수 있는지 결정합니다.

예를 들어 클러스터 관리자는 Pod, 노드(Node), 디플로이먼트(Deployment) 같은 객체를 조회, 생성, 삭제할 수 있습니다. 하지만 다른 사용자(개발자, 테스터, 다른 관리자, 또는 [Jenkins](https://learn.kodekloud.com/user/courses/jenkins)나 모니터링 도구 같은 외부 애플리케이션)에게 접근 권한을 줄 때는 권한을 제한하는 것이 모범 사례입니다. 개발자는 Pod를 조회하고 애플리케이션을 배포할 수 있어야 하지만, 클러스터 구성을 변경하거나 노드를 삭제해서는 안 됩니다. 마찬가지로 네임스페이스(Namespace)로 여러 조직이나 팀이 클러스터를 공유할 때는 각 사용자의 접근을 해당 네임스페이스로 한정해야 합니다.

인가 정책으로 사용자 권한을 조정해 클러스터 보안과 운영 무결성을 유지하세요.

다음은 일반적인 관리 작업 명령 예시입니다.

```bash
kubectl get pods
# Output:
# NAME    READY   STATUS    RESTARTS   AGE
kubectl get nodes
# Output:
# NAME        STATUS   ROLES     AGE     VERSION
# worker-1    Ready    <none>    5d21h   v1.13.0
kubectl delete node worker-2
# Output:
# Node worker-2 Deleted!
```

관리자가 아닌 사용자가 같은 작업을 시도하면 인가 오류가 발생할 수 있습니다.

```bash
kubectl get pods
kubectl get nodes
kubectl delete node worker-2
# Error from server (Forbidden): nodes "worker-2" is forbidden: User "developer" cannot delete resource "nodes"
```

Kubernetes는 다음과 같은 여러 인가 방식을 지원합니다.

- 노드 인가(Node Authorization)
- 속성 기반 인가(Attribute-Based Authorization, ABAC)
- 역할 기반 접근 제어(Role-Based Access Control, RBAC)
- 웹훅 기반 인가(Webhook-Based Authorization)

## 노드 인가 (Node Authorization)

Kube API 서버(Kube API Server)가 kubelet 같은 내부 구성 요소의 요청을 처리할 때는 노드 인가를 사용합니다. kubelet은 서비스(Service)와 Pod 정보를 읽고 노드 상태를 보고하는 등의 작업을 담당합니다. 이 요청들은 이름이 "system:node" 접두사로 시작하고 "system:nodes" 그룹에 속한 사용자로부터 온 것인지 확인하는 방식으로 인증됩니다.

![사용자, Kube API, kubelet 간의 상호작용과 서비스, 엔드포인트, 노드, Pod에 대한 읽기/쓰기 작업을 보여주는 Kubernetes 아키텍처 그림](https://kodekloud.com/kk-media/image/upload/v1752871337/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authorization/frame_150.jpg)

kubelet이 적절한 자격 증명(Credential)으로 요청하면 노드 인가자(Node Authorizer)가 필요한 권한을 부여합니다.

![사용자, Kube API, kubelet, 인증서가 관련된 노드 인가자 처리 과정과 읽기/쓰기 권한을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871338/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authorization/frame_180.jpg)

## 속성 기반 인가 (Attribute-Based Authorization)

외부에서의 API 접근에 대해서는 속성 기반 인가로 특정 사용자나 사용자 그룹을 권한 집합과 연결할 수 있습니다. 예를 들어 특정 개발자 사용자가 Pod를 조회, 생성, 삭제할 수 있도록 JSON 정책을 정의할 수 있습니다. 다음은 정책 파일 예시입니다.

```json
{"kind": "Policy", "spec": {"user": "dev-user", "namespace": "*", "resource": "pods", "apiGroup": "*"}}
{"kind": "Policy", "spec": {"user": "dev-user-2", "namespace": "*", "resource": "pods", "apiGroup": "*"}}
{"kind": "Policy", "spec": {"group": "dev-users", "namespace": "*", "resource": "pods", "apiGroup": "*"}}
{"kind": "Policy", "spec": {"user": "security-1", "namespace": "*", "resource": "csr", "apiGroup": "*"}}
```

보안 설정을 바꿀 때마다 이 정책 파일을 수정하고 kube-apiserver를 재시작해야 합니다. 그래서 사용자와 정책이 늘어날수록 속성 기반 구성은 관리하기 어려워집니다.

> **참고:** 실제 ABAC 정책 파일은 각 줄에 `"apiVersion": "abac.authorization.kubernetes.io/v1beta1"`이 필요하며, kube-apiserver에 `--authorization-mode=ABAC`와 `--authorization-policy-file=<파일 경로>`를 함께 지정해야 적용됩니다. 위 예시처럼 동사(verb) 제한이 없으면 해당 리소스에 대한 모든 작업이 허용되고, `"readonly": true`를 넣으면 조회(get/list/watch)만 허용됩니다.

## 역할 기반 접근 제어 (Role-Based Access Control, RBAC)

RBAC는 사용자마다 권한을 직접 연결하는 방식보다 확장성이 좋습니다. RBAC에서는 필요한 권한을 묶은 역할(Role)을 정의합니다(예: 개발자용 역할, 보안 담당자용 역할). 사용자를 역할에 할당하면, 이후 역할을 수정할 때 연결된 모든 사용자에게 즉시 반영됩니다.

![개발자와 보안 담당자의 사용자 권한(Pod 조회·생성·삭제, CSR 승인 등)을 보여주는 RBAC 역할 그림](https://kodekloud.com/kk-media/image/upload/v1752871340/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Authorization/frame_290.jpg)

## 웹훅 기반 인가 (Webhook-Based Authorization)

인가를 외부에서 관리하고 싶다면 [Open Policy Agent(OPA)](https://www.openpolicyagent.org/) 같은 서드파티 도구를 사용할 수 있습니다. 이 경우 Kubernetes는 사용자 정보와 요청 정보를 담아 외부 시스템에 API 호출을 보내고, 외부 시스템의 결정에 따라 API 서버가 접근을 허용하거나 거부합니다.

## 단순 인가 모드: AlwaysAllow와 AlwaysDeny

Kubernetes에는 단순한 인가 모드 두 가지, AlwaysAllow와 AlwaysDeny도 있습니다. 이름 그대로 AlwaysAllow는 검사 없이 모든 요청을 허용하고, AlwaysDeny는 모든 요청을 차단합니다. 이 모드들은 kube-apiserver의 인가 모드(`--authorization-mode`) 옵션으로 설정합니다. 지정하지 않으면 기본값은 AlwaysAllow입니다.

> **참고:** AlwaysAllow가 기본값인 것은 kube-apiserver 바이너리의 플래그 기본값 기준입니다. kubeadm으로 구성한 클러스터는 `--authorization-mode=Node,RBAC`가 기본으로 설정되어 있습니다. 확인: `grep authorization-mode /etc/kubernetes/manifests/kube-apiserver.yaml`

### AlwaysAllow 모드 설정

다음은 AlwaysAllow 모드를 사용하는 kube-apiserver 설정 예시입니다.

```bash
ExecStart=/usr/local/bin/kube-apiserver \
  --advertise-address=${INTERNAL_IP} \
  --allow-privileged=true \
  --apiserver-count=3 \
  --authorization-mode=AlwaysAllow \
  --bind-address=0.0.0.0 \
  --enable-swagger-ui=true \
  --etcd-cafile=/var/lib/kubernetes/ca.pem \
  --etcd-certfile=/var/lib/kubernetes/apiserver-etcd-client.crt \
  --etcd-keyfile=/var/lib/kubernetes/apiserver-etcd-client.key \
  --etcd-servers=https://127.0.0.1:2379 \
  --event-ttl=1h \
  --kubelet-certificate-authority=/var/lib/kubernetes/ca.pem \
  --kubelet-client-certificate=/var/lib/kubernetes/apiserver-etcd-client.crt \
  --kubelet-client-key=/var/lib/kubernetes/apiserver-etcd-client.key \
  --service-node-port-range=30000-32767 \
  --client-ca-file=/var/lib/kubernetes/ca.pem \
  --tls-cert-file=/var/lib/kubernetes/apiserver.crt \
  --tls-private-key-file=/var/lib/kubernetes/apiserver.key \
  -v=2
```

### 여러 인가 모드 설정

쉼표로 구분한 목록을 주면 여러 인가 모드를 동시에 활성화할 수 있습니다. 예를 들어 노드 인가, RBAC, 웹훅 인가를 이 순서대로 활성화하려면 kube-apiserver를 다음과 같이 설정합니다.

```bash
ExecStart=/usr/local/bin/kube-apiserver \
  --advertise-address=${INTERNAL_IP} \
  --allow-privileged=true \
  --apiserver-count=3 \
  --authorization-mode=Node,RBAC,Webhook \
  --bind-address=0.0.0.0 \
  --enable-swagger-ui=true \
  --etcd-cafile=/var/lib/kubernetes/ca.pem \
  --etcd-certfile=/var/lib/kubernetes/apiserver-etcd-client.crt \
  --etcd-keyfile=/var/lib/kubernetes/apiserver-etcd-client.key \
  --etcd-servers=https://127.0.0.1:2379 \
  --event-ttl=1h \
  --kubelet-certificate-authority=/var/lib/kubernetes/ca.pem \
  --kubelet-client-certificate=/var/lib/kubernetes/apiserver-etcd-client.crt \
  --kubelet-client-key=/var/lib/kubernetes/apiserver-etcd-client.key \
  --service-node-port-range=30000-32767 \
  --client-ca-file=/var/lib/kubernetes/ca.crt \
  --tls-cert-file=/var/lib/kubernetes/apiserver.crt \
  --tls-private-key-file=/var/lib/kubernetes/apiserver.key \
  --v=2
```

여러 모드가 설정되면 API 서버는 각 요청을 지정된 순서대로 모듈에 통과시킵니다.

1. 노드 인가자(Node Authorizer)가 먼저 요청을 검사합니다(노드 관련 작업에만 해당). 거부하면 다음 모듈로 넘어갑니다.
2. RBAC가 요청을 평가합니다. 승인하면 더 이상 검사하지 않습니다.
3. 필요하면 웹훅 인가자(Webhook Authorizer)가 최종 결정을 내립니다.

어느 모듈이든 요청을 승인하면 나머지 검사는 건너뛰고 사용자에게 요청한 객체에 대한 접근이 허용됩니다.

> **참고:** 정확히는 각 인가 모듈이 **허용(allow)**, **거부(deny)**, **의견 없음(no opinion)** 중 하나를 반환합니다. 원문에서 "거부하면 다음 모듈로 넘어간다"고 한 것은 실제로는 "의견 없음"인 경우입니다. 노드 인가자는 노드가 아닌 사용자의 요청에 의견 없음을 반환하므로 다음 모듈로 넘어가고, RBAC는 거부 규칙이 없어 허용하지 않으면 항상 의견 없음을 반환합니다. 모듈이 명시적으로 **거부**하면 그 자리에서 요청이 거부되고(웹훅 등에서 가능), 모든 모듈이 의견 없음이면 최종적으로 거부(403 Forbidden)됩니다.

RBAC와 그 밖의 Kubernetes 보안 메커니즘은 다음 글들에서 자세히 다룹니다.

---

# RBAC

이 강의에서는 Kubernetes의 역할 기반 접근 제어(Role-Based Access Control, RBAC)를 다룹니다. RBAC를 사용하면 특정 권한을 가진 역할(Role)을 정의하고 이를 사용자나 그룹에 바인딩(Binding)해서 클러스터 접근을 안전하게 통제할 수 있습니다. 역할 생성, 사용자에게 바인딩, 구성 확인, 특정 리소스로 접근 제한하기 순서로 살펴봅니다.

## 역할 생성 (Creating a Role)

Kubernetes의 역할은 YAML 파일로 정의하며, 허용되는 작업을 다음 핵심 요소로 기술합니다.

- **apiVersion:** `rbac.authorization.k8s.io/v1`로 설정해야 합니다.
- **kind:** `Role`이어야 합니다.
- **metadata.name:** 역할 이름(예: "developer").
- **rules:** 허용되는 API 그룹(API Group), 리소스(Resource), 동사(Verb, 작업)를 기술한 목록.

예를 들어 개발자가 Pod를 관리하고 ConfigMap을 생성할 수 있도록 하는 역할은 다음과 같습니다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["list", "get", "create", "update", "delete"]
  - apiGroups: [""]
    resources: ["ConfigMap"]
    verbs: ["create"]
```

> **참고:** `resources`에는 kind 이름이 아니라 **소문자 복수형 리소스 이름**을 써야 합니다. 위 예시의 `"ConfigMap"`은 매칭되지 않으므로 `"configmaps"`로 써야 실제로 동작합니다. 정확한 이름은 `kubectl api-resources`의 NAME 열에서 확인할 수 있습니다. 코어 API 그룹(Core API Group)은 `apiGroups: [""]`처럼 빈 문자열로 지정합니다.

YAML 파일을 저장한 뒤(예: `developer-role.yaml`) 다음 명령으로 역할을 생성합니다.

```bash
kubectl create -f developer-role.yaml
```

역할과 역할 바인딩(RoleBinding)은 네임스페이스(Namespace) 범위 리소스입니다. 위 예시에서 metadata에 네임스페이스를 따로 지정하지 않으면 역할은 default 네임스페이스에 생성됩니다.

## 사용자에게 역할 바인딩 (Binding the Role to a User)

역할에 정의된 권한을 사용자에게 부여하려면 역할 바인딩을 만들어야 합니다. 역할 바인딩은 사용자(또는 그룹)를 역할에 연결합니다. 역할 바인딩 YAML에는 다음 항목이 들어갑니다.

- **metadata.name:** 역할 바인딩의 고유한 이름(예: "devuser-developer-binding").
- **subjects:** 권한을 부여받을 사용자(User), 그룹(Group), 서비스 어카운트(ServiceAccount).
- **roleRef:** 앞에서 만든 역할에 대한 참조.

다음은 "developer" 역할을 사용자 "dev-user"에게 바인딩하는 예시입니다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: devuser-developer-binding
subjects:
  - kind: User
    name: dev-user
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer
  apiGroup: rbac.authorization.k8s.io
```

다음 명령으로 역할 바인딩을 생성합니다.

```bash
kubectl create -f devuser-developer-binding.yaml
```

> **참고:** 시험에서는 YAML을 직접 쓰는 것보다 명령형(imperative) 명령이 빠릅니다.
>
> ```bash
> kubectl create role developer --verb=list,get,create,update,delete --resource=pods
> kubectl create rolebinding devuser-developer-binding --role=developer --user=dev-user
> # 서비스 어카운트에 바인딩: --serviceaccount=<namespace>:<name>
> ```
>
> 역할 바인딩의 `roleRef`는 생성 후 변경할 수 없으므로, 참조할 역할을 바꾸려면 바인딩을 삭제하고 다시 만들어야 합니다.

## 역할과 바인딩 확인 (Verifying Roles and Bindings)

역할과 바인딩이 정상적으로 생성되었는지 다음 명령으로 목록을 조회해 확인할 수 있습니다.

현재 네임스페이스의 모든 역할 조회:

```bash
kubectl get roles
```

출력 예시:

```bash
NAME         AGE
developer    4s
```

모든 역할 바인딩 조회:

```bash
kubectl get rolebindings
```

출력 예시:

```bash
NAME                      AGE
devuser-developer-binding  24s
```

특정 역할의 상세 정보를 보려면 다음을 실행합니다.

```bash
kubectl describe role developer
```

허용된 리소스와 권한 등의 상세 정보가 표시됩니다.

```bash
Name:         developer
Labels:       <none>
Annotations:  <none>
PolicyRule:
  Resources  Non-Resource URLs  Resource Names  Verbs
  --------  ------------------  --------------  -----
  ConfigMap  []                  []              [create]
  pods       []                  []              [list, get, create, update, delete]
```

마찬가지로 역할 바인딩의 상세 정보도 확인할 수 있습니다.

```bash
kubectl describe rolebinding devuser-developer-binding
```

출력 예시:

```bash
Name:                     devuser-developer-binding
Labels:                   <none>
Annotations:              <none>
Role:
  Kind:       Role
  Name:       developer
Subjects:
  Kind  Name      Namespace
  ----  ----      ---------
  User  dev-user
```

## 권한 확인 (Checking Permissions)

`kubectl auth can-i` 명령으로 자신이나 다른 사용자가 특정 리소스에 접근할 수 있는지 확인할 수 있습니다.

디플로이먼트(Deployment)를 생성할 수 있는지 확인:

```bash
kubectl auth can-i create deployments
```

출력 예시:

```bash
yes
```

노드(Node)를 삭제할 권한이 있는지 확인:

```bash
kubectl auth can-i delete nodes
```

출력 예시:

```bash
no
```

계정을 바꾸지 않고 다른 사용자(예: "dev-user")의 권한을 확인하려면 `--as` 플래그를 사용합니다. 예를 들어 dev-user가 Pod 생성 권한은 있지만 디플로이먼트 생성 권한은 없다면 다음과 같이 나타납니다.

```bash
kubectl auth can-i create deployments
yes
kubectl auth can-i delete nodes
no
kubectl auth can-i create deployments --as=dev-user
no
kubectl auth can-i create pods --as=dev-user
yes
```

필요하면 `--namespace` 플래그로 네임스페이스도 지정할 수 있습니다.

> **참고:** 서비스 어카운트의 권한은 `--as=system:serviceaccount:<namespace>:<name>` 형식으로 확인합니다. 특정 사용자가 가진 전체 권한 목록은 `kubectl auth can-i --list --as=dev-user -n <namespace>`로 볼 수 있습니다.

## 특정 리소스로 접근 제한 (Restricting Access to Specific Resources)

Kubernetes RBAC는 권한을 세밀하게 조정할 수 있습니다. 리소스 유형 전체에 권한을 주는 대신 `resourceNames` 필드로 특정 리소스에만 권한을 제한할 수 있습니다. 예를 들어 사용자가 이름이 "blue"와 "orange"인 Pod만 다룰 수 있게 하려면 역할을 다음과 같이 정의합니다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "create", "update"]
    resourceNames: ["blue", "orange"]
```

이 구성은 작업 대상을 지정한 Pod로만 엄격히 제한합니다.

> **참고:** `resourceNames`는 `create` 요청에는 적용되지 않습니다. 생성 시점에는 인가 단계에서 객체 이름을 알 수 없기 때문에, 위 예시의 `create`는 사실상 허용되지 않습니다. `deletecollection`도 이름으로 제한할 수 없습니다. `list`, `watch`는 제한할 수 있지만, 이때 클라이언트가 `--field-selector=metadata.name=<이름>`을 붙여 요청해야만 허용됩니다. 이름 제한은 주로 `get`, `update`, `patch`, `delete` 같은 개별 객체 작업에 사용합니다.

## 마무리

이 강의에서는 Kubernetes RBAC를 구성하는 방법으로 다음을 다뤘습니다.

- 권한을 정의한 역할 생성
- 역할 바인딩으로 사용자를 역할에 연결
- `kubectl` 명령으로 역할과 권한 확인
- 사용자 권한 점검 및 테스트
- 보안 강화를 위해 특정 리소스로 접근 제한

Kubernetes RBAC에 대한 자세한 내용은 [Kubernetes 공식 문서](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)를 참고하세요.

---

# 클러스터 롤과 롤 바인딩 (Cluster Roles and Role Bindings)

앞 강의에서는 네임스페이스 범위의 역할(Role)과 역할 바인딩(RoleBinding)을 살펴봤습니다. 이번에는 클러스터 롤(ClusterRole)과 클러스터 롤 바인딩(ClusterRoleBinding)을 다룹니다. 네임스페이스 범위 역할은 특정 네임스페이스(Namespace)(지정하지 않으면 default 네임스페이스) 안에서 권한을 부여하지만, 클러스터 롤은 클러스터 범위(Cluster-scoped) 리소스에 대한 접근을 제어하는 데 사용합니다.

## Kubernetes 리소스 분류

Kubernetes 리소스는 두 그룹으로 나뉩니다.

1. **네임스페이스 범위 리소스(Namespaced Resources)** (예: Pod, 레플리카셋(ReplicaSet), 잡(Job), 디플로이먼트(Deployment), 서비스(Service), 시크릿(Secret))
2. **클러스터 범위 리소스(Cluster-scoped Resources)** (예: 노드(Node), 퍼시스턴트 볼륨(PersistentVolume), 인증서 서명 요청(CertificateSigningRequest), 네임스페이스)

![Kubernetes 리소스를 "Namespaced"와 "Cluster Scoped" 그룹으로 나누고 Pod, 노드, 역할 등 구성 요소를 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871348/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Roles-and-Role-Bindings/frame_100.jpg)

네임스페이스 범위 리소스와 그렇지 않은 리소스의 전체 목록은 다음 명령으로 볼 수 있습니다.

```bash
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false
```

네임스페이스 범위 리소스에는 역할과 역할 바인딩을 사용합니다. 반면 노드나 퍼시스턴트 볼륨처럼 클러스터 전체에 걸친 리소스에 권한을 주려면 클러스터 롤과 클러스터 롤 바인딩을 사용해야 합니다.

## 사용 사례: 클러스터 전체 권한 부여

사용자가 클러스터 전체의 노드를 조회, 생성, 삭제할 수 있도록 하는 클러스터 롤을 만들어야 한다고 가정해 봅시다. 마찬가지로 퍼시스턴트 볼륨(PV)과 퍼시스턴트 볼륨 클레임(PersistentVolumeClaim, PVC)을 관리하는 스토리지 관리자(Storage Admin) 역할이 필요할 수도 있습니다. 아래 그림은 이런 역할의 개념을 보여줍니다.

![클러스터 롤 예시: "Cluster Admin"은 노드 조회·생성·삭제, "Storage Admin"은 PV 조회·생성 및 PVC 삭제가 가능함을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871349/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Roles-and-Role-Bindings/frame_170.jpg)

## 클러스터 롤 정의

다음은 클러스터 롤을 정의하는 YAML 예시입니다. `cluster-admin-role.yaml`로 저장합니다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-administrator
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["list", "get", "create", "delete"]
```

## 사용자에게 클러스터 롤 바인딩

클러스터 롤을 만든 뒤에는 클러스터 롤 바인딩을 만들어 사용자를 이 역할에 연결해야 합니다. 이 바인딩은 지정한 권한을 클러스터 전체에 부여합니다. 다음 구성을 `cluster-admin-role-binding.yaml`로 저장합니다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: cluster-admin-role-binding
subjects:
  - kind: User
    name: cluster-admin
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: cluster-administrator
  apiGroup: rbac.authorization.k8s.io
```

다음 명령으로 구성을 적용합니다.

```bash
kubectl create -f cluster-admin-role.yaml
kubectl create -f cluster-admin-role-binding.yaml
```

> **참고:** 명령형(imperative) 명령으로도 만들 수 있습니다.
>
> ```bash
> kubectl create clusterrole cluster-administrator --verb=list,get,create,delete --resource=nodes
> kubectl create clusterrolebinding cluster-admin-role-binding --clusterrole=cluster-administrator --user=cluster-admin
> ```

클러스터 롤은 주로 클러스터 범위 리소스를 위한 것이지만, 네임스페이스 범위 리소스에 대한 권한을 부여하는 데도 사용할 수 있습니다. 이 경우 특정 네임스페이스로 접근이 제한되는 네임스페이스 범위 역할과 달리, 권한이 모든 네임스페이스에 걸쳐 적용됩니다.

> **참고:** 권한 범위는 롤의 종류가 아니라 **바인딩의 종류**가 결정합니다.
>
> | 조합                             | 권한 범위                                               |
> | -------------------------------- | ------------------------------------------------------- |
> | Role + RoleBinding               | 해당 네임스페이스                                       |
> | ClusterRole + ClusterRoleBinding | 클러스터 전체(모든 네임스페이스 + 클러스터 범위 리소스) |
> | ClusterRole + RoleBinding        | RoleBinding이 있는 네임스페이스로 한정                  |
> | Role + ClusterRoleBinding        | 불가능(ClusterRoleBinding은 ClusterRole만 참조 가능)    |
>
> ClusterRole + RoleBinding 조합은 공통 권한을 ClusterRole 하나로 정의해 두고 네임스페이스마다 재사용할 때 씁니다. 예: `kubectl create rolebinding dev-view --clusterrole=view --user=dev-user -n dev`

Kubernetes는 클러스터 설정 시 여러 기본 클러스터 롤을 자동으로 생성합니다. 실습 테스트에서 이런 기본 역할을 다양한 구성으로 접하게 될 수 있습니다.

> **참고:** 대표적인 기본 클러스터 롤은 `cluster-admin`(모든 권한), `admin`(네임스페이스 내 대부분의 권한), `edit`(대부분의 리소스 읽기/쓰기, Role/RoleBinding 제외), `view`(읽기 전용, Secret 제외)입니다. `system:` 접두사가 붙은 롤은 컨트롤 플레인 구성 요소용이므로 수정하지 않는 것이 좋습니다. 목록은 `kubectl get clusterroles`로 확인합니다.

---

# Kubelet 보안 (Kubelet Security)

이 글에서는 kubelet을 다시 살펴보고, Kubernetes 노드에서 kubelet을 안전하게 구성하는 방법을 다룹니다. kubelet 접근 강화(Hardening), 현재 적용된 구성 확인, 그리고 레거시 CLI 플래그 대신 최신 구성 관리 방식인 KubeletConfiguration 사용에 초점을 맞춥니다.

[CKA(Certified Kubernetes Administrator)](https://learn.kodekloud.com/user/courses/cka-certification-course-certified-kubernetes-administrator) 과정에서는 배에 비유했습니다. kubelet은 배의 선장과 같습니다. 노드 등록을 수행하고, 스케줄러(Scheduler)의 지시에 따라 컨테이너를 싣고 내리며, 노드와 컨테이너의 상태를 주기적으로 컨트롤 플레인(Control Plane)에 보고합니다. kubelet은 워커 노드(Worker Node)와 컨트롤 플레인 사이의 유일한 연결 지점이므로, 사칭이나 무단 접근을 막으려면 kube-apiserver와 kubelet 간의 모든 통신을 보호해야 합니다.

kubelet이 하는 일

- 노드를 클러스터에 등록합니다.
- 노드에 스케줄된 Pod를 위해 컨테이너 런타임(Container Runtime)(containerd, Docker 등)에 이미지 풀과 컨테이너 시작을 요청합니다.
- Pod/컨테이너 상태를 모니터링하고 노드와 Pod 상태를 kube-apiserver에 보고합니다.

kubelet 설치 및 구성

- 각 노드에 kubelet 바이너리가 있어야 합니다. 많은 배포판이 `kubelet`이라는 패키지를 제공합니다.
- `kubeadm`은 노드 부트스트랩과 KubeletConfiguration 파일 생성을 도와주지만, kubelet이 서비스로 실행되도록 하는 것은 직접 챙겨야 합니다.
- 예전에는 많은 kubelet 옵션을 systemd ExecStart의 명령줄 플래그로 전달했습니다. Kubernetes v1.10부터는 관리를 단순화하기 위해 대부분의 파라미터가 외부 KubeletConfiguration 파일(`KubeletConfiguration`)로 옮겨졌습니다.

예시: 예전 방식 (systemd ExecStart에 플래그 전달)

```bash
$ wget https://storage.googleapis.com/kubernetes-release/release/v1.13.0/bin/linux/amd64/kubelet

ExecStart=/usr/local/bin/kubelet \
  --container-runtime=docker \
  --image-pull-progress-deadline=2m \
  --kubeconfig=/var/lib/kubelet/kubeconfig \
  --network-plugin=cni \
  --register-node=true \
  --v=2 \
  --cluster-domain=cluster.local \
  --file-check-frequency=0s \
  --healthz-port=10248 \
  --cluster-dns=10.96.0.10 \
  --http-check-frequency=0s \
  --sync-frequency=0s
```

예시: 권장 방식 — 외부 kubelet 구성 파일을 만들고 kubelet이 이를 가리키도록 설정

```bash
ExecStart=/usr/local/bin/kubelet \
  --container-runtime=docker \
  --image-pull-progress-deadline=2m \
  --kubeconfig=/var/lib/kubelet/kubeconfig \
  --network-plugin=cni \
  --register-node=true \
  --v=2 \
  --config=/var/lib/kubelet/kubelet-config.yaml
```

> **참고:** 예시의 `--container-runtime=docker`, `--image-pull-progress-deadline`, `--network-plugin=cni` 등은 dockershim과 함께 제거된 플래그(v1.24)라 최신 버전에서는 사용할 수 없습니다. 지금은 `--container-runtime-endpoint`(또는 KubeletConfiguration의 `containerRuntimeEndpoint`)로 containerd 등의 CRI 소켓을 지정합니다.

kubelet-config.yaml (KubeletConfiguration은 camelCase 키를 사용)

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
clusterDomain: cluster.local
fileCheckFrequency: 0s
healthzPort: 10248
clusterDNS:
  - 10.96.0.10
httpCheckFrequency: 0s
syncFrequency: 0s
```

우선순위(Precedence) 참고

- kubelet 명령줄(서비스 ExecStart)에 지정한 플래그는 외부 `KubeletConfiguration` 파일의 값보다 우선합니다. 실제로 적용되는 값을 알려면 실행 중인 프로세스와 활성 구성을 확인하세요.

현재 적용된 kubelet 구성 찾기

- kubelet 프로세스를 확인해 어떤 kubeconfig와 구성 파일 경로를 사용하는지 찾은 뒤, 해당 구성 파일을 확인합니다.

예시: kubelet 프로세스와 구성 파일 확인

```bash
$ ps -aux | grep kubelet
root       2095  1.8  2.4 960676 98788 ?       Ssl  02:32   0:36 /usr/bin/kubelet --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --config=/var/lib/kubelet/config.yaml --cgroup-driver=cgroupfs --cni-bin-dir=/opt/cni/bin --cni-conf-dir=/etc/cni/net.d --network-plugin=cni
```

```bash
$ cat /var/lib/kubelet/config.yaml
apiVersion: kubelet.config.k8s.io/v1beta1
clusterDNS:
  - 10.96.0.10
clusterDomain: cluster.local
cpuManagerReconcilePeriod: 0s
evictionPressureTransitionPeriod: 0s
fileCheckFrequency: 0s
healthzBindAddress: 127.0.0.1
healthzPort: 10248
httpCheckFrequency: 0s
imageMinimumGCAge: 0s
kind: KubeletConfiguration
nodeStatusReportFrequency: 0s
nodeStatusUpdateFrequency: 0s
rotateCertificates: true
runtimeRequestTimeout: 0s
staticPodPath: /etc/kubernetes/manifests
streamingConnectionIdleTimeout: 0s
syncFrequency: 0s
volumeStatsAggPeriod: 0s
```

> **참고:** kubeadm 환경에서 플래그는 systemd 드롭인 파일(`/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf`, 배포판에 따라 `/etc/systemd/system/kubelet.service.d/`)과 `/var/lib/kubelet/kubeadm-flags.env`에서 주입됩니다. 구성을 수정한 뒤에는 반드시 kubelet을 재시작해야 반영됩니다.
>
> ```bash
> systemctl daemon-reload   # systemd 유닛/드롭인 파일을 수정한 경우
> systemctl restart kubelet
> systemctl status kubelet
> ```

이제 kubelet 보안, 즉 kubelet이 kube-apiserver와 권한 있는 사용자의 정당한 요청에만 응답하도록 하는 방법을 살펴봅니다.

!["Kubelet – Security" 제목의 다이어그램. 왼쪽에 마스터 구성 요소(etcd, kube-apiserver, controller-manager, kube-scheduler), 오른쪽에 kubelet과 containerd가 있는 워커 노드가 있고, 옆에 "Register Node", "Create Pods", "Monitor Node & Pods" 버튼이 있음](https://mintcdn.com/kodekloud-c4ac6d9a/eM2PP7oBMCEbwAdC/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubelet-Security/kubelet-security-kubernetes-master-worker-diagram.jpg?fit=max&auto=format&n=eM2PP7oBMCEbwAdC&q=85&s=e8472609b7e572da95108639808985ad)

kubelet 네트워크 엔드포인트와 위험

- kubelet은 관리, 메트릭(Metrics), 디버깅용 HTTP(S) 엔드포인트를 노출합니다. 이 엔드포인트들은 보호되어야 합니다.
  - 포트 10250 — kubelet의 HTTPS API(인증 및 인가 적용). 로그 조회, exec, 포트 포워딩(port-forward) 등 관리 기능을 제공합니다.
  - 포트 10255 — 인증 없는 읽기 전용(Read-only) HTTP 엔드포인트(예전에는 메트릭과 Pod 정보를 노출). 활성화되어 있으면 보안 위험입니다.

포트 요약

| 포트  | 용도                                    | 위험 / 권장 사항                                                                    |
| ----- | --------------------------------------- | ----------------------------------------------------------------------------------- |
| 10250 | kubelet HTTPS API (인증 및 인가된 접근) | 정당한 kube-apiserver와 관리자 클라이언트에 필요. 강력한 인증과 인가를 사용할 것.   |
| 10255 | kubelet 읽기 전용 HTTP API              | 인증 없는 읽기 접근 — 특별하고 보호된 필요가 없다면 비활성화(`--read-only-port=0`). |

!["Kubelet" 제목의 슬라이드. 포트 10250("전체 접근을 허용하는 API 제공")과 포트 10255("인증 없는 읽기 전용 접근을 허용하는 API 제공")를 나열한 표](https://mintcdn.com/kodekloud-c4ac6d9a/eM2PP7oBMCEbwAdC/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubelet-Security/kubelet-ports-10250-10255.jpg?fit=max&auto=format&n=eM2PP7oBMCEbwAdC&q=85&s=74ef2b728b938824b70172dc11817464)

kubelet은 강력한 작업을 수행할 수 있으므로 익명 또는 인증되지 않은 접근을 허용하는 것은 위험합니다. kubelet에 대한 요청은 먼저 인증(Authentication)된 뒤 인가(Authorization)되며, 두 단계 모두 강화해야 합니다.

## 인증 (Authentication)

- 익명 접근(Anonymous Access): 예전 kubelet 배포는 익명 요청을 허용하는 경우가 있었으며, 이런 요청은 `system:unauthenticated` 그룹의 `system:anonymous` 사용자로 매핑됩니다. 일반적으로 바람직하지 않습니다.
- 해당 플래그나 KubeletConfiguration 필드를 설정해 익명 접근을 비활성화합니다.

예시: 인증 없이 kubelet API에 curl 요청 (익명 접근이 위험한 이유)

```bash
$ curl -sk https://localhost:10250/pods/
{"kind":"PodList","apiVersion":"v1","metadata":{},"items":[{"metadata":{"name":"kube-proxy-nngzb","generateName":"kube-proxy-","namespace":"kube-system","selfLink":"/api/v1/namespaces/kube-system/pods/kube-proxy-nngzb","uid":"3c5e5745-f67e-4f91-beb9f11d4da7a0d0","resourceVersion":"631","creationTimestamp":"..."},"spec":{...},"status":{...}}]}
```

kubelet 명령줄에서 익명 인증 비활성화:

```bash
ExecStart=/usr/local/bin/kubelet \
  ...
  --anonymous-auth=false
  ...
```

또는 kubelet 구성 파일에서:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authentication:
  anonymous:
    enabled: false
```

> **참고:** 익명 인증을 끈 뒤 같은 요청을 보내면 `401 Unauthorized`가 반환됩니다. 인증은 통과했지만 권한이 없으면 `403 Forbidden`이 반환되므로, 응답 코드로 어느 단계에서 막혔는지 구분할 수 있습니다.

지원되는 인증 방식

- 인증서 기반 인증(Certificate-based Authentication)
  - kubelet은 신뢰하는 CA가 서명한 클라이언트 인증서를 검증합니다. kubelet의 `--client-ca-file` 플래그(또는 KubeletConfiguration의 `authentication.x509.clientCAFile`)가 클라이언트 인증서에 서명한 CA 번들을 가리키도록 설정합니다.
  - kube-apiserver가 kubelet에 대해 클라이언트로 동작할 때는 클라이언트 인증서와 키를 제시해야 합니다(`--kubelet-client-certificate`, `--kubelet-client-key`로 설정).
- 토큰 기반 인증(Token-based Authentication)
  - kubelet은 토큰 인증 웹훅(Webhook)으로 베어러 토큰(Bearer Token)을 검증할 수 있습니다(`--authentication-token-webhook` 또는 해당 KubeletConfiguration 웹훅 설정으로 활성화). 웹훅은 API 서버의 TokenReview 엔드포인트에 문의합니다.

중요: 인증서와 토큰 인증 어느 쪽도 요청을 수락하거나 거부하지 않으면, kubelet은 해당 요청을 익명(`system:anonymous`)으로 처리할 수 있습니다. 따라서 익명 접근 비활성화가 매우 중요합니다.

![어두운 배경에 "Authentication"과 "Authorization" 두 상자가 있는 "Kubelet Security" 슬라이드](https://mintcdn.com/kodekloud-c4ac6d9a/eM2PP7oBMCEbwAdC/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubelet-Security/kubelet-security-authentication-authorization.jpg?fit=max&auto=format&n=eM2PP7oBMCEbwAdC&q=85&s=026a72886dc383f826dfbfa19af2980e)

## 인가 (Authorization)

- 인증 후에는 인가가 인증된 주체가 무엇을 할 수 있는지 결정합니다.
- 예전 kubelet의 기본 인가 모드는 `AlwaysAllow`로, 인증된 모든 요청을 허용하는 위험한 기본값이었습니다.
- `Webhook` 인가를 사용해 결정을 kube-apiserver에 위임하면 RBAC(및 다른 apiserver 기반 정책)로 kubelet 접근을 제어할 수 있습니다.

예시: AlwaysAllow (권장하지 않음)

```bash
ExecStart=/usr/local/bin/kubelet \
  ...
  --authorization-mode=AlwaysAllow
  ...
```

예시: Webhook 인가 (권장)

```bash
ExecStart=/usr/local/bin/kubelet \
  ...
  --authorization-mode=Webhook
  ...
```

또는 kubelet 구성 파일에서:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
authorization:
  mode: Webhook
  webhook:
    cacheAuthorizedTTL: 0s
    cacheUnauthorizedTTL: 0s
```

> **참고:** Webhook 인가를 쓰면 kubelet은 API 서버에 SubjectAccessReview를 보내 확인합니다. 따라서 kube-apiserver가 kubelet에 접근할 때 쓰는 클라이언트 인증서(`--kubelet-client-certificate`)의 사용자에게도 `nodes/proxy` 같은 하위 리소스 권한이 있어야 `kubectl logs`, `kubectl exec`가 동작합니다. 이런 권한을 묶은 기본 클러스터 롤이 `system:kubelet-api-admin`이며, kubeadm 클러스터는 이 인증서에 필요한 권한이 기본으로 주어져 있습니다.

## 읽기 전용 포트(10255)와 메트릭

- 읽기 전용 HTTP 엔드포인트(10255)는 예전에 인증 없이 메트릭과 Pod 정보를 노출했습니다. 활성화되어 있으면 인증되지 않은 사용자가 민감한 정보를 가져갈 수 있습니다.
- `--read-only-port` 플래그나 KubeletConfiguration의 `readOnlyPort`로 이 서비스를 제어합니다. `0`으로 설정하면 읽기 전용 엔드포인트가 비활성화됩니다.

예시: 인증 없는 메트릭 접근 (읽기 전용 포트가 활성화된 경우)

```bash
$ curl -s http://localhost:10255/metrics | head -n 20
# HELP apiserver_audit_event_total [ALPHA] Counter of audit events generated and sent to the audit backend.
# TYPE apiserver_audit_event_total counter
apiserver_audit_event_total 0
# TYPE apiserver_client_certificate_expiration_seconds histogram
apiserver_client_certificate_expiration_seconds_bucket{le="0"} 0
apiserver_client_certificate_expiration_seconds_bucket{le="1800"} 0
...
```

읽기 전용 엔드포인트 비활성화 (권장):

```bash
ExecStart=/usr/local/bin/kubelet \
  ...
  --read-only-port=0
  ...
```

또는 kubelet 구성 파일에서:

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
readOnlyPort: 0
```

참고: 외부 `KubeletConfiguration` 파일을 사용하면 일부 필드의 기본값이 레거시 플래그 기본값과 다를 수 있습니다. 항상 각 노드에서 실제 적용된 구성을 확인하세요.

> **참고:** 같은 설정이라도 플래그와 구성 파일의 기본값이 다릅니다. 시험에서는 `/var/lib/kubelet/config.yaml`에서 값이 명시되어 있는지, 그리고 ExecStart 플래그로 덮어쓰고 있지 않은지 모두 확인해야 합니다.
>
> | 설정           | 플래그 기본값                          | KubeletConfiguration(v1beta1) 기본값      |
> | -------------- | -------------------------------------- | ----------------------------------------- |
> | 익명 인증      | `--anonymous-auth=true`                | `authentication.anonymous.enabled: false` |
> | 웹훅 토큰 인증 | `--authentication-token-webhook=false` | `authentication.webhook.enabled: true`    |
> | 인가 모드      | `--authorization-mode=AlwaysAllow`     | `authorization.mode: Webhook`             |
> | 읽기 전용 포트 | `--read-only-port=10255`               | `readOnlyPort: 0`                         |

## 모범 사례 요약

- 익명 접근 비활성화: `--anonymous-auth=false` 또는 `authentication.anonymous.enabled: false`.
- 인증서 기반 인증(`--client-ca-file` / `authentication.x509.clientCAFile`) 또는 관리형 토큰/웹훅 방식을 사용합니다.
- kube-apiserver가 kubelet과 통신해야 한다면 kubelet 클라이언트 인증서/키(`--kubelet-client-certificate`, `--kubelet-client-key`)를 kube-apiserver에 설정합니다.
- 웹훅 인가(`--authorization-mode=Webhook`)를 활성화해 kube-apiserver가 kubelet 요청에 RBAC를 적용하도록 합니다.
- 읽기 전용 포트를 비활성화(`--read-only-port=0` 또는 `readOnlyPort: 0`)해 인증 없는 데이터 접근을 막습니다.
- kubelet 설정은 `KubeletConfiguration` 파일로 중앙화하고, 도구(kubeadm, 구성 관리 도구)로 일관되게 배포·유지합니다.

모범 사례: kubelet 설정은 외부 `KubeletConfiguration` 파일로 관리하고, 강력한 인증(인증서 기반 또는 토큰 웹훅)과 웹훅 인가(RBAC)를 사용하며, 익명 접근과 읽기 전용 포트를 비활성화해 공격 표면(Attack Surface)을 줄이세요.

지금까지 kubelet의 핵심 보안 통제 항목, 즉 kubelet이 수신하는 포트, 요청의 인증과 인가 방식, 위험한 기본값을 끄는 방법, 노드에서 실제 적용된 구성을 확인하는 방법을 살펴봤습니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Kubelet 구성 파일(Kubelet Configuration)](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)

---

# Kubectl Proxy와 Port Forward

이 글에서는 kubectl proxy와 port-forward 명령으로 Kubernetes API 서버(API Server)와 클러스터 내부 서비스에 안전하게 접근하는 방법을 자세히 살펴봅니다. 이 도구들은 kubeconfig 파일을 활용해 인증을 자동으로 처리하므로, 자격 증명(Credential)을 직접 지정하지 않고도 클러스터 리소스에 접근할 수 있습니다.

kubectl을 실행할 때는 명령에 인증 정보를 넣을 필요가 없습니다. kubeconfig 파일에 필요한 자격 증명이 들어 있어서, 컨트롤 플레인(Control Plane) 호스트에서든 원격 워크스테이션에서든 kubectl이 클러스터의 API 서버에 연결할 수 있습니다.

예를 들어 로컬 머신이나 실습 환경에서 다음 명령을 실행하면 이런 출력이 나옵니다.

```bash
kubectl get nodes
NAME    STATUS   ROLES                  AGE   VERSION
master  Ready    control-plane,master   25h   v1.20.1
worker  Ready    <none>                 25h   v1.20.1
```

Kubernetes 클러스터는 VM, 사설 서버, 퍼블릭 클라우드에 있을 수도 있고 관리형 Kubernetes 서비스(Managed Kubernetes Service)로 제공될 수도 있습니다. 어떤 경우든 kubeconfig 파일에 저장된 자격 증명으로 로컬에서 kubectl로 관리할 수 있습니다.

Kubernetes API 서버와 직접 상호작용하는 또 다른 방법은 6443 포트로 curl을 사용하는 것입니다. 예를 들어 다음을 실행하면:

```bash
curl http://<kube-api-server-ip>:6443 -k
```

다음과 같은 응답을 받습니다.

```json
{
  "kind": "Status",
  "apiVersion": "v1",
  "metadata": {},
  "status": "Failure",
  "message": "forbidden: User \"system:anonymous\" cannot get path \"/\"",
  "reason": "Forbidden",
  "details": {},
  "code": 403
}
```

curl 명령에 인증 정보를 넣지 않았기 때문에 Kubernetes API가 Forbidden 상태를 반환합니다. 서비스에 접근할 때는 항상 올바른 자격 증명을 사용해야 합니다.

> **참고:** API 그룹 글에서 정리했듯이 6443 포트는 HTTPS만 받으므로 `https://<kube-api-server-ip>:6443`으로 요청해야 위 응답이 나옵니다. 반면 아래의 `kubectl proxy`(8001)는 평문 HTTP이므로 `-k` 옵션은 의미가 없습니다.

## Kubectl Proxy 사용

kubectl proxy 명령을 쓰면 자격 증명을 직접 관리하지 않고도 API 서버에 간단히 접근할 수 있습니다. 기본적으로 8001 포트에 로컬 프록시 서비스를 띄우고, kubeconfig 파일에 지정된 클라이언트 자격 증명과 인증서를 자동으로 사용합니다.

프록시를 시작하려면 다음을 실행합니다.

```bash
kubectl proxy
```

프록시가 실행 중임을 알리는 출력이 나옵니다.

```bash
Starting to serve on 127.0.0.1:8001
```

이제 프록시를 통해 API 서버의 엔드포인트를 조회할 수 있습니다. 예를 들어:

```bash
curl http://localhost:8001 -k
```

이 명령은 사용 가능한 모든 API 경로 목록을 반환합니다.

```json
{
  "paths": [
    "/api",
    "/api/v1",
    "/apis",
    "/apis/",
    "/healthz",
    "/logs",
    "/metrics",
    "/openapi/v2",
    "/swagger-2.0.0.json"
  ]
}
```

이 구성에서 로컬 프록시는 kubeconfig 파일의 자격 증명으로 Kubernetes API 서버에 요청을 전달합니다. 프록시가 루프백 주소(Loopback Address, 127.0.0.1)에 바인딩되므로 로컬 머신에서만 접근할 수 있습니다.

> **참고 (보안):** kubectl proxy에 도달한 요청은 **kubeconfig 사용자의 권한(예: cluster-admin)으로** API 서버에 전달됩니다. 그래서 `kubectl proxy --address=0.0.0.0 --accept-hosts='.*'`처럼 외부 인터페이스에 열면, 그 포트에 접근할 수 있는 누구나 인증 없이 관리자 권한으로 클러스터를 조작할 수 있게 됩니다. 프록시는 기본값(127.0.0.1)으로만 띄우고, 쓰고 나면 바로 종료하세요.

## Kubectl Proxy로 클러스터 서비스 접근

kubectl proxy로 클러스터에 배포된 서비스에도 접근할 수 있습니다. 예를 들어 default 네임스페이스(Namespace)에 ClusterIP 타입의 Nginx 서비스가 있다고 합시다. NodePort나 LoadBalancer로 외부에 노출되지 않았더라도, 프록시를 통해 적절한 URL을 구성하면 로컬에서 접근할 수 있습니다.

```bash
curl http://localhost:8001/api/v1/namespaces/default/services/nginx/proxy/
```

응답은 다음과 같은 HTML 페이지일 수 있습니다.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Welcome to nginx!</title>
    <style>
      body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to nginx!</h1>
    <p>
      If you see this page, the nginx web server is successfully installed and
      working. Further configuration is required.
    </p>
    <p>
      For online documentation and support please refer to
      <a href="http://nginx.org/">nginx.org</a>.<br />
      Commercial support is available at
      <a href="http://nginx.com/">nginx.com</a>.
    </p>
    <p><em>Thank you for using nginx.</em></p>
  </body>
</html>
```

이 방식을 쓰면 서비스가 마치 로컬 머신에서 직접 실행되는 것처럼 보입니다.

> **참고:** URL 형식은 `/api/v1/namespaces/<네임스페이스>/services/[<스킴>:]<서비스 이름>[:<포트 이름>]/proxy/<경로>`입니다. 서비스 포트가 여러 개라면 `services/nginx:http/proxy/`처럼 포트 이름을 붙입니다. 이 경로로 접근하려면 kubeconfig 사용자에게 `services/proxy` 하위 리소스 권한이 있어야 합니다.

## 포트 포워딩으로 클러스터 서비스 접근

프록시 외에도 포트 포워딩(Port Forwarding)을 사용하면 로컬 포트를 클러스터의 서비스, Pod 등 리소스의 포트에 직접 매핑할 수 있습니다. 원격에서 실행 중인 애플리케이션을 테스트할 때 특히 유용합니다.

예를 들어 로컬 28080 포트의 트래픽을 Nginx 서비스의 80 포트로 전달하려면 다음을 실행합니다.

```bash
kubectl port-forward service/nginx 28080:80
```

포트 포워딩이 연결되면 다음과 같이 서비스에 접근합니다.

```bash
curl http://localhost:28080/
```

Nginx 환영 페이지가 보이면 포워딩이 정상적으로 동작하는 것입니다.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Welcome to nginx!</title>
    <style>
      body {
        width: 35em;
        margin: 0 auto;
        font-family: Tahoma, Verdana, Arial, sans-serif;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to nginx!</h1>
    <p>If you see this page, the nginx web server is successfully installed</p>
  </body>
</html>
```

포트 포워딩은 원격 클러스터를 다룰 때 매우 유용하며, 서비스가 로컬에서 실행되는 것처럼 직접적이고 안전하게 접근할 수 있게 해 줍니다.

> **참고:**
>
> - `service/nginx`를 지정해도 실제로는 서비스가 선택한 **Pod 하나**로 연결됩니다(로드 밸런싱 없음). 그 Pod가 재시작되면 포워딩이 끊깁니다.
> - 트래픽은 API 서버 → kubelet(10250) 경로로 터널링되므로, 사용자에게 `pods/portforward` 하위 리소스에 대한 `create` 권한이 있어야 합니다.
> - 기본적으로 127.0.0.1에만 바인딩됩니다. `--address 0.0.0.0`을 주면 외부에서도 접근 가능해지므로 내부 전용 서비스를 의도치 않게 노출할 수 있습니다.

## 요약

이 글에서는 Kubernetes 클러스터와 상호작용하는 두 가지 기본 기법을 살펴봤습니다.

1. kubectl proxy로 인증 정보를 직접 넣지 않고 Kubernetes API 서버와 내부 서비스에 접근하기
2. kubectl port-forward로 로컬 포트를 클러스터 서비스에 매핑해 원격 리소스에 로컬에서 접근하기

kubectl proxy와 포트 포워딩을 활용하면 원격 클러스터 관리가 간편해지고, 진단 작업과 내부 서비스 접근을 안전하게 수행할 수 있습니다. 이 기법들을 익히면 서비스를 외부에 노출하지 않고도 클러스터를 효율적으로 관리하고 안전하게 문제를 해결하거나 테스트할 수 있습니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Kubernetes 기본 개념(Kubernetes Basics)](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)

---

# 배포 전 플랫폼 바이너리 검증 (Verify Platform Binaries Before Deploying)

이 강의에서는 Kubernetes 클러스터를 배포하기 전에 플랫폼 바이너리(Platform Binary)를 검증하는 방법을 배웁니다. 바이너리 검증은 인터넷으로 내려받는 동안 파일이 변조되지 않았음을 확인하는 중요한 보안 단계입니다.

Kubernetes 플랫폼 바이너리는 [Kubernetes GitHub 릴리스 페이지](https://github.com/kubernetes/kubernetes/releases)에서 받을 수 있습니다.

![Kubernetes v1.20.0 릴리스 노트. 다운로드 링크와 파일 및 클라이언트 바이너리의 SHA512 해시가 표시됨](https://kodekloud.com/kk-media/image/upload/v1752871616/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Verify-platform-binaries-before-deploying/frame_10.jpg)

인터넷에서 바이너리를 내려받으면 시스템이 위험에 노출될 수 있습니다. 네트워크에 접근할 수 있는 공격자가 다운로드 요청을 가로채 정상 파일을 악성 파일로 바꿔치기할 수 있기 때문입니다. 모든 파일은 고유한 체크섬(Checksum)을 가지므로, 아주 조금만 수정되어도 완전히 다른 해시(Hash)가 나옵니다.

## Kubernetes 바이너리 무결성 검증 단계

1. **바이너리 다운로드**\
   아래 예시처럼 `curl`로 Kubernetes 바이너리를 내려받습니다.

   ```bash
   curl https://dl.k8s.io/v1.20.0/kubernetes.tar.gz -L -o kubernetes.tar.gz
   ```

2. **체크섬 생성**\
   다운로드 후 체크섬 유틸리티로 바이너리 파일의 체크섬을 생성하고, 릴리스 페이지에 게시된 해시와 비교합니다.

   운영체제에 따라 다음 두 명령 중 하나를 사용합니다.
   - **macOS와 Linux (shasum 사용):**

     ```bash
     shasum -a 512 kubernetes.tar.gz
     ```

   - **Linux (sha512sum 사용):**

     ```bash
     sha512sum kubernetes.tar.gz
     ```

선택한 체크섬 명령의 출력이 릴리스 페이지의 해시와 정확히 일치하는지 확인하세요. 일치하지 않으면 파일이 변조되었을 수 있습니다.

## 명령 비교표

| 운영체제    | 명령 예시                         | 설명                                     |
| ----------- | --------------------------------- | ---------------------------------------- |
| macOS       | `shasum -a 512 kubernetes.tar.gz` | SHA-512 체크섬으로 파일 무결성 검증      |
| Linux       | `sha512sum kubernetes.tar.gz`     | 512비트 해시를 생성하는 대안 명령        |
| Linux/macOS | `shasum -a 512 kubernetes.tar.gz` | 여러 시스템에서 공통으로 쓸 수 있는 명령 |

이 강의에서는 보안 조치로서 Kubernetes 바이너리를 내려받고 검증하는 과정을 살펴봤습니다. 이후 배포 단계는 다음 강의에서 다룹니다.

> **참고:** 최근 릴리스는 릴리스 노트에 해시를 나열하는 대신 바이너리마다 `.sha256`/`.sha512` 파일을 함께 제공합니다. 눈으로 비교하기보다 `--check`로 자동 비교하는 편이 안전합니다(파일명 앞 공백은 **두 칸**).
>
> ```bash
> VER=v1.31.0
> curl -LO https://dl.k8s.io/$VER/bin/linux/amd64/kubectl
> curl -LO https://dl.k8s.io/$VER/bin/linux/amd64/kubectl.sha256
> echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
> # kubectl: OK
> ```
>
> 시험에서는 노드에 설치된 바이너리(`kubelet`, `kube-apiserver` 등)가 공식 릴리스와 일치하는지 확인하고, 일치하지 않는 파일을 삭제하라는 형태로 나올 수 있습니다. 이때는 먼저 `kubelet --version`으로 버전을 확인한 뒤, 같은 버전의 릴리스(`kubernetes-server-linux-amd64.tar.gz` 등)를 받아 압축을 풀고 `sha512sum`으로 두 파일의 해시를 나란히 비교합니다.
>
> v1.26부터는 릴리스 아티팩트에 cosign 서명도 제공되어, 해시뿐 아니라 서명 검증으로 출처까지 확인할 수 있습니다.

Kubernetes 보안 관련 자세한 내용은 [Kubernetes 공식 문서](https://kubernetes.io/docs/)를 참고하세요.

---

# Kubernetes 릴리스 (Kubernetes Releases)

이 강의에서는 Kubernetes가 릴리스를 관리하는 방식, 클러스터에서 실행 중인 버전을 확인하는 방법, 버전 번호의 의미, 그리고 호환성 정보와 릴리스 노트(Release Notes)를 찾는 곳을 다룹니다.

## 클러스터 버전 확인

각 노드가 보고하는 Kubernetes 버전을 보려면 다음 명령을 실행합니다.

```bash
kubectl get nodes
```

출력 예시:

```bash
$ kubectl get nodes
NAME           STATUS   ROLES           AGE   VERSION
controlplane   Ready    control-plane   14m   v1.33.0
node01         Ready    <none>          13m   v1.33.0
```

각 노드가 실행 중인 Kubernetes 버전이 표시됩니다. 업그레이드를 계획하기 전에 이 명령으로 컨트롤 플레인(Control Plane)과 워커 노드(Worker Node)의 버전을 확인하세요.

## 시맨틱 버저닝 (Semantic Versioning, SemVer)

Kubernetes는 `vMAJOR.MINOR.PATCH` 형식의 시맨틱 버저닝을 사용합니다. 각 부분의 의미는 다음과 같습니다.

| 부분          | 의미                                  | 비고                                                                |
| ------------- | ------------------------------------- | ------------------------------------------------------------------- |
| 메이저(Major) | 호환성이 깨지는 변경(Breaking Change) | Kubernetes에서는 매우 드묾. 지금까지 1.x 번호를 유지하고 있음       |
| 마이너(Minor) | 새 기능과 기능 추가                   | 보통 약 3개월마다 릴리스. API 추가와 기능 게이트(Feature Gate) 포함 |
| 패치(Patch)   | 버그 수정과 보안 패치                 | 자주 릴리스됨. 치명적 버그와 CVE 수정에 사용                        |

![시맨틱 버전 "v1.33.0"의 세 부분을 MAJOR, MINOR(기능), PATCH(버그 수정)로 표시한 인포그래픽](https://mintcdn.com/kodekloud-c4ac6d9a/WWXuSSf_CvRt0mlY/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubernetes-Releases/semver-v1-33-0-infographic.jpg?fit=max&auto=format&n=WWXuSSf_CvRt0mlY&q=85&s=c050e9ff46cd2380335fa229e3d55b90)

## 릴리스 주기와 이력

Kubernetes는 정해진 릴리스 주기(Release Cadence)를 따릅니다.

- 마이너 릴리스는 새 기능을 도입하며 보통 몇 달 간격으로 나옵니다.
- 패치 릴리스는 버그와 보안 문제를 수정하며 더 자주 나옵니다.
- 프로젝트는 2015년 7월 v1.0으로 시작해 v1.20(2020년) 등을 거쳐 2025년 4월 v1.33에 이르렀습니다.

Kubernetes는 기능 성숙도를 관리하기 위해 안정화 이전 단계를 둡니다.

| 단계              | 의미               | 일반적인 동작                                                                 |
| ----------------- | ------------------ | ----------------------------------------------------------------------------- |
| 알파(Alpha)       | 초기 기능 미리보기 | 보통 기본적으로 비활성화됨. 실험적이며 변경되거나 제거될 수 있음              |
| 베타(Beta)        | 폭넓은 테스트      | 더 많이 검증되었고 기본적으로 활성화되는 경우가 많음. 넓은 범위의 검증이 목적 |
| 안정(Stable) / GA | 프로덕션 사용 가능 | 베타에서 안정 단계로 승격되어 완전히 지원됨                                   |

전체 릴리스 노트와 과거 버전은 공식 Kubernetes 릴리스 페이지에서 볼 수 있습니다.

- [Kubernetes 릴리스 (웹사이트)](https://kubernetes.io/releases/)
- [Kubernetes GitHub 릴리스](https://github.com/kubernetes/kubernetes/releases)

![Kubernetes "Release History" 웹페이지 스크린샷. 1.33, 1.32 버전 정보와 강조된 GitHub 릴리스 URL이 표시됨](https://mintcdn.com/kodekloud-c4ac6d9a/WWXuSSf_CvRt0mlY/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubernetes-Releases/kubernetes-release-history-github-screenshot.jpg?fit=max&auto=format&n=WWXuSSf_CvRt0mlY&q=85&s=5e8b8a59b4c6d3a68169334fba1d1cec)

## 릴리스 아티팩트와 컴포넌트 호환성

릴리스 tarball(예: `kubernetes.tar.gz`)을 내려받아 압축을 풀면, 보통 해당 Kubernetes 릴리스로 빌드된 컨트롤 플레인 바이너리가 들어 있습니다.

- `kube-apiserver`
- `kube-controller-manager`
- `kube-scheduler`
- `kubectl` (클라이언트 유틸리티)

참고: Kubernetes와 함께 쓰는 일부 컴포넌트는 별도 프로젝트로, 버전을 독립적으로 관리합니다. 예를 들면 다음과 같습니다.

- etcd 클러스터 (스토리지 백엔드)
- CoreDNS (클러스터 DNS)

이런 컴포넌트의 지원 버전은 Kubernetes 릴리스마다 다르며, 호환성 정보는 각 릴리스의 릴리스 노트에 게시됩니다.

업그레이드하기 전에 항상 Kubernetes 릴리스 노트에서 호환성과 업그레이드 절차를 확인하세요. 공식 릴리스 목록: [https://kubernetes.io/releases/](https://kubernetes.io/releases/)

## 업그레이드 계획과 버전 관리

- `kubectl get nodes`와 `kubectl version`으로 컨트롤 플레인과 노드 버전을 확인합니다.
- 릴리스 노트에서 필요한 컴포넌트 버전(etcd, CoreDNS)과 지원 중단(Deprecation), API 제거 사항을 확인합니다.
- 문서화된 업그레이드 경로를 따릅니다. 컨트롤 플레인 컴포넌트를 먼저 업그레이드한 뒤 워커 노드를 업그레이드합니다.
- 프로덕션에 적용하기 전에 스테이징(Staging) 환경에서 업그레이드를 테스트합니다.

업그레이드 계획과 컨트롤 플레인·노드 간 컴포넌트 버전 관리 모범 사례는 이후 섹션에서 다룹니다.

![컨트롤 플레인과 노드 도구(kube-apiserver, controller-manager, kube-scheduler, kubelet, kube-proxy, kubectl)를 버전 자리표시자와 함께 보여주고, etcd 클러스터와 CoreDNS 버전을 별도로 표시한 다이어그램](https://mintcdn.com/kodekloud-c4ac6d9a/WWXuSSf_CvRt0mlY/images/Certified-Kubernetes-Security-Specialist-CKS/Cluster-Setup-and-Hardening/Kubernetes-Releases/k8s-control-plane-etcd-coredns-diagram.jpg?fit=max&auto=format&n=WWXuSSf_CvRt0mlY&q=85&s=d4f2f6c0d807e3df395be792e6c411b3)

## 참고 자료

- [Kubernetes 릴리스 노트 및 변경 로그](https://kubernetes.io/releases/)
- [Kubernetes GitHub 릴리스](https://github.com/kubernetes/kubernetes/releases)
- [시맨틱 버저닝 명세](https://semver.org/)
- [Kubernetes 공식 문서](https://kubernetes.io/docs/)

---

# 클러스터 업그레이드 절차 (Cluster Upgrade Process)

이 강의에서는 Kubernetes 클러스터를 업그레이드하는 방법을 다룹니다. etcd와 CoreDNS 같은 외부 의존성은 잠시 제외하고, 핵심 컨트롤 플레인(Control Plane) 컴포넌트를 업그레이드하는 과정을 살펴봅니다. 앞 강의에서 다룬 Kubernetes 릴리스와 컴포넌트 버전 관리 내용을 바탕으로 합니다.

![kube-apiserver, controller-manager, kube-scheduler, kubelet, kube-proxy, kubectl, ETCD 클러스터, CoreDNS 등 Kubernetes 컴포넌트와 버전을 보여주는 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871351/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Upgrade-Process/frame_20.jpg)

모든 컴포넌트가 같은 버전으로 실행될 필요는 없습니다. 다만 주 컨트롤 플레인 컴포넌트인 kube-apiserver의 버전은 다른 컴포넌트와 같거나 높아야 합니다. 컨트롤러 매니저(Controller Manager)와 스케줄러(Scheduler)는 한 마이너 버전까지, kubelet과 kube-proxy는 두 마이너 버전까지 낮을 수 있습니다. 예를 들어 kube-apiserver가 v1.10이면 컨트롤러 매니저와 스케줄러는 v1.10 또는 v1.9, kubelet과 kube-proxy는 v1.8까지 가능합니다. 하지만 어떤 컴포넌트도 kube-apiserver보다 높은 버전(예: v1.11)이면 안 됩니다.

kubectl은 예외로, apiserver보다 한 마이너 버전 높거나, 같거나, 한 마이너 버전 낮을 수 있습니다. 이렇게 허용된 버전 차이(Version Skew) 덕분에 컴포넌트를 하나씩 업그레이드하는 라이브 업그레이드가 가능합니다.

| 컴포넌트                           | 허용 버전 (kube-apiserver = X 기준) |
| ---------------------------------- | ----------------------------------- |
| kube-apiserver                     | X                                   |
| controller-manager, kube-scheduler | X, X-1                              |
| kubelet, kube-proxy                | X, X-1, X-2                         |
| kubectl                            | X+1, X, X-1                         |

Kubernetes 클러스터는 한 번에 한 마이너 버전씩 업그레이드해야 전환이 매끄럽고 다운타임(Downtime)을 최소화할 수 있습니다.

## 업그레이드 시점

클러스터가 1.10을 실행 중이고 Kubernetes가 1.11과 1.12를 릴리스했다고 가정해 봅시다. Kubernetes는 항상 최신 세 개의 마이너 버전만 지원합니다. 예를 들어 v1.12가 최신이면 1.12, 1.11, 1.10이 지원됩니다. v1.13이 릴리스되면 지원 버전은 1.13, 1.12, 1.11이 됩니다. 현재 버전이 지원 목록에서 빠지기 전에 클러스터를 새 릴리스로 업그레이드하는 것이 좋습니다.

![버전 1.10의 Kubernetes 컴포넌트(kube-apiserver, controller-manager, kube-scheduler, kubectl, kubelet, kube-proxy)와 지원 상태 변화를 보여주는 타임라인](https://kodekloud.com/kk-media/image/upload/v1752871352/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Upgrade-Process/frame_160.jpg)

1.10에서 1.13으로 바로 업그레이드하는 것은 권장되지 않습니다. 대신 1.10 → 1.11 → 1.12 → 1.13처럼 한 마이너 버전씩 업그레이드합니다. 업그레이드 절차는 클러스터 구성 방식에 따라 다릅니다. 관리형 Kubernetes 클러스터(예: Google Kubernetes Engine)는 업그레이드 과정이 간단하고, kubeadm으로 배포한 클러스터는 업그레이드 계획과 실행을 돕는 도구를 쓸 수 있습니다. 수동으로 구성한 클러스터는 모든 컴포넌트를 개별적으로 업그레이드해야 합니다.

## 컨트롤 플레인 업그레이드

마스터 노드와 워커 노드가 1.10을 실행하며 실제 애플리케이션을 서비스하는 프로덕션 클러스터를 생각해 봅시다. 업그레이드는 크게 두 단계로 나뉩니다.

1. 마스터 노드(컨트롤 플레인 컴포넌트) 업그레이드
2. 워커 노드 업그레이드

마스터 노드를 업그레이드하는 동안 컨트롤 플레인 컴포넌트(API 서버, 스케줄러, 컨트롤러 매니저)는 잠시 중단됩니다. kubectl 접근이나 새 배포 같은 관리 기능은 일시적으로 사용할 수 없지만, 워커 노드의 워크로드는 계속 사용자에게 서비스됩니다. 업그레이드 후 클러스터는 지원되는 혼합 버전 상태(예: 마스터는 v1.11, 워커는 v1.10)로 동작합니다.

### 워커 노드 업그레이드 전략

워커 노드를 업그레이드하는 전략은 여러 가지입니다.

1. **모든 워커 노드를 동시에 업그레이드:**\
   업그레이드가 끝날 때까지 파드를 사용할 수 없으므로 다운타임이 발생합니다.

![M과 W 상자 네 개와 사용자 그룹을 가리키는 화살표로 "전략 1"을 표현한 그림](https://kodekloud.com/kk-media/image/upload/v1752871353/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Upgrade-Process/frame_320.jpg)

2. **노드를 하나씩 업그레이드:**\
   워크로드가 나머지 노드로 자동 재스케줄되므로 다운타임이 최소화됩니다.

![v1.11과 v1.10 버전이 표시된 상자와 화살표로 "전략 2"를 표현한 그림](https://kodekloud.com/kk-media/image/upload/v1752871354/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Upgrade-Process/frame_360.jpg)

3. **새 워커 노드 추가:**\
   새 버전으로 노드를 배포하고 워크로드를 옮긴 뒤 기존 노드를 폐기합니다. 클라우드 환경에서 특히 효과적입니다.

![M과 W 상자 세 개와 사용자 그룹을 가리키는 화살표로 "전략 3"을 표현한 그림](https://kodekloud.com/kk-media/image/upload/v1752871355/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Cluster-Upgrade-Process/frame_400.jpg)

## kubeadm으로 업그레이드

클러스터를 1.11에서 1.13으로 업그레이드한다고 가정합니다. kubeadm은 현재 클러스터 버전, kubeadm 도구 버전, 최신 안정 Kubernetes 버전과 필요한 단계를 보여주는 업그레이드 명령을 제공해 이 과정을 단순하게 만들어 줍니다.

다음 명령으로 업그레이드를 계획합니다.

```bash
kubeadm upgrade plan
```

출력에는 다음이 포함됩니다.

- 현재 클러스터 버전
- kubeadm 도구 버전
- 현재 시리즈의 최신 버전
- 컨트롤 플레인 업그레이드 후 수동으로 업그레이드해야 하는 컴포넌트(보통 kubelet) 표

출력 예시:

```plaintext
[preflight] Running pre-flight checks.
[upgrade] Making sure the cluster is healthy:
[upgrade/config] Making sure the configuration is correct:
[upgrade] Fetching available versions to upgrade to
[upgrade/versions] Cluster version: v1.11.8
[upgrade/versions] kubeadm version: v1.11.3
[upgrade/versions] Latest version in the v1.11 series: v1.11.8

Components that must be upgraded manually after you have
upgraded the control plane with 'kubeadm upgrade apply':
COMPONENT       CURRENT   AVAILABLE
Kubelet         3 x v1.11.3 v1.13.4

Upgrade to the latest stable version:

COMPONENT           CURRENT   AVAILABLE
API Server          v1.11.8   v1.13.4
Controller Manager  v1.11.8   v1.13.4
Scheduler           v1.11.8   v1.13.4
Kube Proxy          v1.11.8   v1.13.4
CoreDNS             v1.1.3    v1.1.3
Etcd                3.2.18    N/A

You can now apply the upgrade by executing the following command:
```

진행하기 전에 kubeadm 도구 자체를 목표 버전으로 업데이트해야 합니다. kubeadm은 Kubernetes 릴리스 시리즈와 버전이 맞아야 하기 때문입니다.

한 번에 한 마이너 버전만 업그레이드할 수 있다는 점을 기억하세요. v1.11에서 v1.13으로 가려면 먼저 v1.12로 업그레이드해야 합니다. 먼저 kubeadm 도구를 업그레이드합니다.

```bash
apt-get upgrade -y kubeadm=1.12.0-00
```

그다음 컨트롤 플레인 업그레이드를 적용합니다.

```bash
kubeadm upgrade apply v1.12.0
```

성공하면 다음과 비슷한 출력이 나옵니다.

```plaintext
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.12". Enjoy!

[upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.
```

이 시점에서 컨트롤 플레인 컴포넌트는 1.12로 업그레이드되었습니다. 하지만 `kubectl get nodes`는 각 노드의 kubelet 버전을 보여주므로, 아직 업그레이드된 컨트롤 플레인 버전이 반영되지 않았을 수 있습니다.

## kubelet 업그레이드

마스터 노드에서 kubelet 프로세스가 실행 중이라면 kubelet도 업그레이드해야 합니다. kubelet 패키지를 업그레이드한 뒤 kubelet 서비스를 재시작합니다.

먼저 현재 노드 버전을 확인합니다.

```bash
kubectl get nodes
```

출력 예시:

```plaintext
NAME     STATUS   ROLES    AGE   VERSION
master   Ready    master   1d    v1.11.3
node-1   Ready    <none>   1d    v1.11.3
node-2   Ready    <none>   1d    v1.11.3
```

마스터 노드의 kubelet을 업그레이드합니다.

```bash
apt-get upgrade -y kubelet=1.12.0-00
systemctl restart kubelet
```

재시작 후 업그레이드를 확인합니다.

```bash
kubectl get nodes
```

이제 출력에 다음과 같이 반영됩니다.

```plaintext
NAME     STATUS   ROLES    AGE   VERSION
master   Ready    master   1d    v1.12.0
node-1   Ready    <none>   1d    v1.11.3
node-2   Ready    <none>   1d    v1.11.3
```

## 워커 노드 업그레이드

다운타임을 막고 워크로드가 안전하게 재스케줄되도록 워커 노드는 하나씩 업그레이드합니다.

1. **노드 드레인(Drain):**\
   노드를 드레인하면 파드가 축출(Evict)되고 노드가 스케줄 불가(Unschedulable)로 표시됩니다.

   ```bash
   kubectl drain node-1
   ```

드레인을 하면 실행 중인 애플리케이션에 영향을 주지 않고 노드를 업그레이드할 준비를 할 수 있습니다.

2. **워커 노드의 패키지 업그레이드:**\
   kubeadm과 kubelet 패키지를 모두 업그레이드합니다.

   ```bash
   apt-get upgrade -y kubeadm=1.12.0-00
   apt-get upgrade -y kubelet=1.12.0-00
   kubeadm upgrade node config --kubelet-version v1.12.0
   systemctl restart kubelet
   ```

3. **노드를 다시 스케줄 가능하게 설정:**\
   업그레이드가 끝나면 새 파드를 받을 수 있도록 노드를 다시 활성화합니다.

   ```bash
   kubectl uncordon node-1
   ```

각 워커 노드마다 이 단계를 반복합니다. 예를 들어 node-2는 다음과 같습니다.

```bash
kubectl drain node-2
apt-get upgrade -y kubeadm=1.12.0-00
apt-get upgrade -y kubelet=1.12.0-00
kubeadm upgrade node config --kubelet-version v1.12.0
systemctl restart kubelet
kubectl uncordon node-2
```

모든 노드를 업그레이드하면 클러스터 전체가 1.12로 실행됩니다. 이후 같은 절차를 반복해 1.12에서 1.13으로 업그레이드할 수 있습니다.

## 마무리

이 강의에서는 kubeadm으로 컨트롤 플레인 업그레이드를 계획하는 것부터 워커 노드를 신중하게 업그레이드하는 것까지 Kubernetes 클러스터 업그레이드의 핵심 단계를 살펴봤습니다. 한 번에 한 마이너 버전씩 업그레이드하면 클러스터를 건강하게 유지하고 애플리케이션 다운타임을 최소화할 수 있습니다.

애플리케이션이 실행 중인 실제 클러스터를 직접 업그레이드해 보면서 워크로드가 어떻게 이동해 중단을 최소화하는지 관찰해 보세요.

> **참고:** 강의 명령은 v1.12 시절 기준입니다. 현재(v1.2x 이후) 방식과 다른 점은 다음과 같습니다.
>
> - 패키지 저장소가 `pkgs.k8s.io`로 바뀌어 마이너 버전마다 저장소가 분리되어 있습니다. 업그레이드 전에 `/etc/apt/sources.list.d/kubernetes.list`의 버전(예: `v1.32` → `v1.33`)을 바꾸고 `apt-get update`를 해야 합니다. 패키지 버전 형식도 `1.33.0-1.1`처럼 바뀌었습니다(`apt-cache madison kubeadm`으로 확인).
> - 패키지가 보통 hold 상태이므로 `apt-mark unhold kubeadm` → `apt-get install -y kubeadm=<버전>` → `apt-mark hold kubeadm` 순서로 진행합니다. `apt-get upgrade` 대신 `apt-get install`을 씁니다.
> - 워커 노드에서는 `kubeadm upgrade node config --kubelet-version` 대신 `kubeadm upgrade node`를 사용합니다. 추가 컨트롤 플레인 노드도 `kubeadm upgrade node`를 씁니다(`apply`는 첫 번째 컨트롤 플레인 노드에서만).
> - kubelet 업그레이드 후 `systemctl daemon-reload && systemctl restart kubelet`을 실행합니다.
> - 컨트롤 플레인 노드의 kubelet을 업그레이드할 때도 먼저 `kubectl drain <노드> --ignore-daemonsets`로 드레인하고, 끝나면 `uncordon`합니다. 워커 노드 드레인 시에도 보통 `--ignore-daemonsets`가 필요합니다.
> - `drain`은 컨트롤 플레인(kubectl이 있는 노드)에서 실행하고, 패키지 업그레이드는 해당 노드에 ssh로 접속해 실행합니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)
- [Kubernetes 기초](https://kubernetes.io/docs/concepts/overview/what-is-kubernetes/)
- [kubeadm 업그레이드 가이드](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)

---

# 데모: 클러스터 업그레이드 (Demo Cluster Upgrade)

이 강의에서는 kubeadm을 사용해 Kubernetes 클러스터를 1.28에서 1.29로 업그레이드하는 과정을 시연합니다. 절차는 Kubernetes 공식 문서의 "Tasks → Administer Cluster → Administration with kubeadm → Upgrading kubeadm clusters"를 따릅니다. 문서에는 여러 버전 전환 경로가 있지만, 이 데모에서는 v1.28에서 최신 v1.29 릴리스로 올리는 경우에 집중합니다.

![kubeadm 클러스터 업그레이드에 관한 Kubernetes 문서 페이지. 버전별 업그레이드 경로와 추가 자료 링크가 표시됨](https://kodekloud.com/kk-media/image/upload/v1752871356/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Demo-Cluster-Upgrade/frame_50.jpg)

환경에 맞는 업그레이드 경로를 골라 안내된 명령을 따르면 됩니다. 버전이 달라도 절차는 거의 같습니다.

## 사전 작업: 패키지 저장소 업데이트

업그레이드를 시작하기 전에 공식 문서에서 패키지 저장소(Package Repository) 변경에 관한 중요 안내를 찾아 확인합니다. 예전에는 Kubernetes 패키지가 `apt.kubernetes.io`와 `yum.kubernetes.io`에서 제공되었지만, 이 레거시 저장소는 지원 중단(Deprecated)되었습니다. 이제 kubectl, kubeadm 같은 도구의 최신 버전은 `pkgs.k8s.io`에서 받아야 합니다.

![패키지 저장소 변경에 관한 Kubernetes 문서 페이지. 레거시 저장소의 지원 중단과 새 저장소 사용 권장이 강조됨](https://kodekloud.com/kk-media/image/upload/v1752871358/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Demo-Cluster-Upgrade/frame_80.jpg)

진행하기 전에 클러스터의 모든 노드에서 패키지 저장소 설정을 업데이트해야 합니다.

### 운영체제 배포판 확인

먼저 노드 구성을 확인합니다.

```bash
kubectl get nodes
```

노드 두 개(컨트롤 플레인 하나, 워커 노드 하나)로 된 클러스터에서 다음 명령으로 배포판을 확인할 수 있습니다.

```bash
cat /etc/*release
```

Ubuntu 20.04 같은 Debian 계열 배포판이면 문서의 Debian/Ubuntu 안내에 따라 패키지 저장소를 업데이트합니다.

예를 들어 처음 설정은 다음과 같은 형태입니다.

```bash
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

v1.29로 업그레이드하려면 명령의 버전을 다음과 같이 바꿉니다.

```bash
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
```

컨트롤 플레인과 워커 노드 모두에서 저장소 설정을 바꾼 뒤 패키지 목록을 갱신합니다.

```bash
sudo apt-get update
```

> **참고:** 원문 강의의 명령에는 오타가 있어 위에서 바로잡았습니다(`v1.23` → `v1.28`, URL 경로 `core/stable/` → `core:/stable:/`, `apt-key add` → `gpg --dearmor`). 실제로는 `sources.list.d/kubernetes.list` 파일의 버전만 `sed`로 바꿔도 됩니다. 기존 키링(Keyring)은 마이너 버전이 달라도 그대로 쓸 수 있습니다.
>
> ```bash
> sudo sed -i 's/v1.28/v1.29/' /etc/apt/sources.list.d/kubernetes.list
> ```

## 목표 버전 확인

1.29 시리즈에서 사용할 수 있는 최신 버전을 확인하려면 다음 명령을 사용합니다.

```bash
sudo apt update
sudo apt-cache madison kubeadm
```

출력 예시:

```plaintext
kubeadm | 1.29.3-1.1 | https://pkgs.k8s.io/core:/stable:/v1.29/deb  Packages
kubeadm | 1.29.2-1.1 | https://pkgs.k8s.io/core:/stable:/v1.29/deb  Packages
kubeadm | 1.29.1-1.1 | https://pkgs.k8s.io/core:/stable:/v1.29/deb  Packages
kubeadm | 1.29.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.29/deb  Packages
```

가장 높은 버전(예: 1.29.3-1.1)을 골라 이후 단계에서 사용합니다.

## 컨트롤 플레인 노드 업그레이드

### 1단계: kubeadm 도구 업그레이드

먼저 컨트롤 플레인 노드에서 kubeadm을 업데이트합니다. 버전 문자열은 최신 버전(예: 1.29.3-1.1)으로 바꿉니다.

```bash
sudo apt-mark unhold kubeadm && \
sudo apt-get update && \
sudo apt-get install -y kubeadm='1.29.3-1.1' && \
sudo apt-mark hold kubeadm
```

버전을 확인합니다.

```bash
kubeadm version
```

예상 출력:

```plaintext
kubeadm version: &version.Info{Major:"1", Minor:"29", GitVersion:"v1.29.3", GitCommit:"6813625b7cd706db5c7388921be03071e14a294", GitTreeState:"clean", BuildDate:"2024-03-15T00:06:16Z", GoVersion:"go1.21.8", Compiler:"gc", Platform:"linux/amd64"}
```

### 2단계: 업그레이드 계획 확인

업그레이드를 적용하기 전에 사용 가능한 업그레이드 옵션을 미리 확인합니다. 이 명령은 자동으로 업그레이드되는 컴포넌트와 수동으로 업데이트해야 하는 컴포넌트(예: kubelet)를 보여줍니다.

```bash
sudo kubeadm upgrade plan
```

출력에는 현재 클러스터가 v1.28.0이고 목표 컨트롤 플레인 버전이 v1.29.3이라고 표시됩니다. kubeadm은 보통 API 서버, 컨트롤러 매니저(Controller Manager), 스케줄러(Scheduler), kube-proxy 같은 핵심 컴포넌트를 자동으로 업그레이드하지만, kubelet은 따로 업데이트해야 합니다.

### 3단계: 업그레이드 적용

컨트롤 플레인 업그레이드를 시작합니다.

```bash
sudo kubeadm upgrade apply v1.29.3
```

인증서 갱신, 정적 파드 매니페스트(Static Pod Manifest) 업데이트, 컴포넌트 재시작이 진행되는 것을 지켜봅니다. 성공하면 다음과 비슷한 메시지가 나옵니다.

```plaintext
[upgrade/successful] SUCCESS! Your cluster was upgraded to "v1.29.3". Enjoy!
[upgrade/kubelet] Now that your control plane is upgraded, please proceed with upgrading your kubelets if you haven't already done so.
```

`kubectl get nodes`로 보이는 노드 버전은 kubelet 버전이므로, kubelet 업그레이드가 끝날 때까지는 여전히 v1.28.0으로 표시됩니다.

## 컨트롤 플레인 노드의 kubelet과 kubectl 업그레이드

### 컨트롤 플레인 노드 드레인

kubelet(컨트롤 플레인 파드 밖에서 실행됨)을 업그레이드하기 전에, 안전하게 작업할 수 있도록 컨트롤 플레인 노드를 드레인(Drain)합니다.

```bash
kubectl drain controlplane --ignore-daemonsets
```

### kubelet과 kubectl 업그레이드

목표 버전을 지정해 컨트롤 플레인 노드의 kubelet과 kubectl을 업데이트합니다.

```bash
sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && \
sudo apt-get install -y kubelet='1.29.3-1.1' kubectl='1.29.3-1.1' && \
sudo apt-mark hold kubelet kubectl
```

변경 사항을 적용하도록 kubelet 서비스를 재시작합니다.

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

노드 버전을 확인합니다.

```bash
kubectl get nodes
```

드레인 때문에 컨트롤 플레인 노드가 아직 "SchedulingDisabled"로 표시될 수 있으므로, uncordon해서 다시 스케줄 가능하게 합니다.

```bash
kubectl uncordon controlplane
```

## 워커 노드 업그레이드

각 워커 노드도 비슷한 과정으로 업그레이드합니다.

### 1단계: 워커 노드의 kubeadm 업그레이드

각 워커 노드에서 kubeadm을 업그레이드합니다.

```bash
sudo apt-mark unhold kubeadm && \
sudo apt-get update && \
sudo apt-get install -y kubeadm='1.29.3-1.1' && \
sudo apt-mark hold kubeadm
```

그다음 워커 노드의 업그레이드를 시작합니다.

```bash
sudo kubeadm upgrade node
```

> **참고:** 원문에는 "컨트롤 플레인 노드에서" 실행한다고 되어 있지만, `kubeadm upgrade node`는 **업그레이드할 워커 노드 자신에서** 실행합니다. 이 명령은 해당 노드의 로컬 kubelet 설정을 업그레이드합니다.

### 2단계: 워커 노드 드레인

kubelet을 안전하게 업그레이드하도록 워커 노드를 드레인합니다. `<node-name>`은 실제 워커 노드 이름으로 바꿉니다. 이 명령은 kubectl이 있는 컨트롤 플레인 노드에서 실행합니다.

```bash
kubectl drain <node-name> --ignore-daemonsets
```

DaemonSet이 관리하는 파드 때문에 문제가 생기면 `--ignore-daemonsets` 플래그를 제대로 붙였는지 확인하세요. 자세한 내용은 `kubectl drain --help`를 참고합니다.

### 3단계: 워커 노드의 kubelet과 kubectl 업그레이드

워커 노드에서 kubelet과 kubectl 패키지를 업그레이드합니다.

```bash
sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && \
sudo apt-get install -y kubelet='1.29.3-1.1' kubectl='1.29.3-1.1' && \
sudo apt-mark hold kubelet kubectl
```

kubelet 서비스를 재시작합니다.

```bash
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

업그레이드가 끝나면 워커 노드를 uncordon해서 스케줄을 재개합니다.

```bash
kubectl uncordon <node-name>
```

마지막으로 모든 노드가 업그레이드되었는지 확인합니다.

```bash
kubectl get nodes
```

컨트롤 플레인과 워커 노드 모두 v1.29.3으로 표시되어야 합니다.

## 요약

이 강의에서는 kubeadm으로 Kubernetes 클러스터를 업그레이드하는 과정을 자세히 살펴봤습니다. 핵심 단계는 다음과 같습니다.

1. 패키지 저장소를 `pkgs.k8s.io`로 업데이트합니다.
2. 저장소에서 사용할 수 있는 목표 버전을 확인합니다.
3. kubeadm 업데이트 → 업그레이드 적용 → kubelet과 kubectl 업데이트 순서로 컨트롤 플레인을 업그레이드합니다.
4. kubelet 업그레이드 전에 노드를 드레인하고, 끝나면 uncordon합니다.
5. 각 워커 노드에서 같은 과정을 반복합니다.

이 단계를 따르면 클러스터의 모든 컴포넌트가 제대로 업데이트되어 새 버전과의 호환성을 유지할 수 있습니다.

---

# 네트워크 정책 (Network Policy)

이 글에서는 Kubernetes 환경에서 트래픽을 관리하고 보안을 강화하는 네트워크 정책을 다룹니다. 기본적인 네트워크와 보안 개념을 먼저 살펴본 뒤 실제 예제로 넘어갑니다.

## 트래픽 흐름 이해하기

웹 애플리케이션과 데이터베이스 서버 사이의 트래픽 흐름을 간단한 예로 살펴보겠습니다. 구성 요소는 다음과 같습니다.

- **웹 서버(Web Server)**: 사용자에게 프론트엔드를 제공합니다.
- **API 서버(API Server)**: 백엔드 처리를 담당합니다.
- **데이터베이스 서버(Database Server)**: 애플리케이션 데이터를 저장합니다.

> **참고:** 여기서 API 서버는 예제 애플리케이션의 백엔드 서버이며, Kubernetes 컨트롤 플레인의 kube-apiserver가 아닙니다.

일반적인 트래픽 흐름은 다음과 같습니다.

1. 사용자가 웹 서버의 80번 포트로 요청을 보냅니다.
2. 웹 서버가 API 서버의 5000번 포트로 요청을 전달합니다.
3. API 서버가 데이터베이스 서버의 3306번 포트로 쿼리한 뒤, 응답을 사용자에게 돌려줍니다.

이 예에는 두 가지 트래픽 유형이 있습니다.

- **인그레스(Ingress)**: 들어오는 트래픽 (예: 사용자가 웹 서버로 보내는 요청)
- **이그레스(Egress)**: 나가는 트래픽 (예: 웹 서버가 API 서버를 호출하는 요청)

인그레스와 이그레스를 정의할 때는 트래픽이 시작된 방향만 봅니다. 응답 트래픽(다이어그램에서 보통 점선으로 표시)은 이 정의에서 고려하지 않습니다.

![사용자, 웹, API, 데이터베이스 사이의 인그레스와 이그레스 흐름을 포트와 함께 보여주는 네트워크 흐름 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871380/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Network-Policy/frame_80.jpg)

### 구성 요소별 트래픽

- **API 서버**
  - 웹 서버에서 5000번 포트로 들어오는 인그레스 트래픽을 받습니다.
  - 데이터베이스 서버의 3306번 포트로 이그레스 트래픽을 보냅니다.
- **데이터베이스 서버**
  - API 서버에서 3306번 포트로 들어오는 인그레스 트래픽만 받습니다.

이 구성에 필요한 규칙은 다음과 같습니다.

1. 웹 서버: 80번 포트로 들어오는 HTTP 트래픽을 허용하는 인그레스 규칙
2. 웹 서버: API 서버의 5000번 포트로 나가는 트래픽을 허용하는 이그레스 규칙
3. API 서버: 5000번 포트로 들어오는 트래픽을 허용하는 인그레스 규칙
4. API 서버: 데이터베이스 서버의 3306번 포트로 나가는 트래픽을 허용하는 이그레스 규칙
5. 데이터베이스 서버: 3306번 포트로 들어오는 트래픽을 허용하는 인그레스 규칙

![웹, API, 데이터베이스 서비스가 80, 5000, 3306번 포트로 연결된 인그레스와 이그레스 트래픽 흐름을 보여주는 그림](https://kodekloud.com/kk-media/image/upload/v1752871381/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Network-Policy/frame_120.jpg)

## Kubernetes의 네트워크 보안

Kubernetes 클러스터에서는 노드가 여러 파드(Pod)와 서비스(Service)를 호스팅하며, 각각 IP 주소를 할당받습니다. Kubernetes 네트워킹의 핵심 전제 조건 중 하나는 사용자 지정 라우트 같은 추가 설정 없이도 파드끼리 통신할 수 있어야 한다는 것입니다.

일반적으로 모든 파드는 여러 노드에 걸친 하나의 가상 사설 네트워크(Virtual Private Network)에 속하며, IP 주소, 파드 이름, 서비스를 통해 제한 없이 통신할 수 있습니다. 클러스터 안의 모든 파드와 서비스 간 트래픽을 허용하는 "모두 허용(All Allow)" 규칙이 기본값이기 때문입니다.

![클라우드 모양 안에서 여러 IP 주소를 가진 노드들이 서로 연결된 "All Allow" 네트워크 보안 개념도](https://kodekloud.com/kk-media/image/upload/v1752871382/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Network-Policy/frame_210.jpg)

### 네트워크 정책 적용

예제의 웹 서버, API 서버, 데이터베이스 서버는 각각 별도의 파드로 배포되고, 클러스터 내부 및 외부 통신을 위한 서비스를 하나씩 가집니다. 기본 설정에서는 이 파드들이 자유롭게 통신할 수 있습니다.

그런데 보안 요구 사항에 따라 프론트엔드 웹 서버가 데이터베이스 서버에 직접 접근하면 안 된다고 가정해 보겠습니다. 이때 네트워크 정책을 적용하면 데이터베이스 서버가 API 서버에서 오는 트래픽만 받도록 제한할 수 있습니다.

네트워크 정책은 파드 간 통신 방식을 정의하는 Kubernetes 오브젝트입니다. 파드를 서비스나 레플리카셋(ReplicaSet)에 연결할 때처럼 레이블(Label)과 셀렉터(Selector)로 정책을 적용할 파드를 지정합니다. 예를 들어 데이터베이스 파드에 레이블을 붙이고, API 파드에서 3306번 포트로 들어오는 인그레스 트래픽만 허용하는 정책을 정의할 수 있습니다.

![사용자가 80번 포트로 웹 파드에 접근하고, 웹 파드는 5000번 포트의 API 파드로, API 파드는 3306번 포트의 DB 파드로 연결되는 트래픽 흐름 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871383/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Network-Policy/frame_250.jpg)

다음은 데이터베이스 파드에 대한 접근을 제한하는 네트워크 정책 정의입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
      ports:
        - protocol: TCP
          port: 3306
```

이 YAML의 의미는 다음과 같습니다.

- 정책은 `role: db` 레이블이 붙은 파드에 적용됩니다.
- `policyTypes` 필드에 지정한 대로 인그레스 트래픽만 제한합니다. 파드에서 나가는 이그레스 트래픽은 제한하지 않습니다.
- 인그레스 규칙은 `name: api-pod` 레이블이 붙은 파드에서 TCP 3306번 포트로 오는 트래픽만 허용합니다.

인그레스나 이그레스 격리(Isolation)를 적용하려면 `policyTypes`에 명시해야 합니다. 명시하지 않으면 해당 방향의 트래픽은 격리되지 않습니다.

> **참고:** 원문의 설명과 달리, `policyTypes`를 아예 생략하면 `Ingress`는 항상 기본으로 적용되고 `Egress`는 `egress` 규칙이 있을 때만 적용됩니다. 혼동을 피하려면 항상 명시하는 것이 좋습니다.

다음 명령으로 정책을 적용합니다.

```bash
kubectl create -f db-policy.yaml
```

네트워크 정책은 이를 지원하는 네트워크 솔루션에서만 실제로 적용됩니다.

| 네트워크 솔루션 | 네트워크 정책 지원 |
| --------------- | ------------------ |
| Kube-router     | 지원               |
| Calico          | 지원               |
| Romana          | 지원               |
| Weave Net       | 지원               |
| Flannel         | 미지원             |

지원하지 않는 솔루션을 사용해도 정책은 오류 없이 생성되지만, 실제로 적용되지는 않습니다.

![네트워크 정책을 지원하는 Kube-router, Calico, Romana, Weave-net과 지원하지 않는 Flannel을 나열한 그림](https://kodekloud.com/kk-media/image/upload/v1752871385/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Network-Policy/frame_450.jpg)

## 요약

이 글에서는 일반적인 네트워크 환경과 Kubernetes 클러스터에서 인그레스와 이그레스 트래픽을 관리하는 방법을 중심으로 네트워크 정책의 기초를 살펴봤습니다. 네트워크 정책을 사용하면 애플리케이션 구성 요소 사이에 허가된 트래픽만 흐르게 하여 클러스터 보안을 강화할 수 있습니다.

## 참고 자료

- [Kubernetes 공식 문서](https://kubernetes.io/docs/)

---

# 네트워크 정책 작성 (Developing Network Policies)

이 강의에서는 실제 시나리오로 네트워크 정책(Network Policy)을 자세히 살펴봅니다. 웹, API, 데이터베이스 파드가 있을 때, 데이터베이스 파드가 API 파드에서 3306번 포트로 오는 트래픽만 받도록 보호하는 것이 목표입니다. 웹 파드의 트래픽은 제한 대상이 아니므로 이 정책에서는 다루지 않습니다.

기본적으로 Kubernetes는 모든 파드 간 통신을 허용합니다. 접근을 제한하기 위해 먼저 레이블(Label)과 셀렉터(Selector)로 데이터베이스 파드를 지정하는 `db-policy` 네트워크 정책을 만듭니다. 예제의 데이터베이스 파드에는 `role: db` 레이블이 있습니다. 이 레이블을 기준으로 한 파드 셀렉터(Pod Selector)로 정책을 적용하면, 명시적으로 허용하기 전까지 들어오는 모든 인그레스(Ingress) 트래픽이 차단됩니다.

다음은 API 파드가 3306번 포트로 데이터베이스에 쿼리할 수 있도록 허용하는 기본적인 인그레스 전용 정책입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
      ports:
        - protocol: TCP
          port: 3306
```

이 설정에서는 `name: api-pod` 레이블이 붙은 파드에서 오는 인그레스 트래픽만 허용합니다. 인그레스 트래픽이 허용되면 그에 대한 응답 트래픽도 자동으로 허용됩니다. 따라서 데이터베이스 파드가 직접 연결을 시작하는 경우(예: API 호출)가 아니라면 이그레스(Egress) 규칙은 필요하지 않습니다.

데이터베이스 파드가 외부로 연결을 시작해야 하고 그 트래픽을 제어하려면 별도의 이그레스 규칙을 정의해야 합니다.

## 추가 셀렉터 사용

### 네임스페이스 셀렉터 (Namespace Selector)

더 세밀한 제어가 필요한 경우도 많습니다. 예를 들어 여러 네임스페이스(dev, test, prod)에 API 파드가 있지만, prod 네임스페이스의 API 파드만 데이터베이스 파드에 연결할 수 있게 하려 한다고 가정해 보겠습니다. 이때는 인그레스 규칙에서 네임스페이스 셀렉터와 파드 셀렉터를 함께 사용합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
          namespaceSelector:
            matchLabels:
              name: prod
      ports:
        - protocol: TCP
          port: 3306
```

이 설정에서는 파드가 두 조건을 모두 만족해야 트래픽이 허용됩니다. 즉, 파드에 `name: api-pod` 레이블이 있고, 그 파드가 `name: prod` 레이블이 붙은 네임스페이스에 있어야 합니다.

1. DB와 API가 모두 prod에 있는 경우

```mermaid
flowchart LR
    subgraph PROD1["① namespace: prod"]
        API1["③ API 파드<br/>name: api-pod"]
        OTHER1["그 외 파드"]
        DB1[("② DB 파드<br/>role: db")]
    end
    API1 -->|"④ TCP 3306 허용"| DB1
    OTHER1 -.->|"차단"| DB1
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: prod # ① 정책 위치 (= DB 파드 위치)
spec:
  podSelector:
    matchLabels:
      role: db # ② 보호 대상
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod # ③ 허용할 출발지 (같은 prod 안)
      ports:
        - protocol: TCP
          port: 3306 # ④ 허용할 포트
```

2. DB는 db, API는 prod에 있는 경우

```mermaid
flowchart LR
    subgraph PROD2["④ namespace: prod"]
        API2["③ API 파드<br/>name: api-pod"]
        OTHER2["그 외 파드"]
    end
    subgraph DBNS["① namespace: db"]
        DB2[("② DB 파드<br/>role: db")]
    end
    API2 -->|"⑤ TCP 3306 허용"| DB2
    OTHER2 -.->|"차단"| DB2
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
  namespace: db # ① 정책 위치 (= DB 파드 위치)
spec:
  podSelector:
    matchLabels:
      role: db # ② 보호 대상
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod # ③ 허용할 출발지 파드
          namespaceSelector: # 앞에 "-"가 없으므로 ③ AND ④
            matchLabels:
              kubernetes.io/metadata.name: prod # ④ 출발지 네임스페이스
      ports:
        - protocol: TCP
          port: 3306 # ⑤ 허용할 포트
```

셀렉터 구조를 작성할 때는 주의해야 합니다. 파드 셀렉터와 네임스페이스 셀렉터를 각각 대시(`-`)가 붙은 별도의 목록 항목으로 나누면 OR 조건이 되어, 의도하지 않은 출처까지 허용할 수 있습니다.

```yaml
# AND: 대시가 하나 → prod 네임스페이스에 있는 api-pod만 허용
- from:
    - podSelector:
        matchLabels:
          name: api-pod
      namespaceSelector:
        matchLabels:
          name: prod

# OR: 대시가 둘 → 정책과 같은 네임스페이스의 api-pod 또는 prod 네임스페이스의 모든 파드 허용
- from:
    - podSelector:
        matchLabels:
          name: api-pod
    - namespaceSelector:
        matchLabels:
          name: prod
```

> **참고:**
>
> - `namespaceSelector` 없이 `podSelector`만 쓰면 **정책이 있는 네임스페이스의 파드**만 선택합니다.
> - `namespaceSelector`는 네임스페이스의 이름이 아니라 **레이블**과 비교합니다. `name: prod` 레이블은 자동으로 생기지 않으므로 `kubectl label namespace prod name=prod`로 직접 붙이거나, 자동으로 붙는 `kubernetes.io/metadata.name: prod` 레이블을 사용합니다.

### IP 블록 (IP Block)

백업 서버 같은 외부 리소스가 데이터베이스 파드에 접근하도록 허용해야 할 때도 있습니다. 백업 서버는 Kubernetes 클러스터 외부에 있으므로 파드 셀렉터나 네임스페이스 셀렉터를 사용할 수 없습니다. 대신 IP 블록으로 허용할 주소를 지정합니다. 백업 서버의 IP 주소가 192.168.5.10이라면 인그레스 규칙은 다음과 같습니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - ipBlock:
            cidr: 192.168.5.10/32
      ports:
        - protocol: TCP
          port: 3306
```

### 셀렉터 조합

여러 셀렉터를 하나의 항목으로 묶거나(AND 조건) 별도 항목으로 나눌 수 있습니다(OR 조건). 다음 예제는 묶은 항목과 특정 IP 블록 항목을 함께 사용합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
          namespaceSelector:
            matchLabels:
              name: prod
        - ipBlock:
            cidr: 192.168.5.10/32
      ports:
        - protocol: TCP
          port: 3306
```

이 설정에서는 prod 네임스페이스의 API 파드에서 온 트래픽이거나, 지정한 IP 블록에서 온 트래픽이면 허용됩니다.

> **참고:** 원문의 이 예제와 다음 이그레스 예제에는 인그레스의 `ports`가 `ingress`와 같은 수준으로 잘못 들여쓰기되어 있어 바로잡았습니다. `ports`는 `from`(또는 `to`)과 같은 수준에 있어야 합니다.

## 이그레스 규칙 추가

데이터베이스 파드가 외부 백업 서버로 백업을 전송하는 것처럼 직접 외부 연결을 시작해야 하는 상황을 생각해 보겠습니다. 이 트래픽은 데이터베이스 파드에서 시작되므로 이그레스 규칙이 필요합니다.

하나의 네트워크 정책에서 인그레스와 이그레스 규칙을 모두 사용하려면 `policyTypes` 배열에 `Egress`를 추가하고 `egress` 섹션을 정의합니다. 다음 예제에서는 데이터베이스 파드가 IP 블록으로 지정한 외부 백업 서버의 80번 포트로 트래픽을 보낼 수 있습니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      role: db
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              name: api-pod
          namespaceSelector:
            matchLabels:
              name: prod
        - ipBlock:
            cidr: 192.168.5.10/32
      ports:
        - protocol: TCP
          port: 3306
  egress:
    - to:
        - ipBlock:
            cidr: 192.168.5.10/32
      ports:
        - protocol: TCP
          port: 80
```

이 정책의 효과는 다음과 같습니다.

- prod 네임스페이스의 API 파드 또는 지정한 외부 IP에서 오는 트래픽만 데이터베이스 파드의 3306번 포트에 접근할 수 있습니다.
- 데이터베이스 파드에서 지정한 외부 백업 서버의 80번 포트로 나가는 연결이 허용됩니다.

> **참고:** `Egress`를 추가하면 허용하지 않은 나가는 트래픽은 DNS 조회까지 모두 차단됩니다. 파드가 서비스 이름이나 도메인으로 통신해야 한다면 DNS용 53번 포트(UDP/TCP)도 이그레스 규칙에서 허용해야 합니다.

포트 공용

- 웹 파드와 모니터링 파드가 80과 9100을 둘 다 쓸 수 있습니다.

```yaml
ingress:
  - from: # 규칙 1
      - podSelector:
          matchLabels:
            app: web
      - podSelector:
          matchLabels:
            app: prometheus
    ports:
      - protocol: TCP
        port: 80
      - protocol: TCP
        port: 9100
```

포트 분리

- 웹은 80만, Prometheus는 9100만 허용됩니다.

```yaml
ingress:
  - from: # 규칙 1
      - podSelector:
          matchLabels:
            app: web
    ports:
      - protocol: TCP
        port: 80
  - from: # 규칙 2
      - podSelector:
          matchLabels:
            app: prometheus
    ports:
      - protocol: TCP
        port: 9100
```

한쪽 규칙에만 ports가 없는 경우

```yaml
ingress:
  - from: # 규칙 1: 3306만
      - podSelector:
          matchLabels:
            name: api-pod
    ports:
      - protocol: TCP
        port: 3306
  - from: # 규칙 2: 모든 포트
      - ipBlock:
          cidr: 192.168.5.10/32
```

## 참고 자료

- [Kubernetes 네트워크 정책 공식 문서](https://kubernetes.io/docs/concepts/services-networking/network-policies/)

---

# 인그레스 (Ingress)

이 글에서는 Kubernetes 서비스(Service)를 다시 살펴보고, 클러스터 애플리케이션에 대한 외부 접근을 관리하는 핵심 구성 요소인 인그레스를 이해하고 구현하는 방법을 다룹니다.

> **참고:** 앞에서 다룬 네트워크 정책의 `ingress`는 "들어오는 트래픽"의 방향을 뜻하고, 여기서 다루는 인그레스는 외부 HTTP/HTTPS 요청을 서비스로 라우팅하는 별도의 Kubernetes 오브젝트입니다.

## 인그레스가 필요한 이유

myonlinestore.com이라는 온라인 쇼핑몰 애플리케이션을 배포한다고 가정해 보겠습니다. 먼저 애플리케이션을 Docker 이미지로 빌드하고, 디플로이먼트(Deployment)를 통해 클러스터에 파드로 배포합니다. 애플리케이션에 MySQL 데이터베이스가 필요하므로 MySQL도 파드로 배포하고, ClusterIP 서비스로 클러스터 내부에만 노출합니다.

### NodePort로 노출

외부에서 접근할 수 있도록 높은 번호의 포트(예: 38080)로 애플리케이션을 노출하는 NodePort 서비스를 만듭니다. 이제 사용자는 `http://<node-IP>:38080`으로 접근할 수 있습니다. 파드 레플리카 수를 늘려도 서비스가 트래픽을 분산해 줍니다.

> **참고:** NodePort의 기본 허용 범위는 30000~32767입니다. 예제의 38080은 이 범위를 벗어나므로, 실제로 사용하려면 kube-apiserver의 `--service-node-port-range`를 변경해야 합니다.

운영 환경에서는 보통 다음과 같은 구성이 더 필요합니다.

```mermaid
flowchart TB
    U["사용자<br/>my-online-store.com"] -->|"① 80"| P["proxy-server<br/>(클러스터 외부)"]
    subgraph K8S["쿠버네티스 클러스터"]
        S["wear-service<br/>(NodePort)"]
        W1["wear 파드"]
        W2["wear 파드"]
        W3["wear 파드"]
        S -->|"③ 분산"| W1
        S --> W2
        S --> W3
    end
    P -->|"② 노드 IP:30080"| S
```

- 사용자가 myonlinestore.com 같은 도메인 이름으로 접근하도록 DNS 서버가 노드 IP를 가리키게 설정합니다.
- 사용자가 포트 번호를 기억하지 않아도 되도록, 80번(HTTPS는 443번) 포트의 요청을 NodePort(38080)로 전달하는 프록시 서버를 둡니다.
- proxy-server : 80으로 받은 요청을 노드의 30080으로 전달 (Nginx, HAProxy, L4/L7 장비 등)
  프록시를 두는 이유
- NodePort는 기본적으로 30000~32767 범위만 쓸 수 있어 80을 바로 열 수 없습니다. 프록시가 없으면 사용자가 http://my-online-store.com:30080처럼 포트까지 입력해야 합니다. 앞에 프록시를 두면 http://my-online-store.com만으로 접속됩니다.
- DNS에 <node-ip>:30080 주소는 도입 전 모습이고, 프록시를 둔 뒤에는 DNS가 노드 IP가 아닌 **프록시 IP**를 가리켜야 합니다.

이 구성의 한계

- 서비스가 늘 때마다 NodePort와 프록시 설정을 추가해야 합니다.
- /wear, /watch 같은 경로별 분기와 SSL 인증서를 클러스터 밖에서 따로 관리해야 합니다.
- 프록시가 한 대뿐이면 단일 장애 지점이 됩니다.

```mermaid
flowchart LR
    U["사용자<br/>(하류, downstream)"] -->|"요청: 거슬러 올라감"| P["Nginx 프록시<br/>(기준점)"]
    P -->|"요청"| S["wear 서버<br/>(상류, upstream)"]
    S -.->|"응답: 흘러 내려옴"| P
    P -.->|"응답"| U
```

### LoadBalancer로 노출

Google Cloud Platform(GCP) 같은 퍼블릭 클라우드에서는 NodePort 대신 LoadBalancer 서비스를 사용할 수 있습니다. Kubernetes는 내부적으로 NodePort를 만들면서 GCP에 네트워크 로드 밸런서(Network Load Balancer) 프로비저닝을 요청합니다. GCP가 로드 밸런서에 외부 IP 주소를 할당하면, 이 주소를 DNS에 등록합니다.

### 서비스가 늘어날 때의 문제

사업이 커지면 기존 애플리케이션은 myonlinestore.com/wear에서 제공하고, 새로운 동영상 스트리밍 서비스는 myonlinestore.com/watch에서 제공하는 식으로 서비스가 늘어날 수 있습니다. 각 서비스를 별도의 디플로이먼트와 LoadBalancer 서비스로 운영하면 로드 밸런서가 여러 개가 되어 비용과 복잡도가 커집니다. 따라서 URL 경로에 따라 트래픽을 나누고 SSL 종료(SSL Termination)를 한곳에서 처리할 방법이 필요합니다.

![프록시 서버와 NodePort 서비스가 여러 "wear" 서비스로 트래픽을 전달하는 온라인 쇼핑몰 네트워크 흐름 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871359/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Ingress/frame_140.jpg)

### 인그레스의 역할

인그레스는 외부에서 접근할 수 있는 단일 URL을 제공하고, URL 경로나 호스트 이름에 따라 요청을 클러스터 안의 여러 서비스로 라우팅합니다. SSL 종료도 처리합니다. 즉, Kubernetes 오브젝트로 설정하는 7계층 로드 밸런서(Layer 7 Load Balancer)라고 볼 수 있습니다.

인그레스 컨트롤러 자체는 여전히 NodePort나 클라우드 로드 밸런서로 외부에 노출해야 합니다. 하지만 이 작업은 한 번만 하면 되고, 이후의 로드 밸런싱, 인증, SSL, URL 라우팅 설정은 모두 인그레스 컨트롤러에서 관리합니다.

인그레스가 없다면 NGINX, HAProxy, Traefik 같은 리버스 프록시를 직접 배포하고 URL 라우팅과 SSL 인증서를 일일이 설정해야 합니다. 인그레스를 사용할 때는 다음 두 가지를 Kubernetes에 배포합니다.

- **인그레스 컨트롤러(Ingress Controller)**: 실제로 트래픽을 처리하는 프록시
- **인그레스 리소스(Ingress Resource)**: Kubernetes 오브젝트로 정의하는 라우팅 규칙

![GCP 로드 밸런서로 "wear"와 "video" 서비스에 트래픽을 분산하는 온라인 쇼핑몰 로드 밸런싱 구조](https://kodekloud.com/kk-media/image/upload/v1752871360/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Ingress/frame_380.jpg)

Kubernetes에는 인그레스 컨트롤러가 기본으로 포함되어 있지 않습니다. 컨트롤러 없이 인그레스 리소스만 만들면 아무 동작도 하지 않습니다. NGINX, GCE, Contour, HAProxy, Traefik, Istio 같은 컨트롤러를 먼저 배포해야 하며, 이 강의에서는 NGINX를 예로 사용합니다.

## NGINX 인그레스 컨트롤러 배포

NGINX 인그레스 컨트롤러는 클러스터의 인그레스 리소스를 감시하다가 변경 사항에 맞춰 자신의 설정을 조정합니다. 보통 디플로이먼트로 배포합니다.

> **참고:** 원문의 YAML은 제거된 API인 `extensions/v1beta1`을 사용하므로, 아래 예제는 모두 현재 API(`apps/v1`, `networking.k8s.io/v1`)로 바꿨습니다. 컨트롤러 이미지 `0.21.0`은 원문 그대로 둔 구버전이며 최신 클러스터에서는 동작하지 않으므로, 컨트롤러 예제는 구조를 이해하는 용도로만 보세요. 커뮤니티 프로젝트인 ingress-nginx는 2026년 3월에 유지보수가 종료되었으므로, 새로 구축할 때는 다른 컨트롤러나 Gateway API를 검토하는 것이 좋습니다.

### 1단계: 기본 디플로이먼트

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress-controller
spec:
  replicas: 1
  selector:
    matchLabels:
      name: nginx-ingress
  template:
    metadata:
      labels:
        name: nginx-ingress
    spec:
      containers:
        - name: nginx-ingress-controller
          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.21.0
          args:
            - /nginx-ingress-controller
```

Kubernetes용으로 빌드된 이미지를 사용해 NGINX 인그레스 컨트롤러 레플리카를 하나 만들고, 파드에 레이블을 붙입니다.

### 2단계: 컨피그맵 연결

로그 경로나 SSL 설정 같은 설정 데이터를 컨테이너 이미지와 분리하려면 컨피그맵(ConfigMap)을 만들고 컨트롤러 인자로 참조합니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-configuration
```

```yaml
args:
  - /nginx-ingress-controller
  - --configmap=$(POD_NAMESPACE)/nginx-configuration
```

### 3단계: 환경 변수, 포트, 서비스 어카운트 추가

컨트롤러에는 파드 이름과 네임스페이스를 담은 환경 변수가 필요하고, 80번과 443번 포트도 열어야 합니다. 완성된 디플로이먼트는 다음과 같습니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-ingress-controller
spec:
  replicas: 1
  selector:
    matchLabels:
      name: nginx-ingress
  template:
    metadata:
      labels:
        name: nginx-ingress
    spec:
      serviceAccountName: nginx-ingress-serviceaccount
      containers:
        - name: nginx-ingress-controller
          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.21.0
          args:
            - /nginx-ingress-controller
            - --configmap=$(POD_NAMESPACE)/nginx-configuration
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
          ports:
            - name: http
              containerPort: 80
            - name: https
              containerPort: 443
```

컨트롤러를 외부에 노출할 NodePort 서비스를 만듭니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-ingress
spec:
  type: NodePort
  ports:
    - port: 80
      targetPort: 80
      protocol: TCP
      name: http
    - port: 443
      targetPort: 443
      protocol: TCP
      name: https
  selector:
    name: nginx-ingress
```

컨트롤러가 클러스터를 감시할 때 사용할 서비스 어카운트(ServiceAccount)를 만듭니다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nginx-ingress-serviceaccount
```

> **참고:** 서비스 어카운트는 만들기만 해서는 권한이 생기지 않습니다. 원문에는 빠져 있지만, 디플로이먼트의 `serviceAccountName`으로 연결하고(위 예제에 추가함), 인그레스, 서비스, 시크릿 등을 조회할 수 있는 롤(Role)/클러스터 롤(ClusterRole)과 바인딩도 만들어야 합니다.

정리하면 컨트롤러 배포에는 디플로이먼트, 서비스, 컨피그맵, 서비스 어카운트(및 RBAC 권한)가 함께 필요합니다. 배포가 끝나면 컨트롤러는 인그레스 리소스를 계속 감시하면서 설정을 동적으로 조정합니다.

## 인그레스 리소스 설정

인그레스 리소스는 외부 트래픽을 클러스터 안의 서비스로 보내는 라우팅 규칙을 정의합니다. 규칙은 URL 경로나 도메인 이름(호스트)을 기준으로 만들 수 있습니다.

`extensions/v1beta1`과 `networking.k8s.io/v1`은 필드 구조가 다르므로, 오래된 예제를 볼 때 주의해야 합니다.

| 이전 (`extensions/v1beta1`) | 현재 (`networking.k8s.io/v1`)                                 |
| --------------------------- | ------------------------------------------------------------- |
| `spec.backend`              | `spec.defaultBackend`                                         |
| `serviceName: wear-service` | `service.name: wear-service`                                  |
| `servicePort: 80`           | `service.port.number: 80`                                     |
| `pathType` 선택             | `pathType` 필수 (`Prefix`, `Exact`, `ImplementationSpecific`) |

### 기본 인그레스 리소스

모든 트래픽을 하나의 백엔드 서비스로 보내는 간단한 구성입니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear
spec:
  defaultBackend:
    service:
      name: wear-service
      port:
        number: 80
```

들어오는 모든 트래픽을 `wear-service`의 80번 포트로 보냅니다.

> **참고:** 클러스터에 기본 IngressClass가 없다면 `spec.ingressClassName`(예: `nginx`)으로 이 리소스를 처리할 컨트롤러를 지정해야 합니다. 아래 예제에도 똑같이 적용됩니다.

### URL 경로 기반 라우팅

`/wear`와 `/watch` 트래픽을 서로 다른 서비스로 보내려면 규칙에 경로를 각각 정의합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear-watch
spec:
  rules:
    - http:
        paths:
          - path: /wear
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
          - path: /watch
            pathType: Prefix
            backend:
              service:
                name: watch-service
                port:
                  number: 80
```

하나의 규칙이 도메인(예: myonlinestore.com)의 트래픽을 처리하고, URL 경로에 따라 알맞은 백엔드로 요청을 보냅니다. `host`를 지정하지 않았으므로 이 규칙은 모든 호스트 이름에 적용됩니다.

`kubectl create -f`로 리소스를 만든 뒤 다음 명령으로 규칙과 백엔드 설정을 확인합니다.

```bash
kubectl describe ingress ingress-wear-watch
```

### 도메인 이름 기반 라우팅

URL 경로 대신 호스트 이름으로 트래픽을 나누려면 `host` 필드를 사용해 규칙을 따로 정의합니다.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ingress-wear-watch
spec:
  rules:
    - host: wear.my-online-store.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: wear-service
                port:
                  number: 80
    - host: watch.my-online-store.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: watch-service
                port:
                  number: 80
```

`wear.my-online-store.com` 트래픽은 `wear-service`로, `watch.my-online-store.com` 트래픽은 `watch-service`로 전달됩니다. 필요하면 호스트마다 경로를 여러 개 설정할 수도 있습니다.

### 기본 백엔드 (Default Backend)

사용자가 어떤 규칙과도 일치하지 않는 URL(예: myonlinestore.com/listen)에 접근할 때를 대비해, 사용자 지정 404 페이지나 메시지를 보여주는 기본 백엔드를 지정할 수 있습니다.

## 요약

인그레스는 외부 접근을 한곳에서 간단하게 관리하는 방법을 제공합니다. 호스트나 URL 기반 라우팅과 SSL 종료를 처리하고, 여러 로드 밸런서를 관리하는 복잡함을 줄여 줍니다. 컨트롤러와 리소스를 Kubernetes 오브젝트로 정의하므로 배포, 유지보수, 확장도 쉬워집니다.

![Google Cloud Platform에서 "wear"와 "video" 서비스로 로드 밸런싱하는 인그레스 아키텍처](https://kodekloud.com/kk-media/image/upload/v1752871361/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Ingress/frame_440.jpg)

이 글에서는 인그레스를 설정하는 두 가지 방식을 비교했습니다.

- **URL로 분리**: 하나의 규칙 안에 여러 경로를 정의합니다.
- **도메인 이름으로 분리**: 호스트마다 별도의 규칙을 정의합니다.

![온라인 쇼핑몰의 "wear", "watch", "returns", "support" URL 경로와 규칙을 보여주는 다이어그램](https://kodekloud.com/kk-media/image/upload/v1752871362/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Ingress/frame_1000.jpg)

!["/wear", "/watch", "/support" 같은 경로를 규칙별로 분류해 URL별 인그레스 리소스 규칙을 정리한 그림](https://kodekloud.com/kk-media/image/upload/v1752871363/notes-assets/images/Certified-Kubernetes-Security-Specialist-CKS-Ingress/frame_1030.jpg)

# Ingress rewrite-target (NGINX Ingress Controller)

## 한 줄 요약

사용자가 입력한 경로(`/watch`)를 백엔드 앱이 아는 경로(`/`)로 바꿔서 전달하는 옵션

## 왜 필요한가

- `/watch`, `/wear`는 **Ingress에서 앱을 구분하려고 만든 경로**이다.
- 앱 자체는 `/`에서만 페이지를 제공하고 `/watch`, `/wear`는 모른다.
- 경로를 그대로 넘기면 앱이 `404 Not Found`를 반환한다.

| 사용자 요청 | rewrite 없음                | rewrite 있음            |
| ----------- | --------------------------- | ----------------------- |
| `/watch`    | `watch-service/watch` → 404 | `watch-service/` → 정상 |
| `/wear`     | `wear-service/wear` → 404   | `wear-service/` → 정상  |

```mermaid
flowchart LR
    U["사용자"] -->|"/watch"| I["Ingress Controller<br/>rewrite-target: /"]
    U -->|"/wear"| I
    I -->|"/"| A["watch-service"]
    I -->|"/"| B["wear-service"]
```

## 방법 1. 고정 경로로 변경

`/pay`로 들어온 요청을 `/`로 전달

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: test-ingress
  namespace: critical-space
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - http:
        paths:
          - path: /pay
            pathType: Prefix
            backend:
              service:
                name: pay-service
                port:
                  number: 8282
```

> [!warning] 하위 경로가 사라짐
> 일치한 부분만이 아니라 경로 전체가 `/`로 바뀐다.
> `/pay/card/1` → `/`

## 방법 2. 하위 경로 유지 (정규식)

`/something` 뒤의 경로를 살려서 전달

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: rewrite
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  rules:
    - host: rewrite.bar.com
      http:
        paths:
          - path: /something(/|$)(.*)
            pathType: ImplementationSpecific
            backend:
              service:
                name: http-svc
                port:
                  number: 80
```

- `$1` = `(/|$)` : `/` 또는 경로의 끝
- `$2` = `(.*)` : 그 뒤의 나머지 경로

| 사용자 요청      | 앱에 전달되는 경로 |
| ---------------- | ------------------ |
| `/something`     | `/`                |
| `/something/`    | `/`                |
| `/something/new` | `/new`             |

## 어떤 방법을 쓸까

| 상황                                         | 선택   |
| -------------------------------------------- | ------ |
| 앱이 `/` 페이지 하나만 제공                  | 방법 1 |
| 앱에 하위 경로(`/card/1`, `/css/...`)가 있음 | 방법 2 |

## 주의할 점

- annotation은 **Ingress 리소스 전체**에 적용된다. 경로마다 다르게 하려면 Ingress를 나눈다.
- `nginx.ingress.kubernetes.io/...`는 NGINX Ingress Controller 전용이다. 다른 컨트롤러에서는 동작하지 않는다.
- 정규식 경로에는 `pathType: ImplementationSpecific`을 쓴다.

## 참고

- [NGINX Ingress 예제](https://kubernetes.github.io/ingress-nginx/examples/)
- [Rewrite 예제](https://kubernetes.github.io/ingress-nginx/examples/rewrite/)

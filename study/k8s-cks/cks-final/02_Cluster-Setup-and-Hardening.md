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
   >   expirationSeconds: 86400  # 1일
   >   usages:
   >   - client auth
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
- name: my-kube-playground  # (값 생략…)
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

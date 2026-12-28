# 클라우드에 내 작업 공간 만들고 AI 붙여 보기

AWS에 시험용 서버 한 대를 만들어 웹 서버와 AI API를 실행해 보고, 만든 자원을 모두 지운 뒤 지워졌는지까지 확인하는 과제의 **요구사항 정의서(PRD) 겸 실행 안내서**입니다. 필수 요구사항과 보너스 과제를 모두 다룹니다.

**제출 문서**

- [자원 점검 및 정리 체크리스트](docs/cleanup-checklist.md)
- [실행 기록](docs/run-log.md)
- [오류 및 조치 기록](docs/troubleshooting.md)

**목차**

1. [이 문서 사용법](#1-이-문서-사용법)
2. [개요](#2-개요)
3. [이 과제에서 정한 것](#3-이-과제에서-정한-것)
4. [먼저 알아 둘 용어](#4-먼저-알아-둘-용어)
5. [요구사항과 완료 기준](#5-요구사항과-완료-기준)
6. [전체 진행 순서](#6-전체-진행-순서)
7. [단계별 실행 안내](#7-단계별-실행-안내)
8. [오류가 났을 때](#8-오류가-났을-때)
9. [제출 문서 양식](#9-제출-문서-양식)
10. [스스로 설명해 보기](#10-스스로-설명해-보기)

---

## 1. 이 문서 사용법

1. [6장](#6-전체-진행-순서)의 순서대로 STEP 0부터 진행합니다. 순서를 바꾸면 기록할 값이 사라지는 단계가 있습니다.
2. 각 단계는 **할 일 → 확인 → 기록** 순서입니다. "확인"이 맞아야 다음으로 넘어갑니다.
3. 막히면 단계 번호와 함께 질문합니다. 예: `STEP 2-5를 하는 중인데 이런 메시지가 나왔어: (메시지 원문)`
4. 질문할 때 **API 키, 비밀번호, 키 파일(.pem) 내용은 절대 붙여 넣지 않습니다.**

### 명령어를 입력하는 곳은 세 군데

초보자가 가장 많이 헷갈리는 부분입니다. 모든 명령어 앞에 입력할 곳을 표시했습니다.

| 표시 | 어디인가 | 어떻게 여나 | 알아보는 법 |
|---|---|---|---|
| **[내 PC]** | 내 컴퓨터의 터미널 | Windows는 PowerShell, Mac은 터미널 | `PS C:\Users\...>` 처럼 시작 |
| **[CloudShell]** | AWS 웹사이트 안의 터미널 | AWS 콘솔 위쪽의 `>_` 아이콘 | `~ $` 처럼 시작 |
| **[서버]** | 내가 만든 EC2 서버 안 | [내 PC]에서 SSH로 접속 | `ubuntu@ip-172-31-...:~$` 처럼 시작 |

`< >`로 감싼 부분은 내 값으로 바꿉니다. 이때 `<`와 `>`도 함께 지웁니다.

### 지켜야 할 작성 규칙

- 명령어와 출력은 스크린샷이 아니라 **글자 그대로 복사**해 코드 블록에 붙입니다.
- 출력과 오류 메시지는 **내 환경에서 직접 실행해 얻은 것**만 적습니다.
- 아래에서 **직접 작성** 표시가 있는 항목은 AI의 문장을 옮기지 않고 내 말로 씁니다.
- 이 문서의 명령어도 제출물에 포함됩니다. 제출 전에 **실행하지 않은 명령은 지우고, 다르게 실행한 명령은 실제 쓴 것으로 고칩니다.** (STEP 7-3)

---

## 2. 개요

### 배경과 목적

클라우드 서버는 만들기만 한다고 안전하지 않습니다. 누가 접속하는지, 인증 정보를 어디에 두는지, 다 쓴 자원을 지웠는지를 관리해야 합니다. 이 과제에서는 서버 한 대를 **만들고 → 쓰고 → 지우고 → 지워졌는지 확인하는** 전 과정을 한 번 경험하고 기록으로 남깁니다.

### 과제 목표

마친 뒤 아래 여섯 가지를 스스로 설명할 수 있어야 합니다.

1. 루트 계정이 아닌 IAM 사용자로 콘솔에 접근하고 리전을 지정하는 절차
2. EC2 인스턴스를 만들고 키페어로 접속해 명령어를 실행하는 절차
3. 인스턴스 안에서 웹 서버를 올리고 응답을 확인하는 절차
4. AI API를 호출하고 API 키를 환경변수로 다루는 방법
5. 자원을 추적하고 정리한 뒤 남은 것이 없는지 확인하는 절차와 자원별 과금 시작 시점
6. 오류 메시지를 읽어 원인을 좁히고 조치를 짝지어 기록하는 방법

### 최종 결과물

아래 구조의 **GitHub 저장소 URL**을 제출합니다.

```text
.
|-- docs/
|   |-- cleanup-checklist.md   # 자원 표, 정리 후 조회 결과, CloudTrail 이벤트 2건
|   |-- run-log.md             # 접속, 웹 서버, AI API 실행 기록 + 보너스 표
|   `-- troubleshooting.md     # 오류 메시지 원문과 조치
|-- .gitignore                 # 키 파일이 실수로 올라가는 것을 막음
`-- README.md                  # 이 문서
```

### 하지 않는 것

- 서버를 2대 이상 만들거나 키페어를 2개 이상 만드는 것
- 웹 서버를 인터넷에 공개하는 것 (응답은 서버 안에서만 확인하므로 80번 포트를 열지 않음)
- 도메인, HTTPS, 데이터베이스 연결

---

## 3. 이 과제에서 정한 것

과제에서 선택할 수 있는 항목은 아래처럼 정했습니다. 다른 것을 골라도 되지만, 그러면 일부 명령어가 달라집니다.

| 항목 | 선택 | 과제에서 허용한 범위 |
|---|---|---|
| 클라우드 / 리전 | AWS / 서울 `ap-northeast-2` | 고정 |
| 인스턴스 유형 | `t3.micro` 1대 | 고정 |
| 운영체제 | Ubuntu Server LTS (64비트 x86) | Ubuntu LTS 또는 Amazon Linux 2023 |
| 접속 계정 이름 | `ubuntu` | 운영체제에 따라 다름 |
| 디스크(EBS) | 8GiB, gp3 | 8~10GiB |
| CPU 크레딧 모드 | Standard | 기본값은 Unlimited(추가 요금이 붙을 수 있음) |
| 웹 서버 | Nginx | Nginx 또는 Apache |
| 언어 | Python 3.10 이상, 표준 라이브러리만 | 고정 |
| AI API | Google Gemini API (대안: Groq) | 결제 수단 없이 키를 받을 수 있는 서비스 |
| 키 설정 방법 | `read -rs`로 입력해 환경변수로 등록 | 자유 선택, 이유는 직접 설명 |

**사용할 이름** (문서마다 똑같이 씁니다)

| 자원 | 이름 |
|---|---|
| IAM 사용자 | `practice-user` |
| EC2 인스턴스 | `practice-server` |
| 키페어 | `practice-key` |
| 보안 그룹 | `practice-sg` |

---

## 4. 먼저 알아 둘 용어

| 용어 | 쉬운 설명 |
|---|---|
| 루트 사용자 | AWS에 가입할 때 만든 계정 주인. 모든 것을 할 수 있어 평소에는 쓰지 않음 |
| IAM 사용자 | 필요한 권한만 나눠 준 작업용 계정 |
| MFA | 비밀번호에 휴대폰 인증 번호를 더하는 2단계 인증 |
| ARN | AWS 안에서 자원이나 사용자를 가리키는 고유한 주소 |
| 리전 | 데이터센터가 있는 지역. 리전이 다르면 만든 자원이 목록에 보이지 않음 |
| EC2 인스턴스 | 빌려 쓰는 서버 한 대 |
| EBS 볼륨 | 서버에 붙는 디스크 |
| 키페어 | 서버 접속용 자물쇠와 열쇠. 열쇠는 `.pem` 파일이며 한 번만 내려받을 수 있음 |
| 보안 그룹 | 누가 어떤 포트로 들어올 수 있는지 정하는 방화벽 규칙 |
| SSH / 22번 포트 | 내 PC에서 서버에 접속하는 방법 / 그때 사용하는 출입문 번호 |
| 공인 IPv4 주소 | 인터넷에서 서버를 찾아가는 주소 |
| CloudShell | AWS 웹사이트 안에서 바로 쓰는 터미널. 로그인한 사용자의 권한으로 동작 |
| CloudTrail | 누가 언제 무엇을 했는지 남는 AWS 활동 기록 |
| 환경변수 | 프로그램에 값을 전달하는 이름표 붙은 저장 칸. 키를 코드에 적지 않으려고 사용 |
| HTTP 상태 코드 | 요청 결과를 나타내는 숫자. `200`은 성공 |
| 중지(Stop) / 종료(Terminate) | 중지는 전원 끄기, 종료는 **삭제**. 종료하면 되돌릴 수 없음 |

---

## 5. 요구사항과 완료 기준

과제 원문의 요구사항을 빠짐없이 옮긴 표입니다. 끝낸 항목은 `☐`를 `☑`로 바꿉니다. **모든 줄이 `☑`가 되면 제출할 수 있습니다.**

기록 위치의 `run`은 `docs/run-log.md`, `check`는 `docs/cleanup-checklist.md`, `trouble`은 `docs/troubleshooting.md`입니다.

### 준비

| ID | 요구사항 | 단계 | 기록 | 완료 |
|---|---|---|---|---|
| P-1 | AWS 계정을 준비하고, 리전 선택기가 보이는지 확인한다 | 0-2 | - | ☐ |
| P-2 | 루트 사용자에 MFA를 설정한다 | 0-3 | - | ☐ |
| P-3 | 요금 플랜(무료/유료), 무료 사용 조건, 추가 과금 가능 여부, 예상 비용을 확인한다 | 0-4 | check | ☐ |
| P-4 | 유료 플랜이면 예산 알림을 설정한다 | 0-4 | check | ☐ |
| P-5 | 결제 수단 없이 키를 받을 수 있는 AI API 서비스를 정하고 키를 발급받는다 | 0-5 | run | ☐ |
| P-6 | 입력한 내용이 어떻게 쓰이는지 데이터 사용 정책을 확인한다 | 0-5 | run | ☐ |

### 필수 기능

| ID | 요구사항 | 단계 | 기록 | 완료 |
|---|---|---|---|---|
| F1-1 | IAM 사용자를 만들고 EC2, CloudShell, CloudTrail 조회 권한을 준다 | 1-1 | run | ☐ |
| F1-2 | IAM 사용자로 콘솔에 접속한다 | 1-2 | run | ☐ |
| F1-3 | CloudShell에서 `aws sts get-caller-identity`로 계정 번호와 ARN을 확인한다 | 1-3 | run | ☐ |
| F2-1 | `t3.micro` 인스턴스 1개를 만든다 | 2-2 | run | ☐ |
| F2-2 | 키페어를 만들고 이름, 보관 위치, 생성 시각을 기록한다 | 2-2, 2-3 | run | ☐ |
| F2-3 | SSH 22번 포트를 내 IP에서만 접근하게 하고, 허용 출처를 출력으로 확인한다 | 2-2, 2-3 | run | ☐ |
| F2-4 | 접속 전에 키 파일 권한을 본인으로 제한하고 출력으로 확인한다 | 2-4 | run | ☐ |
| F2-5 | SSH로 접속해 서버 안에서 명령어를 실행한다 | 2-5 | run | ☐ |
| F2-6 | 인스턴스 식별자와 생성 시각을 기록한다 | 2-3 | run, check | ☐ |
| F3-1 | 웹 서버를 설치하고 실행한다 | 3-1 | run | ☐ |
| F3-2 | 응답할 페이지를 만든다 | 3-2 | run | ☐ |
| F3-3 | 서버 안에서 HTTP 200을 확인하고 명령어, 상태줄, Server 줄을 기록한다 | 3-3 | run | ☐ |
| F4-1 | API 키를 환경변수로 설정하고 코드와 제출물에 노출하지 않는다 | 4-2 | run | ☐ |
| F4-2 | 환경변수 설정 방법을 고르고, 키 값이 어디에 저장될 수 있는지 설명한다 (**직접 작성**) | 4-1 | run | ☐ |
| F4-3 | 서버 안에서 AI API를 호출하고 요청, 상태 코드, 본문 원문을 기록한다 | 4-4, 4-5 | run | ☐ |
| F4-4 | 파일과 셸 기록에 남은 키 값을 확인하고 제거한다 | 4-6 | run | ☐ |
| F5-1 | 자원 5종의 식별자와 생성 시각을 표로 정리한다. 없는 값은 `해당 없음`으로 적는다 | 6-1 | check | ☐ |
| F5-2 | 인스턴스를 종료하고 키페어, 보안 그룹 등을 삭제한다 | 6-2 | check | ☐ |
| F5-3 | 자원을 다시 조회해 정리 여부를 기록한다 | 6-3 | check | ☐ |
| F5-4 | CloudTrail에서 `RunInstances`, `TerminateInstances`의 시각, 사용자, 인스턴스 ID를 기록한다 | 6-5 | check | ☐ |
| F5-5 | 자원별 과금 시작 시점과 비용 발생 여부를 조사해 설명한다 (**직접 작성**) | 6-6 | check | ☐ |
| F6-1 | 발생한 오류 메시지 원문과 조치를 짝지어 기록한다 | 전체 | trouble | ☐ |

### 보너스

보너스는 아래 항목을 **모두** 완료해야 인정됩니다.

| ID | 요구사항 | 단계 | 기록 | 완료 |
|---|---|---|---|---|
| B-1 | F2-1에서 만든 인스턴스를 그대로 사용한다 | 5-1 | run | ☐ |
| B-2 | 자원을 정리하기 **전에** 수행한다 | 5 | - | ☐ |
| B-3 | 껐다가 다시 켜고 남은 것과 사라진 것을 확인한다 | 5-1~5-4 | run | ☐ |
| B-4 | 체크리스트의 공인 IPv4 주소를 다시 켠 뒤의 값으로 고친다 | 5-3 | check | ☐ |
| B-5 | 비교 결과를 표 한 장으로 만들어 `docs/run-log.md`에 덧붙인다 | 5-5 | run | ☐ |
| B-6 | 표 뒤에 서버를 오래 켜 둘 때 무엇을 먼저 확인할지 적는다 (**직접 작성**) | 5-5 | run | ☐ |

### 제약과 제출 기준

| ID | 요구사항 | 단계 | 완료 |
|---|---|---|---|
| C-1 | 모든 클라우드 작업을 서울 리전 `ap-northeast-2`에서 한다 | 전체 | ☐ |
| C-2 | 루트 계정이 아닌 IAM 사용자로 실습한다 | 1-2 이후 | ☐ |
| C-3 | 키페어는 1개, 인스턴스는 1대만 만든다 | 2-2 | ☐ |
| C-4 | EBS 볼륨은 8~10GiB로 한다 | 2-2 | ☐ |
| C-5 | Python 3.10 이상과 표준 라이브러리만 사용한다 | 2-5, 4-4 | ☐ |
| C-6 | API 키, 비밀번호, 키 파일을 저장소에 넣지 않는다 | 7-2 | ☐ |
| C-7 | 내 PC에 저장한 키 파일도 삭제한다 | 6-4 | ☐ |
| C-8 | 출력은 스크린샷이 아닌 글자 원문으로 코드 블록에 적는다 | 전체 | ☐ |
| C-9 | 자원 식별자가 실행 기록과 체크리스트에서 같다 (바뀐 공인 IPv4 주소만 예외) | 7-1 | ☐ |
| C-10 | 직접 실행해 확인한 코드와 설정만 제출물에 넣는다 | 7-3 | ☐ |
| C-11 | 문서 3개가 정해진 경로와 이름으로 있고, 저장소 URL을 제출한다 | 7-4 | ☐ |

---

## 6. 전체 진행 순서

| STEP | 내용 | 입력하는 곳 | 요금 | 완료 |
|---|---|---|---|---|
| 0 | 계정, MFA, 요금, AI 키, 저장소 준비 | 웹 브라우저 | 없음 | ☐ |
| 1 | IAM 사용자 만들고 접속 | 웹 브라우저, CloudShell | 없음 | ☐ |
| 2 | 서버 만들고 SSH 접속 | 웹 브라우저, CloudShell, 내 PC, 서버 | **여기부터 발생 가능** | ☐ |
| 3 | 웹 서버 실행하고 200 확인 | 서버 | 발생 가능 | ☐ |
| 4 | AI API 호출하고 키 흔적 제거 | 서버 | 발생 가능 | ☐ |
| 5 | **보너스**: 껐다 켜기 비교 | 서버, CloudShell | 발생 가능 | ☐ |
| 6 | 자원 삭제하고 다시 조회 | CloudShell, 내 PC | **삭제하면 멈춤** | ☐ |
| 7 | 문서 점검하고 제출 | 내 PC | 없음 | ☐ |

> **STEP 2를 시작하면 같은 날 STEP 6까지 끝내는 것을 권장합니다.** 요금이 덜 들고, 키 파일을 오래 보관하지 않아도 되고, 내 IP가 바뀌어 접속이 막히는 일도 줄어듭니다.

---

## 7. 단계별 실행 안내

### STEP 0. 준비하기

#### 0-1. GitHub 저장소 만들기

1. GitHub에서 새 저장소를 만들고 내 PC로 복제합니다.

   **[내 PC]**

   ```powershell
   git clone <저장소 주소>
   cd <저장소 이름>
   mkdir docs
   ```

2. 저장소 폴더에 `.gitignore` 파일을 만들고 아래 내용을 넣습니다. **다른 파일보다 먼저 만듭니다.**

   ```text
   *.pem
   *.ppk
   .env
   ```

3. 이 문서를 `README.md`로 저장합니다.
4. [9장](#9-제출-문서-양식)의 양식을 복사해 `docs` 폴더에 파일 3개를 만듭니다.

**확인**: 저장소에 `.gitignore`, `README.md`, `docs/` 문서 3개가 있습니다.

#### 0-2. AWS 계정 준비

1. <https://aws.amazon.com/ko/> 에서 가입합니다. 이메일, 휴대폰, 결제 카드가 필요합니다.
2. 가입 중 요금 플랜을 고르는 화면이 나오면 무료 플랜과 유료 플랜의 설명을 읽고 고릅니다. 이 과제만 할 목적이라면 무료 플랜이 부담이 적습니다.
3. 로그인한 뒤 오른쪽 위에서 지역 이름을 눌러 **아시아 태평양(서울) ap-northeast-2**로 바꿉니다.

**확인**: 오른쪽 위에 "서울"이 보입니다. 지역 선택 메뉴 자체가 없는 계정은 이 과제에 쓸 수 없습니다.

#### 0-3. 루트 사용자 MFA 설정

1. 휴대폰에 인증 앱(Google Authenticator 등)을 설치합니다.
2. 콘솔 오른쪽 위 계정 이름 → **보안 자격 증명** → **MFA 디바이스 할당**을 누릅니다.
3. **인증 관리자 앱**을 고르고 QR 코드를 찍은 뒤, 연속으로 나오는 인증 번호 2개를 입력합니다.

**확인**: 로그아웃했다가 루트로 다시 로그인하면 인증 번호를 물어봅니다.

#### 0-4. 요금 플랜과 예상 비용 확인

루트로 로그인한 상태에서 합니다. IAM 사용자는 기본적으로 결제 화면을 볼 수 없습니다.

1. 콘솔에서 **Billing and Cost Management**를 열어 내 계정이 무료 플랜인지 유료 플랜인지, 남은 크레딧과 만료일이 언제인지 확인합니다.
2. **유료 플랜이면** 왼쪽 메뉴 **예산** → **예산 생성** → 템플릿 사용 → **제로 지출 예산**을 고르고 이메일을 입력합니다.
3. 아래 표의 단가를 공식 요금 페이지에서 확인해 예상 비용을 계산합니다.

| 항목 | 참고 단가 (서울, 미확인) | 직접 확인한 단가 | 확인할 곳 |
|---|---|---|---|
| t3.micro (Linux) | 시간당 약 0.013달러 | | <https://aws.amazon.com/ko/ec2/pricing/on-demand/> |
| EBS gp3 | 1GB당 월 약 0.09달러 | | <https://aws.amazon.com/ko/ebs/pricing/> |
| 공인 IPv4 주소 | 시간당 0.005달러 | | <https://aws.amazon.com/ko/vpc/pricing/> |

> 참고 단가는 대략의 크기를 보여 주려고 적은 값입니다. 바뀌었을 수 있으니 반드시 공식 페이지의 값으로 채우세요.

```text
예상 비용 = (t3.micro 단가 × 시간) + (gp3 단가 × 8GB × 시간 ÷ 730) + (IPv4 단가 × 시간)
참고 단가로 5시간이면 약 0.065 + 0.005 + 0.025 = 약 0.10달러
```

**기록**: `cleanup-checklist.md`의 "요금 플랜과 예상 비용"

#### 0-5. AI API 키 발급과 데이터 정책 확인

1. <https://aistudio.google.com/apikey> 에 Google 계정으로 로그인합니다.
2. **API 키 만들기**를 누릅니다. 결제 수단은 등록하지 않습니다.
3. 키를 복사해 **비밀번호 관리 앱처럼 안전한 곳**에 둡니다. 메모장 파일, 카카오톡, 저장소 폴더에는 두지 않습니다.
4. 같은 화면에서 연결되는 이용 약관과 요금 페이지를 열고 아래를 확인합니다.
   - 무료로 쓸 때 내가 입력한 내용이 서비스 개선이나 모델 학습에 쓰이는가?
   - 사람이 내용을 볼 수 있는가?
   - 이용 가능한 나이와 지역 조건이 있는가?

> 무료 등급은 입력 내용이 서비스 개선에 쓰일 수 있다고 안내하는 경우가 많습니다. 정책을 확인하기 전이든 후든 **이름, 연락처 같은 개인정보는 입력하지 않습니다.**

Gemini를 쓸 수 없다면 Groq(<https://console.groq.com/keys>)로 바꿉니다. STEP 4의 주소와 모델 이름만 바꾸면 같은 코드로 동작합니다.

**확인**: 키를 가지고 있고, 데이터 사용 정책을 한 문장으로 말할 수 있습니다.
**기록**: `run-log.md`의 "AI 서비스와 데이터 정책" (정책 페이지 주소, 확인한 날짜, 요약)

---

### STEP 1. IAM 사용자로 접속하기

#### 1-1. IAM 사용자 만들기

루트로 로그인한 마지막 작업입니다.

1. 콘솔 위쪽 검색창에서 **IAM**을 열고 **사용자** → **사용자 생성**을 누릅니다.
2. 이름에 `practice-user`를 입력하고 **AWS Management Console에 대한 액세스 권한 제공**을 체크합니다. 사용자 유형을 물으면 **IAM 사용자**를 고릅니다.
3. 비밀번호를 정합니다.
4. 권한 설정에서 **직접 정책 연결**을 고르고 아래 3개를 검색해 체크합니다.

   | 정책 이름 | 왜 필요한가 |
   |---|---|
   | `AmazonEC2FullAccess` | 서버, 키페어, 보안 그룹, 디스크를 만들고 지우기 |
   | `AWSCloudShellFullAccess` | 웹 터미널 사용 |
   | `AWSCloudTrail_ReadOnlyAccess` | 활동 기록 조회 |

5. 생성을 마치면 나오는 **콘솔 로그인 URL**을 저장합니다.

> **액세스 키는 만들지 않습니다.** CloudShell은 로그인한 권한으로 바로 동작하므로 필요하지 않고, 만들면 관리할 비밀만 하나 늘어납니다.

**확인**: 사용자 상세 화면의 권한 탭에 정책 3개가 보입니다. (비밀번호 변경용 정책 `IAMUserChangePassword`가 하나 더 보일 수 있습니다.)

#### 1-2. IAM 사용자로 로그인

1. 루트에서 **로그아웃**합니다.
2. 저장한 로그인 URL로 들어가 `practice-user`로 로그인합니다.
3. 리전을 다시 **서울**로 바꿉니다. 리전 설정은 사용자마다 따로입니다.

**확인**: 오른쪽 위에 `practice-user @ 계정번호`와 "서울"이 보입니다.
**기록**: 화면의 계정 메뉴와 리전 글자를 `run-log.md`에 옮겨 적습니다.

#### 1-3. CloudShell에서 내가 누구인지 확인

콘솔 위쪽의 `>_` 아이콘을 눌러 CloudShell을 엽니다. 처음에는 준비에 잠시 걸립니다.

**[CloudShell]**

```bash
aws sts get-caller-identity
echo $AWS_REGION
```

**확인**: `Arn`이 `...:user/practice-user`로 끝나고, 리전이 `ap-northeast-2`입니다. `Arn`이 `:root`로 끝나면 루트로 로그인한 것이니 1-2로 돌아갑니다.
**기록**: 명령어와 출력 전체를 `run-log.md`에 붙입니다.

---

### STEP 2. 서버 만들고 접속하기

> 여기부터 요금이 발생할 수 있습니다. 시작 시각을 적어 두세요.

#### 2-1. 시작 전 상태 확인

**[CloudShell]**

```bash
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name]' --output text
aws ec2 describe-volumes --query 'length(Volumes)'
aws ec2 describe-key-pairs --query 'length(KeyPairs)'
```

**확인**: 새 계정이라면 첫 명령은 아무것도 나오지 않고 나머지는 `0`입니다. 이미 있는 것이 있다면 적어 두고, **나중에 그것은 지우지 않습니다.**

#### 2-2. 인스턴스 만들기

콘솔에서 **EC2** → **인스턴스 시작**을 누르고 위에서부터 채웁니다.

| 항목 | 넣을 값 | 주의할 점 |
|---|---|---|
| 이름 | `practice-server` | |
| AMI(운영체제) | Ubuntu → Ubuntu Server **LTS**, 64비트(x86) | 이름에 LTS가 있는지, Pro나 SQL이 붙지 않았는지 확인 |
| 인스턴스 유형 | `t3.micro` | |
| 키 페어 | **새 키 페어 생성** → 이름 `practice-key`, RSA, `.pem` | 파일이 **이때 한 번만** 내려받아짐 |
| 네트워크 설정 | **편집** → 퍼블릭 IP 자동 할당 **활성화** | |
| 보안 그룹 | **보안 그룹 생성** → 이름 `practice-sg` | 설명은 영어로 입력 |
| 인바운드 규칙 | SSH, TCP, 22, 소스 유형 **내 IP** | `0.0.0.0/0`(위치 무관)이면 안 됨 |
| 스토리지 | 8GiB, gp3 | |
| 고급 세부 정보 → 크레딧 사양 | **Standard** | Unlimited는 추가 요금이 붙을 수 있음 |
| 인스턴스 개수 | 1 | |

요약을 다시 확인하고 **인스턴스 시작**을 **한 번만** 누릅니다.

> "내 IP"는 지금 브라우저를 쓰는 네트워크의 주소입니다. VPN은 끄고 진행하고, SSH도 같은 네트워크에서 접속해야 합니다.

**확인**: 인스턴스 목록에서 상태가 "실행 중"이고, 잠시 뒤 상태 검사가 통과로 바뀝니다.

#### 2-3. 식별자와 생성 시각 기록

> **껐다 켜기 전에 지금 바로 기록합니다.** `LaunchTime`은 STEP 5에서 서버를 다시 켜면 그 시각으로 바뀌어, 원래 생성 시각이 이 출력에서 사라집니다.

**[CloudShell]** 먼저 내 서버의 ID를 변수에 담습니다.

```bash
IID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=practice-server \
            Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].InstanceId' --output text)
echo $IID
```

`i-`로 시작하는 값 **하나**가 나와야 합니다. 이 값을 문서에 적어 두세요. CloudShell이 끊기면 변수가 사라지는데, 그때는 `IID=<적어 둔 값>`으로 다시 넣으면 됩니다.

```bash
# 인스턴스
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].{Id:InstanceId,Type:InstanceType,State:State.Name,LaunchTime:LaunchTime,PublicIp:PublicIpAddress,PrivateIp:PrivateIpAddress}' \
  --output table

# 키페어
aws ec2 describe-key-pairs --key-names practice-key \
  --query 'KeyPairs[].{Name:KeyName,Id:KeyPairId,CreateTime:CreateTime}' --output table

# 디스크
aws ec2 describe-volumes --filters Name=attachment.instance-id,Values=$IID \
  --query 'Volumes[].{Id:VolumeId,SizeGiB:Size,Type:VolumeType,CreateTime:CreateTime}' --output table

# 보안 그룹과 SSH 허용 출처
aws ec2 describe-security-groups --filters Name=group-name,Values=practice-sg \
  --query 'SecurityGroups[].{Id:GroupId,Name:GroupName,Inbound:IpPermissions[].{Protocol:IpProtocol,From:FromPort,To:ToPort,Source:IpRanges[].CidrIp}}'

# CPU 크레딧 모드
aws ec2 describe-instance-credit-specifications --instance-ids $IID
```

**확인**

- 인스턴스 1개, `t3.micro`, `running`
- 디스크 크기 8
- 보안 그룹 규칙이 22번 하나이고, `Source`가 `내 IP/32`로 끝남 (`/32`는 주소 딱 하나라는 뜻)
- 크레딧 모드 `standard`

**기록**: 출력을 `run-log.md`에 붙이고, 식별자와 생성 시각을 `cleanup-checklist.md` 표에도 적습니다. 출력 시각이 `+00:00`으로 끝나면 UTC이며, 한국 시각은 9시간을 더한 값입니다. **문서 전체에서 어느 시각을 쓸지 하나로 정해 표시합니다.**

#### 2-4. 키 파일 옮기고 권한 제한하기

키 파일은 저장소 폴더 **밖**인 내 사용자 폴더의 `.ssh`에 둡니다.

**[내 PC] Windows PowerShell**

```powershell
mkdir $HOME\.ssh -Force
Move-Item $HOME\Downloads\practice-key.pem $HOME\.ssh\

# 물려받은 권한을 없애고, 나에게만 읽기 권한을 줌
icacls $HOME\.ssh\practice-key.pem /inheritance:r
icacls $HOME\.ssh\practice-key.pem /grant:r "$(whoami):(R)"

# 결과 확인
icacls $HOME\.ssh\practice-key.pem
```

**[내 PC] Mac 또는 Linux**

```bash
mkdir -p ~/.ssh
mv ~/Downloads/practice-key.pem ~/.ssh/
chmod 400 ~/.ssh/practice-key.pem
ls -l ~/.ssh/practice-key.pem
```

**확인**: Windows는 내 계정 이름과 `(R)` 한 줄만, Mac은 `-r--------`로 보입니다. Windows에서 다른 계정이 보이면 `icacls $HOME\.ssh\practice-key.pem /remove "<계정 이름>"`으로 지웁니다.
**기록**: 확인 명령과 출력을 `run-log.md`에 붙입니다. 키페어 이름과 보관 위치도 적습니다. **파일 내용은 열거나 복사하지 않습니다.**

> **공용 컴퓨터라면**: 관리자 권한이 있는 다른 사람은 이 권한 설정을 우회해 파일을 읽을 수 있습니다. STEP 6까지 한 번에 끝내고 키 파일을 삭제하세요. 브라우저에 비밀번호를 저장하지 말고, 자리를 비울 때는 화면을 잠그세요.

#### 2-5. SSH로 접속하기

**[내 PC]**

```powershell
ssh -i $HOME\.ssh\practice-key.pem ubuntu@<공인 IPv4 주소>
```

Mac에서는 `$HOME\.ssh\` 대신 `~/.ssh/`를 씁니다. 처음 접속하면 `Are you sure you want to continue connecting`이라고 묻습니다. IP 주소가 맞는지 보고 `yes`를 입력합니다.

**[서버]** 앞부분이 `ubuntu@ip-...`로 바뀌었다면 서버 안입니다.

```bash
hostname
whoami
grep PRETTY_NAME /etc/os-release
python3 --version

# 서버가 스스로 말하는 인스턴스 ID
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/instance-id; echo
```

**확인**: `whoami`가 `ubuntu`, Python이 3.10 이상, 마지막 ID가 2-3에서 적은 ID와 같습니다.
**기록**: SSH 명령어와 위 출력을 `run-log.md`에 붙입니다.

---

### STEP 3. 웹 서버 실행하기

모두 **[서버]** 에서 합니다.

#### 3-1. Nginx 설치와 실행

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

**확인**: `active`(지금 실행 중)와 `enabled`(서버를 켜면 자동 실행)가 나옵니다.

#### 3-2. 응답할 페이지 만들기

```bash
echo '<h1>Hello from practice-server</h1>' | sudo tee /var/www/html/index.html
```

#### 3-3. HTTP 200 확인

```bash
curl -I http://localhost
curl http://localhost
```

**확인**: 첫 명령의 첫 줄이 `HTTP/1.1 200 OK`이고, 둘째 명령에서 내가 만든 문장이 나옵니다.
**기록**: 3-1~3-3의 명령어와 `curl` 출력을 `run-log.md`에 붙입니다. 상태줄과 `Server:` 줄이 꼭 들어가야 합니다.

---

### STEP 4. AI API 호출하기

모두 **[서버]** 에서, **한 번의 접속 안에서** 끝까지 합니다. 접속이 끊기면 환경변수가 사라져 4-2부터 다시 해야 합니다.

#### 4-1. 키 설정 방법 고르기

| 방법 | 키 값이 남을 수 있는 곳 | 접속을 끊으면 |
|---|---|---|
| `read -rs`로 입력 후 `export` **(이 문서의 선택)** | 실행 중인 셸과 거기서 실행한 프로그램의 메모리 | 사라짐 |
| `export AI_API_KEY="키"`를 직접 입력 | 위 + 셸 기록 파일 `~/.bash_history` | 기록 파일에 남음 |
| `~/.bashrc`에 적기 | 위 + 디스크의 설정 파일 | 계속 남음 |
| `.env` 파일에 적기 | 위 + 디스크의 `.env` 파일, 실수로 저장소에 올라갈 위험 | 계속 남음 |

**기록 (직접 작성)**: 어떤 방법을 왜 골랐는지, 그 방법에서 키 값이 어디에 저장될 수 있는지 `run-log.md`에 내 말로 적습니다.

#### 4-2. 키를 환경변수로 설정

첫 줄을 **먼저 혼자** 실행합니다. 키를 붙여 넣어도 화면에는 아무것도 보이지 않는 것이 정상입니다. 붙여 넣고 Enter를 누릅니다.

```bash
read -rs -p "AI API Key: " AI_API_KEY; echo
```

그다음 아래를 실행합니다.

```bash
export AI_API_KEY
printenv | grep -c '^AI_API_KEY='
echo ${#AI_API_KEY}
```

**확인**: `1`이 나오고, 다음 줄에 키의 글자 수가 나옵니다. 글자 수가 `0`이면 입력되지 않은 것입니다.
**기록**: 명령어와 출력을 붙입니다. 키 값은 나오지 않으므로 그대로 붙여도 됩니다. `echo $AI_API_KEY`는 키가 그대로 출력되므로 **실행하지 않습니다.**

#### 4-3. 주소와 모델 정하기

```bash
export AI_API_BASE="https://generativelanguage.googleapis.com/v1beta/openai"

# 내 키로 쓸 수 있는 모델 이름 보기
curl -s -H "Authorization: Bearer $AI_API_KEY" "$AI_API_BASE/models" | python3 -m json.tool | grep '"id"'
```

목록에서 이름에 `flash`가 들어간 일반 대화용 모델을 하나 골라 넣습니다. 아무것도 나오지 않으면 `| grep '"id"'`를 빼고 다시 실행해 오류 내용을 읽습니다.

```bash
export AI_MODEL="<고른 모델 이름>"
```

> Groq를 쓴다면 `AI_API_BASE`만 `https://api.groq.com/openai/v1`로 바꿉니다.

#### 4-4. 호출 프로그램 만들기

아래 전체를 한 번에 붙여 넣으면 `call_once.py` 파일이 만들어집니다. 키는 코드에 없고 환경변수에서 읽습니다.

```bash
cat > ~/call_once.py <<'EOF'
import json
import os
import sys
import urllib.error
import urllib.request

PROMPT = "한 문장으로 자기소개를 써 주세요"

# 1. 환경변수에서 설정을 읽는다. 키는 화면에 출력하지 않는다.
missing = [n for n in ("AI_API_KEY", "AI_API_BASE", "AI_MODEL") if not os.environ.get(n)]
if missing:
    sys.exit("환경변수가 없습니다: " + ", ".join(missing))

# 2. 보낼 요청을 만든다.
body = {
    "model": os.environ["AI_MODEL"],
    "messages": [{"role": "user", "content": PROMPT}],
}
request = urllib.request.Request(
    os.environ["AI_API_BASE"] + "/chat/completions",
    data=json.dumps(body).encode("utf-8"),
    headers={
        "Content-Type": "application/json",
        "Authorization": "Bearer " + os.environ["AI_API_KEY"],
        # 기본 User-Agent를 막는 서비스가 있어 직접 지정한다.
        "User-Agent": "practice-client/1.0",
    },
    method="POST",
)

# 3. 한 번 호출하고 상태 코드와 본문 원문을 그대로 출력한다.
print("[요청]", json.dumps(body, ensure_ascii=False))
try:
    with urllib.request.urlopen(request, timeout=60) as response:
        print("[상태 코드]", response.status)
        print("[응답 본문]")
        print(response.read().decode("utf-8"))
except urllib.error.HTTPError as error:
    print("[상태 코드]", error.code)
    print("[오류 본문]")
    print(error.read().decode("utf-8", errors="replace"))
    sys.exit(1)
except (urllib.error.URLError, TimeoutError) as error:
    print("[연결 실패]", error)
    sys.exit(1)
EOF
```

#### 4-5. 호출하고 기록하기

```bash
python3 ~/call_once.py
```

**확인**: `[상태 코드] 200`과 JSON 형식의 응답 본문이 나옵니다. 본문에서 모델 이름(`model`)과 사용량(`usage`)도 찾아 읽습니다. 200이 아니면 [8장](#8-오류가-났을-때)을 봅니다.
**기록**: 명령어와 출력 **전체**, `call_once.py` 코드를 `run-log.md`에 붙입니다. 응답 글만 뽑아 적지 않습니다. 붙이기 전에 키 값이 섞여 있지 않은지 눈으로 확인합니다.

#### 4-6. 남은 키 값 찾아 지우기

키가 환경변수에 **아직 있을 때** 검사해야 그 값으로 찾을 수 있습니다.

```bash
# 지금까지의 셸 기록을 파일로 저장한 뒤, 홈 폴더 전체에서 키 값을 검색
history -a
if [ -n "$AI_API_KEY" ]; then
  grep -rlFf <(printf '%s\n' "$AI_API_KEY") ~ 2>/dev/null || echo "키가 남은 파일 없음"
else
  echo "환경변수가 비어 있어 검사할 수 없음"
fi
```

파일 이름이 나오면 그 파일에 키가 남은 것입니다.

- `.bash_history`가 나오면: `history -c; history -w`
- 다른 파일이 나오면: 필요 없는 파일인지 확인한 뒤 `rm <파일 이름>`

지운 뒤 검사를 다시 실행하고, 마지막으로 환경변수를 없앱니다.

```bash
unset AI_API_KEY
printenv | grep -c '^AI_API_KEY='
```

**확인**: `키가 남은 파일 없음`, 그리고 `0`이 나옵니다.
**기록**: 검사 명령과 결과를 붙입니다. 내 PC의 클립보드 기록(Windows는 `Win + V`)에 남은 키도 지웁니다.

> 키가 문서나 저장소에 한 번이라도 올라갔다면 지우는 것으로 끝나지 않습니다. 발급 화면에서 그 키를 **폐기하고 새로 발급**합니다.

---

### STEP 5. 보너스: 껐다 켜면 무엇이 남을까

> **반드시 STEP 6 전에 합니다.** "중지"와 "종료"를 헷갈리지 마세요. **종료를 누르면 서버가 삭제되어 보너스를 할 수 없습니다.**

#### 5-1. 비교할 것 만들고 끄기 전 상태 기록

**[서버]** 디스크, 메모리, 환경변수, 실행 중인 프로그램에 표시를 하나씩 남깁니다.

```bash
echo "disk memo" > ~/disk-note.txt
echo "ram memo" > /dev/shm/ram-note.txt
export DEMO_VAR="env memo"
nohup sleep 98765 >/dev/null 2>&1 &

cat > ~/snapshot.sh <<'EOF'
echo "부팅 시각            : $(uptime -s)"
echo "호스트 이름          : $(hostname)"
echo "디스크 파일          : $(cat ~/disk-note.txt 2>/dev/null || echo 없음)"
echo "메모리 파일          : $(cat /dev/shm/ram-note.txt 2>/dev/null || echo 없음)"
echo "환경변수 DEMO_VAR    : ${DEMO_VAR:-없음}"
echo "직접 실행한 프로그램 : $(pgrep -fc '^sleep 98765')개"
echo "웹 서버(자동 실행)   : $(systemctl is-active nginx)"
echo "웹 페이지 응답       : $(curl -sI http://localhost | head -n 1 | tr -d '\r')"
EOF
bash ~/snapshot.sh
```

**[CloudShell]** 서버 밖에서 보이는 값도 기록합니다. `$IID`가 비어 있으면 `IID=<적어 둔 값>`으로 다시 넣습니다.

```bash
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name,LaunchTime:LaunchTime,PrivateIp:PrivateIpAddress,Volume:BlockDeviceMappings[0].Ebs.VolumeId,SecurityGroup:SecurityGroups[0].GroupId}' \
  --output table
```

**기록**: 두 출력을 `run-log.md`의 "끄기 전"에 붙입니다.

#### 5-2. 끄기

**[CloudShell]**

```bash
aws ec2 stop-instances --instance-ids $IID
aws ec2 wait instance-stopped --instance-ids $IID

# 꺼진 동안의 상태: 공인 IP는 없고 디스크는 남아 있는지
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].{State:State.Name,PublicIp:PublicIpAddress}' --output table
aws ec2 describe-volumes --filters Name=attachment.instance-id,Values=$IID \
  --query 'Volumes[].{Id:VolumeId,State:State}' --output table
```

**확인**: 상태 `stopped`, 공인 IP `None`, 디스크는 그대로 있습니다. 내 PC의 SSH 접속은 끊깁니다.
**기록**: 출력을 "꺼진 동안"에 붙입니다. 꺼진 동안에도 디스크 요금은 어떻게 되는지 생각해 봅니다.

#### 5-3. 다시 켜고 새 주소 확인

**[CloudShell]**

```bash
aws ec2 start-instances --instance-ids $IID
aws ec2 wait instance-running --instance-ids $IID

# 새 공인 IPv4 주소
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].PublicIpAddress' --output text
```

**기록**: 새 주소는 **`cleanup-checklist.md`에만** 적습니다. 체크리스트의 공인 IPv4 주소 칸을 이 값으로 고칩니다. **`run-log.md`에는 새 주소를 적지 않고**, 원래 주소도 고치지 않습니다.

#### 5-4. 켠 뒤 상태 비교

**[내 PC]** 새 주소로 접속합니다. 주소가 바뀌었으므로 `yes`를 다시 물어볼 수 있습니다.

```powershell
ssh -i $HOME\.ssh\practice-key.pem ubuntu@<새 공인 IPv4 주소>
```

**[서버]**

```bash
bash ~/snapshot.sh
```

**[CloudShell]** 5-1의 `describe-instances` 명령을 한 번 더 실행합니다.

**기록**: 두 출력을 `run-log.md`의 "다시 켠 뒤"에 붙입니다. 이 명령에는 공인 IP가 나오지 않습니다. SSH 명령어를 적을 때는 주소 자리에 `<새 주소는 체크리스트 참고>`라고 씁니다.

#### 5-5. 비교표와 판단 기준 작성

[9장](#9-제출-문서-양식)의 보너스 표를 내 출력으로 채웁니다.

**기록 (직접 작성)**: 표 바로 뒤에 "서버를 오래 켜 두게 될 때 무엇을 먼저 확인할지"를 적습니다. 아래 질문에 답하면서 써 보세요.

- 켜져 있는 동안 계속 요금이 나가는 것은 무엇인가?
- 껐을 때도 요금이 나가는 것은 무엇인가?
- 갑자기 꺼졌다 켜지면 사라지는 것은 무엇이고, 그중 중요한 것은 어디에 저장해야 하는가?
- 주소가 바뀌면 곤란한 것은 무엇인가?

---

### STEP 6. 자원 정리하기

#### 6-1. 지우기 전에 표 채우기

삭제하면 조회할 수 없는 값이 있으므로 `cleanup-checklist.md` 표의 **식별자와 생성 시각을 먼저 모두 채웁니다.**

| 자원 | 식별자 | 생성 시각 |
|---|---|---|
| EC2 인스턴스 | `i-...` | 2-3에서 기록한 **처음** `LaunchTime` |
| 키페어 | `key-...` | `CreateTime` |
| EBS 볼륨 | `vol-...` | `CreateTime` |
| 보안 그룹 | `sg-...` | `해당 없음` (조회 결과에 생성 시각이 나오지 않음) |
| 공인 IPv4 주소 | **다시 켠 뒤의** 주소 | `해당 없음` |

따로 만든 자원이 있는지도 확인합니다.

**[CloudShell]**

```bash
aws ec2 describe-addresses --query 'Addresses[].PublicIp'
aws ec2 describe-snapshots --owner-ids self --query 'Snapshots[].SnapshotId'
```

**확인**: 둘 다 `[]`입니다. 무언가 나오면 표에 줄을 추가하고 함께 정리합니다.

#### 6-2. 삭제하기

보안 그룹은 서버가 사용하는 동안 지울 수 없으므로 **서버를 먼저** 지웁니다.

**[CloudShell]**

```bash
# 지울 대상이 맞는지 확인
echo $IID
SGID=$(aws ec2 describe-security-groups --filters Name=group-name,Values=practice-sg --query 'SecurityGroups[].GroupId' --output text)
echo $SGID
```

두 값이 체크리스트의 식별자와 **같을 때만** 진행합니다. 종료는 되돌릴 수 없습니다.

```bash
aws ec2 terminate-instances --instance-ids $IID
aws ec2 wait instance-terminated --instance-ids $IID
aws ec2 delete-key-pair --key-name practice-key
aws ec2 delete-security-group --group-id $SGID
```

디스크는 서버와 함께 자동으로 삭제되고, 자동 할당된 공인 IP도 함께 반납됩니다. 정말 그런지는 다음 단계에서 확인합니다.

#### 6-3. 다시 조회해 확인하기

**[CloudShell]**

```bash
aws ec2 describe-instances --instance-ids $IID \
  --query 'Reservations[].Instances[].{Id:InstanceId,State:State.Name,PublicIp:PublicIpAddress}' --output table
aws ec2 describe-volumes --query 'length(Volumes)'
aws ec2 describe-key-pairs --query 'length(KeyPairs)'
aws ec2 describe-security-groups --query 'SecurityGroups[].GroupName'
```

**확인**

| 자원 | 정상 결과 |
|---|---|
| EC2 인스턴스 | `terminated`. 한동안 목록에 남는 것이 정상 |
| EBS 볼륨 | `0` |
| 키페어 | `0` |
| 보안 그룹 | `practice-sg`가 없음. `default`는 원래 있는 것이라 남음 |
| 공인 IPv4 주소 | 조회할 목록이 없으므로 인스턴스의 종료 상태로 대신 기록 |

2-1에서 원래 있던 자원이 있었다면 그 수만큼 남는 것이 정상입니다. 인스턴스가 시간이 지나 조회되지 않으면 그 오류 메시지를 그대로 기록합니다.

**기록**: 출력을 `cleanup-checklist.md`에 붙이고 표의 "정리 후 조회 결과" 칸을 채웁니다.

#### 6-4. 내 PC의 키 파일 삭제

**[내 PC] Windows PowerShell**

```powershell
Remove-Item $HOME\.ssh\practice-key.pem -Force
Test-Path $HOME\.ssh\practice-key.pem
```

**[내 PC] Mac 또는 Linux**

```bash
rm -f ~/.ssh/practice-key.pem
ls ~/.ssh/practice-key.pem
```

**확인**: Windows는 `False`, Mac은 `No such file or directory`가 나옵니다. 다운로드 폴더에 사본이 없는지도 봅니다.
**기록**: 명령어와 출력을 `cleanup-checklist.md`에 붙입니다.

#### 6-5. CloudTrail에서 생성과 종료 기록 찾기

**[CloudShell]**

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=$IID \
  --query 'Events[?EventName==`RunInstances` || EventName==`TerminateInstances`].{Time:EventTime,Event:EventName,User:Username,Instance:Resources[?ResourceType==`AWS::EC2::Instance`].ResourceName|[0]}' \
  --output table
```

콘솔에서는 **CloudTrail** → **이벤트 기록** → 조회 속성 **리소스 이름**에 인스턴스 ID를 넣으면 됩니다.

**확인**: `RunInstances`와 `TerminateInstances`가 1건씩, 사용자는 `practice-user`입니다. 보이지 않으면 몇 분 뒤 다시 조회합니다.
**기록**: 시각, 사용자, 인스턴스 ID가 보이는 출력을 `cleanup-checklist.md`에 붙입니다.

#### 6-6. 과금 시작 시점 조사하기

**기록 (직접 작성)**: 아래 질문의 답을 공식 문서에서 찾아 `cleanup-checklist.md`에 내 말로 적습니다. 참고한 페이지 주소도 남깁니다.

| 자원 | 조사할 질문 |
|---|---|
| EC2 인스턴스 | 어떤 상태가 될 때부터 요금이 나가나? 중지하면 멈추나? 최소 과금 시간이 있나? |
| 키페어 | 요금이 있나? |
| EBS 볼륨 | 언제부터 언제까지 나가나? 서버를 꺼도 나가나? |
| 보안 그룹 | 요금이 있나? |
| 공인 IPv4 주소 | 언제부터 나가나? 서버를 끄면 어떻게 되나? |

확인할 곳은 0-4의 요금 페이지 3개입니다. 내 계정에서 실제로 비용이 발생했는지는 **Billing** 화면에서 봅니다. 반영까지 하루쯤 걸릴 수 있어 다음 날 한 번 더 확인합니다.

#### 6-7. 마지막 정리

- AI API 키를 더 쓰지 않는다면 발급 화면에서 삭제합니다.
- `practice-user`는 요금이 없지만, 더 쓰지 않는다면 CloudTrail 기록까지 끝낸 뒤 루트로 로그인해 삭제합니다.
- AWS와 AI 서비스에서 로그아웃합니다.

---

### STEP 7. 점검하고 제출하기

#### 7-1. 내용 점검

- 두 문서의 인스턴스, 키페어, 디스크, 보안 그룹 ID가 글자 하나까지 같은지 확인합니다.
- 공인 IPv4 주소는 실행 기록에 **처음 주소**, 체크리스트에 **다시 켠 뒤 주소**가 있어야 합니다.
- **직접 작성** 항목 4개(키 설정 이유, 과금 설명, 오래 켜 둘 때 확인할 것, 오류 조치의 판단)를 내 말로 썼는지 봅니다.

#### 7-2. 비밀 정보 검사

**[내 PC]** 저장소 폴더에서 실행합니다.

```powershell
git add .
git status
git grep --cached -nE 'AIza[0-9A-Za-z_-]{20,}|AQ\.[0-9A-Za-z_-]{20,}|gsk_[0-9A-Za-z]{20,}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY'
```

**확인**: `git status`에 `.pem`이나 `.env`가 없고, 마지막 명령은 **아무것도 나오지 않아야** 합니다. 이 검사는 흔한 키 모양만 찾으므로 문서를 눈으로도 한 번 훑어봅니다.

#### 7-3. 이 README 정리

- 내가 쓰지 않은 운영체제의 명령어처럼 **실행하지 않은 것을 지웁니다.**
- 실제로 다르게 실행한 명령은 실제 쓴 것으로 고칩니다.
- 0-4의 단가 표를 확인한 값으로 채웁니다.
- 5장과 6장의 완료 칸을 `☑`로 바꿉니다.

#### 7-4. 올리고 제출

**[내 PC]**

```powershell
git add .
git commit -m "docs: AWS 서버와 AI API 실습 기록 추가"
git push
```

**확인**: 로그아웃한 브라우저나 시크릿 창에서 저장소 주소를 열어 문서 3개와 표가 제대로 보이는지 확인합니다. 저장소를 비공개로 했다면 평가자가 볼 수 있는지 확인합니다. 그다음 URL을 제출합니다.

---

## 8. 오류가 났을 때

오류는 실패가 아니라 **제출물의 재료**입니다. 해결하기 전에 메시지부터 복사해 `troubleshooting.md`에 붙입니다.

1. 메시지 원문과 실행한 명령어를 복사합니다.
2. 어디에서 실행했는지 확인합니다. (내 PC / CloudShell / 서버)
3. 메시지에서 핵심 단어나 숫자를 찾아 아래 표와 비교합니다.
4. **한 번에 하나만** 바꾸고 다시 실행합니다.
5. 무엇을 바꿨고 결과가 어땠는지 적습니다.

| 메시지 | 의심할 것 | 해 볼 것 |
|---|---|---|
| `Connection timed out` (SSH) | 내 IP가 바뀜, 서버 주소가 다름, 네트워크가 22번 포트를 막음 | 보안 그룹 소스를 "내 IP"로 다시 저장, 주소 확인, 다른 네트워크에서 시도 |
| `Permission denied (publickey)` | 접속 이름이나 키 파일이 다름 | `ubuntu@`인지, `-i` 뒤 경로가 맞는지 확인 |
| `UNPROTECTED PRIVATE KEY FILE` | 키 파일 권한이 넓음 | 2-4의 권한 설정 다시 실행 |
| `UnauthorizedOperation`, `AccessDenied` | IAM 권한 부족 | 1-1의 정책 3개 확인 |
| `InvalidInstanceID.NotFound`, `InvalidInstanceID.Malformed` | `$IID`가 비었거나 리전이 다름 | `echo $IID`, `echo $AWS_REGION` |
| `DependencyViolation` | 보안 그룹을 아직 서버가 사용 중 | 서버가 `terminated`가 된 뒤 다시 삭제 |
| `Connection refused` (curl) | 웹 서버가 실행되지 않음 | `systemctl status nginx --no-pager` |
| AI API `400` | 요청 내용이나 모델 이름, 서비스에 따라 키 문제 | 오류 본문 읽기, `echo $AI_MODEL` |
| AI API `401` | 키가 틀림 | 4-2부터 키 다시 입력 |
| AI API `403` | 권한이나 크레딧 문제, User-Agent 차단 | 오류 본문 읽기, 코드의 `User-Agent` 확인 |
| AI API `404` | 모델 이름이나 주소가 틀림 | 4-3에서 모델 목록 다시 확인 |
| AI API `429` | 호출 한도 초과 | 잠시 기다린 뒤 다시 호출 |
| `[연결 실패] ... timed out` | 응답이 오지 않음 | 잠시 뒤 다시 시도 |

표의 내용은 원인을 좁히는 힌트입니다. **실제로 겪지 않은 오류를 옮겨 적으면 안 됩니다.** 끝까지 오류가 하나도 없었다면, 4-6에서 `unset`한 뒤 `python3 ~/call_once.py`를 실행해 나온 메시지를 "일부러 재현함"이라고 밝히고 기록할 수 있습니다.

---

## 9. 제출 문서 양식

STEP 0-1에서 아래 양식을 복사해 파일을 만들고, 괄호 안의 안내문은 내 내용으로 바꿉니다.

<details>
<summary><b>docs/run-log.md 양식 펼치기</b></summary>

~~~~markdown
# 클라우드 인스턴스 및 AI API 실행 기록

- 실습 날짜:
- 리전: ap-northeast-2 (서울)
- 시각 기준: (UTC 또는 한국 시각 중 하나)

## 1. IAM 사용자 접속

- 연결한 정책: AmazonEC2FullAccess, AWSCloudShellFullAccess, AWSCloudTrail_ReadOnlyAccess

콘솔 화면의 글자:

```text
(계정 메뉴와 리전 글자를 옮겨 적기)
```

계정 번호와 사용자 ARN:

```text
$ aws sts get-caller-identity
(출력 원문)
```

## 2. 인스턴스 생성과 접속

### 생성한 자원 조회

```text
(STEP 2-3의 명령어와 출력 원문)
```

### 키페어

- 이름: practice-key
- 생성 시각:
- 보관 위치: (예: 내 PC 사용자 폴더의 .ssh, 저장소 밖)

### 보안 그룹의 SSH 22/tcp 허용 출처

```text
(명령어와 출력 원문)
```

### 접속 전 키 파일 권한

```text
(명령어와 출력 원문)
```

### 접속 후 명령어 실행

```text
(ssh, hostname, whoami, 인스턴스 ID 확인 명령어와 출력 원문)
```

## 3. 웹 서버 응답 확인

```text
(설치, 실행, 페이지 작성 명령어)
```

```text
$ curl -I http://localhost
(상태줄과 Server 줄이 포함된 출력 원문)
```

## 4. AI API 호출

### AI 서비스와 데이터 정책

- 서비스:
- 정책 페이지 주소와 확인한 날짜:
- 입력한 내용이 쓰이는 방식 요약:

### 키를 환경변수로 설정한 기록 (키 값 제외)

```text
(명령어와 출력 원문)
```

- 이 방법을 고른 이유: (직접 작성)
- 키 값이 저장될 수 있는 곳: (직접 작성)

### 호출 코드

```python
(call_once.py 내용)
```

### 요청과 응답 원문

```text
$ python3 ~/call_once.py
(요청, 상태 코드, 응답 본문 전체)
```

- 응답에 적힌 모델 이름과 사용량:

### 남은 키 값 확인과 제거

```text
(검사 명령어와 결과)
```

## 5. 보너스: 껐다 켰을 때 남는 것과 사라지는 것

### 끄기 전

```text
(출력 원문)
```

### 꺼진 동안

```text
(출력 원문)
```

### 다시 켠 뒤

```text
(출력 원문)
```

### 비교표

| 항목 | 끄기 전 | 다시 켠 뒤 | 남음 / 사라짐 |
|---|---|---|---|
| 인스턴스 ID | | | |
| EBS 볼륨 ID | | | |
| 보안 그룹 ID | | | |
| 키페어로 접속 | | | |
| 사설 IPv4 주소 | | | |
| 공인 IPv4 주소 | (처음 주소) | 새 주소로 바뀜 (값은 체크리스트 참고) | |
| LaunchTime | | | |
| 디스크 파일 | | | |
| 메모리 파일 | | | |
| 환경변수 | | | |
| 직접 실행한 프로그램 | | | |
| 웹 서버(자동 실행) | | | |
| 웹 페이지 | | | |

### 서버를 오래 켜 두게 될 때 먼저 확인할 것

(직접 작성)
~~~~

</details>

<details>
<summary><b>docs/cleanup-checklist.md 양식 펼치기</b></summary>

~~~~markdown
# 클라우드 자원 점검 및 정리 체크리스트

- 리전: ap-northeast-2 (서울)
- 시각 기준: (UTC 또는 한국 시각 중 하나)

## 요금 플랜과 예상 비용

- 요금 플랜: (무료 / 유료)
- 무료 사용 조건과 추가 과금 가능 여부:
- 예산 알림: (설정함 / 무료 플랜이라 해당 없음)
- 예상 비용과 계산:

## 자원 목록

| 자원 | 식별자 | 생성 시각 | 과금 시작 시점 | 정리 후 조회 결과 |
|---|---|---|---|---|
| EC2 인스턴스 | | | | |
| 키페어 | | | | |
| EBS 볼륨 | | | | |
| 보안 그룹 | | 해당 없음 | | |
| 공인 IPv4 주소 | (다시 켠 뒤의 주소) | 해당 없음 | | |

## 정리 작업

- [ ] 인스턴스 종료
- [ ] 키페어 삭제
- [ ] 보안 그룹 삭제
- [ ] EBS 볼륨이 남지 않은 것 확인
- [ ] 내 PC의 키 파일 삭제
- [ ] 서버에 남은 API 키 흔적 제거

## 정리 후 다시 조회한 결과

```text
(STEP 6-3의 명령어와 출력 원문)
```

내 PC의 키 파일 삭제 확인:

```text
(STEP 6-4의 명령어와 출력 원문)
```

## CloudTrail 이벤트

```text
(RunInstances, TerminateInstances의 시각, 사용자, 인스턴스 ID가 보이는 출력 원문)
```

## 자원별 과금 설명

(직접 작성: 자원마다 언제부터 비용이 나가는지, 이번 실습에서 비용이 발생했는지)

참고한 공식 문서:

-
~~~~

</details>

<details>
<summary><b>docs/troubleshooting.md 양식 펼치기</b></summary>

~~~~markdown
# 오류 및 조치 기록

## 1. (오류를 한 줄로 요약)

- 발생한 단계: (예: STEP 2-5)
- 실행한 곳: (내 PC / CloudShell / 서버)

실행한 명령어와 오류 메시지 원문:

```text
(그대로 붙이기)
```

- 원인을 좁힌 과정: (직접 작성)
- 조치: (무엇을 어떻게 바꿨는지)

조치 후 결과:

```text
(다시 실행한 명령어와 출력 원문)
```
~~~~

</details>

---

## 10. 스스로 설명해 보기

문서를 보지 않고 답할 수 있으면 과제 목표를 이룬 것입니다.

| 목표 | 질문 |
|---|---|
| 1. IAM과 리전 | 루트 계정으로 실습하면 왜 위험한가? 리전을 잘못 고르면 어떤 일이 생기나? |
| 2. EC2와 키페어 | 키 파일을 잃어버리면 어떻게 되나? 22번 포트를 모두에게 열면 왜 위험한가? |
| 3. 웹 서버 | 서버 안에서는 200이 나오는데 내 PC 브라우저에서는 왜 열리지 않나? |
| 4. AI API와 키 | 키를 코드에 적으면 왜 안 되나? 환경변수에 넣으면 완전히 안전한가? |
| 5. 정리와 비용 | 서버를 중지만 하고 종료하지 않으면 무엇에 요금이 나가나? 다 지웠다는 것을 어떻게 증명하나? |
| 6. 오류 기록 | `timed out`과 `Permission denied`는 원인이 어떻게 다른가? |

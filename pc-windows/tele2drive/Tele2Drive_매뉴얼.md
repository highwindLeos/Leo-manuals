# Tele2Drive 무료 클라우드 드라이브 매뉴얼

> **Telegram이 기본 제공하는 무료 저장소를 윈도우 가상 드라이브(T: 등)로 연결하는 오픈소스 도구 — 설치·설정·활용·주의사항 실무 매뉴얼**

| 항목 | 내용 |
|---|---|
| 원본 영상 | Tech2AI, 「Google Drive 안녕! 윈도우에서 무료 무제한 클라우드 스토리지 사용하기」 — <https://youtu.be/K3-xP5RgoFw> |
| 도구 | Tele2Drive (영어 포크 · 오픈소스) — <https://github.com/dimzfrantic/Tele2Drive> |
| 원본 프로젝트 | Xerife TeleDisco (포르투갈어 원본) — <https://github.com/XerifeTech-code/xerife-teledisco> |
| 기준 버전 | Tele2Drive v0.11.1 (Beta), 2026-12-10 릴리스 |
| 지원 환경 | Windows 10 / 11 (64-bit) · Telegram 계정 · 안정적인 인터넷 연결 |
| 정리일 | 2026-12-21 |

목차

1. [개요 및 작동 원리](#1-개요-및-작동-원리)
2. [필수 링크 및 사전 준비](#2-필수-링크-및-사전-준비)
3. [단계별 설치 및 연결 가이드](#3-단계별-설치-및-연결-가이드)
4. [실전 사용법 및 권장 설정](#4-실전-사용법-및-권장-설정)
5. [반드시 알아야 할 주의사항 · 데이터 손실 위험](#5-반드시-알아야-할-주의사항--데이터-손실-위험)
6. [최종 체크리스트](#6-최종-체크리스트)

---

## 1. 개요 및 작동 원리

**Tele2Drive**는 Telegram이 기본 제공하는 무료 클라우드 저장소(단일 파일 **2GB** · 프리미엄 **4GB** 제한) 위에 **Windows 가상 드라이브(표시 용량 1PB, 예: `T:`)**를 얹어 주는 오픈소스 도구입니다. 포르투갈어 원본 프로그램 **Xerife TeleDisco**를 영어로 옮겨 다시 만든 포크(fork)로, 설치하면 탐색기에 USB 메모리처럼 드라이브 문자가 하나 생깁니다.

### 작동 흐름

```text
[Windows 탐색기] ──► [가상 드라이브 T: (1PB 표시)] ──► [Tele2Drive] ──► [내 Telegram 비공개 채널]
 복사·열기·삭제          WinFSP + rclone 가상 드라이브        내 API 키로 로그인        파일 = 메시지
```

### 핵심 원리 4가지

1. **폴더 = 비공개 채널 (양방향 동기화)**
   드라이브에 폴더를 만들면 내 Telegram 계정에 같은 이름의 **비공개 채널**이 생성되고, 파일이 그 안에 업로드됩니다. 반대로 Telegram에서 만든 비공개 채널은 드라이브의 폴더가 됩니다. 채널 이름을 바꾸면 폴더 이름도 바뀝니다.
2. **2GB 초과 파일은 자동 분할 · 재조립**
   2GB가 넘는 파일(예: 3.88GB)은 자동으로 1.86GB 등 여러 조각으로 분할 업로드되고, 열거나 재생할 때 자동으로 재조립됩니다. 원본과 다운로드본의 **SHA-256 해시 일치**가 검증되었습니다.
3. **다른 PC에서도 같은 폴더·파일 구조**
   채널에 고정된 작은 **인덱스 파일(드라이브 맵)** 덕분에, 다른 PC에서 같은 계정으로 로그인해도 동일한 폴더·파일 구조를 그대로 볼 수 있습니다.
4. **1PB 표시는 시각적 표기**
   1PB는 Windows가 '디스크 공간 부족' 경고를 띄우지 않도록 하는 시각적 표기일 뿐, 실제로 Telegram이 1PB를 보장하는 것은 아닙니다.

### 전제 조건

- Windows 10 / 11 **64-bit**
- Telegram 계정
- 안정적인 인터넷 연결 (영상 테스트 기준 업로드 약 **10GB/시간**)
- 설치 시 **WinFSP** 드라이버 설치 동의(관리자 권한 필요)

---

## 2. 필수 링크 및 사전 준비

| 구분 | 주소 (URL) | 용도 |
|---|---|---|
| Tele2Drive (GitHub 릴리스) | <https://github.com/dimzfrantic/Tele2Drive> | 설치 파일(.exe) 다운로드 · SHA256 값 확인 · 최신 릴리스 공지 |
| 원본 프로젝트 (Xerife TeleDisco) | <https://github.com/XerifeTech-code/xerife-teledisco> | 포르투갈어 원본 소개 및 크레딧 |
| Telegram API 개발 도구 | <https://my.telegram.org/> | 개인 API ID · API Hash 발급 (Step 1) |
| 악성코드 검사 (선택) | <https://www.virustotal.com/> | 다운로드 파일의 백신 탐지 여부 확인 |

**릴리스 정보 참고** — 2026-12-10 기준 최신 릴리스는 **v0.11.1 (Beta)**이며, 두 가지 파일로 배포됩니다.

- `Tele2Drive-Public-Setup.exe` — 설치형 (바로 가기 생성 · Windows 시작 시 자동 실행 · WinFSP 설치 포함)
- `Tele2Drive-Public-Portable.exe` — 포터블 (설치 없이 실행, `.exe` 옆 `Tele2Drive-dados` 폴더에 데이터 저장)

공개 빌드에는 앱 키가 포함되어 있지 않아, 첫 실행 시 본인이 발급받은 API 키(`api_id` / `api_hash`)를 입력합니다.

---

## 3. 단계별 설치 및 연결 가이드

아래 4단계를 순서대로 진행하세요. 버튼·탭 이름은 영문 UI 기준이며, **굵은 글씨**는 화면에 그대로 보이는 메뉴 이름입니다.

### Step 1. 개인 Telegram API ID & API Hash 발급 (`my.telegram.org`)

영상에서 강조한 핵심 단계입니다.

1. <https://my.telegram.org/> 접속 → 전화번호로 로그인합니다.
   - **인증 코드는 SMS가 아니라 Telegram 앱 내 메시지로 도착합니다.**
2. **API development tools** 클릭 → **App title** · **Short name** 입력 → **Platform: Desktop** 선택 → URL는 비워 두고 **Create application** 클릭.
3. 발급된 **API ID**(숫자)와 **API Hash**(문자열)를 메모장에 따로 저장하고, **비밀번호처럼 비밀 유지**합니다.

> **왜 내 키를 써야 하나**
> 앱 내장 공용 키를 쓰면 모든 사용자와 키를 공유하게 됩니다. 키가 차단(공개 키 오류)될 경우 전 사용자가 동시에 잠기므로, 반드시 본인 계정으로 발급받은 키를 입력하세요.

### Step 2. 안전하게 다운로드 및 무결성·보안 검증 (`GitHub Releases`)

1. GitHub Releases에서 설치 파일(`.exe`)을 다운로드하고, 페이지에 표시된 **SHA256** 값을 복사합니다.
2. PowerShell에서 아래 명령으로 파일 해시를 확인 → 출력된 해시값과 GitHub의 SHA256 값이 **일치**하는지 비교합니다.

```powershell
Get-FileHash "C:\Path\To\DownloadedFile.exe" -Algorithm SHA256
```

3. (선택) <https://www.virustotal.com/>에 파일을 업로드해 백신 탐지 여부를 확인합니다. — 영상 확인 시 **0/61 클린**.

> 경로 `C:\Path\To\DownloadedFile.exe`는 실제 다운로드한 파일 경로로 바꿔 입력하세요. 해시는 64자리이며 대소문자는 구분하지 않습니다.

### Step 3. 설치 및 WinFSP 드라이버 설치 (`Setup.exe`)

1. 설치 파일을 실행합니다. **"Windows의 PC 보호"(SmartScreen)** 경고가 뜨면 **추가 정보 → 실행**을 클릭합니다. (유료 코드 서명 인증서가 없어서 뜨는 경고입니다.)
2. 설치 중 **WinFSP** 설치 여부를 물으면 **반드시 예(Yes)**를 선택합니다.
   - WinFSP가 있어야 Windows가 이를 실제 드라이브로 인식합니다.
   - **WinFSP를 설치하지 않으면 파일당 50MB로 제한됩니다.**
3. 참고: 설치형은 바로 가기 생성과 Windows 시작 시 자동 실행을 등록합니다. 설치 없이 쓰려면 같은 페이지의 `Tele2Drive-Public-Portable.exe`를 사용합니다.

### Step 4. 계정 연결 및 가상 드라이브 확인 (`QR 로그인`)

1. Tele2Drive 실행 → 발급받은 **API ID**와 **API Hash** 입력 → **Save & Continue** 클릭.
2. 스마트폰 Telegram 앱 → **설정(Settings) → 기기(Devices) → 데스크톱 기기 연결(Link Desktop Device)** → 화면의 **QR 코드 스캔**.
3. '내 PC'에 **1PB 무료 가상 드라이브(예: T:)**가 마운트된 것을 확인합니다.

> **1PB 표시에 대해**
> 1PB는 Windows가 '디스크 공간 부족' 경고를 띄우지 않도록 하는 시각적 표기일 뿐, 실제 Telegram이 1PB를 보장하는 것은 아닙니다.

---

## 4. 실전 사용법 및 권장 설정

### 기본 사용

- **파일 업로드 · 폴더 정리** — 일반 드라이브처럼 탐색기에서 **드래그 앤 드롭**으로 복사·이동합니다. 드라이브에 만든 폴더는 내 Telegram 계정의 같은 이름 비공개 채널이 됩니다.
- **영상 스트리밍** — 가상 드라이브에서 **바로 재생**할 수 있습니다(전체 다운로드 없이 스트리밍). 다만 탐색 바를 이동하면 **2~4초 버퍼링**이 있어 **시청용으로는 좋지만 영상 편집 작업용으로는 비추천**합니다.

### 추천 설정 3가지 (Options)

#### ① 업로드 모드 — Direct Upload (기본값) vs Disk Cache Mode

| 구분 | Direct Upload (기본값) | Disk Cache Mode |
|---|---|---|
| 업로드 방식 | C 드라이브 용량을 쓰지 않고 바로 업로드 | 복사 완료가 빠르고, 백그라운드에서 업로드 |
| 로컬 공간 | 로컬 캐시 사용 안 함 | 로컬 디스크 캐시 공간 사용 → C 드라이브 용량 주의 |
| 파일 직접 편집 | 불가 | 드라이브 내 파일 직접 편집 가능 |

#### ② 개인 파일 암호화 (Encryption) — 기본값 Off

기본값은 꺼짐(Off)입니다. 켜면 PC에서 암호화한 뒤 업로드되어 Telegram 측에서도 열람할 수 없습니다(AES-256).

> **주의** — 비밀번호를 분실하면 복구 불가하며, 모바일 Telegram 앱에서 해당 파일을 바로 열 수 없습니다.

#### ③ 자동 동기화 (Sync 탭) & 마운트 해제 (Unmount)

- 자동 동기화(Sync 탭)는 기본 **15분 간격**입니다. PC가 느려지면 주기를 조정하거나 끌 수 있습니다.
- 기존 대화가 있는 계정이면 **Chats to sync** 목록을 확인하세요 (기본 **Saved Messages** 체크됨).
- 전송 중 문제가 발생하면 **Unmount** 버튼이 긴급 정지 역할을 합니다.

---

## 5. 반드시 알아야 할 주의사항 · 데이터 손실 위험

> **위험 — 종료 전 전송 목록(Transfers) 확인 필수**
> 탐색기에서 복사가 끝난 것처럼 보여도 백그라운드 업로드가 진행 중일 수 있습니다. PC 종료 전 Tele2Drive 앱의 **Transfers** 목록이 비어 있는지 반드시 확인하세요. **전송 취소 버튼이 없으므로** 중단하려면 **Unmount**가 필요합니다.

> **주의 — 삭제 동기화, 백업 사본 없음**
> 가상 드라이브에서 파일을 삭제하면 **Telegram 채널에서도 삭제**됩니다. 백업 사본이 남지 않으니 지우기 전에 한 번 더 확인하세요.

> **주의 — 베타 상태 및 계정 정지 위험**
> 현재 **베타 앱**이며 비공식 클라이언트로 로그인되므로 Telegram 개발자 정책상 관찰 대상이 될 수 있습니다. 대용량 덤프 업로드(댓글에서도 400GB 업로드 후 계정 차단 · 데이터 유실 사례 보고)나 저작권 위반 파일 업로드는 피하세요.

> **결론 — 활용 포지션**
> 주 저장 장치(SSD/HDD)나 유일한 백업을 대체할 수 없습니다. **사진 · 과거 프로젝트 · 아카이브의 '무료 2차 사본(보조 보관함)' 용도로만** 활용하세요.

---

## 6. 최종 체크리스트

- [ ] API ID · API Hash를 따로 저장하고 비밀 유지
- [ ] 다운로드 파일 SHA256 값 일치 확인
- [ ] 설치 중 WinFSP 설치 예(Yes) 선택
- [ ] PC 종료 전 Transfers 목록 비어 있는지 확인

---

### 출처

- 원본 영상: Tech2AI — 「Google Drive 안녕! 윈도우에서 무료 무제한 클라우드 스토리지 사용하기」 <https://youtu.be/K3-xP5RgoFw>
- Tele2Drive (GitHub): <https://github.com/dimzfrantic/Tele2Drive>
- Xerife TeleDisco 원본 (GitHub): <https://github.com/XerifeTech-code/xerife-teledisco>
- Telegram API 개발 도구: <https://my.telegram.org/>
- VirusTotal: <https://www.virustotal.com/>

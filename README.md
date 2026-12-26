# 📚 Leo-manuals

생활에 바로 써먹을 수 있는 **매뉴얼 · 가이드 · 레시피 · 가격 비교표**를
읽기 좋은 **Markdown(MD)** 과 A4 출력용 **PDF** 로 함께 정리한 저장소입니다.

- GitHub 웹·모바일에서는 각 문서의 **MD 보기** 링크로 내용을 바로 읽을 수 있습니다.
- 인쇄가 필요할 때는 **PDF 보기** 링크에서 A4 출력용 PDF를 내려받아 사용하세요.

---

## 📂 폴더 구조

```text
Leo-manuals/
├── README.md
├── ai-tools/
│   └── agent-village/                 # 에이전트빌리지 사용 설명서 (Claude 데스크톱 앱 세션 마을)
│       ├── 에이전트빌리지_사용_설명서.md
│       └── 에이전트빌리지_사용_설명서.pdf
├── pc-windows/
│   └── tele2drive/                     # 윈도우 가상 드라이브(Tele2Drive)
│       ├── Tele2Drive_매뉴얼.md
│       └── Tele2Drive_매뉴얼.pdf
└── life-recipes/
    ├── airfryer-recipes/               # 초간단 에어프라이어·오븐 레시피
    │   ├── 초간단_레시피_모음.md
    │   └── 초간단_레시피_모음_A4.pdf
    └── meat-price-comparison/          # 코스트코·트레이더스 정육 가격 비교
        ├── 코스트코_트레이더스_고기_가격비교.md
        └── 코스트코_트레이더스_고기_가격비교_A4.pdf
```

---

## 📑 문서 목차

| 카테고리 | 문서명 | 설명 | 텍스트 | PDF |
|---|---|---|---|---|
| AI · 도구 | **에이전트빌리지 사용 설명서** | 클로드 데스크톱 앱(코드 탭)의 세션들을 RPG 마을 주민으로 보여 주고 주민을 눌러 지시하는 앱의 사용자용 매뉴얼 — 화면 구성·지시 보내기·우체부 붙이기·캐릭터/배경·코덱스·제미나이 주민·폰으로 보기·이웃 빌리지·업데이트·문제 해결·폴더 구조 (HANDOFF.md 기준, A4 6페이지) | [MD 보기](ai-tools/agent-village/에이전트빌리지_사용_설명서.md) | [PDF 보기](ai-tools/agent-village/에이전트빌리지_사용_설명서.pdf) |
| PC · Windows | **Tele2Drive 무료 클라우드 드라이브 매뉴얼** | Telegram 무료 저장소를 윈도우 가상 드라이브(T:)로 연결하는 오픈소스 도구 Tele2Drive의 설치·설정·활용·주의사항 실무 매뉴얼 (A4 3페이지) | [MD 보기](pc-windows/tele2drive/Tele2Drive_매뉴얼.md) | [PDF 보기](pc-windows/tele2drive/Tele2Drive_매뉴얼.pdf) |
| 생활 · 레시피 | **초간단 레시피 모음 6종** | ① 에어프라이어 '액체 반죽' 피자 ② 치즈크러스트 또띠아 피자 ③ 4칸 접기 파라타 토스트 ④ 라이스페이퍼 미니 피자 ⑤ 감자 베이스 닭가슴살 피자 ⑥ 시판 국수 장국 볶음우동 — 재료·만드는 법·팁·출처 (A4 3페이지, 반 장 절취 출력용) | [MD 보기](life-recipes/airfryer-recipes/초간단_레시피_모음.md) | [PDF 보기](life-recipes/airfryer-recipes/초간단_레시피_모음_A4.pdf) |
| 생활 · 장보기 | **코스트코 · 트레이더스 고기 가격 비교표** | 코스트코 정육 20품목 · 트레이더스 홀세일 클럽 정육 19품목을 돼지고기/소고기로 나눠 100g · 600g(1근) · 1kg 환산 가격으로 비교 (2026년 8~9월 매장 확인 기준, A4 2페이지) | [MD 보기](life-recipes/meat-price-comparison/코스트코_트레이더스_고기_가격비교.md) | [PDF 보기](life-recipes/meat-price-comparison/코스트코_트레이더스_고기_가격비교_A4.pdf) |

---

## 📖 문서별 요약

### 🤖 AI · 도구

- **[에이전트빌리지 사용 설명서](ai-tools/agent-village/에이전트빌리지_사용_설명서.md)** ([PDF](ai-tools/agent-village/에이전트빌리지_사용_설명서.pdf))
  - 클로드 데스크톱 앱(코드 탭) 세션을 RPG 마을 주민으로 표시·지시하는 앱
  - 화면 구성(조직도·상태 색 초록/빨강/회색·사용량 판)과 지시 보내기(엔터·⚡ 지금 보내기·우클릭 메뉴)
  - 지시 전달에 꼭 필요한 우체부 모드(`village-mail`, `data/heartbeat.json` 10초 확인) 붙이기와 전달 전용 우체부
  - 캐릭터·배경 교체 규칙, 코덱스(`codex`)·제미나이(`agy`) 주민과 주민 간 대화 API
  - 폰으로 보기(테일스케일), 일촌·이웃 빌리지(GitHub 비공개 저장소), 업데이트(`data/` 유지), 문제 해결 표, 폴더 구조
  - 원문: `HANDOFF.md` 기준으로 정리한 사용자용 매뉴얼 (A4 6페이지 PDF)

### 🖥️ PC · Windows

- **[Tele2Drive 무료 클라우드 드라이브 매뉴얼](pc-windows/tele2drive/Tele2Drive_매뉴얼.md)** ([PDF](pc-windows/tele2drive/Tele2Drive_매뉴얼.pdf))
  - Telegram의 무료 클라우드 저장소를 Windows 가상 드라이브(예: `T:`, 표시 용량 1PB)로 마운트하는 오픈소스 도구 Tele2Drive(v0.11.1 Beta 기준) 안내
  - Telegram API ID/Hash 발급 → 릴리스 파일 SHA-256 검증 → WinFSP 포함 설치 → QR 로그인까지 4단계
  - 업로드 모드, 개인 파일 암호화, 자동 동기화 등 권장 설정과 데이터 손실 위험·주의사항, 최종 체크리스트 수록
  - 원본 영상: Tech2AI (YouTube) — <https://youtu.be/K3-xP5RgoFw>

### 🍕 생활 · 레시피

- **[초간단 레시피 모음 6종](life-recipes/airfryer-recipes/초간단_레시피_모음.md)** ([PDF](life-recipes/airfryer-recipes/초간단_레시피_모음_A4.pdf))
  - ① 에어프라이어 '액체 반죽' 피자 — Airfryer Küche (<https://www.youtube.com/watch?v=PPiLr9oC4n8>)
  - ② 치즈크러스트 또띠아 피자 — 갱스홈쿡 (<https://www.youtube.com/shorts/0rYIheoZeNc>)
  - ③ 4칸 접기 파라타 토스트 — 맛도리팸 레시피 (<https://www.youtube.com/shorts/1RL8N6wTrTI>)
  - ④ 라이스페이퍼 미니 피자 — 뚜나나 (<https://www.youtube.com/shorts/51CN0X_zTb4>)
  - ⑤ 감자 베이스 닭가슴살 피자 — Culinary Masterpieces (<https://www.youtube.com/watch?v=KPqSQxiX8fA>)
  - ⑥ 시판 국수 장국 볶음우동 — 사용자 제공 레시피 (영상 출처 없음)
  - PDF는 A4 3페이지로, 페이지 가운데 절취선을 따라 잘라 반 장씩 레시피 카드로 쓸 수 있습니다. (3페이지 상·하단 모두 레시피 6종으로 채움)

### 🥩 생활 · 장보기

- **[코스트코 · 트레이더스 고기 가격 비교표](life-recipes/meat-price-comparison/코스트코_트레이더스_고기_가격비교.md)** ([PDF](life-recipes/meat-price-comparison/코스트코_트레이더스_고기_가격비교_A4.pdf))
  - 1페이지: 코스트코 정육 20품목 (돼지고기 9 · 소고기 11)
  - 2페이지: 트레이더스 홀세일 클럽 정육 19품목 (돼지고기 9 · 소고기 10)
  - 품목별 100g · 600g(1근) · 1kg 환산 가격을 나란히 비교 (2026년 8~9월 매장 확인 기준, 지점·행사에 따라 변동 가능)

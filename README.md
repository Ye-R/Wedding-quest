# YELIM ♥ SEUNG WOO — Wedding Quest

예림 & 승우의 청첩 모임(청모) 손님들을 위한 게임보이 도트 감성 미니 게임 **「청모 럭키 스크래치」** 입니다.
`index.html` 파일 하나로 동작하며(사진·폰트·QR 생성기 모두 파일 안에 내장), 별도 서버나 빌드 없이 열면 바로 실행됩니다.

## 구성 (v2 · 웨딩 레트로 리디자인)
- **초대·뽑기** — 모시는 글 초대 카드 + PLAYER 1·2 카드 + 청모 럭키 스크래치(당첨 확률 40%) + 오늘의 아이스브레이킹 미션
- **투표** — 마요르카 허니문 액티비티 4개 중 1표
- **방명록** — 닉네임 + 축하 한 줄 (이름마다 다른 픽셀 이모지 배지)
- **약도·QR** — 퀘스트 카드(구글 캘린더에 저장 · 카카오맵 · 주소 복사) + 현재 주소로 QR 자동 생성 · PNG 저장

## 부가 기능
- 결혼식(2027-05-22 12:30 KST)까지 남은 날짜 **D-DAY** 표시
- `?to=지민` 처럼 이름을 붙여 열면 인트로에 `WELCOME, 지민!` 인사
- 헤더의 🔊 버튼으로 8-bit 효과음 토글 (기본 꺼짐)
- 비밀 관리자 모드: 상단 ♥♥♥ 5연타 — 다음 1회 1등 고정, 1등 경품명 변경, QR 1등 링크 모드(`?win=1`), 인트로 다시 보기

## GitHub Pages
이 저장소는 GitHub Pages로 바로 배포됩니다.
- 주소: https://ye-r.github.io/Wedding-quest/
- `main` 브랜치 루트의 `index.html` 을 그대로 서빙합니다. (Settings → Pages → Deploy from a branch → `main` / `/ (root)`)
- `main` 에 push 하면 1~2분 안에 자동 반영됩니다.

## 방명록·투표 저장 (선택)
연결하지 않아도 모든 기능이 방문자 기기의 `localStorage` 기준으로 동작합니다.
여러 명이 같은 방명록·투표 결과를 보게 하려면 Google Apps Script 웹 앱을 연결하세요.
- 페이지 주소에 `?api=<웹 앱 URL>` 을 붙이거나 `index.html` 의 `API_URL` 에 배포 URL을 넣으면 방명록과 투표가 Google 스프레드시트에 저장·동기화됩니다.

## Credits
- Galmuri11 — quiple, SIL Open Font License 1.1
- Press Start 2P — CodeMan38, SIL Open Font License 1.1
- qrcode-generator 1.4.4 — Kazuhiko Arase, MIT License

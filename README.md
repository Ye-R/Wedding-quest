# YELIM ♥ SEUNG WOO — Wedding Quest

예림 & 승우의 청첩 모임(청모) 손님들을 위한 게임보이 도트 감성 미니 게임 **「청모 럭키 스크래치」** 입니다.
`index.html` 파일 하나로 동작하며(사진·폰트·QR 생성기 모두 파일 안에 내장), 별도 서버나 빌드 없이 열면 바로 실행됩니다.

## 구성
- **럭키 스크래치** — 긁어서 경품 확인 (당첨 확률 40%)
- **마요르카 허니문 액티비티 투표** — 신혼여행 액티비티 4개 중 1표
- **도트 방명록** — 닉네임 + 축하 한 줄
- **QR 카드** — 현재 주소(또는 공유 링크)로 QR 자동 생성 · PNG 저장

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

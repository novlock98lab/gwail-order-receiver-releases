# 과일양품 주문 접수 — 지점 매장 PC 배포

강동점·다산점 매장 Windows PC 주문 접수 프로그램(`GwailOrderReceiver.exe`)의 **공개 배포 저장소**입니다.
빌드된 exe 패키지(zip)만 올라옵니다 — 소스와 비밀번호·세션 토큰·매장 API 키·설정 파일은 없습니다.

- 최신 릴리스: https://github.com/novlock98lab/gwail-order-receiver-releases/releases/latest
- 다운로드 파일: `GwailOrderReceiver-v0.4.2-windows.zip` (압축을 풀고 `GwailOrderReceiver.exe` 실행)
- 현재 버전 메타: [`version.json`](version.json)
- 소스 저장소(비공개): `novlock98lab/gwail-order-receiver` · 빌드는 GitHub Actions `windows-latest`

## 설치 (매장 PC)
1. 최신 릴리스에서 `GwailOrderReceiver-v0.4.2-windows.zip` 를 받아 압축을 풉니다(예: `C:\과일양품주문접수\`). `GwailOrderReceiver.exe` 실행.
2. **`과일양품 주문 접수 · 지점 로그인`** 창에서 본사에서 받은 지점 아이디·비밀번호로 로그인합니다.
   - 아이디: `gangdong`(강동점) · `dasan`(다산점) · `admin`(전체 관리자)
   - 비밀번호 원문은 양효 님 Pickle 앱 → 보관함(vault)의 `GWAIL_PW_GANGDONG` / `GWAIL_PW_DASAN` / `GWAIL_PW_ADMIN` 에서 확인합니다.
   - 비밀번호는 이 PC에 저장하지 않으며, 로그인하면 30일 세션 토큰만 `%APPDATA%\gwail-order-receiver\config.json` 에 저장됩니다.
3. `⚙ 설정 → 🖨 USB 감열식 프린터` 에서 프린터를 고르고 `🧾 테스트 인쇄` 로 글자를 확인한 뒤 `드라이런 모드` 체크를 끄고 다시 테스트 인쇄 → 실제 영수증 출력 확인.
   - `프린터 용지 폭 (칸 수)` 는 국내 80mm 표준 **`42칸`** 이 기본입니다(강동점 USB 프린터 실측). 줄 끝이 넘치면 `40칸`·`38칸` 으로 줄여 보세요.
   - `⚙ 설정` 에서 로그아웃 · 비밀번호 변경 · 고급(비상용 API 키 연결) 을 할 수 있습니다.
4. v0.4.0·v0.4.1에서 자동 업데이트가 SSL 인증서 오류(`CERTIFICATE_VERIFY_FAILED`)로 실패한다면, 이 **v0.4.2 zip을 받아 `GwailOrderReceiver.exe` 를 한 번만 덮어쓰세요** — v0.4.2부터는 자동 업데이트 SSL 검증이 exe 안의 certifi CA로 정상 동작합니다.

## 바뀐 내용 (v0.4.2)
- **영수증 왼쪽 정렬**: 상호(`과일양품 강동점`)와 티켓 제목만 가운데 정렬, `[배달 주소]`~`수저·포크`·`[주문내역]`·사업자 정보까지 그 아래 모든 섹션을 왼쪽 정렬로 고정했습니다(실제 80mm 출력 + 미리보기 동일).
- **`⚙ 설정 → 🧾 영수증 글꼴 · 강조`**: 주문번호 / 배달 요청사항 / 고객 요청사항 / 수저·포크 4항목 각각 **굵게 ON/OFF + 글자 크기(보통 1×1 / 세로 큼 1×2 / 크게 2×2)**. 2×2는 한 줄 폭이 절반(42칸→21칸)이라 자동 줄바꿈됩니다. `config.json` 의 `receipt_style` 에 저장됩니다.
- **`⚙ 설정 → 🔔 주문 알림음`**: 음성 알림 6종(여자 하이톤 1~3 · 남자 1~3, exe 내장 MP3) + 효과음 6종(차임·벨) · `🔊 미리듣기` · 볼륨 10~100% · 반복(1회 / 2회 / 접수할 때까지 반복). 접수·거절·음소거 시 반복이 즉시 멈춥니다. `sound_preset` / `sound_volume` / `sound_repeat` 저장.
- **자동 업데이트 SSL 오류 영구 수정**: exe 안에 `certifi` CA를 번들하고 모든 HTTPS 요청에 적용해 `unable to get local issuer certificate (_ssl.c:1010)` 문제를 해결했습니다. **v0.4.2가 마지막 수동 덮어쓰기**입니다.

## 이전 바뀐 내용 (v0.4.1)
- 실제 80mm 감열 프린터 인쇄 폭에 맞춰 기본 영수증 폭을 **48칸 → 42칸**으로 고쳤습니다(구분선·양끝 정렬·줄바꿈 모두 42칸 기준).
- `⚙ 설정 → 프린터 용지 폭 (칸 수)`: `42칸 (국내 80mm 표준 · 기본)` / `40칸 (좁은 80mm)` / `38칸` / `48칸 (해외/넓은 80mm)` / `32칸 (58mm 용지)` — `config.json` 의 `printer_columns` 에 저장되고, 없으면 42칸으로 동작합니다.
- 영수증 미리보기 제목 아래에 현재 폭 표시(`80mm · 42칸`).
- 테스트 결제 표기를 `테스트결제(0원)` 으로 짧게 정리했습니다.

매장 PC 프로그램은 시작할 때 이 저장소의 최신 릴리스에서 새 버전을 확인하고 `⬆ 새 버전 받기` 로 스스로 교체·재실행합니다.

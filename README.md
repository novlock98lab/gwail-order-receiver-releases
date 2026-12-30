# 과일양품 주문 접수 — 지점 매장 PC 배포

강동점·다산점 매장 Windows PC 주문 접수 프로그램(`GwailOrderReceiver.exe`)의 **공개 배포 저장소**입니다.
빌드된 exe 패키지(zip)만 올라옵니다 — 소스와 비밀번호·세션 토큰·매장 API 키·설정 파일은 없습니다.

- 최신 릴리스: https://github.com/novlock98lab/gwail-order-receiver-releases/releases/latest
- 다운로드 파일: `GwailOrderReceiver-v0.4.1-windows.zip` (압축을 풀고 `GwailOrderReceiver.exe` 실행)
- 현재 버전 메타: [`version.json`](version.json)
- 소스 저장소(비공개): `novlock98lab/gwail-order-receiver` · 빌드는 GitHub Actions `windows-latest`

## 설치 (매장 PC)
1. 최신 릴리스에서 `GwailOrderReceiver-v0.4.1-windows.zip` 를 받아 압축을 풉니다(예: `C:\과일양품주문접수\`). `GwailOrderReceiver.exe` 실행.
2. **`과일양품 주문 접수 · 지점 로그인`** 창에서 본사에서 받은 지점 아이디·비밀번호로 로그인합니다.
   - 아이디: `gangdong`(강동점) · `dasan`(다산점) · `admin`(전체 관리자)
   - 비밀번호 원문은 양효 님 Pickle 앱 → 보관함(vault)의 `GWAIL_PW_GANGDONG` / `GWAIL_PW_DASAN` / `GWAIL_PW_ADMIN` 에서 확인합니다.
   - 비밀번호는 이 PC에 저장하지 않으며, 로그인하면 30일 세션 토큰만 `%APPDATA%\gwail-order-receiver\config.json` 에 저장됩니다.
3. `⚙ 설정 → 🖨 USB 감열식 프린터` 에서 프린터를 고르고 `🧾 테스트 인쇄` 로 글자를 확인한 뒤 `드라이런 모드` 체크를 끄고 다시 테스트 인쇄 → 실제 영수증 출력 확인.
   - `프린터 용지 폭 (칸 수)` 는 국내 80mm 표준 **`42칸`** 이 기본입니다(강동점 USB 프린터 실측). 줄 끝이 넘치면 `40칸`·`38칸` 으로 줄여 보세요.
   - `⚙ 설정` 에서 로그아웃 · 비밀번호 변경 · 고급(비상용 API 키 연결) 을 할 수 있습니다.
4. v0.4.0 이하를 쓰고 있다면 앱을 껐다 켠 뒤 `⚙ 설정 → ⬆ 새 버전 받기` 로 업데이트하고, 첫 화면에서 지점 로그인을 합니다.

## 바뀐 내용 (v0.4.1)
- 실제 80mm 감열 프린터 인쇄 폭에 맞춰 기본 영수증 폭을 **48칸 → 42칸**으로 고쳤습니다(구분선·양끝 정렬·줄바꿈 모두 42칸 기준).
- `⚙ 설정 → 프린터 용지 폭 (칸 수)`: `42칸 (국내 80mm 표준 · 기본)` / `40칸 (좁은 80mm)` / `38칸` / `48칸 (해외/넓은 80mm)` / `32칸 (58mm 용지)` — `config.json` 의 `printer_columns` 에 저장되고, 없으면 42칸으로 동작합니다.
- 영수증 미리보기 제목 아래에 현재 폭 표시(`80mm · 42칸`).
- 테스트 결제 표기를 `테스트결제(0원)` 으로 짧게 정리했습니다.

매장 PC 프로그램은 시작할 때 이 저장소의 최신 릴리스에서 새 버전을 확인하고 `⬆ 새 버전 받기` 로 스스로 교체·재실행합니다.

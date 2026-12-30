# 과일양품 주문 접수 — 지점 매장 PC 배포

강동점·다산점 매장 Windows PC 주문 접수 프로그램(`GwailOrderReceiver.exe`)의 **공개 배포 저장소**입니다.
빌드된 exe 패키지(zip)만 올라옵니다 — 소스와 비밀번호·세션 토큰·매장 API 키·설정 파일은 없습니다.

- 최신 릴리스: https://github.com/novlock98lab/gwail-order-receiver-releases/releases/latest
- 다운로드 파일: `GwailOrderReceiver-v0.4.0-windows.zip` (압축을 풀고 `GwailOrderReceiver.exe` 실행)
- 현재 버전 메타: [`version.json`](version.json)
- 소스 저장소(비공개): `novlock98lab/gwail-order-receiver` · 빌드는 GitHub Actions `windows-latest`

## 설치 (매장 PC)
1. 최신 릴리스에서 `GwailOrderReceiver-v0.4.0-windows.zip` 를 받아 압축을 풉니다(예: `C:\과일양품주문접수\`). `GwailOrderReceiver.exe` 실행.
2. **`과일양품 주문 접수 · 지점 로그인`** 창에서 본사에서 받은 지점 아이디·비밀번호로 로그인합니다.
   - 아이디: `gangdong`(강동점) · `dasan`(다산점) · `admin`(전체 관리자)
   - 비밀번호 원문은 양효 님 Pickle 앱 → 보관함(vault)의 `GWAIL_PW_GANGDONG` / `GWAIL_PW_DASAN` / `GWAIL_PW_ADMIN` 에서 확인합니다.
   - 비밀번호는 이 PC에 저장하지 않으며, 로그인하면 30일 세션 토큰만 `%APPDATA%\gwail-order-receiver\config.json` 에 저장됩니다.
3. `⚙ 설정 → 🖨 USB 감열식 프린터` 에서 프린터를 고르고 `🧾 테스트 인쇄` 로 글자를 확인한 뒤 `드라이런 모드` 체크를 끄고 다시 테스트 인쇄 → 실제 영수증 출력 확인.
   - `⚙ 설정` 에서 로그아웃 · 비밀번호 변경 · 고급(비상용 API 키 연결) 을 할 수 있습니다.
4. v0.3.0을 쓰고 있다면 앱을 껐다 켠 뒤 `⚙ 설정 → ⬆ 새 버전 받기` 로 업데이트하고, 첫 화면에서 지점 로그인을 합니다.

매장 PC 프로그램은 시작할 때 이 저장소의 최신 릴리스에서 새 버전을 확인하고 `⬆ 새 버전 받기` 로 스스로 교체·재실행합니다.

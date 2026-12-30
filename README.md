# 과일양품 주문 접수 — 강동점 매장 PC 배포

강동점 매장 Windows PC 주문 접수 프로그램(`GwailOrderReceiver.exe`)의 **공개 배포 저장소**입니다.
빌드된 exe 패키지(zip)만 올라옵니다 — 소스와 매장 API 키·설정 파일은 없습니다.

- 최신 릴리스: https://github.com/novlock98lab/gwail-order-receiver-releases/releases/latest
- 다운로드 파일: `GwailOrderReceiver-v0.3.0-windows.zip` (압축을 풀고 `GwailOrderReceiver.exe` 실행)
- 현재 버전 메타: [`version.json`](version.json)
- 소스 저장소(비공개): `novlock98lab/gwail-order-receiver` · 빌드는 GitHub Actions `windows-latest`

## 설치 (강동점 매장 PC)
1. 최신 릴리스에서 `GwailOrderReceiver-v0.3.0-windows.zip` 를 받아 압축을 풉니다(예: `C:\과일양품주문접수\`). `GwailOrderReceiver.exe` 실행.
2. 첫 설정 창이 뜨면 **매장 API 키(STORE_API_KEY)** 한 칸에만 키를 붙여넣고 프린터를 고른 뒤 `💾 저장하고 연결` (서버 주소는 미리 채워짐).
3. `⚙ 설정 → 🧾 테스트 인쇄` 로 글자를 확인한 뒤 `🔐 연결 설정`에서 드라이런을 끄고 다시 테스트 인쇄 → 실제 영수증 출력 확인.

매장 PC 프로그램은 시작할 때 이 저장소의 최신 릴리스에서 새 버전을 확인하고 `⬆ 새 버전 받기` 로 스스로 교체·재실행합니다.

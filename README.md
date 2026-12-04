# Seedbook (Android)

Seedbook을 휴대폰에서 혼자 돌아가는 안드로이드 앱으로 만든 프로젝트예요.

- 앱 화면: `www-parts/`의 조각을 이어 붙여 `www/index.html`을 만들어요 (데이터는 휴대폰 안에 저장)
- 실시간 시세: 앱이 Yahoo Finance 공개 데이터를 직접 받아와요
- 아이콘: `assets-src/`의 SVG로 빌드할 때 만들어요
- APK: 올릴 때마다 Actions가 자동으로 빌드해요

## APK 받는 법
1. 저장소의 **Actions** 탭에서 "Build Seedbook APK"가 끝날 때까지 기다려요 (약 5분).
2. 완료된 실행을 열고 맨 아래 **Artifacts**에서 `Seedbook-APK`를 내려받아 압축을 풀어요.
3. `Seedbook.apk`를 휴대폰에서 열고, '출처를 알 수 없는 앱 설치'를 허용하면 설치돼요.

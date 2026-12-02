# VYORA Toolkit

폰 브라우저 안에서만 돌아가는 7가지 로컬 도구 모음입니다. 서버도, 계정도, 업로드도 없습니다 — 사진과 링크는 기기 밖으로 나가지 않습니다.

**웹 주소:** https://vyorastudioteam-ship-it.github.io/vyora-toolkit/

## 도구

| | 도구 | 하는 일 |
|---|---|---|
| 🏷️ | 워터마크 | 여러 장에 같은 `© VYORA` 문구를 위치·크기·투명도 지정해 한 번에 저장 |
| 📐 | 비율 리사이즈 | 16:9 · 9:16 · 4:5 · 1:1 규격으로 자르기 / 여백 / 블러 배경 |
| 🗜️ | 압축·변환 | JPG · PNG · WebP 변환, 품질·최대 가로폭 조절, 원본 대비 용량 비교 |
| 🫥 | EXIF·모자이크 | Canvas 재인코딩으로 GPS·기기 정보 제거, 손가락으로 문질러 모자이크 |
| 🔗 | URL 정리 | utm_* · igsh · fbclid · si 등 추적 꼬리표 제거 |
| 🔳 | QR | 외부 API 없이 QR 생성, PNG · SVG 저장 |
| 📄 | PDF | 사진 여러 장을 순서대로 한 개의 PDF로 묶기 |

## 휴대폰에 앱처럼 설치

Chrome에서 위 주소를 연 뒤 메뉴 → **홈 화면에 추가**. 한 번 열면 오프라인에서도 전부 작동합니다.

## 파일

- `index.html` — 앱 본체 (단일 파일, 외부 요청 없음)
- `manifest.json`, `icons/` — 홈 화면 추가 시 이름·아이콘·테마 색상

QR 라이브러리는 [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (MIT License, © 2009 Kazuhiko Arase) 를 그대로 포함하고 있습니다.

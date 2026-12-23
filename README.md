# 쿠우 아카이브 · @kookoo__25

쿠우([@kookoo__25](https://x.com/kookoo__25))의 X 게시물을 **날짜별 · 활동별 · 검색**으로 모아둔 정적 웹 아카이브입니다.

- 🌐 공개 사이트: **https://sselen512-coder.github.io/kookoo-archive/**
- 구성: `index.html` (단일 페이지 앱) + `thumbs/` (프로필 1장 + 8×9 타일 썸네일 시트 68장) + `og-cover.jpg` (공유용 카드, 1200×630)
- 공유용 메타: Open Graph / Twitter Card 메타태그 포함 (`og-cover.jpg`)

## 방문자 통계
- **공개 카운터**: 페이지 하단의 [hits.sh](https://hits.sh) 방문자 배지 (별도 가입 없이 동작)
- **저장소 관리자용**: GitHub Traffic API
  ```bash
  gh api repos/sselen512-coder/kookoo-archive/traffic/views
  ```
- 더 자세한 통계(유입 경로·체류 시간 등)가 필요하면 [GoatCounter](https://www.goatcounter.com/) 같은 무료 분석 도구를 추후 연동할 수 있습니다.

## 업데이트 방법
`mini-apps/link-archive/`(미니앱 원본)가 갱신되면 `repos/sync_kookoo_archive.sh`로 이 저장소에 반영한 뒤 커밋·푸시합니다.

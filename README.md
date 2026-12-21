# Dara & Chota Wedding E-Invitation

GitHub Pages로 배포하는 모바일 청첩장입니다. 원본 Canva 사이트를 화면 단위로 재현했습니다.

## 구성
- `index.html` : 전체 사이트 (화면 6개를 주소 뒤 `#` 로 전환)
  - `#` 표지(봉투) → `#menu` 메뉴
  - `#details` 결혼식 안내(카운트다운 포함), `#ceremony` 약혼식 안내
  - `#story` 러브스토리, `#gallery` 갤러리(사진 50장)
- `assets/img` : 화면별 이미지 레이어 (WebP)
- `assets/gif` : 움직이는 장식 (애니메이션 WebP)
- `assets/photos` : 갤러리 사진 (thumb 300px, full 1400px)
- `tools/` : Canva 사이트에서 레이어를 다시 뽑는 스크립트

## GitHub Pages 켜기
Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save
몇 분 뒤 주소: `https://chotakean-bot.github.io/wedding/`

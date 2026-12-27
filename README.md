# 햄스터콤플렉스 공연 초대

2027.02.13 (토) 18:30 · 신촌 몽향

## GitHub Pages 배포

1. GitHub에 새 repo를 만든다 (예: `hamster-complex`). Public이어야 무료 Pages가 된다.
2. 이 폴더 안 파일들을 repo 루트에 올린다. (`index.html`, `assets/`, `.nojekyll`, `README.md`)
3. repo **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 설정하고 Save.
4. 1~2분 뒤 `https://<아이디>.github.io/<repo>/` 로 열린다.

## 배포 후 꼭 바꿀 것

- `index.html`의 `og:image`, `twitter:image`에 있는 이미 `https://reeseo3o.github.io/ham-com/assets/og-image.png`로 넣어뒀다.
- 구글폼 링크가 생기면 신청 버튼 연결 교체. 지금은 "신청 링크 곧 열려요" 팝업이 뜬다.
- 포스터 QR은 이 Pages 주소로 만든다.

## 구조

- `index.html` — 페이지 전체 (CSS/JS 포함)
- `assets/` — 도트 햄스터 일러스트, OG 썸네일, 파비콘

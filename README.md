# 365 Series — 공식 안내 홈페이지

365 시리즈 다섯 앱(작심365 · 아이케어365 · 두뇌365 · 포춘365 · 직장365)을 소개하는 정적 홈페이지입니다.
`https://s46005577-mira100.github.io/` (GitHub Pages, `main` 브랜치 루트)에 배포됩니다.

## 구성

```
index.html            단일 페이지 (스타일·스크립트 포함, 외부 빌드 도구 불필요)
assets/og.png         공유용 Open Graph 이미지 (1200×630)
assets/favicon-*.png  파비콘
assets/apps/<앱>/icon.png          앱 아이콘 (256×256)
assets/apps/<앱>/shots/shotN.webp  상세 모달용 스크린샷 (9:16)
README.md · robots.txt · sitemap.xml · .nojekyll
```

## 기능

- 라이트 / 다크 모드 (시스템 설정 자동 감지 + 수동 전환, `localStorage` 저장)
- 한국어 / English 전환 (`lang` 속성·문서 제목·메타 설명까지 갱신)
- 320px(갤럭시 Z 폴드2 접은 화면) · 412px · 1280px 반응형, 가로 넘침 없음
- 앱 카드·히어로 아이콘 클릭 시 상세 모달(주요 기능·스크린샷 갤러리·링크), `#app-<id>` 딥링크 지원
- 포춘365는 `https://s46005577-mira100.github.io/fortune365/` 로 바로 연결
- 개인정보처리방침: 작심365 · 아이케어365 · 두뇌365 (Google Sites)
- 문의: s46005577@gmail.com

## 고치기

1. `index.html` 안의 `APPS` 배열(앱 이름·소개·기능·상태·링크)과 `I18N` 객체(화면 문구)를 수정합니다.
2. 스크린샷은 `assets/apps/<앱>/shots/`에 `shot1.webp` … 순서로 넣고, `APPS[].shots` 개수를 맞춥니다.
3. `main` 브랜치에 커밋·푸시하면 GitHub Pages가 자동으로 다시 배포합니다.

## 나중에 개인 도메인(.kr / .com) 연결하기

1. GitHub 저장소 → **Settings → Pages → Custom domain** 에 도메인을 입력하고 Save.
2. 도메인 등록기관 DNS에서 사용자 페이지용 A 레코드(`185.199.108.153`, `185.199.109.153`,
   `185.199.110.153`, `185.199.111.153`) 또는 `www` CNAME(`s46005577-mira100.github.io`)을 설정합니다.
3. 인증서가 발급되면 **Enforce HTTPS** 를 켭니다.
4. 저장소 루트에 CNAME 파일이 자동 생성되며, `index.html` 의 `canonical`·`og:url`·`og:image` 주소를 새 도메인으로 바꿔 주세요.

# 365 Series — 공식 안내 홈페이지 (mira365.kr)

365 시리즈 일곱 앱(작심365 · 아이케어365 · 두뇌365 · 포춘365 · 직장365 · 스피치365 · 건강365(Wellness365))을 소개하는 정적 홈페이지입니다.
`https://mira365.kr/` (GitHub Pages, `main` 브랜치 루트, `CNAME` = `mira365.kr`)에 배포됩니다.
포춘365 웹 체험은 별도 저장소(`s46005577-mira100/fortune365`)가 `https://mira365.kr/fortune365/` 로 게시됩니다.
작심365·아이케어365·두뇌365·스피치365·직장365·건강365 웹 체험판은 이 저장소의 하위 폴더(`try/jaksim365/` · `eyecare365/` · `try/brain365/` · `speech365/` · `work365/` · `try/health365/`)로 함께 게시됩니다.
(참고: 공개 저장소 `s46005577-mira100/jaksim365`의 Pi Next Hackathon 사이트가 `https://mira365.kr/jaksim365/` 경로를 쓰고 있고, `s46005577-mira100/brain365` 프로젝트 저장소가 `https://brain365.mira365.kr/`로 리다이렉트되어, 작심365·두뇌365 웹 체험판은 `try/jaksim365/`·`try/brain365/`에 둡니다.)

## 구성

```
index.html            단일 페이지 (스타일·스크립트 포함, 외부 빌드 도구 불필요)
try/jaksim365/        작심365 웹 체험판 (index.html + guide_0~5.png + guide_audio.mp3, 공유용 10가지 기본 습관·개인정보 없음)
eyecare365/           아이케어365 웹 체험판 (index.html 단일 파일)
try/brain365/         두뇌365 웹 체험판 (index.html 단일 파일)
speech365/            스피치365 웹 체험판 (index.html 단일 파일, 외부 CDN·개인정보 없음)
speech365/privacy.html 스피치365 개인정보처리방침 (한/영, 라이트/다크)
work365/              직장365 웹 체험판 (index.html 단일 파일, MP3 오디오 5트랙 내장, 외부 CDN·개인정보 없음)
work365/privacy.html   직장365 개인정보처리방침 (한/영, 라이트/다크)
try/health365/          건강365 웹 체험판 (index.html 단일 파일, 외부 CDN·개인정보 없음)
try/health365/privacy.html 건강365 개인정보처리방침 (한/영, 라이트/다크)
(포춘365 개인정보처리방침은 별도 저장소 `fortune365/privacy.html` → https://mira365.kr/fortune365/privacy.html)
assets/og.png         공유용 Open Graph 이미지 (1200×630)
assets/favicon-*.png  파비콘
assets/apps/<앱>/icon.png          앱 아이콘 (256×256)
assets/apps/<앱>/shots/shotN.webp  상세 모달용 스크린샷 (9:16)
assets/apps/jaksim/jaksim365-demo-ko.webp · jaksim365-demo-en.webp  작심365 데모 영상 파사드 썸네일 (16:9, 클릭 시 youtube-nocookie iframe)
README.md · robots.txt · sitemap.xml · .nojekyll · CNAME
```

## 기능

- **히어로 & 인터랙티브 앱 스테이지**: 3·6·5 시그니처 악센트, 핵심 지표 3종(전용 앱 7 · 기기 내 저장 100% · 광고·추적 0) 카운트업, 7개 앱 아이콘을 3열 그리드(7번째 아이콘은 가운데 정렬)로 배치해 호버/선택 시 한 줄 미리보기와 상세 보기·체험 연결. 히어로 아래 ‘설치 없이 웹에서 바로 체험’ 링크 7종(작심365·아이케어365·두뇌365·포춘365·직장365·스피치365·건강365)
- **일곱 개의 앱 컬렉션**: 앱 카드 클릭 시 상세 모달(주요 기능·스크린샷 갤러리·링크), `#app-<id>` 딥링크 지원. 작심365 모달은 데모 영상 파사드(로컬 썸네일 + 재생 버튼, 클릭할 때만 YouTube nocookie iframe 로드, 한/영 영상 자동 전환), 포춘365 모달은 주역 64괘·오행 리듬 스크린샷 6장(한/영 캡션), 건강365 모달은 오늘의 식재료·약속·사상체질·화타식 숭늉·비타민 C·주의 필터 스크린샷 6장(한/영 캡션)
- **시간대별 365 루틴**: `아침 07:30` · `오후 14:00` · `퇴근 18:30` · `주말·특별한 날` 탭 전환(키보드 좌우 이동 지원). 카드 클릭 시 상세 모달 또는 웹 체험으로 이동
- **브랜드 스토리 · 원칙 · 출시 로드맵 (`#about`)**: 제작 스토리, 세 가지 원칙, 일곱 앱 모두 웹에서 바로 체험(7종). 로드맵의 웹 체험 앱은 누르면 바로 체험으로 이동
- **FAQ 아코디언 (`#faq`)**: 무료·광고 여부, 기기 내 저장, JSON 백업, 테스터 참여, 출시 일정 5문항
- **문의 & 원클릭 공유 (`#contact`)**: 이메일 주소·홈페이지 링크 원클릭 복사(`navigator.clipboard` + `execCommand('copy')` 폴백)와 토스트 피드백, 메일 보내기 버튼
- 라이트 / 다크 모드(시스템 설정 자동 감지 + 수동 전환, `localStorage` 저장)
- 한국어 / English 전환(`lang` 속성·문서 제목·메타 설명까지 갱신)
- 320px(갤럭시 Z 폴드2 접은 화면) · 412px · 768px · 1280px 반응형, 가로 넘침 없음
- 일곱 앱 모두 웹에서 바로 체험 가능
  - 작심365 → `https://mira365.kr/try/jaksim365/` (공유용 버전 기반, 개인 습관표·기록 없음)
  - 아이케어365 → `https://mira365.kr/eyecare365/`
  - 두뇌365 → `https://mira365.kr/try/brain365/`
  - 포춘365 → `https://mira365.kr/fortune365/`
  - 스피치365 → `https://mira365.kr/speech365/`
  - 직장365 → `https://mira365.kr/work365/`
  - 건강365 (Wellness365) → `https://mira365.kr/try/health365/`
- 개인정보처리방침: 작심365 · 아이케어365 · 두뇌365(Google Sites), 포춘365 · 직장365 · 스피치365 · 건강365(전용 페이지 `/fortune365/privacy.html` · `/work365/privacy.html` · `/speech365/privacy.html` · `/try/health365/privacy.html`)
- 문의: s46005577@gmail.com

## 고치기

1. `index.html` 안의 `APPS` · `ROUTINES` · `FAQ` · `ROADMAP` 배열과 `I18N` 객체(화면 문구)를 수정합니다.
2. 스크린샷은 `assets/apps/<앱>/shots/`에 `shot1.webp` … 순서로 넣고, `APPS[].shots` 개수를 맞춥니다. (건강365는 `assets/apps/health365/`에 `icon.png` 256×256과 `shots/shot1~6.webp` 1080×1920을 둡니다.)
3. `main` 브랜치에 커밋·푸시하면 GitHub Pages가 자동으로 다시 배포합니다.
   배포 확인: `gh api repos/s46005577-mira100/s46005577-mira100.github.io/pages --jq .status` → `built`

## 도메인

- `CNAME` 파일과 도메인 등록기관 DNS(A 레코드 4개 또는 `www` CNAME)로 `mira365.kr`을 연결합니다.
- `index.html` 의 `canonical` · `og:url` · `og:image` 주소를 도메인에 맞게 유지합니다.
- `robots.txt` 와 `sitemap.xml` 은 `https://mira365.kr/` 기준입니다.

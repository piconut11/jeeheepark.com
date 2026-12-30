# jeeheepark.com 인수인계 노트

박지희(Jeehee Park) 작가 홈페이지. 2026-12-18 ~ 12-30에 Claude Duet에서 만들었고, 이후 관리·수정은 Claude 앱에서 이어가기로 함(본인 결정, 2026-12-21). 이 파일은 그 인수인계용. 사이트에는 안 나옴.

## 한눈에
- 주소: https://jeeheepark.com (www.jeeheepark.com도 같은 곳)
- 저장소: https://github.com/piconut11/jeeheepark.com (공개, 브랜치 `main`)
- 배포: GitHub Pages, "Deploy from a branch" → `main` / `(root)`. GitHub가 Jekyll로 직접 빌드함(Actions 워크플로 따로 없음). push하면 몇 분 안에 반영.
- HTTPS: 2026-12-30 Enforce HTTPS 켬.
- 이전 사이트: Cargo(카고). 해지는 본인이 할 일 — 아래 "남은 일" 참고.

## 도메인 (가비아)
- 도메인 등록처: 가비아. 네임서버 ns.gabia.co.kr / ns1.gabia.co.kr / ns.gabia.net (2026-12-28 카고 네임서버에서 바꿈)
- 레코드: A `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 / CNAME `www` → piconut11.github.io. / TTL 600
- 도메인 메일 없음(본인 확인). MX 레코드 넣을 필요 없음.
- 저장소의 `CNAME` 파일 = `jeeheepark.com`. GitHub Pages 설정에서 커스텀 도메인을 지우거나 다시 넣으면 GitHub가 이 파일을 직접 커밋함 → **push 전에 항상 pull(또는 fetch+rebase) 먼저.**

## 파일 구조
| 무엇 | 파일 |
|---|---|
| 첫 화면 작업 목록(순서·제목·리서치 장소·연도·전시·썸네일) | `_data/works.yml` |
| 작업 상세 페이지(사진 목록·캡션·영상·크레딧·설명글·Color Index) | `_works/<slug>.md` |
| 글 페이지(Texts) | `_texts/*.html` (영문 먼저, 한글 아래) |
| Texts 페이지의 기사·글 링크 | `_data/press.yml` |
| 소개 | `about.md` |
| CV | `cv.md` |
| 연락처(이메일·인스타) | `_data/contact.yml` (instagram은 아직 빈칸) |
| 디자인 | `_layouts/*.html`, `assets/style.css` |
| 사진 | `assets/images/<slug>/NN.jpg` + `NN_thumb.jpg` |
| 본인용 수정 안내 | `README.md` |

작업 하나 = `_data/works.yml`의 한 덩어리 + `_works/` 안의 같은 slug 파일 + `assets/images/<slug>/` 폴더.

## 정해 둔 원칙 (본인과 합의)
- 작품 표기의 장소 = **리서치한 장소**. 전시 장소는 `exhibited`에 따로. (예: Fuzzy Crystals는 Koreatown LA 리서치, 2020 온수공간 서울 전시)
- 캡션 형식: 제목, 재료, 크기, 연도. 모르면 캡션 줄을 비워 둠(지어내지 않기).
- 작업마다 영문 설명 한 단락.
- 디자인: 흰 바탕, 왼쪽 제목 목록 + 작은 썸네일, 템플릿·브랜드식 연출 없음. 상단 이름은 대문자 20px. 포인트 색은 마우스 올릴 때만 황토색 `--accent: #9c6b1e`.
- 포트폴리오 PDF 링크는 넣지 않음. 기사 스캔은 올리지 않고 매체·호수·제목+링크로.
- 본인 글은 본인 허락 없이 고치지 않기. 돈의문 노트는 한 번 다듬은 판으로 확정("글을 고치진 말자", 12-28). 원본 2018 글은 Duet 쪽 백업에 있음.
- Mediums(2026 작가노트) 한글 제목 = 「배지, 데이터, 영매」(12-30 확정).
- 2024 작업 영문 제목은 이북 표기 "The Unfinished Circle: A Recurring Form"(slug는 `cannot-learn-to-draw-circles` 그대로).

## 사진 처리 방법
- 원본: 구글 드라이브 "jeeheepark.com 사진" 폴더(연도·작업별 하위 폴더). 원본은 그대로 두고 웹용만 만듦.
- 웹용: 회전 정보 반영(EXIF) 후 긴 변 1800px, JPEG 품질 82 → `NN.jpg` / 긴 변 640px, 품질 80 → `NN_thumb.jpg`.
- 목록 썸네일은 `_data/works.yml`의 `thumb`. 상세 페이지 순서는 `_works/<slug>.md`의 `images` 순서.

## 사진 크레딧 (현재 표기)
- The Unfinished Circle(2024): Soonhyuk Jang — 본인 확인
- Drawing Elliptical Orbit: Center for Heritage, Arts and Textile (카고 표기 그대로)
- Accumulated Silence Layer: Maurine Tric — 파일 이름 기준, 본인 "그럴걸?" 수준이라 확인 필요
- 1:1 x 1:99.475(글렌피딕): 크레딧 모름, 표기 안 함

## 아직 확인 못 한 것
- Elliptical Orbit 1: 캡션 매칭 일부가 추정(Spiral movement·Untitled), "Drawing (Kyungsung Textile office building)" 캡션은 아직 사진에 안 붙임
- Drawing Elliptical Orbit Color Index: 55-2 사진을 'Unknown'에 임시로 붙임 — 균 이름 확인 필요
- Accumulated Silence Layer: 포트폴리오 캡션 "Drawing, PVC film glass beads, 107x20x20cm, 2025"가 어느 사진인지 미정
- 글렌피딕 설치 캡션: 포트폴리오는 "1:1 x 1:99.475/3", Neo Geography 출품은 "/5"로 적힌 자료도 있음
- 인스타그램 주소

## 남은 일
1. **카고 해지 (본인)**: 해지 전에 카고에만 있는 것이 없는지 확인. 사진은 드라이브에 다 옮겨 둠. 카고 갱신일은 메일에서 못 찾았음.
2. 새 작업 추가: 2026 PKS 신작은 기록 사진이 생기면 목록 맨 위에.

## 미리 보기 (선택)
로컬에서 보려면 Jekyll을 설치하고 이 폴더에서 `jekyll serve`. GitHub Pages는 Jekyll 3.x로 빌드하니, 최신 Jekyll 4 전용 기능은 쓰지 않기.

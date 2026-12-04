# STRUCTURE · 902design-sample (v0.2 · 원페이지 · Camera Roll)

```
902design-sample/
├─ index.html               단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml            name = 902design-sample → 902design-sample.lgt3232.workers.dev
├─ .assetsignore            img/ · _old/ · 문서 · _deploy 배포 제외
├─ d9-cormorant-v01.woff2   영문 세리프(Cormorant Infant 300–500 · 라틴만)
├─ d9-pretendard-v01.woff2  본문 · 한글(Pretendard 300–700 · © — 포함)
├─ d9-logo-v01.webp         로고(먹색 · 투명)
├─ d9-t1–6.webp            히어로 사진 칸 1:1(img #94 · #66 · #79 · #63 · #74 · #87)
├─ _old/                    옛 d9-hero.webp(og용 원본 · 배포 제외)
├─ d9-w1–9.webp             Works(#90 · #85 · #76 · #58 · #93 · #86 · #71 · #81 · #89)
├─ og-902.jpg · favicon.png
├─ img/                     원본 96장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(+ `.snav`) → 히어로(글 + 둥근 사진 칸 3×2) → `#about`(문장 + 원칙 3) → `#works`(정사각 둥근 칸 3열 · 모바일도 3열) → `#projects`(띠 · 대표 현장 + 목록 6) → `#scope`(공사 8줄) → `#contact`(띠 · 정보 3줄 + 지도) → 푸터 + `.quick`.

## 규칙
- 색: 흰 #FFFFFF · 띠 #F4F4F2 · 먹색 #1F1E1C · 보조 #5C5B58 · 선 #E2E2DF.
- 사진 칸 모서리 22%(`--tile` · R-20 예외 다올 승인 · 사진만) · 섹션 라벨 대괄호 · 1100 이상 세로(왼쪽 여백).
- 사진 위 글자 없음(대비 R-72 해당 없음) · 숫자 lining · `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 메뉴 nowrap · 899.98(R-70) · 시간 nw(R-74) · 지도 주소(좌표 없음 · R-75) · 모서리 2px.

## 링크
- 전화 031-709-0902(메인) · 블로그 blog.naver.com/902_design · 인스타 @902_design__ · 네이버 지도 1222957539 · 네이버 폼 · 톡톡 주소 없음

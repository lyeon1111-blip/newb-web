# NEWB — 캠퍼스 커피 매칭 배달

한양대 ERICA를 중심으로 한 캠퍼스 C2C 커피 매칭 배달 서비스 **뉴B(NewB)**의 웹 산출물입니다.
시간표를 연동하면 수업 직전 강의실 앞에서 음료를 받고, 픽업은 같은 동선의 학생이 하며 포인트를 적립합니다. 라이더가 없어 배달비 0원.

> 대학 창업 수업 + 포트폴리오 프로젝트 · 기획/디자인: 이연

## 라이브

GitHub Pages를 켜면 아래 주소로 열립니다. (`<username>`, `<repo>`는 본인 것으로 바뀜)

| 페이지 | 경로 | 설명 |
| --- | --- | --- |
| 랜딩 | `https://<username>.github.io/<repo>/` | 서비스 소개 마케팅 페이지 |
| 운영 대시보드 | `https://<username>.github.io/<repo>/dashboard/` | 관리자 콘솔 (데모 데이터) |
| 수익 시뮬레이션 | `https://<username>.github.io/<repo>/sim/` | 3캠퍼스 36개월 재무 시뮬 |

## 구성

```
.
├─ index.html          랜딩 페이지 (sentence-as-layout)
├─ dashboard/          운영자 대시보드 (SVG 차트, 실시간 매칭·노쇼 관리)
├─ sim/                3캠퍼스 수익 시뮬 (Chart.js)
└─ README.md
```

세 페이지 모두 **단일 파일 self-contained HTML**입니다. 외부 의존은 Google Fonts(전체)와 Chart.js CDN(시뮬)뿐이라 빌드 과정이 없습니다.

## 디자인 시스템

- 브랜드 컬러: `#1d4ed8` (뉴B 블루) · 순이익/성공 `#15a34a` · 경고 `#e08a00` · 노쇼 `#dc2626`
- 폰트: 본문·디스플레이 Noto Sans KR / 숫자·로고 Archivo
- 랜딩은 anti-slop 하우스룰(그라데이션·그림자·이모지 배제, SVG 아이콘, 헤드라인 2줄 이내)

## 참고

- **운영 대시보드의 수치는 데모 예시**입니다. 실제 운영 데이터가 아닙니다.
- 가격·단위경제 등 공식 수치는 창업 수업 발표안 기준입니다.

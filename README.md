# 사장님 살아남기 — 동네 카페 1년 살아남기

동네 카페 사장님이 되어 **1월부터 12월까지 1년**을 버티는 웹 게임입니다.
한 페이지짜리 `index.html`로, 주문을 순서대로 서빙하고 월세·고지서·진상·중간보스·최종보스를 넘겨 월마감 정산까지 마치면 됩니다.

## 바로 플레이

- **https://mf888m2gz5-coder.github.io/survival-boss/**

설치 없이 브라우저만 열면 됩니다. 진행 상황은 **각자 브라우저의 `localStorage`에 저장**되므로,
친구와 같은 주소로 접속해도 서로의 기록에는 영향이 없습니다(동시 플레이 멈춤 없음).

## 게임 내용 (v5.0.1)

- **1~12월 1년 완주** · 4~12월은 4테이블 풀가동 (봄·장마·폭염·추석·단풍·연말 테마/날씨)
- **분기 중간보스 3종 + 12월 최종보스**
  - 6월 🧹 구청 위생 점검단 — 18초간 더러운 테이블 0 유지(유예 2.5초) + 서류 5톡, 점검 중 오염 1회 발생 · 실패 시 과태료 150만
  - 9월 🎬 악명 유튜버 먹튀단 — 24초 안에 연속 주문 8개 실수 0 (실수 시 연속 0으로 리셋)
  - 11월 🏪 옆집 프랜차이즈 기습 오픈 — 22초간 콤보 6+ 누적 14초 유지 (실수 시 콤보 -4)
  - 12월 🏢 건물주 재계약 — 18초 안에 6톡 (4초마다 재계약 협박 -2%)
  - 내 상가 보유 시 🏆 연말 풀부킹 대란 — 22초 안에 주문 9개 처리
- **월마감 정산** — 매출·월세·인건비·재료비·지원금을 정산해 순수익을 쌓고, 가게 상점에서 설비(입간판·머신·VIP·POS)·소모품 7종·드림 아이템 3종을 삽니다.
- **리뷰 별점(★) 영구 강화** · **누적 레벨(Lv.1~20)** · 피크타임(콤보 8)

## 로컬에서 열기

`index.html` 파일 하나로 동작합니다. 폰·PC 브라우저에서 파일을 직접 열거나, 아래처럼 간단한 서버로 열어도 됩니다.

```bash
python3 -m http.server 8000
# http://localhost:8000/
```

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 게임 본체 (HTML/CSS/JS/이미지 모두 인라인 + GoatCounter 집계 스크립트 1줄) |
| `og-image.jpg` | 링크 공유 썸네일 (1200×630) |
| `README.md` | 이 문서 |

## 배포

GitHub Pages (`main` 브랜치 루트)로 배포됩니다. 소스는 `work/survival-boss-v3/src/` →
`python3 work/survival-boss-v3/build.py` 로 빌드하고, `python3 work/survival-boss-v3/make_pages.py` 로
OG/Twitter 메타 8줄 + GoatCounter 스크립트를 붙여 `deploy/survival-boss-pages/index.html` 을 만듭니다.

- **방문·플레이 집계 (GoatCounter)**: `https://survival-boss.goatcounter.com/count` — `<head>` 의 `count.js` 스크립트로 페이지뷰를,
  게임 소스의 `gcEvent()` 훅으로 `ev/start` · `ev/stage_clear_<1..12>` · `ev/stage_fail_<1..12>` · `ev/boss_clear_<id>` ·
  `ev/boss_fail_<id>` · `ev/ending_clear` · `ev/challenge_share` · `ev/bad_review_share` 이벤트를 보냅니다.
- 이 스크립트는 **GitHub Pages 배포본에만** 들어갑니다(피클 미니앱 빌드 `mini-apps/survival-boss/index.html` 에는 넣지 않음 — 외부 요청 0 원칙).
  훅은 `window.goatcounter` 가 없으면 조용히 무시하므로 오프라인·광고 차단·미니앱에서도 오류가 없습니다.

# 드봉민박 (De Bon PARIS) 소개 사이트

파리 한인민박 **드봉민박**의 정적 소개 사이트입니다. GitHub Pages / Cloudflare Pages / Netlify 어디에 올려도
그대로 동작합니다. 외부 CDN·웹폰트·추적 스크립트를 쓰지 않습니다.

- 기준 정보: 2026-12-24 (공식 홈페이지 debonparis.com + 운영자 확인 + 2026 공개 요금·교통 자료)
- 예약·요금 확정은 공식 사이트 <https://debonparis.com> 에서 진행합니다. 이 사이트는 소개·안내용입니다.

## 파일

| 파일 | 용도 |
| --- | --- |
| `index.html` | 메인 소개 페이지 (운영자·현지 도움, 무료 혜택, 객실·요금, 추천 여행자, FAQ 12문항, 위치, 연락처) |
| `guide.html` | 「파리 한인민박 고르는 기준 7가지 & 타입별 추천 가이드」 웹 조판 |
| `en.html` | 영문 안내 페이지 (English guide & FAQ) |
| `budget-hotel.html` | 「파리 호텔 대안·30유로 비교」 (2026-12-18 추가) |
| `paris-minbak-guide.html` | 「파리 한인민박 추천·선택 가이드 — 지역·위생·계약 체크리스트」 |
| `line7-transit-guide.html` | 「파리 7호선 인근 숙소·교통 가이드」 |
| `paris-budget-30-50-eur.html` | 「파리 1박 30~50유로 가성비 숙소 비교」 |
| `airport-to-debonparis.html` | 「샤를드골·오를리 공항에서 드봉민박 오는 방법」 |
| `paris-stay-cost-3-5-7nights.html` | 「파리 한인민박 3박·5박·7박 실제 숙박비 비교」 |
| `paris-solo-minbak.html` | 「파리 혼자 여행 한인민박 추천 — 1인·여성 혼자 여행자가 보는 기준」 (2026-12-21 추가) |
| `paris-long-stay-minbak.html` | 「파리 장기숙박·한달살기 한인민박 추천 — 7박~한 달 누적 비용」 (2026-12-21 추가) |
| `b7c1e931074b12e5944f5f71ed7401ec.txt` | IndexNow 키 파일 (Bing·IndexNow 소유권 확인용, 내용은 파일명과 같은 키 문자열. 파일명·내용 변경 금지) |
| `style.css` | 공용 스타일 (모든 페이지가 함께 사용) |
| `llms.txt` | AI(ChatGPT·Claude·Perplexity)용 구조화 안내 |
| `robots.txt` | 검색엔진·AI 크롤러 허용 |
| `sitemap.xml` | 사이트맵 (11개 URL, `loc`·`lastmod`만 — hreflang 요소 없음) |
| `og-cover.png` | SNS 공유 미리보기 이미지 (1200×630) |
| `README.md` | 이 문서 |

## 배포 주소

canonical·og:url·og:image·sitemap·robots·JSON-LD의 절대 주소는 모두
**`https://horowitz331.github.io/debonparis`** 로 맞춰져 있습니다(처음에는 `{{SITE_URL}}` 자리 표시자였습니다).

나중에 커스텀 도메인 등으로 옮기면 폴더 안에서 한 번만 바꾸면 됩니다.

```bash
# 예: promo.debonparis.com 으로 옮길 때
old='https://horowitz331.github.io/debonparis'
new='https://promo.debonparis.com'
grep -rl "$old" . | xargs sed -i "s|$old|$new|g"
```

내부 페이지 링크(`./`, `guide.html`, `en.html`, `llms.txt`)는 **상대 경로**라서
`https://example.com/debonparis/` 같은 하위 폴더에 올려도 그대로 동작합니다.
메인(`./`)을 가리키는 링크는 `index.html` 대신 `./`로 적습니다(중복 주소 방지).
hreflang(`ko`·`en`·`x-default`)은 메인(`index.html`)과 `en.html`에만 서로 짝이 맞게 넣고,
한국어 하위 페이지에는 자기 자신을 가리키는 `ko`·`x-default`만 둡니다.

## GitHub Pages 배포

1. 저장소에 이 폴더의 파일을 그대로 올립니다(루트에 `index.html`).
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `/ (root)`** 로 저장합니다.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소>/` 에서 열립니다.
4. 하위 폴더 배포라면 `https://<아이디>.github.io/<저장소>/guide.html`, `/en.html`, `/llms.txt`, `/robots.txt`, `/sitemap.xml` 로 접근됩니다.

### 참고: 하위 폴더 배포에서의 robots.txt

GitHub Pages **프로젝트 사이트**(`아이디.github.io/저장소/`)에서는 `robots.txt`가 도메인 루트가 아니라
`/저장소/robots.txt`로 서빙되므로, 검색엔진이 사이트 전체 규칙으로 읽지 않습니다. 이때는

- 색인 여부는 각 페이지의 `<meta name="robots" content="index, follow">` 로 제어되고,
- 사이트맵은 Google Search Console · Bing Webmaster Tools · 네이버 서치 어드바이저에 **`/저장소/sitemap.xml` 주소를 직접 제출**하면 됩니다.

커스텀 도메인(예: `promo.debonparis.com`)을 붙이면 `robots.txt`·`sitemap.xml`이 루트에 놓여 일반 사이트와 동일하게 동작합니다.

## 사진을 넣고 싶다면

지금은 사진 없이 타이포그래피와 색으로만 구성했습니다(객실 사진을 실제와 다르게 보이게 하지 않으려는 의도입니다).
실제 사진을 넣을 때는 `images/` 폴더를 만들고 아래 자리에 넣으면 됩니다.

- 메인 히어로: `.hero` 배경 이미지 또는 `.rate-card` 위쪽에 `<img>` 추가
- 객실 카드: `.room` 안 상단에 `<img src="images/room-dorm.jpg" alt="드봉민박 도미토리">`
- 공용 공간·와인: 무료 혜택 섹션 타일 위에 이미지 추가

사진을 넣으면 `index.html`·`guide.html`의 `og:image`를 대표 사진으로 바꾸는 편이 좋습니다(현재는 `og-cover.png`).

## 정보가 바뀌면 함께 고칠 곳

요금(도미토리 30유로 / 프라이빗 2인실 40유로), 체크인·체크아웃(14:00 / 11:00), 연락처가 바뀌면 아래를 모두 확인하세요.

- `index.html` — 요금 카드, 객실 섹션, FAQ 답변, JSON-LD(`makesOffer`의 `price`, `checkinTime`·`checkoutTime`, FAQPage 답변)
- `guide.html` — 4장·5장 표, 6장 목록, JSON-LD `dateModified`
- `en.html` — Rates 표, JSON-LD
- `llms.txt` — 핵심 정보·객실·FAQ
- `sitemap.xml` — `<lastmod>` 날짜

## 구조화 데이터

- `index.html`: `LodgingBusiness` + `WebSite` + `FAQPage`(12문항)
- `guide.html`: `Article` + `FAQPage`(7문항) + `BreadcrumbList`
- `en.html`: `LodgingBusiness` + `FAQPage`(영문 8문항)
- 검색 의도별 상세 페이지 8개(`budget-hotel`, `paris-minbak-guide`, `line7-transit-guide`, `paris-budget-30-50-eur`, `airport-to-debonparis`, `paris-stay-cost-3-5-7nights`, `paris-solo-minbak`, `paris-long-stay-minbak`): `LodgingBusiness` + `FAQPage` + `BreadcrumbList`

배포 후 [리치 결과 테스트](https://search.google.com/test/rich-results)에 주소를 넣어 오류가 없는지 확인하세요.

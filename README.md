# 골든Buy — 쿠팡·에이블리 오늘의 진짜 최저가

쿠팡 파트너스·에이블리 크리에이터 활동으로 매일 직접 선별한 실제 할인 상품을 모아 보여주는 정적 웹사이트입니다. 빌드 과정 없이 `index.html` + `img/` 만으로 동작하며, Vercel을 비롯한 어떤 정적 호스팅에도 바로 올릴 수 있습니다.

## 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 사이트 전체(HTML·CSS·JS 한 파일). 상품 목록(`PRODUCTS`), 검색·카테고리/가격 필터·정렬·오늘의 핫딜 TOP 3·찜 목록(localStorage)·공유 모달·다크 크리스마스 테마·눈 내림 효과 |
| `img/` | 상품 이미지 (현재 34종 상품과 1:1 대응, JPEG) |
| `vercel.json` | 정적 배포 설정 — `cleanUrls`, 캐시 헤더(HTML은 재검증, 이미지는 1일 캐시 + stale-while-revalidate), 보안 헤더 |
| `README.md` | 이 문서 |

포함하지 않는 것: 백엔드(`app.py`), 미니앱 런타임 폴더(`.mini-apps/`), 개인 메모리·토큰·계정 파일.

## Vercel 배포 (1클릭)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FGOLDEN77-pixel%2Fgoldenbuy)

버튼을 누르면 Vercel 가입/로그인 후 이 저장소를 그대로 가져와 배포합니다. 직접 하려면:

1. [vercel.com/new](https://vercel.com/new) → **Add New… → Project** → `GOLDEN77-pixel/goldenbuy` **Import**
2. Framework Preset은 **Other**, Build Command·Output Directory·Install Command는 비워 둔 채로 **Deploy**

배포가 끝나면 `https://<프로젝트명>.vercel.app` 주소가 생기고, 이후 이 저장소의 `main` 브랜치에 push할 때마다 Vercel이 자동으로 다시 배포합니다. 프로젝트 설정 → Domains에서 원하는 도메인을 연결할 수 있습니다.

## 정적 호스팅용 동작

- **상품 링크**: `#static-cta-pool`에 있는 실제 `<a href>` 링크를 상품 모달이 열릴 때 옮겨 보여줍니다(scroll·클릭 정상 동작).
- **클릭 수·찜 목록**: 별도 백엔드가 없으므로 서버로 보내지 않고 방문자 브라우저의 `localStorage`에만 저장합니다.
- **공유 링크**: 공유 모달의 기본 주소는 현재 접속한 `location.origin`(예: `https://goldenbuy.vercel.app/`)을 사용합니다. `file://`처럼 origin이 없는 환경에서만 기존 피클 미니앱 공개 링크로 대체됩니다.
- **백엔드 호출**: 피클 미니앱 런타임처럼 `window.initialData`가 주입된 환경에서만 `api/stats`·`api/click`을 호출하고, 정적 호스팅에서는 API 요청 자체를 하지 않습니다.
- **SEO**: `description`, `robots`, Open Graph(`og:title`·`og:description`·`og:type` 등), Twitter 카드, 파비콘을 포함합니다.

## 상품 자동 갱신 구조 (향후)

골든Buy의 원본 소스는 운영 워크스페이스의 `sites/golden-deal/index.html`이며, 예약 루틴이 새 상품을 원본에 자동 반영합니다.

- **쿠팡 파트너스 루틴** (매일 10·14·20시 게시): 게시한 상품을 `PRODUCTS` 배열 맨 앞(최신순)에 추가하고 `#static-cta-pool`에 CTA `<a href>`를 추가, 대표 이미지를 `sites/golden-deal/img/`에 복사한 뒤 피클 미니앱(`e8fa3f5f-0b6d-4443-9d16-64c47cd76e88`)을 갱신합니다.
- **에이블리 루틴** (매일 12·16·22시 게시): 같은 방식으로 에이블리 상품을 추가하고 미니앱을 갱신합니다.

이 저장소는 원본의 **정적 배포용 사본**입니다. 상품이 추가되면 아래 세 가지를 원본에서 이 저장소로 동기화한 뒤 `main`에 commit & push하면 Vercel이 자동 재배포합니다.

1. `index.html`의 `PRODUCTS` 배열과 `#static-cta-pool` 링크
2. `img/`의 새 이미지 파일
3. 정적 배포 전용 패치 유지: ① SEO 메타 태그 ② `PUBLIC_URL`의 `location.origin` 기반 계산 ③ `HAS_BACKEND`(`window.initialData` 존재 시에만 API 호출) 가드 ④ `syncShareLinkText()` ⑤ `#shareLinkText` 초기값 비움

동기화 후에는 `PRODUCTS` 개수 ↔ `#static-cta-pool` 링크 수 ↔ `img/` 파일 수가 서로 맞는지, JS 문법 오류가 없는지 확인해 주세요.

## 고지

쿠팡 파트너스 및 에이블리 크리에이터 활동의 일환으로, 이 사이트의 링크를 통해 구매가 이루어질 경우 일정액의 수수료를 제공받을 수 있습니다. 구매 가격에는 추가 비용이 발생하지 않으며, 최종 가격·품절 여부는 판매처 페이지에서 확인해 주세요. (사이트 하단에 같은 안내 문구가 표시됩니다.)

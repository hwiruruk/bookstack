# 예스24 Open API 프록시 — Cloudflare Worker

예스24 Open API는 발급받은 API Key를 `X-Api-Key` 요청 헤더에 담아 인증합니다.
브라우저에서 커스텀 헤더를 직접 실어 보내려면 CORS 사전 요청(preflight)이 필요하고,
무엇보다 예스24 공식 문서가 **"API Key를 클라이언트 사이드 코드에 직접 포함하지
마세요"**라고 못박고 있습니다. 그래서 이 Worker가 API Key를 서버(Worker)에만
보관하고, Book Stack은 Worker를 통해서만 예스24 API를 호출합니다.

## 최애의 독서와 같이 쓰는 경우

이 Worker는 최애의 독서 편집기(favorbook.co.kr)와 함께 쓸 수 있습니다. 예스24 경로
(`/goods/itemList`, `/goods/itemDetail`)는 최애의 독서 저장소의 `tools/yes24-proxy/worker.js`와
동작이 똑같고, 도서관 확인용 `/library/*` 경로만 추가됐습니다. 그래서 이 파일로 교체해도
최애의 독서 쪽 책 검색은 영향을 받지 않습니다.

- `ALLOWED_ORIGIN`에는 두 서비스의 출처가 모두 있어야 합니다:
  `https://hwiruruk.github.io,https://favorbook.co.kr,http://localhost:8000,http://localhost:8765`
  (값을 비워 두면 위 목록이 기본값으로 쓰입니다.)
- 나중에 최애의 독서 저장소의 예전 worker.js로 다시 배포하면 `/library/*` 경로가 사라집니다.
  두 저장소의 worker.js를 같은 내용으로 맞춰 두는 것을 권장합니다.

## 배포 (10분, 한 번만)

1. https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Create Worker**
2. Worker 이름은 자유 (예: `yes24-proxy`)
3. **Edit code** → 좌측 내용을 [`worker.js`](./worker.js)로 통째로 교체
4. **Save and Deploy**
5. **Settings → Variables and Secrets**:
   - `YES24_API_KEY` = 예스24 개발자센터(developers.yes24.com)에서 발급받은 API Key
     — 반드시 **Secret**으로 추가하세요(Encrypt 옵션 체크). 절대 평문 Variable로
     저장하지 마세요.
   - `ALLOWED_ORIGIN` = `https://hwiruruk.github.io,https://favorbook.co.kr,http://localhost:8000,http://localhost:8765`
     (콤마 구분, Book Stack을 띄울 모든 출처를 적습니다. GitHub Pages는 저장소
     경로와 무관하게 출처가 `https://hwiruruk.github.io` 하나이므로, 다른
     github.io 프로젝트에서 이미 같은 Worker를 쓰고 있다면 등록이 이미
     돼 있을 수 있습니다.)
6. (선택) **Custom Domains**에 서브경로로 묶기. 안 묶어도 `*.workers.dev` 도메인으로
   바로 사용 가능

## (선택) 도서관 소장 확인 켜기

Book Stack의 **📚 도서관 소장 확인**, 책 상세 창의 **WHERE TO READ** 영역은 같은 Worker의
`/library/check`, `/library/loan` 경로를 씁니다. 도서관 정보나루(국립중앙도서관) Open API로
서울 공공도서관 소장 여부와 내 지역(기본 구로구) 도서관의 소장·대출 가능 여부를 조회합니다.

1. https://www.data4library.kr 회원가입 → 마이페이지 → **인증키 신청** (승인까지 하루 정도 걸릴 수 있음)
2. 발급된 인증키를 Worker **Settings → Variables and Secrets**에 `DATA4LIB_API_KEY`로 추가
   (반드시 **Secret**으로)
3. Worker 코드를 최신 [`worker.js`](./worker.js)로 다시 붙여넣고 **Deploy**
4. Book Stack **⚙️ 설정**에서 "내 지역 도서관"(예: `구로구`)을 확인

- 지역 도서관은 정보나루가 알려 준 도서관 주소에 설정한 이름(예: `구로구`)이 들어 있는지로 골라냅니다.
- ISBN이 없는 책은 제목·저자로 정보나루 도서 검색을 해서 ISBN을 찾습니다. 다른 판본이 잡히면
  책 상세 창에서 ISBN을 직접 고친 뒤 [도서관 다시 확인]을 누르세요.
- 정보나루 인증키는 **하루 호출 한도**(기본 500회)가 있습니다. 소장 확인은 책 1권당 1~2회,
  대출 가능 확인은 상세 창에서 누를 때만 지역 도서관 수만큼 호출합니다. 정보나루 데이터는
  매일 갱신되므로 "대출 가능"은 실시간이 아닐 수 있습니다.
- 교보 전자도서관(주소에 `/elibrary-front/`가 들어간 곳, 예: 구로구 전자도서관
  `ebook.guro.go.kr`, 대학 전자도서관 다수)은 `/ebook/kyobo` 경로로 확인합니다. Worker가 로그인
  없이 보이는 공개 검색 결과 페이지를 읽어 소장 여부와 대출·예약 현황만 정리해 돌려줍니다.
  정보나루 인증키는 쓰지 않습니다.
- 밀리의 서재는 검색에 로그인이 필요해 자동 조회하지 않습니다. Book Stack에서
  [검색 ↗]으로 열어 보고 있음/없음을 표시하는 방식입니다.

## Book Stack에 연결

Book Stack 우측 상단 **⚙️ 설정** 버튼 → 프록시 Worker URL 입력:

```
https://<your-worker>.<your-account>.workers.dev
```

(끝에 슬래시나 경로를 붙이지 않습니다. Book Stack이 `/goods/itemList`를
알아서 붙입니다.)

저장 → 검색창에서 책 검색 → 결과가 떠야 정상입니다.

## 동작

- Book Stack은 이 Worker에 커스텀 헤더 없이 평범한 GET 요청만 보냅니다
  (예: `<worker>/goods/itemList?query=클린코드&category=BOOK&pageSize=20&detail=N`).
- Worker는 요청 경로가 `/goods/itemList` 또는 `/goods/itemDetail`일 때만
  통과시키고, `https://apis.yes24.com/v1<경로>`로 그대로 전달하면서
  `X-Api-Key` 헤더를 자기 환경변수 값으로 채워 넣습니다.
- `ALLOWED_ORIGIN`에 없는 출처에서 호출하면 CORS 헤더가 안 나가서 브라우저가
  거부합니다.
- API Key는 Worker 환경변수에만 있고 Book Stack 코드·localStorage 어디에도
  저장되지 않습니다 — Worker URL이 노출돼도 키는 새지 않습니다.

## 비용 / 한도

- Cloudflare Workers 무료 플랜: 일 100,000 요청.
- 예스24 쪽 한도는 API Key 등급별로 다름 (기본키 기준 일 20,000회, 초당 10회
  버스트). 초과 시 HTTP 429가 그대로 Book Stack까지 전달됩니다. 등급/사용량은
  developers.yes24.com의 "API 이용 현황"에서 확인하세요.

## 트러블슈팅

| 증상 | 원인 / 해결 |
|------|-------------|
| `Worker에 DATA4LIB_API_KEY가 설정되지 않았습니다` (500) | 도서관 소장 확인을 쓰려면 정보나루 인증키를 Secret으로 추가 |
| `정보나루: ...` (502) | 인증키가 아직 승인 전이거나 하루 호출 한도 초과. 다음 날 다시 시도 |
| `전자도서관 응답 오류` / `자동 확인 실패` | 전자도서관 사이트가 Worker의 접속을 막았거나 점검 중. [검색 ↗]으로 열어 보고 직접 있음/없음 표시 |
| `허용되지 않은 경로입니다` (404) | Book Stack이 잘못된 경로로 호출 중이거나 Worker 코드가 최신이 아님 |
| `Worker에 YES24_API_KEY가 설정되지 않았습니다` (500) | Settings → Variables and Secrets에 `YES24_API_KEY`를 추가했는지 확인 |
| `유효하지 않은 API Key입니다` (AUTH_002) | 발급받은 Key 값이 정확한지, 폐기되지 않았는지 확인 |
| Book Stack이 Worker를 호출조차 못 함 (CORS 에러) | `ALLOWED_ORIGIN`에 현재 Book Stack 출처(`https://hwiruruk.github.io`)가 빠짐 |
| `예스24 서버 호출 실패` (502) | 예스24 서버 일시 장애. 잠시 후 재시도 |
| `429` 응답 | 초당/일일 호출 한도 초과. 잠시 후 재시도하거나 상위 등급 키로 교체 |

# API 아키텍처

> matchzoom은 Next.js BFF(Backend for Frontend) 패턴을 사용한다.
> 클라이언트는 Supabase·카카오 API를 직접 호출하지 않고, 반드시 `/api/*` 라우트를 통한다.

---

## 전체 요청 흐름

```
Client Component ('use client')
  ↓  bffFetch — credentials: include (HttpOnly 쿠키 자동 포함)
Next.js BFF Route Handler (app/api/...)
  ↓  createAuthorizedRoute — session JWT 검증 → userId 추출
  ↓  supabaseFetch — Secret key 주입 (RLS 없음)
Supabase (PostgreSQL)
```

---

## 핵심 fetch 레이어

| 파일 | 역할 |
|------|------|
| `shared/api/coreFetch.ts` | 모든 fetch의 기반. AbortController 타임아웃(10초), 에러 파싱 |
| `shared/api/bffFetch.ts` | 클라이언트→BFF 호출. 401 시 `/api/auth/refresh` 자동 재시도 (실패해도 강제 리다이렉트 없음) |
| `shared/api/supabaseFetch.ts` | BFF→Supabase. `apikey` + `Authorization: Bearer {SECRET_KEY}` 주입 |
| `shared/api/kakaoFetch.ts` | BFF→카카오. `kauthFetch`(토큰 교환) / `kapiFetch`(유저 정보·로그아웃) |
| `shared/api/createAuthorizedRoute.ts` | BFF Route Handler HOF. session JWT 검증 후 `userId` 컨텍스트 주입 |
| `shared/api/openAiFetch.ts` | BFF→OpenAI. `coreFetch` 기반, JSON mode, 30초 타임아웃 |

---

## 인증 흐름 (카카오 소셜 로그인)

```
1. 클라이언트  →  GET /api/oauth/kakao/authorize
                   └→ 302 kauth.kakao.com/oauth/authorize

2. 카카오       →  GET /api/oauth/kakao/callback?code=...
                   ├→ POST kauth.kakao.com/oauth/token  (code → 카카오 토큰)
                   ├→ GET  kapi.kakao.com/v2/user/me    (카카오 유저 프로필)
                   ├→ POST Supabase /rest/v1/users       (upsert)
                   ├→ signSession(userId)                (JWT 서명)
                   └→ 200 HTML + Set-Cookie  →  window.location.replace('/')

3. 이후 요청    →  BFF가 session 쿠키 검증 → userId 추출 → Supabase 쿼리
```

---

## 세션 쿠키

로그인 성공 시 세 가지 HttpOnly 쿠키를 발급한다:

| 쿠키 | 값 | 만료 | 역할 |
|------|----|------|------|
| `session` | `jose` 서명 JWT `{ userId }` | 30일 | 유저 식별·인증 |
| `kakaoAccessToken` | 카카오 액세스 토큰 | 6시간 | 카카오 API 호출 |
| `kakaoRefreshToken` | 카카오 리프레시 토큰 | 60일 | 토큰 갱신 |

모든 쿠키 공통 옵션: `HttpOnly; Secure(prod); SameSite=Strict; Path=/`

---

## BFF 인증 라우트

| 라우트 | 역할 |
|--------|------|
| `GET /api/oauth/kakao/authorize` | 카카오 로그인 페이지로 redirect |
| `GET /api/oauth/kakao/callback` | code→토큰 교환→upsert→JWT 발급→쿠키 저장 |
| `POST /api/auth/refresh` | 카카오 토큰 갱신 + session JWT 재발급 |
| `POST /api/auth/logout` | 카카오 세션 무효화 + 쿠키 삭제 |
| `GET /api/users/me` | 로그인 유저 정보 조회 |
| `GET /api/profiles` | 로그인 유저 프로필 조회 |
| `POST /api/profiles` | 설문 결과 프로필 upsert (`on_conflict=user_id`) |
| `GET /api/match` | AI 매칭 결과 조회 (`match_results` 테이블) |
| `POST /api/match` | AI 직업 매칭 생성 → `match_results` upsert |
| `GET /api/job-postings` | 한국장애인고용공단 채용공고 API 프록시. `regagnName`(주관 센터명) 기반 지역 필터 + 점수 정렬 후 최대 20개 반환. 테스트 계정은 Supabase 미호출 — TEST_PROFILE 직접 주입. 순수 로직(`parseJobItems`, `dedupeItems`, `rankPostings`)은 `features/dashboard/utils/jobPostings.ts`로 분리되어 route와 `app/page.tsx` SSR 프리페치가 공유한다 |
| `GET /api/bookmarks` | 로그인 유저의 북마크 공고 목록 조회. `posting_url` 고유성(테이블의 `unique (user_id, posting_url)` 제약)을 위해 `detailUrl`에 공고 내용 기반 해시를 fragment(`#hash`)로 부착한다 — 같은 회사의 다른 공고를 각각 북마크할 수 있도록 함. fragment는 브라우저에서만 해석되어 work24 검색 동작에는 영향 없음 |

---

## 테스트 계정 (개발용)

카카오 OAuth 없이 즉시 로그인할 수 있는 개발 전용 우회 경로.

### 동작 원리

```
POST /api/auth/test-login
  → signSession("0")  ← userId "0" JWT 발급 (Supabase ID는 1부터 시작 → 충돌 없음)
  → session 쿠키 저장 (카카오 토큰 없음)

이후 BFF 요청
  → createAuthorizedRoute가 session 검증 → userId = "0" 추출
  → 각 route 첫 줄에서 조기 반환 (Supabase 미호출)
```

**인증 레이어**: 진짜 (SESSION_SECRET으로 서명된 JWT)  
**데이터 레이어**: 완전히 가짜 (Supabase 호출 없음)

### 가짜 데이터 상수 (`shared/constants/testUser.ts`)

| 상수 | 내용 |
|------|------|
| `TEST_USER_ID` | `"0"` |
| `TEST_USER` | nickname: "테스트 계정", isTestUser: true |
| `TEST_PROFILE` | 경기도, 지체장애(장애의 정도가 심하지 않음), 같은 일 반복하기·컴퓨터·기기 다루기 선호 |
| `TEST_MATCH` | 반려동물돌봄 85% / 부품 조립 80% / 제품 검수 보조 78% |

TEST_PROFILE의 모든 필드 값은 실제 서베이 선택지(`features/survey/utils/options.ts`)에 존재하는 값으로 유지한다.
TEST_MATCH의 `summary_text`와 `top3_jobs`는 실제 NCS API + OpenAI 매칭 파이프라인을 수동 실행한 결과를 반영한다. 하드코딩 스타일로 임의 작성하지 않는다.

### 인터셉트 적용 라우트

| 라우트 | 테스트 계정 동작 |
|--------|----------------|
| `GET /api/users/me` | TEST_USER 반환 |
| `GET /api/profiles` | TEST_PROFILE 반환 |
| `GET /api/match` | TEST_MATCH 반환 |
| `GET /api/bookmarks` | 빈 배열 반환 |
| `POST/DELETE /api/bookmarks` | no-op (Supabase 미호출) |

### 쓰기 작업 차단 패턴

테스트 계정으로 쓰기 작업 시도 시 "로그인이 필요해요" ConfirmModal 표시 → "로그인하기" 클릭 시 카카오 로그인으로 이동.

| 작업 | 차단 위치 |
|------|-----------|
| 북마크 추가·해제 | `useBookmarkToggle`, `useBookmarkRemove` — `user.isTestUser` 체크 |
| 프로필(검사) 수정 | `ProfileView.handleEdit` — `user.isTestUser` 체크 |

### 헤더 버튼 분기

| 상태 | 표시 |
|------|------|
| 미로그인 | "테스트 계정으로 로그인" (ghost) + "로그인" (secondary) |
| 테스트 계정 로그인 | 프로필 아이콘 + "테스트 계정 로그아웃" |
| 실제 계정 로그인 | 프로필 아이콘 + "로그아웃" |

### 신규 라우트

| 라우트 | 역할 |
|--------|------|
| `POST /api/auth/test-login` | userId "0" JWT 발급, session 쿠키 저장 |
| `POST /api/auth/test-logout` | 쿠키 삭제 (카카오 API 호출 없음) |

---

## BFF Route Handler 작성 패턴

```ts
// app/api/profiles/route.ts
export const GET = createAuthorizedRoute(async ({ userId }) => {
  const rows = await supabaseFetch<Profile[]>(
    `/rest/v1/profiles?user_id=eq.${userId}&select=*`,
  );
  return rows[0] ?? null;
});

export const PATCH = createAuthorizedRoute<UpdateProfileBody>(
  async ({ userId, body }) => {
    const rows = await supabaseFetch<Profile[]>(
      `/rest/v1/profiles?user_id=eq.${userId}`,
      { method: 'PATCH', body: JSON.stringify(body), headers: { Prefer: 'return=representation' } },
    );
    return rows[0];
  },
);
```

### Supabase REST 쿼리 패턴

| 작업 | 메서드 | Prefer 헤더 |
|------|--------|-------------|
| 조회 | GET | — |
| 생성 | POST | `return=representation` |
| Upsert | POST | `resolution=merge-duplicates,return=representation` |
| 수정 | PATCH | `return=representation` |
| 삭제 | DELETE | — |

> PATCH / DELETE는 반드시 `&user_id=eq.{userId}` 조건을 추가한다 (타인 데이터 접근 방지).

---

## TanStack Query 초기화 및 서버 프리페치

### QueryClient 초기화 (`shared/providers/query-provider.tsx`)

`QueryClient`는 `useState` 초기화 방식으로 생성한다.

```ts
// 올바른 방식
const [queryClient] = useState(() =>
  new QueryClient({
    defaultOptions: {
      queries: {
        throwOnError: true,
      },
    },
  }),
);

// 금지 — 모듈 레벨 싱글턴
const queryClient = new QueryClient(); // SSR 환경에서 여러 유저 요청이 동일 인스턴스를 공유해 데이터 오염 발생
```

`throwOnError: true`를 전역 기본값으로 설정한다. `useQuery` / `useInfiniteQuery`가 실패하면 에러를 throw해서 가장 가까운 Error Boundary(`error.tsx`)가 자동으로 잡는다. 컴포넌트마다 `isError` 분기를 작성하지 않아도 빈 화면 대신 에러 UI가 노출된다.

`useCurrentUser`는 queryFn 내부에서 에러를 catch해 `null`을 반환하므로 이 설정의 영향을 받지 않는다 (401 미인증이 정상 케이스이기 때문).

### 서버 프리페치 (`HydrationBoundary`)

대시보드처럼 서버에서 데이터를 미리 조회할 수 있는 페이지는 `HydrationBoundary` 패턴을 사용한다.
클라이언트 훅이 마운트된 뒤 다시 API를 호출하지 않고 서버에서 채운 캐시를 그대로 사용한다.

```ts
// app/page.tsx (Server Component)
const queryClient = new QueryClient();
queryClient.setQueryData(PROFILE_QUERY_KEY, profile);
queryClient.setQueryData(MATCH_RESULT_QUERY_KEY, matchResult);
queryClient.setQueryData(JOB_POSTINGS_QUERY_KEY, jobPostings);

return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <DashboardView />
  </HydrationBoundary>
);
```

**데이터 흐름:**
```
서버 → supabaseFetch + 외부 공고 API(work24) → setQueryData → dehydrate → HydrationBoundary → 클라이언트 캐시 복원
```

쿼리키는 각 훅에서 상수로 export해 Server Component·mutation·테스트에서 공유한다:

| 상수 | 정의 파일 |
|------|-----------|
| `PROFILE_QUERY_KEY` | `features/profile/hooks/useProfile.ts` |
| `MATCH_RESULT_QUERY_KEY` | `features/match/hooks/useMatchResult.ts` |
| `JOB_POSTINGS_QUERY_KEY` | `features/dashboard/hooks/useJobPostings.ts` |
| `BOOKMARKS_QUERY_KEY` | `features/profile/hooks/useScrapedJobs.ts` |

`app/page.tsx`는 profile/match-result뿐 아니라 `/api/job-postings`에 해당하는 데이터도 서버에서 직접 조회(외부 API + bookmarks 병렬 fetch → `rankPostings`)해서 프리페치한다. 이 경우 클라이언트의 `useJobPostings`는 마운트 직후 네트워크 호출 없이 hydrated 캐시를 그대로 사용한다.

`data ?? []` 방어 처리는 (로그아웃·프로필 미생성 등) 서버 프리페치 분기를 타지 않은 상태에서도 훅이 안전하게 동작하도록 호출부에서 유지한다.

---

## 공고 데이터 캐싱 구조

공고 데이터는 두 단계의 서버 캐시로 관리된다.

| 캐시 | 키 | revalidate | 내용 |
|------|----|------------|------|
| `getCachedRawItems` | `['job-postings-raw']` | 300초 | 외부 API 원본 공고 목록 (전 유저 공유) |
| `getCachedRankedPostings` | `['ranked-postings', userId]` | 300초 | userId별 Supabase 조회 + ranking 결과 |

```
필터 요청 흐름 (캐시 워밍 후)
BFF → getCachedRankedPostings(userId) [캐시 히트]
        → applyFilters()
          → slice(cursor, cursor+12)
          → 반환
```

- 첫 요청(페이지 진입)에서 `getCachedRankedPostings`가 Supabase 조회 + ranking 결과를 캐싱
- 이후 필터 변경 요청은 캐시에서 ranked 목록을 읽어 filter/slice만 실행
- 두 캐시 모두 revalidate를 300초로 맞춰 외부 공고 갱신 주기와 일치시킴
- 클라이언트 React Query는 필터 조합별 12개 페이지를 별도로 캐싱 (`staleTime: 5분`)

---

## 유저 정보 (React Query)

Zustand 없음. 유저 정보도 TanStack Query로 관리한다.

```ts
// 어디서든 호출 가능
const { data: user } = useCurrentUser();
if (!user) return <GuestView />;
```

`useCurrentUser` → `GET /api/users/me` → `supabaseFetch` → Supabase users 테이블

### 로그인 후 상태 갱신

카카오 로그인은 콜백에서 200 HTML + JS redirect 방식을 사용한다. `SameSite=Strict` 쿠키가 카카오(크로스사이트) → 콜백 → `/` 리다이렉트 체인에서 전송되지 않는 문제를 방지한다.

테스트 계정 로그인은 `useTestLogin` 성공 시 `queryClient.invalidateQueries({ queryKey: CURRENT_USER_QUERY_KEY })`를 호출해 페이지 리로드 없이 헤더를 즉시 갱신한다.

로그아웃은 `useLogout` 훅을 사용한다. 성공 시 `currentUser` 쿼리 캐시를 즉시 null로 초기화 후 `/`로 이동한다.

```ts
const { mutate: logout, isPending } = useLogout();
```

---

## 환경 변수

```bash
SUPABASE_URL=
SUPABASE_SECRET_KEY=        # Secret key (구 service_role_key)
KAKAO_REST_API_KEY=
KAKAO_CLIENT_SECRET=
KAKAO_REDIRECT_URI=http://localhost:3000/api/oauth/kakao/callback
SESSION_SECRET=             # openssl rand -base64 32
OPENAI_API_KEY=             # 서버 전용 — AI 매칭
JOB_API_BASE_URL=           # 한국장애인고용공단 채용공고 API 엔드포인트
JOB_API_KEY=                # 공공데이터포털 서비스 인증키 (디코딩 값)
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

---

## proxy.ts (구 middleware.ts)

Next.js 16부터 `middleware.ts` → `proxy.ts`, 함수명 `middleware` → `proxy`로 변경됐다.
`/profile`, `/survey` 접근 시 `session` 쿠키의 JWT를 검증한다.
만료·위변조 시 `/`로 redirect한다.

---

## AI 직업 매칭 (/api/match)

프로필 데이터를 OpenAI에 보내서 직업 성향 분석 결과를 생성하고 `match_results` 테이블에 저장한다.

### 요청 흐름 (POST)

```
Client → bffFetch('/match', POST)
  → BFF Route Handler
    → profiles 조회 (supabaseFetch)
    → 프롬프트 빌드 (matchStrategy.buildMessages)
    → OpenAI 호출 (openAiFetch)
    → Zod 응답 검증 (AiMatchResponseSchema)
    → match_results upsert (on_conflict=user_id)
```

### 요청 흐름 (GET)

```
Client → bffFetch('/match', GET)
  → BFF Route Handler
    → match_results 조회 (supabaseFetch, user_id 필터)
    → 결과 반환 (없으면 null)
```

### 단일 전략 구조

```
src/features/match/strategies/
├── types.ts           ← MatchStrategy 인터페이스
├── matchStrategy.ts   ← 단일 프롬프트 (7단계 파이프라인)
└── index.ts           ← matchStrategy export
```

`MatchStrategy` 인터페이스:
```ts
type MatchStrategy = {
  name: string;
  buildMessages: (profile: Profile) => { system: string; user: string };
};
```

### 설문 제출 → match 자동 실행 흐름

`useSurveyForm.onSubmit()`에서 순서대로 실행한다:
1. `submitSurvey()` — 프로필 저장 (`isSubmitting: true`)
2. `generateMatch()` — AI 분석 실행 (`isMatching: true`, 전체화면 LoadingOverlay 표시)
3. match 완료 → 검사완료 모달 표시

### AI 응답 형식

```json
{
  "radar_chart": { "repetition": 85, "interpersonal": 40, "physical": 60, "hand_detail": 90, "env_sensitivity": 70 },
  "summary_text": "한 줄 성향 요약",
  "top3_jobs": [
    { "rank": 1, "job_name": "직종명", "match_pct": 92, "fit_level": "잘 맞아요" }
  ]
}
```

레이더 차트 5축: 반복 작업 / 대인관계 / 신체 활동 / 세밀한 손작업 / 환경 민감도 (각 0~100).
fit_level: `잘 맞아요` / `도전해볼 수 있어요` / `힘들 수 있어요`.

작업 가이드 → `docs/AI_match_guide.md`

---

## 테스트

Vitest 기반. BFF Route Handler 테스트 시 `next/headers`와 `supabaseFetch`를 mock한다.

```ts
vi.mock('next/headers', () => ({ cookies: vi.fn() }));
vi.mock('@/shared/api/supabaseFetch', () => ({ supabaseFetch: vi.fn() }));
```

필수 케이스: **성공 / 401(미인증) / 에러(DB 오류)** 3종 세트.

### 외부 API를 호출하는 BFF 테스트 (`GET /api/job-postings`)

외부 HTTP API(한국장애인고용공단)를 호출하는 라우트는 `vi.stubGlobal`로 전역 `fetch`를 mock한다.

```ts
vi.stubGlobal(
  'fetch',
  vi.fn().mockResolvedValue({ text: () => Promise.resolve(XML_STRING) }),
);
```

**주의 — fast-xml-parser 숫자 자동 파싱**: `<salary>2000000</salary>` 같은 숫자형 필드는 파싱 후 `number`로 변환된다. 라우트 내부에서 `item.salary.replace(...)` 호출 시 TypeError가 발생하므로, mock XML은 `<salary>월 2,000,000원</salary>` 형태처럼 숫자로 파싱되지 않는 문자열로 고정한다.

자세한 패턴 → `docs/CRUD_guide.md`

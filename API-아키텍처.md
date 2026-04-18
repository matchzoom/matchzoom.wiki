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
                   └→ 302 /profile  +  Set-Cookie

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

## 유저 정보 (React Query)

Zustand 없음. 유저 정보도 TanStack Query로 관리한다.

```ts
// 어디서든 호출 가능
const { data: user } = useCurrentUser();
if (!user) return <GuestView />;
```

`useCurrentUser` → `GET /api/users/me` → `supabaseFetch` → Supabase users 테이블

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
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

---

## proxy.ts (구 middleware.ts)

Next.js 16부터 `middleware.ts` → `proxy.ts`, 함수명 `middleware` → `proxy`로 변경됐다.
`/profile`, `/survey` 접근 시 `session` 쿠키의 JWT를 검증한다.
만료·위변조 시 `/`로 redirect한다.

---

## 테스트

Vitest 기반. BFF Route Handler 테스트 시 `next/headers`와 `supabaseFetch`를 mock한다.

```ts
vi.mock('next/headers', () => ({ cookies: vi.fn() }));
vi.mock('@/shared/api/supabaseFetch', () => ({ supabaseFetch: vi.fn() }));
```

필수 케이스: **성공 / 401(미인증) / 에러(DB 오류)** 3종 세트.

자세한 패턴 → `docs/CRUD_guide.md`

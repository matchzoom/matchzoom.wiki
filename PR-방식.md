# PR 방식

> 마주봄의 PR 생성 파이프라인.
> "PR 올려줘" 요청 시 Claude Code가 `/ship` 커맨드를 실행해 전체 절차를 자동화한다.

---

## 개요

PR을 올릴 때 아래 6단계가 자동으로 완수되어야 한다:

1. 로컬 CI 검증 (type-check / lint / build)
2. GitHub 이슈 생성
3. 커밋 (conventional commits)
4. PR 생성 (이슈 자동 연결)
5. 위키 작성 (wiki git 레포 직접 편집·push)
6. CI 모니터링 및 오류 수정

---

## /ship 커맨드

`"PR 올려줘"` 요청 시 반드시 `/ship` 커맨드를 실행한다.

```
/ship [작업 내용 간단 설명 (선택)]
```

커맨드 정의: `.claude/commands/ship.md`

---

## Step별 상세

### Step 1 — 로컬 CI 검증

```bash
pnpm type-check   # TypeScript 오류 없어야 함
pnpm lint         # ESLint 경고·오류 없어야 함
pnpm build        # 빌드 성공해야 함
```

실패 시 즉시 수정 후 재검증. 통과 후에만 다음 단계 진행.

### Step 2 — 이슈 생성

작업 내용을 파악해 새 GitHub 이슈를 먼저 생성한다.

```bash
gh issue create \
  --title "[TYPE] 작업 내용 요약" \
  --body "## 작업 내용\n...\n## 변경 이유\n..." \
  --label "라벨명"
```

**라벨 자동 매핑:**

| 커밋 타입 | GitHub 라벨 |
|-----------|-------------|
| `feat` | `feature` |
| `fix` | `bug` |
| `chore` | `setup` |
| `docs` | `documentation` |
| `design` / `style` | `ui` |

### Step 3 — 브랜치 생성 및 커밋

#### 3-1. 브랜치 생성 (절대 생략 불가)

현재 브랜치가 `main`이면 반드시 작업 브랜치를 먼저 만든다.
브랜치 없이 커밋하면 PR 생성 자체가 불가능하다.

```bash
git branch --show-current              # main이면 →
git checkout -b type/#이슈번호-short-description
```

예시: `chore/#27-add-branch-step-to-ship`, `feat/#30-survey-form`

#### 3-2. 커밋

미커밋 변경사항이 있을 때만 실행. 이미 커밋된 경우 스킵.

```
type: subject #이슈번호
```

### Step 4 — PR 생성

```bash
gh pr create --base main \
  --title "type: subject #이슈번호" \
  --body "..."
```

**필수 조건:**
- PR body에 `Closes #이슈번호` 포함 → 머지 시 이슈 자동 닫힘
- 이슈와 PR이 반드시 연결되어야 함

### Step 5 — 위키 작성

Claude Code가 wiki git 레포를 직접 조작한다.

```bash
# 없으면 clone, 있으면 pull
gh repo clone matchzoom/matchzoom.wiki /tmp/matchzoom.wiki
# 또는
git -C /tmp/matchzoom.wiki pull
```

1. `git diff main..HEAD` 분석
2. `.claude/rules/wiki-sync.md` 섹션 구조 따라 위키 작성
3. `Write` 툴로 `/tmp/matchzoom.wiki/PR-{번호}-{제목}.md` 생성
4. `Edit` 툴로 `Home.md` 목록 맨 위에 추가
5. 커밋 후 push

**GitHub Actions 불필요 — Claude Code 자체가 위키를 작성한다.**

### Step 6 — CI 모니터링

```bash
gh pr checks {PR번호} --watch
```

- 통과: PR URL 보고 후 완료
- 실패: 로그 분석 → 수정 → 커밋·푸시 → 재확인 (통과까지 반복)

---

## 위키 파일 구조

```
/tmp/matchzoom.wiki/
├── Home.md                                     ← PR 변경 이력 인덱스
├── PR-{번호}-{제목}.md                          ← PR별 상세 페이지
├── 프로젝트-구조.md                             ← 개요 문서
├── 하네스-구조.md
├── 디자인-방식.md
├── 퍼블-구현-방식.md
└── PR-방식.md
```

### PR 위키 페이지 필수 섹션

1. **개요** — 1~2문장 요약
2. **변경 배경** — 왜 필요했는지
3. **주요 변경 사항** — 영역별 `###` 서브타이틀로 세분화
4. **변경된 파일** — 주요 파일 목록과 한 줄 설명
5. **기술적 결정** — 중요한 결정 사항
6. **관련 이슈** — `Closes #이슈번호`

---

## 이슈-PR 연결 규칙

- **기존 이슈에 매핑 금지** — 작업한 내용에 대한 새 이슈를 반드시 생성
- PR body의 `Closes #번호`로만 연결 (GitHub 자동 닫힘 처리)
- 한 PR = 한 이슈 원칙

---

## 브랜치·커밋 형식

| 항목 | 형식 |
|------|------|
| 브랜치 | `type/#이슈번호-feature-name` |
| 커밋 | `type: subject #이슈번호` |
| PR 제목 | `type: subject #이슈번호` |

---

## 위키 초기화 (최초 1회)

GitHub Wiki는 웹 UI에서 첫 페이지를 생성해야 git 레포가 초기화된다.

1. `https://github.com/matchzoom/matchzoom/wiki` 방문
2. "Create the first page" 클릭 후 저장
3. 이후부터는 `/ship` 커맨드가 자동으로 위키를 관리

---

## 코드 리뷰 (Gemini)

PR 생성 시 `.github/gemini/prompt.txt` 기반 자동 코드 리뷰가 작동한다.

**리뷰 범위:**
- FSD 레이어 단방향 규칙 위반
- 런타임 에러 가능성
- 명백한 로직 버그
- 보안·인증 관련 위험
- 타입 안정성 붕괴

**리뷰 제외:** 코드 스타일, 리팩토링 제안, 성능 개선, 확실하지 않은 추측.
최대 1개 리뷰만 작성 (머지 차단 아님, 참고용).

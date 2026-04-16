# PR #24: chore: /ship 커맨드 및 Claude Code 직접 위키 파이프라인 구축

> **작성자:** aahreum | **생성일:** 2026-04-16

---

## 개요

GitHub Actions 없이 Claude Code 자체가 PR 생성 시 위키 git 레포를 직접 clone → 편집 → push하는 `/ship` 커맨드 파이프라인을 구축했다.

## 변경 배경

기존 `wiki.yml` GitHub Actions 방식은 `ANTHROPIC_API_KEY` secret을 GitHub에 별도 등록해야 동작했다. Claude Code 자체가 PR 파이프라인 전체를 담당하도록 구조를 변경해 외부 의존성을 제거했다.

## 주요 변경 사항

### /ship 커스텀 커맨드 구축

`.claude/commands/ship.md`에 6단계 파이프라인을 정의했다:

1. 로컬 CI 검증 (`pnpm type-check` / `pnpm lint` / `pnpm build`)
2. GitHub 이슈 생성 (커밋 타입 기반 라벨 자동 매핑)
3. 커밋 (미커밋 변경사항 있는 경우)
4. PR 생성 (`Closes #이슈번호` 자동 포함)
5. 위키 작성 (wiki git 레포 직접 clone → Edit/Write 툴로 편집 → push)
6. CI 모니터링 (실패 시 오류 수정 후 재확인)

### 위키 파일 구조 규칙 정의

`.claude/rules/wiki-sync.md`에 위키 작성 규칙을 명세했다:

- 위키 레포 경로: `/tmp/matchzoom.wiki/`
- 파일명 규칙: `PR-{번호}-{제목}.md`
- `Home.md` 최신순 목록 관리 방식
- PR 위키 페이지 7개 필수 섹션 구조

### CLAUDE.md 섹션 12 간소화

기존 4단계 수동 절차를 `/ship` 커맨드 참조 한 줄로 교체했다.

### GitHub Actions wiki.yml 제거

Claude Code 직접 방식으로 대체되어 불필요해진 워크플로우를 삭제했다.

## 변경된 파일

| 파일 경로 | 변경 유형 | 설명 |
|-----------|-----------|------|
| `.claude/commands/ship.md` | 추가 | /ship 커맨드 6단계 파이프라인 정의 |
| `.claude/rules/wiki-sync.md` | 추가 | 위키 파일 구조·섹션 규칙 |
| `.claude/settings.local.json` | 추가 | 로컬 권한 설정 (gh CLI 허용) |
| `CLAUDE.md` | 수정 | 섹션 12 PR 절차 업데이트 |
| `.github/workflows/wiki.yml` | 삭제 | Claude Code 직접 방식으로 대체 |

## 기술적 결정

- **ANTHROPIC_API_KEY 불필요**: Claude Code 자체 지능으로 위키 내용 작성. API 호출 없음.
- **gh CLI 인증 재사용**: GitHub token(`repo` scope)이 이미 있으므로 별도 설정 없이 wiki git 레포에 push 가능.
- **위키 레포 로컬 경로 고정**: `/tmp/matchzoom.wiki/` — 세션 간 유지, 재clone 방지.
- **위키 초기화 선행 조건**: GitHub Wiki는 웹 UI에서 첫 페이지 생성 후 git 레포가 활성화됨.

## 관련 이슈

Closes #23

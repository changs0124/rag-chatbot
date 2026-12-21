## 작업 요약

`docs/` 를 project-docs 번호 폴더에서 docs-tidy 구조(`guide/` · `spec/` · `ops/` + 7필드 머리말 + 루트 `INDEX.md`)로 옮겼습니다. 본문은 경로 문자열만 바꿨고, 문서 경로를 참조하던 검사 스크립트 · CI · Docker · 코드 주석도 새 경로로 맞췄습니다. 동작 코드 변화는 없습니다.

## 변경 전후

문서·설정만 바뀌는 작업이라 화면 캡처 대신 명령 출력을 남깁니다(원본은 `.issue/744/evidence/{before,after}/`).

| 검사 | 전 | 후 |
| --- | --- | --- |
| `docs_index.py check` | **실패** (`docs/01_specs/api.md: missing frontmatter`) | **통과** (docs 16 = INDEX 16) |
| `check-all.sh docs` | 통과 (참조 316 수집 · 302 실재, 섹션 67) | 통과 (참조 321 수집 · 307 실재, 섹션 67) |
| `check-doc-versions.sh` | 통과 | 통과 (25건, changelog 13건은 이력이라 제외) |
| `check-all.sh quick` | — | 통과 (응답 계약 · 런타임 버전 포함) |
| 옛 경로 `git grep` | — | 0건 (`.issue/` · changelog 이력 문장 제외) |

## 변경 파일

- `docs/**` — `git mv` 이동 15건 + `.gitkeep` 8개 삭제 + 머리말 15건, `docs/ops/work-format.md` 신규
- `INDEX.md` — `docs_index.py build` 로 생성
- `scripts/check-doc-sections.sh` · `scripts/check-doc-versions.sh` — 이력 제외 대상을 `docs/ops/changelog.md` 로
- `README.md` · `.github/workflows/ci.yml` · `backend/Dockerfile` · `docker-compose*.yml` · 코드·테스트 주석 — 경로 문자열
- `docs/guide/project-overview.md` — 옛 구조 설명(「비어 있는 자리」)과 AI 사용 가이드 1·3·4번을 새 구조로 바꿈(경로 외 본문 변경은 이 문서뿐)

## 검증

- 본문 보존 : 옮긴 15개 문서를 이동 전 파일과 줄 단위로 대조 → 14개는 줄 수 그대로, 바뀐 줄은 전부 경로 줄. project-overview 만 위 의도 변경 5줄
- changelog 코드 예시 속 가짜 링크(`[![x](img)](url)` 등)는 실재 대상이 아니라 그대로 둠
- 시험 환경 : Windows 11 · Git Bash · uv(PyYAML 6)

## 남은 이슈

- `docs/99_inbox/03-roles.md` 를 가리키는 두 곳(`V5__user_role.sql` · `AdminRoleSynchronizer.java`)은 원래 사라진 파일이고 마이그레이션 체크섬 때문에 그대로 둠
- `CLAUDE.md` 는 저장소가 추적하지 않는 파일(`.gitignore`)이라 repo-init 규칙 블록은 로컬에만 넣음
- GitHub Project 보드는 `gh` 토큰 project 권한이 없어 만들지 않음 → `work-format.md` 의 보드 칸은 보드를 만든 뒤 채움
- `~/.claude/commands/project-workflow.md` 등 project-docs 계열 커맨드는 옛 경로를 가리키지만 더 쓰지 않기로 해 그대로 둠

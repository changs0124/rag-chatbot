## 작업 요약

문서 다이어트. 저장소에서 가장 큰 파일이던 changelog(3328줄 · 462KB)의 2026-10-28 이전 구획을 아카이브로 옮기고, 옛 파일명 문구 · 같은 말 반복 · 아직 없는 보드의 필드 표 · INDEX 와 겹치던 문서 목록 표를 걷었습니다. 코드는 바꾸지 않았습니다.

## 증거를 화면 캡처로 남기지 않은 이유

바뀐 파일이 전부 Markdown 이라 화면 변화가 없습니다. 같은 검사를 변경 전후에 돌린 결과를 남겼습니다.

| 검사 | 전 | 후 |
| --- | --- | --- |
| `scripts/check-doc-refs.sh` | 통과 | 통과 |
| `docs_index.py check` | OK (15/15) | OK (16/16, 아카이브 추가) |
| 옛 이름 `CHANGELOG.md` · `[CONVENTIONS]` · `[CHANGELOG]` (changelog 제외) | 15곳 | **0건** |
| `docs/ops/changelog.md` | 3328줄 · 462KB | **204줄 · 80KB** (+ 아카이브 3142줄) |
| `docs/ops/work-format.md` | 75줄 | 57줄 |
| `docs/guide/project-overview.md` | 77줄 | 63줄 |

- 옮긴 changelog 본문은 원본 204행 ~ 끝과 **diff 0** 입니다.
- 상대 링크 검사에서 남는 6건은 인라인 코드 안의 `![img](url)` 예시라 실제 링크가 아닙니다. 변경 전에도 같은 6건이 있었고 위치만 아카이브로 옮겨졌습니다.

원본(기본 브랜치가 보호돼 있으면 `evidence/issue-750` 브랜치에 있음): [before/doc-checks.txt](https://github.com/changs0124/rag-chatbot/blob/evidence/issue-750/.issue/750/evidence/before/doc-checks.txt) · [after/doc-checks.txt](https://github.com/changs0124/rag-chatbot/blob/evidence/issue-750/.issue/750/evidence/after/doc-checks.txt)

## 변경 파일

- `docs/ops/changelog.md` → `docs/ops/changelog-archive.md` — `## [2026-10-28]` 부터 원문 그대로 이동
- `docs/ops/work-format.md` — 옛 이름, 태그 형식 두 줄 → 한 줄, 보드 필드 표 · 명령 예시 → 한 줄
- `docs/guide/project-overview.md` — 「Docs 구조」 문서 목록 표 → INDEX 포인터
- `docs/ops/tasks/current-sprint.md` → `backlog.md` 「관측 기록」 — 10-23 · 10-26 이후 다시 보이지 않은 관측 2건
- `README.md` · `docs/spec/*` — 링크 글자를 지금 파일 이름으로, `last_updated`, `INDEX.md` 재생성

## 남은 이슈

- 없음. Flyway 체크섬 때문에 둔 옛 문서 참조(`AdminRoleSynchronizer.java:28` · `V5__user_role.sql:9`)와 CI 잡 통합은 이슈에 적은 대로 범위 밖

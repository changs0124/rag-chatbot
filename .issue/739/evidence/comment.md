## #739 리포트 — 구조 · 규칙 문서를 현재 코드에 맞춤

### 바꾼 것 (문서만)
- `docs/CONVENTIONS.md` 「컴포넌트 패턴」
  - `export default function` 예외 둘 명시 : `ErrorBoundary`(class) · `Sidebar`(`memo(function Sidebar…)`, `Sidebar.tsx:31`)
  - Props : 「`interface XxxProps` 로 선언」 → 인라인 시그니처 타입이 기본(Composer :46 · MessageList :33 · ImageLightbox :29 등), 받는 값이 많은 공통 부품은 `interface`/`type XxxProps`(BackLink · Logo · PageShell · TextInput · icons)
- `docs/CONVENTIONS.md` shellcheck 줄 — 「같은 대상」 에서 `case-floors.env` 제외와 이유(`scripts/check-shell-lint.sh:13-15` 그대로)
- `docs/02_architecture/frontend.md` 폴더 표 — `hooks/` 에 `useModalFocus.ts`, `src/` 바로 아래 행(main · App · index.css · 저장소 규칙 테스트 4개) 추가
- `docs/04_tasks/current-sprint.md` — 「첫 토큰 전 heartbeat」 → 「첫 토큰 전 끊김 신호」, #713 의 20초 `:keepalive`(무음 끊김 방지, 전송 실패를 삼킴, 프론트 파서는 `event:`/`data:` 만 읽어 버림 — `endpoints.ts:143-144`)와 목적이 다름을 적음
- `docs/INDEX.md` — Current Tasks 설명 「현재 진행 중 작업」 → 「지켜보는 것 · 다음 후보 — 진행 중 작업은 GitHub 이슈」

### 증거 (문서라 캡처 생략)
- 변경 전 Props 규칙 원문 `before-lines.txt` · 전체 diff `diff.txt`
- `bash scripts/check-all.sh docs` 통과
- 빈 자리 폴더(.gitkeep) · `FEEDBACK.md` 는 사용자 결정으로 유지

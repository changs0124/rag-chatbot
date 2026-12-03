## #736 리포트 — 프론트 의존성 취약점 해소

### 바꾼 것
- `react-router` 8.3.0 → **8.5.3** (`package.json` `^8.5.3`) — high 3건 해소
- `ws` 8.21.1 → **8.23.1** (jsdom 전이 의존, lock 갱신) — high 1건 해소
- `frontend/audit-allowlist.json` : picomatch 예외(GHSA-fc5q-39xc-vjpf, #716) 삭제 → 빈 배열. 경보가 **2026-11-18 에 철회**돼(GitHub advisory `withdrawn_at`) 더는 잡히지 않는다
- lock 에 새 의존 1개 : `@remix-run/route-pattern` 0.22.1(react-router 8.5 의 의존)
- README 기술 스택 `React Router 8.3` → `8.5` · CHANGELOG `[Unreleased]` Fixed 한 줄

### 증거 (의존성만 바뀌어 화면 캡처는 생략, CI 와 같은 검사 출력으로 남김)
- 변경 전 `node scripts/check-npm-audit.mjs` : ✗ high 4건 + 철회 예외 1건, exit 1 → `before-check-npm-audit.txt`
- 변경 후 같은 명령 : `OK - high 이상 0건`, exit 0 → `after-check-npm-audit.txt`

### 검증 (`bash scripts/check-all.sh`)
- 통과 : 프론트 lint · test · build · 케이스 수 하한 · 의존성 audit · 셸 구문/정적 분석 · 문서 참조 · 섹션 이름 · 버전 주장
- 로컬에서 못 돈 것 : 백엔드 clean verify · 백엔드 이미지 빌드 — Docker Desktop 이 꺼져 있어 Testcontainers 가 못 떴다(백엔드는 이번 변경과 무관). gitleaks · trivy 는 로컬에 없음. 넷 다 CI 에서 돈다
- 라우팅 화면 확인은 Vercel 프리뷰에서 한다(PR 체크)

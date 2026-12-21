## 작업 요약

12-16 공개된 Vite critical 경보(GHSA-p4f5-76q4-ffq7)로 필수 체크 `deps (프론트)` 가 실패하던 것을 `frontend/package-lock.json` 의 vite 8.1.6 → 8.1.7 갱신으로 풀었습니다. `package.json` 범위와 허용 목록은 그대로입니다.

## 변경 전후

의존성만 바뀌어 화면 캡처 대신 명령 출력을 남깁니다(원본 `.issue/746/evidence/{before,after}/`).

| 항목 | 전 | 후 |
| --- | --- | --- |
| lock 의 vite | 8.1.6 | **8.1.7** |
| `check-npm-audit.mjs` | **실패** (`✗ critical GHSA-p4f5-76q4-ffq7 (vite) … 허용 목록에 없음`) | **통과** (high 이상 0건) |

## 변경 파일

- `frontend/package-lock.json` — vite 8.1.6 → 8.1.7, 함께 오는 `rolldown` · `@rolldown/binding-*` 1.1.5 → 1.1.8. 그 밖의 패키지 변화 없음
- `docs/06_changelog/CHANGELOG.md` — `[Unreleased]` Fixed 항목

## 검증

- `npm run lint` 통과 · `npm test -- --run` 37 파일 426/426 통과(케이스 하한 426) · `npm run build` 통과
- `bash scripts/check-all.sh docs` 통과
- 시험 환경 : Windows 11 · Node(.nvmrc) · npm

## 남은 이슈

- 없음. 운영은 Vercel 정적 빌드라 개발 서버 대상인 이 경보의 영향 밖이었습니다(추정 아님 — 경보 범위가 `vite dev` 서버)

## 작업 요약

#403 배포 순간에 나가 있던 토큰을 살리려고 둔 JWT 호환 분기와, 그 이행만 지키던 테스트를 걷었습니다. 지금 서버가 만드는 토큰에는 늘 `auth_time` 이 있어 정상 사용자의 동작은 바뀌지 않습니다.

## 증거를 화면 캡처로 남기지 않은 이유

화면 변화가 없는 백엔드 인증 로직 정리라, 같은 테스트를 변경 전후에 돌린 결과를 남겼습니다.

| 검사 | 전 (main) | 후 |
| --- | --- | --- |
| `JwtAbsoluteLifetimeTest` | 3 통과 | 3 통과 (옛 토큰 테스트 → 새 동작 테스트로 교체) |
| `JwtSlidingRefreshTest` | 6 통과 | 5 통과 (email 클레임 이행 테스트 삭제) |
| `./mvnw -B verify` 전체 | — | **449 통과 · 실패 0** · BUILD SUCCESS |
| 백엔드 케이스 하한 | 450 | 449 (사유는 changelog) |

원본: [before/jwt-tests.log](https://github.com/changs0124/rag-chatbot/blob/main/.issue/751/evidence/before/jwt-tests.log) · [before/summary.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/751/evidence/before/summary.txt) · [after/summary.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/751/evidence/after/summary.txt) · [after/mvnw-verify.log](https://github.com/changs0124/rag-chatbot/blob/main/.issue/751/evidence/after/mvnw-verify.log)

## 달라지는 동작

- `auth_time` 이 없는 토큰 : 전에는 `iat` 를 인증 시각으로 보고 재발급 → **이제 인증은 통과하되 재발급하지 않음**(만료되면 재로그인)
- 이 서버가 만든 토큰은 `sign()` 이 늘 `auth_time` 을 넣고 수명이 120분이라, #403(10-22) 전 토큰은 운영에 남아 있을 수 없음

## 변경 파일

- `backend/.../security/JwtService.java` — `authTime()` 이 없으면 `null`, `shouldRefresh()` 가 `null` 을 절대 수명 초과와 같게 처리
- `backend/.../security/JwtAbsoluteLifetimeTest.java` — `legacy_token_without_auth_time_uses_iat` → `token_without_auth_time_is_not_refreshed`
- `backend/.../security/JwtSlidingRefreshTest.java` — `legacy_token_with_email_claim_*` 삭제, 그 테스트만 쓰던 import 3 · `jwtSecret` 필드 정리
- `scripts/case-floors.env` · `docs/ops/changelog.md` — 하한 450 → 449 와 사유

## 남은 이슈

- 없음. 주석 정리는 #752 에서 따로

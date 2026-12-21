## 작업 요약

백엔드 주석에서 "없던 동안에는 · 이전 이름은 · 종전 · (리뷰 지적)" 같은 이력 서술과 낡은 버전 표기를 현재형으로 고쳤습니다. 주석만 바꿨고 동작 · 테스트 수 · 마이그레이션은 그대로입니다.

## 증거를 화면 캡처로 남기지 않은 이유

주석만 바뀌어 화면도 응답도 같습니다. 이력 표현 출현 수와 검증 결과를 변경 전후로 남겼습니다.

| 검사 | 전 | 후 |
| --- | --- | --- |
| "종전" | 25 | 21 (남은 곳은 테스트가 지키는 회귀 이유) |
| "없던 동안" | 3 | 1 (테스트 회귀 이유) |
| "리뷰 지적" | 6 | **0** |
| "이전 이름" · "옛 형태" · "Spring Boot 3.2" · "wrapper 가 쓰던" · "그 선언은 뺐음" | 각 1 | **0** |
| 주석이 아닌 변경 줄 | — | **0** (XML 주석 이어지는 줄 제외) |
| `db/migration/*.sql` sha256 | `0ef43bbe…` | `0ef43bbe…` (같음) |
| `./mvnw -B verify` | — | **450 통과 · 실패 0** · BUILD SUCCESS |
| 백엔드 케이스 수 | 450 | 450 |

원본: [before/comment-scan.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/752/evidence/before/comment-scan.txt) · [after/comment-scan.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/752/evidence/after/comment-scan.txt) · [after/mvnw-verify.log](https://github.com/changs0124/rag-chatbot/blob/main/.issue/752/evidence/after/mvnw-verify.log)

## 변경 파일

- `GlobalExceptionHandler.java` — "핸들러가 없던 동안에는 … 500" 5곳 → "폴백이 받으면 …" 현재형, "Spring Boot 3.2+ 는" 삭제
- `OpenAiRealService.java` · `ChatService.java` — "전에는 data URL…" 현재형, "(리뷰 지적)" · "예전 문구보다" 꼬리 제거
- `AppModeGuardTest` · `EmailDomainPolicyBindingTest` · `OpenAiServiceModeSelectionTest` · `ConversationDeleteIfEmptyTest` · `CitationMarkupFilterTest` — 옛 이름 · 옛 형태 · "(리뷰 지적)" 서술 제거
- `application.yml` · `pom.xml` · `Dockerfile` · `.env.example` · `docker-compose.yml` — 이력 서술 · 없앤 고정 설명 · 한 번만 해당하던 반영 메모 정리

## 일부러 남긴 것

- 테스트 javadoc 의 "종전에는" 21곳 — 그 테스트가 막는 회귀의 이유이고 날짜가 붙은 곳이 없음(이슈 규칙 "회귀 이유 자체는 유지")
- `OpenAiRealStreamFailureTest` 의 "예전 문구" 2곳 — 메서드 이름 `keeps_old_message` 와 짝
- 이슈 번호로 "왜" 를 밝히는 주석 · `JwtService.java`(#751) · `db/migration`

## 남은 이슈

- 없음

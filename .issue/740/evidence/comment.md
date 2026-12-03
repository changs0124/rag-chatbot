## #740 리포트 — 코드와 어긋난 주석 정정 (동작 변화 없음)

### 바꾼 것 (주석만, 8파일 · 바뀐 줄 22)
- 백엔드
  - `controller/ChatController.java:22` SSE 순서에 `error`(도중 오류) · `:keepalive` 주석 줄(`SseHeartbeat`) 추가
  - `openai/OpenAiRealService.java:385` 「동시 스트림 상한(16)」 → 「(기본 16, CHAT_MAX_CONCURRENT_STREAMS)」 — `application.yml:88`
  - `service/ConversationService.java:116-117` 「매시 정각 2차 패스」 → 「2차 패스(기본 매시 정각, ORPHAN_CLEANUP_CRON)」 — `application.yml:126`
  - `openai/OpenAiService.java:83` 「실 호출은 여기 뒤에만」 → 이 인터페이스 전체(업로드 · 상태 · 삭제 · 목록 포함)
  - 「테스트용」 표시 : `ChatConcurrencyLimiter.activeCount` · `trackedUsers`, `OpenAiMockService.simulateFileGone` · `lastAttachmentCount` · `lastHistory` (`RateLimiterService.trackedKeys` 와 같은 표기)
- 프론트
  - `Composer.tsx:512` 「글자 10px 밑줄 링크」 → 11px(바로 아래 버튼이 `text-[11px]`)
  - `useChat.ts:283` 「서랍」 → 저장소 용어 「드로어」

### 증거 (주석이라 화면 캡처 생략)
- **주석 아닌 줄 변경 0** : diff 의 +/− 22줄 전부가 `*` · `/**` · `//` · `{/*` 로 시작 → `changed-lines.txt`, 주석 아닌 줄 목록 `non-comment-lines.txt` 는 빈 파일
- `bash scripts/check-all.sh` : 셸 · 문서 · 응답 계약 · 런타임 버전 · 백엔드 케이스 하한 · 프론트 lint/test/build/하한 · 이미지 빌드 · audit 통과
- 백엔드 `./mvnw clean verify` : 첫 실행은 Docker Desktop 기동 전이라 Testcontainers 가 못 떠 실패 → 기동 뒤 재실행 **450건 통과 · 실패 0 · 오류 0**
- 로컬에 없어 못 돈 것 : gitleaks · trivy(CI 에서 돈다)

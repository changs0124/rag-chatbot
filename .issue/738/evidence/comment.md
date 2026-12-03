## #738 리포트 — 첨부 URL 재발급을 문서 셋에 반영

### 바꾼 것 (문서만, 코드 변경 없음)
- `docs/01_specs/features.md:129-130` (확대 보기 예외 표)
  - 서명 URL 만료 : 「고치지 않는다(백로그와 같은 원인)」 → 확대 이미지 `<img onError>` 가 재서명을 청한다(#558 · #587), 규칙은 frontend.md 「채팅 스트림 수신」
  - 내려받기 실패 : 「조용히 끝낸다」 → `role="alert"` 로 알리고, 만료면 재서명도 청한다(#587)
- `docs/01_specs/api.md:403` 「알려진 약점」 → 「만료 뒤」 : 이력 재조회로 새 서명 URL 로 바꿈 + 남은 한계(첨부마다 TTL 동안 한 번)
- `docs/04_tasks/backlog.md` 「파일 URL 수명」 행 삭제 — 권장안(만료 시 재발급)이 #558 로 들어감

### 근거 (코드 대조)
- `frontend/src/components/chat/ImageLightbox.tsx:133-139` 응답 `!res.ok` → `setDownloadFailed` + `onImageError` · `:153-155` 네트워크 실패 → `setDownloadFailed` · `:216` `<img onError>` · `:222-223` `role="alert"`
- `frontend/src/hooks/useChat.ts:35` `RESIGN_RETRY_MS` · `:325` `refreshAttachment`
- `docs/02_architecture/frontend.md:84-89` 가 이미 같은 동작을 적고 있었다

### 증거 (문서라 화면 캡처 생략)
- 낡은 문구 grep : 전 6줄(`before-grep.txt`) → 후 1줄(`after-grep.txt`, 새로 쓴 「만료 뒤」 문장 자체)
- `bash scripts/check-all.sh docs` 통과

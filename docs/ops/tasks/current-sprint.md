---
id: ops-tasks-current-sprint
title: 현재 스프린트·지켜보는 것·다음 후보
category: ops
summary: 아직 끝나지 않은 것만 두는 목록 — 드물게 관측되는 현상과 다음 작업 후보, 진행 중 작업은 GitHub 이슈
keywords:
- 현재 작업
- current sprint
- 스프린트
- 다음 후보
- 관측
related_files: []
last_updated: '2026-12-03'
---
# Current Sprint

여기에는 **아직 안 끝난 것만** 둔다. 끝난 일의 경위는 [CHANGELOG](../changelog.md) 가 정본이다.
아직 착수하지 않은 항목은 [backlog.md](./backlog.md), 진행 중인 이슈는 GitHub Issues 에 있다.

## 지켜보는 것

다시 보이면 횟수를 더하고, 잦아지면 이슈로 올린다. 실 응답의 모델 변동은 [live-integration](../../spec/live-integration.md) 「3-3. 지켜보는 응답 변동」 에 둔다.

- **CI 콜드 실행 지연** : 프론트 `AdminPage.test`(#513 뒤 `AdminUsersPage.test`) 「일회용 비밀번호 창은 배경 클릭으로 닫히지 않고 Esc · 닫기로 닫힌다」가 CI 에서 한 번 실패했다(10-26 PR #496, 문서만 바꾼 브랜치 · 재실행 통과 · 1040ms). #482 가 고친 `MessageListLazy` 와 같은 콜드 실행 지연으로 보인다.
- **Cloudflare 502** : cloudflared `malformed MIME header line ":"` 로 battery 에서 1회 났다 — 7일 로그 중 1건, 재현 0/10(10-23) — #515 와 같은 헤더 경합으로 보인다(같은 Tomcat 헤더 목록이 깨진 모양).

## 다음 후보

- 첫 토큰 전 끊김 신호(이슈 미등록) — 채팅 끊김 감지(운영 실측 3.2~5.9초)가 프론트 재확인 창 8초(#501)를 넘는 드문 경우를 없앤다. #713 의 20초 `:keepalive` 와는 목적이 다르다 — 그것은 Cloudflare 의 무음 끊김을 막는 주석 줄이고 전송 실패를 삼키며 프론트가 버린다. 이 후보는 프론트가 끊김을 더 일찍 알아챌 신호다. 그 밖 후보는 [frontend](../../spec/frontend.md) 「스트리밍 UI 규칙」 의 남은 한계와 [backlog.md](./backlog.md) 에서 고른다.

[#105](https://github.com/changs0124/rag-chatbot/issues/105) 는 「지금 고치지 않는다」 로 판정한 리뷰 항목의 영구 기록(`wontfix`)이라 열린 이슈 수를 셀 때 묶지 않는다.

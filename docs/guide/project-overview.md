---
id: guide-project-overview
title: 프로젝트 개요·스택·문서 지도
category: guide
summary: RAG 챗봇의 한 줄 정의, 스택·로컬 실행·배포 문서 위치, docs 폴더와 정본 위치 규칙, AI 협업 순서
keywords:
- 개요
- overview
- 문서 지도
- 정본
- docs 구조
- 스택
- 배포
- AI 사용 가이드
related_files:
- README.md
last_updated: '2026-12-21'
---
# rag-chatbot

> OpenAI API(모델은 `OPENAI_MODEL` 기본값) + OpenAI 플랫폼 Vector Store 기반 RAG 챗봇. 답변에 출처를 항상 표기하고, 자료가 없으면 그 사실을 밝힌 뒤 추론한다.

모노레포 : `frontend/` (React + Vite) · `backend/` (Spring Boot + MyBatis) · `docs/` (`guide/` · `spec/` · `ops/`)

## 스택 · 실행 · 배포

- **스택 · 버전** : [README](../../README.md) 「기술 스택」. CI 잡과 주 1회 스케줄은 [CONVENTIONS](./conventions.md) 「테스트·CI 게이트」, 체크 장애 대응은 [CONVENTIONS](./conventions.md) 「CI 장애 대응」
- **로컬 실행** : [README](../../README.md) 「로컬 실행」. 환경변수 정본은 `.env.example` 셋, `APP_MODE` 가드는 [backend](../spec/backend.md) 「실행 모드」
- **배포** : 2026-10-06 운영 시작. 절차는 [backend](../spec/backend.md) 「배포」 · [frontend](../spec/frontend.md) 「배포 (Vercel)」

## Docs 구조

1인 개발 + AI 협업 기준으로 **정본 하나만 남긴다.** 같은 사실을 두 곳에 적지 않는다.

| 문서 | 담는 것 |
|------|---------|
| [요구사항정의서](../spec/requirements.md) | `REQ-` ID 정본. AUTH · CHAT · RAG · ADMIN · OPS 다섯 카테고리 |
| [기능명세서](../spec/features.md) | `FEAT-` ID · 처리 흐름 · 예외 처리 · 범위 밖 |
| [ERD 설계서](../spec/erd.md) | 테이블 정의 · 인덱스 · 설계 원칙 · 사용량 조회 SQL |
| [API 명세서](../spec/api.md) | `API-` ID · 공통 규칙 · 에러 코드 |
| [OpenAI 실 연동 투입 절차](../spec/live-integration.md) | `mock` → `live` 전환 절차와 비용 발생 지점 |
| [Architecture](../spec/overview.md) | 시스템 전체 구조 · API 맵 · 데이터 흐름 · 알려진 제약 |
| [Frontend](../spec/frontend.md) | 라우팅 · 상태관리 · 스트리밍 UI · 첨부 UI 계약 |
| [Backend](../spec/backend.md) | 레이어 · 인증 · SSE 계약 · 유량 제어 · 배포 |
| [디자인 시스템](../spec/design-system.md) | 색 토큰 · 타이포 · 모션 · 컴포넌트 규칙 |
| [Conventions](./conventions.md) | 코드 스타일 & 패턴 규칙 |
| [Feedback](../ops/feedback.md) | 다건 수정 요청을 모아 한 번에 전달 |
| [Current Tasks](../ops/tasks/current-sprint.md) | 지켜보는 것(드문 관측) · 다음 후보 — 진행 중 작업은 GitHub 이슈 |
| [Backlog](../ops/tasks/backlog.md) | 코드베이스에서 확인된 미결 항목 |
| [Changelog](../ops/changelog.md) | 변경 이력 |

**정본 위치** — `REQ-` 는 요구사항정의서, `FEAT-` 는 기능명세서, `API-` 는 API 명세서,
테이블·컬럼은 ERD 가 정본이다. 이슈(`#NNN`)의 정본은 GitHub Issues 다. 기능이 늘면 새 파일을 만들지 않고 해당 문서에 병합한다.

**폴더** : `guide/`(작업 규칙 · 이 개요) · `spec/`(명세 · 구조) · `ops/`(작업 형식 · 태스크 · 피드백 · 변경 이력) 셋만 둔다(#744, docs-tidy 형식).
문서마다 머리말(id · title · category · summary · keywords · related_files · last_updated)을 달고, 루트 [INDEX.md](../../INDEX.md) 는 머리말에서 생성한다.
쓸 것이 생기면 새 폴더를 만들지 말고 이 셋 중 맞는 곳에 넣는다.

**두지 않는 것** : 정보구조도 · 플로우차트 · 와이어프레임 · 시나리오 케이스 · 역할 매트릭스 ·
기술 스택 결정서. 1인 개발에서는 구현과 위 문서가 정본이라 별도 문서가 곧 낡은 사본이 된다.
각 문서의 판단 근거는 남겼다 — 호스트 선정 경위는 [CHANGELOG](../ops/changelog.md) #243, 역할 설계는 `docs/spec/backend.md` 「인증」,
리스크는 `docs/spec/overview.md` 「알려진 제약」이다.

## AI 사용 가이드

이 프로젝트에서 AI와 협업할 때:
1. 먼저 루트 `INDEX.md` 에서 summary · keywords 로 맞는 문서를 고르고, 전체 그림은 이 문서로 파악
2. `docs/guide/conventions.md`를 참고하여 코드 스타일 준수
3. 코드를 바꾸는 요청은 GitHub 이슈부터 등록한다 — 형식은 `docs/ops/work-format.md`
4. `docs/**/*.md` 를 고치면 같은 작업에서 루트 INDEX 를 다시 만든다

문서에 없는 파일 경로를 적으면 CI의 `scripts/check-doc-refs.sh`가 실패한다. 푸시 전에 `bash scripts/check-all.sh docs` 로 미리 확인할 수 있다.

아래 행동 지침이 위 1~4번보다 우선한다.
- **가정 금지** — 해석이 갈리거나 불확실하면 고르지 말고 묻는다
- **단순함 우선** — 요청 밖의 기능 · 추상화 · 설정을 넣지 않는다
- **외과적 변경** — 요청과 무관한 줄은 건드리지 않고, 내 변경이 남긴 찌꺼기만 치운다
- **목표 기반 실행** — 검증할 수 있는 완료 기준을 먼저 정하고, 통과할 때까지 돈다

# INDEX

> AI는 질문을 받으면 이 파일부터 읽고, 아래에서 맞는 문서만 연다.

```yaml
docs:
- path: docs/guide/conventions.md
  title: 코드 컨벤션·테스트·CI 게이트·커밋 규칙
  summary: 실제 코드에서 관찰한 백엔드(Java·Spring Boot)·프론트(React·TypeScript) 스타일 규칙, 테스트·CI 게이트와 장애 대응, 커밋 메시지 규칙
  keywords:
  - 컨벤션
  - conventions
  - 코드 스타일
  - 네이밍
  - 테스트
  - CI 게이트
  - CI 장애
  - 케이스 수 하한
  - 커밋 메시지
  - shellcheck
- path: docs/guide/project-overview.md
  title: 프로젝트 개요·스택·문서 지도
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
- path: docs/ops/changelog-archive.md
  title: 변경 이력 아카이브(2026-10 이전)
  summary: changelog.md 에서 옮긴 2026-10-28 이전 변경 이력 원문 — 배포 구획 · 이슈 매핑 · 결정 경위 · 실측을 날짜 내림차순으로 보존
  keywords:
  - 변경 이력
  - changelog
  - 아카이브
  - 결정 경위
- path: docs/ops/changelog.md
  title: 변경 이력(Changelog)·배포 구획
  summary: 배포 날짜별 구획으로 묶은 Added·Fixed·Docs·Performance 변경과 배포 커밋·롤백 태그·케이스 수 하한 변화를 기록
  keywords:
  - 변경 이력
  - changelog
  - CHANGELOG
  - 배포
  - Unreleased
  - 릴리스
  - 롤백
  - 케이스 하한
- path: docs/ops/tasks/backlog.md
  title: 백로그·미결 항목
  summary: 코드베이스에서 확인했지만 아직 착수하지 않은 미결 항목과 문의가 예상되는 미구현 항목 기록
  keywords:
  - 백로그
  - backlog
  - 미결
  - 미구현
  - TODO
- path: docs/ops/tasks/current-sprint.md
  title: 현재 스프린트·지켜보는 것·다음 후보
  summary: 아직 끝나지 않은 것만 두는 목록 — 드물게 관측되는 현상과 다음 작업 후보, 진행 중 작업은 GitHub 이슈
  keywords:
  - 현재 작업
  - current sprint
  - 스프린트
  - 다음 후보
  - 관측
- path: docs/ops/work-format.md
  title: 작업 형식 표준 - 이슈·PR·보드·전후 증거·릴리스
  summary: 이슈→워크트리→PR→머지→릴리스 흐름과 GitHub Project 보드 필드, 커밋·PR·릴리스 형식, 작업 분할 규칙
  keywords:
  - 작업 형식
  - 이슈
  - PR
  - GitHub Project
  - 보드
  - 검수상태
  - 강조포인트
  - 전후 증거
  - 워크트리
  - 릴리스
  - CHANGELOG
- path: docs/spec/api.md
  title: API 명세서·엔드포인트·에러 코드
  summary: API- ID 별 엔드포인트 목록과 요청·응답 상세, 래핑 없는 DTO·/api 접두·404 은닉·슬라이딩 재발급 공통 규칙, 응답 헤더
  keywords:
  - API
  - API 명세
  - 엔드포인트
  - endpoint
  - 에러 코드
  - API-
  - SSE
  - 응답 헤더
  - 인증
- path: docs/spec/backend.md
  title: 백엔드 아키텍처·인증·SSE·배포
  summary: Spring Boot·MyBatis·PostgreSQL 단일 인스턴스 백엔드의 레이어, 인증, 채팅 SSE 계약, 유량 제어, DB 스키마, 파일, 실행 모드, 배포, 테스트
  keywords:
  - 백엔드
  - backend
  - Spring Boot
  - MyBatis
  - Flyway
  - 인증
  - JWT
  - SSE
  - 유량 제어
  - rate limit
  - 실행 모드
  - APP_MODE
  - 배포
  - Docker
- path: docs/spec/design-system.md
  title: 디자인 시스템·색 토큰·타이포·모션
  summary: 회사 CI 로고에서 파생한 색 토큰, 타이포, 형태·그림자, 모션, 컴포넌트·모바일 규칙과 파비콘·로고 자산 제작법
  keywords:
  - 디자인 시스템
  - design system
  - 색 토큰
  - 다크모드
  - 타이포
  - 모션
  - 애니메이션
  - 파비콘
  - 로고
  - 모바일
- path: docs/spec/erd.md
  title: ERD 설계서·테이블·인덱스
  summary: PostgreSQL uuid PK·timestamptz 기반 테이블 정의, 인덱스, 관계, 설계 원칙(선택적 소프트 삭제)과 사용량 조회 SQL
  keywords:
  - ERD
  - DB
  - 데이터베이스
  - 테이블
  - 스키마
  - PostgreSQL
  - 인덱스
  - 소프트 삭제
  - 사용량 SQL
- path: docs/spec/features.md
  title: 기능명세서·FEAT 처리 흐름·예외
  summary: FEAT- ID 별 기능 목록과 처리 흐름·예외 처리, 관련 REQ- 추적, 범위 밖 기능
  keywords:
  - 기능명세
  - features
  - FEAT-
  - 처리 흐름
  - 예외 처리
  - 채팅
  - RAG
  - 관리자
  - 첨부
  - 범위 밖
- path: docs/spec/frontend.md
  title: 프론트엔드 아키텍처·스트리밍 UI·Vercel 배포
  summary: React 19·Vite·Tailwind SPA 의 폴더 구조, 라우팅, 상태관리, API 통신, 스트리밍 UI·첨부 UI 계약, 스타일, 오류 경계, 테스트, Vercel 배포
  keywords:
  - 프론트엔드
  - frontend
  - React
  - Vite
  - Tailwind
  - 라우팅
  - 상태관리
  - 스트리밍
  - 첨부
  - Vercel
  - 테스트
- path: docs/spec/live-integration.md
  title: OpenAI 실 연동 투입 절차·진단표
  summary: API 키·공용 Vector Store·모델을 꽂거나 바꿀 때 밟는 mock→live 전환 절차, 실 응답과 대조할 가정, 비용 발생 지점, 문서 투입 경로, 되돌리기
  keywords:
  - OpenAI
  - 실 연동
  - live
  - mock
  - Vector Store
  - API 키
  - 비용
  - 문서 투입
  - 클레임
  - 되돌리기
- path: docs/spec/overview.md
  title: 아키텍처 개요·시스템 구조도·알려진 제약
  summary: 프론트·백엔드를 가로지르는 시스템 구조도, 주요 모듈, API 엔드포인트 맵, 채팅 한 턴 데이터 흐름, 외부 연동, 운영 파라미터, 알려진 제약
  keywords:
  - 아키텍처
  - architecture
  - 구조도
  - 데이터 흐름
  - 운영 파라미터
  - 알려진 제약
  - 단일 인스턴스
  - 외부 연동
- path: docs/spec/requirements.md
  title: 요구사항정의서·REQ 기능·비기능 요구사항
  summary: REQ- ID 정본 — 프로젝트 개요, 이해관계자, AUTH·CHAT·RAG·ADMIN·OPS 기능 요구사항, 비기능 요구사항, 제약 조건
  keywords:
  - 요구사항
  - requirements
  - REQ-
  - 비기능
  - 제약 조건
  - 이해관계자
```

## 작업 요약

#105 를 닫으면서 사실과 달라진 `docs/ops/tasks/current-sprint.md` 의 안내 한 줄(「#105 는 영구 기록이라 열린 이슈 수를 셀 때 묶지 않는다」)을 지웠습니다.

## 증거를 화면 캡처로 남기지 않은 이유

Markdown 한 줄 삭제라 화면 변화가 없어, 같은 검사를 변경 전후로 돌린 결과를 남겼습니다.

| 검사 | 전 | 후 |
| --- | --- | --- |
| `current-sprint.md` 의 #105 언급 | 1 | **0** |
| `check-all.sh docs` (셸 구문 · 정적 분석 · 충돌 표시 · 문서 참조 · 섹션 이름) | 전부 통과 | 전부 통과 |
| `docs_index.py check` | docs 16 = INDEX 16 | docs 16 = INDEX 16 |

원본: [before/doc-checks.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/756/evidence/before/doc-checks.txt) · [after/doc-checks.txt](https://github.com/changs0124/rag-chatbot/blob/main/.issue/756/evidence/after/doc-checks.txt)

## 남은 이슈

- 없음. 코드 주석 · changelog 의 #105 링크는 판정 근거라 그대로 둡니다(닫힌 이슈도 읽을 수 있음)

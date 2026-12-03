## #734 리포트 — #429 증거 기록의 원자료 위치 수정

### 바꾼 것
- `.issue/429/evidence/comment.md:33` 의 원자료 위치 문구 한 줄만 고침
  - 전 : `원자료 iCloud QA `results/2026-10-23-burn/``
  - 후 : `원자료 QA 자료 폴더(공개 저장소 밖 로컬) `QA/results/2026-10-23-burn/``
- 측정 내용 · 숫자 · 다른 줄은 그대로(diff 1줄 추가 · 1줄 삭제)

### 증거 (문서만 바뀌어 화면 캡처는 생략)
- 변경 전 `git grep -i icloud` : 1건 → `.issue/734/evidence/before-grep.txt`
- 변경 후 `git grep -i icloud` : 0건 → `.issue/734/evidence/after-grep.txt`
- 새 위치 실재 확인 : 로컬 QA 자료 폴더에 `QA/results/2026-10-23-burn/`(burn.jsonl · burn.log · burn.py) 있음
- diff 원문 → `.issue/734/evidence/diff.txt`

### 완료 기준
- [x] `git grep -i icloud` 결과 0건
- [x] 바뀐 줄은 위치 문구 하나뿐

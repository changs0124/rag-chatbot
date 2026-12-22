## 작업 요약

테스트 도구 `jsdom` 을 25.0.1 → 29.1.1 로 올려 `parse5` 를 7.3.0 → 8.1.1 로 바꿨다. 바뀐 패키지는 `jsdom` 과 그 하위 의존성뿐이다. 화면이 없는 작업이라 캡처 대신 검사 결과를 남긴다.

| 확인 | 전 | 후 |
| --- | --- | --- |
| `check-npm-audit.mjs` | high 1건으로 실패(exit 1) | **통과(exit 0)** |
| `npm test` | - | 426/426 통과 |
| lint · build | - | 통과 |

`jsdom` 31.3.0 도 시험했지만 `ImageLightbox.test.tsx` 가 `No active pointer with the given id` 로 실패해(2건) 쓰지 않았다.

# X University — Sample Episode 1


## 🔒 [개인화 구간] 내 연구와의 연결

이 구간은 프로필을 채우면 열립니다.

## Module 4. 모델 지도

| 모델 | 특징 | 볼 지점 |
|---|---|---|
| Jev | System One 개념을 연 모델, 비공개 | 인터페이스와 가격·지연 주장 |
| Mammoth-1 / Elephant-1 | Qwen3.5 기반 27B/9B, block-bidirectional attention | 데이터 루프와 calibration |
| Bison-1 / Groundhog-1 | Gemma-4 기반, 멀티모달 입력 | soft label 비중과 Brier score |
| Bespoke Nimble | Qwen3.5-9B, 하루 만에 학습한 오픈 레시피 | 직접 만들어보기 좋은 출발점 |
| Kev | 0.8B–27B 패밀리, Apache 2.0, 데이터·코드 공개 | state KV cache 재사용 |

## Module 5. 언제 쓰고, 언제 쓰지 않나

**쓰기 좋은 곳:** 라우팅, 도구 선택, 정책·안전 검사, 분류, rubric 기반 평가, 확률 임계값으로 자동화와 escalate를 나누는 모든 중간 단계.

**조심할 곳:**

- 선택지 순서와 표현 방식에 민감할 수 있다. 학습 때 순서 shuffle과 형식 augmentation이 필수인 이유다.
- Confidence가 calibrated하다는 주장은 도메인마다 다시 검증해야 한다.
- 모르면 모른다고 답하는 abstention을 따로 가르치지 않으면, 그럴듯하게 틀린다.
- 자유로운 추론이나 생성이 필요한 단계는 여전히 LLM의 몫이다.


## 퀴즈

1. Decision model이 LLM보다 싸고 빠른 근본 이유는?
2. Brier loss를 cross-entropy에 더하는 이유는?
3. Mammoth 데이터 루프에서 ablation을 작은 모델로 먼저 돌리는 이유는?

<details>
<summary>정답 보기</summary>

1. 텍스트를 자기회귀적으로 생성하지 않고, 선택지 토큰들의 logit만으로 한 스텝에 확률 분포를 만들기 때문이다.
2. 정답 여부뿐 아니라 확률값 자체의 정확도, 즉 calibration을 학습시키기 위해서다.
3. 새 데이터 레시피가 실제로 도움이 되는지 싸게 검증한 뒤 큰 모델 학습 믹스에 반영하기 위해서다.

</details>

## 실습: X University에 적용해보기

X University의 글 선별 자체가 decision model 문제다. 글 하나를 state로 두고 질문을 설계해보자.

- Choice: 이 글의 트렌드 태그는? (Agents / Video Generation / World Models / Physical AI / Mindset)
- Noul: 실무자가 이번 주에 알아야 할 내용인가?
- Score: 새로움은 몇 점인가? (1–5)
- Noul: 홍보성 글인가?

각 질문에 임계값을 정하면, 자동 채택 · 사람 검토 · 버림으로 나눌 수 있다. 이 schema가 곧 X University 큐레이션 레이어의 첫 설계도가 된다.

## 토론 질문

피드백으로 데이터 믹스를 갱신하는 루프에서, 새로 생성해 채우는 것과 기존 데이터를 골라 남기는 것 중 어느 쪽이 더 위험한가? 그 이유는?

## 다음 에피소드 후보

- Synthetic data pipeline: 교사 모델과 판정 패널로 라벨 품질을 지키는 법
- Calibration: confidence를 믿을 수 있게 만드는 법
- World model data selection: 에피소드 피드백은 어디까지 일반화되는가

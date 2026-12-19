# X University — Sample Episode 1

## Decision Models: LLM에게 모든 판단을 텍스트로 시키지 않는 법

- **트렌드 태그:** Agents · Model Architecture · Data Curation
- **날짜:** 2026-12-15
- **학습 시간:** 약 15분
- **레벨:** 실무자 · 대학원생
- **이번 주 한 줄:** 에이전트 워크플로의 중간 판단은 자유 텍스트 생성이 아니라, 구조화된 확률 출력으로 바꾸는 흐름이 커지고 있다.

## 왜 지금 배워야 하나

에이전트가 길어질수록 라우팅, 도구 선택, 정책 검사, 분류처럼 답의 형식이 정해진 판단이 반복된다. 이걸 전부 LLM 텍스트 생성으로 처리하면 느리고 비싸고, 출력 파싱과 확신도 측정이 불안정하다. Decision model은 이 중간 판단을 한 번의 forward pass로, 선택지별 확률과 함께 내놓는다.

## 학습 목표

1. Decision model과 LLM의 역할 분담을 설명할 수 있다.
2. Choice · Noul · Score 세 가지 질문 형식을 구분할 수 있다.
3. 성능의 핵심이 아키텍처보다 데이터 큐레이션 루프에 있다는 점을 이해한다.
4. 내 제품·연구에 decision schema를 설계해볼 수 있다.

## 출처 카드

- **원문:** Cameron R. Wolfe, "Decision Models: Jev, Kev, Mammoth, Nimble, and More", Deep (Learning) Focus, 2026-12-14
- **링크:** https://cameronrwolfe.substack.com/p/decision-models
- **왜 골랐나:** 단일 모델 소개가 아니라 Jev에서 오픈 웨이트 구현들까지 설계 선택지를 비교한 글이고, 데이터 큐레이션 루프가 구체적으로 드러난다.

---

## Module 1. 문제: 텍스트 생성으로 판단을 흉내 내는 비용

LLM은 사람에게 읽힐 텍스트를 만들도록 설계됐다. 그런데 코드가 소비할 판단이 필요하면, 텍스트를 생성한 뒤 다시 파싱해야 한다. 형식이 깨질 수 있고, 모델이 얼마나 확신하는지도 알기 어렵다.

Decision model의 제안은 단순하다. 판단은 판단답게 출력하자.

- 출력 구조가 보장된다.
- 선택지별 확률 분포와 confidence가 함께 나온다.
- 확률이 낮으면 사람이나 더 큰 LLM으로 escalate할 수 있다.
- 생성이 없으니 빠르고 싸다. Jev 기준 응답 시간 70–500ms 수준이 보고됐다.

**핵심 구분:** LLM은 추론과 생성, decision model은 정해진 선택지 사이의 빠르고 calibrated한 선택.

## Module 2. 인터페이스: State + Questions

입력은 두 부분이다.

- **State:** 판단 대상인 공유 맥락. 텍스트, JSON, 문서 등.
- **Questions:** 그 state에 대해 답할 질문들. 각 질문은 독립적으로, 병렬로 답한다.

질문 형식은 세 가지다.

| 형식 | 질문 | 출력 |
|---|---|---|
| Choice | 어느 팀으로 라우팅할까? | 선택지별 확률 분포 + confidence |
| Noul | 정책 위반인가? | True일 확률 |
| Score | 품질은 몇 점인가? | 순서형 레벨별 확률 + 가중 평균 점수 |

질문을 추가해도 응답 시간이 거의 늘지 않으므로, 필요할지도 모르는 질문을 한 번에 다 던지고 버리는 사용법이 권장된다.

## Module 3. 어떻게 만드나: 헤드 재사용과 데이터 루프

### 아키텍처는 의외로 단순하다

Mammoth-1(27B)·Elephant-1(9B)은 Qwen3.5 기반이다. 새 분류 헤드를 붙이는 대신, 각 선택지에 단일 토큰 코드(A, B, C…)를 부여하고 기존 language modeling head의 logit 중 그 토큰들만 모아 softmax를 취한다. 자기회귀 디코딩 없이 한 스텝에 확률 분포가 나온다.

주의 패턴도 손본다. Prefix(state)는 서로만 보고, suffix(질문·선택지)는 prefix와 서로를 본다. 덕분에 state를 한 번만 인코딩해 여러 질문에 재사용할 수 있고, 선택지끼리 비교하며 인코딩된다.

학습 목표는 cross-entropy에 Brier score를 더한 형태다. 정답을 맞히는 것뿐 아니라, 확률이 실제 정답 빈도와 맞도록 calibration을 강제한다.

### 성능의 핵심은 데이터 큐레이션 루프다

최종 데이터 믹스는 약 621만 개 예시다. 구성은 공개 데이터의 decision 형식 변환, 핵심 판단 스킬 합성 데이터, 안전·기권(abstention) 데이터, 다른 모델 출력을 평가하는 judging 데이터다.

루프가 중요하다.

1. 현재 모델을 평가해 약한 영역을 찾는다.
2. 그 영역을 채울 합성 데이터를 에이전트가 생성한다.
3. 교사 모델 풀과 판정 모델 패널로 라벨을 검증하고, 모호한 예시는 버린다.
4. 독립 에이전트가 지름길(shortcut)이 있는 질문을 감사한다.
5. 작은 모델로 ablation을 돌려 다음 믹스에 넣을지 결정한다.
6. 반복한다.

즉, **평가 피드백이 다음 데이터 믹스를 결정한다.**

### [개인화 구간] 내 연구와의 연결

이 지점이 Continual World Models 포스터와 같은 계열이다. 에피소드 단위 피드백으로 어떤 데이터를 남길지 고르는 질문과, 약한 평가 영역을 찾아 합성 데이터로 채우는 루프는 둘 다 "피드백으로 데이터 믹스를 갱신한다"는 구조다.

차이도 있다. Mammoth 쪽은 부족한 데이터를 새로 생성해 채우고, 포스터 쪽은 계속 업데이트되는 모델에서 기존 에피소드 중 무엇을 유지할지를 고른다. 생성으로 채우기와 선택으로 남기기는 같은 문제의 양면이다.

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

## TwelveLabs 공고와 연결해 보기

TwelveLabs의 Decision Models는 비디오를 질문·rubric 기준으로 평가하는 쪽이다. 이 글의 decision model은 구조화된 선택을 확률로 내놓는 System One 계열이다. 이름은 같지만 입력과 목적이 다르다.

다만 겹치는 지점이 있다. Rubric 기반 judging은 Mammoth 데이터 믹스의 한 축이기도 하다. 면접이나 지원에서 이 구분을 정확히 말할 수 있으면 강점이 된다.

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

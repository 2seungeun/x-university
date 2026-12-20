# X University — 에피소드 목록

의미 있는 X·LinkedIn 글을 트렌드에 맞게 실시간으로 학습할 수 있는 커리큘럼으로 제공하는 프로젝트의 샘플 에피소드 목록이다.

## 확정 에피소드

1. **Decision Models** (2026-12-15)
   - 파일: `x-university-episode-1-decision-models.md`
   - 출발점: Deep (Learning) Focus, "Decision Models: Jev, Kev, Mammoth, Nimble, and More"
   - 핵심 연결: Mammoth의 합성 데이터 피드백 루프와 포스터의 데이터 선택 질문

2. **'JEPA를 풀었다'는 주장: 로봇 제어가 왜 가장 가혹한 증거인가** (2026-12-15)
   - 파일: `x-university-episode-2-jepa-robot-control.md`
   - 출발점: Junhan Sun의 JEPA 공개 주장과 유출 데모 전언
   - 상태: 검증 대기. 공식 코드·논문·가중치가 나오면 체크리스트를 채운다.

3. **'JEPA는 사실 SVD였다': collapse는 실패가 아니라 수렴인가** (2026-12-17)
   - 파일: `x-university-episode-3-jepa-svd.md`
   - 출발점: Bo Dai의 스펙트럴 해석 (Dai, Li, Schuurmans, arXiv:2601.20154)
   - 핵심 연결: 데이터 선택은 연산자 선택이다
   - 소스 목록: `bo-dai-jepa-spectral-sources.md`

4. **"LLM이 비디오 디퓨전을 대체할까": 코드는 구조를, 디퓨전은 priors를** (2026-12-18)
   - 파일: `x-university-episode-4-llm-vs-video-diffusion.md`
   - 출발점: NoaX 게시물 → NVIDIA Labs, *Can LLMs Replace Video Diffusion Models?*
   - 핵심 연결: 데이터 선택은 priors 선택이다

5. **"3DGS에 물리를 얹으면 왜 안 되는가": 범주 오류가 아니라 영공간이다** (2026-12-19)
   - 파일: `x-university-episode-5-3dgs-physics.md`
   - 출발점: Lucid의 3DGS/4DGS 비판 → 수학적 판정 (명제 1–4)
   - 핵심 연결: 데이터 선택은 영공간의 고정이다
   - 판정 문서: `3dgs-physics-proof.md`

6. **붕괴의 계보: JEPA는 왜 자꾸 무너지는가** (2026-12-20)
   - 파일: `x-university-episode-6-collapse-history.md`
   - 출발점: SADL·INTACT를 기반으로 한 붕괴 방지 시도 네 세대 (대조 학습 → 비대칭 트릭 → 명시적 정규화 → 인코더 직접 감시)
   - 핵심 연결: 붕괴 방지는 표현 공간에서 어떤 차원을 살릴지 강제하는 선택이다
   - 검증 문서: `sadl-math-verification.md` (진단은 맞고 처방은 imperfect하다는 판정)

7. **에이전트에게 맡길수록 판단은 어디에 남는가** (2026-12-20)
   - 파일: `x-university-episode-7-agent-judgment.md`
   - 출발점: Addy Osmani 글(2026-11-03)의 위임 → 연기 → 항복 세 단계
   - 핵심 연결: 큐레이션 자체가 판단 유지 장치다

8. **LLM 포스트트레이닝 지도: SFT에서 RL까지** (2026-12-20)
   - 파일: `x-university-episode-8-post-training.md`
   - 출발점: Shani Singh 가이드(2026-12-15)
   - 핵심 연결: 포스트트레이닝은 어떤 에피소드를 보상할지의 선택이다

9. **데이터 큐레이션을 에이전트에게 맡기면** (2026-12-20)
   - 파일: `x-university-episode-9-agentic-data-curation.md`
   - 출발점: Zhu et al., Agentic Data Curation, arXiv:2612.06252 (2026-12-03)
   - 핵심 연결: 선택자 자체를 에이전트로 만드는 이야기다

## 후보 · 시드

- **Whispers** — 실시간 입력 선택은 같은 선택 문제인가 (시드 저장됨, 결정 대기)
- **Part II: RL은 어떤 표현을 필요로 하는가** — 전이 연산자 P(s'|s,a)의 분해
- **MINC** — power iteration 관점의 비조조 상호정보 학습

## 큐 후보 (2026-12-20, LinkedIn/Reddit 탐색)

- Miguel Fierro LinkedIn 포스트 (2026-12-15): JEPA 주장 요약. 댓글에 "0%는 분모가 필요하다, n=10과 n=100은 다른 주장"이라는 통계 지적. 사실: 포스트 존재. 주장: 요약 내용. 각도: 숫자 검증 에피소드 소재.
- Yang Shanhe LinkedIn 아티클: 월드모델·붕괴·SADL 설명. 각도: 초보자 설명 비교.
- Raphaël Mansuy LinkedIn: Counterfactual World Models, Residual Reuse 한 줄 수학 주장. 미검증. 각도: 수학적 검증 규칙 적용 사례.
- Reddit에서는 관련 스레드 미발견 (검색 기준). 웹 검증 글 다수 존재.

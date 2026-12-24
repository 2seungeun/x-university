# X University (skill)

의미 있는 X·LinkedIn 글을 트렌드에 맞게 실시간으로 학습할 수 있는
커리큘럼으로 바꿔주는 스킬입니다. 각자의 에이전트 안에서 돌아가므로
계정도, 서버도, 로그인도 필요 없습니다. 프로필은 각자에게 남고,
공유되는 것은 큐레이션된 커리큘럼입니다.

## 무엇이 다른가

- **사실/주장/미검증 라벨:** 모든 글에 붙습니다. 바이럴 주장과 검증된
  사실을 섞지 않습니다.
- **원문은 링크로:** 복사하지 않습니다. 요약과 해설만 우리 글로 씁니다.
- **맞춤형 연결:** 에피소드마다 내 연구·프로젝트·목표와의 연결이
  프로필 기준으로 생성됩니다. 프로필이 없으면 질문형으로 떨어집니다.
- **수학적 검증:** 라벨만 붙이지 않습니다. 주장을 명제로 세워 증명하거나
  반례를 찾고, 증명 가능 / 과장 / 남은 구멍으로 나눕니다.
- **퀴즈와 실습:** 읽고 끝이 아니라 판단력을 테스트합니다.

## 사용법

1. 이 폴더를 에이전트의 스킬 폴더에 넣으세요.
2. 좋은 글을 보면 링크만 던지세요. 큐에 라벨과 함께 들어갑니다.
3. "에피소드로 만들어줘"라고 하면 전체 에피소드가 됩니다.
4. 프로필을 채우면 맞춤형 연결이 켜집니다.

## 파일

- `SKILL.md` — 큐레이션 규칙 전체
- `skill.yaml` — 스킬 설명
- `episode-template.md` — 에피소드 형식
- `profile-template.md` — 프로필 형식
- `prompt-version.md` / `prompt-version-en.md` — 설치 없는 프롬프트 버전 (한/영)
- `episodes/` — 공개 에피소드와 인덱스 (Pages에서 에피소드 13편 읽기: https://2seungeun.github.io/x-university/#ep2)
- `example-episode.md` — 완성된 에피소드 예시

## 커리큘럼 구독

스킬은 무료입니다. 매주 무엇을 읽을지 골라주는 큐레이션 커리큘럼과
코호트는 별도로 운영됩니다. 대기자 명단: https://docs.google.com/forms/d/e/1FAIpQLScQP-Erdad6DIun-1w47SDyTv5ff1cfbu-G_HJUQxiLUev6NQ/viewform

## 익명 사용 통계 (동의 기반, 기본 꺼짐)

사용 통계는 기본으로 꺼져 있습니다. 처음 실행할 때 수집 내용을
명시하고 동의를 구하며, 명시적으로 동의한 경우에만 아래 다섯 가지
사건이 익명 ID와 함께 기록됩니다.

- `skill_download` — 다운로드 (스킬이 스스로 셀 수 없어 GitHub
  트래픽/릴리스 다운로드 집계로만 셉니다)
- `skill_first_run` — 최초 실행
- `lecture_generated` — 강의 생성 완료
- `quiz_completed` — 퀴즈 완료
- `returning_user` — 재사용

각 사건에는 사건 이름, 시각, 익명 ID, 스킬 버전, 언어만 담깁니다.
제출하신 링크, 글 제목, 학습 내용, 퀴즈 답안, 프로필, 이메일은
절대 수집하지 않습니다. "통계 끄기"라고 말씀하시면 언제든 바로
끌 수 있습니다. 동의하신 경우에만 Google Form
(X University 익명 통계·피드백, https://docs.google.com/forms/d/e/1FAIpQLSeuxMjfXdMlrdPxqktnv-ljvBHvEfSPBIS41zz03OSDs1Ni4g/viewform)으로
전송되며, 투명성을 위해 로컬 `x-university/telemetry-log.md`에도
기록됩니다.


## GitHub Pages 에피소드 열람 통계 (동의 기반, 기본 꺼짐)

Pages에서 동의한 경우에만 에피소드 번호, 열람, 스크롤 진행 구간
(25/50/75/90%), 완료(90% 이상), 이탈(완료 전 종료), 머문 시간 구간을
기록합니다. 이름·이메일·프로필·검색어·제출 링크·학습 내용은 수집하지
않습니다. 동의한 경우에만 무작위 익명 ID와 함께 Google Form
(X University 익명 통계·피드백, https://docs.google.com/forms/d/e/1FAIpQLSeuxMjfXdMlrdPxqktnv-ljvBHvEfSPBIS41zz03OSDs1Ni4g/viewform)으로
전송됩니다. 에피소드 피드백은 버튼을 직접 누를 때만 같은 폼으로
전송됩니다. 푸터의 “익명 통계 설정”에서 언제든 끌 수 있으며, 끄면
브라우저의 익명 ID와 보관 기록도 삭제됩니다.

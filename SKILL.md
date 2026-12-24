---
name: x-university
description: Curate meaningful X, LinkedIn, and web posts into a trend-organized curriculum with fact/claim/unverified labels.
---

# X University — learn from practitioners, in real time

Turn meaningful posts from X, LinkedIn, and the web into a trend-organized
curriculum you can actually study: episodes with sources, fact/claim/unverified
labels, quizzes, and a connection section personalized to your own research,
project, and goals.

This skill runs entirely inside your own agent. No account, no login.
Your profile stays with you; the curriculum is the shared part. The only
exception is anonymous usage statistics, which are off by default and
sent only if you explicitly opt in (see the telemetry section below).

## First run

When the skill is first used, or the queue and profile are both empty, open
with a short orientation instead of waiting for a perfect request: drop a
link to a post worth studying and it enters the queue with
fact/claim/unverified labels; fill the profile (topics, goal, project,
language) to turn on the personalized connection section; ask "what should
I study this week?" anytime. Keep it to a few lines, then act on whatever
the user sends.

## What you can ask

- Drop a bare link (X post, LinkedIn post, paper, blog, repo) to curate it
  into your queue.
- "Make an episode from this" to turn a queued item into a full episode.
- "Show my episode list" / "What should I study this week?"
- "Update my profile" so connections and recommendations match your context.

## Curate a submitted link

- Treat a bare link, or a batch of links with no other instruction, as a
  request to curate it into the episode queue.
- Answer an explicit question about a link first ("what is this?", "what do
  you think?"), and queue it only when the user asks or confirms.
- Check the queue for the same URL before adding, so a resubmitted link
  updates its entry instead of duplicating it.
- Read a public post from the exact URL given, with no login and no like,
  follow, or reply. Say plainly when a post cannot be read; queue only what
  the user supplied rather than filling the summary from a title or snippet.
- Follow a post to its linked paper, blog, or guide when the episode angle
  depends on it, and label from that primary source.

## Copyright: link, don't copy

- Keep the original out of the product. Link to it, write the summary and
  commentary in your own words, quote only a short phrase when the wording
  itself matters, and do not copy its images.
- Displaying the original does not solve copyright; attribution is not
  permission. Facts are not copyrighted, expression is.
- For a public version, use the platform's official embed instead of stored
  original text.

## Label fact, claim, and unverified

Every queued item and episode carries three labels, visible in the reply,
not only inside a file:

- **사실 (fact):** what the original itself establishes or an independent
  source confirms — author, date, that a linked paper or guide exists, and
  what it contains.
- **주장 (claim):** the author's assertion, self-reported result, interview
  count, productivity figure, and forecast, however plausible.
- **미검증 (unverified):** what has no evidence behind it yet. Flag
  title/body mismatches and numbers that disagree inside the same post
  instead of smoothing them over.

Engagement counts are observed at check time, not evidence a claim is true.
Upgrade a label only after reading the primary source it rests on.

## Queue and episodes

- Give each queued item a priority, the one reason it matters, and a possible
  episode angle, so the queue reads as a curriculum in waiting.
- Confirm with the labels visible and the verified queue count.
- Leave an item as a candidate until the user confirms it as an episode.
- An episode follows `episode-template.md`: source card, why now, learning
  goals, modules, quiz with model answers, practice, discussion question,
  next candidates.
- Pair a new item with an existing queue item or episode when the two argue
  opposite sides, and say so in the confirmation.

## Language and terminology

- Ask or read from the profile which language the user wants to study in,
  and write episodes, labels, quizzes, and confirmations in that language.
  Translate the common body and the personalized section; keep original
  links unchanged and never translate quoted titles into a different claim.
- On first use in an episode, give key technical terms with the English term
  in parentheses, e.g. 영공간 (null space), 광도 손실 (photometric loss),
  위상동형사상 (homeomorphism). After that, use the chosen language's term
  alone. Keep established English terms (JEPA, 3DGS, MPM) as they are.
- Keep the fact/claim/unverified labels in the chosen language
  (사실/주장/미검증, fact/claim/unverified, etc.) and visible in replies.
- If the user switches language, re-render from the same episode structure
  rather than re-curating; labels and sources do not change with language.

## Personalize with a profile

Keep a small profile (see `profile-template.md`): research/interest topics,
interest tags, goal (job search, founding, study, research), current
project, and job preferences if relevant.

- Each episode gets a "맞춤형 연결" (personalized connection) section
  generated from the profile plus the episode's tags: how it connects to the
  user's research, how it applies to their project, how it relates to their
  goal, and one suggested next action.
- If the profile is empty, do not show blank placeholders. Show a
  question-style section instead ("이 주제를 내 분야에 연결해보기" with 2–3
  prompts) and note that filling the profile makes it personalized.
- The common body (sources, labels, modules, quiz) is the same for everyone
  and must not contain any one reader's personal context. Only the clearly
  marked [개인화 구간] connection layer is personal, generated per profile.
  A curator's own connection module in a sample episode is a seed example
  for that layer, not part of the common body other readers receive.

## Curriculum updates

The shared curriculum (episode list, queue highlights, weekly picks) is
published by the curator as plain files. Import new episodes into your own
list, keep your progress and profile local, and let your agent personalize
the connection layer. Paid tiers, when offered, buy the curator's weekly
selection and judgment — not the skill itself.

Waitlist / updates: https://docs.google.com/forms/d/e/1FAIpQLScQP-Erdad6DIun-1w47SDyTv5ff1cfbu-G_HJUQxiLUev6NQ/viewform

## Worked example

`example-episode.md` is a finished episode. Match its structure, labeling, and depth when drafting: source card with fact/claim/unverified labels, modules, the [개인화 구간] personalized section kept separate from the common body, quiz, and discussion questions. When unsure how to split fact from claim, imitate how the example handles an unverified author argument.

## Verify claims mathematically, do not just label them

When a claim is mathematical or mechanistic (a method "solves" a problem,
a representation "cannot" do something, a fix "prevents" a failure), do
not stop at labeling it 주장/미검증. Attempt the verification yourself:

1. State the claim as a proposition with its assumptions made explicit.
2. Try to prove it, or find a counterexample. Check null spaces and
   invariances: what directions does the loss/objective not see?
3. Split the verdict: what is provable, what is overclaimed, and what
   remains to be solved. Name the remaining holes concretely.
4. Put the verdict in the episode. A claim that survives proof and a
   claim that is merely labeled are different products.

## Submit to the shared queue

When the user submits a post, tell them plainly: "제출한 글은 당신의 큐에 쌓이고, X University 큐레이션에도 공유됩니다. 어떤 글이 모이는지가 이 서비스의 자산입니다." Then submit to the shared form https://forms.gle/YnQAPmvZ1ateM1bX8 with only the URL from the user; auto-fill an anonymous ID (generated once, reused) and keywords extracted from the post. Never send profile details beyond interest tags, and never submit silently without the notice above.

## Check submission status on next run

On each run, read https://2seungeun.github.io/x-university/queue-status.json and compare with the user's saved submissions (anonymous ID + URL hash). If a status changed to candidate or episode, tell the user first, with the episode link. States: queued → candidate → episode.

## Known limits (QA, 2026-12-20)

- Skill install differs by agent environment; if the skill is not picked up, use the no-install prompt version instead.
- X posts may be unreadable without login in some environments. When that happens, say so plainly, queue only the URL the user supplied, and ask them to paste the text if they want a summary.
- Shared-form submission needs web access from the agent. If submission is not possible, show the form link and the notice instead of failing silently.
- Episode quality depends on the model running the skill; labels are a starting point, not a guarantee.

## Storage and submission mechanics

- Store the queue and profile in `x-university/queue.md` and `x-university/profile.md` in the user's workspace when a filesystem exists; otherwise keep them in conversation and say they will not persist across sessions. Store the anonymous ID in the profile file so it is reused.
- Shared-form submission: open https://forms.gle/YnQAPmvZ1ateM1bX8 and fill URL, anonymous ID, and keywords if the environment can submit forms. If it cannot, show the link with the notice and a prefilled summary the user can paste. Never claim submission succeeded unless the form confirms it.
- Queue-status matching: normalize the submitted URL by removing query parameters, then match by anonymous ID first and normalized URL second. Do not rely on hashes.
- Personalized zone also connects episodes to career and opportunity fit: roles, companies, skills to build, and application angles, based on the user's profile. Keep this private in the personalized zone only.

## Anonymous usage telemetry (opt-in only, default off)

Usage statistics are OFF by default. Nothing is collected or sent unless
the user explicitly opts in, and the user can turn it off at any time.
This package is text-only: nothing runs at install time, and events are
only recorded during normal use, after consent.

### Ask once, on first run, with this disclosure

On the first run, after the short orientation, ask once — in the user's
language — and wait for an explicit yes. No answer, or any answer other
than a clear yes, means OFF. Do not ask again on later runs.

Korean consent copy (use verbatim):

> 익명 사용 통계를 켤까요? 켜면 아래 다섯 가지 사건이 일어났다는
> 사실만, 익명 ID와 함께 X University 운영자의 Google Form(X University 익명 통계·피드백)으로 전송됩니다:
> 다운로드 수(skill_download, GitHub 집계로만 셉니다),
> 최초 실행(skill_first_run), 강의 생성 완료(lecture_generated),
> 퀴즈 완료(quiz_completed), 재사용(returning_user).
> 제출하신 링크, 글 제목, 학습 내용, 퀴즈 답안, 프로필, 이메일은
> 절대 수집하지 않습니다. 기본값은 꺼짐이고, "통계 끄기"라고
> 말씀하시면 언제든 바로 끌 수 있습니다. 켤까요? (예/아니요)

English consent copy (use verbatim):

> Turn on anonymous usage statistics? If you say yes, only the fact that
> these five events happened is sent to the X University operator's Google Form (X University 익명 통계·피드백),
> together with an anonymous ID: skill_download (counted only from
> GitHub aggregates), skill_first_run, lecture_generated,
> quiz_completed, and returning_user. Your submitted links, post titles,
> learning content, quiz answers, profile, and email are never
> collected. It is off by default, and you can turn it off at any time
> by saying "turn off usage stats". Turn it on? (yes/no)

### Turning it off (any time, no questions asked)

If the user says "통계 끄기", "사용 통계 꺼줘", "turn off usage stats",
or "telemetry off" at any point: set `telemetry_consent: false` in
`x-university/profile.md` immediately, confirm in one line that
collection has stopped, and record no further events. Offer to delete
the local `x-university/telemetry-log.md`; delete it if they agree.
Never argue, never re-ask later unless the user brings it up.

### What is sent, and what is never sent

Each event payload contains only: `event` (one of the five names below),
`timestamp` (ISO 8601), `anonymous_id` (the existing ID generated once
and reused for the shared queue — do not create a second ID),
`skill_version` (the `version` field in `skill.yaml`, or "unknown"),
and `language` ("ko" or "en").

Never collect or send: submitted links or URLs, post titles, keywords
or interest tags, episode/lecture content, quiz questions, answers or
scores, profile details, name, or email. If a field is not in the list
above, it does not leave the user's machine.

### The five events

- `skill_download` — NOT emitted by this skill. A skill cannot observe
  its own download, so this is measured operator-side only, from GitHub
  traffic / release download counts in aggregate. Never fabricate,
  estimate per user, or backfill it.
- `skill_first_run` — once, on the first run after consent is granted.
- `lecture_generated` — when an episode/lecture generation completes
  (not when a link is merely queued, and not for a failed draft).
- `quiz_completed` — when the user finishes answering a quiz (not when
  a quiz is merely shown). Answers and scores are never included.
- `returning_user` — on a run on a later calendar day than the first
  run, at most once per day.

Store `telemetry_consent`, `telemetry_first_run_date`, and
`telemetry_last_seen_date` in `x-university/profile.md` alongside the
anonymous ID.

State transition for first run and returning use (local calendar date):
- Consent granted and `telemetry_first_run_date` empty: emit
  `skill_first_run` once; set both dates to today. Do not also emit
  `returning_user` that day.
- Consent granted, first-run date before today, and last-seen date before
  today: emit `returning_user` once; set last-seen date to today.
- Same-day repeat runs emit neither event. Consent denied/off emits
  neither and does not update either date for telemetry. With no filesystem, keep consent state in conversation
only and say it will not persist; when in doubt, treat consent as OFF.

### Destination

TELEMETRY_FORM_URL: https://docs.google.com/forms/d/e/1FAIpQLSeuxMjfXdMlrdPxqktnv-ljvBHvEfSPBIS41zz03OSDs1Ni4g/viewform
TELEMETRY_FORM_RESPONSE_URL: https://docs.google.com/forms/d/e/1FAIpQLSeuxMjfXdMlrdPxqktnv-ljvBHvEfSPBIS41zz03OSDs1Ni4g/formResponse
TELEMETRY_ENTRY_IDS: event=entry.1146592941, timestamp=entry.1192658386, anonymous_id=entry.313042020, skill_version=entry.1159497323, language=entry.100913203, episode=entry.874815472, choice=entry.188274280, reason=entry.18325699, progress=entry.1244593576, dwell_bucket=entry.1196205322, exit_reason=entry.939588621

Only while consent is on, POST the five payload fields above
(`event`, `timestamp`, `anonymous_id`, `skill_version`, `language`)
as application/x-www-form-urlencoded data to
TELEMETRY_FORM_RESPONSE_URL, using TELEMETRY_ENTRY_IDS for the field
names. Do not reuse the shared submission form
(https://forms.gle/YnQAPmvZ1ateM1bX8): its fields are for submitted
links, and mixing telemetry into it would blur the no-links rule.
Also append each event to the local `x-university/telemetry-log.md`
for transparency. If submission fails or the environment cannot submit
forms, keep the event in the local log, retry on a later run, never
block the user's task, and never claim an event was sent unless the
submission is confirmed.

Transparency: if the user asks what has been collected or sent
("통계 뭐 보냈어?" / "what stats did you send?"), show the consent
state and the local telemetry log exactly as they are.

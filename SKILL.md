---
name: x-university
description: Curate meaningful X, LinkedIn, and web posts into a trend-organized curriculum with fact/claim/unverified labels.
---

# X University — learn from practitioners, in real time

Turn meaningful posts from X, LinkedIn, and the web into a trend-organized
curriculum you can actually study: episodes with sources, fact/claim/unverified
labels, quizzes, and a connection section personalized to your own research,
project, and goals.

This skill runs entirely inside your own agent. No account, no server, no
login. Your profile stays with you; the curriculum is the shared part.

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

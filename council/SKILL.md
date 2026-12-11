---
name: council
description: Convene a council of independent advisor agents to decide a real question, instead of giving one agreeable answer. Five fresh agents each assess the decision from a different angle without seeing the conversation or each other, commit to a choice, and a fresh chairman returns one decision with the rationale, the vote and the strongest dissent. Use whenever the user says "ask the council", "council decide", "let the council decide", "convene the council", "what does the council think", "council this", "deep council" or "full council", for a decision in any field (pricing, product, hiring, writing, code, life admin). A run is costly, so do not start one unasked: when the user wants a hard decision pressure-tested or a second opinion without naming the council, offer it in one line and let them choose. Not for factual lookups, trivial choices, or tasks that are creation rather than decision.
---

# The council

One model in one conversation tends to agree with the person it is talking to, and with what it has already said. The council is a way round that, and the rules below all protect one of three properties:

1. The advisors are independent. They never see the conversation, the user's leaning, your leaning, or each other. Most of the benefit of multi-agent methods comes from independent first answers, so there are no debate rounds.
2. The advisors look from different angles. Two advisors with overlapping roles cost twice as much and tell you the same thing, so each one gets a lens the others do not have.
3. Everyone commits. Each advisor has to pick an option and the chairman has to decide, because an "it depends" answer is how a model avoids disagreeing with anyone.

## When not to convene

If the question is a fact to look up, a choice with no real tradeoff, or a request to make something, say in one line that the council is not the right tool and answer directly. A standard run costs six agent calls, so do not spend it on questions one answer settles.

## Modes

- **Standard** (default): five advisors, one chairman. Six agent calls.
- **Deep** (only when the user says "deep council" or asks for peer review): adds five anonymous reviewers before the chairman. Eleven calls. State the cost before you start.
- **Other sizes**: if the user names a number ("council of three"), use it, keeping the most different lenses.

State the mode and the number of calls in one line before dispatching.

Run the advisors and reviewers on `sonnet` and the chairman on the session's model. Each agent costs about 50,000 tokens whatever its reply length, so the cheaper model for the many seats protects the user's usage limit, and a test run showed the advisors reason well on it. If the user says "full council", run every seat on the session's model.

## Step 1: Write the brief

The brief is the only thing the advisors know, so the whole council is only as neutral as this text. Write it as if for a stranger:

- **Decision**: one sentence, phrased as an open question ("Which of A, B or C?", not "Should they do A?" when A is the option being leaned towards).
- **Options**: each one described at the same length and in the same tone. Add "none of these / something else" as allowed.
- **Facts and constraints**: what is known, with figures, dates and limits. Take these from the conversation, files the user pointed to, and project instructions or memory where relevant.
- **What matters to the user**: their goals and what they are optimising for, if they said.
- **Unknowns**: things that would matter but are not known. Never fill a gap with an invented fact; advisors reason better from a named unknown than from a guess.

Leave out which option the user prefers, which option you prefer, anything you already advised, and loaded wording. If the user stated a leaning in the request, strip it from the brief; they are asking the council precisely because they do not want it echoed back.

If the decision or the options are too unclear to brief, ask one clarifying question, then proceed.

For private or sensitive work, the brief carries only what the user gave and nothing from the web.

## Step 2: Choose the lenses

Default five:

| Lens | Looks for |
|---|---|
| **Risk** | How each option fails, what is irreversible, the worst realistic outcome. |
| **First principles** | What the real goal is, whether the question is framed correctly, whether a better option is missing. |
| **Cost and effort** | Time, money, energy and upkeep each option really takes, and what it displaces. |
| **Outsider** | How this looks to the person on the receiving end (the customer, the client, the reader, the site visitor), who knows none of the backstory. |
| **Upside** | What each option could become if it goes well, and what is lost by playing safe. |

Swap one lens when the decision calls for it and the default would be thin: for example a named **customer** or **editor** lens in place of Outsider, a **craft** lens for a creative decision, a **maintenance** lens for a code decision. Keep Risk and First principles in every council; they are the two that most often contradict the easy answer.

## Step 3: Dispatch the advisors

Send all advisors in **one message**, as fresh agents (`general-purpose`, never a fork, because a fork inherits this conversation and its bias). Each gets the same brief and its own lens. Use this prompt:

```
You are one of several independent advisors on a decision. You will not see the other advisors' views. Assess the decision only through the lens below, and be one-sided about it: other advisors cover the other angles, so balance is not your job.

LENS: <name>: <what it looks for>

BRIEF:
<the brief>

Rules:
- Work from the brief. You may read files it names. Do not use the web or any connector.
- Do not invent facts. If something you need is missing, say what and how it would change your answer.
- You must commit to one option (or "none of these", naming the alternative). No "it depends".

Reply in under 250 words, in exactly this form:
CHOICE: <option>
CONFIDENCE: <low | medium | high>
REASONS: <2 to 4 points tied to the specifics of the brief>
WOULD CHANGE MY MIND: <the one fact or event that would flip this choice>
```

If the user asked for web research as part of the decision, remove the no-web rule for that run only.

Agents may run in the background and report one at a time. Wait until every advisor has replied before the next step; a chairman who sees four of five replies gives a verdict with a missing angle.

## Step 4 (deep mode only): Anonymous review

Relabel the advisor replies A to E in a random order and remove the lens names. Send five fresh reviewers in one message, each with the brief and all five replies, asking in under 200 words: which reply reasons best and why, which has the biggest blind spot, and what all five missed. Pass the reviews to the chairman with the replies.

## Step 5: The chairman

The chairman is a fresh agent too. You have been in the conversation, so you are the most anchored participant; do not write the verdict yourself. Give the chairman the brief and every advisor reply, labelled by lens, with this prompt:

```
You chair a council. <N> independent advisors each assessed the decision below through a different lens and committed to a choice. Decide.

BRIEF:
<the brief>

ADVISOR REPLIES:
<all replies, labelled by lens>

PEER REVIEWS (deep mode only; leave this block out otherwise):
<all reviews>

Rules:
- Weigh reasons, not headcount and not length. The vote is evidence, not the answer: side with a minority of one if its reasoning is stronger, and say so.
- Do not average the advisors into a compromise unless the compromise is truly the best option.
- Do not invent facts. Use only the brief and the replies.
- Commit to one decision. If the decision truly turns on an unknown, name the unknown and give the decision for each case.

Reply in exactly this form:
DECISION: <one sentence>
RATIONALE: <3 to 5 sentences, built on the reasons themselves, not on how many advisors agreed>
VOTE: <each lens and its choice, with confidence>
STRONGEST DISSENT: <the best argument against the decision, stated at full strength>
WOULD CHANGE THIS: <what fact or event should make the user reverse it>
FIRST STEP: <one concrete action>
```

## Step 6: Report to the user

Give the verdict in the chat reply, not as a file, in this order: decision, rationale, vote, strongest dissent, what would change it, first step. Follow the user's usual rules for replies. Then add:

- **Brief sent**: two or three lines on what the advisors were told, so the user can spot a missing or wrong fact. The verdict is only as good as the brief, and the user is the only one who can check it.
- If your own view differs from the chairman's, say so in one line, labelled as yours. Do not soften or rewrite the verdict to match what the user or you said before. Do not hide a split vote.

If an advisor fails or returns no choice, run that one again once; if it fails again, report the council with the seat empty and do not fill it in yourself.

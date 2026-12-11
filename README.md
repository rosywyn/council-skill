# Council

A Claude Code skill for decisions you don't want a yes-man answer on.

Ask Claude a "should I" question in the middle of a conversation and it tends to agree with you, or with whatever it said ten minutes ago. This skill hands the decision to five agents who have seen none of that conversation. Each one looks at it from a different angle and has to pick an option. A sixth agent reads their answers and gives you one verdict, along with the best argument against it.

## How it works

1. Claude writes a brief: the decision, the options, the facts and what isn't known. It leaves out which option you prefer and which one it prefers.
2. Five fresh agents get that brief at the same time. Their lenses are risk, first principles, cost and effort, the outsider's view, and upside. Each must choose an option, say how confident it is, and name the one thing that would change its mind.
3. A chairman, also a fresh agent, weighs the reasons and commits to a decision. It is told to count arguments by strength, so it can side with a single dissenter.
4. You get the verdict in the chat: the decision, why, how each advisor voted, the strongest dissent, what would reverse the decision, and a first step. Claude also shows you a short version of the brief so you can catch a wrong fact.

The advisors never debate each other. The research on this (all of it preprints) found that most of the benefit of multi-agent setups comes from independent first answers, and that extra rounds mostly teach the agents to agree.

## Install

Copy the `council` folder into your personal skills folder:

```bash
cp -r council ~/.claude/skills/
```

To use it in one project only, put it in that project's `.claude/skills/` folder.

## Use

| Say | What happens |
|---|---|
| "Ask the council: ..." | Standard run with five advisors and a chairman. Six agent calls. |
| "Deep council: ..." | Adds five anonymous peer reviewers. Eleven agent calls. |
| "Full council: ..." | Every seat runs on your session's model. |
| "Council of three: ..." | Three advisors, using the lenses that differ most. |

By default the advisors run on Sonnet and the chairman runs on your session's model. In one measured run, each agent used about 50,000 tokens, so a standard council came to roughly 300,000.

## When not to use it

Don't use it for facts you can look up, for choices with no real tradeoff, or for requests to make something. The skill is written to say so and answer directly in those cases.

## Credit

The idea comes from Andrej Karpathy's [LLM Council](https://github.com/karpathy/llm-council), which sends one question to several different models and has them rank each other. This version uses Claude agents only, keeps them out of the conversation, and makes the peer review optional.

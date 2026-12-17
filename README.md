# adversarial-review

An agent skill that attacks a plan or a code change. The reviewer looks for the strongest reasons why the plan should not start, or why the change should not ship. It is read-only, and it can find nothing.

The skill is plain Markdown. It starts no agents and needs no service, so a pi agent, a Claude Code agent, or a person can use it.

## Use

- Outside a run: load the skill, and name the target, for example "Use the adversarial-review skill on the diff `main...HEAD`" or "on the plan `docs/plan.md`".
- In the `orchestrate` skill: the plan attack of phase 2 and the Adversarial axis of the final review (phase 5) load this skill.

## Design rules and their sources

| Rule | Source |
|---|---|
| Each finding needs code evidence and a failure scenario. A concern without code evidence stays an "unverified concern". | [Adversarial Review: Structured Disagreement for Grounded Agentic Code Review](https://arxiv.org/abs/2608.18167) (Qiu and Gill, ICML 2026 Workshop DL4C). Without this rule, the adversarial review scored F1 0.457, below one plain reviewer (about 0.50). With it, the score went up to 0.533. |
| No findings is a valid result. Prefer one strong finding. Mark each inference. | [Codex plugin prompt `adversarial-review.md`](https://github.com/openai/codex-plugin-cc/blob/main/plugins/codex/prompts/adversarial-review.md) (OpenAI, Apache-2.0) |
| Treat each author statement as a claim to check. The finding standard and the lens lists. | [EmDash `adversarial-reviewer`](https://github.com/emdash-cms/emdash/blob/main/skills/adversarial-reviewer/SKILL.md) (MIT) |
| Try to refute each finding before you report it. The verdict "could not break it", not "there is no problem". A plan mode. | [ADLC toolkit `adversary`](https://github.com/atelier-fashion/adlc-toolkit/blob/main/adversary/SKILL.md) (MIT) |
| Write what must be true for the artifact to be correct, and check each statement. | A Reddit comment by u/Street_Inevitable_77 (an anecdote) |
| List the author claims that the reviewer cannot verify. Give the evidence that would change your mind. | [heym.run: Adversarial Review](https://heym.run/blog/ai-code-review) (vendor blog) |

The text of this skill is new. It copies no text from these sources.

## Not in this skill

- A forced finding for each reviewer persona: the paper measured that unfounded findings make the review worse.
- A debate loop between agents: the caller decides how many rounds to run and who checks the findings.

# EpochZero · Hyde hackathon

Four teammates built eight agents for a two-player Catan challenge. Each pair explores a different decision, from which resources to save to when to interrupt an opponent’s plan.

[**Compare strategies**](07-EIGHT-BOT-BUILD-AND-ITERATION-PLAN.md) · [Results and recommendation](team-work/member-1/implementation/tempo-sprint/RESULTS.md) · [Setup](02-LOCAL-SETUP-AND-VALIDATION.md) · [Team index](TEAM.md)

> **Public research archive.** Team work is shared for review. [Rights and attribution](LICENSE)

## Which version should I look at?

The team’s recorded recommendation is [B01 v004](team-work/member-1/bots/B01/v004/agent.py). Its experimental successor won 383 of 500 games against the reference opponent, compared with 381 for v004 on the same boards. That small difference was within the uncertainty of the comparison, so the earlier version remained the recommendation.

These are local benchmarks against a fixed opponent. See [the comparison and decision rule](team-work/member-1/implementation/tempo-sprint/RESULTS.md) for the setup.

## Eight strategies

| Owner | Agents | Evidence |
| --- | --- | --- |
| Aroosh | [B01](team-work/member-1/bots/B01/v004) balances resource shortages. [B02](team-work/member-1/bots/B02/v002) prioritises cities and development cards. | [Experiments](team-work/member-1/implementation/round-2/BUILD-AND-RESULTS.md) |
| Avadooth | [B03 and B04](https://github.com/CodeAcc2007-dev/epochzero-hyde-hackathon/tree/954d2da93ded80bd98b7456aaa89968a6c7621f5/team-work/member-2) explore expansion and port trading. | [Pinned branch results](https://github.com/CodeAcc2007-dev/epochzero-hyde-hackathon/blob/954d2da93ded80bd98b7456aaa89968a6c7621f5/team-work/member-2/implementation/BUILD-AND-RESULTS.md) |
| Pranesh | [B05](team-work/member-3/bots/B05/v004) plans a sequence of moves in one turn. [B06](team-work/member-3/bots/B06/v004) weighs threats and races for bonuses. | [Matched games](team-work/member-3/implementation/round-2/BUILD-AND-RESULTS.md) |
| Anni | [B07](team-work/member-4/bots/B07/v002) samples opponent replies. [B08](team-work/member-4/bots/B08/v002) switches scoring strategies. | [Comparison](team-work/member-4/implementation/round-2/BUILD-AND-RESULTS.md) |

## My part

I worked on B05 and B06. For example, B05 can consider whether trading now makes a purchase possible in the same turn. B06 asks whether the opponent is about to claim a bonus that changes the race.

In the second round, B05 won 375 of 500 games and B06 won 356 of 500 against the reference agent. Neither comparison established a clear win-rate improvement over its parent. [What changed and how I tested it](team-work/member-3/implementation/round-2/BUILD-AND-RESULTS.md)

## Explore the archive

- **New to the challenge?** Start with the [rules and environment](01-PROBLEM-AND-ENVIRONMENT-ANALYSIS.md).
- **Checking the evidence?** Open the [research catalogue](03-RESEARCH-AND-DATASET-CATALOGUE.md) and [cross-agent review](team-work/reviews/2026-10-17-B03-B08/README.md).
- **Returning to the team?** [Team index](TEAM.md) links the working directories, original handoff and local setup. Earlier reports describe their own stage of the project.

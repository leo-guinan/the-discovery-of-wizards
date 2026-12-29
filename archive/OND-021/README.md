# OND-021 · The economics of unrealized mastery

**An early advantage can survive in a person's skill, in an institution's records, or in both.** In identical simulated pairs, releasing one person's early scores created a 4.30 percentage point skill gap through early assignments. After 48 more rounds with equal training and testing, the gap was 8.86 points when institutions kept the old scores and 2.09 points when they gave both people identical work. With learning from work disabled, keeping the early record still generated about 21 extra assignments, with zero skill gap.

[Design freeze](protocol.md) · [Trajectories](trajectories.csv) · [Persistence](persistence.csv) · [Timing](timing.csv) · [Incentives](incentives.csv) · [Independent checks](sensitivity.csv)

![Two experiments comparing later skill gaps](persistence.svg)

## 1. Equalizing opportunity

Two blocks of 1,024 pairs each. Twins have identical initial ability, learning rates and potential draws. A random coin decides who gets an early offer. Each works in a parallel institution with its own .78 incumbent. Every outcome below is averaged over all randomized pairs unless conditioned explicitly. The offer does not guarantee passing. Using identical random draws isolates modeled mechanisms and understates the variation one might see between real people.

**Practice lottery.** One entrant gets 12 extra lessons during the first 24 rounds. Neither receives live assignments. For the next 192 rounds each gets exactly 24 lessons, 24 tests and 48 live assignments on identical dates. The table reports the gap in expected success probability and when it remains within one point through the horizon.

| Learning rule | Initial gap after lottery | Final gap | Still above one point at end | Time to convergence |
|---|---:|---:|---:|---|
| No learning |0|0|0%|No initial gap|
| Diminishing returns |11.83 pp|0.86 pp|35.8%|166 rounds on average, capped at 192|
| Fading gains |9.97 pp|0.03 pp|0%|73 rounds on average|
| Additive gains |2.40 pp|2.40 pp|100%|All censored at 192|

A small mean gap can conceal substantial persistence. In the diminishing-return arm 734 of 2,048 pairs still differed by more than one point at the end. The 166-round measure counts those unresolved cases at 192. Convergence is a within-horizon description. Additive gains persist mechanically until the cap binds.

**Recognition lottery.** Both entrants take the same 12 early tests. Only one record is released. Five successes among the last six permit live assignments. A live assignment supplies 60% of a lesson's learning dose. In the diminishing-return simulation the winner gets 6.64 extra early assignments on average. Early assignment value relative to the incumbent averages −.14 before later gains. The follow-up varies which institutions retain those results while keeping formal lessons and test dates identical.

| Follow-up policy | Skill gap after 192 | Extra live assignments | Difference in expected follow-up output |
|---|---:|---:|---:|
| Identical work regardless of reputation |0.30 pp|0|+2.11|
| Clear both records and select by new scores |0.15 pp|5.61|+5.46|
| Keep early record and select by rolling scores |0.35 pp|38.19|+22.80|

Keeping records versus clearing them changes follow-up assignment by 32.58 cases per pair. This includes downstream effects of who learns on the job. It is not a pure score effect. As a control, disable learning from responsibility while keeping ordinary lessons. The record advantage then generates 20.96 more assignments and −.36 output with identical competence. Erasure removes that assignment gap. Under additive learning the recognition gap grows from .78 points at entry to 3.18 with retained records. Persistence depends on the learning law.

The outcome is an offer effect. Neither winner identity nor hidden ability is a policy input after the lottery except through scores and assignments. A single difference in score disclosure can change experience, which changes later evidence. Keeping a record means using it until new scores displace it from the six-score window. [Pair-level uncertainty](trajectories.csv) uses 1,000 paired resamples by block. These are descriptive intervals under authored dynamics. Later work is guaranteed equal only in the equal-work arm. Output values exclude lesson and testing expense in these lotteries and are relative to the incumbent in each separate institution.

## 2. Recognition and deployment have separate costs

The second experiment uses 2,048 careers per block over 160 rounds. Each local diagnostic costs .03 and occurs every fourth round until approval. A pass requires five successes in a rolling six. Administrative waits begin at approval. A correct outcome earns +1 and an error −2. One round's opportunity value is three times the positive success probability advantage over .78. No learning from live work is allowed in this experiment.

**Persistent specialists in matched settings.** The 1,367 matched careers all cleared local approval. It took 22.81 / 22.58 rounds in the two blocks. Of the 52.82 / 53.37 available units per specialist, 7.41 / 7.39 disappeared before recognition. A 32-round administrative wait lost another 10.56 / 10.67. The remaining 34.85 / 35.31 units were captured before costs. The deployment queue cost more than the initial search.

**Depreciation.** In the same matched settings with declining capability, 1,231 of 1,367 were still superior when approved. Another 544 of those 1,231 (44.2%) lost their edge during a 32-round wait. None of these cases was censored by the horizon. Only 687 reached responsibility while still superior. The loss rate comes from an imposed decline of .001–.003 probability points per round. Delays do not themselves cause the decline.

For every career, available gains equal lost gains before recognition plus queue losses plus captured gains. Assigning an inferior candidate creates a separate harm. The no-recognition arm leaves the incumbent in place. Timing means cap missed approvals at 160. Queue expiry counts losses before a deployment within the horizon. [Sensitivity counts](sensitivity.csv) distinguish censoring. Approval is irreversible in the main design, an intentionally severe assumption.

## 3. Portable evidence and discovery incentives

A certificate contains 12 independent prior observations. Ten successes allow immediate approval. A failed or filtered record falls back to local testing. In persistent matched settings, recognition took 3.56 / 3.67 rounds with portable records. The resulting expected gain over local-only checking was 6.30 / 6.25 units after all costs.

| Increment relative to local testing, matched persistent work | Block 1 | Block 2 |
|---|---:|---:|
| Sending institution, new certificate |−.36|−.36|
| Receiving institution |+5.35|+5.31|
| Entrant |+1.31|+1.30|
| Total |+6.30|+6.25|

With the stipulated 80/20 share of incremental output the receiver could reimburse .36 up to about 5.31 units on average while both institutions break even or better in either block. This range is an expected-value calculation, not a guaranteed return on any career. A pre-existing certificate makes the .36 sunk. Verification costs .05 and deployment costs .20. There are no payments. The receiving institution has no compensation obligation in the model. No behavioral response is inferred.

**When the job changes.** Across the full mixture of matched, unrelated and obsolete settings with persistent current skill, portable approval reduced capped recognition time from 37.93 to 5.95 rounds but lost 8.64 units relative to local testing. Filtering unrelated contexts alone lost 6.53. A filter that also identified obsolete credentials gained 1.82. It assumes perfect metadata at zero extra cost. Under that filter sending still costs .36, while receiving gains 1.74 and the entrant .44. The copied control repeats one favorable or unfavorable observation 12 times. It uses one historical draw, not 12 independent ones, and lost 8.65 relative to local. These are comparisons of policies with different information access.

**Adverse result.** Repeated chances to pass and permanent approval put weaker candidates in charge. Across all persistent settings local-only net value averaged −5.03 against never switching. The filtered gain of 1.82 still leaves net value below zero. In an exploratory control, checking every fourth round throughout the career and suspending deployment after a failed window lifted local net value to +6.98. Under depreciation the same change improved −57.79 to −12.37, still below the incumbent. Rechecks cost additional tests. Re-entry is allowed without a second administrative charge. Neither policy is an optimum.

## Evidence and limitations

[Study](study.py) · [Arithmetic and sensitivity checks](verify.py) · [Replay log](replay.log). Run `bash OND-021/replay.sh` at the workspace root. Archived arrays contain paired states and assignment paths, random allocations, potential draws, context and historical records. The time ledger includes discounted net value at .995 per round. The verification independently reconstructs 192 local and portable timing cells, reconciles 384 actor accounts and checks paired trajectories. The copied control models duplication of one historical result, not copying a future local test. Hardware, human time and real prices are unknown.

No claims about actual talent prevalence, institutional discrimination or human learning rates follow. The two designs separate mechanisms and cannot be summed into one payoff. No operational approvals, candidate evaluations, EPI activity or publication. [Paper II review](../Paper-II/review/README.md) remains separate.

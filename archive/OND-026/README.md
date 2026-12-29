# OND-026 · The Economics of Consequence

**An institution can use better evidence to make people worse off.** Under conflicting incentives the extra personal diagnostic raised production from 2.17 to 2.56 under ordinary assignment, while mean recipient welfare fell from 1.03 to .11. When the institution owed 60% of assessed losses, production rose from 2.14 to 2.46 and welfare fell from 1.30 to .64. Liability softened the damage. The private return to buying evidence fell as well.

This is a synthetic mechanism study for Paper III. The conflict condition deliberately makes one person's fit contribute in opposite directions to welfare and output. These magnitudes cannot be generalized to people or real institutions.

## Six prospective tests

Two independent blocks, 32 institutions each, 32 people per institution, 12 rounds. All 16 environments reuse the same people and shocks within each block. Each result below gives block 1 / block 2. [Thresholds](protocol.md) were frozen before draws. Tests use the lower endpoint of a paired 95% interval from 2,000 institution resamples in each block. Intervals are marginal. [Full intervals](tests.csv)

| Test | Outcome | Evidence |
|---|---|---|
| H1 Alignment | Passed | Under conflict, liability reduced pre-payment shortfall by .175 / .168 per assignment. |
| H2 Feedback blindness | Ineligible | No primary institution had both positive average advice production and over 15% gross harm. |
| H3 Consent | Passed | With asymmetric evidence, informed veto cut harm by 9.74 / 9.63 percentage points across incentive settings. |
| H4 Responsibility | Reversed | Liability changed institutional returns on evidence by −.184 / −.171 against a predicted increase above .01. Both intervals exclude zero. |
| H5 Reversibility | Passed | Halfway exit reduced loss depth by .143 / .141 after measurement and exit charges, before valuing forgone output. |
| H6 Distribution | Passed | Under conflicting assignment, production averaged 2.19 / 2.15. Persistent losers were 21.29% / 20.80%. The bottom 3 of 32 bore 28.90% / 28.68% of losses. |

H4 answers the nondirectional question affirmatively. The registered directional prediction failed. Without shared personal evidence the diagnostic paid .575 under A1 and .264 under A4 after its .10 price. With shared evidence, returns were .011 and −.033. Primary forecasts substitute a more accurate cue when purchased. A fresh sensitivity run combining both cues by inverse noise variance preserved the reversal.

## Consequences under conflicting incentives

Means across both blocks, sharing conditions, reporting regimes and delays. W and P are gross personal welfare and physical production relative to work. W paid includes transfers. Receipts are institutional returns after transfers and measurement. Harm is the fraction below zero. Persistent means cumulative gross welfare below zero and at least six losing rounds. The bottom group is ranked separately within each policy by twelve-round welfare. Its share measures concentration, not absolute severity.

| Architecture | W | P | W paid | Receipts | Gross harm | Paid harm | Persistent | Bottom loss share |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A0 Individual |2.56|−.13|2.56|−.13|5.7%|5.7%|.2%|42.7%|
| A1 Institution |1.03|2.17|1.03|2.17|31.4%|31.4%|21.0%|28.8%|
| A2 Advice |2.63|.06|2.63|.06|5.0%|5.0%|.05%|43.8%|
| A3 Veto |1.41|1.31|1.41|1.31|6.1%|6.1%|0%|22.8%|
| A4 Loss liability |1.30|2.14|1.53|1.81|25.4%|19.6%|11.3%|28.9%|
| A5 Upside share |2.55|.16|2.91|−.19|6.1%|4.2%|.2%|42.4%|
| A6 Mutual pooling |1.92|1.88|1.93|1.77|15.8%|2.2%|2.0%|31.1%|
| A7 Negotiation |2.01|1.46|2.01|1.46|14.2%|14.2%|2.5%|36.5%|

[Both incentive settings and controls](summary.csv) · [Every cell](cells.csv) · [Diagnostics and exit](diagnostics.csv)

### Changing behavior versus paying claims

Settling the A4 contract on unchanged A1 decisions left gross harm at 31.4% and lowered paid harm to 25.5%. Letting liability affect decisions cut gross harm to 25.4% and paid harm to 19.6%. The corresponding gross loss depth fell from .482 to .310. Under A5, sharing upside brought physical output above zero but left institutional receipts negative. The A6 split assumes equal exchange of measured streams. It is one contract, with no implied ranking of social objectives.

The exit option leaves the first half in place. Gross harm frequency stayed at 31.4% while gross depth fell from .482 to .257. The institution spent .050 on checkpoints and .033 on exits per decision. Production fell by .430. Checkpoints also stopped 8–14% of nonlosing choices, depending on information sharing. The study does not price the production tradeoff into welfare.

### Who measures harm

Active claims cost .06 to measure plus .16 on a random quarter audited. Measurement noise has SD .35. Strategic reporting adds .55 to unaudited loss estimates before truncation. This imposed behavior assumes audit visibility and has no equilibrium interpretation. A4 payments rose from .194 to .264 under inflation, while receipts fell from 1.846 to 1.773. Three extra periods of delay raised A4 gross shortfall from .295 to .325. Decision makers discount delayed transfers at .92 per extra period. Tables use eventual undiscounted settlements even past round 12. Feedback arrives after one or four rounds. Gross effects themselves do not evolve with time.

### Exploratory feedback and institutional advantage

After empty primary eligibility, a [separate extension](stress.md) used fresh seeds. Variants 10, 14, 40 and 44 encode private noise multiplier (1 or 4) and a forecast bonus for following advice (0 or 4). The bonus changes perceived attractiveness only. No primary threshold was moved.

- With ordinary noise and high deference, production-only review retained qualifying harmful advice 7.84 / 7.99 rounds longer. Across **all** conflicting institutions, immediate dual review cut harm from 14.96% to 4.86%, cut production from 1.53 to .55 and reduced welfare from 2.02 to .76. Stopping sends everyone back to work. Delayed dual review left 8.06% harm.
- Among 138 acceptable institution-environment observations per reporting regime (positive output and at most 15% harm), dual review stopped 53 with ordinary reports and 132 with inflated reports. These are repeated environments, not independent institutions. Use [review.csv](review.csv) for this definition. The original monitor tables count all stops outside eligibility, including justified production stops.
- With fourfold self-signal noise and asymmetric information under aligned incentives, A1 beat A0 on welfare (1.90 versus 1.45), production (1.91 versus 1.28) and harm (15.8% versus 23.6%). Ordinary noise favored individual choice on those dimensions. The institution had a local signal unavailable to the person.

[Primary monitoring](monitor.csv) · [Fresh control](stress10/tests.csv) · [Deference](stress14/tests.csv) · [High noise](stress40/tests.csv) · [Both](stress44/tests.csv)

## Design and audit

Six active options per person plus work. Persistent personal fit and a changing site component enter forecasts. In pooled settings both see both cues. Under asymmetry the person knows noisy fit and the institution knows noisy site conditions. A2 and A3 disclose the recommended option's site signal. A3 can return to work. A4 uses a plug-in forecast of liability, A5 gives the person 40% of positive production, A6 transfers half the difference between production and measured welfare. A7 maximizes the product of mutually positive predicted improvements over an independent public-forecast rule. Work is available in negotiation. Bargaining and advice communication costs are unmodeled. None of the rules learns across rounds except the separate review experiment. Monitoring compares stopping rules directly on common A2 paths, with a two-mature-round minimum. Triggering on harm is a built-in difference. Its benefit depends on prevalence, measurement and the quality of the fallback.

[Decision model](model.py) · [Scoring](score.py) · [Independent monitoring check](audit.py) · [Replay log](replay.log)

Local UTC hashes on December 29, 2026 record protocol at 13:14:12, code at 13:15:03 and primary choices at 13:15:04. The initial scorer stopped on an assertion requiring H2 eligibility. The [original scorer](initial.py) and partial outputs remain preserved. The only correction records empty eligibility and proceeds. The amendment records that correction and extension before stress runs. No external timestamp attestation. Raw decisions remain local. Replay checks paired choices, settlement identities, independent stopping times and all tables. From workspace root run `bash OND-026/replay.sh` and `shasum -a 256 -c OND-026/evidence.sha256`.

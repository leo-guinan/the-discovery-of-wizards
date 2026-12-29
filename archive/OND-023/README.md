# OND-023 · The economics of potential

**The forecast improved the average return on three course places. It was poor at identifying who would be hurt by the course.** Across 512 synthetic panels, allocating for estimated benefit added 12.24 expected successes over the following 48 rounds, compared with 7.46 under random allocation. The forecast gave 260 of 1,536 places to people who performed worse than they would have without training. The random policy did so 247 times. That difference is descriptive. The course was harmful for exactly one sixth of the population by construction.

[Prospective protocol](protocol.md) · [Forecast receipt](predictions.freeze) · [Panel contrasts](effects.csv) · [Policy accounts](policies.csv) · [Private Combine rehearsal](../FR-023/index.html) · [Paper III opening](../Paper-III/OPENING-v4.md)

## Four questions, four rankings

![The four strongest participants in one simulated workshop](leaders.svg)

This illustration uses the first qualifying panel in block 23001. Letters correspond to slots 0–11. L had the best current ability, G the fastest historical improvement, D the largest benefit from the course and K the largest contribution to this team. The ranking uses the simulator's true quantities. Operational policies saw only earlier observations and forecasts.

All four leaders differed in 50/256 and 28/256 panels. The best current performer also had the largest causal benefit in just 17 and 18 panels. The velocity and benefit leaders coincided more often, in 29% and 30% of panels. Individual contribution measures the increase when adding one trained person to the existing team. A portfolio of three can contain overlapping strengths, so ranking individuals and choosing a team are separate decisions. [Pairwise overlaps](ranks.csv) · [Illustrative panels](example.csv)

## Equal budgets

Each policy chose three people from the same twelve before outcomes were generated. Each participant chosen received eight sessions and performed one live job immediately before each lesson. All columns are mean expected successes per panel across the two equal-sized blocks. Current production includes the first three jobs in the 24-job total. Effects over 48 rounds compare against the same population without the course. Team value compares the existing team with the team after recruiting the three trained participants. These quantities address different questions and cannot be added together.

| Allocation | First 3 jobs | All 24 jobs | Future population total / 576 | Added by course | Added to team / 48 |
|---|---:|---:|---:|---:|---:|
| A0 Current performance |2.02|16.73|357.73|7.19|7.12|
| A1 Historical reputation |1.95|16.15|355.47|4.93|5.62|
| A2 Learning velocity |1.91|15.99|360.35|9.81|6.48|
| A3 Uncertainty |1.82|15.22|358.33|7.78|4.55|
| A4 Estimated course benefit |1.77|14.89|362.78|12.24|4.74|
| A5 Predicted team contribution |1.96|16.23|356.57|6.03|7.47|
| A6 Random |1.85|15.45|358.00|7.46|5.11|
| A7 Perfect course-benefit oracle |1.85|16.12|373.94|23.39|7.11|
| Perfect team oracle |1.99|17.00|363.43|12.89|9.39|
| Perfect entry oracle |2.08|17.31|358.53|7.99|7.84|

A4 sacrificed 1.84 expected successes during the course versus A0 and gained 5.05 afterward. It also generated 2.38 fewer expected team successes than A0. A5's 7.47 team successes split into 4.57 from recruiting existing skills and 2.90 from changing them. The three ceilings use future or latent information and never enter the operational forecasts. The ledger also gives sampled production and the final-round gain. The baseline is approximately 350.54 successes across all twelve participants.

## Frozen tests and failures

Both block point estimates had to reach the declared margin. Intervals in effects.csv resample whole panels 1,000 times within block. They describe sampling uncertainty conditional on the shared pilot and generator. There was no multiplicity correction.

| Prespecified contrast | 23001 | 23002 | Minimum | Result |
|---|---:|---:|---:|---|
| H1 A4 versus random, future gain |4.51|5.05|2|Met|
| H2 A4 versus velocity, future gain |2.27|2.59|1|Met|
| H3 A5 versus current, team gain |0.28|0.42|1|Missed|
| H4 All four leaders differ |19.53%|10.94%|10%|Met|

The second H4 interval extends down to 7.03%. The point rule passed, and uncertainty still includes values below the threshold. For H3 the fixed team selector beat ranking the very same trained-performance forecasts by individual average by .29/.51 successes in a secondary comparison. The study does not demonstrate a large economic advantage for portfolio selection.

**Predicting respondents.** A4 correctly ordered the benefits of two people within a panel about 61% of the time. Its three selections shared about 1.41 people with the best possible three. It forecast positive effects for approximately 99% of participants. In both blocks the highest forecast fifth gained more on average than the lowest fifth, but the rate of harm was still about 15–16% in the highest fifth. These data cannot justify individual placement decisions. [Calibration](calibration.csv) · [Individual errors](individual.csv)

**Who was missed?** A4 selected about half of the late bloomers, compared with 7–9% for current performance. Conversely, it picked just 6% of the narrow specialists, compared with about 55% under the team policy. Early saturators gained only .62/.66 expected successes each, compared with 7.54/7.53 among late bloomers. Participants with harmful transfer lost about 3.57 each even though the model expected gains above 2.5. [Profiles](profiles.csv)

**What broke under changed conditions?** Reassigning responsiveness profiles within panels after allocation reduced pairwise ordering accuracy to 52% and A4's margin over random to 1.41/1.14. This stress test preserves observed histories, individual exposure, focal domain and baseline depreciation, so it does not remove every predictive signal. With no instruction effect, all causal gains vanished. With practiced-task learning but no transfer, A4 still added 14.19/14.18 practiced-task successes but added zero on unfamiliar tasks. Ranking causal effects is undefined in those two tied controls. Ignore mechanically tie-broken gain ranks in ranks.csv for those controls.

## Reproduction and limits

The [generator](population.py) creates two people of each of six hidden types per panel. Late responses start after three to six sessions. Saturators retain little headroom after prior exposure. Negative transfer reduces later probabilities. Specialists improve mainly in one domain. Depreciating participants lose baseline skill and retain little course advantage. Persistent responders have stable differences in learning rates and slow decay. These mechanisms are stipulated. Novel-task success is modeled as partial retention of the course effect across three domains. It does not establish human transfer.

A separate randomized pilot assigned three course places per panel across 1,024 panels. The [forecaster](forecast.py) fits two fixed ridge regressions to observed pilot outcomes, one per arm, predicting average performance by domain across 48 rounds. It never sees individual pilot counterfactuals or test keys. It gets three historical assessment windows with 12, 24 or 48 observations per domain, a declared focus, exposure count and reputation derived from a separate sample of prior performance. The fitted models use smoothed present scores, slopes, focus, prior exposure, reputation and feature interactions. A4 takes the average predicted treated minus untreated rate. A5 chooses the triple maximizing expected coverage of the incumbent profile under predicted average levels. Actual evaluation credits the strongest available member in each task and round, assuming perfect downstream routing. This is a capacity measure, not a demonstrated dispatch policy. No one crowds out another team's training.

A0 uses current smoothed accuracy. A1 uses a 50-trial historical rate. A2 uses score change over six periods. A3 sums posterior variance across domains. A6 uses a separate random stream. Every rule has the same decision date, candidate pool, test history and course capacity. Use of history and computation varies. A5 examines 220 triples. The outcome oracles examine the same feasible choices. Computation time, instruction costs and labor value were not priced. The individual treatment effect exists in the simulation because both potential outcomes are generated. A randomized human study could estimate average effects across groups. One human record cannot identify both outcomes.

The local [protocol freeze](freeze) predates draws. The pilot, prior records, forecast files, latent keys and all operational allocations were hashed before the test future generator ran. Test outcomes share random draws across policies. This is a prospective sequence inside one simulation with a common author and a local clock. It provides no independent external attestation. [Verification](audit.py) reconstructs selections, benefits, production and all three ceilings. Run `bash OND-023/replay.sh` from the desk root. [Replay log](replay.log) covers all eight environments across the two blocks, 80 policy cells and the evidence tables.

Paper II remains frozen through OND-018. The [earlier four failed attribution comparisons](../OND-022/README.md) stand. No humans were assessed, and no EPI, competition or external action occurred.

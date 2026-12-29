# OND-024 · The Economics of Fit

**Changing the opportunity improved outcomes for the same people.** Of 3,072 selected synthetic participants, 939 did better with a screened match than with direct instruction, 484 did worse, and 1,649 received instruction either way. Another comparison matters for consent. Under matching, 409 ended up worse off than if they had simply continued working. Those two definitions of loss answer different questions.

## Design and measurement

The [protocol](protocol.md) fixes eight tests. A randomized pilot of 56,000 and validation set of 24,576 supplied method-specific linear forecasts against production and an inverse-propensity comparison of fixed policies. Direct instruction won validation. In each of two independent blocks, 512 panels of twelve offered three places to the highest predicted instruction beneficiaries. Primary comparisons held those recipients fixed. Joint policies could select from all twelve. Each place comprised two four-session stages.

The simulator gives prior experience different effects across methods, including diminishing returns to repeated exposure. A private response component, delayed adverse shocks and an ordered interaction make some matches unpredictable. The six exercises are modeled noisy signals. Choice is a simulated decision rule. Neither the signals nor the prices have been validated with people.

G sums changes in expected successes on 48 future tasks per person relative to continued production. Harm counts people with negative changes, even small ones. Net deducts displaced output, services, diagnostics and switches per [accounting assumptions](accounting.md). All table entries are panel means, block 1 / block 2. Oracle rows maximize original-domain G with production available and free foresight.

| Policy | G | People harmed | Net |
|---|---:|---:|---:|
| Continued production | 0 / 0 | 0 / 0 | 0 / 0 |
| Fixed instruction | 11.54 / 11.84 | .646 / .613 | 1.32 / 1.58 |
| Screened match | 15.19 / 14.86 | .377 / .422 | 6.71 / 6.20 |
| Informed choice | 16.19 / 16.34 | .313 / .314 | 7.89 / 7.91 |
| Protection at 1.50 | 2.04 / 1.75 | .004 / .002 | 1.09 / .94 |
| Protection at .50 | 14.34 / 14.24 | .223 / .246 | 7.36 / 7.03 |
| Instruction then guided practice | 22.85 / 22.61 | .418 / .445 | 14.53 / 14.26 |
| Joint selection and matching | 22.49 / 21.88 | .146 / .205 | 13.98 / 13.33 |
| Course oracle, fixed recipients | 20.10 / 20.17 | 0 / 0 | 12.41 / 12.51 |
| Course oracle, joint | 30.65 / 30.60 | 0 / 0 | 23.51 / 23.53 |
| Sequence oracle, joint | 45.31 / 45.43 | 0 / 0 | 37.37 / 37.55 |

![Operational tradeoffs](fit.svg)

## What survived the prospective tests

Both block estimates had to clear the registered thresholds. [Paired intervals](effects.csv) use 1,000 panel resamples per block and are descriptive. Threshold failures leave room for smaller effects.

1. **Fit passed.** Matching added 3.65 [3.00, 4.27] and 3.01 [2.37, 3.70] over fixed instruction. Across blocks it assigned 1,649 instruction, 678 guided practice, 109 exploration, 394 specialist apprenticeship, 178 collaboration and 64 teaching places.
2. **Agency passed the numerical test.** Informed choice added .99 and 1.49 over public matching. The institution with the same private signals and rule made identical choices. Preference alone produced 13.09 and 13.54. This identifies the value of extra information in the model. A distinct effect of decision authority remains unidentified.
3. **Discovery passed.** Screening beat history alone by 3.10 and 2.39 after charging .36. The screen directly measures noisy compatibility by construction.
4. **Protection failed.** Subtracting 1.5 residual standard deviations from forecasts left only .20 and .16 places active on average. It retained 13.4% and 11.8% of G against an 85% target. These residuals include outcome measurement noise. **Exploratory** inspection of the registered grid found only .50 cleared both targets in both blocks. It retained 94.4% and 95.8%, reduced harm counts by 40.9% and 41.7%, and reduced total losses from 1.27 / 1.47 to .69 / .84. It trained 2.46 / 2.48 people. Harm among trainees fell from 12.6% / 14.1% to 9.1% / 9.9%. Test .50 prospectively on new populations before recommending it.
5. **Reversibility failed.** Switching with a production fallback yielded −.15 and +.21 after switch charges, below +.50. Of 364 actual method changes, 162 improved and 202 worsened outcomes against staying. Another 84 returned to work. Across all flags the rule newly harmed 99 and rescued 67. A negative early signal sometimes preceded recovery. The two controls, stopping and random reassignment, both lost ground on average in each block.
6. **Complementarity failed the prevalence threshold.** In each block 115 of 6,144 people (1.87%) could cross .80 despite nonpositive full and standalone half courses, below 2%. Instruction followed by guided practice accounted for 105 and 112 qualifying cases, all disappearing when its programmed bonus was removed for that pair. Other pairs can combine different stage effects without this bonus. Blanket sequencing reached only 17 and 12 of those 105 and 112 cases through fixed selection. The large mean sequence gain depends on a researcher-supplied interaction. We did not learn who needed that sequence.
7. **Transfer passed under related shift.** Matching retained 67% and 72% of its advantage (+2.46 and +2.16). Related outcomes explicitly preserve 65% of the underlying signal plus noise. Reordering compatibility under adverse shift left +.07 and −.15. General transfer remains unsupported.
8. **Opportunity cost passed.** Matching lost 7.21 and 7.42 net at four future uses and first became positive at 27 and 28. This assumes constant gains, external peers and mentors, and no spillovers to other candidates. Different prices or decay can move that boundary.

## Reading the tradeoff

The [operational comparison](dominance.csv) flags nondominated policies separately by block, domain, recipient regime, gross or net benefit, and loss measure. A rival must be at least as good on both dimensions and strictly better on one. The lines join observed policies. They do not guarantee intermediate outcomes. [All policy means](policies.csv) include severe losses above two successes and the mean of the worst 77 of 1,536 seat outcomes including declined offers. A near-zero count can hide almost universal abstention. Joint selection can also shift who receives any opportunity.

The [oracle frontier](frontier.csv) gives exact limits for this additive model under each panel harm cap. Each person's highest gain also minimizes their chance of a negative expected change. With production available, zero harm is feasible at the maximum gain. Compulsory full courses make zero harm impossible in 26 and 36 fixed panels. Compare feasible counts before comparing conditional means. Mandatory sequence rows require an active start and permit returning to work halfway. Oracle results in other domains replay original choices. No claim of a universal frontier follows.

## Evidence and replay

[Methods by exposure](methods.csv) · [Individual comparisons](people.csv) · [Routes](routes.csv) · [Midpoint decisions](switching.csv) · [Ordered pairs](synergy.csv) · [Horizons](horizons.csv) · [Replay checks](replay.log)

Local UTC records on December 29, 2026 place protocol hashing at 12:20:44, initial and second decisions at 12:21:35 and 12:21:36, then accounting at 12:21:56 before scoring. These are local integrity records. The generator writes hidden keys alongside packets, so separation depends on code paths. No external timestamp authority or blinded human evaluator participated.

From workspace root run `shasum -a 256 -c OND-024/evidence.sha256` and `bash OND-024/replay.sh` with the local Python environment (NumPy 2.5.5). Replay uses a fresh directory and compares decision hashes, arrays, tables and SVG byte for byte. The secondary audit recomputes panel metrics from stored outcomes and checks joint maxima by enumerating all 220 recipient triples. It shares the simulator. Raw arrays remain local. Paper II is unchanged.

# OND-022 · The economics of self-fulfilling predictions

**A favorable reputation assigned by lottery increased what people could eventually do without help in this simulation. An evaluator seeing only the final result credited much of that advantage to ability at entry.** Even a complete record of assignments sometimes left the evaluator unable to distinguish two different histories.

[Paper III opening](../Paper-III/OPENING-v3.md) · [Frozen protocol](protocol.md) · [Forecast receipt](predictions.freeze) · [Primary contrasts](effects.csv) · [Human validation proposal](HUMAN-VALIDATION.md)

![Two participants with the same records but different skill trajectories](two-histories.svg)

The [illustrated pair](example.csv) was selected after scoring. Each received 40 assignments, no lessons, a high portable reputation, two levels of assistance and a public score of 23/24. Intermediate outcomes were hidden. Entry skill differed by 32 points. Acquired skill was the largest contribution for one, starting ability for the other. These two people come from different starting prototypes. The causal comparison below instead changes assignments within identical copies of one prototype.

## What reputation changed

Two independent blocks each use 192 prototypes with all 32 combinations randomly allocated to identical copies. Each of five environments reuses the same assignments and potential draws. This gives 6,144 careers per environment per block, with 192 independent sampling units. The factors are high or low initial reputation, eligibility for responsibility, instruction, visibility of outcomes and portability of the reputation record. Eligibility does not guarantee an assignment. The public exit assessment is compulsory even if all earlier scores were withheld.

In the primary population initial ability genuinely varies among .44, .60 and .76. Differences below compare high versus low reputation with all other factors matched. Values are percentage points unless specified.

| Outcome | Block 22001 | Block 22002 |
|---|---:|---:|
| Starting capability | 0 | 0 |
| Additional assignments out of 40 | 9.79 | 9.90 |
| Acquired capability | +2.98 | +3.10 |
| Temporary institutional assistance effect | +2.42 | +2.49 |
| Final test variation | −0.23 | −0.13 |
| Observed score | +5.17 | +5.46 |
| Evaluator's estimate of the starting gap from final score alone | +2.19 | +2.32 |
| Estimated starting gap with assignment and outcome history | +0.21 | +0.35 |

The randomized initial difference is exactly zero by design. The public-score-only evaluator attributed about 42% of the subsequent difference to initial ability. The full-history evaluator reduced that attribution. In the equal-start population, high reputation lifted unsupported exit skill by 3.49 and 3.38 points. Both the mixed and equal-start comparisons exceeded the registered one-point threshold.

**The gate was responsibility.** Where responsibility was withheld the causal effect on durable skill was zero in both blocks. With responsibility permitted, high reputation yielded 4.61/4.74 extra skill points when the record stayed behind and 7.32/7.67 when it traveled. Averaged over both eligibility states, portability amplified the reputation effect by 1.36/1.46 points, above the .5-point criterion. Credentials carry the assigned prior along with subsequent scores. This is a model of record transfer, not independent certification.

[Factor effects](factorial.csv) · [Eligibility and portability](gate.csv) · [All factorial cells](decomposition.csv) · [Evaluator credit by source](credit.csv)

## What evaluators could tell

The evaluator predicts four signed contributions to the public score relative to .60. Initial ability is entry probability minus .60. Acquisition is the change in unaided probability. Institutional advantage is the supported exit probability minus the unaided one. Variation is the final observed rate minus the supported probability. They sum exactly. Work-induced gains count as acquisition even if institutional decisions caused the work. Earlier lucky observations that yield later practice act through later skill. Only final sampling noise receives the variation label. The largest absolute contribution depends on the chosen .60 reference.

| Evidence | Mean absolute error per contribution, points | Largest source correct |
|---|---:|---:|
| E0 public score alone | 6.02 / 6.02 | 43.5% / 45.5% |
| E1 add receiving institution's entry and final reputation | 5.73 / 5.74 | 42.0% / 44.3% |
| E2 add randomized conditions | 4.96 / 4.96 | 56.2% / 56.4% |
| E3 add work, instruction and assistance counts | 4.67 / 4.70 | 57.3% / 57.3% |
| E4 add visible performance history | 4.91 / 5.09 | 55.4% / 52.3% |
| E5 full history plus 24 tests at each of three stages | 3.85 / 4.10 | 71.3% / 67.6% |
| E6 full history plus 72 repeats of supported exit | 4.27 / 4.48 | 64.1% / 63.1% |
| E7 public score and three 24-test panels, without history | 4.30 / 4.45 | 69.8% / 67.8% |
| E8 full history plus 96 tests per stage | 3.01 / 3.20 | 82.3% / 79.1% |

**None of the four registered evaluator improvements reached one full point of error reduction in both blocks.** E0 to E4 gained 1.11/.92 points. E4 to E5 gained 1.07/.99. At equal testing cost, spreading the tests across stages instead of repeating the supported exit gained .43/.38. Adding histories to independent tests gained .46/.35. Overall error and identification of the largest source are different endpoints. More history sometimes worsened predictions. The estimator optimizes squared error against noisy proxies, so a larger input set need not lower absolute error on new cases.

| True component | E4 absolute error, points | E5 absolute error, points | E5 recall when largest |
|---|---:|---:|---:|
| Initial |7.73 / 8.10|5.09 / 5.59|73.4% / 71.9%|
| Acquired |4.82 / 5.17|4.43 / 5.04|75.6% / 70.3%|
| Institutional |1.99 / 2.06|2.30 / 2.44|50.8% / 51.9%|
| Variation |5.12 / 5.04|3.56 / 3.33|57.9% / 49.3%|

[All evaluators and controls](metrics.csv) · [Error, bias and recall](sources.csv) · [Confusion counts](confusion.csv)

## Where attribution failed

* **Indistinguishable histories.** In the mixed population, exact matches on all ordinary records including schedules and visible outcomes contained conflicting dominant sources in 106 and 108 groups. A deterministic rule that must give the same answer to identical records must make at least 605/6,144 and 557/6,144 errors respectively on those samples. This is an empirical lower bound for those records, not a universal impossibility rate. [Collision counts](ambiguous.csv)
* **False credit.** When the simulator disabled durable learning, E5 still attributed an average gain of 5.04/4.31 points to learning. Disabling support still left estimated support uplift of 2.58/2.46 points. The evaluator was never told which environment generated a case.
* **Changed mechanisms.** When instruction could harm performance and support mattered less, E7 without history had lower error than E5 with history, 4.53/4.58 versus 5.00/5.08 points. History can mislead an evaluator calibrated on different returns to experience.
* **Mastery cutoff sensitivity.** In an exploratory analysis of public scores ≥75%, E5 correctly identified the stage at which 75% was first reached in 49.9/50.3% of cases. Of 3,867 already above that threshold at entry, 2,123 were called acquired. At 65%, the same error occurred for 98 of 4,360. The highest initial ability is .76, just above the first cutoff. The result illustrates sensitivity to placement of the threshold. Avoid interpreting it as a human misclassification rate. [Milestones](milestone.csv) · [Threshold sweep](thresholds.csv)

## Design boundaries and reproduction

The [generator](world.py) gives visible outcomes one vote each in the reputation record. At each institution a .65 reputation or random invitation unlocks an eligible job. Initial scores are 8/10 and 4/10. Without portability the new record starts at 6/10. Instruction gives ten lessons. Skill approaches .94 with individual learning multipliers. Ordinary gains are .017 per job and .044 per lesson times the remaining gap and multiplier. Temporary assistance depends on reputation and receiving-institution work. The changed environment replaces these weights with .045 and −.015, and lowers support intensity. No-learning and no-support conditions remove one mechanism each. Ability here means a simulated probability at assessment. Long-run retention was not tested.

The [evaluator](evaluator.py) is a separate program with shuffled rows and fixed access masks. It has no input from the scoring keys. The same author designed both programs. The blindness is procedural, without independent human adjudication. Calibration pools two disjoint seeds with 96 prototypes each across four environments. Proxy outcomes use independent 64-item samples at each stage. No true latent component or test-set target is used in fitting. The ordinary least squares model predicts three components and assigns the residual to variation. The equal-start control assigns all deviation to noise. Other controls assign all to entry or directly subtract three independent sample rates. Predictions can exceed physical bounds. Controls and fitted estimates share the same assessment horizon and have no decision authority. Testing cost is reported in items. Computation, labor and money are unpriced.

The [protocol digest](freeze) precedes simulation. An initial generator error occurred before forecasts when the separate proxy draw variable was missing. It was initialized and the original seeds rerun. The [forecast digest](predictions.freeze) precedes scoring. Test-side feature access is implemented in code, not OS isolation. Ties in the true largest component are excluded, prediction ties count as misses. Descriptive intervals use 1,000 paired bootstrap draws of entire prototypes. No multiplicity correction.

Run `bash OND-022/replay.sh` from the workspace root. [Replay receipt](replay.log) checks frozen digests, forecasts, private arrays, tables and figure. The [audit](audit.py) checks the closed-form learning trajectory for the original laws, public scores and matched cases. No human data, external actions or changes to Paper II. [Trilogy index](../TRILOGY-v2.md)

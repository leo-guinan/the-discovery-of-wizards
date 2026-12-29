# OND-020 · The economics of becoming

**A short memory helped the dispatcher catch a real improvement. It also made an ordinary streak look like a promotion.** Among specialists who improved independently, a rolling record identified 98.4% and 98.5% before the end of their simulated careers. Retaining every old evaluation identified 2.0% and 3.1%. Among people whose ability stayed low, the rolling policy nevertheless gave them about nine to ten live assignments per career.

[Design and stopping rule](protocol.md) · [Randomized contrasts](effects.csv) · [Policy accounts](outcomes.csv) · [Recognition and lifetime value](career.csv) · [Time windows](time.csv) · [Replay](replay.log)

This is a synthetic study for [Paper III](../Paper-III/OPENING.md). No people were assessed. The laws of learning, initial reputation, prices and thresholds are modeling choices. There is no historical estimate here of how frequently institutions miss human talent.

## Four different uses of a trial slot

Two seed blocks each contain 1,024 quartets of distinct teams. In each quartet we randomly assigned one team to each cell. All share a 192-round horizon. An incumbent with .78 success probability starts above the candidate's reputation of .60. Each team receives 48 randomly timed slots. Active slots displace one auxiliary task each. A diagnostic samples skill before practice. Only observed scores can change dispatch. Routine assignments supply no additional learning or labels. This separation is deliberately strict.

| | Performance observed | Performance unobserved |
|---|---|---|
| Practice permitted | Development and discovery | Hidden development |
| Practice withheld | Discovery of existing ability | Dormant potential |

![Net value compared with continuing to use the incumbent](value.svg)

The primary dispatcher starts with 32 observations' worth of old evidence. Once it has 12 fresh results it uses the latest 12 with a small prior. The table shows randomized differences in final skill averaged across observation conditions and expected net utility of both services versus keeping the incumbent. Values show block one / block two.

| Practice model | Final skill effect in percentage points | Net value of both | Discounted net value |
|---|---:|---:|---:|
| No learning | +0.46 / −0.88 | +2.67 / +2.77 | +0.83 / +0.90 |
| Diminishing returns | +21.23 / +20.14 | +45.14 / +45.34 | +24.28 / +24.30 |
| Negative transfer | −12.83 / −14.17 | −10.47 / −10.61 | −6.47 / −6.48 |
| Heterogeneous rates and ceilings | +11.09 / +10.12 | +24.13 / +23.70 | +12.62 / +12.37 |

Observation alone earned +4.25 / +5.00. With no learning it beats the combined service. Practice alone costs 5.28 and never changes dispatch because the model withholds every score. Its skill gain can be real in the simulation while its value to the dispatcher remains unrealized. All diminishing-return candidates eventually cross the bar under this particular dose. The other three environments relax that property.

**A shared cost can imitate synergy.** Purchasing both services uses one slot instead of two. The combination mechanically saves 48 × .08 = 3.84. The randomized net interaction with no learning was +3.70 / +3.05. Replaying all four conditions on each identical simulated team gives exactly +3.84. Subtracting this shared expense leaves paired interactions of 0 with no learning, +42.70 / +42.71 under diminishing returns, −13.83 / −14.09 under negative transfer, and +21.65 / +21.73 with heterogeneous rates. The paired check requires simulator access.

The no-learning final skill effect is exactly zero within team. Its randomized block-two estimate was −0.88 points and even the unadjusted descriptive interval narrowly excluded zero. This discrepancy is an example of chance imbalance among many comparisons. Intervals use 1,000 quartet resamples without multiplicity correction. No directional tests or pass counts were registered.

## An expertise change without an announcement

The clearest timing comparison uses observed diagnostics without practice and the subgroup whose ability improved externally. We report the null-law rows once because no-practice draws are identical across laws. Change dates were uniform from rounds 33 to 112 and hidden from dispatchers. The same 247 / 262 candidates face all four rules.

| Record used | Recognized | Mean wait among recognized | Net advantage over frozen with identical fees |
|---|---:|---:|---:|
| Frozen | 0 / 0 | Undefined | 0 / 0 |
| Cumulative | 5 / 8 | 116.0 / 123.5 | +0.27 / +0.10 |
| Rolling | 243 / 258 | 33.1 / 35.0 | +20.00 / +18.85 |
| Surprise reset | 244 / 256 | 29.7 / 30.0 | +21.90 / +20.97 |

Recognition means a live assignment while the candidate is better than the incumbent. It can occur during an already active assignment. A delay of zero means immediate use. The four unrecognized cases in each rolling block remain in the cost ledger. Among all improved candidates including unresolved cases, the rolling rule missed 34.1 / 35.7 competent rounds before first recognition. Later lapses raised total missed competent rounds to 49.2 / 49.6. Holding paid access fixed, carrying the full historical record cost 19.73 / 18.75 relative to rolling. The score's historical mass was deliberately heavy. These are policy differences, not pure causal costs of identity.

Among recognized candidates the expected gain from first recognition to career end averaged 21.27 / 19.90 before trial fees, or 10.73 / 9.92 discounted to the start. The policy-wide comparison against an incumbent buying no trials earned 15.20 / 14.05 after all charges, including pre-recognition errors. Conditioning on discovery selects more successful trajectories. Lifetime means this finite horizon only.

## The risk of erasing a reputation too soon

The reset detector reduces historical weight after six unexpected successes or three unexpected failures. It never sees the change date. In continuously low-skill teams it triggered 0.62 / 0.67 premature upward resets per career and displaced 16.0 / 19.0 live incumbent assignments with weaker decisions. Rolling displaced 9.2 / 9.9. Among initially strong candidates who became obsolete, reset kept the weaker candidate in charge for 42.8 / 41.6 rounds versus 22.7 / 22.0 for rolling. Across all paths with negative transfer, reset lost 13.62 / 14.18 net units. A faster response to improvement need not produce a better overall policy.

In the heterogeneous combined arm the rolling policy displaced 48 auxiliary tasks and 84.7 / 84.6 live assignments per team. Of the live reassignments 12.7 / 13.3 went to a weaker candidate. The routine-task break-even value was .583 / .574 per active slot after direct costs. The ledger values live decisions through their changed expected outcomes, so it does not charge displaced production twice.

## Accounting and verification

A correct decision earns one and a mistake loses two. Relative gross gain per routed case is three times the candidate's success probability minus three times .78. Lost gains value capable rounds missed by the rule. Harm values assignments below the threshold. Their sum with actual gross gain reconciles to the privilege of knowing current ability. Expected values, sampled outcomes and discounted expected values are separate columns. Dispatch rules share diagnostic access within each arm. Computation is unpriced and hardware costs are unknown. The model gives neither actor outside feedback, scarce processing nor competing team objectives.

The archive contains assignment draws, trial times, change dates, latent skills, released scores and dispatch paths. [Audit code](audit.py) reconstructs all randomized assignments, latent trajectories, realized and expected accounts, and cumulative and rolling choices. It checks 640 aggregate rows. Reset timing is reproduced by the study replay, without an independent implementation of the detector. Run `bash OND-020/replay.sh` from the workspace root. The protocol digest is local, without external timestamp attestation. [Paper II](../Paper-II/SCOPE.md) remains frozen through OND-018.

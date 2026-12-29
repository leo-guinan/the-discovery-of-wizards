# OND-025 · The Economics of Agency

**Who has the evidence and whose interests govern the decision are separate questions.** Under identical pooled evidence, personal priorities raised individual welfare and lowered collective production. Identical rules gave identical choices across authorities by construction. This simulator cannot measure intrinsic autonomy, motivation, trust or compliance effects.

## Matched evidence

Each block uses 1,024 independent synthetic people in all 128 environments. Paired 95% intervals average across environments within each person first. The unit of inference is a person, even though there are 262,144 person-environment combinations. Both blocks met the [prospective tradeoff criterion](protocol.md).

| Personal priorities minus institutional priorities | Block 1 | Block 2 |
|---|---:|---:|
| Welfare | +1.16 [1.07, 1.25] | +1.06 [.97, 1.15] |
| Production | −1.43 [−1.58, −1.29] | −1.41 [−1.54, −1.27] |

Institutional assignment maximizing personal welfare reproduced pooled individual choice exactly. Delegating the institutional rule reproduced institutional assignment exactly. Neither control establishes how real people respond to receiving authority.

## Eight regimes

Equal-weight means relative to working without an intervention. W is welfare after communication and privacy costs, P collective production, G developmental gain, H negative W, D negative G. Costs and outcomes are synthetic units per decision. Time is modeled rounds. One person bears communication charges. Production is gross. Privacy loss is separate in [summary.csv](summary.csv).

| Regime | W | P | G | H | D | Communication | Time |
|---|---:|---:|---:|---:|---:|---:|---:|
| Public assignment |1.59|1.35|2.00|23.4%|19.1%|0|1|
| All private signals, institutional rule |2.43|3.61|2.55|15.5%|11.8%|0|1|
| Voluntary disclosure |2.03|3.13|2.34|19.6%|14.5%|.126|2.34|
| Individual |3.37|.70|1.97|6.6%|19.1%|0|1|
| Individual with advice |3.40|1.58|2.25|6.9%|16.2%|.05|2|
| Institutional offer with veto |2.14|2.79|2.15|23.5%|12.3%|.053|2.10|
| Negotiated |2.03|2.97|2.47|21.5%|10.9%|.56|4|
| Future oracle |3.88|5.12|3.53|2.3%|.8%|0|0|

The oracle maximizes W + P and can accept individual harm. The negotiated arm has the lowest developmental harm among the seven non-oracle regimes but substantial welfare harm. A veto returns the person to production after paying communication costs. Even small charges can make a declined offer count as welfare harm. Relative to a site-only assignment, veto increased welfare harm incidence by 2.6 percentage points while reducing developmental harm by 3.7 points. The choice of harm measure matters.

## What each side knows

The six active options share a public forecast. Only the person observes their preferences and a noisy signal of fit. Only the institution observes local conditions. Full access gives both signals at zero cost as a privileged comparison. It does not reveal future shocks. Ordinary unilateral decisions cannot buy the missing signal. In an exploratory [price sensitivity](acquisition.csv), direct measurement quotes of .25, 1 and 4 face a budget of 1. The last is inaccessible in either direction. Quotes are assumptions applied after scoring, with no market or strategic price formation.

Holding the institutional rule fixed, adding personal evidence to site evidence raised average production by .71. Adding site evidence to personal evidence raised it by 1.09. Under personal priorities, adding site evidence raised welfare by .17 and production by 1.50. These are gross values before any purchase. A production benefit can accrue to someone other than the person paying for information.

Voluntary disclosure uses a forecast of personal benefit before seeing the site's signal. The institution uses site evidence even if the person withholds. Advice reveals the site's estimate for one recommended method. Veto accepts that offer or returns to work. Negotiation exchanges estimates on two proposals and maximizes the product of positive predicted personal and institutional surpluses. Both can decline. Costs are incurred even on disagreement. No manipulation or coercion is modeled.

## Environmental sensitivity

The following comparisons are descriptive averages over the other six factors.

- With low versus high self-signal noise, individual choice changed G relative to public assignment by +.29 versus −.35.
- Raising disclosure cost from .02 to .80 reduced voluntary disclosure's welfare advantage over site-only assignment from .29 to .04. Raising the privacy weight from .02 to 1.1 on individual sensitivities reduced it from .28 to .05.
- Raising institutional production weight from .50 to .95 increased the welfare advantage of personal priorities at equal information from .68 to 1.54. Changing preference alignment from partial agreement to conflict increased the production sacrifice from .15 to 2.69.
- With stable conditions, advice added .33 welfare and 1.52 production versus individual choice. When correlation between forecast and realized site conditions fell to .20, advice cost .27 welfare while adding .25 production. Agents did not update for drift.
- Tripling negative outcomes increased veto's mean welfare advantage over site-only assignment from .10 to .45. The underlying decisions stayed fixed. This tests consequences rather than anticipation of risk.

[Generator and rules](agency.py) use additive normal effects, a shrinkage estimate of fit (noise SD .35 or 2.4), and a personal preference term that enters production with coefficient .5 or −1. Outcomes and prices are illustrative. This is a new model with six exchangeable options. Its units differ from OND-024.

## OND-024 protection replication

**Point estimates reproduced. The joint confidence criterion did not pass.** Fresh populations of 4,096 twelve-person panels per block used the original fitted model and three recipients per panel. The sole tested cutoff subtracts .50 residual SD before permitting a return to work. The primary test required both lower bounds above 85% retention and 40% harm reduction in each block. Intervals use 2,000 paired panel resamples.

| Outcome | Block 1 | Block 2 |
|---|---:|---:|
| Gain retained |94.12% [93.50, 94.79]|94.39% [93.71, 95.05]|
| Reduction in people harmed |41.82% [39.33, 44.23]|44.39% [41.96, 46.68]|
| Trained per panel |2.43|2.42|
| Harm per trainee, before → after |13.33% → 9.57%|13.35% → 9.19%|
| Expected successes lost to negative effects |1.29 → .76|1.29 → .72|

At equal expected exposure, random deferral would have yielded 12.13 / 11.95 successes and .324 / .324 harms per panel. Targeted protection yielded 14.08 / 13.96 and .233 / .223. Selectivity contributed beyond the reduction in volume. A sensitivity refit of the screening model on a new randomized pilot retained 93.6% / 93.7% and reduced harms 43.1% / 45.4%. It kept the same recipient ranking and cannot replace the primary test.

[Replication code](replicate.py) reconstructs forecasts and diagonal outcomes separately and checks selected protected outcomes against OND-024. This is fresh sampling within the same response model. Independent human validation remains open.

## Evidence

[Protection intervals](protection.csv) · [Block means](means.csv) · [Paired contrasts](contrasts.csv) · [Factor breakdown](factors.csv) · [All cells](cells.csv) · [Replay](replay.log)

December 29, 2026 UTC local records place the protocol at 13:00:16, code hashes at 13:01:19 and agency decision hashes at 13:01:20 before scoring. Replication ran after protocol freeze and before the code snapshot. These are local records without external attestation. The oracle is evaluated at scoring. From workspace root run `shasum -a 256 -c OND-025/evidence.sha256` and `bash OND-025/replay.sh`. The replay uses the existing local environment, fresh output directory and byte comparisons. Historical files remain unchanged.

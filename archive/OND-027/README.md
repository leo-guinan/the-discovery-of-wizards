# OND-027 · The Economics of Being Known

**What an institution can do with evidence matters as much as how accurately it describes a person.** In stable, accurate environments with weak outside options, full visibility raised personal welfare by .41 under alignment. When the institution could charge individually targeted fees and the person had little bargaining power, full visibility cut welfare by 1.58 and raised receipts by .66. Under the latter conditions, disclosing verified capability alone raised welfare by .40 over privacy.

These are synthetic units. All eight [prospective tests](protocol.md) cleared their conditional thresholds. The mechanisms were deliberately constructed to span favorable and adverse cases. In particular, the result for withholding **accurate history** weakens substantially for accurate current information.

## Architecture comparison

Two matched settings with high accuracy, stable fit and low outside options. Conflict columns use weak bargaining. Each row averages both independent blocks, dates and enforcement settings. W is individual welfare after fees. P includes physical output in outside work. R is institutional receipts after disclosure costs. Loss is the fraction worse off than under private matching on the same draw. Fields are readable personal fields per date, a proxy for exposure. No combined ranking.

| Architecture | Aligned W | Conflict W | Conflict P | Conflict R | Conflict loss | Conflict fields |
|---|---:|---:|---:|---:|---:|---:|
| A1 Full visibility |2.51|.52|1.64|2.76|85.8%|12|
| A2 Privacy |2.10|2.10|2.10|2.10|0%|0|
| A3 Voluntary |2.40|1.95|2.15|2.33|12.9%|1.64|
| A4 Relevant evidence |2.35|2.35|2.35|2.32|5.4%|2|
| A5 Verified capability |2.50|2.50|2.50|2.38|2.9%|4|
| A6 Purpose restriction |2.51|1.61|2.12|2.47|40.2%|7.63|
| A7 Expiry and revocation |2.35|1.34|1.91|2.32|41.7%|5.90|
| A8 Reciprocal |2.55|.79|1.71|2.58|82.7%|12|

[Scenario means](overview.csv) · [Every cell](cells.csv) · [Confidence intervals](tests.csv) · [Secondary contrasts](secondary.csv)

## Eight questions

1. **Visibility.** In the aligned setting, full access gained .404 / .412 over privacy across blocks. Increasing signal noise reversed the pooled advantage to −.146. Even favorable mean effects concealed a 2.5% loss incidence.
2. **Exploitation.** With conflict and weak bargaining, full visibility raised R by .688 / .634 while reducing W by 1.580 / 1.572. Output fell too. The institution can choose a higher-fee match and the participant initially sees only an expected charge.
3. **Selectivity.** Verified capability preserved about 98% of the aligned production improvement using four fields instead of twelve. The matched-vintage control using rounded historical capability yielded 2.50 too. Verification costs .12 and reveals no fee-targeting fields by assumption. This mechanism presumes trustworthy certification. Field count does not measure inferential privacy or reidentification risk.
4. **Reciprocity.** Revealing local conditions and actual terms before acceptance recovered .276 / .262 W with identical offers. Participants could refuse but could not demand another offer. Most of the conflict loss remained.
5. **Expiration.** In aligned, accurate environments with strong enforcement, expiry gained .547 / .555 at the second date after fit reversed. With stable fit, continued access gained .263 / .288. Reversal is intentionally severe. Two dates cannot identify an optimal retention period.
6. **Bargaining.** A stronger alternative improved the effect of visibility relative to privacy by 1.104 / 1.119, still leaving a mean disadvantage of .46. Independently, stronger bargaining reduced fee exposure and shifted the visibility effect from −1.576 to +.037 at low alternatives.
7. **Enforcement.** Under conflict, stronger controls prevented .812 / .788 unauthorized accesses per person-date and raised W by .503 / .490. Incremental cost was .296 / .305 per prevented access. This is arithmetic under assumed prices and compliance rates. It is not an empirical enforcement cost estimate.
8. **Concealment.** At date two after reversal, 99.8% / 100.0% (rounded) withheld high-quality historical records in conflict. Relative to mandatory historical disclosure, withholders gained .966 / .976 W and .765 / .781 P. R rose .839 / .867 too. Near-universal withholding limits inference about who selectively benefits.

**Freshness check, exploratory.** Comparing the same withholders to mandatory disclosure of equally precise current evidence, W still gained .528 / .486. P gained .076 [.037, .116] / .032 [−.011, .074]. R fell .264 / .331. The joint result did not survive this stronger comparison. Avoiding obsolete matching explains much of the original benefit.

## Selection, distortion and universal gains

- In the favorable setting, 44.2% disclosed voluntarily. Their mean underlying fit on the public favorite was −.65 versus +.50 for silent participants. People with a poor default match had more reason to reveal alternatives. A separate 4,096-person pilot estimated fit among silent participants by public option rank. Using that inference raised mean W by .054 versus ignoring silence. The direction of selection depends on what the institution already knows. No equilibrium response to its inference was modeled.
- In a separate same-field comparison under conflict after reversal, adding two units to the submitted score for the same favorite lowered W and P by .128 / .106. This is imposed exaggeration. The broader misleading arm also allows an extra favored option, so its field counter is not a reliable exposure estimate.
- Exact shared payoffs, perfect observation and a safe fallback made everyone weakly better off in the [positive control](control.csv). Of 2,048 people, 1,216 improved strictly. A second constructed control gave every participant a hidden specialty worth more than the public favorite's lead. Every person and corresponding institution gained strictly by construction. Neither guarantee applies to the main model.

## How the simulation works

Seeds 27101 and 27102 each supply 1,024 people facing four options over two dates. All policies see the same underlying draws. The 64 cells cross alignment, signal error SD .15 or 2, bargaining (full or 20% fee schedule), outside output 0 or 1.8, stable or sign-reversed personal fit, and weak or strong controls. Intervals average repeated observations within person first. They are marginal normal approximations, including for ratios, without multiplicity adjustment or pilot refitting.

Public context and local conditions combine with fit to produce output. Individual and institutional payoffs both reference output. They are separate accounting views. A fee transfers value to the institution. Public-only matching still uses the institution's own local knowledge. Complete access covers the personal record, without foresight. The fee schedule is an imposed opportunity for targeted pricing. The institution uses a simple forecast without optimizing acceptance probability. Alternative work generates no institutional receipt.

Voluntary disclosure compares a predicted match with the default and outside work. The .08 hurdle also enters institutional processing cost. A4 supplies a favorite identifier and score. A5 supplies four rounded current scores. A6 permits matching but blocks the extra eight fields unless access leaks. A7 assumes an entrusted record, revocation at the first date and automatic expiry at the second. Leaks can bypass either. Control cost rises from .03 to .27 as leak probability falls from .85 to .05. A8 grants both parties decision-relevant information. The individual sees site quality and actual terms, including fees. No intrinsic privacy utility, irreversible copying, independent enforcement market or human behavior has been measured.

## Reproduction

[Decision rules](model.py) · [Scoring](score.py) · [Accounting checks](check.py) · [Replay log](replay.log)

Local UTC records on December 29, 2026 place protocol hashing at 14:33:10, corrected executable code at 14:34:18 and decision hashes at 14:34:20 before scoring. A syntax error was corrected before the first draws. Records are local integrity checks without external attestation. From workspace root run `bash OND-027/replay.sh` and `shasum -a 256 -c OND-027/evidence.sha256`. The check recomputes all cell W, P and R from stored actions, verifies identical reciprocal offers, and replay compares arrays and tables byte for byte.

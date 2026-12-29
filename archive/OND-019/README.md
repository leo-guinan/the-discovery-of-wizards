# OND-019 · The economics of opportunity

**Two bottlenecks kept new specialists invisible in OND-018.** They rarely received a trial in the right context, and their old evaluations continued to outweigh new successes. In the new simulation, regular trials and a lighter historical prior together restored discovery. Trial scheduling alone did not reliably beat random exploration by the specified margin.

This study begins the next paper. [Paper II scope](../Paper-II/SCOPE.md) ends at OND-018. [Protocol](protocol.md) · [Effects and paired intervals](effects.csv) · [Policy ledger](ledger.csv) · [Timing](lags.csv) · [Replay](replay.log)

## Historical diagnosis

The [independent audit](audit/README.md) reproduced 344,064 choices. Effective purchases yielded 1.94 and 1.91 relevant extra labels per panel-context. Those reports were over 98% correct. A median specialist would have needed 16 consecutive successes to reach an illustrative .80 rating. Routing actually used relative rank. OND-018 applied each immediate label after the next choice. The [timing qualification](../Paper-II/AUDIT-NOTE.md) is recorded for manuscript review.

Spreading the old budget evenly barely changed late assignment, from .49/1.35% to .52/1.50%. Keeping the random purchase clocks and resetting historical estimates at the known switch raised it to 70.49/71.35%. The reset used privileged timing. The audit cannot establish that a system would detect the switch itself.

## Frozen comparisons

Two independent blocks of 64 panels, four contexts each. The paired bootstrap resamples panels, keeping contexts and policies together. Both point estimates must pass. Intervals are descriptive. Six criteria passed.

| Comparison | 19001 | 19002 | Requirement | Result |
|---|---:|---:|---:|---|
| H1 scheduled vs random discovery by 48 |+8.98 pp|+3.91 pp|≥5 pp|Missed|
| H2 contextual vs global late accuracy |+16.59 pp|+17.38 pp|≥8 pp|Met|
| H3 delay from full historical weight |+48.48|+49.47|≥3 rounds|Met|
| H4 uncertainty vs immediate ranking, late accuracy |+7.15 pp|+7.87 pp|≥3 pp|Met|
| H5 Combine vs selected-only discovery by 96 |+62.89 pp|+72.66 pp|≥15 pp|Met|
| H6 recruitment gain per decision |+.439|+.407|≥.05|Met|
| H7 two changes, cumulative utility per context |+16.12|+17.55|≥1|Met|
| H8 stable accuracy lost |1.265 pp|1.563 pp|≤1.5 pp|Missed|
| H8 rotation discovery |100%|100%|≥60%|Met|

**The strongest qualifications concern access.** A8 buys independent challenges of underobserved participants. In an [exploratory replay](secondary.csv) using the same scheduling algorithm with ordinary measurements, accuracy after rotation changed from .8954 to .8939 and from .8917 to .8921. The observed A8 advantage over selected-only feedback mainly reflects extra opportunities in this comparison. Both instruments draw from the same competence distribution. Later choices can diverge.

[Recruitment](recruit.csv) uses a known generalist plus one peer. Switching on disagreement in a binary task amounts to accepting the peer. Ranking on covered generalist misses beats global ranking but earns .635/.595 against .847/.839 for simply choosing the most accurate peer within context. A separate advantage for complementarity scoring is unproven.

## Where buying opportunities pays

Mean net utility per decision across both blocks, including observations, evaluations and modeled processing. All changes happen in synthetic environments. Varying participation changes potential future performance in the practice treatment described below.

| Environment | Frozen A0 | Selected A1 | Random A2 | Scheduled A3 | Uncertainty A4 | Combine A8 | Adaptive A9 | Full A10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Stable |.874|.822|.769|.769|.750|.765|.763|.597|
| New specialty |−.592|.299|.594|.609|.632|.630|.635|.525|
| Two changes |−.592|.248|.409|.423|.440|.488|.502|.459|
| Independent practice |−.228|.386|.572|.587|.590|.617|.633|.525|
| Inactivity decay |.874|.790|.742|.724|.689|.704|.706|.597|
| Misleading early evaluations |−.592|.199|.301|.261|.188|.414|.384|.494|

A3 spends 1.632 additional units per context over 96 rounds. After rotation its mean capped discovery time was 27.32/26.45 rounds. Of 256 capabilities per block, 255/256 were selected after discovery and 255/255 sustained four consecutive uses. Selection normally follows leadership by one round because dispatch is greedy. The primary discovery endpoint requires only one measured lead and can overstate durable use. A9 found every specialist yet assigned only about 87% of late decisions correctly. Full feedback earned most under misleading labels. Frozen dispatch earned most when historical specialists stayed strong.

## Measuring versus creating ability

In the [factorial simulation](production.csv), a potential specialist becomes excellent after five participations in the right context. Ordinary dispatch always counts. Independently vary whether extra trials count as practice and whether they provide evaluation feedback. The analyst knows the potential specialty. The policy sees anonymous slots and their past estimates.

| Extra trials count as practice | Extra outcomes visible | Competent by final round, blocks 1 / 2 | Late specialist use, blocks 1 / 2 |
|---|---|---:|---:|
| No | No |11.7% / 6.6%|8.5% / 4.2%|
| No | Yes |10.9% / 16.8%|6.8% / 10.8%|
| Yes | No |100% / 100%|22.8% / 13.5%|
| Yes | Yes |100% / 100%|39.2% / 52.7%|

Here practice causes mastery by construction. With feedback withheld, opportunities can still change later ability. With practice disabled, feedback can still alter who receives ordinary assignments. These are total effects of policy switches in a feedback loop. They do not estimate human learning rates. In the [additional participation comparison](secondary_ledger.csv), A9 reached 74–76% late specialist use while A3 reached 39–53%.

## Methods and evidence map

Seven participants retain stable anonymous slots in each panel. Three generalists have .80/.76/.72 accuracy. Four specialists achieve .97 in their current niche and .48 elsewhere. History contains 32 cases per context. Most policies compress historical mass to three observations while keeping the empirical fraction. Each fresh evaluation discounts that cell's previous counts by .8. Symmetric half-counts smooth the ranking. New evaluations affect the next round. Context rounds are simultaneous. A new specialist replaces the old one after history, with a second change in round 49 for the twice arm. Independent practice shifts skill in round 25. Inactivity removes skill after eight unassessed rounds until the next assessment. Misleading evaluations mark the new specialist's first three assessed performances wrong while execution scores retain underlying correctness.

A0 freezes the historical context leader. A1 updates only dispatched reports. A2 samples uniformly from other slots. A3 rotates across slots with a randomized start and skips the incumbent. It need not give exactly equal counts. A4 uses a smoothed variance score. A5 prioritizes age. A6 repeats a challenge target for eight rounds per context. A7 uses recorded repairs of dispatch errors divided by follow-up exposure. A8 breaks minimum-exposure ties randomly and uses a fresh challenge. A9 combines accuracy, uncertainty bonus and age. A10 observes all peers and stores one placeholder challenger index, with full participation reconstructed from dispatch. Global pooling, full prior mass, greedy challenge and trusting a random dissenter are controls. Disagreement control scores the challenger on probe rounds while dispatch metrics retain the initial selection.

[Opportunity accounts](opportunities.csv) separate concentration of extra probes from dispatch concentration. HHI sums squared shares within context. The ledger reports promotion and incorrect promotion rates per round, exclusions of a competent target and expected accuracy forgone against the current best. Timing starts from acquisition and includes the discovery round. Misses are capped at epoch end. Other delays condition on the observed transition. In decay, skill can lapse and return, so first discovery is not a lifetime guarantee.

**Capability accounting.** Common contexts, starting histories, scoring, available identities, 96-round horizon and decision authority. A2–A9 receive 48 extra trials per context at matched prices. One report costs .02, one assessment .01 and two processing units .004. Historical acquisition is sunk. Processing is a common charge, not CPU measurement. Observation limits halve purchases and slow the schedule. Evaluation limits retain purchases and suppress alternate labels. Processing limits skip alternate opportunities while advancing the original clock. A3 late accuracy stayed within .941–.950 across caps. A0/A1 and full feedback are separately priced references. Simulation has no human performance observations.

Run `bash OND-019/replay.sh` from the workspace root. It checks the scope freeze, historical replay, all tables and private arrays. The independent accounting pass reconciles 6,242,304 policy decisions including repeated counterfactuals. Local timestamps and hashes do not provide external attestation. See [VQC-019](../VQC-019/README.md) and [FR-019](../FR-019/README.md) for the separate applications.

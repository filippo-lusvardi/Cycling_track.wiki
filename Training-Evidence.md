# Training Evidence

The research behind the workout suggestions (`src/lib/suggest.ts`) and the [[Training Plan]] (`src/lib/plan/`). Code comments tag each rule E, I or C as below.


Research done 2026-11-05 for `src/lib/suggest.ts`. Studies are never cited inside the app.

**Rule tags:** **E** evidence, **I** inference from evidence, **C** coaching convention. Conventions are fine to keep and to change; they just shouldn't be mistaken for findings.

**Source tags:** **[read]** the paper or its abstract page was opened. **[summary]** seen only as a search summary or secondary source: check before quoting. Most of the literature here was blocked or abstract-only, so treat exact numbers tagged [summary] as provisional.

## The overall picture

There is no secret best formula. Polarized and pyramidal don't reliably differ in performance, no VO2max format clearly wins, and composite readiness scores are unvalidated. The gains available to an engine like this come from avoiding known mistakes: too many hard days, tapers without intensity, a run far beyond the recent longest, and a good average hiding a person who feels bad.

## 1. Intensity distribution

| Finding | Source | Trust |
|---|---|---|
| POL vs PYR: VO2max SMD −0.06, time trial −0.05 (p=0.34). Recreational leaned PYR, competitive POL; interaction −0.63, neither arm significant. VO2 change didn't predict TT change. 13 studies, n=348 | [Rosenblat 2025](https://doi.org/10.1007/s40279-024-02149-3) | read in part |
| POL vs all: VO2peak SMD 0.24, TT −0.01. Larger in highly trained and short programmes, not separable. 17 studies, n=437 | [Oliveira 2024](https://pmc.ncbi.nlm.nih.gov/articles/PMC11329428/) | read |
| Recreational runners, conflicting: POL equal to threshold with 17% less time (n=38), POL better than between-thresholds (n=30, later reclassified as pyramidal) | [Festa 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7739641/), [Muñoz 2014](https://www.pubmed.gov/23752040/) | summary |
| Pyramidal and polarized beat threshold-dominant in runners | [IJSPP 2018 review](https://pubmed.ncbi.nlm.nih.gov/29182410/) | summary |

**For the engine:** no 80/20 target. Percentages behave badly at low volume, where one session moves the share a lot. Count hard sessions instead (I).

## 2. Hard sessions per week and spacing

| Finding | Source | Trust |
|---|---|---|
| 3 sessions/week largest VO2max effect, but only one study above 3. 51 studies, n=1,261 | [Network meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12218014/) | summary |
| 1, 2 or 3 sessions of 4×4: no clear gain from 3. Recreational runners, n=26 | [Exploratory trial](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12451023/) | summary |
| 2 to 3 sessions did not significantly change VO2max, 6 weeks | [2026 study](https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2026.1855612/full) | summary |
| Autonomic recovery: up to 24 h after low intensity, 24–48 h after threshold, at least 48 h after high intensity | [Stanley 2013](https://doi.org/10.1007/s40279-013-0083-4) | summary |
| HRV recovery within hours in the highly trained; 4 h measured only | [Seiler 2007](https://pubmed.ncbi.nlm.nih.gov/17762370/) | summary |
| 3 HIT/week on consecutive vs non-consecutive days: no group difference. n=15, too small for equivalence | [Gross 2007](https://sponet.de/sponet/Record/4013327) | read (abstract) |
| Peripheral fatigue resolved at 48 h, not 24 h; sprint performance unchanged. n=10, repeated sprints | [Milioni 2021](https://pubmed.ncbi.nlm.nih.gov/33300757/) | summary |
| Two-a-days: no performance advantage in trained athletes; high-intensity capacity compromised. n=14 | [Yeo 2008](https://research-repository.rmit.edu.au/articles/journal_contribution/Skeletal_muscle_adaptation_and_performance_responses_to_once_a_day_versus_twice_every_second_day_endurance_training_regimens/27427350) | summary |

**For the engine:** 2 hard sessions as the default (I). No hard days side by side is a convention (C), so typing a kind still overrides it. The "48-hour rule" isn't a tested adaptation finding.

## 3. Readiness

| Finding | Source | Trust |
|---|---|---|
| Subjective measures track load better than objective ones and generally don't correlate with them. 56 studies | [Saw 2016](https://bjsm.bmj.com/content/50/5/281) | summary |
| HRV-guided vs predefined: performance g=0.079 (p=0.597), VO2peak g=0.171, submaximal g=0.296, fewer non-responders | [Düking 2021](https://doi.org/10.1016/j.jsams.2021.04.012) | summary |
| HRV-guided vs predefined: VO2max SMD 0.13, performance SMD 0.20, both non-significant. 8 studies, n=199 | [Manresa-Rocamora 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8507742/) | read |
| Runners: 3000 m +2.1% vs +1.1% with 13.2 vs 17.7 moderate and hard sessions. n=40 | [Vesterinen 2016](https://pubmed.ncbi.nlm.nih.gov/26909534/) | summary |
| 10 km −6.2% vs −2.9%, fewer low responders. n=30, some industry funding | [Nuuttila 2022](https://jyx.jyu.fi/jyx/Record/jyx_123456789_83277) | summary |
| 7-day mean RMSSD CV 6.7% vs 14.5% for single days | [JYU thesis](https://jyx.jyu.fi/dspace/bitstream/handle/123456789/45036/URN:NBN:fi:jyu-201501081048.pdf;sequence=1) | summary |
| HRV can also rise in overreaching, so high isn't necessarily fresh | [Bellenger 2016](https://doi.org/10.1007/s40279-016-0484-2) | summary |
| Sleep deprivation: endurance performance SMD −0.52 | [Meta-analysis](https://lida.sport-iat.de/ta/Record/4082963?lng=en) | summary |
| Vendor analysis: Garmin readiness vs run efficiency, median r=0.056. Not peer-reviewed | [Gneta](https://www.gneta.app/research/training-readiness) | read |

**No validated composite score against endurance session performance was found.** Any "predicts today's performance" claim would be unsupported, so the app shouldn't make one.

**For the engine:** feel as its own gate so an average can't hide it (E/I). A week of low HRV with low feel steps down (E/I). High HRV gives no bonus (E, weak). HRV band width is a parameter: "mean ± 0.5 SD" is widely repeated but wasn't traced to a primary source. Resting HR isn't needed by any of these rules.

## 4. Interval formats

| Finding | Source | Trust |
|---|---|---|
| 30/15 vs 4×5, trained cyclists, 10 weeks: VO2max +8.7% vs +2.6%. n=9 vs 7 | [Rønnestad 2015](https://zendy.io/title/10.1111/sms.12165) | summary |
| Same comparison, elite, effort-matched: VO2max no different; 20-min power +4.7% vs −1.4% | [Rønnestad 2020](https://zendy.io/title/10.1111/sms.13627) | summary |
| Short intervals' extra time above 90% VO2max held at fixed intensity, not when self-paced | [Appelhans et al.](https://lida.sport-iat.de/ta/Record/4039650?lng=de) | summary |
| Elite HIIT, 34 studies: VO2max +7.7% in males, TT +2.8% to +5.3%. More anaerobic formats cost about 2.6% of VO2max gain. About 5 more weeks added 1.2% | [Wiesinger 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11739151/) | read in part |
| Largest VO2max gains with intervals ≥2 min, ≥15 min per session, 4–12 weeks; mostly non-athletes. 53 RCTs | [Wen 2019](https://pubmed.ncbi.nlm.nih.gov/30733142/) | summary |
| Equal load, three orders of 4×16, 4×8, 4×4: no real difference. 63 cyclists, 12 weeks | [Sylta 2016](https://ntnuopen.ntnu.no/ntnu-xmlui/handle/11250/2444540) | summary |
| Sweet spot: no controlled trial found, one search only; definitions disagree | [84–97%](https://www.bicycle-guider.com/cycling-advice/sweetspot-vs-threshold/), [88–94%](https://roadmancycling.com/blog/sweet-spot-vs-threshold-vs-polarised-comparison) | C |
| Double threshold: descriptive of world-class runners, not an intervention | [Casado 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10000870/) | read |
| Low cadence: mixed, leaning weak. n=16 helped; n=22 at 40 rpm no effect; n=27 squats helped where torque training didn't | [Whitty 2016](https://acuresearchbank.acu.edu.au/item/88z76/the-effect-of-low-vs-high-cadence-interval-training-on-the-freely-chosen-cadence-and-performance-in-endurance-trained-cyclists), [Frontiers 2014](https://www.frontiersin.org/articles/10.3389/fphys.2014.00034/text), [de Pablos 2025](https://portalinvestigacion.um.es/documentos/692b445e8eb7037baf02a169) | summary |

**For the engine:** aerobic formats are interchangeable, so rotate rather than rank (E). Sweet spot isn't the main pick when threshold fits (C). Low cadence is variety only (E, weak). Gains flatten after 5–6 weeks, so vary after that (E, moderate).

## 5. Tapering

| Finding | Source | Trust |
|---|---|---|
| Intensity kept SMD −0.55 vs reduced +0.25. 8–14 days −1.47 (n=18), ≤7 days −0.36, ≥22 days +0.69. Volume cut 41–60% −0.77. Only duration differed significantly between subgroups. 14 studies, 174 athletes | [Wang 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10171681/) | read |
| About 2 weeks, 41–60% volume cut, intensity and frequency unchanged | [Bosquet 2007](https://coachsci.sdsu.edu/csa/vol131/bosquet.htm) | summary |
| Marathon: strict 3-week taper 2.6% faster than relaxed 1-week; 4 weeks adds nothing. 158,117 runners, observational | [Smyth & Lawlor 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8506252) | read |

**For the engine:** keep intensity, cut volume to about half, taper 8–14 days; marathons from about 3 weeks.

## 6. Load and injury

| Finding | Source | Trust |
|---|---|---|
| Run over the 30-day longest: >10–30% HRR 1.64 (1.31–2.05), >30–100% 1.52 (1.16–2.00), >100% 2.28 (1.50–3.48). ACWR and week-to-week ratios not harmful. 5,205 runners, 588,071 sessions, observational, self-reported, distance only | [Frandsen 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12421110) | read |
| ACWR: statistical flaws and no causal support | [Impellizzeri 2020](https://opus.lib.uts.edu.au/handle/10453/141898), [Wang 2020](https://read.qxmd.com/read/32125672/analyzing-activity-and-injury-lessons-learned-from-the-acute-chronic-workload-ratio) | summary |
| CTL ramp limits: no peer-reviewed validation found | [Example blog](https://ctyeh.com/articles/15427) | C |
| Fatigue: power fell 10–20% after 2.5–15 kJ/kg of high-intensity work; intensity matters, not only kJ | [2025 review](https://pmc.ncbi.nlm.nih.gov/articles/PMC12881052/) | summary |

**For the engine:** runners get a single-session cap at 1.10× the 30-day longest, with rides excluded. No equivalent exists for cycling, so none is applied. A floor is needed for very short baselines (C). The load ratio doesn't gate suggestions.

**Hard rides by work:** a ride counts as hard from 30 kJ/kg of total work (I/C), the threshold Durability already uses, near the 40 kJ/kg where a [pro field study](https://lida.sport-iat.de/ta/Record/4079340?lng=en) saw 20-minute power impaired. The review's 2.5–15 kJ/kg is high-intensity work: as total work, 15 kJ/kg would mark an ordinary 90-minute ride as hard, so it isn't used.

## 7. Individualization

| Finding | Source | Trust |
|---|---|---|
| No trial found showing that training a curve's weak part beats general training | [Power-profile review](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8783871/) | summary |
| Thresholds classify intensity better than %max anchors, most above CP; long-term benefit less certain | [Muniz-Pumares & Meyler 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC11868013/), [Jamnick 2020](https://pubmed.ncbi.nlm.nih.gov/32729096/) | read / summary |
| FTP and CP correlate (r=0.969) but aren't interchangeable; −19 to +33 W limits of agreement | [Karsten 2021](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7862708/) | summary |
| Non-response disappeared with more sessions, untrained men. "Non-responder" mostly conflates noise and dose | [Montero & Lundby 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5451738), [Atkinson & Batterham 2015](https://research.tees.ac.uk/en/publications/true-and-false-interindividual-differences-in-the-physiological-r-3/) | read / summary |
| Endurance maintained for up to 15 weeks with 2 sessions/week at preserved intensity | [Spiering 2021](https://pubmed.ncbi.nlm.nih.gov/33629972/) | summary |
| Masters: age effect on recovery may be smaller than assumed; intensity limits decline | [Hottenrott 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8822894/), [Lepers & Stapley 2016](https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2016.00613/pdf) | read / summary |
| Menstrual-cycle effects trivial (ES 0.01–0.14), general recommendations "could and should not be made", calendar estimates inaccurate | [Colenso-Semple 2023](https://www.frontiersin.org/articles/10.3389/fspor.2023.1054542) citing McNulty 2020 | read |

**For the engine:** curve gaps are a tie-breaker at most, and anaerobic focus takes at most one session a week. No age or sex rule.

## 8. Strength (not built yet)

Heavy strength improves running economy (ES −0.27, combined −0.43, [Llanos-Lagos 2024](https://repository.essex.ac.uk/37272/), n=652) and fatigued cycling and running power ([Vikmoen 2017](https://pmc.ncbi.nlm.nih.gov/articles/PMC5350167), n=19 women, 2/week). The "one third of injuries" figure ([Lauersen 2014](https://bjsm.bmj.com/content/48/11/871)) is mostly team and mixed sports, and runner trials are mixed. The library has no strength sessions, so this is a possible next step.

## 9. The training plan (`src/lib/plan`)

Researched 2026-11-05. The closest evidence is one trial in runners, and no trial covers this exact set of rules. So the plan's value is avoiding known mistakes while listening to the rider, and it mustn't promise faster gains.

| Finding | Source | Trust |
|---|---|---|
| Block vs traditional, load-matched, trained cyclists, 12 weeks: no performance difference. 5-min TT +9%, 40-min TT +8% in both. Both had a recovery week every 4th. One rider left the block group because of the load. n=26 analysed | [Almquist 2022](https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2022.837634/full) | read |
| Block vs traditional meta-analysis favours blocks on VO2max and Wmax, but small low-quality studies (PEDro 3.7/10) | [Mølmen 2019](https://pubmed.ncbi.nlm.nih.gov/31802956) | summary |
| Individualized vs predefined, recreational runners: load reviewed Mon and Thu, next 3–4 days raised, held or lowered. Raise 5%, lower 25%. Held 55%, raised 35%, lowered 10% of the time. 10 km −6.2% vs −2.9%. HRV band: 4-week mean ±0.5 SD. After a recovery block, back to the previous level. n=30 analysed. The figure mapping markers to decisions wasn't readable, so our mapping is our own | [Nuuttila 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9473708) | read (first 40%) |
| Well-trained, about 25 vs 47 years: no difference in recovery after Wingate sprints. Says little about 60+ or about weeks of training | [Hottenrott 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8822894/) | read |
| Forum discussion that prompted the plan: Form math is age-blind, LLMs agreed with a deliberately bad plan. Opinion, no studies | [intervals.icu forum](https://forum.intervals.icu/t/ai-generated-plans-and-and-age/130374) | read |

**Rules and their tags:**

| Rule | Tag |
|---|---|
| Traditional weeks, no blocks: no reliable performance difference, simpler, kinder to someone with a job | I |
| At most 2 hard sessions a week, counted rather than as a percentage (sections 1 and 2) | I |
| Review twice a week; raise 5%, lower 25%; back to the previous level after recovery | E, from one trial in runners |
| Feedback decides first, HRV only holds or lowers (section 3) | E/I |
| Missing data never raises load | C |
| What triggers each result: couldn't finish, 2 "harder" in a row, 3 low mornings of 4, 90% done | C |
| Recovery every 4th week: 2 lowers in a cycle make it every 3rd with a wider gap between hard days, and 2 clean cycles undo that | C |
| No age input: the recovery rhythm is learned from feedback instead | I |
| Recovery week −35%, taper −50% with intensity kept (section 5), "stay healthy" −40% (section 7) | C, E for the taper |
| Growth at most 10% over the last build week | C |
| Long ride at most 40% of the week and 1.15× your recent longest | C |
| Phases at 14 and 6 weeks before a race | C |
| Starting doses by hours a week | C |

**Comparing a ride with its workout:** other tools score the whole ride. TrainingPeaks colours completed against planned TSS, duration or distance, green within about ±20% ([help](https://help.trainingpeaks.com/hc/en-us/articles/204861204)). intervals.icu's compliance is load against planned load, with no interval-level score ([forum](https://forum.intervals.icu/t/compliance-activity-field/47805)). Garmin has a 0–100 execution score whose method wasn't read ([manual](https://www8.garmin.com/manuals/webhelp/GUID-B613EA0B-EFB7-451C-BA10-DB9EE5A990BF/EN-US/GUID-FD71D73A-C744-4779-A6C3-2FA9AB89B228.html)). No study of how to weigh a rating against execution was found, so `plan/execution.ts` is our own (C): best non-overlapping stretch for each work step, over above 105%, under below 92%. A "too hard" ridden over target doesn't count, and "fine" ridden under target doesn't raise.

**What to do with this:** the plan logs each proposal and its result, so these conventions can be tuned on what actually happens.

## 10. A season's volume

No study sets a volume progression for amateur cyclists, so nothing here is proven. What the sources do is bound the numbers. Read directly means the relevant text was read; summary means only an abstract or search summary.

| Finding | Source | Read |
|---|---|---|
| Trained cyclists, about 7 h a week before: 7.5–8 h a week for 12 weeks in 3+1 cycles, on average +43 ± 89% over their habitual load. 40-min TT +8 ± 9%. One rider left the block group because of the load. Under 85% of sessions counted as insufficient compliance. No week-to-week percentage is given | [Almquist 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8921659/) | read, first 40% verbatim |
| Novice runners, n=532: about 10% a week vs about 24% a week, injuries about equal (20.8% vs 20.3%). Runners, not cyclists, and the two arms took different times to reach the same load | Buist 2008, via [a review](https://www.researchgate.net/publication/329430308_IS_THERE_EVIDENCE_FOR_AN_ASSOCIATION_BETWEEN_CHANGES_IN_TRAINING_LOAD_AND_RUNNING-RELATED_INJURIES_A_SYSTEMATIC_REVIEW) | summary |
| Very limited evidence that a sudden change in load raises running injury risk. In one GPS study, 31.6% vs 22.1% weekly increase before injury, not significant | [same review](https://www.researchgate.net/publication/329430308_IS_THERE_EVIDENCE_FOR_AN_ASSOCIATION_BETWEEN_CHANGES_IN_TRAINING_LOAD_AND_RUNNING-RELATED_INJURIES_A_SYSTEMATIC_REVIEW), [Nielsen](https://pmc.ncbi.nlm.nih.gov/articles/PMC3290924) | summary |
| Elite endurance athletes: volume rises over years, unevenly, then levels off at 500–900 h a year, by age 26–30. No per-year percentage. One cyclist went from 526 to 943 h over 6 years while turning professional. Mostly case studies | [Staff 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10356634/) | read, first 40% verbatim |
| Trained cyclists' programmes run at about 7.5–11.7 h a week. No season-long comparison exists | [Galán-Rioja 2023](https://journals.humankinetics.com/view/journals/ijspp/18/2/article-p112.xml) | summary |
| In the off-season a partial cut holds up better than stopping, but the data are few and give no amount | [Barbieri 2023, seen via this case study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11621217/) | summary |

A review of training parameters ([PMC9528699](https://pmc.ncbi.nlm.nih.gov/articles/PMC9528699/)) couldn't be read: the page refused automated access.

| Rule in `plan/volume.ts` | Tag |
|---|---|
| Aim 5–15% over last year's best 4 weeks, the rider's choice seeing the hours, starting at 5%. Adults level off and only coaching sources give a figure (5–10% a year), so 15% is beyond even those | C |
| Work back at 4% per non-recovery week, gentler than Almquist's load | I |
| At most 10% in a week, to catch up: the slower arm of Buist | I |
| Start at most 120% of the last 8 weeks: about the faster arm of Buist | I |
| Start at least 60% of a usual week last year | C |
| With no year to read, climb at most 40%: about Almquist | I |
| The climb holds after a week under 85% of plan: Almquist's bar, which was for sessions, not hours | I |

## 11. A season with no dates yet

Evidence is thin: a [systematic review of trained road cyclists](https://www.sponet.de/sponet/Record/4080476) found no periodization model favoured over 8–12 weeks, and few studies of a whole season. Case studies of [Giro](https://air.unimi.it/handle/2434/1001188) and [Tour](https://lida.sport-iat.de/ta/Record/4084676) top-5 riders describe tapers set by the race schedule, from two or three elite riders. Nothing found has data on holding or repeating a peak, so the plan doesn't claim one. All three were read as summaries.

| Rule in `plan/season.ts` and `plan/phase.ts` | Tag |
|---|---|
| A period's weeks are `specific` from 6 weeks before it, `build` from 14, as for a race | C |
| A taper only for a real A race: tapering towards a guessed date would cost training for nothing | I |
| The week after an A race is a recovery week, or a run of races leaves no room for one | C |
| Long ride 45% of the week when 35% or more of the demand is base; 30% when 10% or less, in specific only | C |
| Real A and B races replace the kinds declared for their period | C |

## Known gaps

- **Not located:** Rosenblat 2019, Helgerud 2007, Casado 2022, Paton 2009, Billat 2001, Esteve-Lanao 2007, Mann 2013, Hayes, Balsalobre-Fernández. Maunder, Leo and Mateo-March on durability were seen only second-hand.
- **Durability:** no controlled proof found that any specific session trains it.
- **Field accuracy of CP and W′:** not established here, and important for this engine.
- **Low-volume athletes:** no RCT stratified by hours per week.
- **Women:** 15% of Rosenblat's sample and largely absent elsewhere, so these rules are less certain for them.

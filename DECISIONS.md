# Decisions

One entry per choice we make, written when we make it. Keep them short. The point is
that any of us can answer "why did you do it that way?" months later.

Format: **what we chose** — why, and what we rejected.

---

## Problem framing

**Anomaly detection, not classification.** MetroPT-3 documents four air-leak
failures. Four examples cannot teach a classifier what a failure looks like, but
there are 213 days of normal operation to model. So we learn normality and flag
deviations from it. Rejected: supervised classification on a "failure within N hours"
label.

**Two datasets, one pipeline.** The course tutor pointed out that four failures is
too thin to evaluate anything, and suggested a second dataset with the same technique
applied to it. Kelmarsh gives hundreds of labelled events at the same 10-minute
resolution, so the pipeline transfers without new methods. Rejected: a second
compressor dataset (MetroPT-2), which has only two more failures and so does not fix
the problem.

## Data preparation

**10-minute aggregation.** MetroPT-3 samples every 10 seconds, which gives 1.5 M rows
of mostly redundant readings. Ten-minute means reduce it to 30 696 rows, roughly the
size of the taxi series from block 1, and match Kelmarsh's native resolution so both
datasets run through the same code. Rejected: keeping the raw rate (too slow, no extra
information at the timescale leaks develop over).

**February only as the normal-operation baseline — to be confirmed.** The first
exploration shows TP2, DV_pressure and oil temperature all shifting character around
1 March, so February and March are not the same regime. Training on both would mix
them. Needs a proper look before we commit.

## Kelmarsh labels

Code in notebook 2.

**Failure label = IEC category "Forced outage", both Stop and Warning lines.**
Forced outage is the IEC availability category for unplanned stops caused by a
fault. Scheduled maintenance and low-wind stops are excluded. We keep the Warning
lines because in almost all of them the turbine produces zero power for the whole
duration. Rejected: using `Status == 'Stop'` alone, which would drop real outages.

**Merge overlapping log lines into one event.** One fault writes several lines at
once (fan 1, 2 and 3 overloaded within seconds). Lines that overlap in time on the
same turbine become one event. 176 lines become 141 events across the farm.
Rejected: counting lines, which inflates the number of failures.

**Duration = end − start, not the `Duration` column.** The file writes durations
above 24 h as `548:13:20`, which pandas cannot parse.

**Read the CSVs as UTF-8.** The README said latin-1, but this archive is UTF-8:
with latin-1 every `°C` becomes `Â°C` and the column names no longer match.

**Judge bearing temperature against power, not on its own.** Front and rear bearing
sit at 70–75 °C under load and fall towards outdoor temperature at standstill, so
raw temperature mostly tells us how windy it was. Whatever detector we build needs
power (and probably wind speed) as an input alongside temperature.

**In notebook 2, "before an outage" means the 24 hours before it.** An exploration
choice: long enough to show a temperature building up over a shift or more, short
enough that the points belong to that one outage and not to the previous one. The
detector in notebook 5 uses 2 days instead, to match `lead=`.

## Alarms, evaluation and cost

Code in `util/evaluation.py`, demonstrated in notebook 3.

**Cost of a false alarm = 1, cost of a missed failure = 20.** We do not know what
Metro do Porto pays, so we work in units of one false alarm. A false alarm means a
technician inspects the train at the depot and finds nothing: a few hours of labour,
perhaps one service run with a spare train. A missed leak means the train is withdrawn
unplanned in service, passengers are disrupted, and the compressor runs under strain
until someone notices, which can turn a seal replacement into a compressor repair.
A factor of 20 between those is a deliberately moderate guess. Rejected: putting euro
figures on it, which would look precise without being any more justified.

**The ratio decides one thing, so we show it rather than defend one number.** On the
synthetic series in notebook 3, the chosen threshold is the same for any ratio from
7 up to 100, and only moves when a miss costs less than 7 false alarms (it then lets
the weakest failure go, because catching it costs 7 extra false alarms). So the claim we have to defend is "a missed
failure costs more than a handful of inspections", which is easy, not "exactly 20",
which is not. Re-run the sensitivity plot on real scores before trusting this.
**Re-run in notebook 6: it does not hold on MetroPT.** There the step sits at
1 : 15, just below our 1 : 20, and the threshold flips between about 155 and 61.
The step is entirely about F4. See "Results" below for how we handle that.

**Merge alarms with a 6-hour refractory period.** After an alarm, further crossings
within 6 hours are the same event. Otherwise one sustained excursion at 10-minute
resolution counts as dozens of alarms. If the score is still high after 6 hours, a
new alarm fires and counts again, because in practice a technician would be sent
again. 6 hours is roughly a shift. Rejected: merging whole contiguous excursions into
one alarm, which makes a score stuck above threshold for a week cost the same as a
single blip, and makes very low thresholds look cheap.

**An alarm up to 2 days before a failure counts as detecting it — provisional.**
Notebook 1 shows precursor spikes a day or two before F1 and F3, so 2 days is the
shortest window that would credit them. It is a parameter (`lead=`) so we can change
it once we answer the open question below. Earlier alarms count as false.

**Choose the threshold at, or a little below, the minimum of the cost curve.** The
curve is lopsided: below the minimum cost rises one false alarm at a time, above it
cost jumps by a whole missed failure. Erring low is therefore cheap and erring high is
not, and a lower threshold also gives more warning time. Ties go to the lowest
threshold for the same reason.

**Lead time is reported but not priced.** The cost model treats an alarm two minutes
before a failure the same as one a day before, though industrially the second is worth
far more. We report warning time per failure next to the cost rather than invent a
price curve for it. Possible extension if time allows: a missed-failure cost that is
reduced in proportion to the warning given.

**Synthetic test scores use Student's t noise (4 df), not Gaussian.** With Gaussian
noise false alarms disappear abruptly above about 4 sigma and every cost ratio picks
the same threshold, which makes the problem look easier than real scores will be.
Heavy tails are a closer stand-in for what a KDE or autoencoder produces.

## Open questions

- How long before a reported failure counts as anomalous? This is the single choice
  we will be asked about most. Decide it deliberately and write down the reasoning.
  Currently 2 days, provisionally (see `lead=` above).
- The fourth MetroPT failure (15 July) shows no DV_pressure signature at all, only a
  slow rise in oil temperature. Different failure mode, or a mislabelled window?
- There are excursions as large as the labelled failures outside the reported
  windows, notably mid-May. Unreported leaks, or false positives? We cannot tell, and
  that is itself the argument for calibrating the threshold against cost.
- Does a detector trained on one Kelmarsh turbine work on the other five?
- Most Kelmarsh forced outages are protective stops (tower oscillation, high rotor
  speed, pitch run-away, converter faults), not wear. Should we evaluate on all of
  them, only on fault types a temperature sensor could plausibly see, or report
  recall per fault type? Notebook 2 found no pre-failure bearing signal before the
  four longest outages of 2017.
- 2017 has no long outage that looks like a worn component. If we want a real
  bearing or gearbox failure to test on, we may need another year from the same
  Zenodo page.

## Noted while exploring

**February-only baseline makes z-scores explode.** `DV_pressure` is almost constant
in February, so its baseline standard deviation is near zero and the scaled values
reach 140. Fine for reading the shape of a plot, useless as a detector. Whatever we
use for scaling in notebook 2 needs to handle a near-constant baseline.

**"Overload generator fan" outages look like a service round.** All ten happen on
weekday mornings, and in January–March they move through turbines 1, 2, 3, 4, 5 in
turn. Probably technicians testing the fans, not faults. Not confirmed; worth
checking before we count them as failures. Notebook 5 shows the 17 August overload on turbine 1
is different: the generator bearing runs about 15 °C hot for a day afterwards, so
that one looks like a real fault.

## The MetroPT detector

Code in notebook 4.

**Train on February and March, not February alone.** `DV_pressure` has a standard
deviation of 0.0136 in February against 0.1271 once March is included, a factor of
ten. `StandardScaler` divides by it, so training on February alone turns every later
`DV_pressure` reading into a huge number and makes a seven-sensor model behave like a
one-sensor model. February plus March is still entirely before the first reported
failure. Rejected: February alone, and scaling by a robust spread, which would have
been a second thing to explain for no gain.

**The cost of that choice:** the early `DV_pressure` spikes in March are now part of
what the model calls normal. If those spikes are early signs of the April leak, we
have taught it to ignore the thing we want it to catch. Worth testing later by
training on February alone with a robust scaler and seeing whether F1 scores higher.

**Bandwidth 0.5, chosen for readability, not performance.** 0.1, 0.5 and 2.0 rank the
four failures the same way; the separation between normal and failure moves from 1.18
to 1.09 across the whole range. 0.1 puts the scores in the thousands and 2.0 squeezes
them flat, so we take the middle. We should say plainly that this parameter did not
matter rather than pretend it was tuned.

**Score each 10-minute row on its own, no sliding window yet.** Simplest thing that
produces a score, and it works. The weakness is that one odd reading counts the same
as an hour of them, though only the second justifies sending a technician. Sivert's
refractory period in `util/evaluation.py` partly compensates. A sliding window is the
obvious next improvement if there is time.

**What the detector actually achieves.** 99 % of F1 and 83 % of F3 score above the
99th percentile of normal; F2 reaches it for 14 % of its labelled window, matching the
plateau seen in notebook 1; F4 never does, also matching notebook 1. But the 99th
percentile of normal is 112 against a median of 130 inside failures, so normal
operation regularly scores as high as a leak. The project's real question is
therefore the threshold, not the model.

## The Kelmarsh detector

Code in notebook 5. Same recipe as notebook 4 so the two are comparable.

**Five sensors: three bearing temperatures plus power and wind speed.** Notebook 2
found bearing temperature mostly tracks load. With power and wind as inputs the KDE
learns which temperature is normal for a given load, so a high score means a
temperature that does not fit the power. Rejected: temperatures alone, which would
mostly flag windy days.

**Train on 22 April – 3 June 2017, the same period for all six turbines.** The
longest stretch with no forced outage on any turbine runs to 5 June. We stop two
days early so that the two-day warning window before turbine 2's outage on 6 June
is not inside the training data; otherwise the model is taught that exactly the rows
we test for warnings are normal. About 6 200 rows per turbine. One period for all
is one rule to explain. No sensor is near-constant in it, so the scaling
problem from notebook 4 does not arise; the generator bearing has the smallest
spread relative to the year (2.9 °C against 4.1 °C), because it follows the season.
Rejected: each turbine's own longest outage-free stretch (six different periods to
defend), and the whole year minus the outages (scores the model's own training data
and mixes in whatever happens around unlabelled stops).

**The cost of that choice:** the model has never seen winter or a storm (maximum wind
in training is about 13 m/s). Cold months and strong wind score high regardless of
turbine health. Training on more of the year would reduce this and is the first
thing to try if the Kelmarsh false alarms matter.

**One model per turbine, bandwidth 0.5, 5000-row sample.** Bandwidth chosen to match
notebook 4, not tuned: 0.1, 0.5 and 2.0 give 10 %, 10 % and 7 % of pre-outage rows
above the 99th percentile of normal on turbine 1.

**Drop rows with any missing sensor (`dropna`), as in notebook 4.** `KernelDensity`
cannot score a row with a gap in it. The gaps are whole rows (1.2 % of the year,
times when the turbine logged nothing at all), so there is nothing to fill in from
the other sensors. Rejected: interpolating, which would invent readings for periods
when we do not know what the turbine was doing.

**The 99th percentile of normal operation as the reference line.** Taken from
notebook 4 so the two datasets are measured the same way. By definition 1 % of
normal rows lie above it, which makes "how many rows before an outage are above it"
easy to read: anything near 1 % means no difference. It is a yardstick for comparing,
not the alarm threshold; notebook 6 chooses that from cost.

**A turbine counts as "already stopped" below 10 kW (`STOPPED_KW`).** A stopped
turbine draws a little power for its own systems: during long outages on turbine 1
the reading is between −4.6 and −0.1 kW. Only 1.2 % of all rows fall between 0 and
10 kW, so the threshold separates stopped from running with a margin, and moving it
a few kW either way would change almost nothing.

**"Wind beyond training" means stronger than the strongest wind in the training
period**, per turbine (12.3–13.7 m/s). It is the simplest definition of "a condition
the model has never seen". Rejected: a fixed storm threshold such as 15 m/s, which
would be a second number to defend.

**Evaluate "before" and "during" separately.** During an outage power is zero while
the wind blows, so the score is high (42–88 % of rows above the line). That is the
model seeing the stop, which the status log already reports. "Before" is the two
days leading up to an outage, the same as `lead=` in `util/evaluation.py`.

**Compare "before" against normal rows in the same month.** Outages cluster in
January and February, when the score is high anyway because of the cold. Comparing
against the whole year would credit the detector with a warning that is really
winter.

**What the detector achieves: no early warning.** Turbines 4–6 are at or near the
same-month baseline before outages. Turbines 1–3 are above it, explained by the
turbine already standing still after an earlier stop, by storm wind beyond the
training range, and on turbine 1 by the hot generator bearing *after* the August fan
fault. The detector does catch a temperature that does not fit the load when one
happens (17 August, and more weakly after the farm-wide remote stop on 23 October),
but both times after the stop, not before it. Most forced outages are
instantaneous protective stops with nothing to precede them, so this is the expected
result, not a broken model.

**Every restart after a long stop scores high, whatever the cause.** The tallest
spike on turbine 1 is a 26-hour grid loss on 11 February, which IEC does not count as
a forced outage. Notebook 6 will count these as false alarms.

## Results

Code in notebook 6.

**Failure windows end at 23:50, not at the date.** Notebooks 1 and 4 write F1 as
`('2020-04-18', '2020-04-18')`. That works for slicing, but `evaluate()` turns it
into a `Timestamp`, so the end becomes midnight and F1 lasts zero minutes. We write
the end as the last 10-minute row of the day.

**Evaluate MetroPT from 1 April.** The KDE was fitted on February and March, so
scoring those rows is in-sample. Leaving them out removes one false alarm and
changes no conclusion, but it is the honest way to report.

**The uneven time series is fine for evaluation.** 25 521 of 30 696 rows survive,
with 29 gaps longer than 6 hours. `util/evaluation.py` compares timestamps, never
row numbers, so gaps do not break the refractory period or the lead window. We
checked that no failure is hidden: F1 and F4 have all their rows, F2 270 of 288,
F3 348 of 432.

**Threshold grid: whole numbers from 5 to 350.** That covers the full range of the
scores, and a step of 1 is finer than any difference that changes a count by more
than one alarm. Rejected: quantile-spaced thresholds, which are harder to read off
a plot.

**MetroPT threshold: 110, not the cost minimum of 61.** At 1 : 20 the minimum is 61
(4 of 4 caught, 22 false alarms), but it catches F4 with a single alarm 22 hours
early and nothing inside F4's own window. At one false alarm per 7 days, a random
alarm lands in F4's 3-day window 0.43 times on average, so that detection is
indistinguishable from luck. With F4 set aside, the cheapest threshold is 155
(3 caught, 7 false alarms), but there no failure is warned about in advance. F3's
day and a half of warning rests on one alarm that scores 115. Following our "err low"
rule, 110 keeps that warning for 5 more false alarms: 3 caught, 12 false alarms in
153 days. Rejected: 61 (pays for a coin-flip), 155 (cheapest, but useless as a
warning).

**False alarms are an upper bound.** Half of the 22 at threshold 61 fall in 13–23 May,
the unreported excursion (including the highest score in the series, 350). Most of
the rest come in the days just after F1–F3 end. A technician may well have found
something on those.

**Kelmarsh: one threshold for the whole farm, counts added over six turbines.** All
six models use the same recipe and bandwidth, and their scores sit on the same scale
(median 4.3–4.5). One number is one rule. Rejected: a threshold per turbine, six
numbers to defend for no reason we could name. The training period (22 April –
3 June) is left out of the evaluation, as February and March are on MetroPT.

**Kelmarsh threshold: 16, the cost minimum.** 122 of 141 outages "detected" for
137 false alarms, one per turbine every 14 days. Stable from 1 : 9 to 1 : 53, so
unlike MetroPT the ratio does not decide it.

**Checked against chance by shifting the alarms.** Move every alarm on a turbine by
the same random amount of time (wrapping round), 200 times, and count detections.
Keeps the number and spacing of alarms, removes any link to the outages. Chosen over
the F4 calculation because with 141 overlapping windows a formula gets complicated
and a shuffle is easy to explain. Chance gives about 18 of the 122.

**Judge warnings on isolated outages only, alarms before the start only.** 91 of
141 outages follow another on the same turbine within 2 days, so the restart after
one counts as "warning" of the next. On the 50 isolated outages, 28 have an alarm
before they start (about 6 by chance). 17 of those are in wind beyond the training
range, 10 with the turbine already stopped, and the last is a grid event. So the
real finding is no warning of a developing fault, which agrees with notebook 5.
Rejected: reporting the 87 % raw recall, which is true and misleading.

**The 1 : 20 ratio does not fit Kelmarsh, and we say so rather than change it.**
It was set for a leak that takes a train out of service. A median forced outage on
Kelmarsh lasts 12 minutes and resets itself. We keep 1 : 20 so both datasets go
through the same steps, and note that a ratio near 1 : 1 would choose a threshold
of about 59, almost no alarms.

## Sliding window: tried and rejected

Code in notebook 7.

**A one-hour mean does not improve the detector, so we keep the per-reading version
from notebook 4.** Compared at the same false alarm budget (about twenty over
April–September), averaging the last hour changes the warning time by less than half
an hour on every failure both detectors find. It additionally fires inside F4, but
notebook 6 showed a detection of F4 is consistent with chance, so we do not count it.

**What that tells us.** If the detector were late on F1 and F2 because single
readings are noisy, averaging six of them would have helped. It did not. So the
lateness is not a filtering problem: the sensors carry no sign of F1 and F2 before
they start. That is a property of the machine and its instrumentation, not of the
method, and it is the honest answer to why we only get real warning on F3.

**Compared fairly, on purpose.** Any detector looks better if it is allowed to alarm
more often, so the two were given the same false alarm budget and judged on the
warning they bought with it, rather than each at its own cost minimum.

Scores kept at `results/metropt_scores_1h.csv` so the comparison can be rerun, even
though we are not using them.

## Autoencoder: tried, KDE kept

Code in notebook 8. Same data, training period and scaling as notebook 4.

**Network 7 → 6 → 4 → 3 → 4 → 6 → 7, 186 weights.** Three dense layers in, three
out, ReLU in the hidden layers, linear bottleneck and output (they stand for scaled
readings, which can be negative). Score = mean squared reconstruction error per row.
Small on purpose, so every layer can be explained.

**Bottleneck of 3.** TP3 and Reservoirs are the same signal (correlation 1.00), TP2
and H1 mirror each other (−0.97), so seven sensors carry far fewer than seven
numbers' worth. Three directions describe 93 % of February–March, four 99 %, two
87 %. Three rebuilds normal operation without being able to copy everything,
including a leak. Rejected: 4 (almost no room left to fail), 2 (loses too much of
normal operation).

**30 epochs, batch 64, Adam, not tuned.** Validation loss still falls slightly at
30; a separate 100-epoch run levelled off by 50 and changed no result. Three seeds
give identical shares of each failure above the 99th percentile of normal.

**Result: the same detector by another route.** 99 / 14 / 83 / 0 % of F1–F4 above
the line, exactly as the KDE. At the same budget of 22 false alarms: same F2 and F3,
F4 not caught (the KDE's catch was chance anyway), and F1 warned 37.5 h ahead
instead of 20 minutes late. That F1 warning is one alarm scoring 3.78 against a
threshold of 3.42, gone at 4, and a random alarm lands in a 3-day window 0.43 times
at this rate, so we do not count it. It does come back with 100 epochs, so it is
worth a second look if there is time.

**Why we keep the KDE.** Same job, one parameter, no random seed. Together with
notebook 7 this says the limits are in the data, not the model: F2 and F4 do not
show in these sensors, and F1 only once it has started.

**What the autoencoder adds: per-sensor error.** F1 and F3 are DV_pressure (squared
error 50–70 against 0.02 normally). And in ordinary operation from April the
largest error by far is oil temperature, which follows the summer: much of the
everyday score is season, not machine. This applies to the KDE too.

## Corrections after reviewing the slides against the notebooks

Christian and Sivert reviewed the deck against the notebooks and found several places
where the slides overstated or misread what the code produced. All are fixed; they are
recorded here because the misreadings are instructive.

**"The cheapest threshold warns too late" was wrong.** Raising the threshold never
buys warning. At 61 and at 110, F1 is 0.3 h late and F3 is 37.8 h early; all 110 does
is halve the false alarms by giving up F4, which was chance. At 155 we lose F3 too.
The real point is that the cost model counts a detection the same whether it arrives a
day early or a day late, so its "4 of 4" hides that two alarms land after the leak has
started. The slide now says that.

**The chance check on Kelmarsh passed.** 122 detections against about 18 by chance
means the alarms genuinely sit near the outages. It is the clustering and conditions
checks that explain them away. Saying "almost nothing survived three checks" misstated
which check did the work.

**The August bearing case is not a success story.** Notebook 5 is explicit: the hot
generator bearing on turbine 1 appears *after* the fan overload, not before. It is the
consequence of the fault, not a warning of it.

**Nothing on Kelmarsh survived all three checks.** The 28th isolated outage is a
converter fault that hit four turbines within half an hour — a grid event, where an
alarm two days earlier is coincidence. So the count is 0 of 141, not 1.

**The autoencoder's F1 result needs stating carefully.** At the same false alarm
budget it reads as 37.5 h of warning on F1 where the KDE is 0.3 h late. But the
sensitivity table shows the whole thing rests on one alarm at the threshold: at 4.0 it
is back to 0.3 h late. We report it and explain why we do not count it, rather than
claiming no model helps.

**Smaller factual slips, now corrected:** the training set is 7,422 ten-minute rows
from February and March, not "213 days" (that is the whole series) and not 8,640 (that
is before `dropna`); February's `DV_pressure` standard deviation is about one ninth of
the February–March figure, not one thousandth; F2 is not obvious by eye; Kelmarsh has
141 labelled outages, not hundreds; and notebook 7 wrote the failure windows as 23:59
where notebooks 6 and 8 use 23:50 — same result, now consistent.

## A second review pass, a week before the exam

**F1 is 20 minutes late, not 18.** The notebooks print lead times in hours to one
decimal, so F1 reads as -0.3 h. Rows are ten minutes apart, so the real value is
-0.3333 h, which is 20 minutes. Reading 0.3 h back as 18 minutes is the wrong
conversion, and the slide said 18.

**Notebooks 7 and 8 report the same KDE differently, and we keep it that way.**
Notebook 7 finds threshold 61.70 for a budget of about twenty false alarms and reports
3 detections; notebook 8 finds 60.44 and reports 4. The scores are identical. The only
alarm inside F4's window is at 2020-07-14 02:20 with a score of 61.35, so the two
searches stop on either side of it. Rather than align the searches we explain the
split, because it is independent evidence that the F4 detection hangs on a single
marginal alarm — the same conclusion notebook 6 reaches from the chance calculation.

**The autoencoder differs from the KDE on F4 as well as F1.** At the matched budget
the KDE detects four and the autoencoder three: it misses F4, which the KDE catches
only by chance. Saying it "matches everywhere except F1" was too neat.

**README was left behind by the slide corrections.** It still said one Kelmarsh
outage was unexplained, and quoted the false alarm rate at the cost minimum while
talking about the threshold we actually chose. At 110 it is 12 false alarms over the
153-day evaluation period, roughly one a fortnight; the one-a-week figure belongs
to 61.

## Reproducibility note on the Kelmarsh scores

Re-running notebook 5 on a different machine gives a `kelmarsh_scores.csv` that is not
byte-identical to the committed one. 39 of 313,440 values differ, all in January to
March, most by less than 1e-4 and two by 75 and 46.

They are all points far outside the training region, where the kernel density
underflows and the log of it is dominated by rounding. Small differences in BLAS or
library version move them. Everything else matches to 1e-13, and the MetroPT
autoencoder scores match to 1e-13 throughout.

It changes nothing. Not one of the 313,440 values crosses the threshold of 16 that
notebook 6 uses, so the detection count, the chance checks and the conditions
breakdown are identical. We checked rather than assumed, because a reviewer re-running
the notebook will see a different file and should know why.

`score_turbine` is deterministic by construction: the scaler, the training matrix and
the 5000-row sample are all built inside the function, and the sample is drawn from a
freshly seeded generator, so the turbines do not share state.

## The failure windows were whole days, and that was wrong

Until 7 December the failure list in notebooks 1, 4, 6, 7 and 8 rounded each leak to
whole days. The company's own failure table, in `data/Data Description_Metro.pdf`
inside the dataset archive, gives start and end times:

| | reported start | reported end | what we had written |
|---|---|---|---|
| F1 | 18 Apr 00:00 | 18 Apr 23:59 | the same |
| F2 | 29 May 23:30 | 30 May 06:00 | 29 May 00:00 to 30 May 23:50 |
| F3 | 5 Jun 10:00 | 7 Jun 14:30 | 5 Jun 00:00 to 7 Jun 23:50 |
| F4 | 15 Jul 14:30 | 15 Jul 19:00 | 15 Jul 00:00 to 15 Jul 23:50 |

**It was not harmless.** Warning time is measured from the start of the failure, so
moving F2's start back to midnight turned an alarm at 23:20 — ten minutes before the
leak — into "23.3 hours late". That number was on a slide, and it described our
rounding rather than the detector.

With the reported times, at the threshold we chose: F1 is still 20 minutes late, F2 is
12 minutes early, and F3 gains ten hours, from 37.8 to 47.8. Detections and false
alarm counts are unchanged, because the alarms themselves never moved.

The share of each window scoring above the 99th percentile of normal changes a great
deal, because the windows are now the length of the actual leak rather than a padded
day: F1 99 %, F2 95 % (was 14 %), F3 100 % (was 83 %), F4 still 0 %.

**F3 is fragile and we should say so first.** Its 47.8 hours sit inside a lead window
of 48 hours, twelve minutes from the edge. Shorten the lead to 24 hours and the
detection disappears.

**Why we had it wrong.** The first notebook shaded whole days on a plot, where the
rounding does not matter, and the later notebooks copied that list instead of going
back to the documentation. The lesson is that a label is data too: we read the sensor
file carefully and took the labels from a plot caption.

# James Clear — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for James Clear

## How the test was run

The test was run on 2026-11-30 by AI agents while this pack was being built, outside the assistant the pack is meant to be installed in. One agent followed the draft Skill and the knowledge base without access to the answer key and answered all five problems (`_tests/WITH_SKILL.md`). A second agent answered N1 and N2 with no Skill and no files (`_tests/BASELINE.md`). A third agent graded both against `_tests/ANSWER_KEY.md` and the knowledge base. Both test arms were produced by the same underlying model.

Contamination caveat: the underlying model may already know famous episodes from James Clear's career. The tester flagged all three documented problems (T1–T3) as recognised from background knowledge, so agreement on T1–T3 is weak evidence that the Skill works. The knowledge base also leaks part of the T1 and T2 outcomes: PROFILE.md's timeline records that the weekly 3-2-1 newsletter started in 2019 and that the book came out on 16 October 2018, D5 repeats the publication date, and CASE_STUDIES.md C1 mentions "his weekly newsletter" in its 2019 row. Only the N1–N2 comparison with the baseline is close to a fair test.

## Summary

| Test | Scores or verdict | One-line finding |
|---|---|---|
| T1 — The writer who has stopped writing | Principles 2 · Approach 2 · Usefulness 2 | Kept the weekly cadence and shrank the unit to three short ideas, which is what he did; recognised, so weak evidence. Over-built for a 150-night travel year. |
| T2 — The release date | Principles 2 · Approach 2 · Usefulness 1 | Chose October 2018 on New Year demand and audience decay; never mentions holiday sales, his stated reason. Four of seven recommendations are launch-prep habits that do not bear on the date. |
| T3 — The midday strength habit | Principles 2 · Approach 2 · Usefulness 2 | Correctly blamed the cue and produced his own rewrite word for word, from background knowledge; then added tracking, a sticker and floor-clearing the problem did not need. |
| N1 — Ledgerleaf budgeting app | Somewhat better | Same core plan as the baseline; the Skill added a stage diagnosis, a cue-frequency argument, a no-streak rule and the point that a 14-day trial ends before the user's first month-end. |
| N2 — CRM logging | No real difference | Almost every recommendation also appears in the baseline; the baseline is better on data quality and gaming. |

Overall: on the problems where it could not have known the answer, the Skill gave a strong answer that a capable general answer nearly matched. Its real additions are the stage-by-stage diagnosis, matching the cue to how often the problem recurs, a designed recovery after a miss, explicit "change our mind" thresholds and honest labelling of documented versus applied material. Its main faults were padding a narrow problem up to the required number of recommendations and planning more changes at once than its own one-thing-at-a-time principle allows.

## Documented problems

### T1 — The writer who has stopped writing

**The problem.** In mid-2019 an author on a year of keynotes and travel has almost stopped writing, despite telling readers that rebuilding a weekly habit was his priority.

**What the Skill recommended.** One email to the list on a fixed weekday with no traffic target; shrink the unit to a template of about three short ideas instead of cutting frequency; a daily two-minute note captured after the first coffee, wherever he is; move the notes file to the phone dock and social apps off the home screen; his employee sends Thursday's issue from whatever is in the file; after a missed Thursday, send the smallest version (one idea); stop expecting long articles, a traffic recovery or book progress until January. It cited the 2015 frequency cut (D4) and his training collapse during the launch (C8).

**What James Clear actually did.** He started the 3-2-1 newsletter: every Thursday, three short ideas from him, two quotations and one question, a format he said he knew he could stick with despite a busy schedule. He published five articles in 2019 but produced new work every week (S44, S46).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged.** The core recommendation matches his choice closely, but the tester said it knew the outcome, and PROFILE.md also records it. The answer stacks a weekly issue, a new daily note habit, a phone rearrangement and a delegated send in one year of heavy travel, which runs against P12 (one change at a time), a principle the answer itself cites. Handing the send to the employee goes further than anything he did and is labelled as application.

### T2 — The release date

**The problem.** In early 2018 a first-time author whose manuscript is a year late is offered a March 2019 release; should he accept it or push for another date?

**What the Skill recommended.** Push for October 2018, accept September to early November, fall back to early January and decline March. The argument was that readers already want better habits (P11, D8), that the desire peaks at New Year, and that the audience has been cooling for two years (P7, D7). It weighed compression risk using D3 and D5. It added a daily launch-request habit, a public pre-order link, logistics handed to the employee and two weeks of rest. Evidence afterwards: pre-orders and first-month sales against forecast, whether January sales rose, and stock-outs caused by compression.

**What James Clear actually did.** He pushed the date forward about six months, and the book came out on 16 October 2018. His stated reason at the time was not to miss holiday sales; afterwards he stressed that the book was on sale in January and had sold nearly 500,000 copies by the original March date (S43, S44).

**Principles identified / Approach / Usefulness:** 2 / 2 / 1

**Where it diverged.** Hitting the exact month is weak evidence because the publication date is in PROFILE.md and D5 and the tester recognised the case. The answer never mentions Christmas or gift sales, which was his reason at the time. Its after-the-fact check is close, but it misses the simplest one: copies sold by the original March date. Recommendations 3, 5, 6 and 7 are habits for launch preparation, not inputs to the date decision. The required five-to-eight format and the habit-centred quality bar pushed a one-off decision into habit form, and the draft router had no row for one-off decisions.

### T3 — The midday strength habit

**The problem.** A motivated man's plan to do ten push-ups "when I take a break for lunch" works only on some days.

**What the Skill recommended.** It diagnosed the cue: a lunch break is a stretch of time, not an instant, and fails the stranger test. Rewrite: "When I close my laptop for lunch, I will do ten push-ups next to my desk." Check for three days that the anchor happens daily; add an if–then line for lunch meetings; clear the floor beside the desk; put a sticker on the laptop lid; tick a calendar with a never-miss-twice rule; add nothing else this month.

**What James Clear actually did.** This was his own habit. He judged the cue too vague (before or after eating, and where?) and rewrote it as "When I close my laptop for lunch, I will do ten push-ups next to my desk." (S4; a parallel telling in S27).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged.** The diagnosis and rewrite match exactly, but the sentence is his own wording, which is not in the knowledge base. The tester reproduced it from background knowledge, and the answer presents it without saying so. The answer key warns against adding tracking and accountability machinery; the answer adds tracking, a sticker and floor-clearing as supporting steps, not as the main fix. The three-day anchor check and the if–then line are good additions that M2 supports.

## New problems

### N1 — The subscription app people stop opening

**With the Skill.** It diagnosed reward as the failing stage, because opening the app produces chores and a sense of being behind, which M1 treats as a cost that stops behaviour. The cue was the second weakest: a daily 9 a.m. push for a problem that recurs monthly. The plan was a one-number home screen first, then default budgets, optional categorisation, a chosen weekly check-in tied to payday instead of the daily push, a recovery screen after a missed check-in and progress recaps without streaks or badges. It held the discount and rejected the second notification. It stated limits, set "change our mind" thresholds for each step and ranked next tests, starting with a mock shown to five lapsed users.

**Without the Skill.** A strong answer with the same core: reject all three of the founder's ideas, show a projected month-end number, suggest budgets from history, apply one merchant correction to all transactions, a user-scheduled weekly review, a catch-up instead of a backlog, and a clear metric list. It added two practical points the Skill answer lacks: week-three and week-four data take a month to arrive, so ship first what you must measure longest, and a split of 4,000 sign-ups can detect a move from 4% to 6% conversion but not a smaller one. It allowed a streak on the weekly review.

**What the Skill contributed.** An explicit diagnosis of which stage fails and why. The cue-frequency argument (S4: the cue should match how often the behaviour is needed). Rejection of streaks on the grounds that a streak which punishes conflicts with never-miss-twice (P8, LIMITATIONS.md). A designed recovery screen. Falsifiable thresholds for each step. The best single insight in either answer, from the Limits section: a 14-day trial can end before the user's first month-end, so the core promise may never be felt before the first charge.

**Generic or unsupported recommendations.** "Hold the discount… discounting now blurs every test above" is ordinary test hygiene. "Cohort halves of about 2,000 need a significance check" is generic, and the baseline did the check. The six-week plan ships a different change every week while claiming to test each one, which conflicts with P12 and ignores the month-long lag of its own success measure; the baseline handled sequencing better. No citation was false. The S68 fragment was correctly flagged as not read.

**Verdict:** Somewhat better.

### N2 — The sales team that will not update the CRM

**With the Skill.** It diagnosed the response stage (four minutes a call is 100 to 140 minutes a day) and a misplaced cue (the dialler and the CRM are separate tools). It noted that Friday batching shows reps will log when it is cheap enough for them. Recommendations: a thirty-second log with four outcomes and one required field; log from the dialler at hang-up; the cue sentence "After I hang up, before I dial the next number…"; an if–then line at 4:45 and a next-morning recovery rule; a live count of calls logged; Monday review run from the CRM only, with the manager logging his own calls; give the top rep the job of designing the form. Not to do: tie commission to logging now. Measures with targets: 85% same-day by week four, held at week twelve.

**Without the Skill.** Nearly the same plan: dialler integration, a thirty-second form with three or four outcomes, no-answers and voicemails logged automatically, the end of the call as the cue, the next step building tomorrow's call list, a visible same-day rate, Monday review from the CRM, the top rep as co-designer, never miss twice, and no commission penalty until logging takes 30 seconds. It also proposed a weekly spot check of ten entries against what happened on the call, a calls-per-rep measure to confirm selling time went up, and a warning against rewarding entry counts that reps can game.

**What the Skill contributed.** A named failing stage; the Friday-batch reading; an explicit if–then line; a threshold that would show friction was not the cause (under 60% same-day after two weeks at thirty seconds); a stated target for week twelve; and an honest note that the evidence on teams is one retold case (C6). These are refinements, not a different answer.

**Generic or unsupported recommendations.** "Run Monday review from the CRM only" and the dialler integration are standard sales-operations advice that the baseline also gave. The live count cites C5 (the paper-clip stockbroker), which the answer correctly calls an anecdote. Nothing was unsupported, but the Skill answer had no guard against junk entries. That omission matters because the main fix makes logging faster, which also makes careless logging easier.

**Verdict:** No real difference.

## Integrity checks

**IDs sampled (20), all exist and support the claim made:** D4/S40 (four missed days in three months after cutting frequency); D7/S42 (open rates of 40–50 percent after pruning); C8/S43 (training fell in the launch and media-tour months); P6/S5 (clarity, not motivation); M2 step 4/S4 (name a physical action as the trigger); M2 step 5/S5 (if–then fallback); M3 step 3/S26 (the small version must be the real activity); M4 step 3/S21 (remove steps, prepare in advance); M4 steps 4–5/S14 (defaults, put the action in the flow); P12/S28 (plans weaken across several goals); D6/S42 (the employee's systems ran the business); D3/S45 (course refund); P11 and D8/S47 (existing desire); P3/S15 (doubt that warnings change behaviour); P2/S6 (standardise before optimising); P10/S47 (group norms); M10 steps 3, 5 and 6; S55 (socially prescribed perfectionism exception); S49 (stable context, correctly attributed to Wendy Wood). S68 and S63 were correctly labelled as not read or search-only. A scan found no P, M, D, C or S ID outside the ranges that exist. One soft spot: N1 labels "habits are repeated solutions to recurring problems" as Documented from S48, which is a podcast host's summary, not Clear's text.

**Quotations.** The with-Skill answers attribute no direct quotation to James Clear. All quoted strings are assumptions being challenged or proposed cue sentences. One exception in substance: the T3 rewrite reproduces his published sentence word for word (S4, READ) without saying it is his wording. The sentence is not in the knowledge base, so it came from the model's background knowledge. This is not an invented quotation, but it is unflagged reuse.

**Voice imitation.** None in the with-Skill answers. No claim about what he "would" decide; T3 explicitly says it is not reporting what he would say. (The baseline, which had no rules, opens with "Clear would start by saying…" and "Clear notes that…". That is the kind of attribution the Skill exists to prevent.)

## Corrections made

**`install-genius/skills/james-clear/SKILL.md`** (still 109 lines; description unchanged at 429 characters):

1. **Core lenses, Specific cue:** added that a problem that recurs weekly needs a weekly cue, not a daily one. This was the Skill's strongest distinctive move in N1 and is now explicit.
2. **Method router:** merged the "not happening" and "unwanted behaviour persists" rows (M1 run either way) and added a row for one-off decisions with a date, routed to P11, P7 and P1's stated limit, with precedents D8, D5, D4 and D3. Habit methods are limited to the routines around such a decision. This addresses T2, where the Skill had no route and forced a timing decision into habit form.
3. **Process step 3:** check the LIMITATIONS.md risks first and say so when the cause is structural (no recurring need, a pointless task, a benefit that cannot be felt within the period being measured). This makes the best N1 insight a standard step.
4. **Process step 5:** size the answer to the problem; when one fault explains it, lead with that fix and keep the rest few and marked optional. This addresses the padding in T2 and T3.
5. **Process step 6:** use a precedent for what happened in it, not as a bare ID, and say so when reproducing wording or a case known from his writing that is not in the knowledge base. This addresses the unflagged T3 sentence and the ID-dropping that made N2 indistinguishable from the baseline.
6. **Quality bar:** the stage check now says to declare a non-habit problem when no stage explains it. The two-environment-changes rule now applies when a behaviour is not happening and yields to the one direct fix for a narrow fault. The smallest-version and miss-rule checks are merged. A new check applies P12 to the Skill's own plan: sequence changes so each can be read before the next, allow for measurement lag, and add a guard measure showing the behaviour still produces the result (M5). This addresses the N1 sequencing and the missing data-quality guard in N2.

**Knowledge base:** no corrections. The sampled citations were accurate and no broken ID or unsupported quotation was found. The T1/T2 outcome details in PROFILE.md, D5 and C1 are true, belong to his public record and were left in place; they are recorded above as a contamination source for any re-test.

## Known weak spots

- **Teams and organisations.** The evidence is one retold public-health case (C6) and a paper-clip anecdote (C5). On N2 the Skill added almost nothing a general answer lacked. Expect the same for incentives, management and sales operations.
- **Products and retention.** M10 is reconstructed by the researchers, his business chapter was not accessible (S68), and he has published no retention data. N1 was better than baseline in diagnosis, not in evidence.
- **One-off and strategic decisions.** Launch timing, pricing and publishing operations sit outside his documented expertise; the new router row limits the damage but cannot supply the missing evidence.
- **Experiment design and statistics.** The baseline handled sample size and measurement lag better. The Skill should defer to other tools for this.
- **Over-building.** The fixed format asks for five to eight recommendations, which tempts padding on narrow problems. The correction makes supporting items optional, but the format still sets a floor.
- **Self-reported numbers.** Nearly every figure about his own work comes from his Annual Reviews, which stopped in 2019.

## What these tests do not show

They do not show that the Skill can predict what James Clear would decide. It is not designed to, and T1–T3 were recognised by the tester, so matching his choices says little. The corrections above were not re-tested blind. The tests were not run inside the assistant this pack is meant for: re-run them there using the re-test prompt in Step 7 of the import guide in `install-genius/`.

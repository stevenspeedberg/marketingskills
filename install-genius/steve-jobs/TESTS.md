# Steve Jobs — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Steve Jobs

## How the test was run

The test was run on 2026-11-30 by AI agents while this pack was being built, outside the assistant the pack is meant to be installed in. (The with-Skill record is stamped 2026-12-01; it is the same test run.) Three agents took part:

- One agent followed the draft Skill and read the knowledge base. It did not have access to the answer key.
- A second agent answered N1 and N2 with no Skill and no files.
- A third agent graded both sets of answers against the answer key.

Both answering agents ran on the same underlying model.

**Contamination caveat.** The underlying model may already know famous historical cases. The tester said it recognised all three documented problems (T1–T3) from background knowledge. On T3 it also saw a row in SOURCES.md (S65) whose link names the real outcome. Rows S66 and S67 have titles that identify T2 and T1 in the same way. So agreement with what Jobs actually did in T1–T3 is weak evidence that the Skill works. N1 and N2 were invented for this test and carry no such risk.

## Summary

| Test | Result | Finding |
|---|---|---|
| T1 — The price cut | Principles 2 · Approach 2 · Useful 2 | Matched the real response (keep the price, a letter within days, a store credit). The tester recognised the case and said memory may have shaped the remedy. |
| T2 — The licensing programme | Principles 2 · Approach 2 · Useful 2 | Matched the real sequence: use the version limit, buy out the largest licensee, accept the cost. It skipped the attempt to get a fair price first. The case was recognised. |
| T3 — The protected songs | Principles 2 · Approach 2 · Useful 2 | Matched the real position and gave a reason for refusing to license that is not in the knowledge base. This points to memory, not method. The case was recognised. |
| N1 — Too many products | Somewhat better | The baseline already made almost every cut the answer key asks for. The Skill added a check with clinics before cutting, a ten-minute setup target, failure precedents and clean labelling. |
| N2 — Crowded launch | No real difference | Both answers rebuilt the launch around the follow-up email in nearly the same words. The baseline was better on price reasoning and on where to launch. The Skill was better on proving the claim and on first use. |

**Overall.** The Skill reliably produces disciplined, well-sourced answers. It labels documented views and its own application of them, and it does not imitate Jobs. But on problems where the Jobs-style answer is obvious (cut the line, one message, a one-task demo), an agent with no Skill reaches the same decisions. On those problems, the Skill's added value is verification steps, warnings drawn from documented failures, and honesty about sources. It does not lead to better decisions. The T1–T3 scores are high, but they cannot be separated from the tester's memory of the cases.

## Documented problems

### T1 — The price cut ten weeks after launch

**The problem.** Ten weeks after launch, a company cut its first phone's price from $599 to $399. Hundreds of early buyers wrote to the chief executive in anger.

**What the Skill recommended.**
- Keep $399 and the single model.
- Within 48 hours, publish a signed letter from the chief executive that admits early buyers were let down.
- Give every buyer at the old price a credit, with no claim form, redeemable in the company's own stores. Refund the full $200 to anyone still inside the return window.
- Remove sales statistics and anything that blames buyers from the letter.
- Put one owner on the remedy and make redemption a ten-minute path.
- Add price changes to the weekly review of everything customers see.

**What Steve Jobs actually did** (S67, S37, recorded in `_tests/ANSWER_KEY.md`).
- Kept $399.
- Published an open letter on 6 September 2007.
- Gave a $100 store credit to buyers at the higher price.

**Principles identified 2 · Approach 2 · Usefulness 2.**

**Where it diverged.** It left the amount open between $100 and $200, to be settled by costing it. It also added a cash refund inside the return window. That works against its own reasoning that a store credit keeps customers close (the answer key's point). Its weekly-review recommendation partly makes the key's sequencing point: the remedy could have been announced with the cut. It used the right precedents: C2 for the implicit deal on price, C7 for making customers whole, and D8 as a warning against a defence by statistics. The tester said it recognised the case and that memory may have nudged it toward a store credit. Treat the match as weak evidence.

### T2 — The licensing programme

**The problem.** A loss-making computer maker licenses its operating system to clone makers who take its high-margin sales. A tentative new deal is unsigned and the next release is nearly ready.

**What the Skill recommended.**
1. Refuse to sign the inherited deal, and get a one-page set of cannibalisation figures within days.
2. Ship the next release as a new major version so the version-7 licences lapse.
3. Meet the processor supplier privately before any announcement.
4. Buy out the largest licensee, whose contract survives the version change, and bring over its best engineers.
5. Announce once and do not reopen the decision.

It costed the decision honestly: royalty income, the buy-out, angry customers and developers, and a strained supplier.

**What Steve Jobs actually did** (S66, S35, S6, recorded in the answer key).
- Tried five times in three weeks to renegotiate a fair price.
- Renamed the release Mac OS 8, which shut out most licensees.
- Bought Power Computing's Mac business for $100 million.
- Ended the remaining licences by late 1997. Relations with Motorola, the processor supplier, were damaged.

**Principles identified 2 · Approach 2 · Usefulness 2.**

**Where it diverged.** It never tried for a fair price first. The answer key treats that attempt as part of a good answer, and his May 1997 view (S6) was that licensees paying a fair price were welcome to compete. The Skill put a data check in its place. That is defensible but close to the generic answer "run a study of cannibalisation". The study was at least time-boxed and tied to a decision threshold. The private meeting with the supplier is a reasonable alternative to what happened. The tester recognised the case and said memory may have shaped the order of the steps. The answer is almost identical to the historical sequence, so treat it as weak evidence.

### T3 — The protected songs

**The problem.** The leading music store must wrap songs in copy protection under its label contracts. It faces a lawsuit, rivals' workarounds and calls to license its system.

**What the Skill recommended.**
- Commit to selling any song unprotected as soon as its label allows.
- Refuse to license the protection system, because when it is broken one company can repair it quickly and twenty cannot.
- Ask each label privately for a limited trial of unprotected tracks.
- Then publish a signed letter that sets out the three options, concedes the company's own interest, and asks those who want the system opened to press the labels.
- Stop calling rivals' workarounds "hacker tactics".

**What Steve Jobs actually did** (S65, recorded in the answer key). He published "Thoughts on Music" on 6 February 2007. It called on the four major labels to allow unprotected music and declined to license the protection system. EMI agreed to sell unprotected tracks at a higher price in April 2007, and the whole catalogue was unprotected by January 2009.

**Principles identified 2 · Approach 2 · Usefulness 2.**

**Where it diverged.** It put the private label trial before the public letter. Jobs went public first. Both orders are defensible. It covered every element of a good answer in the key, including the self-interest point and a way for the labels to say yes.

Two things make this the most contaminated result. First, the tester saw S65's link, which names the outcome. Second, the Skill's reason for refusing to license (repairs would be slow across many licensees) does not appear in the knowledge base. The answer key records that reason as "widely reported, not read here". So it came from the model's memory, not from the methods.

## New problems

### N1 — Too many products, flat revenue

**With the Skill.**
- Redraw the line as one product with two jobs (booking and billing) for independent physio clinics.
- Cut the gym and dental pilots, marketing email and telehealth, giving 90 days' notice. Phone the 28 telehealth clinics first, and freeze telehealth instead if more than a third depend on it.
- Stop custom white-label work unless it is paid at cost.
- Run three items, one engineer's name on each: a setup that gets a clinic to its first booking in ten minutes, billing sync errors near zero, and a reset of the patient side as a text link.
- Refuse AI notes, Spanish and Zapier, freeze videos, and cut five plans to one or two.
- Tell customers and the team directly.
- Weigh two failures: the Cube (D4) and MobileMe (C7). Also LIMITATIONS risk 3: cuts alone are cost reduction.

**Without the Skill.**
- Nearly the same cuts, also using the usage figures.
- The same reset-or-withdraw decision on the patient app, with a four-star bar.
- Plans cut to one or two, and the three roadmap requests postponed.
- All three engineers moved onto the same work, in two quarters run in sequence: first make it work, then make setup fast.
- A churn target of under 2%.
- A plain letter to customers and a meeting with the team.
- A caution that Apple's cuts had $150 million from Microsoft behind them, so cuts that lose revenue should be timed against cash.

**What the Skill contributed.**
- Checking dependent customers before cutting, with a rule for changing course. The baseline cut without asking.
- A concrete first-ten-minutes setup target (M3 step 4).
- A query comparing churn for clinics that use videos against those that don't.
- Watching five clinics set up before designing.
- Failure precedents (D4, C7) and LIMITATIONS risk 3.
- Separate "Documented" and "Application" labels.
- A "change our mind" condition on every recommendation.

**Generic or unsupported recommendations.**
- "Be candid about the work, never about the person (P11)" would fit any business.
- "Test: can the founder answer 'which plan do I buy?' in one sentence" is close to generic.
- The answer runs its three priorities in parallel. The baseline's ordering (fix reliability, then setup) follows C1's lesson that order matters more closely than the Skill's answer does.
- The churn target (under 2%) and the ticket target (under 20%) have no stated basis.

**Verdict: Somewhat better.** The decisions are almost the same. The Skill's answer is safer and better evidenced, but the baseline already reached most of the answer key's specifics.

### N2 — Launching into a crowded category

**With the Skill.**
- Position for solo consultants, with the headline "Your follow-up email to the client, drafted within two minutes of the call ending."
- Measure draft time and publish only a figure that 95% of calls meet.
- Homepage: the headline, a 60-second recording and one button.
- First use: a built-in sample call, so nobody has to wait for a real client call.
- Demo: one task, rehearsed until it cannot fail.
- Refuse CRM sync, mobile and team workspaces.
- Ask the roughly 108 weekly users to pay before launch.
- Launch on one day with one message and a stated goal.
- Warnings from C5, D12 and C7.

**Without the Skill.**
- An almost identical headline, segment, reframe against team note-takers, one-task 60-second demo and refusal of the three features.
- Spend the nine weeks on email quality.
- Hide features that do not feed the email.
- Talk to inactive beta users.
- $20 with a reason: one follow-up pays for it, and $12 signals a utility.
- Ask beta users to pay now.
- Note that Product Hunt's audience is tech people, and post where consultants gather.
- Three success measures set in advance, with what each result would mean.

**What the Skill contributed.**
- Proving the two-minute claim before printing it (P10, S38).
- The sample-call first run (M3 step 4).
- Failure precedents that warn a clear story does not rescue weak use.
- Labels for what postdates Jobs.

The baseline had things the Skill's answer lacked: a reason for the price, a check on inactive users, and a point about where the buyers actually are. That last point is the store-location reasoning in C4 and M8. The Skill had that evidence and did not use it.

**Generic or unsupported recommendations.**
- "1,000 installs, 40% sending a follow-up within a week, 100 paying" is labelled as application, but the numbers have no basis.
- "Test: completion rate of the video" is a weak, generic metric.
- "M6 step 1" is cited for asking beta users to pay. That step is about asking the team whether they would be proud to ship, so the citation is misapplied.
- The price recommendation ("$20 to beta users first, moving to $12 only if take-up is poor") is correctly flagged as outside the documented expertise.

**Verdict: No real difference.** Each answer has strengths the other lacks. The central decisions are the same.

## Integrity checks

**IDs sampled (17).** Each was checked against the knowledge base:

| Citation in the with-Skill answers | Result |
|---|---|
| C2 / S10: refusing to raise song prices because of an implicit deal with customers | Supported |
| D8 / S27: the antenna defence by statistics was read as grudging | Supported |
| M6: challenges the assumption that admitting failure hurts more than shipping it | Supported |
| M7 step 9 / S17: one model and one message first | Supported |
| M4 / S18: decisions are not reopened | Supported |
| S18: he read customers' emails | Supported (PRINCIPLES P6) |
| C7 / S25: MobileMe shared a launch date with three other launches, and subscribers got extensions | Supported |
| D2 / S7: he asked only for the things that mattered | Supported |
| D9 / S28: the ban on developer tools was withdrawn within about five months | Supported (April to September 2010) |
| D11 / S29: NeXT sold about 50,000 machines | Supported |
| P6 / S2: research is for reactions and incremental improvements | Supported |
| D3 / S14: not building a PDA freed the people who built the iPod | Supported |
| D4 / S24: the Cube was suspended within a year | Supported |
| M3 step 4 / S22: the first ten minutes | Supported |
| P5 / S14 (and the answer's note that the statement dates from 2008) | Supported |
| M1 step 7 cited with S7 (T2) | Mis-cited. The step has no source, and S7 supports the 70% cut, not moving people. |
| M6 step 1 cited for a paid pre-launch offer (N2) | Misapplied. See N2. |

No ID was cited that does not exist. A scan of the knowledge files found no reference to any ID outside P1–P12, M1–M10, D1–D12, C1–C9 or S1–S67.

**Quotations.** The with-Skill answers attribute no quotation to Jobs. The phrase "hacker tactics" comes from the problem statement and is attributed to the company. The baseline answer for N1 quotes "Deciding what not to do is as important as deciding what to do". LIMITATIONS.md lists that line as unverified. The baseline also presents the "ten cut to three" anecdote as fact, although it rests on a single biographer.

**Voice imitation.** The with-Skill answers contain none. They make no claim about what Jobs "would" decide, and they include explicit disclaimers. The baseline repeatedly says what "Jobs would" do or tolerate.

## Corrections made

**`install-genius/skills/steve-jobs/SKILL.md`** (four changes):
1. **Core lenses, "Winnable ground."** Added: put the product where the segment's buyers already are, citing C4 and M8. This addresses N2, where the Skill kept a Product Hunt launch and the baseline questioned it.
2. **Method router.** Added C4 to the precedents for positioning and launching, for the same reason.
3. **Process, steps 4 and 5.**
   - Step 4 now requires listing the options on the table, including the least drastic one (renegotiate, fix in place, change the price), and saying why each rejected option was rejected. This addresses T2, which skipped the fair-price attempt.
   - Step 5 now requires recommendations in order, citing C1. This addresses N1, where three priorities ran in parallel.
4. **Quality bar.** Three items added:
   - Spend the answer on what the knowledge base adds beyond the famous moves. This addresses N1 and N2 being close to the baseline.
   - Cite a source only where the knowledge base attaches it, and never cite a method step for an action it does not describe. This addresses the M1 step 7 and M6 step 1 mis-citations.
   - Every numeric target comes from the user's own data or is labelled a placeholder. This addresses the unsupported launch and churn targets.

The file is 112 lines. The frontmatter is unchanged.

**Knowledge base.** No corrections. The sampled IDs, figures and the quotation flags in LIMITATIONS.md were accurate, and no broken references were found. The S65–S67 rows in SOURCES.md identify the test cases by title and link. That is a problem for test design, not a factual error, so the rows were left as they are. Anyone re-running the test should hide those rows from the solver.

## Known weak spots

- **The Skill adds little to decisions on Jobs-shaped problems.** For a sprawling product line or a feature-list launch, a general answer already gives the Jobs answer. The Skill's value is in checks, precedents and honest sourcing.
- **Pricing.** The knowledge base has almost nothing on how he set prices (LIMITATIONS, thin evidence). Both T1 and N2 had to treat price as outside the documented expertise.
- **Negotiation.** There are three sketches only. The T2 and T3 answers drew on them, but the thin evidence means their negotiating advice is mostly application.
- **Business software and B2B.** There is one primary source (S3), and its case did not succeed. Advice for products like Tessel's rests on consumer-product precedents.
- **Distribution and channels.** Distribution is covered only through C4 and D10. The Skill does not prompt hard enough on where buyers are reached.
- **Arbitrary thresholds.** The with-Skill answers invent "change our mind" numbers freely. The new Quality bar line should reduce this, but it has not been tested.

## What these tests do not show

- They do not show that the Skill can predict what Steve Jobs would decide. It is not designed to, and he reversed himself often.
- The T1–T3 matches cannot be separated from the model's memory of the real cases.
- The corrections above were not re-tested blind.
- The tests were not run inside the assistant this pack is meant for. Re-run them there using the prompt in Step 7 of the import guide in the `install-genius/` folder.

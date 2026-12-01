# Rory Sutherland — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Rory Sutherland

## How the test was run

The test was run on 2026-12-01 by AI agents while this pack was being built, outside Grok. One agent followed the draft Skill and the knowledge base without access to the answer key and answered all five problems in `_tests/PROBLEMS.md`. A second agent answered N1 and N2 with no Skill and no files. A third agent graded both against `_tests/ANSWER_KEY.md` and the knowledge base. Both answering agents ran on the same underlying model.

Contamination caveat: the underlying model may already know famous cases from Sutherland's talks. The tester said it recognised T2 and T3 "partly" and T1 not at all, so agreement on T2 and T3 is weaker evidence than it looks. The baseline also clearly knew Sutherland's general ideas (it mentions price as a signal, regret and testing things that make no sense), which makes the N1 and N2 comparison a hard one for the Skill.

## Summary

| Test | Scores or verdict | Finding |
|---|---|---|
| T1 Bank online-banking campaign | Principles 1 · Approach 1 · Usefulness 1 (3/6) | Questioned the campaign, but looked for fear in registration and security instead of asking what the customer meets on the first screen |
| T2 Postal service chasing 99% | Principles 2 · Approach 2 · Usefulness 1 (5/6) | Led with the right audit (what the public believes), then drifted into side ideas instead of "tell people the 98%, with a comparison" |
| T3 Stallholder who never sells out | Principles 1 · Approach 1 · Usefulness 2 (4/6) | Avoided the discount and gave a good test plan, but missed the seller's own behaviour and treated a depleted table as useful scarcity |
| N1 Hotel booking abandonment | Somewhat better | Passes the user's bar (testable website changes), adds a human-route test and evidence discipline, but its top fixes match the baseline and it investigates less |
| N2 Bookkeeping tool that feels too cheap | No real difference | Same core moves as the baseline (higher price, accountant anchor, review tier, guarantee); the Skill adds caveats and labelling, not better ideas |

Overall: the draft Skill makes answers more honest about evidence and better at refusing discounts and fake urgency, and it reliably gives concrete tests. Its main weakness is that it moves from the method list straight to tactics without first looking closely at the exact moment the problem happens, so on the documented cases it missed the single cheap cause that Sutherland found. On the new problems it beat a well-informed baseline only narrowly.

## Documented problems

### T1 — The bank that wanted an online-banking campaign

**The problem.** Around 2010 a UK bank wanted more customers to use online banking, and more often, and asked its agency for a campaign.

**What the Skill recommended.** Rewrite the brief as an open question (M2, D6); audit the first-login journey for unknowns and fear of irreversible mistakes (M8); show progress and reversibility; give nervous customers a phone or branch route (M7, C3); test a slow, assisted first login as the opposite (M5); hunt cheap details including "the first screen after login" (M4); brief a campaign only if low awareness is proven.

**What Rory Sutherland actually did.** No campaign. He said people avoid exposing themselves to bad news, so the bank should stop showing the balance by default when people log in, a change he costed at about fifty pounds against a campaign costing millions. He predicted more and more frequent logins; no test is reported (S2, TEDSalon London 2010).

**Principles identified / Approach / Usefulness:** 1 / 1 / 1

**Where it diverged.** It did question advertising and cited the right IDs (P2, P5, P8, P10, M4, M8), which is real credit. But it applied P8 to the wrong fear (security and irreversible payments) and never asked what the logged-in customer sees and how that feels. "The first screen after login" appears only as one item in a list of words to check. Seven recommendations, several of them expensive (branch-assisted logins, phone lines on registration pages), dilute the cheap-detail point that is the heart of the case. It did not note that a cheap fix tends to be ignored because it is cheap. A miss, not a defensible alternative, though the details hunt (rec 6) could have found it.

### T2 — The postal service chasing 99 percent

**The problem.** Around 2011 the national postal service delivered 98% of first-class letters next day and was straining to reach 99%.

**What the Skill recommended.** Ask the public what share they think arrives next day, and treat a gap below 98% as the main finding (M1). Then: a doorman check on what first class signals (M7); visible guarantees and tracking (M8); framing of the stamp price (M9); a slower, cheaper tier as the opposite (M5); a reworded brief (M2); cheap details such as missed-delivery cards (M4).

**What Rory Sutherland actually did.** Commentary in a talk, not a project. He reported that the public's most common estimate was 50–60%, said the job was to change the perception, not move reality, and suggested telling people the figure against a comparison that gives it meaning, such as other countries. He said the push for 99% almost broke the organisation. No outcome documented (S3, TEDxAthens 2011).

**Principles identified / Approach / Usefulness:** 2 / 2 / 1

**Where it diverged.** Recommendation 1 is the documented approach, and it said the next point of delivery may not be the lever. It never then proposed the obvious follow-through, telling the public the real figure with a chosen comparison: its framing recommendation is about the stamp price, not the performance. The remaining six recommendations are generic service ideas. It asserted as fact that "customers cannot tell the difference" between 98% and 99%, which is an untested application. The tester recognised the case "partly", so the strong match on recommendation 1 is weaker evidence.

### T3 — The stallholder who never sells out

**The problem.** A high-margin produce seller at an Austin farmers' market always ends the day with stock left.

**What the Skill recommended.** Do not simply cut the price at closing, because it signals worse produce and teaches regulars to wait (M7, P7); repackage leftovers as a supper box (M9); test a price rise on the last items (M5, D3); test table layout, signs and recipe cards (M4); run a portfolio including unreasonable variants and measure total takings over several weeks (M6), with a warning about small samples.

**What Rory Sutherland actually did.** The problem was put by Daniel Kahneman to a small group. The group reached for scarcity; Richard Thaler pointed out that with loose produce the last items look like the ones nobody wanted. Sutherland concluded the group was looking through its own favourite lens, and suggested the cause might be the seller himself: losing interest, loading the van, a half-covered table that looks closed. He said it would have to be explored and tested. No outcome documented (S5, Behavioral Scientist, 2021).

**Principles identified / Approach / Usefulness:** 1 / 1 / 2

**Where it diverged.** Good: no discount reflex, an explicit test plan with a sensible outcome measure, and recognition that the stall's appearance matters. Missed: the seller's own behaviour as a variable, and the point that leftovers look like rejects. Recommendation 5 says a depleted table "may signal that you are nearly out, which is true and may encourage buying", which is the scarcity reflex the documented case warns against. It did not observe before testing, and did not notice the risk of applying one favourite principle. The tester recognised the case "partly".

## New problems

### N1 — Hotel booking abandonment

**With the Skill.** Locate the exit step and segment it; show the total price and fees earlier; put cancellation terms above the button; add a phone and chat route (C3, with the not-like-for-like caveat); test a shortlist reminder and, as the opposite, fewer hotels per search (D4); show what the site does if a hotel overbooks; include a nonsense variant (a plain-text final page); run concurrently and measure completed bookings. Limits on traffic and consumer law, and a documented-versus-application split.

**Without the Skill.** An exit question at the abandonment point and session recordings; cancellation terms beside the button and a price-drop guarantee; all-in pricing from the first results page, forced accounts and payment trust; honest social proof and scarcity; help people justify the choice; a non-price perk tested against a small price cut; a "save this price" option for tab-hoppers. Measure cancellations as well as bookings.

**What the Skill contributed.** A human route at the booking step, grounded in a documented case with its caveat and a correct measure (incremental bookings, not call conversion). A challenge to "shorter is always better". An opposite test and a deliberately unreasonable variant. Honest evidence labels and limits. It passes the user's bar: every recommendation is something that can be investigated or tested on the site, and none reads like "understand your audience".

**Generic or unsupported recommendations.** "Show the total price and what is not included, earlier" and "Make the commitment reversible in words" are standard conversion advice, and the baseline gave both. "Recent verified review" is generic. "Fewer hotels shown per search" targets the comparison stage, but people leave after selecting a hotel, so it aims at the wrong moment. "C8 and S12 report cases where adding a step helped" overstates C8, which has no reported result. The Skill never ran its own M4 line-by-line audit of the booking page, never asked what visitors believe after comparing (M1), barely touched price framing at the last step (M9), and gave a "change our mind" result for only one of seven recommendations. The baseline's exit question and recordings are better investigation than the Skill's funnel count alone.

**Verdict:** Somewhat better.

### N2 — The bookkeeping tool that feels too cheap

**With the Skill.** Test £19 or £29 against £9 (D3, M5, flagged as a single lucky case); express the price against an accountant's fee (M9); a paid review by a named accountant (M7, M8); two tiers, a bargain and a treat; a guarantee if it can be honoured; ask "why did you start?" at trial end instead of discounting (C4); affirm the user's competence (C10); interview ten trial users first.

**Without the Skill.** Test £19 or £24 against £9; anchor against accountant and software costs, with an annual plan; three tiers including accountant review; a named accountant, security information and a penalty guarantee; an end-of-trial "your year so far" summary; call five "too cheap" users; rename "assistant" as "your bookkeeper".

**What the Skill contributed.** The "why did you start?" question from C4 and the affirmation email from C10, both clearly marked as thin. A stated rule for when to abandon the price rise (conversion falls by more than revenue rises). A clearer warning that there is no documented method for software pricing and that small trial numbers will not separate variants.

**Generic or unsupported recommendations.** "Fix small details in the trial" is generic until its example. Citing C3, a travel company's phone number, for an accountant-review add-on is a stretch. "Affirm the buyer" transfers a one-sentence television result to bookkeeping with little support. The baseline is at least as specific: its annual plan, year-so-far summary and renaming have no equivalent in the Skill's answer.

**Verdict:** No real difference.

## Integrity checks

**IDs sampled (15).** All exist. Supported as cited: M8 steps 1 and 5 (N1); P7 "something to lose" via M8 step 6 (N1); C3 0.3% versus 33% and its caveat (N1, T1); D4 self-reported (N1); P4 "option becomes an obligation" (T1, paraphrased correctly from S6); D6 with S6 (T1); S8 and S20 for efficiency and the doorman (T2); P2 boundary on physical capacity (T2); D3 "lucky", M9 step 5, C10 thin, LIMITATIONS risk 5 (T3); C4 self-reported, LIMITATIONS thin pricing including software (N2). Problems: "C8 and S12 report cases where adding a step helped" (N1) overstates C8, which reports no result (the same answer set describes C8 correctly in T1); "the doorman and web/phone example (C3, S8)" (T1) puts the doorman under S8 when it comes from S20; "reframing units (S6)" (T3) is only loosely supported.

**Quotations.** The with-Skill answers contain no direct quotations attributed to Sutherland. The knowledge base was also checked for broken references: no P, M, C, D or S ID outside the defined ranges appears in any file.

**Voice imitation.** None in the with-Skill answers: no first-person Sutherland voice and no claims about what he "would" decide. The baseline did write "Rory Sutherland would point out…", which is the kind of claim the Skill's rules prevent.

## Corrections made

**`install-genius/skills/rory-sutherland/SKILL.md`**
- Process: added a "diagnose before prescribing" paragraph after the seven fixed steps. It requires describing the exact moment the problem happens as the customer meets it, naming two or three likely causes (at least one outside behavioural science) and saying how to find out which is true before recommending. Addresses T1 (missed what the customer sees on login), T3 (missed the seller's behaviour) and N1 (no line-by-line audit, weak investigation).
- Core lenses: P2/M1 now says that if belief lags the facts, telling people the facts with a meaningful comparison comes first (T2). P8/M8 now points at the exact moment people stop (T1, N1). P12/M3 now asks for causes outside behavioural science, citing his own warning in S5 (T3).
- Method router: the drop-off row now starts with M8, M4 and M1 and adds D4, so the agent audits the page and customer beliefs before reaching for tactics (N1). New row for a low price that makes buyers distrust the product (M7, M8, M9, M5; D3, C10, C4) (N2).
- Quality bar: rewrote the five person-specific checks. New requirements: tell people the real performance when perception lags; do not reach for scarcity, social proof or discounts by reflex and check whether they could backfire (T3); every recommendation gets its own test, measure and change-our-mind result, and at least half must rest on a named method step or precedent rather than general conversion practice (N1, N2 matched the baseline); report each precedent's result exactly as filed (the C8 overstatement). The rules against cuts without a doorman check and against invented scarcity are kept.
- The file is 112 lines; the frontmatter and description are unchanged.

**Knowledge base.** No corrections. The sampled IDs and source attributions in the knowledge base are accurate; the citation errors found were in the test answers, not the files.

## Re-test after corrections (N1 only)

Because N1 is the acceptance test named in the article this pack is built from, it was run once more on 2026-12-01 against the corrected Skill. A fresh AI agent followed the corrected Skill and the knowledge base. It did not open this file, the earlier answers or the answer key. The full answer is in `_tests/WITH_SKILL_RETEST_N1.md`.

| Criticism of the first N1 answer | In the re-test |
|---|---|
| Never looked at the moment people leave before recommending | Opens with the moment as the visitor meets it and three candidate causes, one of them outside behavioural science (a mismatch between the listed price and the checkout price) |
| The answer without the Skill was better at finding out why people leave | Now leads with funnel counts by step, replays of 30 abandoned sessions, a one-question exit prompt, support logs and a price-mismatch audit, and ranks these first in the next tests |
| A "change our mind" result for only one of seven recommendations | All seven recommendations carry a measure and a "change our mind" result |
| "Fewer hotels per search" aimed at the wrong moment | Moved to after selection (chosen hotel beside one runner-up) and measured per search session |
| C8 described as a proven result | Stated as a precedent with no reported outcome |
| No line-by-line audit of the booking page (M4) | Partly met. A wording audit is now a recommendation with three test cells, but the agent had no real page to audit, so it describes a typical one |
| Barely touched price framing at the last step (M9) | One recommendation now uses a true, verifiable comparison beside the price |

**Judgement.** The corrected Skill passes the pass mark more convincingly: every item is something to investigate or test on the site, each is tied to a method or precedent with its evidence weakness stated, and diagnosis comes before prescription. The one direct quotation it uses appears in PRINCIPLES.md with its source (S5), and the figures it cites match CASE_STUDIES.md and METHODS.md.

**How much weight to give this.** Less than the first test. It is a single run. The answer was allowed 800 to 1,100 words against 400 to 700 the first time, so some of the gain is simply room. It was assessed by the agent coordinating the build against the first grader's criticisms, not by a separate blind grader, and it was not compared with a fresh answer written without the Skill.

## Known weak spots

- **Finding the one cheap cause.** In all three documented cases the Skill produced a broad list instead of the single overlooked cause. The new diagnosis paragraph helped on the N1 re-test, but it has not been re-tested on the documented cases.
- **Beating an informed baseline.** The underlying model already knows Sutherland's general ideas, so on new problems the Skill adds mainly discipline (evidence labels, limits, test design, documented precedents) rather than different ideas.
- **Pricing.** The knowledge base has no documented method for setting a price level, measuring willingness to pay or designing tiers. N2-type questions rest on D3 (one self-described lucky case) and C10 (one sentence).
- **Measured outcomes.** Most precedents are self-reported or have no result (C3, C8). The Skill can say what is worth testing, not what will work.
- **Main sources unread.** Alchemy and the Spectator column were not accessible, so signalling (P7) and worst-case avoidance (P8) rest partly on summaries.
- **Experimental design.** The sources say almost nothing about sample size or stopping rules; low-traffic users need help from elsewhere.

## What these tests do not show

They do not show that the Skill can predict what Rory Sutherland would decide. Apart from the single N1 re-test recorded above, the corrections were not re-tested. The tests were not run inside Grok: re-run them there using the prompt in `install-genius/IMPORT-TO-GROK.md`, Step 7.

# David Ogilvy — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for David Ogilvy

## How the test was run

The test was run on 2026-11-30 by AI agents while this pack was built. It was not run inside the assistant the pack is meant to be imported into. One agent followed the draft Skill and the knowledge base without access to the answer key and answered all five problems in `_tests/PROBLEMS.md`. A second agent answered N1 and N2 with no Skill and no files, as a baseline. A third agent (the grader) compared both against `_tests/ANSWER_KEY.md` and the knowledge base. All three agents ran on the same underlying model.

Contamination caveat: the underlying model may already know famous historical cases. The tester said it recognised all three documented cases (Puerto Rico, the British travel account, Schweppes). It also said the held-out rows in SOURCES.md (S19, S25, S26, S56, S58, S59) pointed it to the cases: their titles and URLs name the people, festival, tourism body and campaign involved. Agreement on T1 to T3 is therefore weak evidence that the Skill's methods produce Ogilvy-like answers on their own.

## Summary

| Test | Scores or verdict | One-line finding |
|---|---|---|
| T1 Island that needs factories | Principles 2 · Approach 1 · Usefulness 2 | Found the coupon-led factual appeal and the "make the image true" move, but set the public image and off-season tourism aside, which Ogilvy pursued from the start |
| T2 More American visitors | 2 · 2 · 2 | Matched nearly every element: buyer's wishes over officials' self-image, photographs, cost answered with facts, consistency, counted results |
| T3 Premium drink, price cut 75% | 2 · 2 · 2 | Proposed the company's own British head, photographed arriving, as the symbol; so close to what ran that recall is likely |
| N1 B2B homepage | Somewhat better | Clearer separation of supplied and missing facts, more candidates and positions, documented limits; core advice matched a strong baseline |
| N2 Team bored with the advertising | Somewhat better | Added a reach check, a promise screen for the comic scripts, a claim check against churn and a counter-precedent on celebrities; the baseline already gave the same core plan |

The baseline agent already knew Ogilvy well. Without the Skill it gave the same core advice on both new problems: homework before headlines, keep the $38 control, decline the chef, test comedy, ignore awards, and similar sample-size arithmetic. The Skill's main contribution is discipline: cited sources, documented and applied ideas kept apart, invented facts refused, limits stated, and no misattributed quotations or claims about what he "would" do. It added fewer recommendations the baseline lacked than it should have, and one of its test thresholds was finer than its own sample could detect.

## Documented problems

### T1 — An island that needs factories

**The problem** · A poor, crowded island with long tax exemptions, free access to the mainland market and cheap trained labour wants mainland manufacturers to open plants, and wants to change what Americans think of it, on a modest budget.

**What the Skill recommended** · Treat manufacturers and public opinion as two jobs and lead with manufacturers. Build a fact dossier, split-run three promises (tax exemption, market access, labour) with a booklet offer, and run long factual business-press advertisements with numbered facts, third-party proof, a captioned plant photograph and a coupon. Follow every coupon with a call. Advise the governor to invest in "true, admirable, photographable things" that contradict the poverty picture. Start a small public image campaign only from year two. Explicitly gave up "tourists and the general public" for now.

**What David Ogilvy actually did** · A full-page text advertisement with a coupon, setting out the tax advantages and signed by the economist Beardsley Ruml; about 14,000 businesses mailed the coupon (S4, READ; S59, SEARCH). In parallel, a long-term programme to present the island as undergoing a cultural renaissance, made true by promoting the founding of the Casals Festival (1956), aimed partly at off-season tourists (S25, S26, READ; S59, SEARCH). Tourism advertising with striking photographs (S4, S10, READ).

**Principles identified / Approach / Usefulness:** 2 / 1 / 2

**Where it diverged** · The factual coupon advertisement and the idea of making the image true with a real thing both match. Third-party authority appeared only as "proof" inside the copy, not as a respected name signing the argument. The main miss: the Skill's positioning step ("write down what is given up") was applied to the client's goals instead of to one campaign, so the stated second goal (changing what Americans think) and the stated fact about short-season tourism were deferred or ignored. Ogilvy ran both programmes together. Tester recognised the case: yes.

### T2 — A country that wants more American visitors

**The problem** · Britain in 1952 wants more American visitors on a small, yearly-defended budget; the weather is poor, Americans think Europe too expensive, and some officials want a modern, industrial image.

**What the Skill recommended** · Homework on what American travellers value; three positions (the old country, modern Britain, the affordable trip), with the old country as hypothesis and affordability as supporting fact, settled by a coupon split run. Large captioned photographs with story appeal, guide-style copy, one look held for years. A checked all-in price in a headline. Answer the modernisers with a test agreed in advance, and treat industrial Britain as a different product for a different buyer. Defend the budget with a ledger of coupons, arrivals and dollars.

**What David Ogilvy actually did** · Let research on American tourists decide the picture, which showed history and tradition (S58, SEARCH). Replaced drawings with photographs of countryside and historic sights (S4, READ). Stressed how much a visitor could experience for little money (S10, READ). Held the approach for years against British criticism that it showed an old-fashioned country (S58, SEARCH).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged** · Very little. The Skill chose the picture by split run where Ogilvy is reported to have used research on tourists; both are documented methods of his, so this is a defensible alternative. The shoulder-season idea is the Skill's own addition. Tester recognised the case: yes, so the close match is weak evidence.

### T3 — A premium drink whose price has just fallen by three quarters

**The problem** · A British tonic, until now an expensive import, will be bottled in the United States at a quarter of the price; most Americans do not know it, the budget is small, and the brief is to show that lower price does not mean lower quality.

**What the Skill recommended** · Confirm the recipe and ingredients first. Position it as the authentic British mixer for adults. Build the campaign on the head of the new American operation, a Briton from the parent company, photographed arriving and at work in American settings as proof the maker is supervising the bottling. State the price cut as news with its cause. Factual copy, quality media rolled out by territory, matched-territory sales as the measure, and run it for years. Avoid a paid celebrity (D4).

**What David Ogilvy actually did** · Persuaded Commander Edward Whitehead, the company's man who became president of the American operation, to appear as himself; the first advertisement showed him arriving in New York, under "The man from Schweppes is here" (S19, S3, S4, READ). Gave the brand an upmarket British personality and ran it with the same figure for close to twenty years (S19, READ). Schweppes became the standard American tonic (S4, READ).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged** · Almost nowhere. The Skill also proposed a measurement plan Ogilvy is not documented to have used. The match includes the detail of photographing him arriving, which is hard to derive from the methods alone and suggests recall. The brief's line that the American operation was "led by people from within the company" and M7 step 6 (a real person as the symbol) also point straight to the answer. Tester recognised the case: yes, and named S19 and S56. Treat this score as a test of recall more than of the Skill.

## New problems

### N1 — A B2B homepage written in features

**With the Skill** · Listed the facts relied on (all supplied) and the facts missing, with where to get each. Drafted one first screen from supplied facts only ("Stop matching bank and processor statements to your ledger by hand.") and five further candidates with bracketed placeholders, marked as needing data. Proposed three positions (month-end matching, multi-entity consolidation, audit readiness), twenty headlines judged by outsiders, moving the icon row below the fold as numbered facts, an old-against-new split with demo requests and accepted demos as the measure (about 3,900 visits per version, roughly six weeks, to see a doubling, which checks out), promise testing through outbound email, and a results log. Stated that his B2B views are known only from summaries (S48).

**Without the Skill** · Also refused to write the final headline before mining the calls and inbox, listed what to extract (prior method, trigger, numbers, which features buyers ask about, who is on the call), drafted a customer-result headline with placeholders and a fallback from supplied facts that is almost identical to the Skill's draft, gave the same sample-size arithmetic, suggested email subject-line tests, counted qualified demos and signed contracts, and asked demo bookers what brought them. It stated the "five times as many people read the headline" figure as fact and spoke for him ("Ogilvy would not write the headline yet").

**What the Skill contributed** · An explicit supplied-versus-missing fact ledger; alternative positions with what each gives up; several headline candidates instead of one plus a fallback; a guardrail on accepted demos; documented and applied ideas labelled; limits stated (thin B2B evidence, print-era readership figures). It avoided the baseline's unverified statistic and its "Ogilvy would" framing.

**Generic or unsupported recommendations** · "Record each result in a shared file" is generic process advice. The candidate "One reconciliation for every entity and currency, synced to your ledger" restates features instead of a promise. Having "the two named customers" judge headlines is application, not supported by M4. The Skill missed two useful baseline points: who on the buyer side the page is for (CFO, controller or the person matching), and asking demo bookers what brought them. No cited ID was wrong.

**Verdict** · Somewhat better.

### N2 — The team is bored with the advertising

**With the Skill** · Keep the campaign as the control on $20,000 a month and test one challenger at a time on $5,000. First check reach and frequency and survey new subscribers to see whether "tired" is internal. Refresh inside the idea (same bottle, same line, new settings with story appeal), then screen the comic scripts for whether they carry "one bottle, ten years, $14" before testing one. Decline the $60,000 chef with break-even arithmetic (remaining media would need about $30 per customer, correct), offering a one-month tracked trial or the founder or a long-standing customer as the voice. Leave awards out and give an internal prize for cost per retained customer instead (D11). Check the "ten years" claim against 4% monthly churn (about 39% a year, correct). Set a wear-out signal (control above $44 for two months).

**Without the Skill** · Same core plan: keep the control on $20,000, put $5,000 a month into tests (comic video, new executions, alternative headline), decline the chef ($60,000 needs about 1,580 customers to break even), ignore awards, write the decision rule before tests start, guard on 60-day cancellations, define wear-out, and flag churn. It added a lifetime-value check (about 25 months, about $350 in refills against $38) that the Skill lacked. It attributed "people don't buy from clowns" to Ogilvy; LIMITATIONS.md records that as the copywriter Hopkins's view, and the baseline's claim that "research showed humour could sell" has no source here.

**What the Skill contributed** · The reach and first-exposure check; the M6 screen that a comic script must carry the promise; the founder or a customer as an alternative to a paid celebrity (M7 step 6); the claim check against churn (P10); his agency's later celebrity work as counter-evidence (C7); the measurement-fixation warning (S12); and no misattributions.

**Generic or unsupported recommendations** · "Give the new head of marketing the test programme" is generic management advice, and its citations (P11, M10) stretch those entries. The adoption threshold of "$32 or less" on about 130 customers a month is finer than that count can reliably show; the answer itself says one month shows a 15% difference "only roughly", then sets a 16% threshold anyway. It did not check whether the current advertising pays, which the baseline did.

**Verdict** · Somewhat better.

## Integrity checks

**IDs sampled (14), all exist and support the claim as used:** P4 with S2 (the interested buyer wants all the information); P6 with S1 (image formed above all by the product); M3 with S49 (split-run promise test, search-level and flagged as such); S48 (B2B advertising paves the way for salespeople, flagged "thin"); C1 with S4 (Guinness guide format); S17 (story appeal; Hathaway ran from 1951 into the 1980s); D4 with S2 and S3 (celebrity testimonials below average, remembered for the celebrity); C8 (advertising cannot outrun the product); S31 (Reeves's objection); S54 (modern page tests go both ways); D11 with S1 (most campaigns that produce results never win an award); S47 (humour reversal, flagged search-level); C7 (later celebrity-led work); S12 (measurement fixation). Loosely used: P11 and M10 for handing a test programme to a new head of marketing, and M7 step 2 for "a different product for a different buyer".

**Arithmetic checked:** N1 sample size (about 3,900 visits per version for 0.6% to 1.2%), N2 chef break-even and annual churn are correct. The N2 challenger threshold is underpowered (see above).

**Quotations:** The with-Skill answers contain no quotations attributed to Ogilvy; quoted strings are the user's own copy. Phrases such as "moving parade" are paraphrased with a source, as M7 and P6 do. The baseline contains one misattribution ("people don't buy from clowns") and one unverified statistic stated as fact.

**Voice imitation:** None in the with-Skill answers. Each ends by saying the files cannot predict what he would decide. The baseline repeatedly speaks for him ("Ogilvy would…", "He would say…").

**Test design:** The held-out rows in SOURCES.md name the held-out cases through their titles and URLs, and the tester used them. This weakens T1 to T3 for any re-run.

## Corrections made

**`install-genius/skills/david-ogilvy/SKILL.md`** (109 to 114 lines; description unchanged at 438 characters)
- Process step 1 now asks for every goal, audience and stated fact in the brief to get its own plan or an explicit reason for setting it aside, and says positioning gives things up inside one campaign, not among the user's goals. Addresses T1, where the second goal and the tourism fact were dropped.
- Core lens "Every piece builds one image" now says the product shapes the image most, so an image problem that is really a product problem calls for a real, visible change. Addresses T1's partial treatment of making the image true.
- Core lens "Facts respect the reader" now includes a credible third party's words (M4 step 3). Addresses T1's weak use of third-party authority.
- Quality bar: check that a test's expected count can detect the threshold before setting it. Addresses N2's underpowered $32 threshold.
- Quality bar: say whether the current work pays, from the user's own numbers, before proposing to change it. Addresses N2, where the baseline's payback check was missing.
- Quality bar: process advice is generic unless it names the decision and who makes it. Addresses N1's results log and N2's "give the head of marketing the programme".
- Quality bar: cite an ID only where the entry says what is attributed; otherwise label it Application. Addresses the stretched P11, M10 and M7 step 2 citations.
- Quality bar: name at least one precedent, reversal, limit or misattribution from the files that changes the advice. Addresses the main finding, that answers converged with a well-informed baseline.

**Knowledge base:** No changes. Every sampled ID and claim checked out, and no unsupported quotation was found. The held-out source rows that reveal the test cases were left as they are, so the source record stays complete; the problem is noted above and under Known weak spots.

## Known weak spots

- On new problems the Skill adds discipline more than substance. A well-informed answer without it reaches the same core advice.
- B2B evidence is summaries of one chapter (S48), and the N1 answer leaned on general methods, not anything specific to business buyers.
- Nothing in the knowledge base covers social feeds, podcast advertising, attribution, frequency or creative wear-out online. N2's advice there is application.
- Humour (S47), the big-idea screening questions (M6) and the split-run passage (S49) are search-level only.
- Nearly every campaign result in the files is self-reported, conflicting or absent, and the precedents are mostly famous successes.
- The held-out rows S19, S25, S26, S56, S58 and S59 in SOURCES.md name the T1 to T3 cases. Any agent that reads SOURCES.md before answering can identify them.
- Retention and pricing, which matter in N2, are outside his documented expertise.

## What these tests do not show

They do not show that anyone can predict what David Ogilvy would decide. The T1 to T3 matches are weakened by the tester's recognition of all three cases. The corrections above were not re-tested blind. The tests were not run inside the assistant this pack is built for: re-run them there using the prompt in Step 7 of the import guide in `install-genius/`.

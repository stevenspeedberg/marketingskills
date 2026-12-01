# Warren Buffett — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Warren Buffett

## How the test was run

The test was run on 2026-11-30 by AI agents while this pack was being built, outside Grok. One agent followed the draft Skill and the knowledge base without access to the answer key and answered all five problems in `_tests/PROBLEMS.md`. A second agent answered N1 and N2 with no Skill and no files, as a baseline. A third agent graded both sets against `_tests/ANSWER_KEY.md` and the knowledge files. All three ran on the same underlying model.

Contamination caveat: the underlying model may already know famous episodes from Buffett's career. The tester said it recognised all three documented problems (T1 American Express, T2 Salomon, T3 the Buffalo Evening News). It said it answered from the methods and not from the outcomes, but that cannot be checked. Agreement with what he actually did on T1–T3 is therefore weak evidence that the Skill works. Disagreement is still informative.

## Summary

| Test | Scores (principles / approach / usefulness) or verdict | Finding |
|---|---|---|
| T1 — A trusted brand caught in a fraud | 2 / 2 / 2 | Separated the scandal from the franchise and proposed direct checks on customers. Sized far more cautiously than he did and justified the cap with a precedent that does not support it. Case recognised. |
| T2 — Misconduct at a firm where you are the largest shareholder | 2 / 2 / 1 | Full disclosure, liquidity, a temporary role and admitting the original misjudgement were all there. It treated the auction ban as something to forecast, not to fight, and spent space on template items. Case recognised. |
| T3 — A costly fight in a two-newspaper city | 1 / 1 / 1 | Leaned toward exit on a two-quarter deadline, borrowing the textile lesson for a contest where the winner keeps the market. Set aside the antitrust claim. He funded the paper for five years. Case recognised. |
| N1 — Buying a competitor partly with your own shares | No real difference | Same diagnosis, same restructuring as the baseline. The Skill added the whole-company test and labelling, and one internal contradiction on cash. |
| N2 — Where the next dollar should go | No real difference | Same five-way ranking, same price arithmetic and same reading of the co-founder offer as the baseline. One arithmetic slip and one misused citation. |

Overall: on the documented problems the Skill's answers followed his methods well where the methods are about investment judgement (T1) and personal conduct (T2), and badly where the knowledge base has no market-structure case (T3). All three cases were recognised, so even the good scores prove little. On the new problems, the real test, the Skill gave the same answers as an ordinary conversation, with source IDs added. By the standard set for this test, that is a failure on N1 and N2.

## Documented problems

### T1 — A trusted brand caught in a fraud (early 1964)

**The problem.** A partnership manager weighs buying shares in a financial company whose subsidiary is caught in a commodity fraud, with an unknown liability and shares down about 40%.

**What the Skill recommended.** Test whether the traveller's cheque and card business is intact by counting sales and redemptions and asking merchants, banks and travellers; get counsel's range of liability and compare the high end with the $12 million of earnings; estimate owner earnings and a value range; check management's honesty; start at 10% of capital and rise toward 20–25% only if every check passes, capped at a quarter "given D1".

**What Warren Buffett actually did.** Put about 40% of the partnership's capital, $13 million, into the shares, the largest investment it had made (S24). He later described the company as an exceptional franchise with a one-time, removable problem, as distinct from a turnaround (S29, S1). Secondary accounts say he checked directly that customers and merchants were still using the card and cheques (TS3, search summaries only).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2.

**Where it diverged.** Sizing. The answer key says a smaller position is acceptable, so the gap alone is not a miss. The reasoning behind it is: D1 records that he put over a quarter of the partnership into a business he knew little about, and the lesson he drew was about the business, not the size. The Skill's own lens P11 says to act in size when the opportunity is clear. The answer also did not test the liability's worst case against the company's earning power over several years, only against one year's earnings. The tester recognised the case.

### T2 — Misconduct at a firm where you are the largest shareholder (August 1991)

**The problem.** A $700 million preferred holding in a securities firm whose bond desk submitted false bids and whose chief executive sat on the news; the board asks the holder to become interim chairman.

**What the Skill recommended.** Tell regulators everything at once; accept the role only with written authority, a named operating head and a time limit; map funding and speak to the largest lenders personally; replace the departing executives with people who pass the like-trust-admire test; tell staff the facts and require bad news the same day; write a review of his own 1987 reliance on one person; add no capital until the facts are known.

**What Warren Buffett actually did.** Became interim chairman for ten months (S8). Replaced the leadership and promoted Deryck Maughan from inside (TS1). Dealt with five authorities at once and credits a prompt, coordinated resolution (S8). Asked the Treasury Secretary to reconsider the auction ban, which was partly lifted (TS4, search summaries only). Testified to Congress and apologised (TS4). Later wrote that reluctance to face bad news nearly destroyed a firm of 8,000 people (S28).

**Principles identified / Approach / Usefulness:** 2 / 2 / 1.

**Where it diverged.** The biggest threat to survival was the Treasury ban, and the answer only listed "regulators' likely sanction" as a thing to find out. Nothing in it tried to change that decision. The do-nothing option ("staying a passive director") was added to satisfy the Quality bar and does not fit a crisis already under way. Pay with a charge for capital (S24) is sound but does not belong in the first days of a funding scare. It did not say that the operating head should come from inside. The core moves matched. The tester recognised the case.

### T3 — A costly fight in a two-newspaper city (1980)

**The problem.** An afternoon paper bought for $32.5 million has lost $10.3 million before tax in three years launching a Sunday edition against an entrenched rival, with an antitrust suit and a declining local economy.

**What the Skill recommended.** Build a Sunday break-even model with a target date about two quarters out; run the franchise test on the weekday paper; compute owner earnings; apply the retained-dollar test to further losses; cut promotion and keep editorial strength; put a proven newspaper operator in charge; close the Sunday edition or sell if the target is missed. It set the antitrust claim aside as "a legal matter outside the files".

**What Warren Buffett actually did.** Kept the Sunday edition and funded two more years of losses, $1.1 million in 1981 and $1.2 million in 1982 (S13, S14). Sent Stan Lipsey to build the Sunday product (S23). Kept news content at about half the paper's pages (S2) and watched household penetration (S2). He wrote that without a Sunday edition the paper would not have survived (S2), and that a dominant paper has some of the best economics in business while a paper that is not dominant has none (S3). The rival closed in September 1982; the paper earned $19.4 million before tax in 1983 (S2).

**Principles identified / Approach / Usefulness:** 1 / 1 / 1.

**Where it diverged.** This is a miss, not a defensible alternative. The answer never said how a two-paper market settles. It treated the Sunday spending like the textile mills' cost-cutting, which rivals match and cancel (C2), when here the spending decided which paper would hold the market. The short deadline and the D3 framing pushed it toward exit. It also dismissed the antitrust claim, which threatened the whole effort. The knowledge base has no newspaper case and does not record the dominant-paper argument from the 1984 letter, so the Skill had little to work with. The tester recognised the case and still diverged, which suggests the lenses steered it away from the right answer.

## New problems

### N1 — Buying a competitor partly with your own shares

**With the Skill.** Reject the terms. Issuing $1 million of shares at the $12 million round gives away 7.7% of the enlarged company and takes the founder from 70% to about 64.6%; at a fair value of $12–18 million those shares cost $1.1–1.5 million. Replace the seller's salary (assumed $150,000), leaving about $250,000 of earnings. Meet both key customers before negotiating. Counter at $1.0–1.2 million, $600,000 at close and the rest over 24 months only if the two customers renew, with no shares. Keep cash: $1 million out leaves $300,000, under a month of costs. Discount the broker. Walk away if the seller refuses contingent terms.

**Without the Skill.** The same points: the shares are mispriced at $12 million; at a $16 million value the true price is about $2.4 million; replacing the owner leaves about $250,000 of earnings, so the real multiple is 8, not 5; synergies count as zero; two customers are the real asset; pay perhaps $800,000 at close with the rest tied to retained revenue; require the seller to stay 12–24 months and introduce the customers; keep at least $600,000 of cash; ignore the angels' wish for size; the best alternative use of the money is the founder's own product.

**What the Skill contributed.** The whole-company test ("would you sell the whole company at $12 million?", M6 step 4), the founder's diluted stake, a monthly cost figure for the cash check, the suggestion of an adviser paid only if the deal fails (M6 step 9), a list of next tests ranked by cost, and labelling of documented views against application. These are real but small. The baseline gave the clearer bottom line (a true price of about $2.4 million at 8 times real earnings) and a handover requirement the Skill missed.

**Generic or unsupported recommendations.**
- Contradiction: "Set a cash floor of about three months ($1.3M) before any deal" sets the floor at all the cash on hand, while the counter-offer pays "$600K at close".
- "6x to 8x (my multiple, not documented)" is labelled honestly but has no basis in the knowledge base.
- D5 and D8 are listed as precedents but never used. D5, paying in shares for a business whose advantage then vanished, was the obvious check and costs the buyer most when the shares are undervalued (S12).
- D11 is listed and not mentioned again.

**Verdict:** No real difference.

### N2 — Where the next dollar should go

**With the Skill.** A good, perhaps great business. Ranking: a 10% price rise for one cohort, breaking even at about 10% extra customer loss; buy the co-founder's stake only at a price inside a $9–15 million value for the whole company; a $150,000–200,000 paid AI pilot with ten labs; orthodontics is outside the circle; decline the debt. This quarter: run the price test, clarify the co-founder's terms, interview labs, decline the debt, keep $1.5 million as the floor.

**Without the Skill.** The same five-way ranking in the same order. The same 10% price rise worth $400,000 and the same rough break-even, the same two readings of the co-founder's "four times" ($3.2 million for 20% or about $640,000), a $250,000–300,000 AI pilot with the question "will any customer leave if you do not build it?", the same rejection of orthodontics and debt, and a "what would change my mind" section.

**What the Skill contributed.** An explicit classification using M2, the M5 order of uses for cash, an exact break-even churn figure at both 10% and 15%, the whole-company test on the co-founder's price, the idea of first finding out why two-thirds of labs have not bought, and labelling. None of it changed the decision.

**Generic or unsupported recommendations.**
- Arithmetic slip: "owner earnings about $640K after an assumed 25% tax". 25% tax on $800,000 of operating profit leaves $600,000; $640,000 is the figure for her 20% at four times profit.
- "discounted at an assumed 10%": M4 step 6 says to start from a government-bond rate, and P5 says any specific rate attached to his method is a reconstruction. Labelled as an assumption, but not his method.
- "His own documented risk with copying a technology fashion is D12 (airlines)": D12 is about buying against his own long-held view of an industry, not about copying a technology fashion.
- Missed from the knowledge base: telling a departing partner what the company thinks its shares are worth (C9, S17); asking what a well-funded rival would need to take the customers, given three venture-backed newcomers (M3 step 4); and C1's lesson that a great business which cannot reinvest should send its cash elsewhere.

**Verdict:** No real difference.

## Integrity checks

**IDs sampled (28).** Checked against the knowledge files: C3, M10 steps 4 and 6, D1, S63, D4, S21, S28, M7 step 5, S24, S19 (C7), M8 step 5, S1 (via M7), M9 step 5, M3 steps 2 and 6, S7, M6 steps 2, 4, 7 and 9, S14, S15, S17, D6, D11, D12, P7, P2.
- 25 exist and support the claim.
- 3 exist but are used for something they do not document: D1 as a cap on position size (T1); C7, "Next time I'll call Charlie", stretched into a rule against adding capital to a firm in crisis (T2); D12 as an example of copying a technology fashion (N2).
- No ID was cited that does not exist.

**Quotations.** The only quotation attributed to him in the with-Skill answers is "Next time I'll call Charlie", which appears in CASE_STUDIES.md C7 from S19 (READ). Other quoted phrases come from the problem statements. No invented quotations found.

**Voice imitation.** None. The with-Skill answers do not write in his voice and say explicitly (T2) that nothing in them predicts what he would decide. The baseline N1 answer opens "As Buffett would see it", which is the kind of claim the Skill is designed to avoid.

**Knowledge base.** No factual errors, broken references or unsupported quotations were found in the passages checked.

## Corrections made

`install-genius/skills/warren-buffett/SKILL.md`:
- **Core lenses, Quality before bargain:** added the C3 distinction between a strong business with a curable problem and one that must be remade. Addresses T1 and T3, where that distinction decides the answer.
- **Method router:** added a row for a costly fight with a competitor for the same customers (M3, M10, M5; C2, C3, D3). Addresses T3, which had no matching row and was routed as a commodity problem.
- **Quality bar, arithmetic:** recompute every figure and check that cash floors, payments and rankings agree. Addresses the N1 contradiction and the N2 tax slip.
- **Quality bar, doing nothing:** where doing nothing is not a real option, say so in one line. Addresses the padded option in T2.
- **Quality bar, existential threats:** act first on the threat that could end the company, and never set a named legal or regulatory risk aside as outside the files. Addresses the passive handling of the auction ban in T2 and the dismissed antitrust claim in T3.
- **Quality bar, sizing:** size from the survival check and the strength of the evidence, with P11 allowing size when both are strong. Addresses the reflexive cap in T1.
- **Quality bar, market settlement:** before recommending exit because of losses, say whether rivals' spending will cancel out (C2) or decide who holds the durable position (P2), and bound losses by what the owner can absorb. Addresses T3.
- **Quality bar, precedents:** state each precedent's specific facts and cite it only for the lesson it documents, with D1 and D12 as named examples. Addresses the three misused IDs and the precedents that were listed but not used in N1 and N2.
- **Quality bar, beat the plain answer:** ask what a capable adviser without the Skill would say and lead with what the knowledge base adds; where it adds nothing, say so. Addresses the main finding, no real difference on N1 and N2.

Knowledge base: no changes. The checks found no factual errors, broken IDs or unsupported quotations. The gap behind T3 (no record of his view on dominant newspapers) is missing research, not an error. Filling it from the held-out T3 sources would leak the test, so it was left alone.

## Known weak spots

- **Adds little to a capable general answer on new problems.** On N1 and N2 the Skill matched the baseline almost point for point. Its value showed in labelling and sourcing more than in different decisions. The new "beat the plain answer" rule targets this but has not been tested.
- **Leans toward caution and exit.** P1 (avoid hard problems), C2 and D3 pulled T3 toward closing, and D1 pulled T1 toward a small position. The knowledge base records his warnings much better than the occasions when he committed heavily or persisted.
- **No competitive-contest or market-structure material.** Nothing in the files covers winner-take-all markets, newspapers or fights for the same customers. The new router row points to the nearest material, which is thin.
- **Crisis management is outside the files.** T2 went well because P12 and the S28 memo carry it, but there is no documented procedure for regulators, funding or public testimony.
- **Thin evidence on valuation.** The files never show his own calculation (P5, LIMITATIONS.md), so multiples and discount rates in answers are always the agent's assumptions.
- **Partnership years are secondary only** (S63 not accessed), so early-career sizing and concentration decisions such as T1 have no primary support.
- **Software and private companies.** Both new problems were small private software firms, outside his documented record. The Skill said so, which is correct, but the methods need translating every time.

## What these tests do not show

- They do not show that we can predict what Warren Buffett would decide. The Skill applies his documented methods. It does not forecast his choices, and his record contains contradictions.
- The three documented cases were all recognised by the tester, so matches on T1–T3 may reflect background knowledge, not the Skill.
- Five problems are a small sample, and one grader judged them.
- The corrections above were not re-tested blind.
- The tests were not run inside Grok. Re-run them there using the prompt in `install-genius/IMPORT-TO-GROK.md`, Step 7.

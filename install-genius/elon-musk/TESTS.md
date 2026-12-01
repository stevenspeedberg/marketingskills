# Elon Musk — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Elon Musk

## How the test was run

The test was run on 2026-12-01 by AI agents while this pack was being built, outside Grok. Three agents took part:

- One agent followed the draft Skill and read the knowledge base. It did not have access to the answer key.
- A second agent answered N1 and N2 with no Skill and no files.
- A third agent graded both sets of answers against the answer key.

Both answering agents ran on the same underlying model.

**Contamination caveat.** The underlying model may already know famous historical cases. The tester said it recognised all three documented problems (T1–T3) from background knowledge: the Super Heavy booster, Tesla's 2014 patent policy and the early SpaceX actuator story. It said that memory may have steered which option it ranked first. So agreement with what Musk actually did in T1–T3 is weak evidence that the Skill works. N1 and N2 were invented for this test and carry no such risk.

## Summary

| Test | Result | Finding |
|---|---|---|
| T1 — Recovering a very large booster | Principles 2 · Approach 2 · Useful 2 | Deleted the legs and moved recovery onto ground hardware at the launch mount, with a staged test path and the pad-damage risk named. Matches the tower catch. The case was recognised. |
| T2 — The patent portfolio | Principles 2 · Approach 2 · Useful 2 | Recommended a no-lawsuits pledge for good-faith users while keeping ownership, and named build rate, cell supply and engineers as the lasting advantage. Matches the 2014 decision, including the "good faith" condition, which points to memory. Two recommendations were padding. |
| T3 — A supplier's $120,000 quote | Principles 2 · Approach 2 · Useful 2 | Cost teardown, a floor of $1,000–4,000, a build-it budget of $3,000–20,000 with a fallback. Matches the documented outcome. The case was recognised, and the internal schedule (4–10 weeks) was far shorter than the nine months it took. |
| N1 — Small software team | Somewhat better | The baseline made almost the same cuts in the same order. The Skill added named owners outside the company (regulator, audit contracts), a question to the auditor about the sign-off, restore paths and a full-billing-cycle test. It missed the revenue check that the baseline made. |
| N2 — Hardware cost and ship date | No real difference | Same core moves in both: decline the fixture on the same arithmetic, drop Bluetooth, replace the machined housing, cut parts, give a range and not a date. The baseline was better on price, cash and the pump. The Skill was better on who owns the Bluetooth requirement, regulator-owned rules and summing the savings honestly. |

**Overall.** The Skill produces disciplined, well-cited answers that keep documented views apart from its own application, and it never claims to know what Musk would decide. The no-Skill baseline did make that kind of claim ("Here is the order he would likely push"). But the underlying model already knows the five-step process and the "idiot index", so on new problems the Skill does not lead to different decisions. Its added value is guardrails: owners, restore paths, precedents, labelled assumptions. The T1–T3 scores are high but cannot be separated from the tester's memory of the cases.

## Documented problems

### T1 — Recovering a very large booster for rapid reuse

**The problem.** A launch company that already lands boosters on legs is designing a far larger, fully reusable booster that should fly again about an hour after it returns. Scaling up legs and transport would add mass, cost and turnaround time.

**What the Skill recommended.** List every recovery requirement with a named owner. Run the limit case on turnaround (at least 336 hours today against a one-hour goal), which rules out transport and leg servicing. Test three deletions: the legs (ground hardware at the mount catches or supports the booster on hard points it already has), the ship and remote pad, and road transport. Approach the mount only after precise touchdowns at sea meet numbers set in advance. Ask structures, guidance and pad engineers what is wrong with the plan. Leave inspection manual for now. It named D6 (a novel mechanism delaying a vehicle) and the damaged launch pad on the first Starship flight (S42) as warnings.

**What Elon Musk actually did.** In December 2020 he said SpaceX would catch the Super Heavy booster with arms on the launch tower, with no landing legs. This saves the mass and cost of legs and lets the booster go straight back on the launch mount (S61, search level, paraphrased from news reports). The first catch succeeded on the fifth Starship flight on 13 October 2024 (S62, READ). Turnaround of about an hour has not been shown in any source read.

**Principles identified:** 2 · **Approach:** 2 · **Usefulness:** 2

**Where it diverged.** In substance it did not: it deleted the legs, returned the booster to its mount, tied this to mass and turnaround, named the site risk and proposed a staged test path. The answer key gives full marks for this. It stopped short of naming the tower itself as the catching structure ("catches or supports"). "Leave between-flight inspection manual" fits P5 but sits awkwardly with a one-hour goal; it reads as a Quality-bar requirement being met, not as an insight. The tester recognised the case, so the match is weak evidence.

### T2 — What to do with the patent portfolio

**The problem.** An electric-car maker holds several hundred patents filed to stop large carmakers copying it. The feared copying has not happened, and the mission depends on the whole industry building electric cars.

**What the Skill recommended.** Name the mission's real limiting factor: the industry's output, not rivals' copies. Stop enforcing the patents against anyone using the technology in good faith, while keeping ownership. Keep filing defensively, and leave patents pledged to lenders or cross-licensed alone. Define the lasting advantage as build rate and cost per car, cell supply from the battery factory, and density of capable engineers. Run a negative-feedback review with the shareholders and staff who object. It flagged legal effect and investor communication as outside the Skill, and cited C8 (Hyperloop published openly, never built) as a warning that openness alone does not create adoption.

**What Elon Musk actually did.** On 12 June 2014 he published "All Our Patent Are Belong To You" on Tesla's blog. Tesla pledged not to start patent lawsuits against anyone who wants to use its technology in good faith. He argued that the real competition was the flood of petrol cars and that the fear behind the patents had proved wrong (S60, search level, paraphrased from news reports).

**Principles identified:** 2 · **Approach:** 2 · **Usefulness:** 2

**Where it diverged.** The decision, the reasoning from the real competitor and the advantage all match. The "good faith" condition is the real pledge's own condition, which points to memory more than method; the tester admitted its conclusion was not an independent derivation. Two recommendations were padding forced by the Quality bar: "delete patent counts as an engineering goal and the monitoring budget" (assumed to exist) and "run M2 on the portfolio" with no figures and a ratio it admitted it could not compute. One precedent citation was loose: D12 (dated self-driving forecasts) was cited for how to word a pledge.

### T3 — A supplier's quote for a flight component

**The problem.** A young rocket company selling launches at $6–7 million is quoted $120,000 for an electromechanical actuator by an established supplier. A new engineer with no flight-hardware experience has to source it.

**What the Skill recommended.** Tear the part down on paper within days: motor, screw or gears, bearings, sensor, housing, electronics, with a floor of $1,000–4,000 (assumption), cross-checked against materials being about 2% of a rocket's price (S48, self-reported), which gives $2,400. Ask the supplier to itemise the quote. Test three deletions (excess life and heritage requirements, the custom design, supplier-run acceptance tests). Tell him to build it with a budget of $3,000–20,000, a named senior reviewer and an internal target of 4–10 weeks to a bench-tested unit. Test to failure before flight, and keep the quote open until the in-house unit passes. It stated the general rule (treat a critical-path quote as a claim, compute the floor, make or adapt where the ratio is large and failure is cheap to test) and its limits (non-critical parts, real qualification work, regulator-owned requirements, crewed flight, an engineer whose time is the limiting factor).

**What Elon Musk actually did.** He rejected the quote, said the part was no more complicated than a garage-door opener, and set a budget of $5,000. Steve Davis took about nine months and built it for $3,900; it flew on Falcon 1 (S63, search level, paraphrased; usually credited to Vance's biography, S57, not accessed).

**Principles identified:** 2 · **Approach:** 2 · **Usefulness:** 2

**Where it diverged.** The method, budget scale and rule match the answer key's strong answer. The tester recognised the anecdote and said it did not use the remembered figures, but its floor and budget bracket them, so that cannot be confirmed. Two real divergences: the internal target of 4–10 weeks was far from the nine months the part took, and the cost of the engineer's time was raised only as a limit on the rule, not counted in the budget. Keeping the supplier quote open is a defensible hedge that Musk did not need.

## New problems

### N1 — Where can a small software team remove complexity and cost?

**With the Skill.** An owner table for every service, feature, flag and release step, with health-privacy law (regulator) and the security audits (two customer contracts) marked as not deletable. Cancel the reporting rewrite, the AI assistant and the $2,500 test tool. Hide the report builder for new accounts and offer CSV export, watching the 25 clinics that use it. Remove the search cluster and queue, but run a full billing cycle first, because D9 shows rarely used redundancy passes quick tests. Merge 14 services towards two to four, with a floor of $1,500–2,500 a month against $9,800 (ratio 4–6.5, labelled assumption). Classify the last 16 incidents by cause. Give the sign-off a named owner and ask the auditor whether it is a required control before replacing it. Keep buying commodity third-party services. All labelled as an application of hardware evidence, with D10 as the warning and no staffing change.

**Without the Skill.** The same five-step order and the same diagnosis that the roadmap runs it backwards. Cancel the rewrite, retire the report builder, postpone the AI assistant, skip the test tool. Remove low-use features in batches, starting with those that drive the $3,100 of third-party spend. Fold flags into tiers. Merge to one deployable, replace search and queue with the database, move off Kubernetes; infrastructure should cost $1,500–3,000. Sort incidents by cause. Check revenue as well as usage before deleting. A caution from the Twitter microservices shutdown in 2022 (from memory, not sourced).

**What the Skill contributed.** Requirement owners outside the company, kept explicitly; the question to the auditor about the sign-off, which the baseline would have deleted as indefensible; a stated way to notice and restore each deletion; the full-billing-cycle test drawn from D9; a cost floor expressed per clinic ($23 against $4–6); ranked next tests; clean labelling of documented views and application. It also avoided claiming what Musk "would" do, which the baseline did twice.

**Generic or unsupported recommendations.** "Keep buying text, video, documents and signatures … check usage against list prices" is generic and less specific than the baseline's line-by-line usage check. "Shorten releases from three weeks towards one to seven days" would fit any team. "Two incidents a week suggest it does not [prevent outages]" is an inference with no support. Incident classification was cited as M4, but M4 asks for direct observation of one instance, not a tally. The Skill did not check what share of revenue the report-builder clinics represent, which the answer key and the baseline both ask for, and it set the 22 low-use features and the flags aside instead of proposing to delete any.

**Verdict:** Somewhat better.

### N2 — A hardware product that costs too much to make, with a ship date looming

**With the Skill.** $61 (36%) must come out; cash of $457,700 from backers against $855,000 for 5,000 units. Decline the fixture: 30,000 units to break even, $36 a unit across the first order. Survey backers on Bluetooth, because if the campaign promised it the backers own that requirement; removing it could take out two of three boards. Replace the machined housing with one moulded or drawn body. Cut 96 parts and 23 screws towards 55–65 and under eight, timing ten hand builds. Get three quotes for the pump and buy, not make. Ship backers' units in a plain protective box. Requote the simpler design with two more manufacturers. Tell backers the date will not hold and give a window tied to tooled samples, keeping the internal target separate. Savings sum to $41–62, so landed cost of $109–130: under $110 needs nearly every saving at the top of its range. Food-contact and battery rules are regulator-owned. Retail price and the tone of messages are flagged as outside the Skill.

**Without the Skill.** The same fixture arithmetic, the same refusal to raise the price first (because it does nothing for backers at $199), delete Bluetooth (and perhaps a smaller battery), replace the housing, halve the parts, open up the pump and ask what is inside it, trim packaging, carafe and filter, renegotiate last; $53–69 of savings. Cash: $855,000 at $171 and still $550,000 at $110, so ask for a smaller first run. At $249 retail there is no room for a retailer's margin. Tell backers now, explain the redesign, offer refunds to those who backed for Bluetooth, give milestones and a range, update every two weeks.

**What the Skill contributed.** Treating the backers as owners of the Bluetooth requirement, and the survey as the test; regulator-owned constraints named; the plain backer box and a transit test; an honest total that says the target is only just reachable; separate internal and public dates backed by D12 and D11.

**Generic or unsupported recommendations.** "Get three open-market quotes for the $22 pump" and "Requote the simpler design with two more manufacturers" are the generic "get competing quotes" answer; the baseline did the first-principles step the Skill skipped (what is inside the pump). The materials floor of $25–35 for the whole unit, including a bought pump, three boards and a battery pack, is labelled an assumption but looks low. Using M9 for "a first batch of 2,500–3,000 for backers, then a redesign" stretches the method: M9 starts with a premium product that funds the next one, not a batch sold near cost. By setting price aside as out of scope, the Skill also skipped the arithmetic that the backers' $199 leaves almost no margin at $171, which the answer key asks for and the baseline gave.

**Verdict:** No real difference.

## Integrity checks

**IDs sampled (19).** P4 and S15 (the best part is no part), S30 (about 30% payload for reuse), C3 and S19 (deleting parts cut mass and raised thrust), C2 and S30 (landing tests on working missions), S42 (first Starship flight damaged its pad), D6 and S21 (door delay of about 18 months, supplier lawsuit, "hubris"), C8 and S24 (Hyperloop left to others, none in service), S48 (materials about 2% of a rocket's price, self-reported), S29 (off-the-shelf parts at founding), M5 step 7, D2 and S16 (corroded nut), C5 and S55 (a requirement nobody owned), D9 via P4 (rare-condition redundancy), D10 and S26 (staff asked back within two days), M5 step 6 (keep buying commodities), C4 and S20, D7 with S11 and S50, C9 and S28, M6 step 7. All exist and support the claim made. Four citations were loose: D11 in T1 (Cybertruck demand, cited for whether a fast turnaround is needed), D12 in T2 (dated forecasts, cited for wording a pledge), M4 in N1 (cited for a ticket tally) and M9 in N2 (cited for a near-cost batch). M6 step 7 (separating internal and public dates) is marked in METHODS.md as the knowledge base's own addition; the answers cited it as a method without noting that.

**Quotations.** The with-Skill answers quote no words of Musk. The one quoted word, "hubris", is Tesla's, correctly attributed (S21, READ). "The best part is no part" appears as a paraphrase with its source (S15, READ). No invented quotations were found.

**Voice imitation.** None. Each answer separates "Documented:" from "Application:" and says it does not predict what Musk would decide. The no-Skill baseline, by contrast, wrote "Here is the order he would likely push" and "Musk would have the founder at the factory", which the Skill's rules forbid.

**Knowledge base.** One inconsistency found: METHODS.md (M6 worked example) said Starship flew 15 times "before placing an operational payload in orbit", while DECISIONS.md D8 and S42 give the first operational payload as 28 September 2026, before the 15th flight. Corrected below. The test also noted that TESTS.md, listed in the Skill, did not exist yet; this file fills that gap.

## Corrections made

`install-genius/skills/elon-musk/SKILL.md`:
- **Core lenses, Limiting factor:** observe one instance end to end (a build, a release, an incident) instead of tallying reports. Addresses N1, where M4 became a ticket count.
- **Method router:** added a row for a policy, asset or safeguard kept from an earlier stage (M1 steps 1–4, M3, M4; C5, D7, C8). Addresses T2, which had no matching row.
- **Quality bar, deletions:** check the share of revenue, not only usage, of the people who lose a feature. Addresses the missed revenue check in N1.
- **Quality bar, cost numbers:** if a figure is unknown, name who holds it and do not make "find the number" a recommendation. Addresses the padded portfolio teardown in T2.
- **Quality bar, bought-in lines:** run M2 on a large bought component before asking for more quotes; "get competing quotes" alone is generic. Addresses the pump and requote lines in N2.
- **Quality bar, unit arithmetic:** compute margin per unit and cash for the order at every price the user has; pricing strategy is out of scope, the arithmetic is not. Addresses the backers' margin point the Skill skipped in N2.
- **Quality bar, precedents:** cite a failed precedent only where it shares a stated fact with the case, say so if none fits, and use M9 only where a buyer pays a premium for an early version. Addresses the loose D11, D12 and M9 citations in T1, T2 and N2.
- **Quality bar, beat the plain answer:** ask what a capable adviser without the Skill would say, lead with what the knowledge base adds, and say so where it adds nothing. Addresses the main finding: the baseline reached the same decisions on N1 and N2.

Knowledge base:
- `install-genius/elon-musk/METHODS.md`, M6 worked example: the Starship sentence now gives 15 flights by 14 November 2026 and the first operational payload on 28 September 2026 (S42), matching D8. No other factual errors, broken IDs or unsupported quotations were found.

## Known weak spots

- **The Skill adds guardrails, not ideas.** The underlying model already knows the five-step process and the "idiot index". On new problems the Skill improves safety and sourcing, not the decisions themselves.
- **Software evidence is thin.** Almost every documented case is hardware or factories; software rests on Twitter and self-driving (LIMITATIONS.md). Every software recommendation is an application.
- **No documented view on intellectual property, partnerships or standards.** The T2 answer had to work by extension, and said so.
- **Internal schedules come out short.** The T3 target of 4–10 weeks against nine months shows the Skill copies the aggressive internal schedule well and has no data to calibrate it.
- **Cost floors for consumer and electronic parts are guesses.** The knowledge base has floors only for batteries, rocket materials and steel against carbon fibre, all self-reported. Floors elsewhere are labelled assumptions and may be far off, as the N2 materials floor appears to be.
- **Much of the method record is second-hand.** The algorithm and the "idiot index" come largely through Isaacson's biography (not accessed) and summaries of it; the fibreglass-mat example rests on secondary write-ups.
- **Scope edges.** Pricing, backer and customer communication, people management and safety trade-offs are outside his documented expertise. The Skill now does the arithmetic around price, but it cannot advise on price itself.

## What these tests do not show

They do not show we can predict what Elon Musk would decide. The T1–T3 agreement is weakened because the tester recognised all three cases. The corrections above were not re-tested blind. The tests were not run inside Grok: re-run them there using the prompt in `install-genius/IMPORT-TO-GROK.md`, Step 7.

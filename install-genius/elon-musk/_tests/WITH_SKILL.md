# Elon Musk — answers with the Skill

Run date: 2026-12-01
Knowledge files read: `install-genius/skills/elon-musk/SKILL.md`, `METHODS.md`, `PRINCIPLES.md`, `DECISIONS.md`, `CASE_STUDIES.md`, `LIMITATIONS.md`, `PROFILE.md`, `SOURCES.md`. `TESTS.md` is listed by the Skill but does not exist, so it was not read.

## T1
**Recognised from background knowledge:** yes — I recognise this as SpaceX's Super Heavy booster and know how it was later recovered. The answer is worked from M1, M3, M6 and M7, but that knowledge may have steered which option I rank first.
**Methods and principles used:** M1, M3, M6, M7, M8; P3, P4, P5, P6, P11, P12; C2, C3, C7; D6, D7, D11, D12

**Read of the situation:** The goal is flights per booster per day. The plan on the table scales up a recovery method designed for a smaller rocket. Two inherited requirements drive the mass and the turnaround: the booster carries its own landing gear, and it lands somewhere other than its launch mount. Both should be questioned before anyone designs bigger legs (P5).

**Assumptions to challenge:**
- "A booster must carry legs." Owner unknown; inherited from the current rocket. Documented: his rule is that the best part is no part (P4, S15). Application: ground equipment could take the landing loads at no payload cost.
- "It lands away from the mount." Owner unknown. Any range-safety rule behind it belongs to a regulator and stays.
- "Reuse costs 30% of payload" (user's figure; S30 gives the same). That is the current design's price.
- "Turnaround is an operations problem." Application of P6: it is decided by the design.

**Recommendations:**
1. **This week, list every recovery requirement with a named engineer beside it:** legs, touchdown loads, landing accuracy, distance from the mount. Why: M1 steps 1–2 (S1, S11). Test: each owner gives the reason and the evidence. Change of mind: a line owned by a regulator or contract is negotiated, not deleted.
2. **Run the limit case on turnaround.** Actual: weeks to months, at least about 336 hours if "weeks" means two (user's). Floor: about one hour (user's ambition; mostly propellant loading and checks, assumption). Ratio: 336 or worse. Transport, crane lifts and leg servicing cannot fit in the floor, so the limit design brings the booster back to its own mount. Why: M3, P12 (S2, S6). Change of mind: flight demand never needs sub-day turnaround (D11).
3. **Test three deletions before any optimisation.** (a) Landing legs: ground hardware at the mount catches or supports the booster on hard points it already has. You would notice legs were needed if reinforcement for catch loads outweighs them; restore through a leg-attach interface kept on early boosters. (b) The ship and remote pad: needed if performance cannot cover the flight back; restore by keeping the ship in service. (c) Road transport and re-stacking: returns automatically if (a) fails. Why: M1 step 3, M7; in C3 deleting parts cut mass and raised thrust (S19).
4. **Earn the right to approach the site.** First fly a soft touchdown onto a marked point at sea. Approach the mount only when measured position error and engine-relight reliability meet numbers set beforehand; otherwise divert automatically. Why: M6; C2 tested landings step by step on working missions (S30). The first Starship flight badly damaged its own pad (S42).
5. **Ask structures, guidance and pad engineers only for what is wrong with it,** with no penalty for the answer, and write down the observation that would prove each objection. Why: M8, P11.
6. **Leave between-flight inspection manual for now.** Why: P5; D7 failed by automating first (S50).

**Documented vs. application:** Documented: the five-step order, deleting first, thinking in the limit and incremental landing tests (S1, S15, S2, S30). Application: ground-side catching and return to the mount are this Bot applying those ideas. This is not a prediction of what Elon Musk would decide.

**Limits:** D6 is the warning: a novel mechanism, the falcon-wing doors, delayed a vehicle by about 18 months (S21). A catching mechanism carries that risk, and a failed attempt damages the site the user says is slow to repair. C3 notes that integrated designs are harder to inspect. Range safety and environmental permits are regulator-owned (C7) and outside this Skill. No dates are offered; his schedules are a documented weak point (D12).

**Next tests (cheapest first):**
1. Requirement-owner table: days, high learning.
2. Mass comparison of scaled legs against reinforced catch points: two to four weeks, internal target only.
3. Ground rig catching a dummy mass: moderate cost.
4. Precision touchdown at sea on a test flight: highest cost, decisive.

## T2
**Recognised from background knowledge:** yes — I recognise this as Tesla in 2014 and know the policy it announced. I worked from M1, M3, M4 and the precedents, but my conclusion points the same way as the outcome I remember, so it is not an independent derivation.
**Methods and principles used:** M1, M2, M3, M4, M8; P3, P4, P6, P8, P9, P10, P11; D4, C8, D10, D12

**Read of the situation:** The patents answer a requirement the company set for itself: stop large carmakers copying. The evidence for it has not appeared; by the user's figures, rivals' electric programmes are under 1% of their sales. The mission is limited by how few electric cars the whole industry builds. Patent law and licence drafting are outside this Skill, so this is an engineering-strategy reading only.

**Assumptions to challenge:**
- "Patents are our defence." Owner: the chief executive and board, who set it. Documented: P3 includes questioning your own requirements (S11). Its stated reason has not been observed.
- "Our competitors are other electric-car makers." Application of M3: at the limit, the rival is tens of millions of petrol cars a year (user's figure).
- "A patent is a lasting advantage." Documented: all designs are wrong to some degree (P11, S15). Application: a patent fixes one design; the advantage is the rate of improvement and the factory.
- "If we open the technology, others will use it." See C8 below.

**Recommendations:**
1. **Name the mission's limiting factor.** Why: M4, P9 (S2, S8). Company output is not given; at tens of thousands a year (assumption) against tens of millions (user's), the ratio is about 1:1,000. Test: ask engineers at three large carmakers what blocks their programmes. Change of mind: they say battery cost, not patents; then the policy is harmless but will not move the mission.
2. **Delete the enforcement policy and keep the patents:** no lawsuits against anyone using the technology in good faith. Why: M1 steps 3–4, P4 (S1). You would notice it was needed if a large maker ships a copy at volume while our cars sit unsold. Restore: ownership is kept, so enforcement can resume against bad-faith use; counsel must confirm how reversible a public pledge is.
3. **Delete patent counts as an engineering goal and the budget for monitoring infringement** (assumption that both exist; owner unknown, so trace before removing). Notice: a copied design we learn about late. Restore: reinstate the budget line.
4. **Keep filing where it stops others patenting our work against us.** Owner: general counsel. Patents pledged to lenders or cross-licensed are contract-owned; do not touch them.
5. **Define the lasting advantage as three measured things:** cost and build rate per car (P6, S15), cell supply from the battery factory (P8, D4, S5), and density of capable engineers (P10, S15). Test: track cost per kWh and weekly output against each entrant. Change of mind: an entrant matches both within one model cycle.
6. **Run M2 on the portfolio:** annual filing, maintenance and legal cost (unknown; ask finance) against licence income (assumed zero). A floor and ratio cannot be stated until finance supplies the actual figure.
7. **Run M8 with the shareholders and staff who object.** Ask only what is wrong and write down what would prove them right.

**Documented vs. application:** Documented: the battery-factory reasoning, questioning requirements, production as the hard problem (S5, S11, S15). Application: the knowledge base holds no documented view of his on patents, so every recommendation here is this Bot's extension. It does not predict what Elon Musk would decide.

**Limits:** Legal effect, investor communication and recruiting messages are outside his documented expertise; use the Bot's normal approach for those. C8 is the warning: he published the Hyperloop concept for others to build and no commercial system exists (S24). Openness did not create adoption. D10 shows the deletion of something others valued coinciding with lost business value. A pledge is a public promise; word it with conditions (D12).

**Next tests (cheapest first):**
1. Evidence review of the "defence" requirement with its owners: days.
2. Finance tally of portfolio cost and income: about a week.
3. Conversations with rival engineers and suppliers: two to four weeks.
4. If counsel says a pledge cannot be undone, open one family first, such as charging hardware, and watch adoption for 6–12 months: slow, most informative.

## T3
**Recognised from background knowledge:** yes — I recognise this as an early SpaceX anecdote and remember roughly how it ended, including figures. I have not used those figures; the numbers below come from the teardown method and should be replaced by the engineer's own.
**Methods and principles used:** M1, M2, M4, M5, M6, M8; P1, P2, P3, P8, P11; D1, D2, C6, D6, D7

**Read of the situation:** The quote was obtained by analogy: it is what the industry pays. At a $6–7 million launch price (user's), one $120,000 part is 1.7–2% of revenue, and a vehicle has many parts. The company cannot let supplier prices set its cost, but the engineer has never built flight hardware, so the instruction has to include support and a fallback.

**Assumptions to challenge:**
- "The quote is the cost." Documented: a quoted price is treated as a number to attack, not a limit (P2, S12, S48).
- "Flight hardware comes from aerospace suppliers." Owner unknown, probably industry habit. Documented: SpaceX's founding approach used off-the-shelf commercial parts where they would do (S29).
- "The specification is right." Who, by name, set the load, stroke, life and environment figures sent to the supplier (P3, S11)?
- "A new engineer cannot do this." Partly fair: M5 step 7 says start with people who have built such things.

**Recommendations:**
1. **Have him tear the part down on paper within days.** Why: M2 steps 1–4. Constituents: motor, screw or gears, bearings, position sensor, housing, drive electronics. Floor: $1,000–4,000 at catalogue prices (assumption, unchecked). Cross-check: materials were about 2% of a rocket's price (S48, self-reported, illustrative), and 2% of $120,000 is $2,400. Ratio: roughly 30–120. Change of mind: a floor above about $40,000.
2. **Ask the supplier to itemise the quote** and name the requirement behind each line. Why: M2 step 5; S54 warns that testing and certification are real costs.
3. **Test three deletions.** (a) Service-life and heritage requirements beyond one flight plus margin (owner unknown; trace first). Notice: the bench life test fails; restore the specification line. (b) The custom design: adapt a commercial industrial actuator. Notice: it fails vibration or thermal tests; restore by buying the quoted part. (c) Supplier-run acceptance testing: use our own stand; restore by paying for theirs. Why: M1 steps 3–4 (S1).
4. **Tell him to build it,** with three to five times the floor, about $3,000–20,000 (assumption), a named senior reviewer, and an internal stretch target of 4–10 weeks to a bench-tested unit. The vehicle schedule keeps a wider estimate. Why: M5, P8, C6 (S10, S29); M6 step 7.
5. **Test to failure under real loads before it flies.** Why: M6; D2 records a first launch lost to a corroded nut (S16).
6. **Keep the supplier's quote open** until the in-house unit passes. Why: M5 step 7; C6 notes there is no fallback when an in-house effort slips.
7. **Ask experienced engineers only for what is wrong with his design,** and let him report "not achievable at this cost" without penalty. Why: M8.

**The rule implied:** treat every quote for a critical-path part as a claim. Compute the floor; where the ratio is large and a failure can be tested cheaply, make or adapt the part; otherwise buy. **It does not apply** to parts off the critical path, gaps made of real qualification work, requirements owned by a regulator or range-safety authority (never remove these), crewed flight, or cases where the engineer's time is the programme's limiting factor (M4): then buy one and develop in parallel.

**Documented vs. application:** Documented: cost-floor reasoning, in-house manufacture, commercial parts (D1; S10, S29, S48). Application: the teardown figures, budget range and rule wording are this Bot's. No claim is made about what Elon Musk would decide.

**Limits:** D6 is the warning: a novel door mechanism delayed the Model X about 18 months and ended in a supplier lawsuit (S21); a "simple" mechanism can become the schedule. D7: build no tooling for it yet. Integration needs scarce skill and capital (LIMITATIONS.md).

**Next tests (cheapest first):**
1. Paper teardown: days.
2. Itemised quote: free.
3. Bench prototype: weeks, a few thousand dollars (assumption).
4. Qualification on the vehicle's vibration and thermal profile: costliest, decisive.

## N1
**Recognised from background knowledge:** no
**Methods and principles used:** M1, M2, M4, M5, M6, M7; P3, P4, P5, P6; C5, D7, D9, D10

**Read of the situation:** Seven people on $37,380 a month (420 × $89, user's) are maintaining 14 services and 31 features. Infrastructure and third-party spend is $12,900 a month (user's), 35% of revenue. All three roadmap items add or automate before anything has been deleted, which is the wrong order (P5). Everything below is an Application of hardware evidence to software.

**Assumptions to challenge:**
- "420 clinics need 14 services." Owner unknown. Application of M7: count services and hand-offs.
- "The manual sign-off prevents outages." Its owner left, so it is unowned, like the requirement in C5 (S55); two incidents a week (user's) suggest it does not.
- "Reporting deserves a rewrite." The builder serves 6% of accounts, about 25 clinics.
- "A $2,500 tool fixes a 48-minute suite." Documented: automating first was his stated mistake (D7, S11, S50).

**Recommendations, in order:**
1. **Build the owner table this week:** each service, feature, flag and release step with a named person and reason. Why: M1 steps 1–2 (S1, S11). Kept and not deletable: health-privacy law (owner: regulator) and the annual security audit (owner: two customer contracts). Encryption, access logs, backups and patient data stay.
2. **Delete planned work first:** the reporting rewrite, the AI assistant and the test tool. Why: P4, P5. Nothing to restore. Change of mind: a named customer whose contract depends on one.
3. **Hide the report builder for new accounts and offer CSV export.** Notice: tickets or cancellations among the 25 clinics, above all the two audited customers. Restore: flip the flag; keep the code 90 days.
4. **Remove the search cluster and message queue,** using database search and a jobs table (assumption that volume allows). Notice: search complaints or a job backlog at month-end invoicing. D9 warns that rarely used redundancy passes quick tests, so run a full billing cycle. Restore: redeploy from saved configuration.
5. **Then consolidate 14 services towards two to four.** Why: M7. Actual infrastructure $9,800 (user's); floor $1,500–2,500 for one application and a managed database with compliance logging (assumption); ratio 4–6.5, or $23 per clinic against $4–6. Test: merge one pair and compare incidents. Change of mind: incidents rise.
6. **Walk the incidents.** Classify the last eight weeks, about 16, by service and cause, and fix the largest source. Why: M4 (S1).
7. **Give the sign-off a named owner and ask the auditor whether it is a required control.** If not, replace it with recorded code review. Then shorten releases from three weeks towards one to seven days, as an internal target over 6–12 weeks, with no customer promise. Why: M6.
8. **Keep buying text, video, documents and signatures** ($3,100, user's). These are commodities (M5 step 6); check usage against list prices.

**Documented vs. application:** Documented: the five-step order and the automation reversal (S1, S11, S50). Application: every mapping to services, features and releases is this Bot's. Software evidence in the knowledge base is thin.

**Limits:** D10 is the warning: at Twitter deep cuts kept the service running, but some staff were asked back within two days and the business result was negative (S26). This answer proposes no staffing change; people management is out of scope. Pricing tiers are a pricing question and also out of scope; per-customer flags may be contract-owned. Deleting data is not reversible.

**Next tests (cheapest first):**
1. Owner table and incident classification: days, most learning.
2. Report-builder flag: one day, then two to four weeks watching.
3. Search and queue removal over one billing cycle: two to six weeks.
4. First service merge: four to eight weeks.

## N2
**Recognised from background knowledge:** no
**Methods and principles used:** M1, M2, M5, M6, M7, M9; P2, P4, P5, P6, P7; C4, C9, D6, D7, D11, D12

**Read of the situation:** The quote is $171 landed (user's) against a $110 target, so $61, or 36%, has to go. Cash matters too: 2,300 pre-orders at $199 is $457,700 before fees, and 5,000 units at $171 is $855,000 (user's figures). Of the three moves considered, retail price is outside this Skill, the fixture automates before deleting, and a firm date repeats a documented failure (D7, D12).

**Assumptions to challenge:**
- "The quote is the cost." Materials and bought parts at open-market prices: $25–35 (assumption, unverified), a ratio of about 5–7. A high ratio is not proof of waste (S54).
- "Bluetooth belongs in the product." 11% of 60 testers, about seven people, used the app after two weeks (user's). If the campaign page promised it, the owner is the backers: ask, do not remove unilaterally.
- "The housing must be machined aluminium." Owner unknown; at $24 it is the largest line.
- "The fixture saves money." $180,000 ÷ $6 is 30,000 units to break even; across 5,000 it costs $36 a unit to save $6.

**Recommendations, in order:**
1. **Decline the fixture.** Why: P5; D7, his stated mistake (S11, S50). Change of mind: a stable design with orders heading past 30,000 units.
2. **Survey backers on Bluetooth this week.** If they agree, delete the radio, the app and probably two of three boards: $8–11 with assembly (assumption). Notice: refund requests above a threshold set beforehand. Restoring after tooling is slow, so the survey is the test (P4). D6: too many advanced features was Tesla's own "hubris" (S21).
3. **Delete the machined housing as a separate part;** use one moulded or drawn body. Why: M7, C4 (S20). Saving $12–18 (assumption). Notice: drop and heat tests, or samples that fall short of the campaign photos. Restore: keep the machining drawings. Change of mind: tooling costs more than the saving at realistic volume.
4. **Cut 96 parts and 23 screws towards 55–65 and under eight,** then time ten hand builds. Why: M7 steps 1 and 6. Saving $6–8 of the $21 assembly line (assumption): the fixture's saving with no capital.
5. **Get three open-market quotes for the $22 pump.** Buy, do not make: M5 excludes in-house work without capital or skill. Saving $8–13 (assumption). Food-contact and battery-safety rules are regulator-owned and stay.
6. **Ship backers' units in a plain protective box.** Saving $4–6 of $9 (assumption). Notice: damage in a 50-unit transit test. Restore: reorder inserts.
7. **Requote the simpler design with two more manufacturers** (overhead $17, freight $15): $3–6 (assumption).
8. **Tell backers the original date will not hold, what is being removed and why, and give a window, not a date:** for example four to seven months (assumption, pending the toolmaker's schedule), narrowed once tooled samples pass. Keep the internal stretch target separate. Why: M6 step 7; D11 and D12.

Total savings $41–62 (assumption), so landed cost about $109–130. Under $110 needs nearly every deletion at the top of its range. If it lands near $120, consider M9: a first batch of 2,500–3,000 for backers, then a redesign.

**Documented vs. application:** Documented: cost-floor reasoning, part consolidation and the automation reversal (S12, S20, S50). Application: every line saving and the consumer-product mapping is this Bot's.

**Limits:** Retail price and the tone of backer messages are outside his documented expertise; use the Bot's normal approach. Platform refund terms and customs duties are contract- and regulator-owned. C9 is the warning: a product shown before it could be made was later discontinued (S28).

**Next tests (cheapest first):**
1. Backer survey and fixture arithmetic: days, free.
2. Pump and housing quotes: one to two weeks.
3. Ten timed hand builds of the reduced design: three to six weeks, most learning.
4. Transit and drop tests: last, once samples exist.

# Richard Feynman — answers with the Skill

Run date: 2026-11-30
Knowledge files read: SKILL.md, METHODS.md, PRINCIPLES.md, DECISIONS.md, CASE_STUDIES.md, LIMITATIONS.md, _tests/PROBLEMS.md (PROFILE.md, SOURCES.md and TESTS.md not read; TESTS.md does not exist yet)

## T1
**Recognised from background knowledge:** yes (I recognise the general episode, so what follows is built from the methods and not from memory of what happened).
**Methods and principles used:** M7, M2, M1, M6 (steps 3, 5), M5, M8; P1, P9, P3, P5, P12; C1, C6, D10.

**Read of the situation.** Two instructions conflict: the director says the plant's technically able people must be told how to be safe, and the officer says nothing about how the material behaves may be explained. The junior physicist is not able to read the blueprints and has no authority. The real risk is a plant whose people follow rules they do not understand, or a design nobody has traced.

**Assumptions to challenge.**
1. "The amount needed for a weapon would never be in one place at the plant." Plain restatement: the plant treats the weapon quantity as the danger threshold. In water, the dangerous quantity is far smaller. The assumption has no support.
2. "Tell them what to do and nothing more." Plain restatement: a rule list can work without a reason. Test it against a case the rules did not foresee.
3. "Senior people know what they are separating." They know the name. They do not know how it behaves (P1).
4. Any "we have always moved it this way and nothing happened" from plant staff. This is an open question (P12): what has actually been in each vessel, and in what quantity?
5. That a design which engineers present quickly and confidently has been checked.

**Recommendations.**
1. **Spend the first visit walking the process with the operators and foremen, before the meeting.** Trace one batch from arrival to storage and note every place where material collects: tanks, sumps, drying, transfer lines. Why: P9 and M6 step 5 (the people who handle the work know what is really there, and C1 shows managers' accounts diverging from it). Test: compare the quantities you are told with the vessel sizes you see. A mismatch changes the safe limits to be given.
2. **Ask naive, concrete questions of each senior person (M7).** "How much is in this tank right now? What is the most that could be here? What is next to it?" Why: M7, and the "what is the number" question in C1. Change of mind: if they answer with specifics, the plant is more careful than assumed.
3. **Handle the conflict openly and by escalation.** Tell the officer that limits given with no reason are limits people will bend when production pressure arrives, and ask him to obtain permission for a minimum of physical explanation, or ask the director to do so. Why: C6 shows that purpose given to operators changed how they worked, and that it needed security permission obtained by the project head. Test: ask a foreman to state what the limit protects against. If he cannot, the rule is brittle. Note this is application, and he has no authority to override the officer on his own.
4. **Give the limits as numbers per vessel and per storage condition (water solution, dry powder), each with a margin and the reason for the margin, and say what is not known** (P3, P5).
5. **Make the technical people leave the room able to restate the rules in their own words** (M1 step 5: "what would you do if a tank were half full of a new batch?").
6. **Review the new design by tracing, not by reading.** Pick a single quantity of material and follow it through every drawing (M8, "story of one unit"). Ask the engineers to point at each symbol you do not know (M7 step 5, "being naive at the right time"). Why: he cannot read the symbols, and pretending to is worse. Test: find the one place on the drawings where material could collect. If the engineers cannot say how much, that is the finding.
7. **Ask the two engineers separately, in writing, for the maximum quantity at each collection point** (C1 step 9). Disagreement is itself the finding.

**Documented vs. application.** Documented: asking naive questions to people nearest the work (S2, S11), the case for telling operators the purpose (C6, self-reported), the 1-in-200 versus 1-in-100,000 comparison (C1). Application: everything about nuclear plants, the escalation path, and the order of the visit.

**Limits.** This is outside documented expertise in plant safety and in security policy. The Skill does not decide whether the order may be disobeyed. C6 rests on one self-reported account. M7 can be hard on people (LIMITATIONS, risk 7).

**Next tests.** (1) The walk-through with an operator, cheapest and most informative. (2) The written quantity estimates. (3) The tracing of one batch through the drawings.

## T2
**Recognised from background knowledge:** yes (I recognise the general setting, so I answer from the methods and do not try to recall the number).
**Methods and principles used:** M8, M3, M4, M7, M1, M5; P2, P5, P6, P10, P4; C8, D2, D8.

**Read of the situation.** The team has a working figure of seven and is not sure of it. The physicist has no training in the field and no past machine to look at. The Skill cannot hand over a number from knowledge. What it offers is a procedure that produces a number with a stated confidence, and a way to find out where the engineers' own understanding is thin.

**Assumptions to challenge.**
1. "Seven buffers." Ask what it is based on. If it is the most that fits on the chip, it is a constraint and not an estimate (P2: the number everyone hopes is enough).
2. "Too few and the machine clogs." Restate plainly: what exactly happens when a message arrives and every buffer is full? Is it dropped, held at the sender, or does the machine lock up? These are different failures, and the team has not said which.
3. "Nobody has built one, so there is no experience." The maths of random traffic on a network of this shape is not new even if the machine is.
4. That the chip's size limit is fixed. Part of the answer may be to change the routing rule, so fewer buffers are needed.
5. That a stranger to the field cannot contribute. His documented position is the opposite for method, and he treated D8 as a warning against borrowing others' conclusions.

**Recommendations.**
1. **Run M7 on the engineers first.** Ask: what is the rule for choosing a wire? What happens when it is busy? What does the message do next? Why: the answers show whether the team has a model. Test: if they answer with a design description instead of a rule, the model is missing. Change of mind: crisp answers would mean the team understands more than its uncertainty suggests.
2. **Restate the problem three ways (M8).** One message hopping across wires. One chip receiving messages from twelve neighbours. A table of how many messages are waiting at one chip over time. Why: each form makes a different check easy. Test: whether the forms agree on the average load.
3. **Solve the smallest version that is still hard (M8 step 3).** A network of two, then four, then eight chips, by hand. Why: P6. Test: check against a limiting case: with one message in the machine there can be no queue. Any model that disagrees is wrong.
4. **Scale to twelve dimensions by a rule you can state, and say which parts are assumed.** The model must say how many messages a chip sees per step, and the chance that more than n are present at once. Then choose n so overflow is rare enough. The team must supply what "rare enough" means, because it is a design decision and not physics.
5. **Check the model against a simulation of the actual routing rule** on a smaller network, with the same routing. Why: M4. Write down before running what disagreement would mean the model is wrong. Test: if the simulation shows queues much longer than the model, do not patch the model; revise it.
6. **Give the answer as a number with a range and the condition under which it fails** (P5). For example: traffic pattern, such as random destinations versus everyone sending to one place. Real programs are not random, so the number holds only for traffic like the model's. Say that.
7. **Translate the result into the engineers' own terms and write it down** (C8, D2: his own failed first presentation).

**Documented vs. application.** Documented: smallest-case and limiting-case checking (S7, M8, M3), guess-then-compare (M4), naive questions (M7). Application: all of the network-specific steps. None of this is documented for computer architecture.

**Limits.** He has no documented expertise in computing or queueing. The Skill gives a way of working, not a result, and cannot say seven is right or wrong. M3 is slow and the summer is short (LIMITATIONS: "Rebuilding everything is not practical").

**Next tests.** (1) The naive-question session, a day. (2) The one-chip hand model. (3) The simulation with real routing rules, the most informative and the most expensive.

## T3
**Recognised from background knowledge:** yes (this closely matches a well-known passage; I answer from M5 and M4).
**Methods and principles used:** M5 (steps 2–6), M4, P2, P3, P4, P5; C1 (contradiction as a place to dig).

**Read of the situation.** Her plan can only produce a clean result if rats do A under Y. If they do not, she will not know whether Y changed anything or whether her laboratory differs from the earlier ones in some way nobody has listed. The comparison baseline is someone else's data under conditions X, measured elsewhere.

**Assumptions to challenge.**
1. "Other researchers have reported that rats do A under X." Plain restatement: it was seen elsewhere, with apparatus and handling unknown to her. Did she see it?
2. "If rats do A under Y, then Y does not matter." Alternative: A may depend on something that stayed the same, such as a cue in the apparatus.
3. "If they do not do A under Y, then Y matters." Alternative: her rats, her room, her handling.
4. "Producing a new result is the goal." If the result cannot be trusted, it is not one.
5. "Limited time and animals." This is a reason to design carefully, not to skip the baseline.

**Recommendations.**
1. **First run X in her own laboratory, with her own rats, and confirm A appears.** Why: M5 step 3 (baseline measured by you, in the same period, on the same population and apparatus; the documented example is the accelerator group that compared with someone else's data). Test: if A does not appear under X, she has learned something important before spending the animals on Y. Change of mind: if A appears robustly under X in her laboratory, the baseline is sound.
2. **Change one thing, Y, and keep everything else the same,** including the animals' handling, the time of day, who runs them and the apparatus. Why: M5 step 2. Write the list of everything else that differs between her laboratory and the earlier reports.
3. **Find out what the rats are responding to.** Before the main run, check what cues the apparatus gives besides the intended one (smell, sound, position, the experimenter). The documented example is the experimenter who found every cue his rats were using, and whose findings were ignored (S1). Test: change a cue and see whether A changes.
4. **Decide before running what each outcome will mean** (M4 step 4). Write: "If A under Y, I conclude…; if not A, I conclude…; if mixed, I conclude…". Why: P2. If she cannot write it, the design is not ready.
5. **Randomise which animals go to X and which to Y, or run them interleaved,** so time and animal differences do not line up with the condition.
6. **Report everything, including runs that failed,** and state what is not ruled out (P3, M5 step 5: would she publish it if it came out the other way?).
7. **Present the plan to the professor as one result: "A under X and Y, with the baseline."** This answers the pressure to produce something new without weakening the design. Application only; no documented source.

**Documented vs. application.** Documented: the baseline requirement and the rat-cue example (S1, M5), the guess-and-compare rule (M4), and the idea of reporting what could make you wrong (P3). Application: the sample allocation, the randomisation, the professor point, and the application to psychology.

**Limits.** He dismissed much of psychology without close study (LIMITATIONS), and has no documented expertise in animal behaviour. The advice is about design logic only, and an expert in animal studies should supply the details of cues, handling and numbers. The Skill gives no rule for how many animals are enough.

**Next tests.** (1) A short pilot of X alone, cheapest and the most informative. (2) The written outcome table. (3) The cue check.

## N1
**Recognised from background knowledge:** no
**Methods and principles used:** M1, M2, M7, M5, M3; P1, P7, P8, P3; C5, C6, C7.

**Read of the situation.** Priya's own test has already been run, by the finance director's question. She can say the deck's phrases and cannot say where the matching happens. Six of eleven follow-ups stalled at the same step, when the buyer tried to repeat the story to legal or IT. The product may be sound. What is missing is an explanation someone can carry.

**Assumptions to challenge.**
1. "Your data never leaves your environment." Plain restatement attempt: each company keeps its list and... the matching happens where? This cannot yet be written. It may be strictly true, true with a qualification (something derived leaves), or a simplification.
2. "Secure multi-party computation" and "differential privacy guarantees." Substitution check (M1 step 4): replace each with a nonsense word. If the deck reads the same, the phrase carries no information for this buyer. Also ask what is guaranteed, to whom, at what setting.
3. "Zero-copy architecture." Restatement: nothing is copied, but something must be compared. How?
4. "Buyers nodded and eleven asked for a follow-up." Nodding is not understanding. The six stalls are the better measure (P1).
5. "The CTO will fill the gaps." He answers with more terminology, so a different question style is needed.

**Recommendations.**
1. **Week 1, days 1–2: blank page, alone (M3).** Write what you can say about one customer's record, from the moment a retailer uploads or points at data to the moment a number comes out. Mark each place you stall. Why: M3 steps 2–3. Test: that list is your gap list.
2. **Week 1: a session with the CTO using M7, with a rule: no term unless he explains it.** Ask for one worked example with five fake customers on each side. "What does each side hold at the start? What is sent, in what form? Where does the comparison run? What does each side see at the end? What could one side work out about the other?" Why: M7 steps 2–4. Change of mind: crisp answers make the problem one of wording only.
3. **Week 1: mark every claim in the deck as true, true with a condition, or simplification** (M5). Have the CTO sign each mark. Why: your point (c). Test: the finance director's question must have an answer on paper.
4. **Week 2: draft the explanation (M2).** Skeleton, to be filled in only with what the CTO confirms. Who the listener is: a marketing head. What they already accept: a customer list is sensitive, and a lock can be useful. The five steps from item 2. One analogy only if tested: would it mislead if pushed? Then a line on what the simple version leaves out, and the purpose (what the buyer can do with it). I have not invented the mechanism, since the case does not give it.
5. **Week 2: test on the friend and on one real buyer** with the retelling test: ask them to explain it back as they would to their lawyer. Test: where they stall is the next gap (M2 step 8).
6. **Week 3: ask two of the six stalled buyers, plus their legal or IT contacts, what they were asked.** Why: P9. Alternative explanation to rule out: the stalls were about price or timing. If the stated reasons are not about understanding, change the diagnosis.
7. **Week 3: rehearse the largest prospect with the CTO playing legal.** Keep the technical terms for the people who use them (M1 step 7), and put the plain version first.

**Documented vs. application.** Documented: restate-without-the-word (S31), honest simplification and saying what is left out (C5, S34), the operators who improved once told the purpose (C6, self-reported), and the freshman lecture that could not be written (C7). Application: everything about this product, buyers and sales.

**Limits.** He gave no documented view on selling, marketing or privacy technology. Names matter for being found and for contracts (P1, LIMITATIONS): do not strip terms from legal claims. In a short sales call the full method belongs in preparation (M2).

**Next tests.** (1) The blank page, a morning. (2) The CTO session. (3) The retelling test with a buyer.

## N2
**Recognised from background knowledge:** no
**Methods and principles used:** M5, M4, M7, M6, M3; P2, P3, P4, P12; C1, D11.

**Read of the situation.** The 27% is a before-and-after figure from eleven early customers, some starting in October, with no control group. The only controlled comparison on record is the cancelled customer's half-and-half test, which found nothing. Three tickets reported the dashboard above store reports and were closed without explanation. The campaign is built on a number that has not been tested and has contrary evidence.

**Assumptions to challenge.**
1. "27% lift." Baseline: the six weeks before, same stores, different season. Alternative: Q4 sales rise anyway, and early adopters differ. Observation that would show it wrong: stores that started in other months show less.
2. "Probably fine" (the engineer). Treat as open: what would explain the three tickets if it is fine?
3. "Attribution window difference, expected." Expected by whom, and by how much? Closed tickets prove nothing (P12).
4. "The big customer was always difficult." Alternative: their test was sound. Equally, their result could be low power or their old fixed time may have been good. Both are open.
5. "Competitors claim more." That says nothing about whether yours is true.

**Recommendations.**
1. **Reproduce the 27% (M3).** Find which data it came from: the dashboard's revenue figure or the store's own. If the dashboard, the three tickets suggest it may be inflated by the same cause. Why: P2 (the number everyone liked was checked least). Test: recompute from store-reported revenue for the eleven. Change of mind: same result, claim stands better.
2. **Ask the engineer the naive questions (M7):** "Take one order. How does the dashboard decide it came from an optimised email? What is the window? What happens if the customer would have bought anyway?" Why: M7 steps 2–4. The answer should be concrete, or "I don't know".
3. **Get the big customer's test details,** with their consent: group sizes, dates, the result with its uncertainty. Why: M5 step 2. A "no difference" with small groups is weak. A clear zero from large groups is strong.
4. **Split the eleven by start month,** and compare October starters with others. Also compare against what stores without the product did in the same weeks, if any data exists. Test: a lift that shrinks outside the holiday season points to seasonality.
5. **Hold the 27% from the campaign and the case study until items 1–4 are done,** and set the decision date inside the three weeks. Why: M5 step 6, the implication test, since "stores see 27%" implies a causal effect. Replacement if unsupported: state exactly what was measured ("in our first eleven stores, revenue in the first six weeks was 27% above the prior six weeks; not a controlled test"), or choose a different claim. Cash of ten months argues against a campaign that could draw refunds.
6. **Start a holdout now with willing customers** (half of customers on the old send time), so a controlled number exists later. Three weeks will not give enough data, so say so.
7. **Review how the warnings were missed (M6 steps 4–6, C1).** Count tickets closed as "expected" and who closed them. Ask support, the engineer and customer success separately and in writing: "how likely is it that the dashboard overstates revenue?" Disagreement between levels is the finding. Do it in private and without blame (LIMITATIONS, risks 7 and 8).

**Documented vs. application.** Documented: the baseline rule and the implication test (S1, M5), "it flew before, so it must be OK" (P12, S2), the written estimates from different levels (C1), reporting findings intact (D11). Application: all of the marketing-analytics content, including seasonality and holdouts, and the campaign decision.

**Limits.** He gave no documented view on business, advertising law or statistics for A/B tests (LIMITATIONS). Full disclosure of weaknesses may not be possible for a company; take advice. M5 has no stopping rule, so set the decision date. His investigative style was not designed for a founder questioning own staff.

**Next tests.** (1) Recompute from store reports, cheapest. (2) The engineer questions. (3) The start-month split. (4) The big customer's details. (5) The holdout, slowest.

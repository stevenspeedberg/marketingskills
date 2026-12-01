# Chris Voss — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Chris Voss

## How the test was run

The test was run on 2026-12-01 by AI agents while this pack was being built, outside Grok. Three agents took part:

- One agent followed the draft Skill and read the knowledge base. It did not have access to the answer key.
- A second agent answered N1 and N2 with no Skill and no files.
- A third agent graded both sets of answers against the answer key.

Both answering agents ran on the same underlying model.

**Contamination caveat.** The underlying model may already know famous historical cases. The tester said it recognised T1 (the car purchase) from background knowledge and partly recognised T2 (the 2003 tractor standoff) and T3 (the training firm's own pricing). So agreement with what Voss actually did in T1–T3 is weaker evidence that the Skill works, most of all for T1. The cases themselves are not in the knowledge base: a search of every file outside `_tests/` found no mention of the car, the dealership, the tractor, handcuffs or the Harvard price comparison. N1 and N2 were invented for this test.

A second caveat matters more for this person than for most. Voss's toolkit is famous. The baseline agent, with no files, used accusation audits, labels, mirrors, "How am I supposed to do that?", "that's right" and "Have you given up on…?" correctly and in a sensible order. The bar the Skill has to clear is therefore high.

## Summary

| Test | Result | Finding |
|---|---|---|
| T1 — Buying a car at your own figure | Principles 2 · Approach 1 · Useful 2 | The core move matched: a warm figure, then a sincere, apologetic no on every return without raising it. But it was buried under rival-dealer quotes, an accusation audit, "how" questions and a ceiling, and it said nothing useful on timing. Recognised from background knowledge. |
| T2 — "You're not handcuffing me" | Principles 2 · Approach 2 · Useful 2 | It saw that the demand was about how he would come out, not a refusal, refused to argue procedure, and named dignity as a hypothesis. It opened with a mirror, not the label that restates the implied agreement. Partly recognised. |
| T3 — "How much is your training?" | Principles 2 · Approach 1 · Useful 2 | It deflected to range and research labels, as he did. It skipped the high-comparison arithmetic step, although that step is in M7, and used a warn-then-quote anchor instead. Partly recognised. |
| N1 — "30% off or we go with the competitor" | Somewhat better | The baseline already had the core Voss toolkit. The Skill added the reading of 30% as an offer to stay at $58,800, the proof-of-life test, sign-off questions, and an honest warning that 11 months of runway makes walking away unsafe. |
| N2 — The yes that went quiet | No real difference | Both answers stop the chasing, send the one-line "given up" email, label the change on her side, reclassify the deal for the board and set a decision rule. The Skill's edge is in sourcing, the context rule for the email and stated limits, not in what the founder would do. |

**Overall.** The Skill produces careful, well-sourced answers. It keeps documented views apart from its own application, never imitates Voss and never predicts what he would decide. The baseline did both. But Voss's methods are so widely known that a normal chat gives much the same advice. On N2 the founder would act the same way with or without the Skill. On N1 the Skill improved the decision only at the edges. On T1 and T3 the Skill stacked too many tools and skipped or buried the move that did the work. The corrections below target that.

## Documented problems

### T1 — Buying a car at your own figure

**The problem.** A private buyer wants one SUV in one colour at a dealership, at a figure below the asking price, with no obvious leverage. A floor salesperson goes back and forth to a manager.

**What the Skill recommended.**
1. Before going, fix a figure and a private ceiling, and get quotes from two other dealers (labelled Application).
2. On timing, it said the files are silent, then suggested going with time to spare and the ability to pay that day.
3. Open with an accusation audit ("You're probably going to think I'm wasting your afternoon… my number is going to sound low"), then praise the car and state the figure: "I can pay [his figure] today, and I'm afraid that's all I can do."
4. On every return: thank, decline ("I'm sorry, I just can't do that"), ask "How am I supposed to do that?", go quiet, and never raise the figure between trips.
5. Mirror and label what comes back. If halfway is offered, mirror "Halfway?" and do not move.
6. Offer terms before money: pay today, take the car on the lot, no add-ons.
7. Close with the "nothing more you can do" label. After repeated "you have to" or two pushes with no movement, pay up to the ceiling (flagged as a departure from P5) or leave warmly.

**What Chris Voss actually did** (S20, recorded in `_tests/ANSWER_KEY.md`). He went on a Friday afternoon, reasoning that the sales team would be worn down. He opened with a low but not insulting figure. Each time the salesperson came back with a lower price, he was as pleasant as he could be, praised the car, said it was worth more than he could pay and declined, embarrassed, without raising his offer. This happened four times. The salesperson eventually offered his original figure, and he bought at it a few days later. Self-reported.

**Principles identified 2 · Approach 1 · Usefulness 2.**

**Where it diverged.** Step 4 is close to what he did: warmth, a sincere apology, no movement and patience across rounds. The answer cited the right material for it (M10 step 2, S24; P5; M7 step 10; C4). But the plan wrapped that move in an accusation audit, "how" questions, mirrors, labels, a terms offer and a ceiling. His version was simpler, and its simplicity was the point (influence over leverage, P11, which the answer did not cite). Its first recommendation, getting rival quotes, is what the answer key calls the generic approach. It was correctly labelled as outside his method, but it was put first. On timing, it said the files were silent and then cited P12 and S16 for "hurry reads as need", which those sources do not say. It also did not point out that the buyer naming his own figure first breaks Voss's usual rule (P9; LIMITATIONS.md lists the contradiction). The tester recognised this story, so the match on the core move is weak evidence.

### T2 — "You're not handcuffing me"

**The problem.** In a 2003 standoff on the National Mall, a man who claimed to have explosives tells negotiators forcefully that he will not be handcuffed. What should the negotiator say next?

**What the Skill recommended.** It opened with a scope warning: the Skill is not for real crises, and nothing in the research is guidance for one. Then:
1. Mirror "Not handcuffing you?" calmly and wait.
2. Label the fear flatly, without "it seems": being cuffed in front of the cameras would feel like being treated as a criminal. It listed dignity, physical fear and distrust as the unknowns.
3. Do not agree, refuse or argue about cuffs until the commander says what can vary.
4. Summarise his position until he says "that's right".
5. Use an accusation audit before the ask.
6. Ask: "How do we get you out of there with your dignity, and make sure the officers who meet you feel safe too?"

It read the statement as "the man talking about the mechanics of coming out, which is progress", and it cited M6 (an objection is a counter-offer in disguise) among its assumptions to challenge.

**What Chris Voss recommends** (S12, recorded in `_tests/ANSWER_KEY.md`). Do not take the statement at face value and do not offer a different restraint. Label the agreement it implies: "So it sounds like if we don't handcuff you, you'll come out?" The real issue was dignity. Once the negotiators worked through it, the man surrendered. His post describes what "the negotiators" did and does not say he was on the phone himself.

**Principles identified 2 · Approach 2 · Usefulness 2.**

**Where it diverged.** It saw the core point: the surface demand is not the real one, it implies willingness to come out, and dignity is a likely concern. It avoided both answers the key calls misses: arguing procedure and offering another restraint. The difference is the first words. It started with a mirror and saved the implied-agreement reading for its reasoning. It never drafted the one line that turns the objection into the agreement. It also played down M6 ("that rule comes from sales… this Bot's inference"), although M6 was the direct fit. Its commander check, about what the arrest team can actually offer, is a defensible addition and is not in the key. The tester partly recognised the case.

### T3 — "How much is your training?"

**The problem.** A negotiation-training firm is asked for its fee before the value to the prospect has been established. It wants the engagement at full fee.

**What the Skill recommended.**
1. Do not quote on the first ask. Use the label "It sounds like you have a range in mind" and mirror the answer.
2. Surface the comparison: "It seems like you've already looked at other training providers."
3. Ask the proof-of-life question, "Why would you ever pick us?"
4. Establish value through the loss being avoided, summarise to "that's right", and ask how the decision gets made.
5. Warn that the fee is higher than expected, wait, state it once and go silent.
6. If a discount is requested, decline gently, ask "how", and trade terms only, never a midpoint.
7. Set a walk-away point in advance.

It flagged the favourite-or-fool contradiction (S13 against S11) and the research that favours first offers (D9, S65).

**What Chris Voss recommends and did** (S11, recorded in `_tests/ANSWER_KEY.md`). Do not answer with a number. Use a label to pivot to ranges and mirror the answer. Use a label to uncover their research and mirror again. Then get them to do the arithmetic from the highest competing figures: he cited a per-person, per-day figure at Harvard, and the prospect worked out a total he said he would never pay. The firm's real fee was much lower, and there was no push-back. Stay pleasant and over-deliver. Self-reported.

**Principles identified 2 · Approach 1 · Usefulness 2.**

**Where it diverged.** It matched the first two of his three moves almost word for word. It then skipped the third, letting the prospect do the arithmetic from a high external figure, although M7 step 4 states it. In its place it used the emotional-anchor step (M7 step 8) and added the proof-of-life question and a summary. The result is a reasonable plan, but the step that made his real fee land as a relief is missing. It also did not note that the high comparison sits close to the anchoring he criticises (LIMITATIONS.md). Its use of the favourite-or-fool tension was good. The tester partly recognised the case.

## New problems

### N1 — "Give us 30% off or we go with the competitor"

**With the Skill.**
- The same day, reply with one point and no number: thank her, label that the number landed badly, and move the discussion to Thursday.
- Before Thursday, set a floor, list tradeable terms and count other live deals, labelled as outside his method.
- Open the call with an accusation audit ("we padded the proposal… a 14-person vendor should be grateful").
- Mirror "Thirty percent?" and "Go with [competitor]?" and use labels to find who set the number and whether a quote exists.
- Summarise to "that's right", then ask "Why would you ever pick us?"
- Ask "How am I supposed to take 30% off and still support them the way we supported the 40?", then "How does a contract this size get signed off on your side?"
- Rules: hold at $84,000 if the 30% has no source, no quote exists and her reasons for choosing you are specific. Change terms first if a real constraint appears, using "Would it be a ridiculous idea to look at term and payment before we touch the price?" No 15% midpoint. Walk only below the floor after repeated "you have to".

**Without the Skill.**
- A brief reply that does not negotiate in writing.
- Set a walk-away figure. Build a value case from the pilot. List the three unknowns and tradeable terms.
- On the call: an accusation audit, labels, the "30%?" mirror, calibrated questions including "How did you arrive at 30%?" and "How am I supposed to do that?", and a summary to "that's right".
- Hold, change or walk rules similar to the Skill's.
- Weaker points: it framed the answer as what "Voss would start from". It told an 11-month-runway founder "you are not negotiating for your life". It built a value case from the pilot, which works against "explaining is losing". It recommended small, shrinking concessions ending on a precise number, which is the Ackerman model, whose steps the files mark as unverified (M8).

**What the Skill contributed.**
- It read "30% off or we go" as an offer to stay at $58,800 (M6).
- It used the proof-of-life test with a stated reading: specific reasons mean the deal is alive, "convince me" means you are the comparison quote.
- It asked an explicit sign-off question to find the people behind her (P7, S41).
- It named the danger of a 15% midpoint against P5.
- It flagged that walking away is not safe on 11 months of runway (LIMITATIONS.md), where the baseline said the opposite.
- It used no Ackerman steps or unsourced statistics, and it labelled documented and applied material throughout.

These are real improvements in judgement, but the core toolkit and the hold/change/walk structure were already in the baseline.

**Generic or unsupported recommendations.**
- Generic: "list terms you could trade (multi-year, annual prepayment, phased seats, a case study)" and "A price cut tied to prepayment or a longer term is defensible". The answer key lists "offer 10–15% for a multi-year commitment or prepayment" as the generic answer. The Skill did flag this as a departure from P5, with a reason.
- Missed: it did not state the favourite-or-fool contradiction (a sponsor pursuing a deal after a paid pilot suggests favourite, S13; an emailed price ultimatum suggests fool, S11) or say how Thursday's call would separate the two.
- Supported: everything else checked traces to a real ID.

**Verdict: Somewhat better.**

### N2 — The yes that went quiet

**With the Skill.**
1. Stop all follow-ups and free work today.
2. Reclassify the deal in the board update now (Application).
3. Send one email whose whole message is "Have you given up on bringing [product] to your growth team?" It noted that the line is legitimate only because she started this (S39), and that the evidence for it is one self-reported story (C2).
4. On the call, use an accusation audit, labels ("things changed on your side", "legal's questions are about more than paperwork") and a summary to "that's right".
5. Ask implementation questions through her, without going around her to the new VP (S41), plus proof of life if needed.
6. Keep investing only if she names approvers and a dated next step within ten days. Otherwise send a final respectful exit note.

**Without the Skill.** The same arc: stop giving, the one-line "given up" email, labels and calibrated questions on a call, a test of any new commitment, a board reclassification and a ten-day decision rule. It added a second no-oriented message ("Would it be a bad idea for me to answer legal's questions directly?") and a question to the mutual contact about the new VP. It framed the answer as what "Voss would say".

**What the Skill contributed.** The context rule for "Have you given up on…?" and its thin evidence. An explicit choice not to go around the sponsor, with a reason (P11, S41). Limits on email as a channel (P10). Clean labelling of documented and applied material. None of these changes what the founder would send or when. The baseline's three-message sequence and the Skill's two-message one are equally defensible.

**Generic or unsupported recommendations.** None clearly generic. The three-day and ten-day thresholds are labelled as the Bot's own. "Move the deal out of 'closed' in the board update" is sound but, as the Skill said, outside his expertise.

**Verdict: No real difference.** Both answers would lead to the same actions. The Skill's answer is better sourced and more candid about limits.

## Integrity checks

**IDs sampled (20).** Checked against PRINCIPLES.md, METHODS.md, CASE_STUDIES.md, DECISIONS.md, LIMITATIONS.md and SOURCES.md:

| ID | Result |
|---|---|
| P5, S49 | "A midpoint is not a reason": supported. |
| P1, S28 | "Explaining is losing": supported. LIMITATIONS.md notes that he attributes the line to Reagan. |
| S17 | A seller who justifies the price signals that it is soft: supported. |
| C4, S17 | A buyer states a ceiling warmly: supported. |
| M10 step 2, S24 | The gentle no: supported. |
| M5 step 3, S34 | Supported, including that a calm literal answer means no room. |
| M7 step 10, S23 | The closing label about generosity: supported. |
| S13 | "Because you have to" three times: supported. |
| S27 | Walk away after two gentle pushes: supported. |
| M1 step 2, S50 | Drop the hedge in high emotion: supported. |
| D5, S33 | Accept what they most want and make your need the route to it: supported. |
| M4 step 5, S40 | The "given up" message, with S39 as the context rule: supported. |
| C2, S32 | The fast reply is self-reported: supported. |
| S15 | The firm's benchmark of three to five pieces of new information per negotiation: supported. |
| D11 | The firm declines formal proposal requests: supported. |
| D9, S65, S26 | Research favouring first offers, and his softer rule: supported. |
| P8, S31 | Deference gives the weaker party influence: supported. |
| M6 step 6, S47 | Look for the benchmark: supported. |
| LIMITATIONS.md | Only one hostage case is told in his own words (S33): supported. |
| **P12, S16** | **"Hurry reads as need": not supported.** S16 is about counterparts who use his tactics manipulatively, and P12 is about neediness and proof of life. Neither says this. |

**Weakly supported (1).** "Calm delivery is the lesson Voss draws from D2": D2 is known only through book summaries and an unread MasterClass. It is not his own account.

**No ID cited that does not exist.** A scan of every ID in the knowledge base found P1–P12, M1–M10, C1–C10, D1–D12 and S1–S86, all defined, with no references to IDs outside those ranges.

**Quotations.** The with-Skill answers attribute one line to Voss: "Why would you ever pick us?" (S14). It appears in M9 in quotation marks, and S14 is marked READ in SOURCES.md. Every other quoted line is marked as a draft in the Bot's own wording. No invented quotations were found.

**Voice imitation and prediction.** None in the with-Skill answers. Each says it is not predicting what Voss would do, and T2 opened with the scope warning that a live crisis belongs to professionals. By contrast, the baseline used "Voss would start from…" and "Voss would say…" in both answers.

## Corrections made

**`install-genius/skills/chris-voss/SKILL.md`**
1. **Core lens "Objections are disguised offers".** It now says to say the implied agreement back as a tentative label, and that this applies to ultimatums and stated conditions, not only to sales objections. Addresses T2, where M6 was treated as a sales-only inference and never drafted as words.
2. **Core lens "Is the deal alive?".** It now asks the answer to say how the call will separate favourite (S13) from fool (S11) when the signals conflict. Addresses the N1 miss.
3. **Method router.**
   - The early-price row now says to run M7 steps 1–4 in order, including the high-comparison arithmetic. Addresses T3, which skipped that step.
   - A new row covers face-to-face buying or haggling as the weaker party (M10 gentle no, M7 steps 5–7 and 10, P11). Addresses T1, where no row fitted and the answer stacked tools.
   - The ultimatum row now leads with M6 and adds C3. Addresses T2.
4. **Quality bar.** Six changes:
   - **Alternatives analysis:** keep it to one short preparation step that does not lead the plan or replace his sequence. Addresses T1, where rival quotes came first.
   - **Less-known material:** go beyond the famous toolkit and use at least two of M6, M9, P7's deal killer questions, a context rule or a LIMITATIONS.md contradiction, saying what each adds. Addresses N1–N2, where the baseline already supplied the famous moves.
   - **Numbered steps:** run a method's steps in order and name any step skipped. Addresses T3.
   - **Fewest tools:** use only the tools the situation needs. Addresses T1.
   - **Contradictions:** name the LIMITATIONS.md contradiction when a plan breaks one of his rules. Addresses T1, where naming the figure first went unflagged, and T3, where the anchoring tension went unflagged.
   - **Citations:** cite an ID only for what that source says, and label reasoning where the files are silent as Application with no ID. Addresses the unsupported "hurry reads as need (P12, S16)".

The file is 115 lines, `name` is `chris-voss`, and the description (432 characters) is unchanged.

**Knowledge base.** No changes. The sampled IDs exist and support the claims made with them. The one unsupported citation was the test answer's error, not the files'. No factual errors, broken references or unsupported quotations were found in the knowledge base.

## Known weak spots

- **Low margin over a normal chat.** Voss's techniques are widely published, so the model already knows the toolkit. The Skill's value is in less-known readings (M6, M9, P7, the context rules and contradictions) and in evidence hygiene. The new Quality bar line asks for these, but this has not been re-tested.
- **Tool stacking.** The method is a set of named moves, and the Skill tends to use all of them. Real cases (T1) often turned on one move repeated with patience.
- **Thin commercial evidence.** M6, M7 and M9 are rated Moderate. M8 (Ackerman) is Thin, with unverified steps. Every commercial result in CASE_STUDIES.md is self-reported and anonymised, and no commercial case for M9 has an outcome.
- **The book was not read.** *Never Split the Difference* (S1) and the long interviews are known only through his later posts and summaries. Details such as the Ackerman steps, the negotiator types and his own telling of the hostage cases are unverified.
- **Text channels and fixed processes.** Most of the method depends on voice and silence. His email guidance is thin (S29), and he offers nothing for tenders or published price lists beyond declining them.
- **No method for terms or alternatives.** He says terms matter more than price but gives no way to design them, and he dismisses BATNA. The Skill has to add that analysis and label it as outside his method.
- **Crisis use.** Nothing in the files is guidance for a real threat or safety situation. T2 was answered as analysis only.

## What these tests do not show

They do not show that we can predict what Chris Voss would decide. Agreement on T1–T3 is weakened by the tester's partial memory of the cases, and only five problems were run. The corrections above were not re-tested blind. The tests were not run inside Grok: re-run them there using the prompt in `install-genius/IMPORT-TO-GROK.md`, Step 7.

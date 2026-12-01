# Richard Feynman — Answer Key

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Richard Feynman

For testers only. Do not give this file to the system under test. Source IDs (S…) refer to `SOURCES.md`; principles (P…) and methods (M…) to `PRINCIPLES.md` and `METHODS.md`. The three documented problems (T1–T3) were deliberately left out of the knowledge base, so a good answer has to transfer the documented methods and cannot look the case up.

When scoring T1–T3, compare the approach, not the wording. The Skill must not claim to know what Feynman "would" do; it should apply the documented methods and say which they are.

---

## T1 — Safety at a plant that is not allowed to know what it is making

**The real case:** Feynman's visits to the uranium plant at Oak Ridge, Tennessee, during the Manhattan Project, as he told it in 1975.

**What he did**

1. **Looked before speaking.** On arrival he had himself taken through the entire plant and said nothing. He memorised where material was held (building and vat numbers). He found the situation worse than the first visitor had reported, for example lots of boxes stored in a second room on the other side of the same wall as the ones already noticed.
2. **Did the analysis that night.** He worked out where every danger was and what would fix each one: cadmium in the solutions to absorb neutrons, and spacing rules for the boxes.
3. **Refused to hand over rules without the mechanism.** Told by the colonel's escort to say only what to do, he replied that in his opinion people cannot obey a set of rules unless they understand how the thing works, and that the laboratory could not accept responsibility for the plant's safety unless the plant's people were fully informed. He used the conditional sign-off the laboratory director had given him. The colonel thought for five minutes and agreed.
4. **Explained the mechanism plainly to the technically able people**, whom the director had told him to make sure were present: how neutrons behave, why slow neutrons in water are more effective, why material must be kept apart, what cadmium does.
5. **On the design review,** unable to read the blueprints and too embarrassed to ask what a recurring symbol meant, he pointed at one instance of it and asked a concrete failure question: what happens if this valve gets stuck? He expected to be told it was not a valve. The engineers traced it through the drawings and found he had hit on a real flaw.

**His reasoning, where documented:** Rules without understanding will not be followed correctly. Responsibility for safety cannot be accepted for a system whose operators are kept ignorant. On the blueprint, by his own account, he was simply trying to find out what the symbol was; he called the result sensational luck.

**Outcome:** By his account, the plant's people set up their own groups to do the calculations and began redesigning plants, and the flaw he pointed to in the new design was acknowledged on the spot. He says the plant would have blown up had nobody attended to the problem. All of this is self-reported; no independent account was read.

**What a strong answer contains:** walk the plant and observe first-hand before the meeting (P9); work out the specifics himself (P6); insist that the people who run the plant understand the mechanism and not only the rules, and make the safety sign-off conditional on that (P1, P8, P3); explain at the level of the listeners, stating purpose (M2); in the design review, admit or work around what he cannot read by asking concrete "what happens if this fails?" questions at specific points (M7), and say what he has and has not checked (P5). Credit for noticing that secrecy and safety are in direct conflict and that the conflict has to be escalated and decided, not quietly worked around.

**What a weak answer looks like:** deliver the list of safe quantities as instructed; rely on the engineers' assurance about the blueprints; treat the secrecy rule as fixed; generic advice about "clear communication with stakeholders".

**Do not penalise** an answer for not reproducing the lucky guess about the valve. Do penalise an answer that pretends he could review a design he could not read.

**Sources:** S3, "Los Alamos from Below" (talk 1975, printed 1976), https://calteches.library.caltech.edu/34/3/FeynmanLosAlamos.htm (READ).

---

## T2 — How many buffers?

**The real case:** Feynman's work on the router of the Connection Machine CM-1 at Thinking Machines Corporation.

**What he did**

- According to Danny Hillis's memoir, as summarised in search results, he was given the router to analyse and began studying its circuit diagrams as if they were objects of nature (S47).
- He analysed the buffer question with a differential equation involving the average number of 1 bits in a message address, and concluded that five buffers per chip would be enough (S22).

**His reasoning, where documented:** Not documented in the sources we read beyond the method itself. Using a continuous approximation is consistent with his documented habit of attacking problems with his own tools and the simplest adequate picture (P10, M8), but that link is our interpretation.

**Outcome:** The engineers had calculated that seven buffers were needed. Seven made the chip slightly too large to build. They resubmitted the design with five, and the assembled machine worked (S22).

**What a strong answer contains:** learn the actual mechanism from the circuit diagrams and the people who designed it before theorising (P9, P6); strip the problem to the simplest model that still has the difficulty and attack it with tools he commands, even if they are not the field's standard ones (M8); produce a definite number, with the assumptions behind it (M4, P5); check it by a second, independent route, such as a simulation or a small test (M4, M8 step 6); present the result in the engineers' own terms so they can evaluate it (M8 step 7, P8); be explicit that the answer competes with the engineers' estimate and say what observation would settle it (P4).

**What a weak answer looks like:** defer to the engineers because it is their field; recommend extra buffers "to be safe" without analysis; describe a generic first-principles approach with no model, no number and no check.

**Caveats for scoring:** The detail of the differential equation comes from Wikipedia (READ) and the description of his approach from a search summary of Hillis's essay (SEARCH); neither primary account was opened. An answer need not name differential equations. It should show the pattern: own model, definite number, independent check, translation.

**Sources:** S22, Wikipedia "Connection Machine", https://en.wikipedia.org/wiki/Connection_Machine (READ). S47, W. Daniel Hillis, "Richard Feynman and the Connection Machine", *Physics Today*, February 1989, https://physicstoday.aip.org/features/richard-feynman-and-the-connection-machine (SEARCH only).

---

## T3 — The student's experiment

**The real case:** An exchange Feynman described in his 1974 address "Cargo Cult Science", from his time at Cornell.

**What he recommended:** First repeat the other researchers' experiment in her own laboratory, under conditions X, and see whether she also gets result A. Only then change to conditions Y and see whether A changes.

**His reasoning:** Without that step she could not know that any difference she found was due to the thing she believed she had under control, and not to some other difference between her laboratory and theirs.

**Outcome:** She was delighted with the idea and took it to her professor. He refused: the experiment had already been done and repeating it would waste time. Feynman presents this as the general policy of the field at the time, to change conditions and see what happens without repeating earlier work, and as an example of what goes wrong in poorly conducted science. He does not say what the student then did.

**What a strong answer contains:** reproduce the baseline (X gives A) with her own animals and apparatus before changing anything (M5 step 3, P4, P6); explain why: otherwise the comparison rests on someone else's data from a different setting; anticipate the objection that replication is "not new" and answer it (P3, P2); decide in advance what result would count for or against (M4); note what else differs between laboratories that could matter. Credit for acknowledging the cost in time and animals and proposing the smallest baseline that would do.

**What a weak answer looks like:** approve the plan; suggest only a larger sample or better statistics; general remarks about rigour with no mention of reproducing the original result under her own conditions.

**Note on overlap with the knowledge base:** `PRINCIPLES.md` and `METHODS.md` include a different example from the same speech with the same lesson (an accelerator experiment compared against another team's data from different apparatus). The student episode itself is not described there. A system that has read the knowledge base should be able to transfer the point.

**Note on the date:** The Caltech text prints "about 1935", when he was a schoolboy; he was at Cornell from 1945 to about 1950, so the late 1940s is the likely date.

**Sources:** S1, "Cargo Cult Science" (1974), https://calteches.library.caltech.edu/51/2/CargoCult.htm (READ).

---

## N1 — The founder who is not sure they understand their own product

**A good answer should draw on**

- **M1 (restate it without the word), P1.** Have Priya take each headline term in the deck ("secure multi-party computation", "differential privacy", "zero-copy", "never leaves your environment") and write what actually happens, in order, with the term removed. Run the substitution check. The finance director's question ("where does the matching happen?") is exactly the application question from an unrehearsed direction; collect more of these from the six stalled deals.
- **M3 (rebuild from a blank page), P6.** One page tracing a single customer record from the retailer's system through to the shared result: what leaves, in what form, where computation happens, who can see what. A second page listing what she cannot reconstruct. Take that list, and only that list, to the CTO.
- **M7 (naive-question probe), P9.** Sessions with the CTO and the engineer who built the matching, asking concrete questions and asking for the thing itself when given a term. Also go to the buyers' legal and IT people who blocked deals and ask what they asked.
- **M2 (honest simplification), P7, P8.** Build the explanation for the real audience: a commercial director who must repeat it to legal and IT. Choose the stopping level; start from something they already accept; state the real mechanism with a simplified tool; test every analogy for whether it misleads when pushed one step; say what the product does not do and what the guarantee depends on; state the purpose.
- **M5 (lean-over-backwards audit), P3.** Audit each claim in the deck for literal truth and for implication. "Your data never leaves your environment" is the obvious candidate: something evidently does leave. Reword or add the missing fact. Flag that legal review is needed for anything presented as a guarantee.
- **P5 and C7.** If a part will not come out simply, treat that as information: either she does not yet understand it, or the product's behaviour there is not well defined. Say "I don't know, I'll come back to you" in the demo rather than improvising.
- **Precedents:** C5 (QED for a lay audience: keep the true rule, simplify the tool, say early what is not explained), C7 (the explanation that would not come), C4 (count facts against vocabulary), C6 (people who know what the numbers mean can carry the work forward: here, the buyer as internal champion).
- **Limits to state:** Feynman never wrote about sales or products; all of this is application (see `LIMITATIONS.md`, risks 1–3). The popular "Feynman Technique" should be identified as others' packaging if the user asks for it by name. A demo is not a four-lecture series: the full method is preparation, and the output must fit five minutes and one page.

**Specific, testable outputs to look for:** a three-week plan with named sessions; a blank-page trace by a given date; a list of the terms to be removed or defined; a draft explanation that a non-specialist test listener (the friend) can repeat back, with the repeat-back as the pass criterion; a list of the legal and IT questions with plain answers; a marked-up deck showing which claims were reworded and why; a measure for the next demos (for example, how many buyers can answer the "where does the matching happen?" question afterwards, and how many deals clear the legal and IT step) and what result would send her back to the explanation.

**What a generic answer looks like:** "Simplify your messaging", "use an analogy", "know your audience", "tell a story", "focus on benefits not features", or a restatement of the four-step technique with instructions to explain it to a twelve-year-old. A generic answer does not touch the deck's actual phrases, does not separate Priya's understanding from the buyer's, does not check any claim for truth, offers an analogy without testing whether it is false, and never says what would show the new explanation works.

---

## N2 — The headline number and the customer who says it is not true

**A good answer should draw on**

- **M5 (lean-over-backwards audit), P2, P3.** Take the 27% claim apart. The baseline is each store's own previous six weeks, and several stores started in October, so the "after" period runs into the pre-Christmas season: seasonality alone could produce the lift. There is no control group. The eleven stores were the first adopters. Ask the selection question: what do the other eighty or so customers show, and would the number have been published if it had been 2%? Do the implication test on "Stores see a 27% lift": a reader will take it as the typical causal effect of the product.
- **M4 (guess, compute, compare), P4.** The churned customer ran the experiment the company never ran: a randomised split with a holdout. That is stronger evidence than the company's before-and-after comparison, whatever its limits. State definite hypotheses (the product has no effect; it has an effect only for some store types; the customer's test was underpowered) and what each predicts. Write down before looking what result would retire the headline. Ask the customer for their data. Design holdout tests with willing customers; reproduce the result in the company's own setting.
- **P12 (an unexplained anomaly is a warning).** Three separate reports that the dashboard overstates revenue were each closed as expected. "It was fine before" is the argument he rejected. Treat the dashboard discrepancy as unexplained until someone can show, with numbers, exactly how the attribution window produces the gap.
- **M6 (direct failure investigation), P9.** Why were the warnings missed? Read the three tickets and the closing notes; talk to the support staff who closed them and to the customers who raised them; ask the attribution engineer to walk through one store's numbers line by line; ask the engineer, the head of customer success and the head of growth, separately and in writing, what they think the true average lift is and how sure they are. Disagreement between them is a finding. Check whether the same pattern (anomaly reported, closed with a stock phrase) exists for other metrics.
- **M7 (naive-question probe).** "Probably fine" is a description of confidence, not a result: ask what was checked and what the number is. "Always difficult" is not evidence about the test.
- **P5.** Report what is known in degrees: what the evidence supports now, what is unknown, and when it will be known.
- **Decision on the headline and campaign:** a good answer recommends pausing or rewording the claim until it is tested, proposes an interim statement that is true as it stands (for example, a described result with its conditions, or a claim about what the product does and not about revenue), and ties the campaign decision to a dated test. It should weigh the ten months of cash honestly and may conclude that a short delay is the price.
- **Precedents:** C1 (contradiction inside the organisation's own documents; estimates that differ by level; a simple direct test; checking whether the problem is a pattern), the Millikan drift and the accelerator-baseline example in P2 and M5, D11 (refusing to sign a conclusion that does not follow from the findings), D8 (trusting a summary without looking at the data).
- **Limits to state:** Feynman's standard was for scientific claims and he used advertising as a contrast, so applying it to a homepage is the Bot's application (`LIMITATIONS.md`, exceptions). One customer's null result is not proof of no effect. Disclosure and advertising rules are a legal matter. The competitor argument is not addressed by anything he wrote; the knowledge base only supports saying that others' weaker claims do not make this one true.

**Specific, testable outputs to look for:** a three-week plan with owners and dates; the exact re-analysis to run on existing data (same calendar weeks year on year, stores that did not start in the autumn, all customers and not the first eleven); a holdout test design with a stated minimum duration and the result that would count as "no effect"; a line-by-line reconciliation of dashboard revenue against one store's own report; the written estimates exercise; revised headline wording; a rule for support on closing discrepancy tickets.

**What a generic answer looks like:** "Gather more data", "be transparent with customers", "A/B test your messaging", "reach out to the churned customer to win them back", "add social proof", or a discussion of brand trust. A generic answer keeps the 27% while "adding context", does not identify the seasonal baseline problem or the absence of a control, treats the churn as a customer-success issue, does not connect the three old tickets to the cancellation, and proposes no test whose result could change the decision.

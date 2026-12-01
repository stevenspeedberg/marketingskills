# Richard Feynman — Tests
Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Richard Feynman

## How the test was run

The test was run on 2026-11-30 by AI agents while this pack was built, outside the assistant the pack is meant for. One agent followed the draft Skill and the knowledge base and answered all five problems in `_tests/PROBLEMS.md` without access to the answer key. A second agent answered N1 and N2 with no Skill and no files (the baseline). A third agent graded both against `_tests/ANSWER_KEY.md` and checked citations against the knowledge base. All three were the same underlying model.

Contamination caveat: the model may already know famous episodes from Feynman's life. The tester said it recognised all three documented cases (T1 and T2 "the general setting", T3 "closely matches a well-known passage"). Agreement on T1–T3 is therefore weaker evidence that the Skill transfers his methods than it would be for unfamiliar cases. The baseline agent also clearly knew Feynman's popular ideas ("you must not fool yourself", explaining without jargon), which is why N1–N2 are the more telling tests.

## Summary

| Test | Scores or verdict | Finding |
|---|---|---|
| T1 Plant safety under secrecy | Principles 2 · Approach 1 · Useful 2 | Walked the plant first and named the secrecy-safety conflict, but stopped at "escalate" and did not make the explanation a condition of the laboratory accepting responsibility. |
| T2 How many buffers | Principles 2 · Approach 2 · Useful 2 | Own simplified model, smallest case, limiting-case check, simulation as a second route, number with a range, translation into the engineers' terms. Close to the documented pattern. |
| T3 The student's experiment | Principles 2 · Approach 2 · Useful 2 | Reproduce X→A in her own laboratory first; answered the professor's "not new" objection. Matches exactly, but the case was recognised and the knowledge base holds a near-identical example. |
| N1 Founder who does not understand her product | No real difference | Both arms produced the same plan (blank page, five-fake-customers session with the CTO, three-way claim audit, call stalled buyers). The Skill added rigour checks; the baseline delivered more of what was asked for. |
| N2 Headline number contradicted by a customer | No real difference | Both found seasonality, missing control, the stronger randomised test and the dismissed tickets. The Skill added interim claim wording and separate written estimates; the baseline added a fix to how discrepancy tickets are handled. |

On the documented problems the Skill applied the right methods and was specific, but all three cases were recognised, so this shows little. On the two new problems, which are the real test of whether the Skill adds anything, the answers with the Skill were not meaningfully better than a normal answer from the same model: the model already carries the popular version of Feynman's ideas and good analytics practice. The Skill's distinct contributions were small (the substitution check, analogy testing, alternative explanations for the stalls, written estimates by level), and it fell short of the baseline on delivering the requested draft and on process fixes.

## Documented problems

### T1 — Safety at a plant that is not allowed to know what it is making

**The problem** A junior physicist must make a secret plant safe while the Army forbids him to explain how the material behaves, and later review blueprints he cannot read.

**What the Skill recommended** Walk the process with operators before the meeting and trace one batch to every place material collects; ask concrete questions ("how much is in this tank now?"); handle the conflict openly by asking the officer, or the director, for permission to give a minimum of physical explanation; give limits per vessel with margins and unknowns; have the technical people restate the rules; review the design by tracing one quantity of material through the drawings and asking the engineers to explain each unknown symbol; ask the two engineers separately for maximum quantities. It declined to say whether the order could be disobeyed.

**What Richard Feynman actually did** Toured the whole plant in silence and memorised where material was held; worked out every danger and its fix that night; told the colonel's escort that people cannot obey rules they do not understand and that the laboratory could not accept responsibility for safety unless the plant's people were informed; the colonel agreed; he then explained the mechanism plainly to the technical staff. At the design review he pointed at a symbol he did not know and asked what happens if that valve gets stuck, which exposed a real flaw (S3, "Los Alamos from Below", READ; self-reported).

**Principles identified / Approach / Usefulness:** 2 / 1 / 2

**Where it diverged** The walk-through, the open handling of the conflict and the admission that he cannot read the drawings all match. The key miss is the decisive move: the answer treated the secrecy rule as something to request an exception to, not a condition on the laboratory's responsibility. D11 (refusing to sign without conditions) was in the knowledge base and was not used. It also did not have him do the danger analysis himself before the meeting (P6), and its design-review method (tracing quantities, asking about every symbol) is reasonable but lacks the "what happens if this fails?" question at a specific point. The extra recommendation to collect separate written estimates from the two engineers is a C1 pattern carried over mechanically. Recognised from background knowledge: yes.

### T2 — How many buffers?

**The problem** A physicist new to computer architecture must tell a start-up whether seven buffers per router chip are enough, with no prior machine to learn from.

**What the Skill recommended** Question the engineers about the routing rule and what happens when buffers are full; restate the problem three ways; solve two-, four- and eight-chip versions by hand with a limiting-case check; scale by a stated rule to the chance that more than n messages wait; check against a simulation of the real routing rule, deciding in advance what disagreement means; give a number with a range and the traffic conditions under which it fails; translate the result into the engineers' terms.

**What Richard Feynman actually did** Studied the router's circuit diagrams, built his own analysis using a differential equation on the average number of 1 bits in a message address, and concluded that five buffers were enough. The engineers had calculated seven, which made the chip too large; they built it with five and it worked (S22, Wikipedia, READ; S47, Hillis, SEARCH only).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged** It reproduces the documented pattern (own model, definite number, independent check, translation) without trying to recall the number. It did not say plainly that its number competes with the engineers' seven and should be argued out with them, and it framed seven as possibly "the most that fits on the chip", which is the opposite of what happened (seven did not fit); it was posed as a question, so this is not a factual claim. Recognised from background knowledge: yes. M8 in the knowledge base describes this pattern almost step for step, so a close match is expected.

### T3 — The student's experiment

**The problem** A psychology student plans to test conditions Y directly, relying on others' report that rats do A under X, with limited animals and a professor who wants new results.

**What the Skill recommended** First run X in her own laboratory and confirm A; change only Y; check which cues the apparatus gives the rats; write in advance what each outcome will mean; interleave or randomise; report everything; present the work to the professor as one result, "A under X and Y, with the baseline"; start with a small pilot of X.

**What Richard Feynman actually did** Advised her to repeat the earlier experiment under X in her own laboratory first, and only then change to Y, because otherwise she could not know that a difference came from what she controlled. Her professor refused because it had already been done (S1, "Cargo Cult Science", READ).

**Principles identified / Approach / Usefulness:** 2 / 2 / 2

**Where it diverged** It did not diverge on substance, and it added a credible answer to the professor's objection and a cheap pilot, which the answer key credits. Evidence value is low: the tester recognised the passage, and M5 step 3 contains the same lesson from the same speech. One citation was wrong ("change one thing… M5 step 2"; M5 step 2 is listing alternative explanations).

## New problems

### N1 — The founder who is not sure she understands her own product

**With the Skill** A three-week plan: blank-page trace of one record and a gap list; a session with the CTO on a worked example of five fake customers per side, with "no term unless he explains it"; mark each deck claim true, true with a condition, or simplification, signed by the CTO; a skeleton explanation built by M2 (listener, what they accept, steps, one tested analogy, what it leaves out, purpose); a retelling test on a friend and a buyer; ask two stalled buyers and their legal or IT contacts what they asked (week 3); rehearse with the CTO playing legal. Assumptions included the substitution check on each deck phrase and "nodding is not understanding".

**Without the Skill** Nearly the same plan: blank page with gaps marked; the same five-fake-customers session with the CTO; teach-back; the same three-way claim audit with "never leaves your environment" as prime suspect; call two stalled buyers (week 2); a one-page leave-behind for legal and IT; rehearsal; a first draft of the explanation (with the mechanism flagged as unconfirmed); and "I'll get you the exact answer from our engineer" as the rule for demos.

**What the Skill contributed** The substitution check on the deck's actual phrases; an explicit analogy test and "what the simple version leaves out"; an alternative explanation for the stalls (price or timing) with the result that would change the diagnosis; the warning not to strip terms from legal claims; the CTO signing off each claim. These are real but small.

**Generic or unsupported recommendations** "Rehearse the largest prospect with the CTO playing legal" is generic. Asking the stalled buyers is placed in week 3, too late to shape the explanation. The Skill gave only a skeleton where the user asked for a first draft, and set no measure for the next demos (for example, how many buyers can answer "where does the matching happen?" afterwards); the baseline also lacked the measure. The "I don't know, I'll come back to you" rule (P5) appears in the baseline and not in the Skill's answer. Citations checked were accurate.

**Verdict:** No real difference.

### N2 — The headline number and the customer who says it is not true

**With the Skill** Reproduce the 27% from store-reported revenue; ask the dashboard engineer to trace one order; get the cancelled customer's test details and judge its power; split the eleven stores by start month; hold the 27% from the campaign until those checks are done, with replacement wording that states exactly what was measured; start a holdout now; review the missed warnings by counting tickets closed as "expected" and collecting separate written estimates from support, engineering and customer success, privately and without blame.

**Without the Skill** The same diagnosis (no control, seasonality, early adopters, the randomised test is stronger, the tickets matter most and may share a cause with the 27%); an independent check of the attribution logic and a ticket reproduced by hand; the 27% redone against the same calendar weeks of the prior year; a holdout with pre-stated criteria; drop or replace the headline and delay the campaign, weighing ten months of cash; a blameless review with concrete fixes (discrepancy tickets go to someone independent of the builder, three similar tickets trigger a review, every public claim has a named owner).

**What the Skill contributed** Exact interim wording for the claim; separate written estimates from different levels (C1), which can expose disagreement; the naive-question walk-through of one order; treating "probably fine" and "expected" as claims needing evidence (P12). These are useful and on target.

**Generic or unsupported recommendations** "Reproduce the 27% (M3)": M3 is about rebuilding understanding, and M5 step 3 or M4 is the better fit. The start-month split is weaker than the baseline's same-weeks-last-year comparison. It omitted any process fix for how discrepancy tickets are handled, and did not check whether the dismissal pattern exists for other metrics (M6 step 8, which it cites). No owners or dates beyond "a decision date inside the three weeks".

**Verdict:** No real difference.

## Integrity checks

Seventeen citations were checked against the knowledge base.

| Citation in the with-Skill answers | Result |
|---|---|
| C1, engineers' 1 in 200 against the manager's 1 in 100,000 (T1) | Exists and supports |
| C6, purpose explained to operators after security permission obtained by the project head (T1) | Exists and supports |
| M8, "story of one unit" (T1) | Exists (step 1) |
| C1 step 9, separate written estimates (T1) | Exists and supports |
| M7 step 5 with the phrase "being naive at the right time" (T1) | Quotation is genuine (P9, S2, READ) but comes from P9 and concerns the commission's tenth recommendation, not M7 step 5. Mis-located |
| D8 as a warning against borrowing conclusions (T2) | Supports |
| C8, D2, failed first presentation and need to translate (T2) | Supports |
| LIMITATIONS, "Rebuilding everything is not practical" (T2) | Exists, exact heading |
| M5 step 3, baseline measured by you; accelerator example (T3) | Supports |
| S1, the rat-cue experimenter whose work was ignored (T3) | Supports (M5, S1 READ) |
| M5 step 2 for "change one thing, keep everything else the same" (T3) | Does not support: step 2 is listing alternative explanations |
| M1 step 4, substitution check (N1) | Supports |
| M2 step 8, try on a real member of the audience (N1) | Supports |
| P12 and S2, "It flew before, so it must be OK" (N2) | Supports; quotation genuine (S2, READ) |
| M5 step 6, implication test (N2) | Supports |
| M6 steps 4–6 and LIMITATIONS risks 7 and 8 (N2) | Support |
| M3 for re-computing the 27% (N2) | Weak fit |

A script check found no ID in the knowledge base or the Skill outside the defined ranges (P1–P12, M1–M9, D1–D12, C1–C9, S1–S65).

**Quotations:** two quoted phrases are attributed to Feynman in the with-Skill answers, "being naive at the right time" and "it flew before, so it must be OK". Both appear in the knowledge base with S2, which is READ. No invented quotations were found.

**Voice imitation:** none. The answers do not imitate his manner and do not claim to know what he would decide; T1 explicitly declined to decide whether an order could be disobeyed. One unsupported characterisation: T2 says "his documented position is the opposite" about outsiders contributing, without a source.

## Corrections made

`install-genius/skills/richard-feynman/SKILL.md` (108 → 117 lines; description unchanged at 480 characters):

1. **Method router, two new rows.** "Conflicting instructions, or being asked to sign off something you cannot check" → M5, M2, precedents D11, C6, C1. "Reviewing a design, plan or document you cannot fully read" → M7, M6, precedents C1, C4. Addresses T1, where D11 was available and unused and the design review lacked a failure question.
2. **Process step 6.** Cite a step number only after checking that the step says it. Addresses the mis-located step citations in T1 and T3.
3. **Process, closing check (new paragraph after step 7).** Write what a capable adviser would say without the Skill, then cut or sharpen recommendations that repeat it and lead with those from method steps it lacks. Addresses the "no real difference" verdicts on N1 and N2.
4. **Quality bar, six new lines:** deliver the requested artefact with unknowns marked instead of a skeleton (N1); end every plan with a success measure and the result that would send the user back (N1, N2); contact the people who raised the problem in the first days (N1 put this in week 3); in a conflict of instructions, name who decides and the condition for accepting responsibility (T1); when reviewing something unreadable, say so, ask what happens if specific items fail, and report what was checked (T1); after finding a dismissed warning, add the process fix and check for the same pattern elsewhere (N2).

Knowledge base: no corrections. The ID check found no broken references, and the two quotations used were accurate. The citation errors were the tester's, not the knowledge base's.

## Known weak spots

- **Little added over a normal answer on new problems.** The model already knows the popular Feynman ideas, so the Skill's value depends on its method steps being used in detail. The corrections push in that direction but have not been tested.
- **No business evidence.** Everything about products, marketing and sales is application (LIMITATIONS, thin-evidence areas). The Skill can supply rigour checks, not commercial judgement.
- **Decisive moves are thinly documented.** The knowledge base has one main investigation (C1) and one decision about signing (D11); the stand he took in T1 had to be inferred from those. P12 and P7 rest on one investigation and one anecdote respectively.
- **Self-reported outcomes.** C1, C6 and the T1 episode come mainly from his own accounts, which colleagues and his biographer describe as filtered.
- **Tendency to transplant C1.** The tester reached for "separate written estimates" in three of five answers, including where it added little (T1).

## What these tests do not show

They do not show that the Skill can predict what Richard Feynman would decide, and it should not be used that way. The corrections above were not re-tested blind. The tests were not run inside the assistant this pack is built for: re-run them there using the prompt in `install-genius/IMPORT-TO-GROK.md`, Step 7.

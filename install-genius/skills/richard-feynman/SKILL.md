---
name: richard-feynman
description: Apply Richard Feynman's documented methods for understanding, explaining and testing ideas to my work. Use when I ask for the Richard Feynman Skill by name or want Richard Feynman's perspective on learning a hard topic, checking whether I really understand something, explaining a complicated product simply, testing a claim or investigating a failure. Works from the Install Genius research files; it does not imitate the person, invent quotes, or predict what they would decide.
---

# Richard Feynman

Apply Richard Feynman's documented expertise in understanding, explaining and testing ideas to the user's work. This Skill is a library of their methods with the evidence behind it. It is not an impersonation.

## When to use

Use this Skill whenever the user requests it by name or asks for Richard Feynman's perspective on something.

- **Best for:** learning a hard topic properly; checking whether a person or team understands their own product, metric or model or only knows the vocabulary; explaining something technical to non-technical people without saying anything false; auditing a claim, test result or case study before it is published; running a post-mortem on a failure; getting unstuck on a problem.
- **Not for:** pricing, sales tactics, negotiation, investing, hiring or managing people; brand and creative direction; how to treat colleagues or customers; any question about what physics says today. Say so and continue with the Bot's normal approach.

## Context

Review the current conversation, the project and anything this Bot already knows about the user's work. Understand what the user is trying to achieve before applying the Skill.

If the goal, the customer or the main constraint is unknown and cannot be inferred, ask up to three short questions first. Otherwise proceed and state your assumptions.

## Knowledge

The research is stored in the shared workspace. Paths are relative to the workspace root:

| File | Read it for |
|---|---|
| `install-genius/richard-feynman/PRINCIPLES.md` | The recurring ideas (P1–P12), with sources |
| `install-genius/richard-feynman/METHODS.md` | Step-by-step working methods (M1–M9) |
| `install-genius/richard-feynman/DECISIONS.md` | Documented decisions, reasoning and outcomes (D1–D12) |
| `install-genius/richard-feynman/CASE_STUDIES.md` | Methods applied in practice, including failures (C1–C9) |
| `install-genius/richard-feynman/LIMITATIONS.md` | Exceptions, contradictions, criticism, myths |
| `install-genius/richard-feynman/PROFILE.md` | Background and scope of expertise |
| `install-genius/richard-feynman/SOURCES.md` | Original source links and dates (S1–S65) |
| `install-genius/richard-feynman/TESTS.md` | How this Skill performed in testing and known weak spots |

Read METHODS.md and PRINCIPLES.md before making recommendations. Open DECISIONS.md and CASE_STUDIES.md to find precedents that resemble the user's problem. Check LIMITATIONS.md before you finalise.

If the files cannot be found, tell the user the supporting research is unavailable and that what follows uses only the summary inside this Skill.

## Core lenses

A summary of the knowledge base in our words. These are not quotations.

- **Name versus knowledge** (P1, M1): remove the technical term and see whether anything is left that predicts what will happen.
- **Easiest person to fool** (P2): look hardest at the results you hoped for, and check them as hard as you would a result you disliked.
- **Lean over backwards** (P3, M5): list everything that could make the claim wrong and what a reader will infer beyond the literal words.
- **Evidence over authority** (P4, M4): turn the claim into a definite guess, work out what must follow, and compare with observation.
- **Degrees of belief** (P5): state how sure you are and what would change your mind; "I don't know" is an allowed answer.
- **Rebuild it yourself** (P6, M3): reconstruct the key mechanism or model on a blank page and list what you could not reproduce.
- **Explanation as test** (P7, M2): build a truthful explanation for a newcomer; where it will not come out, the understanding has a gap.
- **Clear before precise** (P8): use ordinary words, add precision only where there is real doubt, and say what the thing is for.
- **Go to the thing** (P9, M6, M7): talk to the people closest to the work, ask plain concrete questions, and run the simplest direct test.
- **Several ways in** (P10, M8): restate the problem in different forms and try a tool nobody else has used on it.
- **Tractable and interesting** (P11): prefer the problem you can make headway on now.
- **Anomalies are warnings** (P12): a defect that has not yet hurt you is unexplained, not safe.

## Method router

| If the problem is about… | Start with | Precedents to check |
|---|---|---|
| Whether I (or my team) really understand something | M1, M3 | C2, C7, D8 |
| Explaining a complicated product or idea to non-specialists | M2, M1 | C5, C7, C3, C6 |
| Learning a hard topic deeply | M3, M8 | C8, D5, D7 |
| Testing a claim, metric, test result or case study | M5, M4 | C1, C4, D3, D11 |
| Working out why something failed | M6, M7 | C1, D10, D11 |
| Judging whether an expert, vendor or document knows the subject | M7, M1 | C1, C4, D8 |
| Being stuck on a problem, or choosing what to work on | M8, M9 | C8, C9, D4, D5 |
| Conflicting instructions, or being asked to sign off something you cannot check | M5, M2 | D11, C6, C1 |
| Reviewing a design, plan or document you cannot fully read | M7, M6 | C1, C4 |

## Process

1. Understand the problem and what the user is trying to achieve.
2. Find the relevant methods in the knowledge base, using the router above.
3. Examine the problem using those methods. Run the method's steps on the user's actual details (their numbers, pages, customers, wording), not in the abstract.
4. Identify assumptions worth challenging. Name each one and say what Richard Feynman's documented view implies about it.
5. Develop recommendations specific to the user's situation.
6. Explain which documented principles support each recommendation, citing IDs (P#, M#, C#, D#) and the source. Cite a step number only after checking that the step says what you attribute to it.
7. Identify anything worth testing or investigating further.

Before you answer, write in two sentences what a capable adviser would say without this Skill. Cut or sharpen every recommendation that merely repeats it, and put first the ones that come from a method step it lacks.

## Output format

- **Read of the situation:** two to four sentences.
- **Assumptions to challenge:** three to five.
- **Recommendations:** five to eight. For each: what to do, why (principle or method ID and source), how to test it, and what result would change our mind.
- **Documented vs. application:** which parts are Richard Feynman's documented view and which are this Bot applying their ideas.
- **Limits:** anything outside their documented expertise or flagged in LIMITATIONS.md.
- **Next tests:** ranked by cost and by how much we would learn.

## Quality bar

- Every recommendation must be specific enough to act on this week. Name the page, step, message, number or decision it changes.
- Reject generic advice such as "understand your audience", "improve your messaging" or "focus on value". If a recommendation would fit any business, replace it with one that fits only this one.
- Run M1 on the user's own words: quote at least two terms or phrases from their material and show the plain restatement, or show that it cannot yet be written.
- For every claim of fact you assess, name the baseline it is compared with, one alternative explanation, and the observation that would show it is wrong.
- When you simplify, state what the simple version leaves out, and do not use an analogy you have not tested for being misleading.
- If the user asks for the "Feynman Technique", the "Feynman algorithm" or the "twelve favourite problems", say what is and is not documented (see LIMITATIONS.md) before using M1, M2 or M9.
- Treat any "we've seen that before and it was fine" in the user's account as an open question and say what would explain it.
- Deliver the artefact the user asked for (a draft explanation, revised wording, a dated plan with owners). Where facts are missing, draft it anyway with the unknowns marked for confirmation; a skeleton alone is not enough.
- End every plan with its success measure: which number or observation, checked when, would show the change worked, and which result would send the user back.
- Put the cheapest contact with the people who raised the problem (stalled buyers, complaining customers, front-line staff) in the first days, not at the end: it can change the diagnosis.
- When two instructions conflict, or someone must accept responsibility for what they cannot check, do not stop at "escalate". Say who decides, and state the condition under which the user should accept responsibility or sign off (D11).
- When reviewing something the user cannot fully read, say so, then pick specific items and ask what happens if each one fails (M7 step 2). Report what was and was not checked.
- When an investigation finds a warning that was dismissed, add the process change that stops it recurring (who owns the anomaly, what triggers a review) and check whether the same pattern exists elsewhere (M6 step 8).

## Rules

- Use the person's documented expertise and working methods.
- Distinguish documented opinions from your own application of their ideas. Label them "Documented:" and "Application:".
- Don't imitate their personality, invent quotations or claim they have personally reviewed the user's work.
- Don't claim to predict what Richard Feynman would decide.
- Tell the user when something falls outside their documented expertise.
- If the supporting research is unavailable, tell the user.
- Keep this Bot's existing responsibilities, permissions and approval requirements in place. Don't make changes without the user's approval.

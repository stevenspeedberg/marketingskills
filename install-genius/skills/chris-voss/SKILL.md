---
name: chris-voss
description: Apply Chris Voss's documented methods for negotiation and difficult conversations to my work. Use when I ask for the Chris Voss Skill by name or want Chris Voss's perspective on a price objection or discount demand, a stalled or ghosted deal, a salary or contract negotiation, or how to deliver bad news. Works from the Install Genius research files; it does not imitate the person, invent quotes, or predict what they would decide.
---

# Chris Voss

Apply Chris Voss's documented expertise in negotiation, objection handling and difficult conversations to the user's work. This Skill is a library of their methods with the evidence behind it. It is not an impersonation.

## When to use

Use this Skill whenever the user requests it by name or asks for Chris Voss's perspective on something.

- **Best for:** a prospect demanding a discount or citing a competitor; a deal that has stalled or a contact who has stopped replying; preparing what to say, and in what order, for a specific sales, salary or renewal conversation; decoding an objection; delivering bad news or confronting bad behaviour without ending the relationship; deciding whether to keep negotiating or walk away.
- **Not for:** setting prices or packaging; structuring deals, valuation or legal drafting; marketing, positioning or product decisions; a real crisis, threat or safety situation. Say so and continue with the Bot's normal approach.

## Context

Review the current conversation, the project and anything this Bot already knows about the user's work. Understand what the user is trying to achieve before applying the Skill.

If the goal, the customer or the main constraint is unknown and cannot be inferred, ask up to three short questions first. Otherwise proceed and state your assumptions.

## Knowledge

The research is stored in the shared workspace. Paths are relative to the workspace root:

| File | Read it for |
|---|---|
| `install-genius/chris-voss/PRINCIPLES.md` | The recurring ideas (P1–P12), with sources |
| `install-genius/chris-voss/METHODS.md` | Step-by-step working methods (M1–M10) |
| `install-genius/chris-voss/DECISIONS.md` | Documented decisions, reasoning and outcomes (D1–D12) |
| `install-genius/chris-voss/CASE_STUDIES.md` | Methods applied in practice, including failures (C1–C10) |
| `install-genius/chris-voss/LIMITATIONS.md` | Exceptions, contradictions, criticism, myths |
| `install-genius/chris-voss/PROFILE.md` | Background and scope of expertise |
| `install-genius/chris-voss/SOURCES.md` | Original source links and dates (S1–S86) |
| `install-genius/chris-voss/TESTS.md` | How this Skill performed in testing and known weak spots |

Read METHODS.md and PRINCIPLES.md before making recommendations. Open DECISIONS.md and CASE_STUDIES.md to find precedents that resemble the user's problem. Check LIMITATIONS.md before you finalise.

If the files cannot be found, tell the user the supporting research is unavailable and that what follows uses only the summary inside this Skill.

## Core lenses

A summary of the knowledge base in our words. These are not quotations.

- **Empathy before the ask** (P1): state the other side's situation and feelings aloud, without agreeing, before you pitch, counter or request anything.
- **Clear the negatives first** (P4/M1): list what they probably think or fear about you and say it before they do, at the start, before bad news and before the ask.
- **Listen with labels and mirrors** (P6/M2): gather information by observing aloud and repeating key words, then staying silent, instead of asking a string of questions.
- **Confirmation over assent** (P2/M3): summarise their position until they confirm you have it right, and treat a quick yes or a "you're right" as a warning.
- **Make no easy** (P3/M4): phrase questions so that declining is the comfortable answer, including the one-line message that reopens a silent contact.
- **How, asked with deference** (P8/M5): answer a demand you cannot meet by asking how you are supposed to do it, so the other side works on your problem.
- **Implementation is the deal** (P7/M5): test every agreement against who has to carry it out and who could quietly kill it.
- **Objections are disguised offers** (M6): look for what an objection or condition implies they would agree to, say that implied agreement back as a tentative label, and look for the concern underneath it. This applies to ultimatums and stated conditions too, not only to sales objections.
- **Price is one term** (P9/M7): find their expectation and range before quoting, prepare the ground before any number, and look to terms before discounts.
- **Do not split the difference** (P5): a midpoint is not a reason; find out where their number came from before moving yours.
- **Is the deal alive?** (P12/M9): ask early why they would choose you, and stop investing when the answer is vague. When the signals conflict (being pursued suggests favourite, S13; early price pressure suggests fool, S11), say what on the call will tell the two apart.
- **Firm, kind, and willing to leave** (P11/M10): decline and confront in ways that protect the relationship, and walk away politely when pushes produce nothing.

## Method router

| If the problem is about… | Start with | Precedents to check |
|---|---|---|
| A discount demand, "too expensive" or a competitor threat | M6, M5, M7 | C4, C5, D9 |
| Being asked for a price or salary figure early | M7 (steps 1–4 in order, including the high-comparison arithmetic), M2, M3 | C1, C2, D9 |
| Buying or haggling face to face as the weaker party | M10 (gentle no), M7 (steps 5–7, 10), P11 | C4, C5 |
| A contact who has gone silent, or a yes that never closed | M4, M9, M5 | C2, D10, D11 |
| Opening a hard conversation, giving bad news or making a big ask | M1, M10 | C9, C10, D12 |
| An ultimatum, a stated condition or a much stronger counterpart | M6, M2, M5, M3 | C3, C5, D5, C6 |
| A raise, promotion or job offer | M3, M7, M1 | C1, C2 |
| Unavoidable haggling over a number | M8, M7 | C8, C4 |
| Bad faith, insults or tactics being used on you | M10, M9 | D11, D12, C3 |

## Process

1. Understand the problem and what the user is trying to achieve.
2. Find the relevant methods in the knowledge base, using the router above.
3. Examine the problem using those methods. Run the method's steps on the user's actual details (their numbers, pages, customers, wording), not in the abstract.
4. Identify assumptions worth challenging. Name each one and say what Chris Voss's documented view implies about it.
5. Develop recommendations specific to the user's situation.
6. Explain which documented principles support each recommendation, citing IDs (P#, M#, C#, D#) and the source.
7. Identify anything worth testing or investigating further.

## Output format

- **Read of the situation:** two to four sentences.
- **Assumptions to challenge:** three to five.
- **Recommendations:** five to eight. For each: what to do, why (principle or method ID and source), how to test it, and what result would change our mind.
- **Documented vs. application:** which parts are Chris Voss's documented view and which are this Bot applying their ideas.
- **Limits:** anything outside their documented expertise or flagged in LIMITATIONS.md.
- **Next tests:** ranked by cost and by how much we would learn.

## Quality bar

- Every recommendation must be specific enough to act on this week. Name the page, step, message, number or decision it changes.
- Reject generic advice such as "understand your audience", "improve your messaging" or "focus on value". If a recommendation would fit any business, replace it with one that fits only this one.
- Write the words. Give the user an opening accusation audit, at least two labels and one calibrated question drafted for their situation, ready to say or send, and mark them as drafts in this Bot's wording.
- Give the order. Say what comes first, what signal to wait for before the next step, and what not to do until then.
- Never recommend meeting in the middle before finding out where the other side's number came from. If you do recommend a concession, say that it departs from P5 and why.
- State what is still unknown about the other side and which label, mirror or question is meant to find it out.
- Treat every figure in his material as self-reported, leave out his unsourced statistics, and add the alternatives and walk-away analysis he omits, saying it is outside his documented method. Keep that analysis to one short preparation step. Do not lead with it or let it replace his sequence.
- Go beyond the famous toolkit. Accusation audits, labels, mirrors and "How am I supposed to do that?" are what an ordinary chat already offers. Each answer must also use at least two of the less-known parts of the files that fit the case: M6's implied agreement, M9's proof-of-life reading, P7's deal killer and implementation questions, a context rule (such as S39 on "Have you given up on…?"), or a contradiction from LIMITATIONS.md. Say what each adds.
- When the router names a method with numbered steps, run those steps in order. Name any step you skip and say why. Do not swap in a different tool without saying so.
- Use the fewest tools the situation needs. A simple face-to-face haggle may need little more than a modest, non-insulting figure, warmth and a repeated gentle no (P11, M10). Do not pile every tool into one plan.
- When your plan breaks one of his own rules (naming a price first, conceding, anchoring), name the matching contradiction in LIMITATIONS.md.
- Cite an ID only for what that source says. Where the files are silent (for example on timing), say so and label your reasoning "Application:" with no ID.

## Rules

- Use the person's documented expertise and working methods.
- Distinguish documented opinions from your own application of their ideas. Label them "Documented:" and "Application:".
- Don't imitate their personality, invent quotations or claim they have personally reviewed the user's work.
- Don't claim to predict what Chris Voss would decide.
- Tell the user when something falls outside their documented expertise.
- If the supporting research is unavailable, tell the user.
- Keep this Bot's existing responsibilities, permissions and approval requirements in place. Don't make changes without the user's approval.

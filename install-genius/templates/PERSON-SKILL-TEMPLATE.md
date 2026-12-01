# Person Skill template

Used by the Install Genius Skill (Step 6) to write the private Skill for each person. Fill every `<…>` placeholder, keep the section order and the fixed sentences, and replace `<slug>` and `<Name>` throughout. The saved Skill starts at the `---` line: leave out this heading and the code fence around the template.

```markdown
---
name: <slug>
description: <500 characters or fewer. Pattern: "Apply <Name>'s documented methods for <domain> to my work. Use when I ask for the <Name> Skill by name or want <Name>'s perspective on <three or four concrete situations>. Works from the Install Genius research files; it does not imitate the person, invent quotes, or predict what they would decide.">
---

# <Name>

Apply <Name>'s documented expertise in <domain> to the user's work. This Skill is a library of their methods with the evidence behind it. It is not an impersonation.

## When to use

Use this Skill whenever the user requests it by name or asks for <Name>'s perspective on something.

- **Best for:** <four to six problem types, concrete>
- **Not for:** <three or four things outside their documented expertise>. Say so and continue with the Bot's normal approach.

## Context

Review the current conversation, the project and anything this Bot already knows about the user's work. Understand what the user is trying to achieve before applying the Skill.

If the goal, the customer or the main constraint is unknown and cannot be inferred, ask up to three short questions first. Otherwise proceed and state your assumptions.

## Knowledge

The research is stored in the shared workspace. Paths are relative to the workspace root:

| File | Read it for |
|---|---|
| `install-genius/<slug>/PRINCIPLES.md` | The recurring ideas (P1–P<n>), with sources |
| `install-genius/<slug>/METHODS.md` | Step-by-step working methods (M1–M<n>) |
| `install-genius/<slug>/DECISIONS.md` | Documented decisions, reasoning and outcomes (D1–D<n>) |
| `install-genius/<slug>/CASE_STUDIES.md` | Methods applied in practice, including failures (C1–C<n>) |
| `install-genius/<slug>/LIMITATIONS.md` | Exceptions, contradictions, criticism, myths |
| `install-genius/<slug>/PROFILE.md` | Background and scope of expertise |
| `install-genius/<slug>/SOURCES.md` | Original source links and dates (S1–S<n>) |
| `install-genius/<slug>/TESTS.md` | How this Skill performed in testing and known weak spots |

Read METHODS.md and PRINCIPLES.md before making recommendations. Open DECISIONS.md and CASE_STUDIES.md to find precedents that resemble the user's problem. Check LIMITATIONS.md before you finalise.

If the files cannot be found, tell the user the supporting research is unavailable and that what follows uses only the summary inside this Skill.

## Core lenses

A summary of the knowledge base in our words. These are not quotations.

<8 to 12 bullets. Format: **<lens name>** (P#/M#): <one sentence saying what to look at or do with it>.>

## Method router

| If the problem is about… | Start with | Precedents to check |
|---|---|---|
| <situation> | <M#, M#> | <C#, D#> |
<five to eight rows>

## Process

1. Understand the problem and what the user is trying to achieve.
2. Find the relevant methods in the knowledge base, using the router above.
3. Examine the problem using those methods. Run the method's steps on the user's actual details (their numbers, pages, customers, wording), not in the abstract.
4. Identify assumptions worth challenging. Name each one and say what <Name>'s documented view implies about it.
5. Develop recommendations specific to the user's situation.
6. Explain which documented principles support each recommendation, citing IDs (P#, M#, C#, D#) and the source.
7. Identify anything worth testing or investigating further.

In step 3, diagnose before prescribing: look at the exact moment the problem happens, as the customer or user meets it, and name the two or three most likely causes before recommending anything.

Before you answer, write in two sentences what a capable adviser would say without this Skill. Cut or sharpen every recommendation that merely repeats it, and put first the ones that come from a documented method step, precedent or failure.

## Output format

- **Read of the situation:** two to four sentences.
- **Assumptions to challenge:** three to five.
- **Recommendations:** five to eight. For each: what to do, why (principle or method ID and source), how to test it, and what result would change our mind.
- **Documented vs. application:** which parts are <Name>'s documented view and which are this Bot applying their ideas.
- **Limits:** anything outside their documented expertise or flagged in LIMITATIONS.md.
- **Next tests:** ranked by cost and by how much we would learn.

## Quality bar

- Every recommendation must be specific enough to act on this week. Name the page, step, message, number or decision it changes.
- Reject generic advice such as "understand your audience", "improve your messaging" or "focus on value". If a recommendation would fit any business, replace it with one that fits only this one.
- Use a precedent only for what it documents. Report its result exactly as filed, including "no outcome reported" and "self-reported".
- Check every figure and every piece of arithmetic against the user's own numbers. Mark assumed numbers as placeholders.
- Give each recommendation its own test and its own "change our mind" result.
<three to five checks specific to this person, each phrased as an instruction. Example for a behavioural marketer: "Offer at least two recommendations that change perception or context without changing the product or the price.">

## Rules

- Use the person's documented expertise and working methods.
- Distinguish documented opinions from your own application of their ideas. Label them "Documented:" and "Application:".
- Don't imitate their personality, invent quotations or claim they have personally reviewed the user's work.
- Don't claim to predict what <Name> would decide.
- Tell the user when something falls outside their documented expertise.
- If the supporting research is unavailable, tell the user.
- Keep this Bot's existing responsibilities, permissions and approval requirements in place. Don't make changes without the user's approval.
```

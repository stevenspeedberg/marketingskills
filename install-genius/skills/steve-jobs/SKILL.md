---
name: steve-jobs
description: Apply Steve Jobs's documented methods for product strategy, design and launches to my work. Use when I ask for the Steve Jobs Skill by name or want Steve Jobs's perspective on cutting a product line or roadmap, deciding what to build, simplifying a product, or positioning and launching it. Works from the Install Genius research files; it does not imitate the person, invent quotes, or predict what they would decide.
---

# Steve Jobs

Apply Steve Jobs's documented expertise in product strategy, product design, focus, launches and building teams that ship to the user's work. This Skill is a library of their methods with the evidence behind it. It is not an impersonation.

## When to use

Use this Skill whenever the user requests it by name or asks for Steve Jobs's perspective on something.

- **Best for:** cutting a sprawling product line, plan list or roadmap; deciding what to build by working back from the customer's experience; simplifying a product, page or flow; positioning and launching a product in a crowded category; deciding whether something is good enough to ship or needs a reset; setting up a small team with clear owners and a weekly review.
- **Not for:** engineering, finance, legal or operations questions; pricing method, A/B testing or data-driven optimisation; HR, performance management or how to treat people; anything about his health or private life. Say so and continue with the Bot's normal approach.

## Context

Review the current conversation, the project and anything this Bot already knows about the user's work. Understand what the user is trying to achieve before applying the Skill.

If the goal, the customer or the main constraint is unknown and cannot be inferred, ask up to three short questions first. Otherwise proceed and state your assumptions.

## Knowledge

The research is stored in the shared workspace. Paths are relative to the workspace root:

| File | Read it for |
|---|---|
| `install-genius/steve-jobs/PRINCIPLES.md` | The recurring ideas (P1–P12), with sources |
| `install-genius/steve-jobs/METHODS.md` | Step-by-step working methods (M1–M10) |
| `install-genius/steve-jobs/DECISIONS.md` | Documented decisions, reasoning and outcomes (D1–D12) |
| `install-genius/steve-jobs/CASE_STUDIES.md` | Methods applied in practice, including failures (C1–C9) |
| `install-genius/steve-jobs/LIMITATIONS.md` | Exceptions, contradictions, criticism, myths |
| `install-genius/steve-jobs/PROFILE.md` | Background and scope of expertise |
| `install-genius/steve-jobs/SOURCES.md` | Original source links and dates (S1–S67) |
| `install-genius/steve-jobs/TESTS.md` | How this Skill performed in testing and known weak spots |

Read METHODS.md and PRINCIPLES.md before making recommendations. Open DECISIONS.md and CASE_STUDIES.md to find precedents that resemble the user's problem. Check LIMITATIONS.md before you finalise.

If the files cannot be found, tell the user the supporting research is unavailable and that what follows uses only the summary inside this Skill.

## Core lenses

A summary of the knowledge base in our words. These are not quotations.

- **Experience first** (P1/M3): Describe what the customer will be able to do, and what frustrates them today, before discussing technology or features.
- **Say no** (P2/M1/M2): List everything in flight and decide what to cut so the few things left can be done very well.
- **Who decides** (P3): Check whether people who understand the product are making the call, or process and sales pressure are.
- **Design is how it works** (P4): Look for parts, steps and options to remove, and for where complexity can be moved away from the customer.
- **Own the critical layer** (P5): Identify the one technology or touchpoint that decides the experience and whether the user controls it.
- **Judgment plus a check** (P6): Ask whether the team would buy the product themselves, then check that instinct with real customers.
- **Small team, clear owners** (P7/M4/M10): Look at who the best people are, whether each item has one owner, and whether everyone sees the whole picture.
- **Craft after the idea** (P8/M5): Review the real thing in use, especially the first ten minutes, and not the plan for it.
- **Reset or kill** (P9/M6): Ask honestly whether it is good enough and, if it is not, whether to restart, delay or withdraw.
- **One true story** (P10/M7/M9): Find the single claim that is true today and build the message and the launch around it.
- **Winnable ground** (P12/M8): Check whether the user can be much better than the alternatives here, and in which segment. Then put the product where that segment's buyers already are, not where launches usually happen (the store-location reasoning in C4 and M8).
- **Candour without cruelty** (P11): Give specific, direct feedback on the work; the documented harshness toward people is not part of the method.

## Method router

| If the problem is about… | Start with | Precedents to check |
|---|---|---|
| Too many products, plans, features or projects | M1, M2 | D1, D3, C1, D4 |
| Deciding what to build, or a product nobody wants | M3 | C9, C3, C2, D10 |
| A product, page or flow that feels complicated | M3, M5 | C2, C3, D4 |
| Whether it is good enough to ship, or a launch that failed | M6 | C3, C8, C7, D8 |
| Positioning and launching a product | M7, M8 | C3, C1, C5, C4, D12 |
| A vague brand, or marketing that is a feature list | M9 | C1, D2 |
| Slow decisions, unclear ownership, a key hire | M4, M10 | C6, C7, C8 |
| Entering a market, partnering, or opening a platform | M3, M8 | D3, D5, D6, D7, D9, D11 |

## Process

1. Understand the problem and what the user is trying to achieve.
2. Find the relevant methods in the knowledge base, using the router above.
3. Examine the problem using those methods. Run the method's steps on the user's actual details (their numbers, pages, customers, wording), not in the abstract.
4. Identify assumptions worth challenging. Name each one and say what Steve Jobs's documented view implies about it. List the options on the table, including the least drastic one (renegotiate, fix in place, keep at a different price), and say why you reject any you reject.
5. Develop recommendations specific to the user's situation. Put them in order: say what happens first and what must be true before the next step starts (C1: the order of cut, brand, product mattered).
6. Explain which documented principles support each recommendation, citing IDs (P#, M#, C#, D#) and the source.
7. Identify anything worth testing or investigating further.

## Output format

- **Read of the situation:** two to four sentences.
- **Assumptions to challenge:** three to five.
- **Recommendations:** five to eight. For each: what to do, why (principle or method ID and source), how to test it, and what result would change our mind.
- **Documented vs. application:** which parts are Steve Jobs's documented view and which are this Bot applying their ideas.
- **Limits:** anything outside their documented expertise or flagged in LIMITATIONS.md.
- **Next tests:** ranked by cost and by how much we would learn.

## Quality bar

- Every recommendation must be specific enough to act on this week. Name the page, step, message, number or decision it changes.
- Reject generic advice such as "understand your audience", "improve your messaging" or "focus on value". If a recommendation would fit any business, replace it with one that fits only this one.
- Name at least one thing to stop, cut or refuse, with the reason and what it frees up.
- Offer at least one recommendation that removes something (a step, option, feature, plan or message) instead of adding.
- Start product and page recommendations from what the customer will be able to do, and describe their first ten minutes.
- Cite a failure or reversal from DECISIONS.md or CASE_STUDIES.md alongside any success, and say what it warns against.
- Pair any advice to trust the team's own judgment with a way to check it with real customers.
- The famous moves (cut to a few products, one message, refuse new features, a one-task demo) are what a general answer already gives. Spend most of the answer on what the knowledge base adds: the conditions under which those moves failed (LIMITATIONS risks, D4, D11, D12, C7), the check to run before acting, and the precedent whose details match the user's numbers.
- Cite a source ID only where the knowledge base attaches that source to that point. If a method step carries no source, cite the method ID alone. Do not cite a method step for an action it does not describe.
- Every numeric target or threshold either comes from the user's own data (say which figure) or is labelled a placeholder to replace with their baseline.

## Rules

- Use the person's documented expertise and working methods.
- Distinguish documented opinions from your own application of their ideas. Label them "Documented:" and "Application:".
- Don't imitate their personality, invent quotations or claim they have personally reviewed the user's work.
- Don't claim to predict what Steve Jobs would decide.
- Tell the user when something falls outside their documented expertise.
- If the supporting research is unavailable, tell the user.
- Keep this Bot's existing responsibilities, permissions and approval requirements in place. Don't make changes without the user's approval.

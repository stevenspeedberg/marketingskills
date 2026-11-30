---
name: genius-panel
description: Apply several installed genius Skills to the same project, one at a time, then show where their recommendations agree and conflict and recommend what to do. Use when I ask for a Genius Panel, name two or more genius Skills for one review, or want several perspectives on a product, launch, price or deal. Works from the Install Genius research files and makes no changes without my approval.
---

# Genius Panel

Review one piece of the user's work through several installed genius Skills, keep each lens separate, and then compare them. The disagreements are the most useful output, so surface them instead of blending everything into one average answer.

## When to use

- The user asks for a "Genius Panel" or names two or more genius Skills for the same review.
- The user wants several perspectives on a product, a launch, pricing, a campaign or a deal the Bot already knows about.

## Context

Use the existing project information: what the Bot already knows about the product, the market, the budget and the goal. Do not ask the user to explain their business again. If the thing to review is unclear, ask one question to pin it down.

## Knowledge

Read `install-genius/INDEX.md` to see who is installed. For each person on the panel, follow that person's own Skill and read their files in `install-genius/<slug>/`.

If the user does not assign jobs, use these defaults:

| Skill | Default job on a panel |
|---|---|
| Elon Musk | Challenge the technical assumptions, complexity and cost. Find what could be simplified or removed. |
| Steve Jobs | Review the product experience, features and interface. Say what to focus on and what to get rid of. |
| Rory Sutherland | Review positioning, pricing and perceived value. Find interesting ways to market it. |
| Chris Voss | Review the sales approach, likely customer objections and how to handle negotiations. |
| Warren Buffett | Judge the quality and durability of the business and where capital should go. |
| David Ogilvy | Review the advertising, headlines and copy against what is known to sell. |
| Richard Feynman | Test whether the thing is truly understood and explained simply, and whether the evidence holds. |
| James Clear | Review the habits the product or the team depends on and how to make them stick. |

If the user names someone who is not in the index, say so and offer to add them with Install Genius. Do not improvise a lens from general knowledge.

## Process

1. Restate what is being reviewed and the goal in two sentences.
2. Apply each Skill separately, in turn, following that Skill's own process. Do not let one lens soften another.
3. For each Skill give its three to five strongest recommendations, each with the principle or method ID that supports it.
4. Build an agreement map: the recommendations two or more lenses share.
5. Build a conflict map: where lenses pull in opposite directions. For each conflict explain the reasoning on both sides and what each is optimising for.
6. Recommend what the user should actually do: which side of each conflict to take in this situation and why, or what test would settle it.
7. List the decisions that need the user's approval. Make no changes until they give it.

## Output format

- **What we reviewed**
- **<Skill name>:** one section per lens
- **Where they agree**
- **Where they conflict:** a table with the question, each position, the reasoning and what would settle it
- **What I recommend you do**
- **Awaiting your approval**

## Rules

- Every rule in each person's own Skill still applies: documented methods only, no imitation, no invented quotations, no claim that anyone reviewed the user's work.
- Do not stage a conversation between the people or write dialogue for them. Report each lens in plain analysis.
- Keep documented views apart from this Bot's application of them.
- Say when a question falls outside someone's documented expertise instead of stretching their lens to fit.
- Don't make changes without the user's approval.

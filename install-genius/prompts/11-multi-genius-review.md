# 11 — Bring multiple people into the same conversation

**When to use:** on a project a Bot already knows well (the product, the market, your budget, your goal), when you want several lenses on it at once.
**What it does:** applies each Skill separately to the same project, then shows where the recommendations agree and where they conflict. The disagreements are the point: one lens may say cut the cost of a feature while another says spend more on the experience because of its effect on perceived value.

## Prompt (the article's SaaS launch example)

```text
Review the SaaS product we're working on using these Skills.

Elon Musk

Challenge the technical assumptions, complexity and cost of building the product. Identify anything we're doing that could be simplified or removed.

Steve Jobs

Review the product experience, features and interface. Recommend what we should focus on and what we could get rid of.

Rory Sutherland

Review the positioning, pricing and perceived value. Find interesting ways we could market the product.

Chris Voss

Review our sales approach, potential customer objections and how we could handle negotiations.

Apply each Skill separately using the existing project information.

Show me where the recommendations agree and where they conflict.

Explain the reasoning behind the different approaches and recommend what we should actually do with the findings.

Don't make changes without my approval.
```

## Notes from the article

- Let the Bot work through both sides of a disagreement.
- Then take the recommendations you like and give your existing Bots the actual work.

## Shortcut

`../skills/genius-panel/SKILL.md` packages this prompt as a Skill, so you can say "Run a Genius Panel on the pricing page with Rory Sutherland, Steve Jobs and Chris Voss".

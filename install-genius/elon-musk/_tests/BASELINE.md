# Elon Musk — baseline answers without the Skill

Run date: 2026-12-01

## N1

Musk applies a fixed sequence to this kind of problem, usually called his five-step algorithm: question every requirement, delete, simplify, speed up, and automate last. He warns that people run it backwards, and that the most common error of a smart engineer is to optimise something that should not exist. Your roadmap runs it backwards: a rewrite, a new feature and an automation tool, with nothing deleted. Here is the order he would likely push. The timings are rough.

**1. Question the requirements (week 1)**

He insists every requirement has a named owner, not a department.

- The manual sign-off came from someone who has left, after an outage two years ago. Nobody can defend it now. Find out what that outage was and whether an automated check would catch it.
- Health-privacy law and the annual audit are real constraints. Read what they actually require (encryption, access control, audit logs, signed agreements with vendors) and separate that from what the team assumes. Neither requires Kubernetes or 14 services.
- For each of the 11 customer flags and each of the 22 features outside the core nine, name who asked for it and what they pay.

**2. Delete (months 1–3)**

His rule: if you don't end up putting back about 10% of what you removed, you didn't remove enough.

- Cancel the reporting rewrite and retire the report builder. It serves about 25 clinics. Give them a data export or three fixed reports.
- Postpone the AI assistant. It would be feature 32 on a product where nine features carry the usage.
- Don't buy the test tool. That automates a process you haven't cut down yet.
- Remove low-use features in batches, starting with those that depend on paid third-party services. Check each line of the $3,100 against usage. Video calling is the first one to check.
- Fold the 11 flags into the tiers, and consider going from three tiers to two.

**3. Simplify the architecture (months 2–5)**

Fourteen services for four engineers is more than three each. At 420 clinics, one application and one database will carry the load.

- Merge services step by step into one deployable.
- Replace the search cluster with the database's built-in full-text search, and the queue with a database-backed job table.
- Keep the cache only if measurement shows you need it.
- Then move off Kubernetes to a few compliant managed instances.

Infrastructure is 26% of revenue now. A workload this size should cost $1,500–$3,000 a month. That is my estimate and needs checking against your real load.

This is probably where the incidents come from too. Sort the last 20 by cause before you start, and merge the worst offenders first.

**4. Speed up the cycle (alongside step 3)**

With fewer features and services, the test suite shrinks. Aim for under 10 minutes, then ship small changes daily in place of large batches every three weeks. Small releases are what make the sign-off unnecessary.

**5. Automate last**

Once the process is small, automate the release checks and the collection of audit evidence.

**Cautions**

- Check revenue as well as usage before deleting a feature. Something used by 6% of accounts may matter to the two audited customers.
- Musk's own record shows the risk. When he switched off microservices at Twitter in 2022, there were reports that text-message login codes stopped arriving for some users. Remove one thing at a time and keep a way back.
- He would also ask what this frees you to do. At 2% monthly growth and $37,000 of monthly revenue for seven people, the recovered time should go to growth, not to more features.

## N2

Musk would start from two ideas. One is the "idiot index": what a part costs compared with the raw material in it. The other is his five-step sequence: question the requirement, delete, simplify, speed up, automate last. Applied to your quote:

**What not to do first**

- **The $180,000 fixture.** At $6 a unit it pays back after 30,000 units, six times your first order. It also locks in a 96-part design you are about to change. Musk said publicly in 2018 that excessive automation at Tesla was his mistake. Automate after the design is simple.
- **Raising the price.** It changes nothing for the 2,300 backers at $199, and demand at $249 is still untested.

**Where to cut, in order**

You need $61 out. The savings below are my rough estimates and need real quotes.

1. **Delete Bluetooth and the app (about $8–10, plus app upkeep).** Eleven percent of 60 testers is about seven people. One board with a button replaces three. It also removes radio certification work and may allow a smaller battery (another $3–4). Check first what the campaign page promised.
2. **Replace the machined housing (about $12–15).** This is the worst idiot-index item: a few dollars of aluminium turned into $24 by machining time. Move to a moulded, extruded or stamped part. Tooling isn't finished, so stop work today on any tool for a part that will change.
3. **Cut the part count (about $8–10 of assembly and test).** Aim for roughly half the 96 parts and a handful of screws, using snap fits and merged parts. Assembly cost follows part count.
4. **Open up the pump (about $6–10).** It is your largest bought-in item. Ask what is inside it, get three competing quotes, and check whether a standard catalogue pump meets the real flow requirement.
5. **Packaging, carafe and filter (about $8–10 together).** $9 of packaging on a $199 product is high. Ask whether a standard carafe or filter mesh exists.
6. **Renegotiate last (about $8–10).** The manufacturer's $17 and the $15 of freight and duties shrink with a cheaper, smaller product. Get a second manufacturer's quote on the simplified design.

That adds up to roughly $53–69, which reaches $110 on paper only if most of it holds. Musk would have the founder at the factory going through the quote line by line, not negotiating by email.

**Two numbers to face now**

- Backers paid about $458,000 before platform fees. A 5,000-unit order costs $855,000 at $171, and still $550,000 at $110. Ask for a smaller first run.
- At $110 landed and $249 retail, you can't afford a retailer's margin. Plan to sell direct, as Tesla does.

**What to tell backers**

Here I'd copy Musk's candour and not his scheduling. He is open about problems (he called the Model 3 ramp "production hell"), but his dates have often slipped, and he has admitted to being optimistic on timing.

- Tell them this week that the original date will be missed, before silence tells them.
- Say why: the first design cost too much to make, and you are simplifying it so the company survives to deliver.
- State what changes, especially Bluetooth, and offer a refund to anyone who backed for that.
- Don't announce a firm date yet. You are redesigning and the tooling isn't done. Give milestones (design frozen, tools complete, first units off tools, production start), a date range, and an update every two weeks.
- Announce a firm date only after units from the production tools pass testing.

# Principles — Elon Musk

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Elon Musk

These are the ideas that recur across Musk's documented work on engineering, manufacturing, cost and organisation. Each is supported by at least two independent sources. Direct quotations are under 25 words and come only from sources we read; the source ID follows each one. Everything else is paraphrase.

Figures marked "self-reported" come from Musk or his companies and were not independently checked.

## Summary

| ID | Principle | One-line meaning | Evidence |
|---|---|---|---|
| P1 | Reason from first principles, not by analogy | Build the answer up from what is physically or factually true instead of copying what exists | Strong |
| P2 | Find the cost floor | Price the raw ingredients; the gap between that floor and today's price is the opportunity | Strong |
| P3 | Question every requirement and attach a name to it | Every requirement is partly wrong; trace it to a person and a reason before designing to it | Strong |
| P4 | Delete before you optimise | The cheapest, most reliable part or step is the one that is no longer there | Strong |
| P5 | Keep the order: make it work, simplify, then speed up, automate last | Speeding up or automating something that should not exist wastes the effort | Strong |
| P6 | Production is the hard problem | Design the factory and the build process together with the product | Strong |
| P7 | Compress the schedule and iterate on real hardware | Short cycles and real tests teach faster than long analysis | Strong (behaviour); contested (results) |
| P8 | Own the critical path | Make the components that decide cost, speed or capability in-house | Strong |
| P9 | Work the limiting factor in person | Find the one constraint on progress, go there, and do the work until you understand it | Strong |
| P10 | Talent density and direct communication over headcount and hierarchy | A few people who can solve the problem beat many who cannot; information takes the shortest path | Moderate |
| P11 | Assume the design is wrong and seek negative feedback | Treat plans as hypotheses, ask what is wrong with them, admit errors | Moderate |
| P12 | Think in the limit | Judge an idea at extreme scale or reuse, where the dominant costs become obvious | Moderate |

## P1 — Reason from first principles, not by analogy

**Evidence:** Strong · **Sources:** S6, S3, S12, S13, S2, S1, S10, S47, S48

**What it is:** Break a problem down to facts that are known to be true, such as physical laws, material quantities and measured prices, and build the conclusion upward from them. Musk's own summary is to "boil things down to their fundamental truths and reason up from there" (S6). The opposite is reasoning by analogy: doing something because it resembles what others do.

**Why they use it:** He says analogy limits you to small variations on what exists, while physics has a record of finding things that are true but counter-intuitive (S6). He calls precedent (it has always been done that way) and lack of precedent (nobody has done it) poor reasons for or against anything (S3, paraphrased).

**When they apply it:** When trying something new, or when an accepted claim, for example that batteries will always be expensive, blocks an important goal (S12). He says explicitly that most of life must run on analogy because first-principles reasoning takes too much mental effort to use for everything (S6).

**What information they consider:** What a thing is physically made of, what those constituents cost, what the laws of physics allow, and what has actually been measured (S12, S48). Opinions and precedent are treated as inputs to check, not as facts.

**Which assumptions they challenge:** That past price predicts future price. That absence of precedent means impossibility. That credentials settle a technical question: a Neuralink surgeon describes him as seeing through arguments from authority and proposing to test who is right (S1).

**How they evaluate different options:** Build the chain of reasoning, see whether the conclusion works, then test it in the real world. The interview-based essay in S3 describes his conclusions as hypotheses that are adjusted as data arrives; that framing is the essayist's.

**Examples of it being used:** C1 (battery cost), D1 (building rockets), D8 (steel instead of carbon fibre), C8 (tunnel cost). D9 shows the same reasoning used in a contested way.

**When it might not be appropriate:** Routine decisions, where analogy is cheaper and good enough (his own caveat, S6). Problems where the binding constraint is human, legal or commercial and not physical: a physics argument that cameras should suffice did not settle the safety question in D9, and a sound cost argument did not make Hyperloop buildable in C8. Situations where you cannot test the conclusion cheaply.

**Documented:** He described this approach in near-identical terms in 2012 (S47 via S12), 2013 (S6), 2015 (S3) and 2023 (S2), and biographer Walter Isaacson and colleagues describe him applying it (S10, S1).

**Interpretation:** The method is only as good as the "fundamental truths" chosen. In several documented failures the premise was true and still not the deciding factor. We infer that first principles is best used to reopen a question others consider closed, and that it does not replace testing.

## P2 — Find the cost floor

**Evidence:** Strong · **Sources:** S12, S48, S14, S10, S54, S49, S7

**What it is:** Work out what a product would cost if you paid only for its raw constituents and the unavoidable processing. Treat that as the floor and the ratio of today's price to the floor as a measure of how much waste, complexity or margin sits in between. Isaacson reports that Musk calls this ratio the "idiot index" (S54, search level).

**Why they use it:** It turns an accepted price into a number that can be attacked. If materials are a small share of the price, the rest is design and process, which can be changed (S48, S12).

**When they apply it:** Before entering an industry, when a supplier quotes a price, and when choosing between materials or designs (S10, S49).

**What information they consider:** The bill of materials by mass, commodity prices, scrap rates, and the physical quantity that drives cost (for a tunnel, cross-sectional area) (S12, S49, S7).

**Which assumptions they challenge:** That an industry's historical price reflects a physical limit. That a quoted price reflects the real cost of making the thing.

**How they evaluate different options:** Compare options on effective cost per unit of function after waste, not on headline price: carbon fibre at about $135 per kg with about 35% scrap against steel at about $3 per kg (his figures, S49). Prefer the option whose floor is lowest once manufacturing difficulty is counted.

**Examples of it being used:** C1, D1, D8, C3, C8.

**When it might not be appropriate:** A high ratio is not proof of waste. It can reflect labour, testing, certification, safety margin and low volume that are needed; one reviewer makes exactly this criticism of the index (S54). The floor says what is possible in principle, not how long or how much capital it takes to get there.

**Documented:** The battery example (about $600 per kWh historically against about $80 per kWh of materials) and the rocket example (materials about 2% of the typical price) are his own statements (S12, S48). Both sets of figures are self-reported and illustrative. Isaacson describes him doing the rocket calculation on the flight home from Russia (S10).

**Interpretation:** We treat the "idiot index" label as documented at second hand only; the underlying habit is well evidenced in his own words. Applying the ratio to software or services (compute, licences, support minutes as the "materials") is our extension, not his.

## P3 — Question every requirement and attach a name to it

**Evidence:** Strong · **Sources:** S1, S11, S46, S10, S55

**What it is:** Before designing anything, challenge the requirements themselves and reduce their number. In his words, requirements are always wrong to some degree, whoever wrote them (S1, paraphrased). In the version printed in his biography, every requirement must come with the name of the person who set it, never a department (S11).

**Why they use it:** Otherwise "you could get the perfect answer to the wrong question" (S1). A named person can explain and defend a requirement; a department cannot be questioned.

**When they apply it:** First, before any deletion, optimisation or automation (S1, S46).

**What information they consider:** Who asked for the requirement, what it protects against, and what evidence shows it is needed. In the factory example in S55, two teams each believed the other needed the same part.

**Which assumptions they challenge:** That a requirement from a capable person or an expert group is correct. "Requirements from smart people are the most dangerous" because they are questioned least (S11). He includes his own requirements (S11).

**How they evaluate different options:** A requirement survives if a named owner can state the reason and a test or calculation supports it. Otherwise it is rewritten or removed.

**Examples of it being used:** C5 (the fibreglass mats), C3, D8. D9 and D10 show requirements being overridden against engineers' objections, with disputed results.

**When it might not be appropriate:** Requirements set by law, regulators or contracts can be questioned but not unilaterally dropped. Where the cost of being wrong is injury or irreversible loss, "question it" must mean "test it", not "remove it and see".

**Documented:** His own statement of the step in 2024 (S1) and the biography passage (S11) agree. The 2021 interview is the first public statement (S46, search level).

**Interpretation:** We infer that the naming rule is the operative part: it converts a vague obligation into a conversation with someone who can be wrong. The documented record gives little detail on how he handles requirements whose owner is a regulator.

## P4 — Delete before you optimise

**Evidence:** Strong · **Sources:** S1, S11, S15, S46, S19, S20, S10

**What it is:** Try to remove the part, feature or process step entirely before improving it. His short form: "the best part is no part. The best process is no process." (S15). He adds a calibration rule: if you are not forced to put back at least 10% of what you removed, you did not remove enough (S1, S11).

**Why they use it:** A missing part weighs nothing, costs nothing and cannot fail (S15, paraphrased). He says people over-keep because they remember the pain of the one time a removed item was needed, so the bias has to be deliberately overcorrected (S1).

**When they apply it:** Second, after questioning requirements and before any optimisation (S1). In design reviews he asks what was "undesigned" (S15).

**What information they consider:** Part counts, interfaces, fasteners, process steps, and whether anyone can show what breaks when an item is removed (S10, S20).

**Which assumptions they challenge:** That never having to restore anything is a sign of good judgement. He treats it as a sign of timidity (S1).

**How they evaluate different options:** Remove, test, and restore what proves necessary. A design that needs fewer parts for the same function wins.

**Examples of it being used:** C3 (Raptor), C4 (single-piece castings), C5 (Model 3 line). D9, D10 and D11 show deletion with contested or poor outcomes.

**When it might not be appropriate:** Where restoring is slow, expensive or impossible, or where a failure harms people before you can restore. The "add back 10%" rule assumes a fast, cheap way to notice a mistake and reverse it. Redundancy that only matters in rare conditions will pass a quick test and still be needed (see D9).

**Documented:** Stated by him in 2019 (S15), 2021 (S46) and 2024 (S1), and printed in the biography (S11). Engine and casting histories show part counts falling (S19, S20).

**Interpretation:** The add-back figure is inconsistent across sources: 10% in his own words (S1, S11), 20% in Isaacson's spoken retelling (S10). We read it as a rule of thumb meaning "expect and accept some reversals", not a measured rate.

## P5 — Keep the order: make it work, simplify, then speed up, automate last

**Evidence:** Strong · **Sources:** S1, S11, S50, S18, S2, S46, S51

**What it is:** The sequence matters as much as the steps. Question requirements, delete, simplify or optimise, accelerate, and automate only at the end (S1). More generally, "you first try to make it work, and then you make it efficient" (S2).

**Why they use it:** He reports having repeatedly done the steps backwards: automating, then speeding up, then simplifying, then deleting, and wasting the earlier work each time (S1). "Speeding up something that shouldn't exist is absurd" (S1).

**When they apply it:** On any production process or system that is not yet stable. The rule was formed during Tesla's Model 3 crisis (S51, S11).

**What information they consider:** Whether the process has been proven by hand, whether its requirements have been challenged, and whether its faults are understood (S11).

**Which assumptions they challenge:** That automation is the route to speed and low cost from day one. He named that belief as his own error at Tesla's Nevada and Fremont plants (S11, S50).

**How they evaluate different options:** An optimisation or automation proposal is premature if the step it improves has not survived the earlier stages.

**Examples of it being used:** C5 and D7 (the failure that produced the rule), C7.

**When it might not be appropriate:** When automation is the product itself, or when a manual version is physically impossible or unsafe. In stable, well-understood processes the early steps may already be done and automation can come sooner.

**Documented:** His own statements (S1, S11) and his 2018 public admission that excessive automation at Tesla was a mistake (S50, search level). Tesla's own history records that robotics slowed Model 3 production (S18).

**Interpretation:** We infer the principle generalises to software as "do not build tooling, pipelines or abstractions around a workflow you have not yet simplified by hand". That extension is ours.

## P6 — Production is the hard problem

**Evidence:** Strong · **Sources:** S15, S10, S1, S2, S17, S20

**What it is:** Making one working prototype is the easy part; making it in volume at acceptable cost is far harder and deserves the best engineering attention. "The machine that makes the machine is vastly harder than the machine itself." (S15)

**Why they use it:** Cost, quality and delivery are decided in the factory. Isaacson argues that Musk's distinguishing trait is that he visualises how a design will be manufactured, not only the design (S10).

**When they apply it:** From the start of design. Isaacson reports that designers' desks are placed beside the assembly line so they see what they drew become a physical object (S10). Optimus is described as designed to be built the way a car is built (S2).

**What information they consider:** Build time, number of parts and joints, tooling cost, and how a change in the design changes the production line (S20, S10).

**Which assumptions they challenge:** That design and manufacturing are separate jobs, and that manufacturing can be handed to suppliers without losing the ability to innovate (S10).

**How they evaluate different options:** A design that takes a long time to build is treated as the wrong design (S15, paraphrased). Options are compared on parts, steps and cycle time, not only performance.

**Examples of it being used:** C4, C3, C5, C6.

**When it might not be appropriate:** Before there is evidence anyone wants the product, heavy investment in production design is wasted. For low-volume or one-off work, manufacturability matters less than function.

**Documented:** His 2020 statement that scaling production is many times harder than building prototypes (S15), Isaacson's observations (S10), and the Model 3 ramp, where production targets were missed by wide margins (S17).

**Interpretation:** For software and services we read "production" as everything needed to deliver the product repeatedly: deployment, support, onboarding, operations. That mapping is ours.

## P7 — Compress the schedule and iterate on real hardware

**Evidence:** Strong for the behaviour; contested for results · **Sources:** S15, S8, S9, S16, S42, S41, S2, S10, S22

**What it is:** Set very short schedules, build, test in real conditions, accept visible failures, fix, and repeat. His stated rule: "If a schedule is long, it's wrong. If it's tight, it's right." (S15)

**Why they use it:** He says work expands to fill whatever time is set, so internal timelines should be the most aggressive possible (S8, paraphrased). SpaceX's president says all the time and money in the world does not yield the best solution (S9, paraphrased).

**When they apply it:** In development programmes where a failed test is affordable: uncrewed rockets, prototypes, new factories (S16, S42, S41).

**What information they consider:** Whether a change made the work go faster, and what the last failure revealed (S15). After the third Falcon 1 failure the only change was the timing between engine shutdown and stage separation (S16).

**Which assumptions they challenge:** That more analysis before the first test is safer than an early real test. That a schedule set by experienced people is the shortest possible.

**How they evaluate different options:** Prefer the path with the shortest loop between a change and real evidence about it.

**Examples of it being used:** D2 (Falcon 1), C7 (cluster built in 122 days), C2. D12 and D11 show what happens when internal optimism becomes public promise.

**When it might not be appropriate:** Where a failed test injures people, breaks the law or destroys customer trust. Where each iteration is very expensive and learning is slow. Public commitments: he admits "I'm optimistic on time" (S2), his biographer calls him "way too optimistic" on self-driving deadlines (S10), and a dated list shows a decade of missed predictions (S22).

**Documented:** His own schedule rule (S15) and explanation (S8); Shotwell's statement that "Elon is very aggressive on his timelines" (S9); launch records (S16, S42).

**Interpretation:** We separate two things he does not always separate: an aggressive internal target, which drives speed, and an external promise, which creates liability when missed. The evidence supports copying the first and not the second.

## P8 — Own the critical path

**Evidence:** Strong · **Sources:** S29, S10, S38, S2, S5, S28

**What it is:** Design and make in-house the components that determine cost, pace of change or capability, and buy only what is truly commodity.

**Why they use it:** Suppliers' prices and lead times set a ceiling on how cheap and how fast you can be. Isaacson describes early Tesla's outsourced chain (cells from Japan, packs assembled in Thailand, chassis in England) as a nightmare without end-to-end control, and the later move in-house as what lets Tesla innovate (S10).

**When they apply it:** At founding, when the industry's supply base is the source of high cost (S29); when no suitable part exists, as with motors for the Optimus robot (S2); and when supply simply is not there, as with battery cells for a mass-market car (S5).

**What information they consider:** The gap between a supplier's price and the cost floor (P2), lead times, whether a supplier can change a design quickly, and whether world capacity is enough (S5).

**Which assumptions they challenge:** That specialist suppliers are always cheaper and better than doing it yourself.

**How they evaluate different options:** Make what is on the critical path and differentiating; buy raw materials and commodity items. Tesla still uses about 300 suppliers and buys its conventional solar panels from a contract manufacturer (S38, S28).

**Examples of it being used:** C6, D1, D4, C3.

**When it might not be appropriate:** When you lack the capital or the people to do it well, when volumes are small, or when the component is not what limits you. Vertical integration concentrates risk: if the in-house effort slips, nothing else can substitute.

**Documented:** SpaceX builds engines, stages, avionics and flight software largely in-house (S29). Tesla makes many of its own parts, including seats (S38). He said every Optimus motor had to be developed internally because none on the market was suitable (S2).

**Interpretation:** We infer the test is "does this component limit my cost or my speed of iteration?", not "can I make everything?". He has not stated the rule in those words.

## P9 — Work the limiting factor in person

**Evidence:** Strong · **Sources:** S1, S2, S8, S10, S11

**What it is:** At any time one thing limits progress. Identify it, go to where it is, and personally learn the work well enough to judge what is unnecessary. Then move to the next constraint.

**Why they use it:** He says he tries to do what front-line people do so that he and they can tell when something is inefficient: "whatever the people at the front lines are doing, I try to do it at least a few times myself" (S1). A biography corollary says managers who lack hands-on experience are like cavalry leaders who cannot ride (S11, paraphrased).

**When they apply it:** During crises and ramps. Examples include connecting cables at the Memphis computing cluster (S1), walking the Model 3 line and asking why a joint needed six bolts (S10), and spending months in skip-level meetings on the Raptor engine (S10).

**What information they consider:** Direct observation of the step, and answers from the people one level below his direct reports (S10, S11).

**Which assumptions they challenge:** That reports from managers are an adequate picture. That the constraint named last quarter is still the constraint: he describes the limit on AI moving from chips to transformers to power (S2).

**How they evaluate different options:** Effort goes to the current limiting factor; work elsewhere is lower priority until the constraint moves.

**Examples of it being used:** C7, C5, C3, D4.

**When it might not be appropriate:** A leader's presence can also distort priorities and bypass people with better information. It does not scale across many simultaneous problems, and it depends on the leader having real technical depth. His overruling of engineers in D9 is the documented downside.

**Documented:** His own descriptions (S1, S2, S8) and Isaacson's observations (S10). The skip-level practice is listed among the corollaries in S11.

**Interpretation:** The repeatable part for most teams is the sequence "name the constraint, observe it directly, ask the people doing the work". The personal intensity that accompanies it in his case is not required by the method.

## P10 — Talent density and direct communication over headcount and hierarchy

**Evidence:** Moderate · **Sources:** S15, S10, S11, S52, S45, S26, S39

**What it is:** Hard technical problems are solved by a small number of very capable people, not by adding staff, and information should move directly between the people who need it.

**Why they use it:** In 2007 he argued that numbers never compensate for talent and that large teams slow progress and raise cost: "one person who can solve the problem is worth an infinite number of people who can't" (S15).

**When they apply it:** In hiring and team sizing from SpaceX's start (S15), and in judging inherited organisations: at Twitter he compared the engineering headcount with the much smaller Tesla self-driving software team and concluded most of it was unnecessary (S10).

**What information they consider:** Evidence that a person can solve problems, attitude (S11 lists "hire for attitude"), and comparisons of team size to output (S10).

**Which assumptions they challenge:** That complex work needs large teams, many meetings and layered approval. His 2018 email to Tesla staff discouraged large and frequent meetings and jargon (S52, search level).

**How they evaluate different options:** Smaller team and shorter communication path preferred, unless a named reason requires more.

**Examples of it being used:** D10 (contested), C7, D1.

**When it might not be appropriate:** Work whose value depends on coverage and redundancy, such as moderation, compliance, customer support and safety. Cutting to a small core removes knowledge that is not written down; Twitter asked some laid-off staff to return within two days (S26). The approach has been tied to burnout and high turnover (S26, S39).

**Documented:** His 2007 statements (S15), the biography corollaries (S11), Isaacson's account of the Twitter assessment (S10), and an outside engineer's view that a far smaller team could run Twitter (S45).

**Interpretation:** Evidence is Moderate because the clearest large-scale test, Twitter, has a disputed outcome and because detailed first-hand accounts from his engineers were not accessible. The 2018 email is known only through news summaries.

## P11 — Assume the design is wrong and seek negative feedback

**Evidence:** Moderate · **Sources:** S6, S13, S15, S3, S11, S50, S16, S22, S26, S33

**What it is:** Treat every design and plan as flawed to some degree, look actively for the flaws, and say so when you were wrong.

**Why they use it:** "All designs are wrong, it's just a matter of how wrong." (S15) He advises people to "really pay attention to negative feedback, and solicit it, particularly from friends" and notes that few do (S6).

**When they apply it:** In design reviews and after failures. A biography corollary reads: "It's OK to be wrong. Just don't be confident and wrong." (S11)

**What information they consider:** Criticism, test failures and production data. The essay in S3 describes his strategy as a loop of acting, collecting results and adjusting.

**Which assumptions they challenge:** That a design that works is finished, and that praise is useful information.

**How they evaluate different options:** By what the evidence shows after testing, including evidence against his own earlier decision.

**Examples of it being used:** D7 (he called excessive automation his own mistake, S50), D2 (he blamed himself for the failures: "I messed up the first three launches", S16), D6, D8.

**When it might not be appropriate:** The principle has no real limits, but his own application of it does. See "Documented" and LIMITATIONS.md.

**Documented:** The statements above are his. The record also shows him overruling engineers who objected to removing radar (S33), dismissing staff who criticised him (S26), and making public predictions with stated certainty that then failed (S22).

**Interpretation:** We rate this Moderate because practice is inconsistent. He appears to accept correction from physical tests and production numbers much more readily than from people. A user applying this principle should take the stated version, not the observed one.

## P12 — Think in the limit

**Evidence:** Moderate · **Sources:** S2, S6, S8, S7, S30

**What it is:** Evaluate an idea by pushing a key variable to its extreme: very high volume, full reuse, very large or very small size. At the extreme, the dominant cost or constraint becomes obvious. He describes this as part of the tools of physics: reason from first principles and "think about things in the limit" (S2).

**Why they use it:** It shows whether a goal is physically worth pursuing before effort is spent on the path. If propellant is about 0.3% of a rocket's cost, then in the limit of full reuse the cost of flight could fall by roughly a factor of 100 (his figures, S6).

**When they apply it:** When deciding what to build and what to optimise for: reusability (S6), tunnel diameter (S7), compute per watt (S2).

**What information they consider:** How each cost component scales with the variable, and which components vanish or remain at the extreme.

**Which assumptions they challenge:** That today's operating point is representative. That a big thing must cost more than a small thing: he expected a fully reusable Starship flight to cost less than the small expendable Falcon 1 (self-reported expectation, S8).

**How they evaluate different options:** Choose the architecture that is best at the limit, then work out what currently prevents reaching it.

**Examples of it being used:** D5, C2, C8, D4.

**When it might not be appropriate:** The limit may be decades away or never reached, and the business must survive the journey. Falcon 9 never achieved full reuse, and list prices did not fall the way the limit argument suggested (C2). Markets may not grow to the volume the argument assumes (D11).

**Documented:** The phrase in his own words in 2023 (S2), and the same form of argument in 2013 (S6), 2017 (S7) and 2022 (S8).

**Interpretation:** Evidence is Moderate because we read the explicit name only once; the pattern of argument is frequent. We infer it works as a filter for choosing goals, paired with P9 for the path.

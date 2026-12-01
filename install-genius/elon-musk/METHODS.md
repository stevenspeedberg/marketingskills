# Methods — Elon Musk

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Elon Musk

These are working methods that can be run on a problem the user brings. Each says whether Musk named it or whether we reconstructed it from repeated behaviour. Steps and questions are in our wording, not his, unless a short quotation with a source ID is shown. "Application:" marks places where we extend a hardware method to software or services; those extensions are ours.

## Summary

| ID | Method | Use it when |
|---|---|---|
| M1 | The five-step process (question, delete, simplify, accelerate, automate) | A product, feature set or process has grown complicated, slow or expensive |
| M2 | First-principles cost teardown (the "idiot index") | Someone says "that is just what it costs", or a quote or unit cost looks too high |
| M3 | Think in the limit | Choosing what to build or which architecture to commit to before optimising |
| M4 | Limiting-factor walk | Output is stuck and reports do not explain why |
| M5 | Make-or-buy test for the critical path | A supplier, vendor or platform sets your cost or your pace |
| M6 | Tight-schedule iteration loop | Development is slow and tests of the real thing are affordable |
| M7 | Design for manufacture: consolidate parts | Unit cost and build time are dominated by assembly, interfaces and hand-offs |
| M8 | Negative-feedback review ("how wrong is it?") | Before committing to a design or plan, and after any miss |
| M9 | Staged market entry (the master-plan ladder) | The product cannot be cheap until volume and experience exist |

## M1 — The five-step process

**Type:** Named by them (he calls it an "algorithm" and a "mantra")
**Evidence:** Strong · **Sources:** S1, S11, S46, S51, S55, S15, S10 · **Built on:** P3, P4, P5

**What it is:** A fixed sequence for improving any design or process: make the requirements less dumb, delete parts and steps, simplify or optimise, accelerate, automate. The order is the method.

**Why they use it:** He says he made each mistake many times, optimising and automating things that should not have existed, and adopted the sequence to stop repeating it (S1). "The most common mistake of smart engineers is to optimize a thing that should not exist." (S1)

**When they apply it:** On production lines, engine designs, computing clusters and inherited organisations (S1, S10, S11). It was formed during the Model 3 production crisis of 2017–2018 (S51).

**What information they consider:** For each requirement, the named person who set it and the reason. For each part or step, what happens if it is absent. For the surviving process, cycle time.

**Which assumptions they challenge:** That requirements from capable people are right. That needing to restore nothing proves good judgement. That automation should come early.

**How they evaluate different options:** Anything that cannot be tied to a named owner and a tested reason is removed. Expect to restore about one item in ten; restoring none means too little was removed (S1).

**Steps:**

1. **List the requirements and name their owners.** Write down every requirement the thing is built to meet. Beside each, write the name of the person (not the team) who asked for it, why, and what evidence supports it. Mark any with no owner or no reason.
2. **Make the requirements less dumb.** Talk to each owner. Remove, merge or relax requirements that fail the conversation. Do this for your own requirements too.
3. **Delete.** For every part, feature or step, try removing it entirely. Do not improve it first. For each removal, write what you would expect to break and how you would notice.
4. **Set the add-back rule.** Decide in advance that some removals will be reversed. If nothing has to come back, remove more.
5. **Simplify or optimise** only what survived steps 1 to 4.
6. **Accelerate** the cycle time of what remains.
7. **Automate** last, once the process is stable and its faults are understood.
8. **Repeat** from step 1. He says repeating it to an annoying degree is part of making it work (S11, paraphrased).

**Questions to ask:**

- Who, by name, needs this, and what did they say when asked why?
- What would actually happen if this were gone tomorrow? Who would notice, and when?
- Are we polishing something that should not exist?
- What did we restore last time? If nothing, were we too cautious?
- Is this process stable enough by hand that automating it will not lock in its faults?

**Worked example:** The fibreglass mats in C5. A station on the Model 3 battery line that fitted fibreglass mats was a bottleneck. On asking who required the mats, he found two teams each attributing the requirement to the other. A sound test with and without the mats showed no difference, so the mats and the robot station were removed (S55, search level; details vary between accounts). The Raptor engine in C3 shows steps 3 and 5 over several versions.

**When it might not be appropriate:** Where a removal cannot be reversed quickly or where its failure harms people before it is detected. Requirements owned by a regulator or a contract need a different route: negotiation, not deletion. D9 and D10 are documented cases where deletion against engineers' objections produced disputed results.

## M2 — First-principles cost teardown (the "idiot index")

**Type:** Named by them (the index, as reported by his biographer); steps reconstructed by us
**Evidence:** Strong for the reasoning; the name is documented at search level only · **Sources:** S12, S48, S14, S10, S54, S49, S7 · **Built on:** P1, P2

**What it is:** Calculate what a product would cost if you paid only for its constituents at market prices, compare that with the current price, and explain the difference line by line.

**Why they use it:** It replaces an appeal to historical price with a ratio. A large ratio means most of the price is design and process, which can be changed (S48, S54).

**When they apply it:** Before entering an industry (rockets, batteries), when comparing materials, and when a quoted price seems high (S10, S12, S49).

**What information they consider:** The constituents by quantity, their commodity prices, scrap and yield, and the physical variable that drives cost.

**Which assumptions they challenge:** That historical prices indicate a limit. That the supplier's price is the cost.

**How they evaluate different options:** By effective cost per unit of function after waste. In D8 the comparison was about $200 per kg effective for carbon fibre against about $3 per kg for steel (his figures, S49).

**Steps:**

1. State the function you are buying and its current cost per unit (per kWh, per kg to orbit, per customer, per order).
2. List what it is physically made of or what it consumes: materials, energy, purchased components, machine time, labour minutes.
3. Price each item at open-market rates and add them up. This is the floor.
4. Divide current cost by the floor. Record the ratio.
5. Explain the gap item by item: process steps, yield losses, supplier margins, low volume, over-specification, complexity.
6. Rank the gap items by size and by how changeable they are.
7. Attack the largest changeable items with M1 (delete), M7 (consolidate) or M5 (make instead of buy).
8. Build a small real version to check the estimate before committing.

**Questions to ask:**

- What is this made of, and what do those things cost on the open market?
- What share of our cost is constituents, and what share is everything else?
- Which part of the gap is physics, and which is habit?
- Which costs in the gap are doing real work (testing, safety, compliance) and must stay?

**Worked example:** C1. Told that battery packs had historically cost about $600 per kWh, he listed the constituents (cobalt, nickel, aluminium, carbon, polymers, a steel can), priced them on the metals market at about $80 per kWh, and concluded that cheaper cells were a matter of finding better ways to combine the materials (S12; figures are his and illustrative). For rockets, materials came to about 2% of the typical price (S48).

**Application:** For software or services, treat compute, storage, third-party fees and human minutes per customer as the "materials". The ratio then compares your actual cost to serve with what the same work costs at list prices with nothing wasted.

**When it might not be appropriate:** When the gap is mostly necessary labour, quality assurance or certification; a critic notes the index counts all of that as waste (S54). When you cannot fund the redesign the gap implies. The floor is a target, not a forecast of price or timing.

## M3 — Think in the limit

**Type:** Named by them (the phrase); steps reconstructed by us
**Evidence:** Moderate · **Sources:** S2, S6, S8, S7, S30 · **Built on:** P12, P1

**What it is:** Test an idea by imagining a key variable pushed to its extreme and asking what dominates there.

**Why they use it:** It shows which goals are worth the effort and which architecture wins once scale arrives (S2, S6).

**When they apply it:** At the start of a programme, when picking the goal and the design to commit to.

**What information they consider:** How each cost or performance component scales with volume, reuse count, size or speed.

**Which assumptions they challenge:** That the current operating point is the right one to optimise. That larger means costlier.

**How they evaluate different options:** Prefer the option that is best at the limit, provided there is a survivable path to it.

**Steps:**

1. Pick the variable that matters most: units per year, number of reuses, customers per engineer, size.
2. Push it very high and very low. Describe the product at each extreme.
3. At each extreme, list which costs shrink towards zero and which remain.
4. Ask whether the product is compelling at the favourable extreme. If not, stop.
5. Identify what currently prevents moving towards that extreme. That is the first limiting factor (go to M4).
6. Check the path: what must be true about demand, capital and time for the limit to be reached?

**Questions to ask:**

- If we made a million of these, or reused this a thousand times, what would one cost?
- Which of today's costs disappear at scale, and which never do?
- Does the argument still work if the market is a tenth of what we hope?

**Worked example:** D5 and C2. All rockets were thrown away after one flight; propellant was about 0.3% of the cost, so in the limit of full, rapid reuse the cost of a flight could fall by about a factor of 100 (S6, his figures). In C8, tunnel cost scales with cross-sectional area, so halving the diameter cuts the area, and roughly the cost, by four (S7).

**When it might not be appropriate:** When the limit depends on demand that may not appear (D11) or on technology that may take much longer than expected (D12). The limit argument for Falcon 9 was right in direction, but full reuse was not achieved and customer prices rose over ten years (C2).

## M4 — Limiting-factor walk

**Type:** Reconstructed by us from repeated behaviour (he uses the term "limiting factor")
**Evidence:** Strong · **Sources:** S1, S2, S8, S10, S11 · **Built on:** P9, P3

**What it is:** Identify the single constraint on output right now, go to it physically, observe and do the work, question it with the people closest to it, decide on the spot, then find the next constraint.

**Why they use it:** Direct observation shows what reports hide, and doing the task shows which steps are pointless (S1).

**When they apply it:** In production ramps and build-outs: the Model 3 line (S10), the Raptor programme (S10), the Memphis cluster (S1).

**What information they consider:** What he sees at the constraint, and answers from people one level below his direct reports (S10, S11).

**Which assumptions they challenge:** That managers' summaries are accurate. That the constraint has not moved.

**How they evaluate different options:** Work on the limiting factor outranks everything else until it stops being the limit.

**Steps:**

1. Name the one thing that limits output this week. If there are several candidates, pick the one that would raise output most if removed.
2. Go to where it happens. Watch the whole step from start to finish.
3. Do the task yourself a few times.
4. Ask the people doing the work what is unnecessary, awkward or waiting on someone else. Skip a level if needed.
5. Run M1 steps 1 to 4 on what you saw, there and then.
6. Assign each change to a named person with a date.
7. Check whether the constraint has moved. If it has, return to step 1.

**Questions to ask:**

- What exactly are we waiting on right now?
- When did someone senior last watch this step being done?
- What do the people doing it think is pointless?
- Has the bottleneck moved since we last looked?

**Worked example:** C7. At the Memphis cluster in 2024 he connected fibre cables and diagnosed faulty connections himself and said cabling tends to be the limiting factor for large training clusters; the next constraint was power fluctuation (S1). In C5, standing at the Model 3 line, he asked why a joint had six bolts, argued from the load path that four would do, and had it tested (S10).

**When it might not be appropriate:** When the person walking the line lacks the technical depth to judge what they see, or uses authority to override people with better information (D9). It suits one constraint at a time and does not replace a functioning management system.

## M5 — Make-or-buy test for the critical path

**Type:** Reconstructed by us from repeated behaviour
**Evidence:** Strong · **Sources:** S29, S10, S38, S2, S5, S28 · **Built on:** P8, P2

**What it is:** Decide component by component whether to build in-house, using cost floor, speed of change and availability as the tests.

**Why they use it:** Outsourcing the things that set your cost and pace hands control of both to someone else (S10).

**When they apply it:** At company start (S29), when a needed part does not exist (S2), and when world supply is too small for the plan (S5).

**What information they consider:** Supplier price against the M2 floor, lead time, how fast the supplier can change a design, and total available capacity.

**Which assumptions they challenge:** That established suppliers are cheaper and that integration is a distraction.

**How they evaluate different options:** In-house if the item is on the critical path and the supplier is expensive, slow, inflexible or absent. Otherwise buy.

**Steps:**

1. List the components, services and platforms your product depends on.
2. Mark the ones on the critical path: those that set unit cost, limit how fast you can change the product, or cap your volume.
3. For each marked item, compare the supplier's price with the cost floor from M2, and note lead time and how long a design change takes.
4. Ask whether any suitable supplier exists at the volume you need.
5. Bring in-house the items where the gap is large, iteration speed matters, or supply is missing.
6. Keep buying commodities and anything that does not differentiate you.
7. Start the in-house version small, with people who have built such things, and compare results with the supplier before switching fully.

**Questions to ask:**

- Which supplier or vendor decides our unit cost or our release speed?
- If we wanted to change this component next week, how long would it take through the supplier?
- Could a small team here build a good-enough version, and what would that cost against the quote?
- What are we making ourselves that is really a commodity?

**Worked example:** C6. Early Tesla bought cells in Japan, had packs assembled in Thailand and fitted them to chassis in England; Isaacson calls it a nightmare without end-to-end control, and Tesla moved to making most things itself (S10). SpaceX builds engines, stages, avionics and software largely in-house (S29). For Optimus, no motor on the market was suitable, so every one was designed internally (S2).

**When it might not be appropriate:** With little capital, low volume or no in-house skill. When the component is not the constraint. Integration adds fixed cost and concentrates risk; Tesla itself buys solar panels from a contract maker (S28).

## M6 — Tight-schedule iteration loop

**Type:** Named in part by them (the schedule rule); loop reconstructed by us
**Evidence:** Strong for the behaviour; outcomes mixed · **Sources:** S15, S8, S9, S16, S42, S2, S22, S17 · **Built on:** P7, P11

**What it is:** Run development as short cycles of build, real test, diagnose, change, against a deliberately aggressive internal schedule.

**Why they use it:** "If a schedule is long, it's wrong. If it's tight, it's right." (S15) He sets the most aggressive internal timeline he can because schedules are rarely beaten (S8, paraphrased).

**When they apply it:** In programmes where test failures are affordable and informative.

**What information they consider:** What the last test showed, and whether each change shortened the cycle (S15).

**Which assumptions they challenge:** That more upfront analysis is safer than an early test. That the first schedule proposed is the fastest possible.

**How they evaluate different options:** Choose the plan that gets real evidence soonest.

**Steps:**

1. State what the next test must teach you.
2. Build the smallest real version that can teach it.
3. Set the shortest internal date that physics and safety allow.
4. Test in real conditions. Expect a failure and record everything.
5. Find the cause. Change only what the evidence points to.
6. Repeat quickly. After each cycle ask whether the last change made things faster.
7. Keep a separate, wider estimate for anything promised to customers or investors.

**Questions to ask:**

- What is the fastest real test that would tell us something we do not know?
- What is the smallest change that addresses what the last failure showed?
- Is this date a target for us or a promise to someone else?

**Worked example:** D2. After the third Falcon 1 failure in August 2008, the team built the fourth rocket from available parts in six weeks, changed only the delay between engine shutdown and stage separation, and reached orbit on 28 September 2008 (S16). Starship had flown 15 times by 14 November 2026, with five failures, and placed its first operational payload in orbit on 28 September 2026 (S42).

**Application:** Step 7 is our addition. The sources show the cost of merging internal targets with public promises (S22, S17).

**When it might not be appropriate:** When failures injure people, damage third parties or break commitments. The first Starship flight badly damaged its own launch pad (S42). Where each cycle is slow or very costly, more analysis first is rational.

## M7 — Design for manufacture: consolidate parts

**Type:** Reconstructed by us from repeated behaviour
**Evidence:** Strong · **Sources:** S20, S19, S10, S15, S1 · **Built on:** P6, P4

**What it is:** Reduce the number of parts, joints and process steps by redesigning the product around how it will be made, with designers working next to production.

**Why they use it:** Every interface is a part to buy, a step to perform and a place to fail. He treats a design that takes a long time to build as the wrong design (S15, paraphrased).

**When they apply it:** From first design and at each new version of an engine or vehicle.

**What information they consider:** Counts of parts, fasteners, welds and stations; mass; cycle time; tooling cost and how long tooling takes to change (S20).

**Which assumptions they challenge:** That the product must be split into the pieces that old tools could make. That design and manufacturing teams can sit apart.

**How they evaluate different options:** Fewer parts and steps for the same function wins, unless the single part is too risky or too costly to change.

**Steps:**

1. Count parts, joints, fasteners and process steps for the unit you ship.
2. For each interface, ask whether it exists for function or only because the part was historically made in pieces.
3. Combine parts where one piece can do the job of several.
4. Replace removable joints with permanent ones where disassembly is not needed.
5. Move sensors, wiring and plumbing into the structure where that removes covers and brackets.
6. Measure build time for the new design. If it is not shorter, reconsider.
7. Seat the designers where they can see the thing being built, and review each revision by counts and cycle time.

**Questions to ask:**

- How many parts and hand-offs does one unit take, and which exist only for historical reasons?
- What would this look like if it were made as one piece?
- How long does it take to build, and what would have to change to halve that?

**Worked example:** C4. Tesla replaced the Model Y's rear underbody, and later the front, with single aluminium castings; Tesla said the two castings replaced more than 70 parts (S20, self-reported). In C3, Raptor 2 converted many flanges to welds and removed parts, and Raptor 3 moved plumbing and sensors inside the engine structure so that separate shrouds were no longer needed (S19).

**Application:** In software, the count is of services, repositories, queues, configuration flags and hand-offs between teams. That mapping is ours.

**When it might not be appropriate:** Consolidated parts are harder to repair and to change; a large mould can cost about $1.5 million and several iterations are normal (S20). Where the design is still changing weekly, consolidation freezes it too early.

## M8 — Negative-feedback review ("how wrong is it?")

**Type:** Reconstructed by us from his stated advice and documented reversals
**Evidence:** Moderate · **Sources:** S6, S13, S15, S3, S11, S50, S16, S21, S26, S32, S33, S49 · **Built on:** P11

**What it is:** A deliberate search for what is wrong with a design or plan, followed by a public correction when the evidence comes in.

**Why they use it:** He holds that all designs are wrong to some degree (S15) and that almost nobody asks for negative feedback even though it is very helpful (S6, paraphrased).

**When they apply it:** In design reviews and after failures.

**What information they consider:** Criticism from people who will be blunt, test results, and production data.

**Which assumptions they challenge:** That a confident plan is a correct one. The corollary in S11 allows being wrong but not being confident and wrong.

**How they evaluate different options:** By test evidence, including evidence against his own previous decision.

**Steps:**

1. Write the design or plan as a claim that could be false, with the evidence it rests on.
2. Ask specific people, including ones who will be blunt and ones doing the front-line work, only for what is wrong with it.
3. For each criticism, write what observation would show it is right.
4. Run the cheapest test that could prove the plan wrong.
5. If it is wrong, say so plainly, name the cause, and change the plan.
6. Record what was reversed so the next review can check for the same error.

**Questions to ask:**

- What would have to be true for this to fail?
- Who has told us something we did not want to hear, and did we test it?
- How confident are we, and what is that confidence based on?

**Worked example:** D7. After building a heavily automated Model 3 line that could not reach its targets, he said publicly in April 2018 that excessive automation was a mistake and his own, and the line was reworked with more manual steps (S50). In D6 Tesla attributed Model X problems to its own "hubris" (S21). In D8 he abandoned a carbon-fibre design after tooling had been ordered (S32, S49).

**When it might not be appropriate:** The method is sound, but his own practice is uneven: engineers who objected to the radar removal were overruled (S33) and critics inside Twitter were dismissed (S26). Use the steps as written and add the safeguard that the person asking cannot punish the answer. That safeguard is our addition.

## M9 — Staged market entry (the master-plan ladder)

**Type:** Named by them (the "master plan")
**Evidence:** Strong for the plan; results mixed at the last step · **Sources:** S5, S53, S4, S44, S18, S17, S27 · **Built on:** P12, P2

**What it is:** When a new technology is too expensive to sell cheaply at first, start with a low-volume, high-price product, and use the revenue and learning to fund successively cheaper, higher-volume products.

**Why they use it:** Early units of any new technology are costly because volume is low and the design is immature. A premium product can carry that cost and still be worth buying (S5).

**When they apply it:** At Tesla from 2006: an expensive sports car, then a luxury saloon, then a mass-market car (S5, S53).

**What information they consider:** Unit cost at each volume, the price a premium segment will pay, and what each stage must fund.

**Which assumptions they challenge:** That a company with a mass-market mission must start with a mass-market product.

**How they evaluate different options:** Each stage must be a good product at its price and must pay for the next.

**Steps:**

1. Work out why the product cannot be cheap yet: volume, immature design, missing supply chain.
2. Find a customer segment for whom an early, expensive version is still clearly worth the price.
3. Build that version in low volume. Make it good enough to justify the price on its own merits.
4. Use the margin and the manufacturing experience to design the mid-priced, mid-volume version.
5. Repeat towards the affordable, high-volume product.
6. Write the sequence down and publish it so that customers and staff understand each step.

**Questions to ask:**

- Who would pay a premium for this now, and why?
- Does each stage actually fund the next, on realistic margins?
- What must we learn at low volume before we can make it cheap?

**Worked example:** D3. The Roadster (about $110,000, roughly 2,450 sold from 2008 to 2012) was followed by the Model S and then the Model 3 (S5, S44, S18). The plan worked in direction: the Model 3 became the best-selling electric car from 2018 to 2021 (S18).

**When it might not be appropriate:** When first-stage margins cannot fund the second stage: Tesla nearly failed in 2008 between stages one and two (S4, S5). The cheapest promised versions have not held: the $35,000 Model 3 was sold only briefly (S17) and the $39,900 Cybertruck never appeared (S27). The ladder needs patient capital.

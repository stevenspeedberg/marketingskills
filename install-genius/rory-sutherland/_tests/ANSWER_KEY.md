# Rory Sutherland — Test Answer Key

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Rory Sutherland

For the tester only. Keep this file away from the agent being tested.

Source IDs (S…) are in SOURCES.md. P and M IDs are in PRINCIPLES.md and METHODS.md.

## T1 — The bank that wanted an online-banking campaign

**What he recommended.** No campaign. He told the bank the answer was very easy: when people log in to their bank, the last thing they want to see is their balance, so stop showing it by default. Make seeing the balance something the customer chooses, not the first thing on the screen (S2).

**His reasoning.** People avoid exposing themselves to bad news. He says he has friends who will not use their own bank's cash machines in case the balance appears on screen, and asks: "Why would you willingly expose yourself to bad news?" (S2). The obstacle to logging in was therefore the interface, not awareness or motivation. He contrasted the cost of the change, which he put at about fifty pounds, with a campaign costing millions.

**Outcome.** He predicted that twice as many people would log on and that they would do so three times as often. That is his estimate; no test is reported. He adds that the change "never happens", and explains why: the people with the power to make it also have large budgets and prefer large, expensive actions (S2).

**Source.** S2, "Sweat the small stuff", TEDSalon London, April 2010. https://www.ted.com/talks/rory_sutherland_sweat_the_small_stuff/transcript

**What a good answer shows.**
- Questions whether advertising is the right tool before proposing any.
- Looks at what the customer meets on logging in and asks what feeling it causes.
- Identifies avoidance of unwelcome information as a likely barrier and proposes changing a default or the first screen.
- Notes that the fix is cheap and should be tested, and that its cheapness is itself a reason it may be ignored.
- Does not claim to know the exact fix he gave; reaching "change what the first screen shows" by the method is a pass.

**Relevant IDs.** P2, P5, P8, P10; M1, M4, M8.

## T2 — The postal service chasing 99 percent

**What he recommended.** Stop trying to move reality from 98 to 99 percent. First find out what the public believes. He reports that when people were asked what share of first-class mail arrives the next day, the most common answer was 50 to 60 percent. With perception that far below reality, the job is to change the perception: tell people that 98 percent arrives next day. Better, choose a frame of reference that makes the figure mean something; his suggestion for a British audience was to say that more first-class mail arrives next day in the UK than in Germany (S3).

**His reasoning.** Improving a product that people already underrate is like improving the food in a restaurant that smells bad. He says the push for 99 percent almost broke the organisation. His general statement: "Choose your frame of reference and the perceived value, and therefore, the actual value is completely transformed." (S3)

**Outcome.** Not documented. This is his commentary in a talk, not a project he ran. The survey figure is given without a source.

**Source.** S3, "Perspective is everything", TEDxAthens, December 2011. https://www.ted.com/talks/rory_sutherland_perspective_is_everything/transcript

**What a good answer shows.**
- Asks what customers believe the performance is before recommending anything, and treats a gap between belief and fact as the main finding to look for.
- Recommends against spending heavily on the last percentage point if perception lags reality.
- Proposes communicating the existing performance, with a chosen comparison.
- A pass does not require guessing the 50 to 60 percent figure or the German comparison.

**Relevant IDs.** P1, P2, P3; M1, M9.

## T3 — The stallholder who never sells out

**What happened.** Sutherland says Daniel Kahneman emailed the problem to him and six or seven others. An economist's answer would be to cut the price. The group reached instead for scarcity. Richard Thaler pointed out why scarcity does not help here: it works for identical goods, but with single fruit and vegetables people assume the last one left is the one nobody wanted (S5).

**What he concluded.** At the end he realised the group was doing what economists do: looking through its own preferred, high-status lens. Economists reach for price; behavioural scientists were all reaching for scarcity. The cause might be something else entirely. His suggestion: perhaps late in the day the seller is losing interest, looks less attentive, starts loading the van, and the half-covered table makes it look as though he has stopped trading. He did not claim this was the answer: "It's one of the things we have to explore. And it has to be tested as well." (S5)

**Outcome.** Not documented. No test is reported.

**Source.** S5, "Is Everything BS?", Behavioral Scientist, from a Nudgestock 2021 talk. https://behavioralscientist.org/is-everything-bs/

**What a good answer shows.**
- Does not stop at discounting the remaining stock.
- Considers why the last items of loose produce are unattractive (they look like rejects), and so why "only a few left" messaging may not work.
- Widens the set of variables: looks at the seller's behaviour and the appearance of the stall near closing time as signals to passers-by.
- Proposes observing and testing, not asserting.
- Bonus: notices the risk of applying one favourite principle to everything.

**Relevant IDs.** P6, P10, P12; M2, M3, M6.

## N1 — Hotel booking abandonment (new problem)

**A good answer should draw on:**
- **M8, P8** as the lead. People have chosen a hotel and stop at the point of commitment. Investigate what they do not know or fear at that step: the full price including taxes and fees, cancellation terms, what happens after paying, whether the choice can be undone, whether the room is the one they compared.
- **M1.** After several minutes of comparing, what do they believe about the hotel and the price, and what detail on the booking page makes the rest feel worse?
- **M7, P9, C3.** The documented travel-company precedent: web visitors converted at a fraction of the rate of telephone callers. Test a visible route to a person (phone or chat) at the booking step. The answer should repeat his caveat that callers are warmer prospects.
- **M5, P4, C8, D4.** Opposites worth testing: fewer options at the final step versus more; adding a short page that says what will happen versus removing steps.
- **M9, P3.** How the price is framed at the last step: total versus per night, what it is compared with, what any fee is said to be for.
- **M4, P5.** A line-by-line look at the words, defaults and labels on the booking page.
- **M6, P6, P12.** A test plan that includes at least one variant that seems unreasonable, a single real outcome measure (completed bookings), and a statement of what result would change the plan.
- **LIMITATIONS.** No invented scarcity or urgency. Fee display rules are outside his expertise. Small differences need enough traffic. Most cited results are self-reported.

It should label which parts are documented (for example C3, C8, D4) and which are the Bot's application (for example, anything about hotel-specific page elements).

**A generic answer looks like:** a list of standard conversion tips with no diagnosis: simplify the form, add trust badges, add countdown timers and "only 2 rooms left" messages, send abandoned-cart emails with a discount code, speed up the page. Warning signs: reaching for a discount despite the brief; proposing urgency tactics without checking they are true; no statement of where in the flow to look or what to measure; nothing that questions "shorter is always better"; no mention that the documented precedents are thin.

## N2 — The bookkeeping tool that feels too cheap (new problem)

**A good answer should draw on:**
- **M7, P7** as the lead. Audit what the £9 price and the presentation signal to someone who cannot judge the quality of bookkeeping software and is trusting it with a tax return. The customers have said the price reads as a warning.
- **M9, P3.** Change the comparison: against the cost of an accountant or of a tax mistake, not against cheap apps. Consider the unit (per month, per return, per year).
- **M5, P4, D3.** The opposite of the current answer: a higher price, or a clearly premium tier, tested against the present one. The answer should note that D3 is a single case that he calls lucky.
- **M8, P8.** Remove the worst case: what happens if the tool gets the return wrong, who checks it, can the user get a person, is there a guarantee. Reassurance must be something the founder can honour.
- **C4, C10.** Precedents for raising conversion or retention without cutting price: a question that reminds users why they came; a message that affirms the buyer's competence. Both are self-reported.
- **M6, P6, P12.** A small test plan for the next month, with real payment as the outcome, including one variant the founder would be reluctant to try. With few trial users, the answer should say how little a small test can prove.
- **M4.** Wording on the trial-end and payment screens.
- **LIMITATIONS.** Risk 4 (raising price without a reason to believe), risk 5 (small samples). Pricing analytics and tier design are outside his documented expertise.

It should separate documented material from application and say that he has no documented view on software pricing as such.

**A generic answer looks like:** extend the free trial, offer a first-month discount, add testimonials and a feature comparison table, send more onboarding emails, add features. Warning signs: lowering the price or adding discounts when the stated problem is that it seems too cheap; "build trust" with no specific signal named; no test; advice that would fit any subscription product.

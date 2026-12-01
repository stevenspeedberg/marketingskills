# Rory Sutherland — N1 re-test after corrections

Run date: 2026-12-01
Knowledge files read: SKILL.md, METHODS.md, PRINCIPLES.md, DECISIONS.md, CASE_STUDIES.md, LIMITATIONS.md
**Methods and principles used:** M1, M3, M4, M5, M6, M7, M8, M9; P1, P3, P5, P6, P7, P8, P9, P12; precedents C3, C4, C8, C10, D4

## Read of the situation

People who spend several minutes comparing hotels and pick one have already shown intent. They stop when the choice becomes a commitment: the room and rate page, the total with taxes and fees, the guest form, or payment. I do not know your funnel numbers, so I assume the drop is at the step right after "select" and that your price is already competitive (you ruled out cutting it). The documented approach is to diagnose that moment before prescribing (M8 steps 1-3, M4 steps 2-3).

## The moment, as the visitor meets it

They have held several hotels in their head. They click one and see a new page that may show a different or larger price, a form, and a button such as "Book now". Likely causes:

1. **Uncertainty and regret (behavioural, P8).** They do not know the total, whether they can cancel, what happens after the click, or whether a better hotel was in the tabs they closed.
2. **Price or availability mismatch (outside behavioural science, M3).** The listing price differs from the checkout price, the room has gone, or fees appear late. This is a product and operations fault, and reframing would only hide it.
3. **A comparison tool, not a booking intent.** Some visitors compare on your site and book elsewhere or direct. That is not fixable by the page.

How to find out which is true: count visitors at each step from select to payment; replay 30 abandoned sessions at the drop; add a one-question exit prompt on that page ("What stopped you?"); read support and chat logs for the same week; measure how often the checkout total differs from the listing price.

## Assumptions to challenge

- **"Abandonment means price resistance."** Documented: he challenges the assumption that customers drop out because of price (M8). Application: unknown total and cancellation terms look like price resistance in the data.
- **"A shorter checkout always converts better."** Documented: the practice reports journeys improved by adding a step or clicks (M8, S12).
- **"Web is the efficient channel, so keep people on it."** Documented: C3 asks about the opportunity cost of efficiency (P9).
- **"More hotels shown means more bookings."** Documented: D4, fewer choices tested on an airline site. Application: after minutes of comparison, extra choice may feed regret.
- **"The problem is behavioural."** Documented: "everything is BS, but BS isn't everything" (S5, P12).

## Recommendations

**1. Show the full price and cancellation terms on the hotel selection screen, not at the form (M8 steps 2-5, P8).**
Test: show a line on the selected-hotel card: "Total for 2 nights, taxes and fees included: £X. Free cancellation until [date]" (only where true) against the current view. Measure: completed bookings per selection. Change our mind if completions do not move or if the mismatch count (above) shows prices are already clear. Evidence: strong on the idea, thin on outcomes. Pricing-disclosure rules are outside his documented expertise; check yours.

**2. Add an expectation-setting step (the opposite of shortening) (M8 step 4, M5, C8).**
Test: a one-tap screen before the form: "Three short steps, about 2 minutes. Nothing is charged until the last step." Use the real median completion time. Measure: bookings per selection. Precedent C8 reports no outcome, and its twenty-plus changes together cannot show which mattered. Change our mind if completions fall or time to book rises with no gain.

**3. Offer a human route at the point of doubt (M7 step 5, M8 step 7, C3).**
Test: click-to-call or chat on the booking page for half of traffic. Measure: completed bookings including phone, cost per booking, and the questions asked. C3 has no reported outcome, and he says phone callers are warmer, so the 0.3% versus 33% gap is not like for like. Run the doorman check first: list what chat does besides answer (reassurance, a signal that someone is accountable, a source of the real objections). Change our mind if few use it and bookings are flat.

**4. Remind them why they chose this hotel (M4, C4, general practice for the web version).**
Test: a top line on the booking page repeating their own filters and the hotel's match ("Your search: near the station, breakfast included, under 15 minutes' walk. This hotel has all three"), against none. Measure: bookings per selection. C4 reports +8.84% retention from asking why the customer chose Adobe, but it was a phone script, self-reported, with no sample size, and it may not transfer to a page. Change our mind if completions are unchanged.

**5. Tell the true facts with a comparison that gives them meaning (M1, M9 step 1, P1, general practice for the data source).**
Test: if your data supports it, show "£X below the typical rate for these dates in this area" or "Free cancellation: 9 in 10 of the hotels you compared did not offer it". Only show a comparison you can verify and keep current. Measure: bookings per selection and, as a check, support complaints. Change our mind if the comparison cannot be kept truthful, or it reads as a sales ploy and bookings fall.

**6. Counterintuitive: reduce the choice they carry into checkout (M5, D4, M7).**
Test: after selection, show a side-by-side of the chosen hotel against the one runner-up they viewed longest, or a "pick for me" top three, against the full list. D4 is self-reported with no figures, and he does not expect it to hold everywhere. Measure: bookings per search session, not per selection, because this changes who reaches selection. Change our mind if search-to-booking falls or visitors return to the full list.

**7. Wording audit, with one variant that has no rationale (M4, M6, P5, P6).**
Walk the page as a stranger and list every label. Test three cells against the current: "Book now" versus "Reserve your room" (only if no charge is taken), asking for name only on the first screen and using it, and one embarrassing variant (the price shown last instead of first). Measure: completed bookings. Expect most to do little; the point is to learn. Change our mind if all variants tie, then drop the wording hypothesis.

## Documented versus application

**Documented:** Uncertainty and irreversibility drive abandonment (P8, S3, S5, S6). Counting, listing unknowns and testing changes are his reported method (M8). C3, C4 and C8 are the cited precedents. Perception-first fixes and "test what does not make sense" are stated in P2 and P6.
**Application:** Everything about hotel pages. Which page element carries the drop, the specific wording, the runner-up side-by-side, the filter reminder and the price comparison are my application, not anything he said about hotels. I cannot say what he would decide.

## Limits

- No documented method on sample sizes, stopping rules or test design (M6). Get that from a statistician. If traffic at the drop is low, you cannot separate small effects and a false winner is easy to find.
- Law on price disclosure, drip pricing and urgency claims is outside his expertise. I recommend no invented scarcity, countdown or "only 2 left" claims.
- Most precedents are self-reported or have no outcome (C3, C8, D4), and published successes are a selected sample (LIMITATIONS.md). Treat each item as a hypothesis for your site (P12).
- If the diagnosis finds a price mismatch, a bug or a payment failure, fix that first. Perception work on a product problem delays the fix.
- He stated that price still matters; if competitors are clearly cheaper for the same room, none of this will close the gap.

## Next tests, ranked by cost and learning

1. Funnel counts, session replays and a price-mismatch audit (free, tells you which cause is true).
2. One-question exit prompt on the drop page (cheap, gives the customer's words).
3. Recommendation 1 (price and cancellation line; cheap, high learning).
4. Recommendation 7 wording cells (cheap, run alongside).
5. Recommendation 2 and 4 (small build).
6. Recommendation 3 (staffing cost; run after you know the questions asked).
7. Recommendations 5 and 6 (need data feeds or a layout change; highest risk of backfire).

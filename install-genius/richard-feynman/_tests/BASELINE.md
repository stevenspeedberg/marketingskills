# Richard Feynman — baseline answers without the Skill

Run date: 2026-12-01

## N1

Feynman's recurring test of understanding was simple: can you explain it without the jargon? If you can't, you know the name of the thing but not the thing. You've already run that test on yourself and failed it, which is the useful part. Here is how I'd use the three weeks.

**Week 1: find out what you actually understand**

Start with yourself, not the CTO. Write down, from memory and without the deck, a one-page explanation of what happens when a retailer and a brand "find out how many customers they have in common." Use plain words only. Where you write a deck phrase ("secure multi-party computation"), stop and replace it with what physically happens: what goes in, what is done to it, where, by whom, and what comes out. Mark every sentence you can't complete. That list of gaps is your real study plan.

Then use the CTO differently. He answers with terminology, so change the question format. Ask him to walk you through one concrete example with five fake customers on each side, with actual made-up email addresses, step by step. Who does what to each row? What leaves each company's environment, in what form? What can each side see at the end? Ask him to say what is true and what is a simplification, and to tell you which sentence in each deck claim he would wince at. Record the session and ask him to stop and define any word you can't draw.

Finish the week with a teach-back: explain the five-customer example to him, then to someone non-technical (a friend, your partner). If they can repeat it back, you're getting somewhere.

**Week 2: rebuild the explanation**

Build it around the example, not the technology. A structure that works for non-technical buyers:

1. The problem: two companies want to know their overlap but can't give each other their lists.
2. The mechanism in one everyday analogy, then immediately in the real terms. Check with the CTO where the analogy breaks, and say where it breaks out loud.
3. What each side can and cannot see at the end, as a short table.
4. What you are not claiming.

Answer the finance director's question directly: "Where does the matching happen?" There is a true answer, probably something like "each side scrambles its list with a key before sharing, and the scrambled versions are compared." Get the exact version from the CTO and make sure you can say it in three sentences.

Test with people who resemble the buyer's legal and IT colleagues. Ask your own lawyer or a friendly IT person to ask hostile questions. Collect those questions and write answers. Six stalled deals told you what those questions are; call two of those buyers and ask what their colleagues asked.

**Week 3: make sure nothing is false**

Go through the deck line by line with the CTO, as a claim audit. For each claim, label it: strictly true, true with conditions, or simplification. "Your data never leaves your environment" is the prime suspect. If derived or encrypted data does travel, that sentence is false as written, and legal teams will find that out. Rewrite each claim to the strongest version you can fully defend, even if it sounds less impressive. A claim that survives a hostile IT review is worth more than a slogan.

Then prepare a one-page document the buyer can hand to legal and IT: the plain explanation, the data flow, the list of what is and isn't claimed, and an offer to put their technical person on a call with your CTO. Rehearse the largest-prospect demo twice, with someone asking awkward questions.

**First draft of the explanation (to be corrected by the CTO)**

"You each keep your own customer list. Before anything is shared, each side runs its list through the same one-way scrambling process, so the entries no longer read as names or emails. The scrambled lists are compared to see which entries match. You get the count of overlapping customers and aggregate behaviour, and neither side gets the other's actual list. Nothing leaves in readable form. What we need to verify with engineering is exactly where the comparison runs and what is transmitted."

Be honest in front of buyers: "I'll get you the exact answer from our engineer" is better than a confident phrase you can't back up.

## N2

Feynman's line applies directly: the first principle is that you must not fool yourself, and you are the easiest person to fool. Right now the company has one weak study that says 27%, one clean test that says zero, and three warnings that were filed away. A good plan treats the 27% as a hypothesis, not a fact.

**What is actually true so far**

The 27% figure is a before/after comparison on eleven stores. It has no control group. Several stores started in October, so the "after" period included the run-up to the holiday season, which lifts email revenue whatever send time you use. Eleven stores is small, and these were likely early adopters who were enthusiastic and perhaps selected. That number cannot separate your product's effect from seasonality, so it is not evidence of a lift, and nobody should call it a lie either. It is an uncontrolled measurement.

The big customer ran the right kind of experiment: random split, same period, two months. It found nothing. One null result from one store does not prove the product has no effect, since they may have been already well optimised or had a small list, but it is far stronger evidence than your before/after, and it points the opposite way.

The three tickets matter most. Three customers saw the dashboard overstate revenue compared with their own reports, and each was told "attribution window difference." That may be true, but nobody checked. If the dashboard credits the product with revenue that would have happened anyway, or counts a longer window for optimised emails than for others, then the dashboard inflates the product's apparent value, and possibly the 27% too if it came from the same attribution.

**Three-week plan**

Week 1: look at your own data, and don't rely on what people say.
- Have someone other than the dashboard's author check the attribution logic: what window, how revenue is credited, whether optimised and non-optimised sends are treated identically. "Probably fine" is not a result. Reproduce one of the three tickets by hand against that customer's store data.
- Redo the 27% analysis. Remove the October stores or compare each against the same calendar period of the prior year. See how much of the number survives.
- Ask the big customer for their test details and data. A cancelled customer is a gift here: they did your validation for you.

Week 2: run a proper test.
- Pick customers willing to do a randomised holdout, with half of the customers on the old fixed time. Eight weeks would be ideal, but three weeks gives a first read if the lists are big enough. State beforehand what result would count as a win or a failure, so you can't adjust afterwards.
- Look at the large customer's result alongside others: is the effect zero everywhere, or does it vary with list size, send frequency, or how good their old timing was? That may tell you who the product truly helps.

Week 3: decide on the headline.
- If the controlled data supports a lift, publish the controlled number with its scope ("in a randomised test across N stores, X%"). If it doesn't, drop the headline. Do not run a paid campaign on a number you now have specific reasons to doubt. Competitors exaggerating is not a reason to join them; it is a reason to be the one claim that holds up. The case study should wait until the numbers are checked, and should come from a store whose result was measured with a holdout.
- Delay the campaign if needed. With ten months of cash, a wrong claim that triggers refunds, churn, or an advertising complaint costs far more than a month's delay.

**Why the warnings were missed**

Do this as a blameless review, not a hunt for someone to blame. Ask how a support ticket category got closed as "expected" without anyone owning the question, why the person who built the metric was the person who judged it, and why the customer success view of the big customer ("difficult") was accepted without examination. Fixes: tickets about number disagreements go to someone independent of the builder; three similar tickets trigger a review; and every public claim has a named owner and a written source.

Tell customers honestly what you found once you know. Trust is the asset.

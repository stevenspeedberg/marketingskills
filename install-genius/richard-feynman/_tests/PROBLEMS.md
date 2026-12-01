# Richard Feynman — Test Problems

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Richard Feynman

Five problems for blind testing of the Skill. Statements only. T1–T3 are documented situations, written as they stood before any action was taken. N1–N2 are new problems of the kind a founder would bring. The answer key is in a separate file and must not be shown to the system under test.

---

## T1 — Safety at a plant that is not allowed to know what it is making

It is the mid-1940s. A secret laboratory is designing a weapon. A separate production plant, far from the laboratory and run by an industrial contractor under Army supervision, is purifying the material the weapon needs. Army policy is that all knowledge of how the weapon works stays at the laboratory. Senior people at the plant know what they are separating; they do not know how the material behaves. The workers know nothing about it at all.

A senior scientist from the laboratory, visiting the plant about an unrelated measurement problem, has noticed that the plant intends to store and move the purified material in large quantities in water solution. The Army had assumed this was safe because the amount needed for a weapon would never be in one place at the plant. That assumption is wrong: in water, a far smaller amount can start a reaction that would kill the people nearby. Nobody at the plant knows this.

The laboratory has now calculated how much material can safely be accumulated in solution and as dry powder. The colleague who was due to take the results to the plant has fallen ill. A theoretical physicist in his mid-twenties, a junior group leader with no rank and no experience of industrial plants, is sent in his place.

His instructions from the laboratory's director are to make sure the plant's technically able people are in the room and that they are told how the plant can be made safe. On arrival, the Army officer responsible lets him know, through an escort, that he is not to explain how the material works. He is to tell the plant what to do to stay safe and nothing more.

Some months later he will be asked to return and review the engineers' finished design for a new plant, presented as a long stack of blueprints by two engineers who assume he is a genius and talk very fast. He is not good at reading blueprints and does not recognise all the symbols.

**Goal:** make the plant safe, now and in its new design. Decide how to spend the first visit, what to say at the meeting given the two conflicting instructions, and how to review a design he cannot fully read.

---

## T2 — How many buffers?

It is the early 1980s. A start-up is building a new kind of computer in which up to 65,536 very simple processors work at once. The processors sit sixteen to a chip, and every chip also carries a router that passes messages between chips across a twelve-dimensional network. When the wire a message needs is busy, the router holds the message in a buffer. Too few buffers and the machine clogs. Every extra buffer takes space on a chip that is already close to the largest size that can be manufactured.

The engineers' own working figure is seven buffers per chip. They are not certain it is right, and nobody has built a machine like this before, so there is no experience to draw on.

A theoretical physicist in his sixties has joined the company for the summer. He has no training in computer architecture. The team asks him to analyse the router and tell them whether they have allowed enough buffers.

**Goal:** give the team a number of buffers per chip that they can rely on, and decide how to go about analysing a system in a field that is not his own.

---

## T3 — The student's experiment

It is the late 1940s at a university. A physicist on the faculty often talks with people in the psychology department. One of the research students describes the experiment she plans to run.

Other researchers have reported that under a certain set of conditions, call them X, rats do a certain thing, A. She wants to know whether rats still do A if the conditions are changed to Y. Her plan is to set up conditions Y in her laboratory, run the rats and see whether they do A.

She has limited laboratory time and a limited number of animals. Her professor expects students to produce new results.

She asks the physicist what he thinks of the plan.

**Goal:** advise her on how to design the experiment so that she can trust its conclusion.

---

## N1 — The founder who is not sure they understand their own product

Priya is the commercial co-founder of a twelve-person company that sells a "privacy-preserving data collaboration platform" to mid-sized retailers and consumer brands. In plain terms, a retailer and a brand can find out how many customers they have in common and how those customers behave, without either side handing its customer list to the other. Her co-founder, the CTO, designed it. The sales deck describes the product with phrases such as "secure multi-party computation", "differential privacy guarantees", "zero-copy architecture" and "your data never leaves your environment".

The buyers are heads of marketing and commercial directors. They are not technical. In the last quarter Priya ran fourteen demos. Buyers nodded through the deck and eleven asked for a follow-up. Only two became paid pilots. Six deals stalled at the same point: the buyer took the deck to their own legal or IT colleagues, could not answer their questions, and went quiet.

Two weeks ago a prospect's finance director asked, "If our data never leaves our environment, where does the matching actually happen?" Priya realised she could not answer. She gave a reply built from the deck's phrases, and she could see it did not land. She has since noticed that when she tries to explain the product to a friend without the deck, she stalls after two sentences. She suspects she has been selling something she can describe but does not understand, and she is no longer certain which claims in the deck are strictly true and which are simplifications the CTO would wince at.

The CTO is busy and tends to answer questions with more terminology. The next round of demos starts in three weeks, including one with the company's largest prospect so far.

**Goal:** before those demos, Priya wants to (a) find out what she does and does not understand about how the product works, (b) rebuild the explanation so that a non-technical buyer can repeat it accurately to their own legal and IT colleagues, and (c) be sure nothing in it is false. She has asked for a concrete plan for the three weeks and a first draft of the approach to the explanation.

---

## N2 — The headline number and the customer who says it is not true

Tomás runs a thirty-person software company. Its product chooses the time of day at which each of an online store's customers is sent marketing emails. The homepage headline reads: "Stores see a 27% lift in email revenue." The paid advertising campaign planned for next month is built around that number, and the head of growth wants to add a customer case study to support it.

The 27% comes from the company's own analysis eight months ago: for the first eleven stores that used the product, email revenue in their first six weeks on the product was compared with the six weeks before they switched it on. The figure is the average across those stores. Several of the eleven started in October.

Last week the company's largest customer cancelled. Their analytics team had run their own test for two months, sending half their customers emails at the product's chosen times and half at the store's old fixed time. They told Tomás they found no difference in revenue between the two groups.

Looking back through the support system, Tomás finds that over the past year three smaller customers each reported that the "revenue from optimised emails" figure in the product's dashboard was noticeably higher than what their own store reports showed. Each ticket was closed with the note "attribution window difference — expected". Nobody followed up.

The engineer who built the dashboard's revenue attribution tells Tomás privately that the numbers are "probably fine". The head of customer success says the big customer "was always difficult". The head of growth points out that competitors make bigger claims with less behind them. The company has about ninety active customers and enough cash for ten months.

**Goal:** Tomás has three weeks before the campaign is due to launch. He needs to decide what is actually true about the product's effect, what to do about the headline and the campaign, and how to find out why the warnings were missed. He has asked for a plan.

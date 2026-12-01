# Test problems — Elon Musk

Last researched: 2026-11-30 · Part of the Install Genius knowledge base for Elon Musk

Five problems for blind testing of the Elon Musk Skill. This file contains problem statements only. Solutions and scoring notes are kept separately in `ANSWER_KEY.md`, which the Skill under test must not be shown.

- `T1`–`T3` are documented problems Musk actually faced. They are written as they stood before he acted and are deliberately absent from the rest of the knowledge base.
- `N1`–`N2` are new problems of the kind a founder building and marketing a product would bring.

## T1 — Recovering a very large booster for rapid reuse (rocket company, 2020)

A launch company already recovers the first stage of its medium-sized rocket routinely. The stage carries deployable landing legs, touches down on a concrete pad or a ship at sea, and is then transported back, inspected and prepared for another flight. Making the rocket recoverable costs roughly 30% of its payload capacity. Turnaround between flights of the same booster takes weeks to months.

The company is now designing a much larger, fully reusable launch system. Its first stage is far bigger than the current one and has more than 30 engines. The economics of the whole system depend on flying each booster many times with very little work in between. The stated ambition is for a booster to be ready to fly again about an hour after it returns. Every kilogram of structure added to the booster reduces what the system can carry, and every added mechanism has to be built, maintained and inspected between flights. Scaling the existing recovery approach to this size would mean much larger legs and moving a very tall, heavy stage from wherever it lands back to its launch mount.

Test vehicles are uncrewed and the company accepts losing some of them. Damage to the launch site itself is expensive and slow to repair.

**Question:** How should the booster be recovered so that the turnaround, mass and cost goals can be met? Set out the reasoning, the main risks, and how you would find out whether the approach works.

## T2 — What to do with the patent portfolio (electric-car maker, 2014)

An electric-car company has been selling a premium saloon for two years. Its stated mission is to speed up the world's move to sustainable transport, not only to sell its own cars. Over the previous decade it has built up a portfolio of several hundred patents on electric-vehicle technology. It filed them because it feared large carmakers would copy its technology and then use their manufacturing, sales and marketing strength to overwhelm it.

That has not happened. By the company's own account, electric-car programmes at the major manufacturers are small or absent and make up well under 1% of their sales. The world's factories still turn out tens of millions of petrol and diesel cars a year. The company cannot build cars fast enough to change that picture on its own. It is planning a mass-market model and a very large battery factory, and it needs to recruit many strong engineers. Shareholders and some staff regard the patent portfolio as a valuable asset and a defence.

**Question:** What policy should the chief executive adopt for the company's patents, and what should the company rely on as its lasting competitive advantage? Give the reasoning and the risks.

## T3 — A supplier's quote for a flight component (rocket start-up, mid-2000s)

A young rocket company is building its first small launch vehicle, funded mainly by its founder with about $100 million. It plans to sell launches for around $6 million to $7 million each, far below established providers, so the cost of every component matters. The company has few staff and no production history.

A recently hired engineer in his twenties, who has not built flight hardware before, is asked to obtain an electromechanical actuator for the vehicle. He does what the industry normally does and asks an established aerospace supplier for a quote. The supplier offers to provide the part for $120,000.

**Question:** What should the chief executive tell the engineer to do, with what budget and expectations? What general rule for dealing with suppliers does your answer imply, and where would that rule not apply?

## N1 — Where can a small software team remove complexity and cost?

A seven-person company sells scheduling and invoicing software to independent physiotherapy clinics in the United States. Some facts:

- 420 paying clinics at an average of $89 a month (about $37,000 monthly recurring revenue). Growth is 2% a month.
- Four engineers. Releases go out every three weeks. The test suite takes 48 minutes. The release process includes a manual sign-off step that a former head of engineering added after an outage two years ago.
- Infrastructure costs $9,800 a month: a Kubernetes cluster running 14 separate services, a managed relational database, a cache, a search cluster and a message queue.
- Third-party services cost $3,100 a month: text messages, video calls, document generation and electronic signatures.
- The product has 31 features. Usage data shows nine are used weekly by more than half of accounts. A custom report builder took five months to build and is used by 6% of accounts. There are three pricing tiers and 11 per-customer feature flags.
- The team handles about two production incidents a week.
- The software stores patient information, so US health-privacy law applies, and two larger customers require an annual security audit.
- On the roadmap: rewriting the reporting module, adding an AI assistant, and buying a test-automation tool for $2,500 a month.

The founders say: "We are spending most of our time and money keeping the thing running. Where could the product's technical complexity and build cost be simplified or removed, and in what order should we do it?"

## N2 — A hardware product that costs too much to make, with a ship date looming

A five-person start-up has designed a portable cold-brew coffee maker with a built-in pump and rechargeable battery. Some facts:

- 2,300 customers pre-ordered at $199 through a crowdfunding campaign. Planned retail price is $249. The campaign page said deliveries would start in five months; that date is now ten weeks away and tooling is not finished.
- The contract manufacturer quotes a landed cost of $171 per unit for a first order of 5,000.
- Breakdown of the quote: custom moulded carafe $14; stainless filter assembly $11; pump module bought from a supplier $22; three circuit boards including Bluetooth $16; battery pack $13; machined aluminium housing $24; packaging $9; other parts $9; assembly and test $21; manufacturer's overhead and margin $17; freight and duties $15.
- The design has 96 parts and 23 screws.
- The Bluetooth app lets users save "brew profiles". In a 60-person beta, 11% were still using the app after two weeks.
- The manufacturer proposes a $180,000 automated assembly fixture that would cut $6 per unit.
- The founder is considering three moves: raising the retail price, paying for the fixture, and announcing a firm new ship date to calm backers.

The founder asks: "I need landed cost under $110 to have a business. Where should I cut, in what order, and what should I tell my backers?"

# Technical Debt

## What is technical debt?

The extra **future** effort, cost or risk caused by a technical decision - or by an improvement we put off. It makes a system harder to maintain or change than it needed to be.

It's not just bad code. Debt can live in architecture, configuration, tests, dependencies, data pipelines and deployment processes.

## Is it debt?

Not every problem is technical debt.

- A bug is a bug
- A new business requirement is just new work
- An old component isn't automatically debt

The test: **does something that exists today make future work harder than it needs to be?** If yes, it's debt.

## Where does it come from?

| Intentional | Unintentional |
|---|---|
| A temporary fix to hit a deadline | We didn't know the technology well enough |
| Ship a minimum version, improve later | We didn't see the design's limits |
| "We'll add the tests later" | Everyone does it differently |

Intentional debt is a choice. Unintentional debt is discovered later. Both are real - but only intentional debt can be written down at the moment you take it on.

### Example ~ the supplier pipeline

- A new supplier's data is needed **urgently**
- Option 1: a pipeline just for this supplier ~ **2 days**
- Option 2: a reusable pipeline for any supplier ~ **5 days**
- The team picks Option 1 and hits the deadline

Was that the wrong choice? Not necessarily. The decision was reasonable **and** it created debt. Then three more suppliers arrive - and each one now needs another separate pipeline to build and maintain.

## The debt metaphor

- **Principal** ~ the effort to fix it properly
- **Interest** ~ what it costs you every week you don't
- **Repayment** ~ spending time to remove or reduce it

The debt itself isn't the problem - the interest is.

### Doing the sums

Duplicated pipeline logic adds **30 minutes** to every change.

- 12 changes a year = **6 hours** of interest a year
- Refactoring it properly = **4 hours** of principal
- It pays for itself after **8 changes**

What if that code only changes once a year? Then the interest is tiny and living with it is perfectly sensible. Interest isn't constant - it depends on how often the system is used and changed.

## Spotting it

Start from **evidence of a problem**, not a hunt for coding mistakes.

| Ask | Evidence |
|---|---|
| Is it hard to change? | One change touches many places |
| Is there avoidable manual work? | The same steps done by hand, every week |
| Is it getting expensive to run? | Duplicated or unnecessary processing |
| Can we change it confidently? | No tests, or the same thing keeps breaking |
| Is the technology still supported? | Support notices, known vulnerabilities |

Evidence comes from monitoring (Day 1), incident records (Day 2), data quality checks (Day 3), version history, tests and dependency lists.

## Prioritising

| | **Low effort** | **High effort** |
|---|---|---|
| **High value** | Quick win - do it | Major work - plan it |
| **Low value** | When it suits | Defer, or accept |

Security, legal and serious operational risks jump the queue. Anything deferred must stay visible and be looked at again when things change.

## Three decisions

- **Fix now** - it can't wait
- **Schedule** - real debt, on the backlog with a date
- **Accept** - we choose to live with it, and write down why

Accepting debt is fine. Accepting it without writing it down is how debt gets inherited. The aim is not zero debt - it's informed decisions that protect the value of the data product.

## Fixing it ~ PDCA again

| | Applied to technical debt |
|---|---|
| **Plan** | What's the debt, what's it costing, what's the benefit of fixing it? |
| **Do** | A proportionate fix - refactor, automate, add tests |
| **Check** | Does it still work? Is the burden actually smaller? |
| **Act** | Adopt it, update the docs, share what you learned |

## Other names for it

We say **technical debt** because it's the term in the KSB (S21). Not everyone thinks it's the right word.

- "Debt" sounds optional - something you can pay off whenever
- It doesn't say how urgent it is, or what it's costing the business

One suggestion: **technical liability** vs **technical asset**. Your workplace may call it something else - "legacy", "the backlog", "the stuff nobody touches".

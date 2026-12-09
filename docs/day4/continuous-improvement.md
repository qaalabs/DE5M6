# Continuous Improvement

How do we make sure a data product **keeps** delivering value?

- Day 1 ~ monitoring and performance
- Day 2 ~ incident response
- Day 3 ~ quality and governance
- Day 4 ~ improving what's already running

A working data product is not a finished one. Business needs, data volumes, technology and priorities all change around it.

## Where this is covered in the KSBs

- **S21** ~ Identify and remediate technical debt, assess for updates and obsolescence as part of continuous improvement
- **K28** ~ Continuous improvement including how to: capture good practice and lessons learned
- **B3** ~ Quality focus that promotes continuous improvement utilising peer review techniques, innovation and creativity to the data system development process to improve processes and address business challenges

### EPA discussion

Explains how they take a quality focussed approach to identify and remediate technical debt and assess for updates and obsolescence within their promotion of continuous improvement, by utilising peer review techniques and capturing good practice, to provide innovation and creativity to the data system development process in order to improve processes and address business challenges. (K28, S21, B3)

## Why improve?

| Driver | Data engineering example |
|---|---|
| Business change | A new data source or a new report |
| Efficiency | Stop processing data nobody uses |
| Reliability | Stop the same pipeline failing every month |
| Quality | More accurate or complete data |
| Cost | Less compute and storage |
| Maintainability | Changes become easier and safer |
| Technology | Replace a dependency that's no longer supported |

## Improvement needs a purpose

- Newer is not automatically better
- A cleverer design is not automatically better
- The benefit has to justify the **effort**, the **cost** and the **risk**

"Because it's the latest version" is not a reason.

## Plan - Do - Check - Act

PDCA is a repeatable loop, not a one-off project.

```mermaid
flowchart LR
    P[Plan] --> D[Do]
    D --> C[Check]
    C --> A[Act]
    A --> P
```

| Stage | Questions |
|---|---|
| **Plan** | What needs improving? Why? How will we know it's better? |
| **Do** | What change will we make? Try it small first |
| **Check** | Did it work? Any side effects? |
| **Act** | Keep it, change it, or share it? |

Plan is where teams most often skip a step. If you don't record a **baseline** - how things are before the change - then in Check you can't prove anything got better.

### Example ~ manual deployment

A team does **5 manual steps** every time it releases a pipeline. It's slow and steps get missed.

- **Plan** ~ write down the steps and how long they take. Success = fewer manual steps, same checks
- **Do** ~ automate the repeatable steps in a test environment
- **Check** ~ less effort? Are the same checks and outputs still there?
- **Act** ~ adopt it, update the instructions, share the pattern. Or refine it and go round again

Automation is only an improvement if it keeps the checks that mattered. An automated deploy that skips them is worse, not better.

## Good practice vs lessons learned

| Good practice | Lessons learned |
|---|---|
| Something shown to work well | An insight from any experience, good or bad |
| What should we **repeat**? | What should we do **differently**? |
| A reusable deployment checklist | "The deploy failed because nobody checked the prerequisite" |

A useful record has: **context**, **evidence**, **outcome**, **recommendation** and an **owner** for any follow-up.

## Where learning lives

- Retrospectives and incident reviews
- Documentation, runbooks, knowledge bases
- Decision records and improvement backlogs
- Peer review
- Templates, standards and automated checks

Writing a lesson down is not the same as acting on it.

# The Debt Budget

You're the **data team**.

Most of your time goes on new work the business has asked for. There's only time to fix **one** debt each round.

- There are **6 rounds**
- Vote **A, B, C or D** to fix that debt
- Or vote **E** ~ fix nothing, ship new features instead
- After each vote, something happens. You won't know what in advance

**You can't fix everything. Fix the one that would hurt most if you left it.**

---

## Round 1 ~ Shortcuts in Daily Work

| | Debt | Cost | Fix |
|---|---|---|---|
| **A** | Priya uploads the sales file by hand every Monday | Stops when she's away | 2 days |
| **B** | The pipeline reads from a folder on Priya's laptop | Fails if her laptop is off | Half a day |
| **C** | The same cleaning code is in three notebooks | Every fix done three times | 3 days |
| **D** | Only Priya understands the revenue SQL | Every question goes to Priya | 1 week |
| **E** | Fix nothing - ship new features | | |

## Round 2 ~ Monitoring and Incidents

| | Debt | Cost | Fix |
|---|---|---|---|
| **A** | Nobody is told when the nightly load fails | Reports show old data | 1 day |
| **B** | The data quality checks are switched off | Bad data reaches reports | 3 days |
| **C** | The incident runbook describes last year's setup | Incidents take longer to fix | 2 days |
| **D** | Every night the pipeline reloads all 5 years of data | 3 hours a run, every run | 1 week |
| **E** | Fix nothing - ship new features | | |

## Round 3 ~ Security and Data Protection

| | Debt | Cost | Fix |
|---|---|---|---|
| **A** | The admin password is written in a shared notebook | 14 people can see it | 1 day |
| **B** | All 14 people on the team are workspace admins | Anyone can delete anything | 2 days |
| **C** | The test copy has real customer names and emails | A data protection risk | 3 days |
| **D** | Backups run nightly but have never been restored | Unknown until you need one | 2 days |
| **E** | Fix nothing - ship new features | | |

## Round 4 ~ Outdated Technology

| | Debt | Cost | Fix |
|---|---|---|---|
| **A** | The pipeline uses a 3-year-old version of pandas | Nothing - it works | 1 week |
| **B** | The supplier's API version 1 is deprecated | Nothing yet - it still works | 1 week |
| **C** | The pipeline runs on Python 3.9 | No more security fixes | 2 weeks |
| **D** | 6 of the 10 nightly reports are never opened | Wasted compute | 1 day |
| **E** | Fix nothing - ship new features | | |

## Round 5 ~ Testing and Review

| | Debt | Cost | Fix |
|---|---|---|---|
| **A** | The transform code has no tests | Users find the mistakes | 1 week |
| **B** | Changes go live without a review | Mistakes reach users | Half a day |
| **C** | Development and live share one workspace | Testing can break live reports | 1 week |
| **D** | Reports hide duplicate rows with DISTINCT | Every new report must do it too | 3 days |
| **E** | Fix nothing - ship new features | | |

## Round 6 ~ Taking On New Debt

*This round is different. There's nothing to fix - you're deciding how to take on new debt.*

A new supplier feed must go live on **Friday**. Automating the load properly takes **one more week**.

| | Option |
|---|---|
| **A** | Delay go-live by a week and do it properly |
| **B** | Go live with a manual daily upload. Write it down: what, cost, owner, review date |
| **C** | Go live with a manual daily upload. Say nothing - we'll sort it |
| **D** | Go live, and promise the Head of Sales it'll be fixed "next sprint" |
| **E** | Go live without the new supplier's data |

---

## Your Own Debt Card

Write **one** debt card from your own work - your workplace, a project, or a lab from any module so far. Copy the template, fill it in, then post it in the WebEx chat.

```text
Name:

Debt:         what it is, in one line
Costs us:     what it costs every week we don't fix it
Fix:          what fixing it would take
Intentional?: chosen on purpose, or found later?
Decision:     fix now / schedule / accept
Why:          one line
```

Stuck? Think about your own work:

- What do you do by hand every week?
- What would stop working if one person was off for two weeks?
- What does everyone know is wrong, but nobody has fixed?
- What are you told not to touch?

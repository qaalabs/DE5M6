# Design an Alert

!!! abstract "K1: Processes to monitor and optimise the performance of the availability, management and performance of data product."

!!! abstract "S18: Develop simple forecasts and monitoring tools to anticipate or respond immediately to outages and incidents."

!!! abstract "S19: Identify and escalate risks with suggested mitigation/resolutions as appropriate."

Monitoring only helps if someone finds out when something goes wrong. Today you have looked at failed and slow runs in the Monitor Hub and at slow queries in Query Insights. Now decide which of those should wake someone up.

This is an individual activity. Spend about 15 minutes designing your alerts, then be ready to share one with the class.


## Step 1: Pick two things to alert on

Choose two things you saw in today's labs, or two things from your own work. For example:

- A dataflow or notebook run that **failed** (Monitor Hub)
- A run that took **much longer than usual** (Monitor Hub - run history)
- A query that is **slow** or runs **far more often** than expected (Query Insights)
- A pipeline that **didn't run at all** when it should have


## Step 2: Design each alert

For each one, answer these questions:

| Question | Think about |
|---|---|
| **What** are you watching? | A run status, a duration, a row count, a query time |
| **When** does it fire? | The threshold - "failed", "over 2x the usual time", "no run by 07:00" |
| **Warning or failure?** | Can it wait until morning, or does someone need to act now? |
| **Who** is told? | The data team, the on-call engineer, the report owners, the users? |
| **How** are they told? | Email, Teams, a ticket, a dashboard - and how quickly? |
| **What do they do first?** | The first check or action when the alert arrives |


## Example

| Question | Answer |
|---|---|
| What | The nightly sales dataflow run status |
| When | The run fails, or hasn't finished by 06:30 |
| Warning or failure | Failure - the sales report is used at 08:00 |
| Who | Data engineer on call, then the sales report owner if it isn't fixed by 07:30 |
| How | Teams message to the on-call engineer straight away |
| First action | Check the run's error in the Monitor Hub and decide: rerun or escalate |


## Step 3: Share

Post **one** of your alerts in the chat, using the six headings above. Your trainer will pick a few to talk through.

!!! tip "Too many alerts is a problem too"
    If everything alerts, people stop reading the alerts. For each one, ask: would I want to be woken up by this?

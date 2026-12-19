# One Laptop AI

**Can a small model on my laptop handle the first draft of a data analysis?**

![A laptop and a cloud connected by a trail of light](assets/local-and-cloud.png)

While building workflows in Dify and n8n, I became curious about the step that sends a request to a model. What would change if I ran that step on my own laptop and asked a cloud model for a second opinion only on difficult tasks?

I want to know **how often I can use an answer without editing it, how much time I spend correcting mistakes and what each usable answer costs**.

> **Current stage** — I’ve built a Python monitor and prepared 40 evaluation tasks and 16 document search questions. The combined monitoring report still needs verification. I haven’t run a model comparison yet. All examples below use synthetic data.

**Contents** · [Research question](#research-question) · [Local, cloud and hybrid](#local-cloud-and-hybrid) · [System monitoring](#system-monitoring) · [Model evaluation](#model-evaluation) · [Data analysis](#data-analysis) · [Document retrieval](#document-retrieval) · [Cost and performance](#cost-and-performance) · [Results](#results) · [Roadmap](#roadmap)

## Research question

Ask an assistant to count paid orders for **every** customer. Here is a miniature example with three fictional customers.

| Customer | Order history | Correct paid count |
| --- | --- | ---: |
| A | Two paid orders | 2 |
| B | One cancelled order | 0 |
| C | No orders | 0 |

A query that returns only A gets the total right. It also makes two customers disappear. Anyone using that report to find customers who have never paid would get the wrong list.

That gives me a concrete way to compare two workflows. **How often can I accept a local draft with selective cloud review, compared with an answer straight from the cloud?** I’ll also run the local model on its own to see what the review adds.

## Local, cloud and hybrid

| Route | How it works | What I’ll watch for |
| --- | --- | --- |
| Local | A model on the laptop handles the task | Errors the reviewer has to correct |
| Cloud | A hosted model gets the same permitted input | Whether the additional cost improves the answer |
| Hybrid | A local draft gets a second opinion under a predefined rule | Extra requests, duplicated errors and review time |

For the hybrid route, the review rule must be fixed before the comparison. A failed completeness check might justify a second opinion. A missing business definition calls for clarification from the person who owns the metric. Only approved synthetic material can go to an external service.

Before comparing the answers, I need to know what was happening on the laptop while it produced them. If a response takes twice as long as the previous one, I want to check whether the processor was throttling.

## System monitoring

A sensor reports 58 °C. Four seconds later it still reports 58 °C. Did the temperature stay constant, or did the sensor stop updating?

A temperature alone cannot answer that question. The monitor compares the source timestamp with the time it checked the reading.

The Python monitor reads the machine once and prints a report. It collects resource data first and then reads one thermal frame. Those readings are close in time, though they are taken sequentially.

| Step | What happens | Why it matters |
| --- | --- | --- |
| 1. Read resources | psutil samples CPU use over half a second, then reads disk space and available physical memory | A disk read failure should leave a valid memory warning intact |
| 2. Read sensors | A Windows adapter reads the existing HWiNFO shared memory in read-only mode | The reader uses sensor values directly when sharing is enabled |
| 3. Validate the frame | Check structure, sensor labels, types, units, required fields and timestamps | Missing data must stay visibly missing |
| 4. Apply the policy | Evaluate the hottest CPU reading, current throttling flags and available memory | Independent evidence can justify stopping a workload |
| 5. Report | Print source status, decision, reasons and missing data | The operator can see both the advice and the evidence behind it |

### What happens when a sensor stops updating?

I can describe a sensor failure precisely without heating a physical machine. Here’s what I expect when the simulator advances its virtual clock while the source timestamp stays fixed.

| Poll time | Source time | Reported temperature | Age | Expected behavior |
| ---: | ---: | ---: | ---: | --- |
| 0 s | 0 s | 58 °C | 0 s | Accept the first frame |
| 2 s | 0 s | 58 °C | 2 s | Same frame, still within the age limit |
| 4 s | 0 s | 58 °C | 4 s | Reject the stale frame and retain STOP for this session |

The simulator’s age limit is three seconds. An identical reading can still be perfectly fresh if its source timestamp advances. Reading an old frame twice adds no evidence that the hardware stayed at that temperature.

**Can I trust the reading?** A fresh, valid sample can be used. An old one is marked stale. Malformed data and an unavailable source get different diagnoses.

**What does the evidence say?** The thermal decision uses the highest of three readings, including the hottest core, and checks current core and package throttling flags. A single active flag is enough to issue STOP under this experiment’s policy.

**Does a valid reading authorize a model run?** Model launch remains blocked. The monitor advises the operator and has no control over running processes.

<details>
<summary>What do the nine simulator scenarios cover?</summary>

All nine scenarios fit into three groups. Normal load, warming, a spike and sustained heat exercise the temperature policy. Active throttling exercises an independent warning. Stale, missing, disconnected and invalid inputs exercise data quality.

</details>

<details>
<summary>How does the adapter read a consistent frame?</summary>

HWiNFO publishes binary sensor records in a named shared-memory region on Windows. The reader checks the header, layout, record lengths and sensor references. It compares two copies of the data and retries a changing frame up to a total of three attempts. Matching copies reduce the risk of catching a partial update. They cannot guarantee an atomic read.

The reader expects a throttling flag for each core listed in the sensor profile. A different sensor layout needs a reviewed profile. A schema validator rejects unknown fields, non-finite numbers and incorrect flag types.

</details>

<details>
<summary>Why use two clocks?</summary>

The source timestamp and the system clock give the age of a frame. A monotonic clock measures how long the read took. The reader compares elapsed time on the two clocks to catch clock changes. It checks duration after the call returns, so it cannot interrupt a blocked call.

</details>

**Current limit.** The simulator remembers earlier frames. A live snapshot has no such history. It can flag current throttling or low memory, but it cannot establish sustained heat, measure a peak between samples or supervise a complete inference session. Continuous observation and a verified stop procedure are prerequisites for the first run.

## Model evaluation

For the SQL example above, I’d check the customer list before looking at the total. Both B and C must appear with zero paid orders. I’d then check the payment filter, the requested columns and sort order. Counting a placeholder row from an outer join can turn a true zero into a one.

Two assistants can return the same number and give very different advice. I score the calculation and the explanation separately, then record whether I would accept the answer without editing it.

### When a correct number hides a bad explanation

> Of 80 orders, 15 were returned. What percentage came back, and why?

| Answer I wrote for illustration | Arithmetic | Evidence | Total |
| --- | ---: | ---: | ---: |
| “18.75%. Customers ordered the wrong size.” | 60 | 0 | **60/100** |
| “18.75%. The counts alone can’t tell us why.” | 60 | 40 | **100/100** |

The first answer invents a reason. I would flag that claim even if the overall score looked high. These are hand-written examples, and the weights belong to this question only.

### How the comparison will work

I prepared 40 tasks in ten categories. Ten are for development and thirty are reserved for comparison. The model receives its task and permitted inputs. The answer key and scoring criteria stay with the evaluator.

1. **Freeze the setup.** Record the task version, model, access method, settings, tool permissions, number of repeats and rules for seeking a review.
2. **Compare the same tasks.** Give each approach the same underlying inputs. Rotate the order where practical. Review answers without model labels where possible.
3. **Score the original answer.** Apply the rubric before any human correction. Record whether the answer was accepted, edited, rejected or interrupted. Keep unsupported claims visible.
4. **Look at disagreement.** Inspect cases where only one approach succeeded. Did it lose a customer, invent a cause, miss an exception or fail to follow a format?

<details>
<summary>See all ten categories and the scoring method</summary>

| Skill | Tasks | Example failure |
| --- | ---: | --- |
| SQL | 6 | Customers without a payment disappear |
| Python | 5 | A function modifies the original input |
| Business analysis | 6 | The denominator changes without explanation |
| Mathematics | 4 | Conversion rates ignore channel sizes |
| Logic | 3 | A necessary condition is treated as sufficient |
| Language and editing | 3 | A rewrite changes the meaning |
| Instructions | 3 | Extra prose breaks a requested format |
| Missing data | 3 | The answer assumes a baseline |
| Source fidelity | 3 | A quotation has no source |
| Tables | 4 | Missing groups vanish from totals |

Each criterion earns its full weight or zero. Each task is worth 100 points. Average repeated answers for the same task first, then average tasks within a category. Give categories equal weight. Report development and held-out scores separately. An interrupted run gets a coverage report and partial results only.

</details>

These 40 tasks form a pilot. A handful of examples in one category cannot establish a general ranking of models. I’ll report counts and paired differences first. If the sample grows, I’ll estimate uncertainty while keeping related questions and repeats together. I’ll exclude tasks used for tuning and replace any held-out items exposed by public examples before the comparison.

## Data analysis

### One shop, two return rates

Imagine a store manager and a finance analyst asking “What’s our return rate?” The manager wants to know how often an order comes back. The analyst wants to know how much order value came back.

Here’s the complete breakdown for a **separate, synthetic twelve-order example**. Each order has one final status. Amounts are in the same currency and returns are positive.

| Final status | Orders | Value |
| --- | ---: | ---: |
| Paid | 8 | 500 |
| Returned | 2 | 80 |
| Cancelled | 2 | 120 |
| **All orders** | **12** | **700** |

In this example, completed orders include paid and returned orders. Cancelled orders never enter either denominator.

| Decision | Calculation | Result |
| --- | --- | ---: |
| Plan how many returns the team may handle | 2 returned orders / 10 completed orders | **20.00%** |
| Estimate the share of completed order value returned | 80 returned / 580 completed | **13.79%** |

The average returned order was worth 40, compared with 62.50 for an order that stayed paid. Smaller returns explain why the value share falls below the order share. Nothing in these rows tells us why customers returned their purchases.

> By order count, the return rate was 20%. By order value, it was 13.79%. Both figures exclude cancellations. Which one do you want to track?

For an operations report, I’d lead with the count rate. For a finance report, I’d lead with value. If an assistant quietly chose one and called it *the* return rate, I’d flag the answer even if the arithmetic checked out.

<details>
<summary>When would I change this definition?</summary>

- A partial refund needs a refund amount. An order status alone is insufficient.
- A question about returns processed in March requires a return date. The order date answers a different question.
- A period with no completed orders has an undefined rate. A failed data read also needs an explicit warning.
- A join that duplicates a transaction can change the result. Check the order key before and after joining.

</details>

## Document retrieval

A synthetic policy puts its standard return window on page two and an exception for personalized items on page three. The question asks for both. Suppose the first three results contain page two and two unrelated passages.

| Measure | Result in this example | Interpretation |
| --- | ---: | --- |
| Hit@3 | 1 | At least one required section appeared |
| Recall@3 | 50% | Only one of two required sections appeared |

I’ll run this exercise separately from the 40 tasks. It contains 14 sections and 16 questions. Thirteen have evidence in the permitted sources. In three cases, the correct response is to acknowledge a gap. I’ll measure these separately and check whether the cited passage actually supports each claim.

For questions with evidence, I’ll average Hit@3 across questions to find how often the first three results contain at least one required section. Mean Recall@3 tells me what share of the required sections I found per question, on average. Missing the exception here could lead an assistant to approve an ineligible return.

## Cost and performance

Suppose a local draft cuts the API bill but takes longer to correct. I want to know how much extra work that creates before deciding which route to use.

A single question can generate a first draft, a retry and a review. I’ll record all three calls and charge the task once for human review. Otherwise, joining a task to three calls would accidentally triple the human time.

| Record | What it captures |
| --- | --- |
| Experiment | Model versions, task list, configuration and pricing basis |
| Task | Outcome, original score, elapsed time, review time, edits and energy if measurable |
| Call | Provider, model location, purpose, token counts, first-token latency and variable charge |

I’ve drafted this data model for SQLite. It has no experimental results yet.

### A worked example with invented prices

Imagine ten tasks with **USD 1.20 in usage charges** across all attempts. Six answers need no edits, two are usable after editing and two are rejected. Review and correction take 24 minutes in total.

| Question | Calculation | Answer |
| --- | --- | ---: |
| What did each assigned task cost in usage fees? | USD 1.20 / 10 | USD 0.12 |
| What did each answer accepted unchanged cost? | USD 1.20 / 6 | USD 0.20 |
| What did each usable answer cost in usage fees? | USD 1.20 / 8 | USD 0.15 |
| How much human work did each usable answer require? | 24 minutes / 8 | 3 minutes |

All attempts stay in the numerator, including failures. A route with zero usable answers has no defined cost per usable answer.

### When would the setup pay for itself?

I’ll compare quality first, then show cash costs and human time side by side. I’ll include electricity when measured, separate setup from repeat use and distinguish a fixed subscription from metered API spending. A lower token count may leave the monthly bill unchanged.

If a new machine is purchased specifically for this work, divide that extra investment by positive monthly savings to estimate the payback period. Vary task volume, review time, API prices and the fraction of requests escalated. If the result changes under a small change in assumptions, that uncertainty belongs in the recommendation.

## Results

I have no measured model scores, latency figures or savings to report yet. For each route I’ll publish the number of tasks attempted, answers accepted unchanged, answers edited, rejections and interruptions. Alongside those counts I’ll show time to first token, total elapsed time, human review time and cost per usable answer.

The most useful cases to inspect will be the disagreements. If a second opinion restores the two missing customers, how often does it also introduce a new error?

## Roadmap

1. **Verify the monitor.** Check the combined report against known scenarios and live readings. Confirm continuous observation and a reliable way to stop the workload.
2. **Run a small CPU-only pilot.** Use development tasks to record response times, memory use and the effort needed to correct answers.
3. **Freeze the comparison.** Fix model versions, prompts, routing rules and scoring criteria. Compare all three routes on the same held-out tasks.
4. **Publish the trade-offs.** Show which tasks I’d keep local, which I’d send for review and where the evidence is still too thin to decide.

---

The implementation, full task bank and raw logs stay private. I use OpenAI Codex for development and editing.

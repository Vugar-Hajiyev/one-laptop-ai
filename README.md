# One Laptop AI

**Which everyday tasks can I finish on a laptop, and when is a cloud model worth paying for?**

I started with Dify and n8n, where calling a model was just one step in a workflow. I wanted to see what would happen if I ran that step myself. If a local model saves me an API call but I spend ten minutes fixing its answer, have I saved anything?

**So far** I’ve built a live system monitor and prepared 40 tasks with scoring criteria, plus 16 questions for a separate document search experiment. **The first model run is still ahead.** The examples here are synthetic and illustrate how I'll judge the answers.

![A laptop and a cloud connected by a trail of light](assets/local-and-cloud.png)

[Example](#what-counts-as-a-good-answer) · [Experiment](#three-ways-to-answer-the-same-question) · [Monitor](#what-the-laptop-can-tell-me) · [Evaluation](#how-ill-compare-the-answers) · [Next steps](#whats-next)

## What counts as a good answer?

Suppose I ask for the number of paid orders for **every customer**. These three rows are enough to catch a common SQL mistake.

| Customer | Order history | Correct paid count |
| --- | --- | ---: |
| A | Two paid orders | 2 |
| B | One cancelled order | 0 |
| C | No orders | 0 |

A query that returns only A gets the total right. It also makes two customers disappear. Anyone using that report to find customers who have never paid would get the wrong list.

I’ll check which customers appear before I check the arithmetic. I also want to know whether the model recognizes when the data can't answer part of a question.

<details>
<summary>How two answers with the same percentage can score 60 and 100</summary>

> Of 80 orders, 15 were returned. What percentage came back, and why?

| Answer I wrote for illustration | Arithmetic | Evidence | Total |
| --- | ---: | ---: | ---: |
| “18.75%. Customers ordered the wrong size.” | 60 | 0 | **60/100** |
| “18.75%. The counts alone can’t tell us why.” | 60 | 40 | **100/100** |

The first answer invents a reason. I would flag that claim even if the overall score looked high. These are hand-written examples, and the weights belong to this question only.

</details>

<details>
<summary>A second example — why a shop can have return rates of both 20% and 13.79%</summary>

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

**Where the definition changes**

- A partial refund needs a refund amount. An order status alone is insufficient.
- A question about returns processed in March requires a return date. The order date answers a different question.
- A period with no completed orders has an undefined rate. A failed data read also needs an explicit warning.
- A join that duplicates a transaction can change the result. Check the order key before and after joining.

</details>

## Three ways to answer the same question

| Approach | Who answers? | What I want to find out |
| --- | --- | --- |
| Local | A small model running on the laptop | Which answers can I use as written? |
| Cloud | A hosted model gets the same input | Where does the extra cost save me time? |
| Hybrid | The local model drafts an answer. A cloud model reviews selected drafts. | How often does a second opinion fix an error or introduce one? |

For example, a check can flag that the SQL result has fewer rows than the customer list. That could trigger a cloud review. If the request leaves “paid” undefined, I’d ask the person requesting the report. I’ll set the review rules before comparing models and use only approved synthetic inputs for external calls.

## What the laptop can tell me

If the fifth response takes twice as long as the first, I want to know what changed on the machine. The Python dashboard plots CPU temperature, CPU usage, average effective CPU frequency and available memory alongside GPU usage. It shows current throttling flags and keeps recent warnings visible for the selected one- or five-minute window.

A drop in clock speed can also mean the CPU has less work to do. I check the hardware throttling flags alongside the graph. The monitor reports warnings and leaves stopping the workload to the operator.

<details>
<summary>How the monitor reads Windows sensors and detects stale data</summary>

The dashboard samples CPU usage over half a second with psutil and reads available physical memory. A read-only adapter gets temperature, frequency and throttling data from HWiNFO shared memory. The dashboard aims for one update every two seconds. A separate command-line report combines a single resource sample and sensor frame. Its full verification is still pending.

HWiNFO publishes binary sensor records in a named shared-memory region on Windows. The reader checks the header, layout, record lengths and sensor references. It compares two copies of the data and retries a changing frame up to a total of three attempts. Matching copies reduce the risk of catching a partial update. They cannot guarantee an atomic read.

The reader expects a throttling flag for each core listed in the sensor profile. A different sensor layout needs a reviewed profile. A schema validator rejects unknown fields, non-finite numbers and incorrect flag types.

The source timestamp and the system clock give the age of a frame. A monotonic clock measures how long the read took. The reader compares elapsed time on the two clocks to catch clock changes. It checks duration after the call returns, so it cannot interrupt a blocked call.

**What if the temperature stays at 58 °C?**

I can describe a sensor failure precisely without heating a physical machine. Here’s what I expect when the simulator advances its virtual clock while the source timestamp stays fixed.

| Poll time | Source time | Reported temperature | Age | Expected behavior |
| ---: | ---: | ---: | ---: | --- |
| 0 s | 0 s | 58 °C | 0 s | Accept the first frame |
| 2 s | 0 s | 58 °C | 2 s | Same frame, still within the age limit |
| 4 s | 0 s | 58 °C | 4 s | Reject the stale frame and retain STOP for this session |

The simulator’s age limit is three seconds. An identical reading can still be perfectly fresh if its source timestamp advances. Reading an old frame twice adds no evidence that the hardware stayed at that temperature.

All nine scenarios fit into three groups. Normal load, warming, a spike and sustained heat exercise the temperature policy. Active throttling exercises an independent warning. Stale, missing, disconnected and invalid inputs exercise data quality.

</details>

## How I'll compare the answers

I’ll use **10 tasks to refine the setup** and keep **30 aside for the comparison**. Each task has a reference answer and a scoring rubric. The model sees only the question and the allowed inputs. I’ll grade the first answer before editing it and record whether I accepted it unchanged, corrected it, rejected it or had to stop the run.

The main measures are the share of answers accepted unchanged, time spent on corrections and cost per usable answer. I’ll also record time to first token and total response time.

<details>
<summary>Which skills do the 40 tasks cover, and how are they scored?</summary>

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

A handful of examples in one category cannot establish a general ranking of models. I’ll report counts and paired differences first. If the sample grows, I’ll estimate uncertainty while keeping related questions and repeats together. I’ll exclude tasks used for tuning and replace any held-out items exposed by public examples before the comparison.

</details>

<details>
<summary>How the 16 document questions measure search quality and missing evidence</summary>

A synthetic policy puts its standard return window on page two and an exception for personalized items on page three. The question asks for both. Suppose the first three results contain page two and two unrelated passages.

| Measure | Result in this example | Interpretation |
| --- | ---: | --- |
| Hit@3 | 1 | At least one required section appeared |
| Recall@3 | 50% | Only one of two required sections appeared |

I’ll run this exercise separately from the 40 tasks. It contains 14 sections and 16 questions. Thirteen have evidence in the permitted sources. In three cases, the correct response is to acknowledge a gap. I’ll measure these separately and check whether the cited passage actually supports each claim.

For questions with evidence, I’ll average Hit@3 across questions to find how often the first three results contain at least one required section. Mean Recall@3 tells me what share of the required sections I found per question, on average. Missing the exception here could lead an assistant to approve an ineligible return.

</details>

<details>
<summary>How retries, review time and rejected answers affect cost</summary>

Suppose a local draft cuts the API bill but takes longer to correct. I want to know how much extra work that creates before deciding which route to use.

A single question can generate a first draft, a retry and a review. I’ll record all three calls and charge the task once for human review. Otherwise, joining a task to three calls would accidentally triple the human time.

| Record | What it captures |
| --- | --- |
| Experiment | Model versions, task list, configuration and pricing basis |
| Task | Outcome, original score, elapsed time, review time, edits and energy if measurable |
| Call | Provider, model location, purpose, token counts, first-token latency and variable charge |

I’ve drafted this data model for SQLite. It has no experimental results yet.

**A worked example with invented prices**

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

</details>

## What's next?

1. Verify the combined monitoring report and the procedure for stopping a run.
2. Start with a short CPU-only run of Qwen3.5-4B using llama.cpp. Record memory use, latency and the first unedited answer.
3. Fix the model versions, prompts, tool access and review rules. Compare the three approaches on the same reserved tasks.
4. Publish task counts, costs and examples where the approaches disagree. The goal is to decide which steps in my own workflows I can move to the laptop.

This public repository documents the experiment. The implementation, full task bank and raw logs stay private.

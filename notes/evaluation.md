[One Laptop AI](../README.md) / Model quality

# What makes an answer usable?

Two assistants can return the same number and give very different advice. I score the calculation and the explanation separately, then record whether I would accept the answer without editing it.

## A worked example

> A shop recorded 80 orders and 15 returns. What percentage came back, and why?

| Answer I wrote for illustration | Arithmetic | Evidence | Total |
| --- | ---: | ---: | ---: |
| “18.75%. Customers ordered the wrong size.” | 60 | 0 | **60/100** |
| “18.75%. The counts alone can’t tell us why.” | 60 | 40 | **100/100** |

The first answer invents a reason. I would flag that claim even if the overall score looked high. These are hand-written examples, and the weights belong to this question only.

The [customer example on the front page](../README.md) needs a different rubric. For that type of SQL task I check whether all customers survive the join, whether only paid orders are counted and whether the requested columns and ordering are correct. Counting a placeholder row from an outer join can turn a true zero into a one.

## How the comparison will work

I prepared 40 tasks in ten categories. Ten are for development and thirty are reserved for comparison. The candidate receives its task and permitted inputs. The answer key and scoring criteria stay with the evaluator.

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

## A separate exercise for document search

A synthetic policy puts its standard return window on page two and an exception for personalized items on page three. The question asks for both. Suppose the first three results contain page two and two unrelated passages.

| Measure | Result in this example | Interpretation |
| --- | ---: | --- |
| Hit@3 | 1 | At least one required section appeared |
| Recall@3 | 50% | Only one of two required sections appeared |

The search exercise contains 14 sections and 16 questions. Thirteen have evidence in the permitted sources. In three cases, the correct response is to acknowledge a gap. I’ll measure these separately and check whether the cited passage actually supports each claim.

## What the evidence can support

These 40 tasks form a pilot. A handful of examples in one category cannot establish a general ranking of models. I’ll report counts and paired differences first. If the sample grows, I’ll estimate uncertainty while keeping related questions and repeats together. Any question used for tuning will be retired from independent evaluation.

[Next · What does a usable answer cost? →](cost.md)

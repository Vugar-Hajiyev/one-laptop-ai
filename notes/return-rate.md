[One Laptop AI](../README.md) / Analytics

# One shop, two return rates

Imagine a store manager and a finance analyst asking “What’s our return rate?” The manager wants to know how often an order comes back. The analyst wants to know how much order value came back.

Here’s the complete breakdown for a **separate, synthetic twelve-order example**. Each order has one final status. Amounts are in the same currency and returns are positive.

| Final status | Orders | Value |
| --- | ---: | ---: |
| Paid | 8 | 500 |
| Returned | 2 | 80 |
| Cancelled | 2 | 120 |
| **All orders** | **12** | **700** |

## The denominator changes the answer

In this example, completed orders include paid and returned orders. Cancelled orders never enter either denominator.

| Decision | Calculation | Result |
| --- | --- | ---: |
| Plan how many returns the team may handle | 2 returned orders / 10 completed orders | **20.00%** |
| Estimate the share of completed order value returned | 80 returned / 580 completed | **13.79%** |

The average returned order was worth 40, compared with 62.50 for an order that stayed paid. Smaller returns explain why the value share falls below the order share. Nothing in these rows tells us why customers returned their purchases.

## What I’d accept from an assistant

> By order count, the return rate was 20%. By order value, it was 13.79%. Both figures exclude cancellations. Which one do you want to track?

For an operations report, I’d lead with the count rate. For a finance report, I’d lead with value. If an assistant quietly chose one and called it *the* return rate, I’d flag the answer even if the arithmetic checked out.

## Where this definition breaks

- A partial refund needs a refund amount. An order status alone is insufficient.
- A question about returns processed in March requires a return date. The order date answers a different question.
- A period with no completed orders has an undefined rate. A failed data read also needs an explicit warning.
- A join that duplicates a transaction can change the result. Check the order key before and after joining.

These calculations are hand references for the evaluation design. [See how the comparison will work →](evaluation.md)

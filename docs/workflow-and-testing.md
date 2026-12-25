# Procurement Workflow and Testing

## Business Problem

Manual purchase requests can make it difficult to track
approval decisions and monitor requested spending.

This prototype centralises purchase requests and automates
the approval process.

## Automated Workflow

1. A user submits a purchase request through Power Apps.
2. Microsoft Lists stores the request.
3. Power Automate detects the new record.
4. The approval action sends a request to the approver.
5. The condition checks whether the outcome is Approve.
6. The workflow updates the status to Approved or Rejected.
7. The decision date is recorded using utcNow().
8. Power BI displays the updated information after refresh.

## Decision Logic

| Approval outcome | Updated status |
|---|---|
| Approve | Approved |
| Reject | Rejected |

## Functional Test Cases

| Test | Expected result | Result |
|---|---|---|
| Submit purchase request | Record appears in Microsoft Lists | Pass |
| Approve request | Status becomes Approved | Pass |
| Reject request | Status becomes Rejected | Pass |
| Record decision date | DecisionDate is populated | Pass |
| Calculate request total | Quantity multiplied by UnitPrice | Pass |
| Display status distribution | 2 approved, 1 rejected, 1 pending | Pass |
| Calculate requested spend | S$10,500 across four records | Pass |

## Power Fx Calculation

The Power Apps form calculates the request amount using
the quantity and unit price inputs.

Example formula using the generated input control names.

```powerfx
If(
    IsBlank(DataCardValue5.Text) || IsBlank(DataCardValue6.Text),
    "Total Amount: S$ 0.00",
    IfError(
        "Total Amount: S$ " &
        Text(
            Value(DataCardValue5.Text) * Value(DataCardValue6.Text),
            "#,##0.00"
        ),
        "Enter valid numbers"
    )
)

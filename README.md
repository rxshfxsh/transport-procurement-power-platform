# Transport Procurement Portal

A Microsoft Power Platform prototype for managing transport
purchase requests, automating approval decisions and analysing
requested procurement spending.

## Project Overview

This project demonstrates how low-code tools can streamline
procurement operations in a hypothetical public transport
organisation.

The solution allows users to submit purchase requests, route
them for approval and monitor request statuses and spending.

## Technologies Used

| Technology | Purpose |
|---|---|
| Power Apps | Purchase request interface |
| Power Automate | Approval workflow and status updates |
| Power BI | Procurement analytics and reporting |
| SharePoint / Microsoft Lists | Purchase request data storage |
| DAX | Requested spending calculations |
| Power Fx | Real-time total amount calculation |

## Key Features

### 1. Power Apps

- Create and view purchase requests.
- Capture department, category, quantity and unit price.
- Calculate the total request amount automatically.
- Store request records in Microsoft Lists.

![Power Apps Portal](power-apps-portal.png)

### 2. Power Automate

- Trigger a workflow when a purchase request is created.
- Send the request for approval.
- Update the request status to Approved or Rejected.
- Record the decision date.

![Power Automate Approval](power-automate-approval.png)

### 3. Power BI

- Display purchase request details.
- Visualise approval statuses.
- Calculate total requested spending using DAX.
- Provide an overview of procurement activity.

![Power BI Dashboard](power-bi-procurement-dashboard.png)

## Solution Architecture

1. A user submits a purchase request through Power Apps.
2. The request is stored in Microsoft Lists.
3. Power Automate initiates an approval.
4. The approval outcome and decision date are saved.
5. Power BI reports on the data after refresh.

## DAX Calculation

```dax
Total Requested Spend =
SUMX(
    'table',
    'table'[Quantity] * 'table'[UnitPrice]
)
```

This measure calculates the value of each request and sums
the results across the selected records.

## Test Results

The prototype was tested using fictional purchase requests.

| Status | Number of Requests |
|---|---:|
| Approved | 2 |
| Rejected | 1 |
| Pending | 1 |

Total requested spend across all four records was S$10,500.

## Skills Demonstrated

- Procurement process digitalisation
- Low-code application development
- Workflow automation
- Business process design
- Data analysis and visualisation
- DAX and Power Fx
- Functional testing

## Future Improvements

- Add approval thresholds based on request value.
- Introduce department-level spending analysis.
- Add stronger input validation.
- Explore SAP procurement integration.

## Disclaimer

This is an independent portfolio prototype using fictional
procurement data. It is not affiliated with SMRT or SAP.

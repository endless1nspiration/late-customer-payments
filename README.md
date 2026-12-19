<p align="center"><img src="dashboard/banner.svg" alt="Late Customer Payments banner" width="100%"></p>

# Tracking Late Customer Payments with SQL

![SQL](https://img.shields.io/badge/SQL-Azure-00E5FF?style=for-the-badge&labelColor=0B0618) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-FF2D95?style=for-the-badge&labelColor=0B0618) ![Power Automate](https://img.shields.io/badge/Power%20Automate-Reminders-00E5FF?style=for-the-badge&labelColor=0B0618)

An accounts receivable project that finds which customers are paying late, how much is overdue, and how long it has been sitting there.

### 🎬 Watch the demo

It walks through the SQL, the Power BI dashboard and the Power Automate flow.

https://github.com/user-attachments/assets/c3349326-911b-4401-bd19-93345c6c18fd

## What I did

I cleaned the invoice and payment data in SQL (duplicates, missing due dates, orphan payments, overpayments and messy region names) and calculated each invoice's outstanding balance. Then I grouped the unpaid invoices into aging buckets (Current, 1–30, 31–60, 61–90, 90+ days) and totaled them by customer. I built a two page Power BI dashboard so a manager can see where the money is stuck and who to call first. Last, I set up a Power Automate flow that sends a reminder email every Monday for the customers flagged for follow up.

The data is practice sample data, not real company data. It has 3 tables with 60 customers, 2,076 invoices and 1,861 payments. All the "days late" numbers are counted as of November 30, 2026.

![Dashboard front page](dashboard/dashboard%20front%20page.png)

## What I found

- Customers owe about $804K across 398 unpaid invoices, and all 60 customers have at least one.
- About $136K of that is more than 90 days late.
- C021 owes the most at $42,974 across 17 invoices.
- C001 owes $21,617 but is only 9 days late, so owing a lot doesn't always mean paying late.
- The data checks found 6 duplicate invoices, 8 invoices with no due date, 4 payments tied to invoice IDs that don't exist and 3 invoices that were overpaid.
- Two customers (C007 and C033) had their region typed in lowercase. A normal GROUP BY hid it because SQL Server ignores capitalization by default, so I used a case sensitive check to catch it.

## Who to call first

Page 2 plots every customer by how much they owe and how late their oldest invoice is. The ones in the top right are the first calls to make.

![Dashboard second page](dashboard/dashboard%20second%20page.png)

## What I'd do next

If this were real company data, here's what I would recommend to the collections team.

- Call C021 and C058 first since they owe the most and sit in the top right of the chart.
- Go after the $136K that's more than 90 days late before it gets harder to collect.
- Fix the 8 invoices with no due date so they show up in the aging report.
- Clean up the region names where they're entered so reports by region come out right.

## Automatic reminders

Every Monday at 10 AM, a Power Automate flow reads the customer totals from Excel in OneDrive. It picks the customers marked "Yes" in the send_reminder column and sends a reminder email for each one, up to 5 per run. For testing, the emails go to my own inbox instead of real customers.

<img width="1676" height="1318" alt="Screenshot 2026-12-19 at 4 50 12 AM" src="https://github.com/user-attachments/assets/deca573c-575f-4133-a8ad-326bb30116d9" />

Here's what the reminders look like when they land in Outlook.

<img width="2468" height="639" alt="Screenshot 2026-12-19 at 4 51 16 AM" src="https://github.com/user-attachments/assets/6945a119-25bf-4160-89da-710b0bb6a194" />

## Files

- `01_data_checks.sql` checks the data for problems before any math
- `02_outstanding_balance.sql` builds the balances, days late, aging buckets and customer totals one step at a time
- `dashboard/` has screenshots and a PDF export of the Power BI report

## How it's set up

The data lives in an Azure SQL Database on Microsoft Azure. I write and run all queries in VS Code with the SQL Server (mssql) extension. I saved the query results to Excel in OneDrive and built the dashboard in the Power BI web app. The reminder flow runs in Power Automate with the Excel Online connector.

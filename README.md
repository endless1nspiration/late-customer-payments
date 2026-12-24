<p align="center"><img src="dashboard/banner.svg" alt="Unpaid Invoice Tracker banner" width="100%"></p>

<img width="1280" height="357" alt="bars" src="https://github.com/user-attachments/assets/5d7fa9cc-4b05-4e87-81fc-f4ee63338faa" />


# Unpaid Invoice Tracker

![SQL](https://img.shields.io/badge/SQL-Azure-28AA96?style=for-the-badge&labelColor=070201) ![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-C81E3C?style=for-the-badge&labelColor=070201) ![Power Automate](https://img.shields.io/badge/Power%20Automate-Reminders-28AA96?style=for-the-badge&labelColor=070201)

**Project 2 of 2** · My own data in Azure SQL · Previous: [← Inflation and Interest Rates Dashboard](https://github.com/endless1nspiration/inflation-and-interest-rates)

I wanted to find out which customers are paying late, how much they owe, and how long that money has been waiting.

### 🎬 Watch the demo

It walks through the whole project, from the SQL query and the Excel cleanup to the Power BI dashboard, the Power Automate flow and the emails it sends.

https://github.com/user-attachments/assets/fba8a4eb-3347-4c73-83b1-4b47b17ed90c



## What I did

I started in SQL by cleaning up the invoice and payment data. I looked for duplicate invoices and missing due dates. I also caught payments that didn't match any invoice and a few areas that were spelled two different ways. Once the data was clean I worked out how much was still owed on each invoice. Next I grouped the unpaid invoices by how many days late they were and added up what each customer owes. From there I built a two-page Power BI dashboard so a manager can quickly see where the money is stuck and who to call first. Finally I set up a Power Automate flow that sends a reminder email every Monday to the customers who need a follow-up.

All of this came from 3 tables holding 60 customers, 2,076 invoices and 1,861 payments.

![Dashboard front page](dashboard/dashboard%20front%20page.png)

## What I found

- Customers owe about $804K across 398 unpaid invoices, and all 60 customers have at least one.
- About $136K of that is more than 90 days late.
- C021 owes the most at $42,974 across 17 invoices.
- C001 owes $21,617 but is only 9 days late, so owing a lot doesn't always mean paying late.
- The data checks found 6 duplicate invoices, 8 invoices with no due date, 4 payments tied to invoice IDs that don't exist and 3 invoices that were overpaid.
- Two customers had their area typed in lowercase. It was easy to miss, so I wrote an extra check to catch it.

## Who to call first

The second page of the dashboard plots every customer by how much they owe and how late their oldest invoice is. The ones in the top right are the first calls to make.

![Dashboard second page](dashboard/dashboard%20second%20page.png)

## What I'd do next

If this were real company data, here's what I would recommend to the collections team.

- Call C021 and C058 first since they owe the most and sit in the top right of the chart.
- Go after the $136K that's more than 90 days late before it gets harder to collect.
- Fix the 8 invoices with no due date so they show up in the late totals.
- Clean up the area names where they're entered so reports by area come out right.

## Automatic reminders

To keep those follow-ups from slipping, I set up a Power Automate flow that runs every Monday at 10 AM. It reads the customer totals from Excel in OneDrive, picks the customers marked "Yes" in the send_reminder column and sends each one a reminder email, up to 5 per run. For testing, the emails go to my own inbox instead of real customers.

<img width="1676" height="1318" alt="Power Automate reminder flow" src="https://github.com/user-attachments/assets/deca573c-575f-4133-a8ad-326bb30116d9" />

Here's what the reminders look like when they land in Outlook.

<img width="2468" height="639" alt="Reminder emails in Outlook" src="https://github.com/user-attachments/assets/6945a119-25bf-4160-89da-710b0bb6a194" />

After that, two emails get sent to the owner. One sums up who was reminded, and the other shows who is more than 90 days late.

## Files

- `01_data_checks.sql` checks the data for problems before any math.
- `02_outstanding_balance.sql` builds the balances, days late and customer totals one step at a time.
- `dashboard/` has screenshots and a PDF export of the Power BI report.

## How it's set up

The data was stored in an Azure SQL Database. I wrote and ran all of the queries in VS Code with the SQL Server extension. I saved the query results to Excel in OneDrive and built the dashboard in the Power BI web app. The reminder flow was built in Power Automate with the Excel Online connector.

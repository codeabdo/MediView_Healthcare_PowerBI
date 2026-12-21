# MediView: Healthcare Operations and Revenue Report (Power BI)

A two-page Power BI report over a healthcare operations dataset: appointments, revenue, collections, patient retention and no-shows across three branches. My work on this project was the DAX measures and the report build; the data and the data model are a teammate's.

![Billing, patients and visit profile](images/mediview-billing.jpg)

## What the report shows

Page 1, billing, patients and visit profile: total revenue $551.2K, collection rate 31.5%, patient retention 36.4%, average bill $3K, 33 active patients and 12 repeat patients. Revenue by payment status, treatment type and payment method; patients by age group and insurance provider; visits by reason for visit.

Page 2, healthcare operations and revenue: 200 appointments, completion rate 23.00%, cancellation rate 25.50%, no-show rate 26.00%. Appointments by status, doctor, branch and day of week; revenue by month and by specialization; top doctors by revenue and a filter panel for status, specialization and branch.

![Healthcare operations and revenue](images/mediview-operations.jpg)

## What I built

- The DAX measures behind the reported figures: total revenue, average bill, collection rate, patient retention, and the completion, cancellation and no-show rates.
- The report itself: both pages, the visuals, the page filter panel and the layout.

## What I did not build

The dataset and the data model are a teammate's work. The SQL star schema (fact and dimension tables) and the Power BI data model were built by them, and neither is included here. This repository covers the DAX and the report only, and the .pbix file is not part of it.

## Reading the rates

Completion, cancellation and no-show add up to 74.5% of appointments. The remainder are scheduled appointments, which the status legend on page 2 lists alongside the other three.

## Files

- `images/mediview-billing.jpg`: page 1
- `images/mediview-operations.jpg`: page 2

## Tools

Power BI, DAX

## Author

**Abdelrahman Magdy** [LinkedIn](https://www.linkedin.com/in/abdelrahman-magdy-dev/) · [GitHub](https://github.com/codeabdo)

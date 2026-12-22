# Preventive Maintenance Tracker — Microsoft Power Platform

A low-code preventive-maintenance work-order tracker built on the Microsoft Power Platform. It replaces a manual spreadsheet workflow with a Power Apps app, an automated Power Automate email flow, and a Power BI dashboard, over a SharePoint list of work orders.

Portfolio project built on sample data of 914 work orders — no real or production data.

## Stack
- Power Apps canvas app — work-order interface
- Power Automate — scheduled email notifications
- Power BI with DAX — compliance and backlog dashboard
- SharePoint — data source for the work-order list
- Microsoft 365 integration

## What it does
- Power Apps screen — lists open preventive-maintenance work orders, flags overdue items in red, and lets a user mark work complete, writing the update back to the SharePoint list.
- Power Automate flow — emails the planner a daily summary of overdue work orders, replacing a manual tracking step.
- Power BI dashboard with DAX measures — compliance rate, overdue backlog by station, and planned versus forced outage hours, for data-driven decisions.

## Architecture
SharePoint list of work orders is the single data source.
- Power Apps reads and updates it: view and complete work orders, with write-back.
- Power Automate sends a daily overdue-work email to the planner.
- Power BI with DAX reports compliance, backlog by station, and outage hours.

## Data
Sample dataset of 914 work orders. No real, confidential, or production data is used.

## Screenshots
Add screenshots of the Power Apps screen, the Power Automate flow, and the Power BI dashboard here.

## Author
Sneha Gunturu
Portfolio: https://snehachowdary56.github.io
LinkedIn: https://www.linkedin.com/in/sneha-gunturu-a30117258

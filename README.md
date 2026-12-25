# Ringgit Budget

Mobile-first, RM budgeting web app inspired by common budgeting workflows. No dependencies or build step.

## Deploy
Upload the contents of this folder to a GitHub repository. Import it into Vercel, choose Other as framework, leave build command empty and deploy. `index.html` is the entry point.

## Features
Monthly income/expenses, editable transactions, wallet balances and transfers, custom categories, monthly category limits, savings goals, recurring weekly/monthly schedules (generate due entries manually in Reports), equal split bills and settlement tracking, category reports, CSV export and JSON backup/restore.

Data is stored in browser localStorage, not on Vercel. Back up regularly. No account login, cloud sync, shared multi-user budgets, bank connection, push notifications, or native app features. Split records do not automatically create wallet transactions. No bank credentials are collected. Use on HTTPS (Vercel) for browser UUID support. Backups contain financial data; store privately.

This is a standalone version; previous app data is not automatically migrated. Export and retain your old backup before switching.

# Harborview Credit Union (educational prototype)

A fictional mobile banking web app in plain HTML, CSS and JavaScript. The whole app is one file, `index.html`, so nothing can fail to load.

## Test member
- Email: demo@harborview.test
- Password: Harbor123!

## Deploy to Vercel
1. Put `index.html` and `vercel.json` at the root of a GitHub repo (no extra folder around them).
2. On vercel.com: Add New, Project, import the repo.
3. Framework Preset: Other. Leave Build Command, Output Directory and Root Directory empty. Deploy.

Or with the CLI: `vercel --prod` from this folder.

## Privacy
No data is collected. There are no accounts, cookies, local storage, analytics or network requests. Everything lives in memory and resets on refresh.

## Features
Sign in, three-card swipe (balances, savings goal, 30-day spending by category), mobile deposit, transfers, bill pay, searchable history with receipts and CSV export, statements, budget, ATM list, card freeze and limit, account lock, live notifications, profile editing (session only), dark mode.

Keep the "Educational prototype" banner in your submission.

> ⚠️ This repo is a starting point, not a solution. 
> You will get stuck. That's the point. Google is your best friend.

# Personal Finance Dashboard

> Connect to a mock bank API and visualize spending patterns, budgets and financial trends in real time.

## What You Will Learn
- How to build a full stack app with a React frontend and Node.js backend
- How to work with and visualize financial data
- How to build reusable chart components with Recharts
- How to structure a production ready React project

## Tech Stack
- React
- TailwindCSS
- Recharts
- Node.js
- Express
- PostgreSQL
- Vercel (frontend)
- Railway (backend)

## Getting Started

### Prerequisites
- Node.js 18+ installed
- PostgreSQL installed or Railway database

### Installation
```bash
# Backend
git clone https://github.com/thanos.zip/personal-finance-dashboard
cd personal-finance-dashboard/backend
npm install
cp .env.example .env
npm run dev

# Frontend
cd ../frontend
npm install
npm run dev
```

## Project Structure
```
personal-finance-dashboard/
├── backend/
│   ├── index.js                      # Server entry point
│   ├── routes/
│   │   └── transactions.js           # Transaction routes here
│   ├── controllers/
│   │   └── transactionController.js  # Logic here
│   ├── models/
│   │   └── transaction.js            # Database schema here
│   ├── seed.js                       # Mock data seeding script here
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── components/
│   │       ├── Summary.jsx           # Total income, expenses, balance here
│   │       ├── SpendingChart.jsx     # Monthly spending bar chart here
│   │       ├── CategoryPie.jsx       # Spending by category pie chart here
│   │       └── TransactionList.jsx   # Scrollable transaction history here
│   └── package.json
└── README.md
```

## What To Build
- Create a transactions table — id, amount, category, description, date, type (income/expense)
- Write a seed script that generates 3 months of realistic mock transactions
- Build API endpoints to fetch transactions with filtering by date and category
- Summary cards — total income, total expenses, current balance
- Bar chart showing spending per month
- Pie chart showing spending breakdown by category
- Scrollable transaction list with search and filter
- Deploy backend on Railway, frontend on Vercel

## Stretch Goals
- Add a budget feature — set monthly limits per category and alert when exceeded
- Add CSV export of transactions
- Add dark mode toggle

## Resources
- https://recharts.org/en-US/guide
- https://tailwindcss.com/docs
- https://railway.app/docs

---
Built for [@thanos.zip](https://instagram.com/thanos.zip) followers.

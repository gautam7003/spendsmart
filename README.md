# SpendSmart — Expense & Budget Manager

**Product case study by [Gautam Mishra](https://www.linkedin.com/in/gautam-mishra-pm/) · MCA (AI & ML), Chandigarh University**

SpendSmart is a full-stack personal-finance web app that helps users record income and expenses, set category-wise monthly budgets, and see — before month-end — where their money is going.

## The problem

People often track spending in scattered notes or not at all, so overspending in a category is noticed only after the month ends. A useful tracker has to make three things effortless: logging a transaction, seeing the current picture, and getting warned while there is still time to adjust.

## Who it is for

- Students and early-career professionals managing a monthly budget in INR
- Anyone who wants category budgets with clear over-limit warnings, without a spreadsheet

## What I built

- **Accounts & data isolation** — registration/login with JWT and bcrypt password hashing, rate limiting, and per-user data separation
- **Dashboard** — total income, total expenses, net balance, and transaction count at a glance
- **Visual analytics** — 6-month income/expense trend chart and category breakdown (Chart.js)
- **Budget guardrails** — monthly category limits with warnings at 80% and over-budget alerts at 100%
- **Transaction management** — full CRUD, filters by type/category/date range, and search by notes
- **INR-first formatting** — Indian Rupee formatting with Indian numeral grouping

## Product decisions

- **Warn at 80%, not only at 100%** — an alert after the limit is crossed is a report; an alert at 80% is still actionable.
- **Dashboard before detail** — summary cards and charts answer "am I okay this month?" before users dig into transactions.
- **Strict per-user isolation** — financial data is sensitive, so every record is scoped to its owner by design.
- **INR as the default** — formatting matches how the target users actually read amounts.

## Metrics I would track next

No usage results are claimed for this project. If SpendSmart were launched, I would measure:

- Activation: % of new users who log a first transaction and set a first budget
- Engagement: weekly active users and transactions logged per active user
- Budget health: % of budgets that stay within limit; how often the 80% warning precedes staying under budget
- Retention: % of users still logging transactions in month 2 and month 3

## Learnings

- The hardest product problem in finance tools is not the chart — it is getting users to log consistently, so low-friction entry matters more than extra reports.
- Alerts need thresholds and timing designed around user behaviour, not just data.
- Security basics (hashed passwords, token auth, rate limiting, data isolation) are product requirements, not afterthoughts.

## Tech stack

- **Frontend:** React 18, React Router v6, Bootstrap 5, Axios, Chart.js, Vite
- **Backend:** Node.js, Express.js REST API, express-rate-limit, CORS
- **Security:** JWT, bcryptjs
- **Database:** MongoDB (local or Atlas) with Mongoose

## Run it locally

Prerequisites: Node.js 18+ and MongoDB (local or Atlas).

```bash
git clone https://github.com/gautam7003/spendsmart.git
cd spendsmart
```

Create `server/.env` (never commit real secrets):

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/spendsmart_db
JWT_SECRET=<replace-with-a-long-random-secret>
```

```bash
# Terminal 1 — backend (http://localhost:5000)
cd server && npm install && npm run dev

# Terminal 2 — frontend (http://localhost:5173)
cd client && npm install && npm run dev
```

## Documentation

See the `docs/` folder for the REST API documentation, test cases / QA validation matrix, and the academic project report.

---

Built by Gautam Mishra — MCA (AI & ML), Chandigarh University · [LinkedIn](https://www.linkedin.com/in/gautam-mishra-pm/)


## Licence

MIT — see [LICENSE](LICENSE).

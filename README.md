# SmartSpend — TO 301 Optional AI Project

## Project overview
SmartSpend is a student-focused daily money tracker and savings planner. It has three tabs:
1. **Overview** — monthly totals, plus a savings chart showing your past balance and a forecast. View the past 1 month, 6 months, 1 year, or all history (Max).
2. **My monthly numbers** — a daily transaction ledger with custom categories, month filter, next-month run-rate estimate, delete, and CSV export.
3. **Savings goals** — monthly contribution needed for each goal, checked against the selected month's surplus and against the forecast.

## How to run
1. Unzip the project folder and open `index.html` in a modern browser. No installation, login, API key, bank connection, or server is needed.
2. To see the model with history, click **Load 14 months of simulated history** on the Overview tab. Click **Remove simulated history** to delete only those entries.
3. To use your own data, enter your savings balance as of today and log income and spending in **My monthly numbers**.
4. Data is saved in the browser's local storage on that device. Export the CSV to keep a backup.

## How the forecast works (Modules 5 and 6)
**History.** Past balances are worked backward from today's balance: balance on day d = today's balance − net of all transactions after day d, up to today. This assumes every change in savings was logged.

**Training data.** Net cash flow (income − spending) for each completed calendar month. The current month is excluded because it is incomplete. A first month that starts after day 7 is excluded. Months with no entries are skipped. The range buttons change only what is displayed; the model always learns from all completed months.

| Completed months | What the model does |
|---|---|
| 0 | Daily run-rate of the current month, labeled "very early" |
| 1–5 | Average of completed months |
| 6 or more | Backtests four methods and uses the one with the lowest mean absolute error |

The four methods are the long-run average, 3-month average, exponential smoothing (α = 0.3), and a linear trend limited to the range of observed months. The backtest is rolling-origin: each month from the 4th onward is predicted using only earlier months.

**Range.** Balance after h months = today's balance + sum of predicted monthly net. The shaded range is ± σ√h, where σ is the backtest root-mean-square error (or the standard deviation of monthly net when there are fewer than 3 tests). It assumes monthly errors are independent and is not a formal confidence interval.

More history gives the model more evidence to choose and test a method. It does not guarantee a smaller error.

## How the decision works (Modules 1 and 3)
Required monthly contribution = (target − already saved) ÷ months, summed over goals.
- **Selected month check:** compares the requirement with that month's net surplus.
- **Forecast check:** compares it with next month's predicted surplus p and low case p − σ. If p ≤ 0, commit nothing new. If p − σ covers the requirement, commit it in full. If only p covers it, auto-save max(0, p − σ) and add the rest when income arrives. Otherwise it reports roughly how many months the remaining amount would take at pace p.

This is a cautious, maximin-style rule. It is not a payoff-table analysis or a linear/integer program.

## Data
- `data/sample_student_transactions.csv` — two fictional entries that appear on first use.
- `data/simulated_history.csv` — the 14-month **simulated** history as of 2026-12-12.
- `data/generate_simulated_history.js` — rebuilds that CSV (`node data/generate_simulated_history.js`; needs Node.js, only for this step).

The website generates the 14 months before the current month, so dates move forward if it is opened later.

## Limitations
- No bank connection, account, database, or external AI service. The "model" is a small statistical procedure running in the browser.
- No seasonality: tuition, semester breaks, and summer jobs are not modeled. This needs about two years of data.
- Choosing the best of four methods on the same backtest makes its reported error somewhat optimistic.
- All testing used fictional data, so it says nothing about accuracy for real students.
- Goals are not prioritized, and money already saved for goals is not separated from the savings balance.
- Clearing browser data removes entries. CSV export exists; CSV import does not.

## Publishing the live website
Upload `index.html` to a static host such as GitHub Pages or Netlify, open the public URL in a private window to confirm it works, and put the URL in the report.

## Files
- `index.html` — complete website (HTML, CSS, JavaScript; no dependencies).
- `data/` — sample data, simulated history, and its generator.
- `report/` — report in Word and PDF.
- `sample_chatlog/` — illustrative log only, not real chats. Replace it with your exported AI conversations before submitting.

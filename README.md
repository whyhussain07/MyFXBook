# My FX Book

My FX Book is a free personal trading journal for recording trades, reviewing execution, and understanding performance over time.

It runs in the browser. There is no sign-in, subscription, payment, or account limit.

The system has four synced sections:

1. **Dashboard** — account health, today's result, loss limits, drawdown, payouts, calendar, and recent activity.
2. **Trades** — add, edit, search, filter, import, export, and review individual trades.
3. **Journal** — daily, weekly, and monthly reviews linked to the trades taken.
4. **Performance Analytics** — equity curve, win rate, profit factor, expectancy, Model performance, emotion performance, session performance, mistakes, grades, calendar, and detailed statistics.

Everything uses the same local data. When a trade is added, edited, deleted, or imported, the Dashboard, Trades, Journal, and Performance Analytics update together.

---

## Quick start

### Use it online

Open the published GitHub Pages site in a modern browser:

<https://whyhussain07.github.io/MyFXBook/>

No installation is required. Your data is saved in that browser on that device.

### Run it on localhost

Download or clone this repository, open a terminal inside the project folder, and run:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

You can also open `index.html` directly, but localhost is recommended because browser storage and file features behave more consistently there.

---

## First-time setup

### 1. Create or edit your trading account

Go to **Dashboard** and use **Add Account** or **Edit Account**.

For each account, set:

- Account name
- Starting balance
- Current balance
- Equity
- Free margin
- Daily loss limit percentage
- Maximum loss or drawdown percentage
- Commission per lot
- Maximum risk per trade
- Stop after how many losing trades
- Whether it is the default account

Use the real rules from your broker or prop firm. For example, an account may have a 3% daily loss limit and a 4% maximum loss limit.

### 2. Select the correct account view

Use the account selector to choose either:

- One specific account, or
- **All Accounts Combined**

Choose one account when checking that account's balance, drawdown, daily room, trades, journal, or analytics.

Choose **All Accounts Combined** when you want the combined balance, combined results, combined payouts, and combined performance across every account.

> Before logging a trade, always check which account is selected. If All Accounts Combined is selected, a new trade is saved to the default account unless you change the account inside the Add Trade form.

### 3. Make a backup after setup

Go to **Trades** and export a backup. Keep the backup file somewhere safe.

Because the journal stores data locally in the browser, regular backups are important.

---

## Multiple accounts

My FX Book supports multiple trading accounts in one journal.

Each account keeps its own:

- Starting and current balance
- Equity and free margin
- Daily loss limit
- Maximum loss limit
- Drawdown floor and drawdown remaining
- Commission rate
- Maximum risk per trade
- Stop-after-losses rule
- Trades
- Payouts
- Journal-linked trade results
- Performance statistics

Each trade belongs to one specific account. Each payout also belongs to one specific account.

This means one account can be close to its drawdown floor while another account still has plenty of room. The combined view adds the results together, but the individual account limits still matter.

### Effective daily loss left

The daily loss rule is not always the real amount you can safely lose.

My FX Book calculates the effective daily loss left from the smaller of:

- Daily loss limit remaining, and
- Total drawdown remaining

For example, if the daily rule allows another $180 but only $62.17 of total drawdown remains, the effective daily loss left is **$62.17**.

---

## How to log a trade

Go to **Trades** and select **Add Trade**. You can also use the add button from the Dashboard.

### Trade details

Fill in:

- **Account** — the account where the trade was taken
- **Date** — today's date is selected automatically, but it can be changed
- **Pair or symbol** — for example, XAUUSD, EURUSD, or GBPUSD
- **Direction** — Long or Short
- **Lot size**
- **Session** — Asian, London, New York, overlap, or another available session
- **Model** — the name of your setup or trading model

### Model

The **Model** field is where you name your strategy or setup.

Examples:

- Liquidity Sweep
- Break and Retest
- Supply Zone
- Trend Continuation
- News Reaction

If the trade did not follow a named model, leave it blank. It will be recorded as **No Model**.

Previously used Model names are suggested when adding later trades. Performance Analytics can then show which Models perform best and which Models lose money.

### Entry and exit details

Fill in as many of these as apply:

- **Entry**
- **Stop Loss**
- **Take Profit**
- **Actual SL** — the actual stop-loss exit price if the trade closed at stop loss
- **Actual TP** — the actual take-profit exit price if the trade closed at take profit
- **Risk $** — the amount planned to be risked

The result is calculated automatically from the trade details. Commission is also calculated from the account's commission-per-lot setting and deducted to produce the net result.

For example, at $7.06 commission per lot, a 0.17 lot trade has approximately $1.20 commission.

### Review details

Complete the review fields honestly:

- **Emotion** — how you felt during the trade
- **Rules Followed** — Yes or No
- **Revenge Urge** — Yes or No
- **Trade Grade**
  - **A** — best execution
  - **B** — average execution
  - **C** — poor execution
- **Mistakes** — what went wrong, if anything
- **Notes** — market context, reason for entry, management decisions, and lesson learned

These fields are important. They help separate a good trade that lost from a poor trade that happened to win.

### Screenshots

Use the screenshot upload area to attach one or more chart screenshots to the trade.

Screenshots can show:

- Setup before entry
- Entry and stop-loss placement
- Trade management
- Exit
- Mistake or lesson

Uploaded screenshots are previewed before saving. They can later be viewed in Trade Detail, Journal linked trades, and the screenshot gallery.

Images are resized and compressed before being saved in browser storage. Even with compression, very large numbers of screenshots can eventually fill browser storage, so export backups regularly.

### Save the trade

Select **Save Trade**.

The trade will immediately update:

- Trades list
- Dashboard profit and loss
- Account balance and equity
- Drawdown remaining
- Daily loss remaining
- Monthly calendar
- Journal linked trades
- Performance Analytics
- Model, emotion, session, mistake, and grade statistics

---

## Recommended trading workflow

### Before trading

1. Select the correct account.
2. Check current balance and equity.
3. Check effective daily loss left.
4. Check total drawdown left.
5. Check maximum risk per trade.
6. Decide your hard session stop before taking the first trade.
7. Do not trade if there is no valid Model or setup.

### After each trade

1. Log the trade while the details are fresh.
2. Attach the chart screenshot.
3. Record emotion, rules followed, revenge urge, grade, and mistakes honestly.
4. Check whether the daily stop or loss limit has been reached.
5. Stop for the day if your rule says to stop.

### At the end of the day

1. Open **Journal**.
2. Review the linked trades and screenshots.
3. Write what you did well.
4. Write the main mistake.
5. Write one clear focus for the next session.

### At the end of the week

1. Open the weekly review.
2. Check net result, win rate, best Model, worst Model, repeated mistakes, and rule breaks.
3. Insert or save the weekly summary in the Journal.
4. Choose one improvement for the next week instead of changing everything at once.

---

## Dashboard

The Dashboard is the account-control screen.

It shows information such as:

- Total, realised, and unrealised profit and loss
- Win rate
- Today's profit and loss
- Effective daily loss left
- Rule breaks
- Account balance
- Equity and free margin
- Drawdown used, drawdown floor, and drawdown left
- Account cards and combined account view
- Payout tracker
- Performance chart with selectable time ranges
- Monthly profit and loss calendar
- Open positions and recent activity
- Quick statistics
- Daily journal reminder
- Daily stop warning

Use the Dashboard before trading to confirm how much room the selected account actually has.

---

## Trades

The Trades section is the main trade database.

You can:

- Add a trade
- Edit a trade
- Delete one trade or selected trades
- Search trades
- Filter by account, symbol, result, direction, Model, emotion, grade, and date
- Sort columns
- Choose visible columns
- Open clean Trade Detail
- View screenshots
- Import trades from CSV
- Export trades to CSV
- Export a full backup
- Restore a backup

Keep the visible table simple. Detailed information remains available inside each trade.

---

## Journal

The Journal is for reviewing behaviour, not only profit and loss.

It supports:

- Daily journal entries
- Weekly reviews
- Monthly reviews
- Mood and readiness notes
- Pre-market plan
- Post-market review
- Next-session focus
- Linked trades for the selected account or combined view
- Screenshot thumbnails from linked trades
- Journal streak
- Daily reminder time and optional browser notification

A useful daily entry can be short:

```text
Plan:
What I did well:
Main mistake:
Emotion:
Rule breaks:
Tomorrow's focus:
```

Consistency matters more than writing a long entry.

---

## Performance Analytics

Performance Analytics turns logged trades into statistics.

It includes:

- Period filters such as today, 7 days, 30 days, 3 months, 1 year, and all time
- All trades, winners, and losers filters
- Account or All Accounts Combined view
- Total profit and loss
- Win rate
- Profit factor
- Expectancy
- Equity curve and drawdown view
- Average winner and average loser
- Best and worst trade
- Winning and losing streaks
- Risk-to-reward statistics
- Win and loss distribution
- Long versus Short performance
- Day-of-week performance
- Top symbols
- Account performance
- Model performance and Model win-rate chart
- Emotion performance
- Grade performance
- Mistake frequency
- Session performance
- Payout summary
- Trading calendar with stronger colours for larger profit and loss days
- Day Trades for a selected calendar date
- Detailed Your Stats section

Use Analytics to answer practical questions:

- Which Model makes money?
- Which Model should be removed or improved?
- Do losses increase during a specific session?
- Does revenge trading damage the account?
- Which mistake repeats most often?
- Are A-grade trades actually more profitable?
- Is one account performing worse than the others?
- Is the problem the strategy, execution, risk, or emotions?

---

## Payouts

Use the Payout Tracker to record payout requests and received payouts.

Each payout can include:

- Account
- Date
- Amount
- Status: Requested, Pending, or Received
- Method
- Notes

Received payouts update the selected account's balance, equity, free margin, and drawdown calculations. Pending and requested payouts are tracked separately until received.

---

## Backup, restore, import, and export

### Full backup

Use **Backup** in Trades to download one JSON backup file.

The backup contains local journal data such as:

- Accounts and account settings
- Trades
- Screenshots
- Journal entries
- Payouts
- Checklist and reminder settings

Export a backup regularly, especially:

- After adding many trades or screenshots
- Before clearing browser data
- Before changing phones or computers
- Before restoring another backup
- Before making major account changes

### Restore

Use **Restore** and select a My FX Book backup file.

The file is validated first. The system asks for confirmation before replacing current local data.

Restoring a backup replaces the data currently stored in that browser. Export a fresh backup first if the current data matters.

### CSV export

Use **Export CSV** when you want trade data in a spreadsheet.

The CSV includes fields such as account, date, pair, direction, Model, prices, lot size, risk, gross result, commission, net result, emotion, rules, grade, mistakes, and notes.

### CSV import

Use **Import CSV** to bring supported trade records into the journal.

After importing, check:

- Correct account assignment
- Dates
- Pair names
- Direction
- Lot size
- Entry and exit prices
- Gross and net results
- Commission
- Duplicate trades

Imported records should be reviewed before relying on the analytics.

### PDF report

Use **Export PDF** to create a downloadable performance report containing account information, performance, weekly review, Model results, session results, mistakes, payouts, grades, and recent trades.

---

## Privacy and local storage

My FX Book does not require an account and does not send journal data to a My FX Book server.

Data is stored in the browser's `localStorage` on the device being used.

Important consequences:

- Data on your phone does not automatically appear on your computer.
- Data in one browser does not automatically appear in another browser.
- Clearing browser site data can delete the journal.
- Using private or incognito mode may delete data when the session ends.
- Anyone with access to the unlocked device and browser may be able to view the journal.
- GitHub Pages hosts the website files, but your trades remain in your browser unless you export and share a backup yourself.

To move data to another device:

1. Export a full backup on the old device.
2. Open My FX Book on the new device.
3. Use Restore and select the backup file.
4. Verify accounts, trades, screenshots, journal entries, and payouts.

Never share a backup file publicly if it contains private trading, account, or screenshot information.

---

## Broker and MT4 or MT5 sync

My FX Book is a manual journal. It does not log in to a broker, prop firm, MT4, or MT5 account, and it does not automatically copy live trades.

Do not enter broker, MT4, MT5, email, or prop-firm passwords into this journal.

Trades can be added manually or imported from a supported CSV file. If you export a statement from your trading platform, review and convert it to the expected CSV format before importing.

---

## Publish your own copy with GitHub Pages

To publish your own copy:

1. Fork or copy this repository to your GitHub account.
2. Keep these files in the repository root:
   - `index.html`
   - `styles.css`
   - `app.js`
   - `README.md`
3. Open the repository on GitHub.
4. Go to **Settings**.
5. Open **Pages**.
6. Under build and deployment, choose **Deploy from a branch**.
7. Select branch **main**.
8. Select folder **/ (root)**.
9. Save.
10. Wait for GitHub Pages to finish building, then open the published site URL.

Each person using the published site has separate browser-local data. Publishing the site does not publish your trades.

---

## Updating the site

After changing the files and pushing them to GitHub, GitHub Pages may take a short time to update. Browsers may also show a cached older version.

If the new version does not appear:

1. Refresh the page.
2. Use a hard refresh.
3. Add a version query to the URL, for example `?v=2`.
4. Confirm the repository contains the newest `index.html`, `styles.css`, and `app.js`.

Do not clear site data just to fix a display cache problem unless you have exported a backup first. Clearing site data can remove the journal.

---

## Troubleshooting

### My trades disappeared

Check that you are using:

- The same device
- The same browser
- The same website address
- The correct account view

Also check whether browser site data was cleared. Restore your latest backup if needed.

### The balance looks wrong

Check:

- Selected account
- Starting balance
- Current balance and equity settings
- Trade results
- Commission per lot
- Received payouts
- Duplicate imported trades
- Whether All Accounts Combined is selected

### Daily loss left is lower than the daily limit

This is expected when total drawdown remaining is smaller than the daily limit remaining. The effective daily loss left protects the account floor.

### A trade is in the wrong account

Open the trade, choose Edit, change the Account field, and save. Dashboard, Journal, and Analytics will recalculate.

### Screenshots are missing

Check whether the trade was restored from a full JSON backup or only imported from CSV. CSV files do not contain screenshot images. Browser storage limits and cleared site data can also remove screenshots.

### The old design is still showing

Hard refresh the page or open the site with a new version query. GitHub Pages and browser caching can delay visible updates.

---

## Project files

- `index.html` — page structure and single-file build used for reliable GitHub Pages loading
- `styles.css` — layout, dark premium design, responsive styling, and section colours
- `app.js` — accounts, trades, journal, analytics, calculations, backup, restore, import, export, and local storage logic
- `README.md` — setup and usage guide

---

## Important note

My FX Book is a journaling and review tool. It is not financial advice, a trading signal service, or a guarantee of profit.

Always confirm account rules, drawdown limits, payout rules, and trading restrictions with your broker or prop firm. The trader remains responsible for risk management and every trading decision.

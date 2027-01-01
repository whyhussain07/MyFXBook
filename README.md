# My FX Book

Personal local trading journal. No sign in. No payment. No limitations.

Four sections only, all synced from the same trade and journal data:
Dashboard, Trades, Journal, Performance Analytics.

Trades can carry a named Model or stay as No Model.
Add Trade form is grouped clean: date auto today, pair, direction, lot size, session, Model, entry, Stop Loss, Take Profit, Actual SL, Actual TP, Risk $, auto Net Result after commission, emotion, Rules Followed, revenge urge, Trade Grade A B or C, mistakes, notes and screenshots.
Add, edit, delete or import a trade and every section updates together.
Commission is calculated automatically at $7.06 per lot, so 0.17 lot costs $1.20. It is deducted from the stored net Result, which flows into Dashboard balance and equity and Performance Analytics. Trade Detail shows Gross Result, Commission and Net Result.
Data saves in browser localStorage. Export CSV or JSON backup from Trades.

Dashboard shows today P&L, daily loss limit left, rule breaks, account balance and drawdown left, with a daily stop warning after the configured number of losing trades.
Journal linked trades show screenshot thumbnails. Trade Detail is clean with result, R, model, emotion, mistakes, notes and enlargeable screenshots.
Performance Analytics includes Model Performance, Emotion Performance and Grade Performance. Calendar profit and loss colors are stronger and scale with the size of the day, on both Dashboard and Performance Analytics. Trade Grade A means best execution, B average and C poor execution; it shows in Dashboard activity, Trades, Journal linked trades, trade detail, Analytics day trades, CSV and PDF report.
Backup exports one JSON file with trades, screenshots, journal, checklist and account settings. Restore validates the file and asks before replacing local data.
A one time cleanup removes the earlier sample trade from local data so Dashboard, Trades, Journal and Performance Analytics start clean together.

## Run localhost
Open this folder in terminal and run python3 -m http.server 8000
Then open localhost port 8000 in browser.

## GitHub Pages
Upload index.html styles.css app.js README.md to repo.
Settings, Pages, branch main, folder root, save.

Improvements added: payout tracker with received payouts synced into balance, equity, free margin and drawdown; account reset for values only or full reset; daily journal reminder with time, in app banner and optional browser notification; Model win rate chart; mistake frequency chart; session performance; risk per trade warning against max risk, balance percent, daily loss left and drawdown left; screenshot gallery across all trades; weekly review summary with insert into weekly journal; downloadable PDF report with account, performance, weekly review, Model, grade, session, mistakes, payouts and recent trades.

Account loss limits: daily loss limit is 3% of the $6000 starting balance ($180). Max loss is 4% ($240), giving a $5760 drawdown floor.


Multiple accounts: add and edit accounts from Dashboard. Each trade and payout belongs to a specific account. Each account has its own starting balance, current balance, equity, free margin, drawdown, daily loss limit, max loss, commission per lot, max risk, stop after losses, trades and payouts. Dashboard, Trades, Journal and Performance Analytics can show one selected account or All Accounts Combined. Combined results sum balances, trade results, payouts and limits, while effective daily loss left sums each account safe remaining amount. Journal linked trades and screenshots show the account name. Existing data migrates to SharkFunded 6000 with balance $5822.17, daily loss 3%, max loss 4% and commission $7.06 per lot.

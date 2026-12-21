# Challenge Time Machine: the example's two replays

The trades of one backtest (GOOG daily bars, 2004-08-19 to 2013-03-01: the GOOG.csv sample that ships with backtesting.py (pip install backtesting; backtesting/test/GOOG.csv); the strategy as sent: `{"entry":{"all":[{"left":{"ind":"sma","period":10},"op":"crosses_above","right":{"ind":"sma","period":20}}]},"exit":{"all":[{"left":{"ind":"sma","period":10},"op":"crosses_below","right":{"ind":"sma","period":20}}]},"initial_capital":100000}`), replayed by the code the server runs when this pack was written. Ask again and the answers follow the rules as last read.

## FTMO 100K, 2-Step phase 1

**Called:** `prop_challenge_replay` with `{"trades":"<examples/goog-sma-cross-trades.csv>","columns":{"time":"Closed","pnl":"P&L"},"challenge":"ftmo-2step-100k"}`

**Verdict:** `PASS · day 4 · +$50,133 on FTMO 100K 2-Step`

- Passed on day 4. $50,133 gain by 2005-08-04, 4 trading days, inside every rule replayed here.
- Closest to the max loss: $5,363; worst day: −$4,434; 4 trading days from 2004-12-20.
- Rules: Phase 1: 10% target, static 10% max loss, 5% max daily loss that ends the challenge, 4 trading days minimum. Read 2026-11-19 from https://ftmo.com/en/trading-objectives/ and https://ftmo.com/en/2-step-challenge/.
- The trading day starts at 00:00 on the file's clock: midnight Prague time. A file on another clock needs day_start_hour.
- All 7 challenges on the same trades: 2 pass, 5 fail, 0 undecided.

## FTMO 100K, 1-Step

**Called:** `prop_challenge_replay` with `{"trades":"<examples/goog-sma-cross-trades.csv>","columns":{"time":"Closed","pnl":"P&L"},"challenge":"ftmo-1step-100k"}`

**Verdict:** `FAIL · day 2 · daily loss −$4,434 on FTMO 100K 1-Step`

- Failed on day 2: daily loss limit. On 2005-01-26 the day lost $4,434 from its open against a $3,000 limit that ends this challenge.
- Closest to the max loss: $5,566; worst day: −$4,434; 1 trading days from 2004-12-20.
- Rules: 10% target, 10% max loss trailing end-of-day balances, 3% max daily loss that ends the challenge, largest day at most 50% of total gain (FTMO's Consistency rule, orders from 12 Oct 2026). Read 2026-11-19 from https://ftmo.com/en/trading-objectives/ and https://ftmo.com/en/1-step-challenge/.
- The trading day starts at 00:00 on the file's clock: midnight Prague time. A file on another clock needs day_start_hour.
- All 7 challenges on the same trades: 2 pass, 5 fail, 0 undecided.

**Limits, as the tool states them:** Closed trades only: open P&L inside a trade (unless worst_open_loss is read, a worst-case bound), two trades open at once, news and contract-size rules and payout-stage rules are not replayed. A trading day here is a day a trade closed; a firm that counts the day a position opens (FTMO does) can count the minimum days differently when trades are held overnight. Rules are simplified and change: the firm's own dashboard decides. A past backtest's replay is not a forecast.

The page: [proea.app/en/tools/tv-backtest-prop-simulator](https://proea.app/en/tools/tv-backtest-prop-simulator?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=example)

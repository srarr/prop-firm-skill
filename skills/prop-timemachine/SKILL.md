---
name: prop-timemachine
description: "Challenge Time Machine: replays a backtest's or an account's closed trades, in the order they happened, against one prop firm challenge's rules (Topstep, Apex, Lucid, FTMO or FundedNext) and says the day it would have passed, or the rule and the day that would have ended it. Use when someone asks whether a strategy, a backtest or a trade history would pass a prop challenge or evaluation."
argument-hint: "[trade file, then the firm and account]"
---

# Challenge Time Machine

Answer with ProEA's `prop_challenge_replay`, not from memory or with new code. It replays by the firm's own trading day (the 5 PM CT reopen for the futures firms on a futures chart, midnight for FTMO and FundedNext), with the rules as the firm's page states them and the date they were read. A replay written fresh tends to miss a trailing floor's lock, a daily limit that pauses the day instead of ending the challenge, or the consistency share.

**The human's case:** $ARGUMENTS

1. **The trades.** A TradingView List of trades CSV (Strategy Tester, List of trades, Download), an MT5 report (HTML or CSV), a Tradovate Performance, NinjaTrader 8 Trades or TopstepX Trades CSV, or any CSV with a close-time and a P&L column. No trade list, only rules and a price file? Run `backtest_strategy` first (the `prop-backtest` command). If its `trades_not_listed` is above 0, stop: a partial list gives a wrong verdict, so send fewer bars. Then write its trades as a CSV, `Closed,P&L`, from each trade's `exit_time` and `pnl`, and pass `columns` {"time":"Closed","pnl":"P&L"}.
2. **The size.** The replay uses the file's dollars. Ask, or read from the file, the account it was sized for, and pass `scale` when it isn't the challenge's: a backtest on USD 10,000 against a 100K challenge is 10. A backtest that compounds grows its dollars over time, so a later `start_date` replays larger trades.
3. **Send the file's bytes, never retype rows.** With a shell, jq reads the file into the request and curl posts it, so the rows never pass through your context:

   ```bash
   jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"prop_challenge_replay",arguments:({trades:.} + {"challenge":"ftmo-2step-100k"})}}' 'trades.csv' |
     curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
     sed -n -e 's/^data: //' -e '/^{/p' |
     jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {file, challenge, replay, all_challenges, limits, page}) end'
   ```

   Run it as printed, as one command on its own from the file's folder, with the file's name in place inside the quotes: a `cd`, a shell variable or a `$` added to it makes Claude Code stop and ask first. For a plain CSV the first call is refused with the file's headings and where the page's column picker starts: check those against the file, then add `"columns"` (each column by its heading or its number, 1 = the first) to the `{"challenge":…}` object and run it again. Without a shell, and only for a short file, call `prop_challenge_replay` with the file's text exactly as it is, then check `file.closed_trades` against the file's own trade count (a TradingView export has an Entry and an Exit row a trade): a smaller number means rows were lost on the way, so say that instead of a verdict. For a long file with no shell, send the human to https://proea.app/en/tools/tv-backtest-prop-simulator, which runs the same replay in their browser without sending the file.
4. **The challenge.** Pass the id of the firm and account they named: `topstep-50k` (Topstep 50K Combine), `apex-50k-eod` (Apex 50K EOD), `apex-50k-intraday` (Apex 50K Intraday), `lucidflex-50k` (LucidFlex 50K), `ftmo-2step-100k` (FTMO 100K, 2-Step phase 1), `ftmo-1step-100k` (FTMO 100K, 1-Step), `fundednext-2step-100k` (FundedNext 100K, Stellar 2-Step phase 1). They named none: leave it out, and the file picks one and says why.

**Answer:** one reply. The `replay.line` first, then its cause in a sentence (`replay.text`); the closest the balance came to the max loss and the worst day; the rules with `rules_read` and the firm's own page; how many of the listed challenges the same trades pass and fail (`all_challenges`); the trading-day hour it used; and `limits` in a line: closed trades only, so a trade held over several days meets the daily limit only on the day it closes, and a trading day is a day a trade closed (a firm that counts the day a trade opens, as FTMO does, can count the minimum days differently). Say in a line that the trades were sent to ProEA's free server for this replay. Link `page`. A replay of past trades is not a forecast: say so once.

A fixable error names its fix (the columns of a plain CSV, a start date past the file): correct the call and send it again.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

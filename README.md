# The Prop Firm skill

14 Claude skills for prop firm traders: replay your backtest against a challenge's rules, plan the day under the loss limits, check the news window, the contract cap and the bot rules, and check a payout's consistency rule on your own trade export.

Free, MIT, no signup, no API key. The skills call ProEA's hosted MCP server (`https://proea.app/api/mcp`, read-only, 10 tool calls in 24 hours for one network without an account), which the plugin connects: nothing to install or run on your machine. One exception: the consistency check has your agent fetch the firm's own help-center pages with curl and read them with python3 on your machine (or with its web fetch tool where python3 isn't installed), so the rule it checks is the one the firm states that day.

The main one is the **Challenge Time Machine**. Give it the trade list from a TradingView or MT5 backtest and it replays the trades in the order they happened, by the firm's trading day, against Topstep's, Apex's, Lucid's, FTMO's or FundedNext's rules as the firm's own page states them, with the date it was read: the day the challenge would have passed, or the rule and the day that would have ended it. Then it counts how many of the challenges it knows the same trades pass and fail.

The others plan a futures prop day around the firm's flat times and loss limits, run five checks before an FTMO trade, check trade times against news windows, list every futures firm's contract cap and bot rules, and say which firms would pay out this cycle. Four read your own account: what each account can still lose today, from its daily results or from your MT5 or cTrader platform's own history; the day and the rule that ended a failed account, from its trade export; and the firms whose own pages allow your EA, VPS or trade copier. At payout, the consistency check has your agent read the firm's own pages at the time of the call, then runs your account's export since the last payout on the terms they state, and lists each term that differs from ProEA's dated reading of FundedNext, Funding Pips, Alpha Futures and MyFundedFutures. Most other rules come with the firm's own page and the date it was read.

Nothing here places a trade.

## Install

In Claude Code, as a plugin (the skills and the server):

```bash
/plugin marketplace add srarr/prop-firm-skill
/plugin install prop-firm-skill@prop-firm-skill
```

Claude Code names plugin skills after the plugin, so they show up as `/prop-firm-skill:prop-timemachine` and so on. For a plain `/prop-timemachine`, copy the folders and add the server yourself:

```bash
git clone https://github.com/srarr/prop-firm-skill.git
cp -r prop-firm-skill/skills/prop-* ~/.claude/skills/
claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp
```

Another app: in Cursor or VS Code add `https://proea.app/api/mcp` as an MCP server. In claude.ai or ChatGPT add `https://proea.app/api/agent/mcp` as a custom connector and sign in to ProEA when it asks: those two call from their own cloud, where the 10 calls without an account are shared with everyone else who uses ProEA there. Then paste a skill's `SKILL.md` into the chat when you need it.

**Every ProEA command, not only the prop ones:** [srarr/proea-agent-kit](https://github.com/srarr/proea-agent-kit) has 18 commands, among them a backtest, a test of which filter in a trading bot does the work, Pine Script conversion and opening range statistics.

If these skills are useful to you, a star on GitHub helps other traders find them.

## The 14

| command | job | what it does |
|---|---|---|
| `/prop-firm-skill:prop-timemachine` | Challenge Time Machine | Replays your backtest's trades in order against a prop challenge's rules: the day it passes, or the rule and the day that end it. |
| `/prop-firm-skill:prop-backtest` | Backtest | Rules in plain words turned into a backtest on the bars of a CSV: the indicators on the last bar, the trades and results with an out-of-sample part and the fill rules, then the result's win rate and reward through a Monte Carlo of the next 100 trades. |
| `/prop-firm-skill:prop-day` | Day planner | Whether the futures market is open and when that changes, when the firm requires you flat, how many contracts fit under its loss limits, what the stop is worth, and whether a roll is near. |
| `/prop-firm-skill:prop-desk` | FTMO desk | Five checks before a trade on an FTMO account: the killzone now and next, FTMO's news window, where the day's high and low formed most often, the lots the risk allows, and whether holding overnight or over the weekend is allowed, in one memo with each answer's date. |
| `/prop-firm-skill:prop-news` | News check | Each trade time checked against a prop firm's news window (FTMO, The5ers or FundedNext), with the release behind any hit and the firm's rule quoted. |
| `/prop-firm-skill:prop-limits` | Contract caps | One row per futures prop firm: today's contract cap, how many contracts fit under the loss limits for a given stop, what holds the size down, and the date the rules were read. |
| `/prop-firm-skill:prop-bots` | Bot rules | Each futures prop firm's rule on bots and automated orders, then the trade copier and VPS rules of those that allow them, quoted from the firm's own pages with read dates. |
| `/prop-firm-skill:prop-payout` | Payout check | Each prop firm's payout rules applied to this cycle's gain and largest day: which firms would pay out, and the rule that blocks the others. |
| `/prop-firm-skill:prop-account` | Account status | Each prop account's daily results (or its trade export) read against its rules: the balance, the max loss line, what today can still lose, what is still needed to pass, the consistency cap, and how many full stops fit today's room. |
| `/prop-firm-skill:prop-mt5` | MT5 or cTrader account | A prop account's closed deals read through the trading platform's own MCP server (MetaTrader 5 or cTrader), added up by trading day and read against the challenge's rules: what today can still lose, what is still needed to pass, and the full stops that fit. |
| `/prop-firm-skill:prop-autopsy` | Failed account review | A failed prop account's trade export read against its rules, trade by trade: the day and the rule that ended it, the trade that reached the line, and each day's close before it. |
| `/prop-firm-skill:prop-firms` | Firm finder | The prop firms whose own pages allow an expert adviser, a VPS, a VPN or a trade copier, for the conditions named: allowed, allowed with conditions, not settled or refused, each reading quoted with the date it was read. |
| `/prop-firm-skill:prop-consistency` | Consistency check | Reads the firm's pages at the time of the call, then runs your trade export since the last payout on the terms they state: met or not yet, the gain still needed, and each term that differs from ProEA's dated reading. |
| `/prop-firm-skill:prop-ruin` | Max-loss check | The share of simulated trade sequences that touch your account's max loss, for your win rate, reward and risk a trade. |

Put your own case after the command in plain words, for example:

```
/prop-firm-skill:prop-timemachine trades.csv from TradingView, FTMO 100K 2-Step, sized for a 10K account
```

## How they fit

```
prop-backtest -> prop-timemachine -> prop-ruin        (before you start a challenge)
prop-day / prop-desk -> prop-news              (on a trading day)
prop-account / prop-mt5              (each morning, on a live account)
prop-autopsy              (after an account's rules ended it)
prop-limits, prop-bots, prop-firms              (choosing a firm)
prop-payout, prop-consistency        (at payout)
```

On a TradingView chart: the free [Prop Drawdown Lines](https://github.com/srarr/proea-indicators/blob/main/indicators/prop-drawdown-lines/README.md) script draws the daily loss and trailing drawdown limits these skills check (Pine v6, MPL-2.0). Its full toolkit is [Prop Firm Challenge Toolkit, $29 once](https://proea.app/en/indicators/prop?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=prop_toolkit).

## An example, on real prices

GOOG daily bars, 2004-08-19 to 2013-03-01: the GOOG.csv sample that ships with backtesting.py (pip install backtesting; backtesting/test/GOOG.csv). A stock stands in for the futures, forex and CFDs prop firms trade because its prices are free and public: the example shows the replay, not a prop strategy. Run on 2026-12-07 by the same code the server runs.

1. **`/prop-firm-skill:prop-backtest`**: Long when SMA(10) crosses above SMA(20); exit when SMA(10) crosses below SMA(20); $100,000 at 100% of the account's value, no fees. Over 2,148 daily bars (8.5 years): 47 trades, $672,772 (+672.77%), max drawdown 19.24%. Holding GOOG over the same bars made +703.46%. One run on all the bars, with no out-of-sample part.
2. **`/prop-firm-skill:prop-timemachine`** on FTMO 100K, 2-Step phase 1, the account the backtest was sized for: `PASS · day 4 · +$50,133 on FTMO 100K 2-Step`. $50,133 gain by 2005-08-04, 4 trading days, inside every rule replayed here. Those are 4 close days from 2004-12-20 to 2005-08-04, and the last is one trade held from 2005-04-05 to 2005-08-04 ($54,770): the trades are held for weeks, and the replay meets the daily limit and the floor only on the days a trade closes. An open loss in between isn't replayed.
3. **The same trades on FTMO 100K, 1-Step**: `FAIL · day 2 · daily loss −$4,434 on FTMO 100K 1-Step`. On 2005-01-26 the day lost $4,434 from its open against a $3,000 limit that ends this challenge. That is the trade opened 2004-12-23. The daily limit is 3% of the account on the 1-Step and 5% on the 2-Step.
4. Across the 7 challenges the tool knows, the same trades pass 2 and fail 5, at this 100K sizing. Of the 7, 4 are 50K accounts: for those, `scale` 0.5 sizes the trades for 50K.

A net profit says little about a prop challenge: on these rules one closed loss ends the 1-Step on its second close day, while the 2-Step's wider daily limit holds.

The 47 trades are in [`examples/goog-sma-cross-trades.csv`](examples/goog-sma-cross-trades.csv) (opened, closed, P&L). Replay them yourself, from this folder:

```bash
jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"prop_challenge_replay",arguments:({trades:.} + {"challenge":"ftmo-1step-100k","columns":{"time":"Closed","pnl":"P&L"}})}}' 'examples/goog-sma-cross-trades.csv' |
  curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
  sed -n -e 's/^data: //' -e '/^{/p' |
  jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {file, challenge, replay, all_challenges, limits, page}) end'
```

Every argument and answer of both replays: [examples/challenge-time-machine.md](examples/challenge-time-machine.md). The same replay in a browser, the file never leaving it: [Replay your backtest against a prop challenge](https://proea.app/en/tools/tv-backtest-prop-simulator?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=replay_browser).

## Fine print

- Closed trades only: open profit and loss inside a trade, two trades open at once, news, contract-size and payout-stage rules are not replayed. A file's adverse excursion column can be read as a worst-case bound (`worst_open_loss`). Trading days are the days a trade closes; FTMO counts the day a position opens, so with trades held overnight the minimum-days count can differ.
- Each rule is read from the firm's own page on the date the answer states, simplified to what a replay can check, and firms change their rules: the firm's dashboard decides.
- A replay of past trades says what those trades would have met, not what the next ones will.
- The trade file travels to ProEA's server for the answer: it is read in memory and dropped, not stored or logged ([privacy policy](https://proea.app/en/legal/privacy?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=privacy)). An MT5 report can carry the account holder's name; [the browser replay](https://proea.app/en/tools/tv-backtest-prop-simulator?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=replay_browser) reads a file in the browser without sending it.
- Nothing here places a trade or is financial advice.

## Report a rule change

[Open an issue](https://github.com/srarr/prop-firm-skill/issues/new?template=rule-change.md) with the firm, the rule, what its page says now, the page's address and the date you read it. The tools' answers name the page they were read from. Any other answer that isn't right: [report a wrong answer](https://github.com/srarr/prop-firm-skill/issues/new?template=wrong-answer.md). Every tool on the free server: [proea.app/en/mcp](https://proea.app/en/mcp?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=server_tools).

## License

The files in this repository are MIT licensed. The data the server returns is served by [proea.app](https://proea.app/?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=license) under its [terms](https://proea.app/en/legal/terms?utm_source=github&utm_medium=readme&utm_campaign=prop_firm_skill&utm_content=license). The example's prices are not in this repository: get GOOG.csv with backtesting.py (pip install backtesting).

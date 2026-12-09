---
name: prop-backtest
description: "Rules in plain words turned into a backtest on the bars of a CSV: the indicators on the last bar, the trades and results with an out-of-sample part and the fill rules, then the result's win rate and reward through a Monte Carlo of the next 100 trades. Use when someone describes a strategy in words, has a price file (CSV), and asks to backtest it, how it would have done, or how the next trades could go."
argument-hint: "[rules in plain words; attach the price CSV]"
disable-model-invocation: true
---

# Backtest trading rules on a price file, then stress the result

Answer with ProEA's tools, not from memory or with new code: the backtester states its fill rules and checks its indicators against TA-Lib, and a backtest written fresh can fill on the signal bar's close without showing it.

**The question, as written for the example:** Using ProEA, backtest these rules on the price file I attached: go long when RSI(2) is under 10 and the close is above the 200-day average, exit when RSI(2) is over 70 or after 15 bars, stop 5% below the fill, 0.05% fees. Keep the last 30% of bars out of sample, show me both parts and the fill rules, tell me where the last close sits against its averages, then run the backtest's win rate and its average win over its average loss through a Monte Carlo of the next 100 trades, risking 1% a trade. Send the file's bars as they are; don't type prices.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your rules in plain words (entry, exit, stop, risk a trade, fees) and the market; attach the price file's CSV); if they'd rather see the example, ask it as written.

**Calls:** technical_indicators then backtest_strategy, then monte_carlo_equity on the backtest's own win rate and reward when it has both wins and losses: three calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. The bars the tool read and its warnings; the rules as it read them; the in-sample and out-of-sample results side by side, with holding the market beside them; the fill rules; the trade count, and the Monte Carlo spread when there are both wins and losses; and that a backtest is the past on these bars, not a forecast. Send the file's bars as they are, never typed prices. Link the proea.app page each tool names.

**A price file on disk: send its bytes, never retype the bars.** With a shell, read the file into the request in any language you have (jq, Python, Node) and post it to the server; the bars then never pass through your context. One way, with jq and curl, with the rules in place of the example strategy:

```bash
jq -Rsc '{jsonrpc:"2.0",id:1,method:"tools/call",params:{name:"backtest_strategy",arguments:{bars:.,strategy:{"side":"long","entry":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_above","right":{"ind":"ema","period":50}}]},"exit":{"all":[{"left":{"ind":"ema","period":20},"op":"crosses_below","right":{"ind":"ema","period":50}}]},"stop":{"atr":2},"position_size":{"risk_percent":1},"fee_percent":0.05},out_of_sample_percent:30}}}' 'prices.csv' |
  curl -sS https://proea.app/api/mcp -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' --data-binary @- |
  sed -n -e 's/^data: //' -e '/^{/p' |
  jq 'if .result == null then (.error | if type == "object" then .message else . end) elif .result.isError then .result.content[0].text else (.result.content[0].text | fromjson | {data, warnings, rules_in_words, in_sample, out_of_sample, conventions, page}) end'
```

Run it as printed, as one command on its own from the file's folder, with the file's name in place inside the quotes: a `cd`, a shell variable or a `$` added to it makes Claude Code stop and ask first.

Without a shell (claude.ai, ChatGPT), send the file's text as it is when it is short; for a long file, https://proea.app/en/tools/strategy-backtester runs the same engine in the browser on up to 10,000 bars without sending the file.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/backtest-my-rules

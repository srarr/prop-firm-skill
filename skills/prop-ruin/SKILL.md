---
name: prop-ruin
description: "Max-loss check: the share of simulated trade sequences that touch a prop account's max loss, for a win rate, an average win in R and a risk per trade. Use when someone asks how likely their win rate and risk per trade are to hit a prop account's max loss or drawdown limit, or how much to risk a trade to stay above it."
argument-hint: "[win rate, average win in R, risk per trade, the account's max loss]"
disable-model-invocation: true
---

# Max-loss check: how often the same edge touches the floor

Answer with ProEA's `risk_of_ruin`, not from memory: it simulates the sequences with a seed, so the same question gives the same answer, and it shows the classic fixed-risk result beside the simulation.

**The human's case:** $ARGUMENTS

It needs four numbers: the win rate in percent; the average win in R (average win ÷ average loss, from `trade_journal_stats` or a backtest's results); the percent of the account risked a trade; and the account's max loss as a percent of its starting balance (USD 2,000 on a 50K account is 4, FTMO's 10% is 10). Missing ones: ask in one line.

**Call:** `risk_of_ruin` with `ruin_drawdown_percent` set to the max loss and `trades` to the horizon they name (200 when they don't).

**Answer:** one reply. The share of simulated sequences that touched the max loss within that many trades, the classic result beside it, and the edge per trade. Say that a trailing max loss, which rises with the balance, is tighter than the fixed line simulated here, and that a share of simulated sequences is not a forecast. Link `page`.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

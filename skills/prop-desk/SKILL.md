---
name: prop-desk
description: "Five checks before a trade on an FTMO account: the killzone now and next, FTMO's news window, where the day's high and low formed most often, the lots the risk allows, and whether holding overnight or over the weekend is allowed; then a go, wait or stand-aside memo with no direction call. Use when someone is about to take a trade on an FTMO account and asks whether anything stands in the way now, what lot size their risk allows, or whether they may hold it overnight or over the weekend."
argument-hint: "[instrument, FTMO account, time zone, risk, stop]"
disable-model-invocation: true
---

# Pre-trade desk check for an FTMO trade

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, run a pre-trade desk check for XAUUSD on a funded FTMO 100K account (Standard) from Bangkok, risking 0.5% with an USD 8 stop per ounce. Session desk: am I in a killzone now, and when is the next one? News desk: is FTMO's news window in force, and when is the next one? Stats desk: which killzone held gold's daily high and low most often? Risk desk: how many lots fit? Rules desk: may I hold overnight and over the weekend? Then write the desk memo: go, wait or stand aside, and why, without calling a direction.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your instrument, FTMO account, time zone, risk and stop, e.g. XAUUSD, FTMO 200K, London, 1%, USD 5 stop); if they'd rather see the example, ask it as written.

**Calls:** killzone_times then prop_news_window, killzone_study, gold_lot_size and ftmo_rules twice (overnight, weekend): six calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/pre-trade-desk

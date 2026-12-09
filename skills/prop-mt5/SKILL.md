---
name: prop-mt5
description: "A prop account's closed deals read through the trading platform's own MCP server (MetaTrader 5 or cTrader), added up by trading day and read against the challenge's rules: what today can still lose, what is still needed to pass, and the full stops that fit. Use when someone has a MetaTrader 5 or cTrader account connected through that platform's own MCP server and asks where their prop firm account stands, how much it can still lose today, or what it still needs."
argument-hint: "[firm and account, the day it began, one stop's size]"
disable-model-invocation: true
---

# Check an MT5 or cTrader prop account against its rules

Answer with ProEA's tools, not from memory or with new arithmetic: a trailing max loss line, a daily limit and a consistency cap move each other, and the tool reads the account's own numbers against rules it dates.

**The question, as written for the example:** Using ProEA, check my FTMO 100K 2-Step, phase 1. Read this account's closed deals since the challenge began with my trading platform's own tools (MetaTrader 5's get_trading_history_orders, or cTrader's trade history), add up each trading day's closed result (every deal's P&L with its commission and swap), and send those days to ProEA's prop_account_status. Tell me what I can lose today, what is still needed to pass, and how many full stops of USD 400 fit in today's room.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your firm and account (or its terms as the firm's page states them), the day the challenge began, and what one stop costs); if they'd rather see the example, ask it as written.

**Calls:** prop_account_status (challenge ftmo-2step-100k, days = each trading day's closed result from the platform's history; another firm or size goes in rules, as its page states them), after the platform's own history tool. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply, account by account. The status line first; the balance, the max loss line and where it came from; what today can still lose and the full stops that fit; what is still needed and the consistency cap; for an account its rules ended, the day, the rule and the trade that reached the line; every note the tool gives; the rules with the date they were read, or that they are the terms as given; and `limits` in a line. Link the proea.app page the tool names (`workspace.link` opens the same account in a browser, its numbers in the link's fragment). Say once that the firm's dashboard decides.

**The history comes from the platform's own MCP server, not from ProEA.** MetaTrader 5: `get_trading_history_orders`; cTrader: its trade history tool. Read the closed deals since the challenge began, add up each trading day's closed result (P&L with commission and swap) on the firm's trading day, and send them as `days`. Never ask for, read or send the account's login or password, and place no order. If the platform's server isn't in this session, say so and ask for the daily results instead. **The rules.** A preset for the firm and size they name, else the terms from the firm's own page as `rules`.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/mt5-ctrader-prop-account-check

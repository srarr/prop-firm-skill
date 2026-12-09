---
name: prop-news
description: "Each trade time checked against a prop firm's news window (FTMO, The5ers or FundedNext), with the release behind any hit and the firm's rule quoted. Use when someone asks whether a trade broke a prop firm's news rule, whether they may trade around CPI, NFP or FOMC on an FTMO, The5ers or FundedNext account, or gives trade times to check."
argument-hint: "[firm and account, instrument, trade times with zone]"
disable-model-invocation: true
---

# Did these trades fall inside a news window

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, I trade XAUUSD on an FTMO account. Did any of these trades fill inside FTMO's news window: 2026-12-04 13:29 UTC, 2026-12-04 13:45 UTC and 2026-12-03 15:00 UTC? Name the release behind any that did, and quote the rule.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your firm and account type, the instrument, and your trade times with their time zone); if they'd rather see the example, ask it as written.

**Calls:** prop_news_window once per trade time, and ftmo_rules for the rule. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/news-window-trade-check

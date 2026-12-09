---
name: prop-bots
description: "Each futures prop firm's rule on bots and automated orders, then the trade copier and VPS rules of those that allow them, quoted from the firm's own pages with read dates. Use when someone asks which prop firms allow bots, algo trading, a trade copier or a VPS, or whether an EA or TradingView alerts may trade a funded account."
argument-hint: "[anything to narrow it]"
disable-model-invocation: true
---

# Which futures prop firms allow bots

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, which futures prop firms let a TradingView alert or a bot trade the account? For each one that does, check its trade copier rules and whether it allows a VPS, and quote the firm's own words with the date they were read.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (anything to narrow it, e.g. only firms that allow a VPS); if they'd rather see the example, ask it as written.

**Calls:** prop_automation_rules then prop_copy_trading_rules and prop_vps_ea_rules for each firm that allows bots. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/bot-friendly-prop-firms

---
name: prop-firms
description: "The prop firms whose own pages allow an expert adviser, a VPS, a VPN or a trade copier, for the conditions named: allowed, allowed with conditions, not settled or refused, each reading quoted with the date it was read. Use when someone is choosing a prop firm and asks which firms allow an EA, a VPS, a VPN or a trade copier, or needs a firm that allows several of them at once."
argument-hint: "[EA, VPS, VPN, trade copier; futures or forex]"
disable-model-invocation: true
---

# Prop firms by what they allow

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, which prop firms allow an expert adviser running on a VPS? I trade forex and gold on MT5. Group them by what their own pages say, tell me the conditions each one attaches, and give the date each rule was read.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (what you need allowed (an EA or bot, a VPS, a VPN, a trade copier) and the market: futures, or forex and CFDs); if they'd rather see the example, ask it as written.

**Calls:** prop_firm_finder (needs automation and vps, market cfd_forex; a trade copier or a VPN is one more need). Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/prop-firms-by-what-they-allow

---
name: prop-payout
description: "Each prop firm's payout rules applied to this cycle's gain and largest day: which firms would pay out, and the rule that blocks the others. Use when someone gives a cycle's gain and largest day and asks whether they can request a payout, which prop firm would pay them, or whether a consistency rule or a buffer blocks it."
argument-hint: "[account size, this cycle's gain, largest day]"
disable-model-invocation: true
---

# Which prop firms would pay out this cycle

Answer with ProEA's tools, not from memory: prop firm rules change every few weeks, and session times move with daylight saving.

**The question, as written for the example:** Using ProEA, compare prop firm payouts for a 100k futures account where I made USD 4,200 this cycle and my best day was USD 1,900. Which firms would pay out, and what blocks the others?

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (your account size, this cycle's gain, your largest day, and the market (futures or forex)); if they'd rather see the example, ask it as written.

**Calls:** compare_prop_firms. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each rule with the date it was read and the firm's own page; each statistic with its sample; link the proea.app page each tool names. Say once that a firm can change a rule after its read date.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

This question on the web, with what the tools count: https://proea.app/en/agents/prop-challenge-check

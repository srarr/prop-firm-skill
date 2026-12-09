---
name: prop-account
description: "Each prop account's daily results (or its trade export) read against its rules: the balance, the max loss line, what today can still lose, what is still needed to pass, the consistency cap, and how many full stops fit today's room. Use when someone asks how much their prop firm account can still lose today, how far it is from the max loss line, what it still needs to pass, or gives an account's daily results and asks where it stands."
argument-hint: "[each account: firm and size, daily results, one stop's size]"
disable-model-invocation: true
---

# What each prop account can still lose today

Answer with ProEA's tools, not from memory or with new arithmetic: a trailing max loss line, a daily limit and a consistency cap move each other, and the tool reads the account's own numbers against rules it dates.

**The question, as written for the example:** Using ProEA, read my prop accounts this morning, Friday 4 December 2026, from their daily results since Monday 30 November. Apex 50K EOD evaluation: +420, -310, +615, -900. Topstep 50K Combine: +800, +650, -400, +900. FTMO 100K 2-Step, phase 1: +1,200, -2,300, +900, -1,800. For each account: what can I lose today, what is still needed to pass, and how many full stops of USD 150 fit in today's room (USD 400 on the FTMO account)?

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (each account's firm and size (or its terms as the firm's page states them), its closed result for each trading day, today's date, and what one stop costs); if they'd rather see the example, ask it as written.

**Calls:** prop_account_status once per account, with its challenge, its days, today's date and the size of one stop: three calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply, account by account. The status line first; the balance, the max loss line and where it came from; what today can still lose and the full stops that fit; what is still needed and the consistency cap; for an account its rules ended, the day, the rule and the trade that reached the line; every note the tool gives; the rules with the date they were read, or that they are the terms as given; and `limits` in a line. Link the proea.app page the tool names (`workspace.link` opens the same account in a browser, its numbers in the link's fragment). Say once that the firm's dashboard decides.

**The rules.** A preset covers one firm and size each (the tool's input lists them). For any other firm or size, read the account's terms on the firm's own page now and send them as `rules`, in dollars for that account size; say in the answer that the terms are as you read them. **The days.** One closed result per trading day, losses negative, or the account's trade export as `trades` (then the tool reads inside each day). Send the firm dashboard's max loss line as `dashboard_floor_usd` when the human gives it.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/prop-account-status

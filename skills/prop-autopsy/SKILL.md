---
name: prop-autopsy
description: "A failed prop account's trade export read against its rules, trade by trade: the day and the rule that ended it, the trade that reached the line, and each day's close before it. Use when someone failed a prop firm challenge or lost a funded account and asks why, which day or trade ended it, or which rule it broke, and has the account's trade export."
argument-hint: "[firm and account size; attach the trade export]"
disable-model-invocation: true
---

# The day and the rule that ended a prop account

Answer with ProEA's tools, not from memory or with new arithmetic: a trailing max loss line, a daily limit and a consistency cap move each other, and the tool reads the account's own numbers against rules it dates.

**The question, as written for the example:** Using ProEA, my Topstep 50K Combine failed. The account's trade export is ./trades.csv (in a chat app, attach it or paste its text in place of the path). Read it against the Combine's rules and tell me the day and the rule that ended it, which trade of that day reached the line, and what each day before it closed at.

**The human's own case:** $ARGUMENTS

Use their values in place of the example's. If the case is empty, ask for it in one line (the firm and account size (or its terms as the firm's page states them); attach the account's trade export or paste its text in your next message); if they'd rather see the example, ask it as written.

**Calls:** prop_account_status (challenge topstep-50k, trades = the file's text; another firm or size goes in rules, as its page states them). Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply, account by account. The status line first; the balance, the max loss line and where it came from; what today can still lose and the full stops that fit; what is still needed and the consistency cap; for an account its rules ended, the day, the rule and the trade that reached the line; every note the tool gives; the rules with the date they were read, or that they are the terms as given; and `limits` in a line. Link the proea.app page the tool names (`workspace.link` opens the same account in a browser, its numbers in the link's fragment). Say once that the firm's dashboard decides.

**The file.** Send the export's text exactly as it is, never retyped rows; with a shell, read the file into the request. A plain CSV is refused once with its headings: name the close-time and the P&L column in `columns` and call again. **The rules.** A preset for the firm and size they name, else the terms from the firm's own page as `rules`.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/failed-prop-challenge-review

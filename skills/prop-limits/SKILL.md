---
name: prop-limits
description: "One row per futures prop firm: today's contract cap, how many contracts fit under the loss limits for a given stop, what holds the size down, and the date the rules were read. Use when someone asks how many contracts each futures prop firm allows, compares contract caps or scaling plans across firms, or asks which firm fits the size they trade."
argument-hint: "[account size, contract, stop]"
---

# Contract caps at every futures prop firm

Read the firm's own pages now, then answer with ProEA's tools: a firm can change a rule any day, and a reading stored even a week ago can miss it. The tools do the exact arithmetic on the terms as read and name each term that differs from ProEA's dated reading.

**The question, as written for the example:** Using ProEA, for a 50K futures prop account and a 20-point NQ stop, how many NQ or MNQ contracts fit under the loss limits at each firm ProEA tracks, on the terms each firm's own pages state today? One row per firm: today's cap, what holds the size down, the loss at the stop, and the date the rules were read.

**The human's own case:** $ARGUMENTS (or their question, when this loaded on its own)

Use their values in place of the example's. If the case is empty, ask for it in one line (your account size, contract and stop, e.g. 100K, ES, 6 points); if they'd rather see the example, ask it as written.

**Read the firm's pages, every time.** Call `prop_contract_limits` without `rule`: it answers on ProEA's dated reading and lists the firm's pages (`check_live.pages`, each with the date the firm shows it was edited and ProEA's read) and `check_live.checklist`. Read each page now with this reader, which prints the firm's edit date, then the page's text:

```bash
curl -sL 'https://help.topstep.com/en/articles/8284223-what-is-the-scaling-plan' | python3 -c 'import sys,re,html,json;t=sys.stdin.read();j=t.lstrip().startswith("{");a=json.loads(t)["article"] if j else None;m=None if j else re.search(r"\"dateModified\": ?\"([^\"]+)\"",t) or re.search(r"<time[^>]*datetime=\"([^\"]+)\"",t);d=(a.get("edited_at") or a.get("updated_at")) if j else m and m.group(1);b=None if j else re.search(r"(?s)<article.*?</article>",t);t=a["body"] if j else b.group(0) if b else t;t=re.sub(r"(?s)<(script|style).*?</\1>","",t);t=re.sub(r"(?is)<img[^>]*?\ssrc=\"([^\"]+)\"[^>]*>",lambda x:"\n[picture: "+html.unescape(x.group(1))+"]\n",t);t=re.sub(r"(?i)<br\s*/?>|</(p|li|h\d|tr|td|th|div)>","\n",t);t=html.unescape(re.sub(r"<[^>]+>"," ",t));print("Edited:",d or "not shown");print("\n".join(" ".join(l.split()) for l in t.splitlines() if l.strip()))'
```

An address with `/hc/<locale>/articles/<number>` is a Zendesk help center: fetch `https://<host>/api/v2/help_center/<locale>/articles/<number>.json`, and the reader takes that too. A line `[picture: <address>]` is a picture in the page. Where a term is in a picture (Topstep prints its scaling plan only as a chart), download it with `curl -sL '<address>' -o page-picture.png` and open the file to look at it, and say in the answer that the term came from the picture. A page the reader can't get (a few lines only, a check or block page), or a machine without `python3`: read it with your web fetch tool, ask for the exact sentences, and say in the answer that its wording came through that tool.

Then call `prop_contract_limits` again with the same inputs and `rule`, the terms as the pages state them, each from a sentence you quote, against the checklist. A term the pages don't print, or one on a page you couldn't read: leave it out and name it in `rule.not_read`, so it comes from ProEA's reading and the answer labels it (send `null` only where a page says there is none). Only for a firm whose pages can't be read at all, keep the first answer, and say that it runs on ProEA's reading and its date, not the pages today.

**Calls:** prop_contract_limits once per firm (ProEA's dated answer with the firm's pages), then again with the terms as read where your agent could read them: up to fourteen calls. Make every call the question needs. Before a loop over firms or trades, run two, check they parse, then run the rest. A fixable error names its fix: correct the input and call again.

**Answer:** one reply. Each term with the sentence it came from, its page, and the date the firm shows the page was edited; each difference `check_live` lists, and whether ProEA's reading gives the same answer (`stored_reading.same_answer`); each term in `check_live.not_read`, as not read today and taken from ProEA's reading; any firm answered on ProEA's reading, with its date; link the proea.app page each tool names. Say in a line that the firm's pages were read by your agent at the time of this answer.

**ProEA not connected?** This plugin connects it. Without the plugin: `claude mcp add --transport http --scope user proea-free https://proea.app/api/mcp`, or add `https://proea.app/api/mcp` in any app that takes MCP servers.

A real run of this question, every call and its answer: https://proea.app/en/agents/prop-contract-limits-by-firm

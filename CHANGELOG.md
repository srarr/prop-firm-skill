# Changelog

## 1.1.1

- Without an account, the server the skills call answers 10 tool calls in 24 hours for one network. The manifests and the README say so.
- claude.ai and ChatGPT call from their own cloud, where the calls without an account are shared with everyone else who uses the app: the README gives them the address that runs on a ProEA account.
- The day planner and the contract caps (`prop-day`, `prop-limits`): the first `prop_contract_limits` call answers on ProEA's dated reading and lists the firm's pages; for a firm whose pages can't be read, that first answer stands, with its date.
- The FTMO desk (`prop-desk`) puts the five checks' answers in one memo, each with its date, and no longer says go, wait or stand aside.
- A link to [srarr/proea-agent-kit](https://github.com/srarr/proea-agent-kit) for every ProEA command; CONTRIBUTING.md, a code of conduct (the Contributor Covenant 2.1), issue forms for a rule change and a wrong answer, and a pull request template. The README's Report a rule change opens the form.
- The README's lines first edited on GitHub (the free Prop Drawdown Lines script, the tagged proea.app links) are written by the site's script now, so a release keeps them. The example's page link carries the same tags.

## 1.1.0

- Four commands that read your own account: `prop-account`, `prop-mt5`, `prop-autopsy`, `prop-firms`. What today can still lose on a live account from its daily results, the same from an MT5 or cTrader account's own history, the day and the rule a failed account ended on from its trade export, and the firms whose pages allow an EA, a VPS, a VPN or a trade copier.
- They run on two tools the free server added, `prop_account_status` and `prop_firm_finder`. No account, as before.

## 1.0.1

- Every skill's description now says when it applies ("Use when someone asks …").
- The plugin manifest: a description that names the firms and the jobs, a display name ("ProEA Prop Firm Skills") and 25 keywords.

## 1.0.0

- The Challenge Time Machine (`/prop-firm-skill:prop-timemachine`) on the free server's `prop_challenge_replay`: prop challenge replay of a backtest's trades, against 7 challenges.
- 9 more commands: `prop-backtest`, `prop-day`, `prop-desk`, `prop-news`, `prop-limits`, `prop-bots`, `prop-payout`, `prop-consistency`, `prop-ruin`. `prop-consistency` reads the firm's pages at the time of the call and runs the free server's `prop_consistency_check` on an account's trade export, on the terms they state.
- A worked example on GOOG's daily prices, with its 47 trades in `examples/`.

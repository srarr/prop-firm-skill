# Changelog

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

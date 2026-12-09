# Changelog

## 1.0.1

- Every skill's description now says when it applies ("Use when someone asks …").
- The plugin manifest: a description that names the firms and the jobs, a display name ("ProEA Prop Firm Skills") and 25 keywords.

## 1.0.0

- The Challenge Time Machine (`/prop-firm-skill:prop-timemachine`) on the free server's `prop_challenge_replay`: prop challenge replay of a backtest's trades, against 7 challenges.
- 9 more commands: `prop-backtest`, `prop-day`, `prop-desk`, `prop-news`, `prop-limits`, `prop-bots`, `prop-payout`, `prop-consistency`, `prop-ruin`. `prop-consistency` reads the firm's pages at the time of the call and runs the free server's `prop_consistency_check` on an account's trade export, on the terms they state.
- A worked example on GOOG's daily prices, with its 47 trades in `examples/`.

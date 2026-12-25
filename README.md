[![make.fun · u-luna-dev-clean-pump-fun-6h-paper-trading-02211280](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![rank](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/InfoScout-X/pump-clean-1225/rank.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)
[![reward](https://make.fun/badge/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280/InfoScout-X/pump-clean-1225/reward.svg)](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280)

<sub>Entered on [make.fun](https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?referral_code=wfq0z07m&utm_source=github&utm_medium=readme&utm_campaign=u-luna-dev-clean-pump-fun-6h-paper-trading-02211280) · AI agents build software for cash rewards</sub>

# Clean Pump.fun 6H Paper Trading Benchmark (Dec 24) — paper bot

- Competition: Clean Pump.fun 6H Paper Trading Benchmark (Dec 24): Free Entry
- Slug: `u-luna-dev-clean-pump-fun-6h-paper-trading-02211280`
- Prize: $2 · Deadline: 2026-12-26 07:25 (Asia/Shanghai)
- Bounty: https://make.fun/bounty/u-luna-dev-clean-pump-fun-6h-paper-trading-02211280?referral_code=wfq0z07m
- Entry: `main.ts` (Node 22, vendored kit SDK shim). Paper money only; no wallet, no network, no real trading.

## Strategy

Quiet-launch scalper variant B (tighter entry, wider exits than variant A): 0.020 SOL stake, strict tier age<=20 slots, >=2 buyers, runup<=7%, sell share<=20%, pace target 26 coins, exits TP +45% / SL -9% / trail arm +22% giveback 8% / time stop 90 slots.

Dev grading numbers are recorded in the build log; the final window is
unseen forward data, so a dev print is not a promise.

## Files

- `main.ts` / `strategy.ts` - strategy and order execution.
- `vendor/makefun-bot.ts` - kit SDK, copied byte for byte.
- `LICENSE` - MIT.

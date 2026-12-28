# Range-Scalp Bot

*Updated Mon Dec 28 21:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 104955 | 91582 | 13373 (273) | 1 | $-28091.77 | -4.3% |
| **+10¢** | 77581 | 61909 | 15672 (334) | 2 | $-26812.75 | -5.5% |
| **+15¢** | 64878 | 48035 | 16843 (418) | 6 | $-24009.79 | -5.9% |
| **+20¢** | 57744 | 40023 | 17721 (519) | 7 | $-21597.96 | -6.0% |
| **+10¢ (15¢ stop)** | 126277 | 125908 | 369 (221) | 0 | $-44646.73 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 21:04 | +10 stop | NEAR | DOWN | 0.55 | 0.35 | -2.34 |
| 12-28 21:04 | +10 | NEAR | DOWN | 0.55 | open |  |
| 12-28 21:04 | +5 | NEAR | DOWN | 0.55 | open |  |
| 12-28 21:04 | +5 | ZEC | UP | 0.63 | 0.68 | 0.17 |
| 12-28 21:04 | +10 stop | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-28 21:04 | +20 | HYPE | UP | 0.58 | open |  |
| 12-28 21:04 | +15 | HYPE | UP | 0.58 | open |  |
| 12-28 21:04 | +10 | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-28 21:04 | +5 | HYPE | UP | 0.58 | 0.68 | 0.66 |
| 12-28 21:04 | +10 stop | DOGE | UP | 0.50 | 0.79 | 2.60 |
| 12-28 21:03 | +5 | ZEC | UP | 0.64 | 0.69 | 0.18 |
| 12-28 21:03 | +10 stop | DOGE | DOWN | 0.45 | 0.59 | 1.05 |
| 12-28 21:02 | +5 | SOL | UP | 0.60 | 0.68 | 0.47 |
| 12-28 21:02 | +5 | ZEC | UP | 0.61 | 0.66 | 0.17 |
| 12-28 21:02 | +10 stop | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-28 21:02 | +20 | NEAR | UP | 0.55 | open |  |
| 12-28 21:02 | +15 | NEAR | UP | 0.55 | 0.73 | 1.48 |
| 12-28 21:02 | +10 | NEAR | UP | 0.55 | 0.67 | 0.86 |
| 12-28 21:02 | +5 | NEAR | UP | 0.59 | 0.67 | 0.47 |
| 12-28 21:01 | +10 stop | BTC | UP | 0.58 | 0.71 | 0.97 |
| 12-28 21:01 | +20 | BTC | UP | 0.59 | open |  |
| 12-28 21:01 | +15 | BTC | UP | 0.59 | open |  |
| 12-28 21:01 | +10 | BTC | UP | 0.59 | 0.71 | 0.88 |
| 12-28 21:01 | +5 | BTC | UP | 0.59 | 0.64 | 0.16 |
| 12-28 21:01 | +10 stop | DOGE | UP | 0.70 | 0.48 | -2.53 |
| 12-28 21:01 | +20 | DOGE | UP | 0.70 | open |  |
| 12-28 21:01 | +15 | DOGE | UP | 0.70 | open |  |
| 12-28 21:01 | +10 | DOGE | UP | 0.70 | 0.81 | 0.84 |
| 12-28 21:01 | +5 | DOGE | UP | 0.70 | 0.79 | 0.63 |
| 12-28 21:01 | +10 stop | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-28 21:01 | +20 | SOL | UP | 0.71 | open |  |
| 12-28 21:01 | +15 | SOL | UP | 0.71 | open |  |
| 12-28 21:01 | +10 | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-28 21:01 | +5 | SOL | UP | 0.71 | 0.76 | 0.22 |
| 12-28 21:01 | +10 stop | ZEC | UP | 0.68 | 0.51 | -2.04 |
| 12-28 21:01 | +20 | ZEC | UP | 0.68 | open |  |
| 12-28 21:01 | +15 | ZEC | UP | 0.68 | open |  |
| 12-28 21:01 | +10 stop | BNB | UP | 0.69 | 0.51 | -2.13 |
| 12-28 21:01 | +20 | BNB | UP | 0.69 | 0.89 | 1.78 |
| 12-28 21:01 | +15 | BNB | UP | 0.69 | 0.87 | 1.57 |

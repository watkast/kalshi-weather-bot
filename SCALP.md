# Range-Scalp Bot

*Updated Sat Dec 05 19:16 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79742 | 69537 | 10205 (183) | 5 | $-21763.87 | -4.3% |
| **+10¢** | 59299 | 47352 | 11947 (229) | 6 | $-20623.53 | -5.5% |
| **+15¢** | 49671 | 36816 | 12855 (290) | 6 | $-18544.18 | -5.9% |
| **+20¢** | 44223 | 30696 | 13527 (364) | 6 | $-16790.04 | -6.1% |
| **+10¢ (15¢ stop)** | 96961 | 96719 | 242 (145) | 2 | $-35918.86 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 19:16 | +10 stop | HYPE | UP | 0.52 | open |  |
| 12-05 19:16 | +20 | HYPE | UP | 0.52 | open |  |
| 12-05 19:16 | +15 | HYPE | UP | 0.52 | open |  |
| 12-05 19:16 | +10 | HYPE | UP | 0.52 | open |  |
| 12-05 19:16 | +5 | HYPE | UP | 0.52 | 0.57 | 0.14 |
| 12-05 19:15 | +10 stop | BTC | UP | 0.59 | open |  |
| 12-05 19:15 | +20 | BTC | UP | 0.59 | open |  |
| 12-05 19:15 | +15 | BTC | UP | 0.58 | open |  |
| 12-05 19:15 | +10 | BTC | UP | 0.58 | open |  |
| 12-05 19:15 | +5 | BTC | UP | 0.58 | open |  |
| 12-05 19:15 | +10 stop | ETH | UP | 0.61 | 0.44 | -2.05 |
| 12-05 19:15 | +20 | ETH | UP | 0.61 | open |  |
| 12-05 19:15 | +15 | ETH | UP | 0.61 | open |  |
| 12-05 19:15 | +10 | ETH | UP | 0.61 | open |  |
| 12-05 19:15 | +5 | ETH | UP | 0.61 | open |  |
| 12-05 19:15 | +10 stop | DOGE | UP | 0.69 | 0.50 | -2.23 |
| 12-05 19:15 | +20 | DOGE | UP | 0.69 | open |  |
| 12-05 19:15 | +15 | DOGE | UP | 0.69 | open |  |
| 12-05 19:15 | +10 | DOGE | UP | 0.69 | open |  |
| 12-05 19:15 | +5 | DOGE | UP | 0.69 | open |  |
| 12-05 19:15 | +10 stop | SOL | UP | 0.67 | 0.46 | -2.43 |
| 12-05 19:15 | +20 | SOL | UP | 0.67 | open |  |
| 12-05 19:15 | +15 | SOL | UP | 0.67 | open |  |
| 12-05 19:15 | +10 | SOL | UP | 0.67 | open |  |
| 12-05 19:15 | +5 | SOL | UP | 0.66 | open |  |
| 12-05 19:15 | +10 stop | BNB | UP | 0.64 | 0.47 | -2.05 |
| 12-05 19:15 | +20 | BNB | UP | 0.65 | open |  |
| 12-05 19:15 | +15 | BNB | UP | 0.65 | open |  |
| 12-05 19:15 | +10 | BNB | UP | 0.65 | open |  |
| 12-05 19:15 | +5 | BNB | UP | 0.65 | open |  |
| 12-05 19:12 | +10 stop | NEAR | DOWN | 0.68 | 0.86 | 1.55 |
| 12-05 19:11 | +10 stop | NEAR | UP | 0.66 | 0.40 | -2.93 |
| 12-05 19:11 | +20 | NEAR | UP | 0.66 | 0.93 | 2.49 |
| 12-05 19:11 | +15 | NEAR | UP | 0.66 | 0.93 | 2.49 |
| 12-05 19:11 | +10 | NEAR | UP | 0.66 | 0.93 | 2.49 |
| 12-05 19:11 | +5 | NEAR | UP | 0.66 | 0.93 | 2.49 |
| 12-05 19:05 | +10 stop | BNB | DOWN | 0.65 | 0.76 | 0.81 |
| 12-05 19:05 | +20 | BNB | DOWN | 0.65 | 0.90 | 2.28 |
| 12-05 19:05 | +15 | BNB | DOWN | 0.65 | 0.84 | 1.64 |
| 12-05 19:05 | +10 | BNB | DOWN | 0.64 | 0.76 | 0.90 |

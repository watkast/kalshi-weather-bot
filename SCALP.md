# Range-Scalp Bot

*Updated Wed Dec 23 00:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96613 | 84279 | 12334 (251) | 5 | $-25968.75 | -4.3% |
| **+10¢** | 71530 | 57095 | 14435 (307) | 7 | $-24612.39 | -5.5% |
| **+15¢** | 59873 | 44342 | 15531 (391) | 8 | $-22107.05 | -5.9% |
| **+20¢** | 53229 | 36891 | 16338 (481) | 8 | $-19998.39 | -6.0% |
| **+10¢ (15¢ stop)** | 116609 | 116267 | 342 (203) | 7 | $-42107.36 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 00:05 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 12-23 00:04 | +10 stop | XRP | DOWN | 0.62 | open |  |
| 12-23 00:04 | +5 | SOL | UP | 0.53 | open |  |
| 12-23 00:04 | +10 stop | DOGE | DOWN | 0.70 | open |  |
| 12-23 00:04 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-23 00:04 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-23 00:04 | +10 | DOGE | DOWN | 0.70 | open |  |
| 12-23 00:04 | +5 | DOGE | DOWN | 0.70 | 0.76 | 0.32 |
| 12-23 00:03 | +5 | BNB | UP | 0.65 | open |  |
| 12-23 00:03 | +10 stop | ETH | DOWN | 0.49 | 0.64 | 1.15 |
| 12-23 00:03 | +10 stop | HYPE | DOWN | 0.63 | 0.76 | 1.00 |
| 12-23 00:03 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-23 00:03 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-23 00:03 | +10 | HYPE | DOWN | 0.62 | 0.76 | 1.10 |
| 12-23 00:03 | +5 | HYPE | DOWN | 0.62 | 0.71 | 0.58 |
| 12-23 00:02 | +5 | XRP | DOWN | 0.65 | open |  |
| 12-23 00:02 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 12-23 00:02 | +10 stop | NEAR | DOWN | 0.57 | open |  |
| 12-23 00:02 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-23 00:02 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-23 00:02 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-23 00:02 | +5 | NEAR | DOWN | 0.57 | 0.63 | 0.25 |
| 12-23 00:02 | +10 stop | XRP | DOWN | 0.69 | 0.52 | -2.03 |
| 12-23 00:02 | +10 | XRP | DOWN | 0.69 | open |  |
| 12-23 00:02 | +10 stop | BNB | UP | 0.58 | open |  |
| 12-23 00:02 | +20 | BNB | UP | 0.58 | open |  |
| 12-23 00:02 | +15 | BNB | UP | 0.58 | open |  |
| 12-23 00:02 | +10 | BNB | UP | 0.58 | open |  |
| 12-23 00:02 | +5 | BNB | UP | 0.58 | 0.65 | 0.36 |
| 12-23 00:02 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.22 |
| 12-23 00:01 | +5 | XRP | DOWN | 0.62 | 0.67 | 0.17 |
| 12-23 00:01 | +10 stop | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +20 | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +15 | ZEC | DOWN | 0.58 | 0.81 | 2.02 |
| 12-23 00:01 | +10 | ZEC | DOWN | 0.57 | 0.81 | 2.11 |
| 12-23 00:01 | +5 | ZEC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-23 00:01 | +10 stop | BTC | UP | 0.61 | 0.42 | -2.25 |
| 12-23 00:01 | +20 | BTC | UP | 0.61 | open |  |
| 12-23 00:01 | +15 | BTC | UP | 0.61 | open |  |
| 12-23 00:01 | +10 | BTC | UP | 0.60 | open |  |

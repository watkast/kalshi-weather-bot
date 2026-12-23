# Range-Scalp Bot

*Updated Wed Dec 23 02:07 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 96749 | 84404 | 12345 (251) | 2 | $-25965.65 | -4.3% |
| **+10¢** | 71635 | 57190 | 14445 (307) | 2 | $-24575.39 | -5.5% |
| **+15¢** | 59968 | 44427 | 15541 (391) | 3 | $-22028.11 | -5.9% |
| **+20¢** | 53320 | 36973 | 16347 (481) | 3 | $-19881.40 | -5.9% |
| **+10¢ (15¢ stop)** | 116755 | 116413 | 342 (203) | 0 | $-42080.26 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 02:04 | +10 stop | ZEC | DOWN | 0.68 | 0.83 | 1.24 |
| 12-23 02:04 | +5 | NEAR | DOWN | 0.61 | 0.73 | 0.89 |
| 12-23 02:02 | +10 stop | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-23 02:02 | +10 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-23 02:02 | +5 | BTC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-23 02:02 | +10 stop | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-23 02:02 | +10 | ETH | DOWN | 0.70 | 0.82 | 0.94 |
| 12-23 02:02 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-23 02:02 | +5 | XRP | UP | 0.52 | open |  |
| 12-23 02:02 | +10 stop | DOGE | DOWN | 0.62 | 0.73 | 0.79 |
| 12-23 02:02 | +20 | DOGE | DOWN | 0.61 | 0.84 | 2.03 |
| 12-23 02:02 | +15 | DOGE | DOWN | 0.62 | 0.84 | 1.97 |
| 12-23 02:02 | +10 | DOGE | DOWN | 0.62 | 0.73 | 0.80 |
| 12-23 02:02 | +5 | DOGE | DOWN | 0.61 | 0.68 | 0.41 |
| 12-23 02:02 | +10 stop | BNB | DOWN | 0.70 | 0.84 | 1.15 |
| 12-23 02:02 | +20 | BNB | DOWN | 0.70 | 0.93 | 2.10 |
| 12-23 02:02 | +15 | BNB | DOWN | 0.69 | 0.93 | 2.15 |
| 12-23 02:02 | +10 | BNB | DOWN | 0.69 | 0.84 | 1.20 |
| 12-23 02:02 | +5 | BNB | DOWN | 0.70 | 0.76 | 0.32 |
| 12-23 02:02 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-23 02:02 | +20 | HYPE | DOWN | 0.65 | 0.86 | 1.85 |
| 12-23 02:02 | +15 | HYPE | DOWN | 0.65 | 0.82 | 1.43 |
| 12-23 02:02 | +10 | HYPE | DOWN | 0.65 | 0.76 | 0.81 |
| 12-23 02:02 | +5 | HYPE | DOWN | 0.65 | 0.72 | 0.39 |
| 12-23 02:02 | +10 stop | XRP | UP | 0.56 | 0.35 | -2.44 |
| 12-23 02:02 | +10 | XRP | UP | 0.56 | open |  |
| 12-23 02:02 | +5 | XRP | UP | 0.56 | 0.62 | 0.22 |
| 12-23 02:01 | +10 stop | ZEC | UP | 0.60 | 0.41 | -2.24 |
| 12-23 02:01 | +10 | ZEC | UP | 0.60 | open |  |
| 12-23 02:01 | +5 | ZEC | UP | 0.60 | open |  |
| 12-23 02:01 | +10 stop | BTC | UP | 0.45 | 0.56 | 0.74 |
| 12-23 02:01 | +20 | BTC | UP | 0.45 | open |  |
| 12-23 02:01 | +15 | BTC | UP | 0.46 | open |  |
| 12-23 02:01 | +10 | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-23 02:01 | +5 | BTC | UP | 0.46 | 0.56 | 0.64 |
| 12-23 02:01 | +10 stop | ETH | UP | 0.46 | 0.59 | 0.95 |
| 12-23 02:01 | +20 | ETH | UP | 0.46 | open |  |
| 12-23 02:01 | +15 | ETH | UP | 0.46 | open |  |
| 12-23 02:01 | +10 | ETH | UP | 0.46 | 0.59 | 0.95 |
| 12-23 02:01 | +5 | ETH | UP | 0.46 | 0.59 | 0.95 |

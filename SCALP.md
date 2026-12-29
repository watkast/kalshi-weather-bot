# Range-Scalp Bot

*Updated Tue Dec 29 01:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105177 | 91766 | 13411 (273) | 6 | $-28230.01 | -4.3% |
| **+10¢** | 77738 | 62021 | 15717 (336) | 8 | $-26961.57 | -5.5% |
| **+15¢** | 65020 | 48130 | 16890 (420) | 8 | $-24142.57 | -5.9% |
| **+20¢** | 57872 | 40104 | 17768 (521) | 8 | $-21714.00 | -6.0% |
| **+10¢ (15¢ stop)** | 126549 | 126180 | 369 (221) | 5 | $-44756.39 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 01:03 | +10 stop | BNB | DOWN | 0.66 | 0.76 | 0.71 |
| 12-29 01:03 | +10 stop | ETH | DOWN | 0.54 | 0.67 | 0.96 |
| 12-29 01:03 | +10 stop | NEAR | DOWN | 0.56 | open |  |
| 12-29 01:03 | +10 stop | ZEC | DOWN | 0.58 | open |  |
| 12-29 01:02 | +5 | BNB | DOWN | 0.67 | 0.76 | 0.61 |
| 12-29 01:02 | +5 | HYPE | DOWN | 0.58 | open |  |
| 12-29 01:02 | +5 | NEAR | DOWN | 0.61 | open |  |
| 12-29 01:02 | +10 | BTC | DOWN | 0.67 | open |  |
| 12-29 01:02 | +5 | BTC | DOWN | 0.67 | 0.76 | 0.61 |
| 12-29 01:02 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-29 01:02 | +10 stop | XRP | DOWN | 0.59 | open |  |
| 12-29 01:02 | +10 stop | BTC | DOWN | 0.70 | open |  |
| 12-29 01:02 | +20 | BTC | DOWN | 0.70 | open |  |
| 12-29 01:02 | +15 | BTC | DOWN | 0.70 | open |  |
| 12-29 01:01 | +10 stop | BNB | UP | 0.54 | 0.33 | -2.42 |
| 12-29 01:01 | +20 | BNB | UP | 0.54 | open |  |
| 12-29 01:01 | +15 | BNB | UP | 0.54 | open |  |
| 12-29 01:01 | +10 | BNB | UP | 0.54 | open |  |
| 12-29 01:01 | +5 | BNB | UP | 0.54 | 0.61 | 0.37 |
| 12-29 01:01 | +10 stop | DOGE | UP | 0.58 | 0.43 | -1.86 |
| 12-29 01:01 | +20 | DOGE | UP | 0.58 | open |  |
| 12-29 01:01 | +15 | DOGE | UP | 0.58 | open |  |
| 12-29 01:01 | +10 | DOGE | UP | 0.58 | open |  |
| 12-29 01:01 | +5 | DOGE | UP | 0.58 | open |  |
| 12-29 01:01 | +10 stop | ETH | UP | 0.62 | 0.40 | -2.54 |
| 12-29 01:01 | +20 | ETH | UP | 0.62 | open |  |
| 12-29 01:01 | +15 | ETH | UP | 0.62 | open |  |
| 12-29 01:01 | +10 | ETH | UP | 0.62 | open |  |
| 12-29 01:01 | +5 | ETH | UP | 0.62 | open |  |
| 12-29 01:01 | +10 stop | HYPE | UP | 0.50 | open |  |
| 12-29 01:01 | +20 | HYPE | UP | 0.50 | open |  |
| 12-29 01:01 | +15 | HYPE | UP | 0.50 | open |  |
| 12-29 01:01 | +10 | HYPE | UP | 0.50 | open |  |
| 12-29 01:01 | +5 | HYPE | UP | 0.51 | 0.59 | 0.45 |
| 12-29 01:01 | +10 stop | NEAR | UP | 0.65 | 0.43 | -2.54 |
| 12-29 01:01 | +20 | NEAR | UP | 0.65 | open |  |
| 12-29 01:01 | +15 | NEAR | UP | 0.63 | open |  |
| 12-29 01:01 | +10 | NEAR | UP | 0.63 | open |  |
| 12-29 01:01 | +5 | NEAR | UP | 0.63 | 0.68 | 0.17 |
| 12-29 01:01 | +10 stop | XRP | UP | 0.61 | 0.45 | -1.95 |

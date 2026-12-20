# Range-Scalp Bot

*Updated Sun Dec 20 09:10 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 92984 | 81108 | 11876 (242) | 8 | $-24980.31 | -4.3% |
| **+10¢** | 68933 | 55039 | 13894 (299) | 9 | $-23584.55 | -5.4% |
| **+15¢** | 57697 | 42743 | 14954 (382) | 9 | $-21168.29 | -5.8% |
| **+20¢** | 51321 | 35598 | 15723 (466) | 9 | $-19086.81 | -5.9% |
| **+10¢ (15¢ stop)** | 112431 | 112108 | 323 (194) | 0 | $-40701.60 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-20 09:09 | +10 stop | ZEC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-20 09:07 | +10 stop | SOL | DOWN | 0.70 | 0.48 | -2.53 |
| 12-20 09:06 | +10 stop | ETH | DOWN | 0.56 | 0.73 | 1.38 |
| 12-20 09:06 | +10 stop | BNB | DOWN | 0.68 | 0.88 | 1.76 |
| 12-20 09:06 | +10 stop | NEAR | DOWN | 0.61 | 0.80 | 1.61 |
| 12-20 09:06 | +5 | ZEC | UP | 0.66 | open |  |
| 12-20 09:06 | +5 | HYPE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 09:05 | +10 stop | DOGE | DOWN | 0.63 | 0.73 | 0.69 |
| 12-20 09:05 | +10 stop | ETH | UP | 0.68 | 0.42 | -2.94 |
| 12-20 09:05 | +20 | ETH | UP | 0.68 | open |  |
| 12-20 09:05 | +15 | ETH | UP | 0.68 | open |  |
| 12-20 09:05 | +10 | ETH | UP | 0.68 | open |  |
| 12-20 09:05 | +5 | ETH | UP | 0.68 | open |  |
| 12-20 09:05 | +10 stop | BTC | DOWN | 0.63 | 0.74 | 0.79 |
| 12-20 09:04 | +10 stop | XRP | DOWN | 0.58 | 0.68 | 0.66 |
| 12-20 09:04 | +10 stop | SOL | UP | 0.69 | 0.49 | -2.33 |
| 12-20 09:04 | +20 | SOL | UP | 0.69 | open |  |
| 12-20 09:04 | +15 | SOL | UP | 0.69 | open |  |
| 12-20 09:04 | +10 | SOL | UP | 0.69 | open |  |
| 12-20 09:04 | +5 | SOL | UP | 0.69 | open |  |
| 12-20 09:04 | +10 stop | NEAR | UP | 0.58 | 0.40 | -2.13 |
| 12-20 09:04 | +10 stop | ZEC | UP | 0.70 | 0.53 | -2.03 |
| 12-20 09:04 | +20 | ZEC | UP | 0.70 | open |  |
| 12-20 09:04 | +15 | ZEC | UP | 0.70 | open |  |
| 12-20 09:04 | +10 | ZEC | UP | 0.70 | open |  |
| 12-20 09:04 | +5 | ZEC | UP | 0.70 | 0.76 | 0.32 |
| 12-20 09:04 | +5 | BNB | UP | 0.64 | open |  |
| 12-20 09:03 | +10 stop | HYPE | DOWN | 0.66 | 0.76 | 0.71 |
| 12-20 09:03 | +10 stop | BNB | UP | 0.62 | 0.45 | -2.05 |
| 12-20 09:03 | +20 | BNB | UP | 0.62 | open |  |
| 12-20 09:03 | +15 | BNB | UP | 0.62 | open |  |
| 12-20 09:03 | +10 | BNB | UP | 0.62 | open |  |
| 12-20 09:03 | +5 | BNB | UP | 0.62 | 0.67 | 0.17 |
| 12-20 09:03 | +5 | HYPE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-20 09:03 | +10 stop | XRP | UP | 0.62 | 0.46 | -1.95 |
| 12-20 09:03 | +20 | XRP | UP | 0.62 | open |  |
| 12-20 09:03 | +15 | XRP | UP | 0.62 | open |  |
| 12-20 09:03 | +10 | XRP | UP | 0.62 | open |  |
| 12-20 09:03 | +5 | XRP | UP | 0.62 | open |  |
| 12-20 09:02 | +10 stop | HYPE | UP | 0.57 | 0.41 | -1.95 |

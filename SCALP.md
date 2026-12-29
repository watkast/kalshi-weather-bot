# Range-Scalp Bot

*Updated Tue Dec 29 06:23 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105374 | 91928 | 13446 (277) | 4 | $-28324.62 | -4.3% |
| **+10¢** | 77892 | 62134 | 15758 (343) | 5 | $-27024.66 | -5.5% |
| **+15¢** | 65148 | 48215 | 16933 (427) | 6 | $-24205.55 | -5.9% |
| **+20¢** | 57988 | 40176 | 17812 (528) | 6 | $-21767.52 | -6.0% |
| **+10¢ (15¢ stop)** | 126812 | 126438 | 374 (222) | 4 | $-44890.55 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 06:23 | +5 | XRP | DOWN | 0.69 | open |  |
| 12-29 06:23 | +10 stop | SOL | UP | 0.43 | 0.60 | 1.35 |
| 12-29 06:23 | +10 stop | BTC | UP | 0.56 | open |  |
| 12-29 06:22 | +10 stop | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-29 06:22 | +10 | XRP | DOWN | 0.54 | 0.67 | 0.96 |
| 12-29 06:22 | +5 | XRP | DOWN | 0.54 | 0.62 | 0.45 |
| 12-29 06:22 | +10 stop | BNB | DOWN | 0.55 | open |  |
| 12-29 06:22 | +20 | BNB | DOWN | 0.55 | open |  |
| 12-29 06:22 | +15 | BNB | DOWN | 0.55 | open |  |
| 12-29 06:22 | +10 | BNB | DOWN | 0.55 | open |  |
| 12-29 06:22 | +5 | BNB | DOWN | 0.55 | 0.64 | 0.55 |
| 12-29 06:22 | +10 stop | ETH | UP | 0.63 | open |  |
| 12-29 06:22 | +10 stop | HYPE | DOWN | 0.60 | open |  |
| 12-29 06:22 | +10 | HYPE | DOWN | 0.59 | open |  |
| 12-29 06:22 | +5 | HYPE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-29 06:21 | +10 stop | BTC | DOWN | 0.49 | 0.33 | -1.94 |
| 12-29 06:21 | +10 stop | BTC | UP | 0.49 | 0.64 | 1.15 |
| 12-29 06:21 | +10 stop | HYPE | DOWN | 0.67 | 0.77 | 0.71 |
| 12-29 06:21 | +20 | HYPE | DOWN | 0.68 | open |  |
| 12-29 06:21 | +15 | HYPE | DOWN | 0.69 | open |  |
| 12-29 06:21 | +10 | HYPE | DOWN | 0.67 | 0.77 | 0.73 |
| 12-29 06:21 | +5 | HYPE | DOWN | 0.67 | 0.74 | 0.42 |
| 12-29 06:21 | +10 stop | SOL | UP | 0.70 | 0.50 | -2.33 |
| 12-29 06:21 | +20 | SOL | UP | 0.70 | open |  |
| 12-29 06:21 | +15 | SOL | UP | 0.70 | open |  |
| 12-29 06:21 | +10 | SOL | UP | 0.70 | open |  |
| 12-29 06:21 | +5 | SOL | UP | 0.70 | open |  |
| 12-29 06:21 | +10 stop | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-29 06:21 | +20 | XRP | DOWN | 0.64 | open |  |
| 12-29 06:21 | +15 | XRP | DOWN | 0.64 | open |  |
| 12-29 06:21 | +10 | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-29 06:21 | +5 | XRP | DOWN | 0.64 | 0.75 | 0.79 |
| 12-29 06:20 | +10 stop | ETH | UP | 0.68 | 0.52 | -1.94 |
| 12-29 06:20 | +10 stop | ETH | DOWN | 0.46 | 0.62 | 1.25 |
| 12-29 06:19 | +10 stop | BTC | DOWN | 0.62 | 0.36 | -2.94 |
| 12-29 06:19 | +15 | BTC | DOWN | 0.62 | open |  |
| 12-29 06:19 | +10 | BTC | DOWN | 0.62 | open |  |
| 12-29 06:19 | +5 | BTC | DOWN | 0.62 | open |  |
| 12-29 06:18 | +10 stop | ETH | DOWN | 0.67 | 0.51 | -1.94 |
| 12-29 06:18 | +10 | ETH | DOWN | 0.67 | open |  |

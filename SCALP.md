# Range-Scalp Bot

*Updated Tue Dec 01 05:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 76988 | 67136 | 9852 (172) | 1 | $-20990.76 | -4.3% |
| **+10¢** | 57320 | 45808 | 11512 (219) | 1 | $-19664.46 | -5.5% |
| **+15¢** | 48002 | 35608 | 12394 (279) | 2 | $-17683.80 | -5.9% |
| **+20¢** | 42712 | 29672 | 13040 (348) | 2 | $-16010.25 | -6.0% |
| **+10¢ (15¢ stop)** | 93780 | 93551 | 229 (138) | 2 | $-34866.03 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-01 05:37 | +10 stop | ETH | DOWN | 0.71 | open |  |
| 12-01 05:36 | +5 | ZEC | UP | 0.63 | open |  |
| 12-01 05:36 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-01 05:36 | +5 | ETH | DOWN | 0.67 | 0.79 | 0.92 |
| 12-01 05:35 | +10 stop | BTC | DOWN | 0.67 | 0.78 | 0.81 |
| 12-01 05:35 | +5 | ZEC | UP | 0.58 | 0.63 | 0.15 |
| 12-01 05:34 | +5 | ETH | DOWN | 0.59 | 0.64 | 0.16 |
| 12-01 05:33 | +10 stop | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-01 05:33 | +15 | XRP | DOWN | 0.68 | 0.83 | 1.24 |
| 12-01 05:33 | +10 | XRP | DOWN | 0.69 | 0.83 | 1.15 |
| 12-01 05:33 | +10 stop | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-01 05:33 | +10 | ETH | DOWN | 0.62 | 0.79 | 1.41 |
| 12-01 05:33 | +5 | ETH | DOWN | 0.62 | 0.68 | 0.27 |
| 12-01 05:33 | +5 | XRP | DOWN | 0.68 | 0.77 | 0.61 |
| 12-01 05:32 | +5 | ETH | DOWN | 0.58 | 0.64 | 0.25 |
| 12-01 05:32 | +10 stop | SOL | DOWN | 0.58 | 0.69 | 0.77 |
| 12-01 05:31 | +10 stop | BTC | UP | 0.48 | 0.33 | -1.84 |
| 12-01 05:31 | +10 stop | HYPE | UP | 0.64 | 0.78 | 1.10 |
| 12-01 05:31 | +20 | HYPE | UP | 0.64 | 0.85 | 1.84 |
| 12-01 05:31 | +15 | HYPE | UP | 0.64 | 0.81 | 1.42 |
| 12-01 05:31 | +10 | HYPE | UP | 0.64 | 0.78 | 1.10 |
| 12-01 05:31 | +5 | HYPE | UP | 0.65 | 0.73 | 0.50 |
| 12-01 05:31 | +10 stop | BNB | DOWN | 0.54 | 0.66 | 0.86 |
| 12-01 05:31 | +10 stop | ZEC | UP | 0.62 | open |  |
| 12-01 05:31 | +5 | ZEC | UP | 0.64 | 0.70 | 0.28 |
| 12-01 05:31 | +10 stop | XRP | DOWN | 0.54 | 0.68 | 1.06 |
| 12-01 05:31 | +20 | XRP | DOWN | 0.54 | 0.77 | 1.99 |
| 12-01 05:31 | +15 | XRP | DOWN | 0.54 | 0.71 | 1.37 |
| 12-01 05:31 | +10 | XRP | DOWN | 0.54 | 0.68 | 1.06 |
| 12-01 05:31 | +5 | XRP | DOWN | 0.54 | 0.59 | 0.15 |
| 12-01 05:31 | +10 stop | ETH | DOWN | 0.53 | 0.64 | 0.75 |
| 12-01 05:31 | +20 | ETH | DOWN | 0.54 | 0.79 | 2.20 |
| 12-01 05:31 | +15 | ETH | DOWN | 0.54 | 0.71 | 1.37 |
| 12-01 05:31 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-01 05:31 | +5 | ETH | DOWN | 0.54 | 0.62 | 0.45 |
| 12-01 05:30 | +10 stop | BNB | DOWN | 0.70 | 0.55 | -1.83 |
| 12-01 05:30 | +20 | BNB | DOWN | 0.71 | 0.94 | 2.16 |
| 12-01 05:30 | +15 | BNB | DOWN | 0.71 | 0.86 | 1.29 |
| 12-01 05:30 | +10 | BNB | DOWN | 0.71 | 0.84 | 1.05 |
| 12-01 05:30 | +5 | BNB | DOWN | 0.71 | 0.84 | 1.05 |

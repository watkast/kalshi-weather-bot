# Range-Scalp Bot

*Updated Fri Dec 25 03:05 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99561 | 86844 | 12717 (258) | 3 | $-26839.33 | -4.3% |
| **+10¢** | 73677 | 58790 | 14887 (315) | 3 | $-25508.42 | -5.5% |
| **+15¢** | 61655 | 45658 | 15997 (399) | 4 | $-22779.87 | -5.9% |
| **+20¢** | 54832 | 38000 | 16832 (495) | 4 | $-20566.18 | -6.0% |
| **+10¢ (15¢ stop)** | 119979 | 119627 | 352 (209) | 2 | $-43031.96 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 03:04 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-25 03:03 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-25 03:03 | +10 stop | BNB | DOWN | 0.63 | open |  |
| 12-25 03:03 | +20 | BNB | DOWN | 0.61 | open |  |
| 12-25 03:03 | +15 | BNB | DOWN | 0.61 | open |  |
| 12-25 03:03 | +10 | BNB | DOWN | 0.61 | open |  |
| 12-25 03:03 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-25 03:02 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +20 | SOL | DOWN | 0.68 | open |  |
| 12-25 03:02 | +15 | SOL | DOWN | 0.68 | open |  |
| 12-25 03:02 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +5 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +5 | ZEC | DOWN | 0.71 | open |  |
| 12-25 03:02 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-25 03:02 | +20 | HYPE | DOWN | 0.62 | open |  |
| 12-25 03:02 | +15 | HYPE | DOWN | 0.62 | open |  |
| 12-25 03:02 | +10 | HYPE | DOWN | 0.62 | open |  |
| 12-25 03:02 | +5 | HYPE | DOWN | 0.62 | open |  |
| 12-25 03:01 | +10 stop | NEAR | DOWN | 0.69 | 0.83 | 1.15 |
| 12-25 03:01 | +20 | NEAR | DOWN | 0.69 | 0.90 | 1.90 |
| 12-25 03:01 | +15 | NEAR | DOWN | 0.69 | 0.88 | 1.67 |
| 12-25 03:01 | +10 | NEAR | DOWN | 0.69 | 0.83 | 1.15 |
| 12-25 03:01 | +5 | NEAR | DOWN | 0.69 | 0.78 | 0.62 |
| 12-25 03:01 | +10 stop | ZEC | DOWN | 0.66 | open |  |
| 12-25 03:01 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-25 03:01 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-25 03:01 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-25 03:01 | +5 | ZEC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-25 02:56 | +10 stop | HYPE | DOWN | 0.54 | 0.72 | 1.47 |
| 12-25 02:56 | +5 | HYPE | DOWN | 0.53 | 0.60 | 0.36 |
| 12-25 02:54 | +10 stop | HYPE | DOWN | 0.65 | 0.75 | 0.70 |
| 12-25 02:54 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-25 02:51 | +10 stop | NEAR | DOWN | 0.70 | 0.81 | 0.84 |
| 12-25 02:51 | +20 | NEAR | DOWN | 0.70 | 0.91 | 1.87 |
| 12-25 02:51 | +15 | NEAR | DOWN | 0.71 | 0.87 | 1.38 |
| 12-25 02:51 | +10 | NEAR | DOWN | 0.71 | 0.81 | 0.75 |
| 12-25 02:51 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.23 |
| 12-25 02:48 | +5 | HYPE | DOWN | 0.71 | 0.79 | 0.53 |
| 12-25 02:48 | +10 stop | HYPE | DOWN | 0.71 | 0.55 | -1.93 |
| 12-25 02:47 | +10 stop | BTC | DOWN | 0.64 | 0.75 | 0.79 |

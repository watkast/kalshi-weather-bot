# Range-Scalp Bot

*Updated Fri Dec 25 03:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99567 | 86849 | 12718 (258) | 0 | $-26842.45 | -4.3% |
| **+10¢** | 73683 | 58795 | 14888 (315) | 0 | $-25509.20 | -5.5% |
| **+15¢** | 61661 | 45663 | 15998 (399) | 0 | $-22778.53 | -5.9% |
| **+20¢** | 54838 | 38005 | 16833 (495) | 0 | $-20562.92 | -6.0% |
| **+10¢ (15¢ stop)** | 119989 | 119637 | 352 (209) | 0 | $-43038.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 03:10 | +10 stop | ZEC | DOWN | 0.55 | 0.72 | 1.37 |
| 12-25 03:09 | +10 stop | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-25 03:07 | +10 stop | BNB | UP | 0.62 | 0.43 | -2.25 |
| 12-25 03:06 | +10 stop | BNB | UP | 0.44 | 0.55 | 0.74 |
| 12-25 03:06 | +10 stop | ZEC | UP | 0.65 | 0.41 | -2.73 |
| 12-25 03:05 | +10 stop | XRP | DOWN | 0.70 | 0.52 | -2.13 |
| 12-25 03:05 | +20 | XRP | DOWN | 0.70 | 0.92 | 1.97 |
| 12-25 03:05 | +15 | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-25 03:05 | +10 | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-25 03:05 | +5 | XRP | DOWN | 0.70 | 0.86 | 1.36 |
| 12-25 03:05 | +10 stop | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-25 03:05 | +20 | BTC | DOWN | 0.65 | 0.86 | 1.85 |
| 12-25 03:05 | +15 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-25 03:05 | +10 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-25 03:05 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-25 03:05 | +10 stop | SOL | DOWN | 0.64 | 0.78 | 1.10 |
| 12-25 03:05 | +10 | SOL | DOWN | 0.64 | 0.78 | 1.10 |
| 12-25 03:05 | +5 | SOL | DOWN | 0.64 | 0.73 | 0.59 |
| 12-25 03:04 | +5 | BNB | DOWN | 0.64 | 0.72 | 0.48 |
| 12-25 03:03 | +5 | BNB | DOWN | 0.63 | 0.68 | 0.17 |
| 12-25 03:03 | +10 stop | BNB | DOWN | 0.63 | 0.40 | -2.64 |
| 12-25 03:03 | +20 | BNB | DOWN | 0.61 | 0.81 | 1.72 |
| 12-25 03:03 | +15 | BNB | DOWN | 0.61 | 0.81 | 1.72 |
| 12-25 03:03 | +10 | BNB | DOWN | 0.61 | 0.72 | 0.78 |
| 12-25 03:03 | +5 | BNB | DOWN | 0.61 | 0.69 | 0.48 |
| 12-25 03:02 | +10 stop | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +20 | SOL | DOWN | 0.68 | 0.94 | 2.34 |
| 12-25 03:02 | +15 | SOL | DOWN | 0.68 | 0.86 | 1.55 |
| 12-25 03:02 | +10 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +5 | SOL | DOWN | 0.68 | 0.78 | 0.71 |
| 12-25 03:02 | +5 | ZEC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-25 03:02 | +10 stop | HYPE | DOWN | 0.62 | 0.47 | -1.85 |
| 12-25 03:02 | +20 | HYPE | DOWN | 0.62 | yes | -6.37 |
| 12-25 03:02 | +15 | HYPE | DOWN | 0.62 | yes | -6.37 |
| 12-25 03:02 | +10 | HYPE | DOWN | 0.62 | yes | -6.37 |
| 12-25 03:02 | +5 | HYPE | DOWN | 0.62 | yes | -6.37 |
| 12-25 03:01 | +10 stop | NEAR | DOWN | 0.69 | 0.83 | 1.15 |
| 12-25 03:01 | +20 | NEAR | DOWN | 0.69 | 0.90 | 1.90 |
| 12-25 03:01 | +15 | NEAR | DOWN | 0.69 | 0.88 | 1.67 |
| 12-25 03:01 | +10 | NEAR | DOWN | 0.69 | 0.83 | 1.15 |

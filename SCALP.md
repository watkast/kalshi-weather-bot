# Range-Scalp Bot

*Updated Wed Dec 16 06:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87023 | 75887 | 11136 (218) | 2 | $-23602.46 | -4.3% |
| **+10¢** | 64596 | 51571 | 13025 (272) | 2 | $-22238.67 | -5.5% |
| **+15¢** | 54075 | 40052 | 14023 (346) | 2 | $-20087.63 | -5.9% |
| **+20¢** | 48126 | 33376 | 14750 (426) | 2 | $-18142.61 | -6.0% |
| **+10¢ (15¢ stop)** | 105458 | 105166 | 292 (177) | 0 | $-38570.05 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 06:13 | +10 stop | DOGE | UP | 0.71 | 0.08 | -6.50 |
| 12-16 06:13 | +20 | DOGE | UP | 0.70 | open |  |
| 12-16 06:13 | +15 | DOGE | UP | 0.71 | open |  |
| 12-16 06:13 | +10 | DOGE | UP | 0.71 | open |  |
| 12-16 06:13 | +5 | DOGE | UP | 0.71 | open |  |
| 12-16 06:13 | +10 stop | BTC | UP | 0.57 | 0.06 | -5.32 |
| 12-16 06:13 | +20 | BTC | UP | 0.57 | open |  |
| 12-16 06:13 | +15 | BTC | UP | 0.57 | open |  |
| 12-16 06:13 | +10 | BTC | UP | 0.57 | open |  |
| 12-16 06:13 | +5 | BTC | UP | 0.57 | open |  |
| 12-16 06:13 | +10 stop | BNB | UP | 0.64 | 0.86 | 1.94 |
| 12-16 06:13 | +10 stop | XRP | DOWN | 0.62 | 0.30 | -3.52 |
| 12-16 06:12 | +10 stop | BNB | DOWN | 0.40 | 0.65 | 2.14 |
| 12-16 06:12 | +10 stop | XRP | UP | 0.41 | 0.57 | 1.25 |
| 12-16 06:12 | +5 | ETH | UP | 0.32 | 0.61 | 2.58 |
| 12-16 06:12 | +10 stop | ETH | UP | 0.40 | 0.61 | 1.76 |
| 12-16 06:12 | +20 | ETH | UP | 0.40 | 0.61 | 1.76 |
| 12-16 06:12 | +15 | ETH | UP | 0.40 | 0.61 | 1.76 |
| 12-16 06:12 | +10 | ETH | UP | 0.41 | 0.61 | 1.66 |
| 12-16 06:12 | +10 stop | ZEC | UP | 0.43 | 0.55 | 0.84 |
| 12-16 06:11 | +10 stop | ETH | DOWN | 0.37 | 0.69 | 2.89 |
| 12-16 06:11 | +20 | ETH | DOWN | 0.37 | 0.69 | 2.88 |
| 12-16 06:11 | +15 | ETH | DOWN | 0.37 | 0.69 | 2.88 |
| 12-16 06:11 | +10 | ETH | DOWN | 0.37 | 0.69 | 2.88 |
| 12-16 06:11 | +10 stop | XRP | DOWN | 0.61 | 0.43 | -2.15 |
| 12-16 06:11 | +20 | XRP | DOWN | 0.61 | 0.99 | 3.66 |
| 12-16 06:11 | +15 | XRP | DOWN | 0.61 | 0.99 | 3.66 |
| 12-16 06:11 | +10 | XRP | DOWN | 0.61 | 0.99 | 3.66 |
| 12-16 06:11 | +5 | XRP | DOWN | 0.61 | 0.99 | 3.66 |
| 12-16 06:11 | +10 stop | BNB | DOWN | 0.64 | 0.24 | -4.30 |
| 12-16 06:11 | +20 | BNB | DOWN | 0.65 | 1.00 | 3.32 |
| 12-16 06:11 | +15 | BNB | DOWN | 0.66 | 1.00 | 3.22 |
| 12-16 06:11 | +10 | BNB | DOWN | 0.66 | 1.00 | 3.22 |
| 12-16 06:11 | +5 | BNB | DOWN | 0.66 | 1.00 | 3.22 |
| 12-16 06:10 | +10 stop | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-16 06:10 | +5 | BTC | DOWN | 0.59 | 0.77 | 1.50 |
| 12-16 06:09 | +10 stop | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 06:09 | +10 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 06:09 | +5 | BNB | DOWN | 0.68 | 0.78 | 0.71 |
| 12-16 06:09 | +10 stop | DOGE | DOWN | 0.63 | 0.43 | -2.35 |

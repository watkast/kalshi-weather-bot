# Range-Scalp Bot

*Updated Wed Dec 30 13:15 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106851 | 93223 | 13628 (282) | 1 | $-28652.29 | -4.3% |
| **+10¢** | 78998 | 63021 | 15977 (351) | 2 | $-27313.33 | -5.5% |
| **+15¢** | 66064 | 48890 | 17174 (441) | 3 | $-24494.73 | -5.9% |
| **+20¢** | 58789 | 40726 | 18063 (543) | 3 | $-22041.60 | -6.0% |
| **+10¢ (15¢ stop)** | 128511 | 128124 | 387 (232) | 0 | $-45397.76 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 13:08 | +10 stop | DOGE | UP | 0.62 | 0.47 | -1.85 |
| 12-30 13:08 | +10 stop | XRP | DOWN | 0.57 | 0.73 | 1.28 |
| 12-30 13:06 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 13:06 | +10 | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-30 13:06 | +5 | ETH | DOWN | 0.68 | 0.77 | 0.61 |
| 12-30 13:06 | +10 stop | ZEC | UP | 0.67 | 0.77 | 0.71 |
| 12-30 13:05 | +10 stop | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 13:05 | +10 | SOL | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 13:05 | +5 | SOL | DOWN | 0.63 | 0.72 | 0.58 |
| 12-30 13:05 | +10 stop | XRP | UP | 0.68 | 0.46 | -2.54 |
| 12-30 13:05 | +10 stop | ZEC | UP | 0.51 | 0.61 | 0.65 |
| 12-30 13:04 | +10 stop | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 13:04 | +10 | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 13:04 | +5 | BNB | DOWN | 0.61 | 0.73 | 0.89 |
| 12-30 13:04 | +10 stop | DOGE | UP | 0.70 | 0.55 | -1.83 |
| 12-30 13:04 | +10 stop | ETH | DOWN | 0.59 | 0.71 | 0.88 |
| 12-30 13:04 | +20 | ETH | DOWN | 0.59 | 0.81 | 1.92 |
| 12-30 13:04 | +15 | ETH | DOWN | 0.59 | 0.77 | 1.50 |
| 12-30 13:04 | +10 | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 13:04 | +5 | ETH | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 13:04 | +10 stop | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 13:04 | +20 | SOL | DOWN | 0.55 | 0.80 | 2.20 |
| 12-30 13:04 | +15 | SOL | DOWN | 0.55 | 0.72 | 1.37 |
| 12-30 13:04 | +10 | SOL | DOWN | 0.55 | 0.66 | 0.76 |
| 12-30 13:04 | +5 | SOL | DOWN | 0.55 | 0.60 | 0.15 |
| 12-30 13:03 | +10 stop | XRP | UP | 0.57 | 0.67 | 0.66 |
| 12-30 13:03 | +5 | DOGE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-30 13:03 | +10 stop | ZEC | DOWN | 0.60 | 0.45 | -1.85 |
| 12-30 13:03 | +20 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +15 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +10 | ZEC | DOWN | 0.60 | open |  |
| 12-30 13:03 | +5 | ZEC | DOWN | 0.62 | open |  |
| 12-30 13:02 | +5 | DOGE | DOWN | 0.59 | 0.69 | 0.68 |
| 12-30 13:01 | +10 stop | XRP | DOWN | 0.66 | 0.41 | -2.83 |
| 12-30 13:01 | +20 | XRP | DOWN | 0.66 | 0.89 | 2.07 |
| 12-30 13:01 | +15 | XRP | DOWN | 0.66 | 0.81 | 1.23 |
| 12-30 13:01 | +10 | XRP | DOWN | 0.66 | 0.77 | 0.81 |
| 12-30 13:01 | +5 | XRP | DOWN | 0.66 | 0.73 | 0.40 |
| 12-30 13:01 | +10 stop | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-30 13:01 | +20 | NEAR | UP | 0.62 | 0.83 | 1.83 |

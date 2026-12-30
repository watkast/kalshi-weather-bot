# Range-Scalp Bot

*Updated Wed Dec 30 01:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106300 | 92746 | 13554 (281) | 0 | $-28469.38 | -4.3% |
| **+10¢** | 78577 | 62687 | 15890 (350) | 1 | $-27148.12 | -5.5% |
| **+15¢** | 65713 | 48632 | 17081 (438) | 1 | $-24351.41 | -5.9% |
| **+20¢** | 58488 | 40521 | 17967 (539) | 1 | $-21901.97 | -6.0% |
| **+10¢ (15¢ stop)** | 127898 | 127517 | 381 (229) | 1 | $-45286.74 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 01:55 | +10 stop | ZEC | DOWN | 0.65 | open |  |
| 12-30 01:53 | +10 stop | ZEC | DOWN | 0.66 | 0.51 | -1.84 |
| 12-30 01:53 | +15 | ZEC | DOWN | 0.66 | open |  |
| 12-30 01:53 | +10 | ZEC | DOWN | 0.66 | open |  |
| 12-30 01:53 | +5 | ZEC | DOWN | 0.66 | 0.75 | 0.60 |
| 12-30 01:45 | +10 stop | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 01:45 | +20 | BNB | DOWN | 0.63 | 0.88 | 2.25 |
| 12-30 01:45 | +15 | BNB | DOWN | 0.63 | 0.81 | 1.52 |
| 12-30 01:45 | +10 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 01:45 | +5 | BNB | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 01:45 | +10 stop | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 01:45 | +20 | BTC | DOWN | 0.63 | 0.85 | 1.94 |
| 12-30 01:45 | +15 | BTC | DOWN | 0.63 | 0.85 | 1.94 |
| 12-30 01:45 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-30 01:45 | +5 | BTC | DOWN | 0.63 | 0.68 | 0.17 |
| 12-30 01:45 | +10 stop | DOGE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-30 01:45 | +20 | DOGE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-30 01:45 | +15 | DOGE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-30 01:45 | +10 | DOGE | DOWN | 0.58 | 0.82 | 2.11 |
| 12-30 01:45 | +5 | DOGE | DOWN | 0.58 | 0.65 | 0.36 |
| 12-30 01:45 | +10 stop | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-30 01:45 | +20 | ETH | DOWN | 0.69 | 0.92 | 2.06 |
| 12-30 01:45 | +15 | ETH | DOWN | 0.69 | 0.86 | 1.46 |
| 12-30 01:45 | +10 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-30 01:45 | +5 | ETH | DOWN | 0.69 | 0.80 | 0.83 |
| 12-30 01:45 | +10 stop | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 01:45 | +20 | HYPE | DOWN | 0.61 | 0.82 | 1.82 |
| 12-30 01:45 | +15 | HYPE | DOWN | 0.61 | 0.80 | 1.61 |
| 12-30 01:45 | +10 | HYPE | DOWN | 0.61 | 0.71 | 0.68 |
| 12-30 01:45 | +5 | HYPE | DOWN | 0.61 | 0.66 | 0.17 |
| 12-30 01:45 | +10 stop | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 01:45 | +20 | NEAR | DOWN | 0.69 | 0.91 | 1.95 |
| 12-30 01:45 | +15 | NEAR | DOWN | 0.69 | 0.84 | 1.25 |
| 12-30 01:45 | +10 | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 01:45 | +5 | NEAR | DOWN | 0.69 | 0.79 | 0.73 |
| 12-30 01:45 | +10 stop | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 01:45 | +20 | SOL | DOWN | 0.59 | 0.79 | 1.71 |
| 12-30 01:45 | +15 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 01:45 | +10 | SOL | DOWN | 0.59 | 0.74 | 1.19 |
| 12-30 01:45 | +5 | SOL | DOWN | 0.59 | 0.64 | 0.16 |

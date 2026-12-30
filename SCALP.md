# Range-Scalp Bot

*Updated Wed Dec 30 02:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106360 | 92802 | 13558 (281) | 1 | $-28461.52 | -4.3% |
| **+10¢** | 78628 | 62734 | 15894 (350) | 1 | $-27118.82 | -5.5% |
| **+15¢** | 65754 | 48668 | 17086 (438) | 1 | $-24323.82 | -5.9% |
| **+20¢** | 58521 | 40549 | 17972 (539) | 1 | $-21877.55 | -6.0% |
| **+10¢ (15¢ stop)** | 127965 | 127584 | 381 (229) | 0 | $-45280.65 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 02:32 | +10 stop | BNB | UP | 0.60 | 0.41 | -2.24 |
| 12-30 02:32 | +10 stop | NEAR | UP | 0.65 | 0.49 | -1.94 |
| 12-30 02:32 | +20 | NEAR | UP | 0.65 | open |  |
| 12-30 02:32 | +15 | NEAR | UP | 0.64 | open |  |
| 12-30 02:32 | +10 | NEAR | UP | 0.64 | open |  |
| 12-30 02:32 | +5 | NEAR | UP | 0.64 | open |  |
| 12-30 02:32 | +10 stop | SOL | DOWN | 0.66 | 0.86 | 1.75 |
| 12-30 02:32 | +15 | SOL | DOWN | 0.66 | 0.86 | 1.75 |
| 12-30 02:32 | +10 | SOL | DOWN | 0.67 | 0.86 | 1.65 |
| 12-30 02:32 | +5 | SOL | DOWN | 0.67 | 0.74 | 0.40 |
| 12-30 02:31 | +10 stop | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-30 02:31 | +20 | ZEC | DOWN | 0.53 | 0.81 | 2.51 |
| 12-30 02:31 | +15 | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-30 02:31 | +10 | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-30 02:31 | +5 | ZEC | DOWN | 0.53 | 0.68 | 1.16 |
| 12-30 02:31 | +10 stop | BNB | DOWN | 0.56 | 0.41 | -1.85 |
| 12-30 02:31 | +20 | BNB | DOWN | 0.56 | 0.80 | 2.10 |
| 12-30 02:31 | +15 | BNB | DOWN | 0.56 | 0.80 | 2.10 |
| 12-30 02:31 | +10 | BNB | DOWN | 0.56 | 0.80 | 2.10 |
| 12-30 02:31 | +5 | BNB | DOWN | 0.56 | 0.80 | 2.10 |
| 12-30 02:31 | +10 stop | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-30 02:31 | +20 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-30 02:31 | +15 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-30 02:31 | +10 | BTC | DOWN | 0.67 | 0.88 | 1.86 |
| 12-30 02:31 | +5 | BTC | DOWN | 0.67 | 0.74 | 0.40 |
| 12-30 02:31 | +10 stop | DOGE | DOWN | 0.60 | 0.44 | -1.95 |
| 12-30 02:31 | +20 | DOGE | DOWN | 0.60 | 0.82 | 1.92 |
| 12-30 02:31 | +15 | DOGE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-30 02:31 | +10 | DOGE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-30 02:31 | +5 | DOGE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-30 02:31 | +10 stop | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 02:31 | +20 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 02:31 | +15 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 02:31 | +10 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 02:31 | +5 | ETH | DOWN | 0.64 | 0.87 | 2.05 |
| 12-30 02:31 | +10 stop | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-30 02:31 | +20 | HYPE | DOWN | 0.58 | 0.81 | 2.01 |
| 12-30 02:31 | +15 | HYPE | DOWN | 0.58 | 0.77 | 1.59 |
| 12-30 02:31 | +10 | HYPE | DOWN | 0.58 | 0.71 | 0.97 |
| 12-30 02:31 | +5 | HYPE | DOWN | 0.58 | 0.71 | 0.97 |

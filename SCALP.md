# Range-Scalp Bot

*Updated Fri Jan 01 22:28 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 109996 | 95975 | 14021 (291) | 3 | $-29453.15 | -4.3% |
| **+10¢** | 81323 | 64891 | 16432 (362) | 4 | $-28002.44 | -5.5% |
| **+15¢** | 67992 | 50322 | 17670 (457) | 5 | $-25137.10 | -5.9% |
| **+20¢** | 60503 | 41929 | 18574 (560) | 5 | $-22483.44 | -5.9% |
| **+10¢ (15¢ stop)** | 132159 | 131763 | 396 (239) | 0 | $-46427.29 | -5.6% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 01-01 22:17 | +5 | XRP | UP | 0.71 | 0.82 | 0.84 |
| 01-01 22:17 | +10 stop | DOGE | UP | 0.71 | 0.82 | 0.84 |
| 01-01 22:17 | +10 stop | NEAR | UP | 0.71 | 0.82 | 0.84 |
| 01-01 22:17 | +10 stop | HYPE | UP | 0.71 | 0.81 | 0.74 |
| 01-01 22:17 | +20 | HYPE | UP | 0.71 | 0.91 | 1.80 |
| 01-01 22:17 | +15 | HYPE | UP | 0.70 | 0.85 | 1.26 |
| 01-01 22:17 | +10 | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 01-01 22:17 | +5 | HYPE | UP | 0.70 | 0.81 | 0.84 |
| 01-01 22:17 | +10 stop | SOL | UP | 0.71 | 0.87 | 1.37 |
| 01-01 22:17 | +10 | SOL | UP | 0.71 | 0.87 | 1.37 |
| 01-01 22:17 | +5 | SOL | UP | 0.71 | 0.79 | 0.53 |
| 01-01 22:16 | +10 stop | BNB | UP | 0.69 | 0.80 | 0.78 |
| 01-01 22:16 | +20 | BNB | UP | 0.68 | 0.93 | 2.28 |
| 01-01 22:16 | +15 | BNB | UP | 0.68 | 0.85 | 1.45 |
| 01-01 22:16 | +10 | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-01 22:16 | +5 | BNB | UP | 0.68 | 0.80 | 0.92 |
| 01-01 22:16 | +10 stop | ETH | UP | 0.68 | 0.79 | 0.82 |
| 01-01 22:16 | +20 | ETH | UP | 0.68 | 0.95 | 2.49 |
| 01-01 22:16 | +15 | ETH | UP | 0.68 | 0.86 | 1.55 |
| 01-01 22:16 | +10 | ETH | UP | 0.68 | 0.79 | 0.82 |
| 01-01 22:16 | +5 | ETH | UP | 0.68 | 0.79 | 0.82 |
| 01-01 22:16 | +10 stop | BTC | UP | 0.64 | 0.78 | 1.10 |
| 01-01 22:16 | +20 | BTC | UP | 0.64 | 0.84 | 1.73 |
| 01-01 22:16 | +15 | BTC | UP | 0.64 | 0.83 | 1.63 |
| 01-01 22:16 | +10 | BTC | UP | 0.64 | 0.78 | 1.10 |
| 01-01 22:16 | +5 | BTC | UP | 0.65 | 0.72 | 0.39 |
| 01-01 22:16 | +10 stop | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 01-01 22:16 | +20 | SOL | DOWN | 0.50 | open |  |
| 01-01 22:16 | +15 | SOL | DOWN | 0.50 | open |  |
| 01-01 22:16 | +10 | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 01-01 22:16 | +5 | SOL | DOWN | 0.49 | 0.59 | 0.65 |
| 01-01 22:16 | +10 stop | XRP | DOWN | 0.52 | 0.35 | -2.04 |
| 01-01 22:16 | +20 | XRP | DOWN | 0.52 | open |  |
| 01-01 22:16 | +15 | XRP | DOWN | 0.52 | open |  |
| 01-01 22:16 | +10 | XRP | DOWN | 0.52 | open |  |
| 01-01 22:16 | +5 | XRP | DOWN | 0.52 | 0.58 | 0.24 |
| 01-01 22:16 | +10 stop | DOGE | DOWN | 0.59 | 0.42 | -2.05 |
| 01-01 22:16 | +20 | DOGE | DOWN | 0.59 | open |  |
| 01-01 22:16 | +15 | DOGE | DOWN | 0.59 | open |  |
| 01-01 22:16 | +10 | DOGE | DOWN | 0.59 | open |  |

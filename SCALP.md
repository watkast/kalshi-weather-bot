# Range-Scalp Bot

*Updated Thu Dec 10 02:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83732 | 73031 | 10701 (200) | 2 | $-22713.84 | -4.3% |
| **+10¢** | 62173 | 49645 | 12528 (252) | 3 | $-21505.47 | -5.5% |
| **+15¢** | 52065 | 38575 | 13490 (316) | 5 | $-19464.02 | -6.0% |
| **+20¢** | 46346 | 32157 | 14189 (391) | 6 | $-17595.90 | -6.1% |
| **+10¢ (15¢ stop)** | 101645 | 101375 | 270 (162) | 0 | $-37555.50 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 02:54 | +10 stop | BTC | DOWN | 0.58 | 0.72 | 1.07 |
| 12-10 02:54 | +20 | BTC | DOWN | 0.58 | open |  |
| 12-10 02:54 | +15 | BTC | DOWN | 0.59 | 0.75 | 1.29 |
| 12-10 02:54 | +10 | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-10 02:54 | +5 | BTC | DOWN | 0.59 | 0.72 | 0.98 |
| 12-10 02:54 | +10 stop | ETH | UP | 0.61 | 0.74 | 0.99 |
| 12-10 02:54 | +10 stop | BNB | UP | 0.56 | 0.78 | 1.89 |
| 12-10 02:54 | +5 | BNB | UP | 0.57 | 0.64 | 0.35 |
| 12-10 02:53 | +10 stop | ETH | DOWN | 0.44 | 0.56 | 0.84 |
| 12-10 02:53 | +5 | BNB | DOWN | 0.50 | 0.58 | 0.44 |
| 12-10 02:53 | +10 stop | BNB | DOWN | 0.59 | 0.69 | 0.68 |
| 12-10 02:52 | +5 | XRP | UP | 0.63 | 0.70 | 0.38 |
| 12-10 02:52 | +10 stop | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-10 02:52 | +5 | DOGE | UP | 0.60 | 0.70 | 0.68 |
| 12-10 02:52 | +10 stop | SOL | UP | 0.60 | 0.71 | 0.78 |
| 12-10 02:52 | +5 | BTC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-10 02:51 | +10 stop | NEAR | UP | 0.64 | 0.74 | 0.69 |
| 12-10 02:51 | +10 stop | SOL | UP | 0.71 | 0.55 | -1.93 |
| 12-10 02:51 | +5 | SOL | UP | 0.71 | 0.83 | 0.95 |
| 12-10 02:51 | +10 stop | BTC | DOWN | 0.56 | 0.75 | 1.58 |
| 12-10 02:51 | +15 | BTC | DOWN | 0.57 | 0.75 | 1.48 |
| 12-10 02:51 | +5 | BTC | DOWN | 0.58 | 0.65 | 0.36 |
| 12-10 02:50 | +10 stop | BNB | DOWN | 0.55 | 0.34 | -2.44 |
| 12-10 02:50 | +5 | BNB | DOWN | 0.57 | 0.69 | 0.87 |
| 12-10 02:50 | +10 stop | DOGE | DOWN | 0.54 | 0.38 | -1.95 |
| 12-10 02:50 | +5 | SOL | UP | 0.50 | 0.65 | 1.16 |
| 12-10 02:49 | +10 stop | DOGE | UP | 0.55 | 0.40 | -1.85 |
| 12-10 02:49 | +20 | DOGE | UP | 0.54 | 0.76 | 1.89 |
| 12-10 02:49 | +15 | DOGE | UP | 0.54 | 0.70 | 1.27 |
| 12-10 02:49 | +10 | DOGE | UP | 0.54 | 0.70 | 1.27 |
| 12-10 02:49 | +5 | DOGE | UP | 0.55 | 0.61 | 0.25 |
| 12-10 02:49 | +10 stop | ETH | UP | 0.55 | 0.36 | -2.24 |
| 12-10 02:49 | +10 stop | BNB | DOWN | 0.53 | 0.63 | 0.65 |
| 12-10 02:49 | +5 | BNB | DOWN | 0.54 | 0.63 | 0.55 |
| 12-10 02:49 | +10 stop | XRP | UP | 0.67 | 0.80 | 1.02 |
| 12-10 02:49 | +20 | XRP | UP | 0.67 | 0.88 | 1.86 |
| 12-10 02:49 | +15 | XRP | UP | 0.67 | 0.88 | 1.86 |
| 12-10 02:49 | +10 | XRP | UP | 0.68 | 0.80 | 0.92 |
| 12-10 02:49 | +5 | XRP | UP | 0.68 | 0.74 | 0.30 |
| 12-10 02:49 | +10 stop | HYPE | DOWN | 0.65 | 0.76 | 0.81 |

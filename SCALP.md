# Range-Scalp Bot

*Updated Sat Dec 12 16:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85078 | 74202 | 10876 (212) | 0 | $-23038.70 | -4.3% |
| **+10¢** | 63172 | 50443 | 12729 (265) | 1 | $-21755.42 | -5.5% |
| **+15¢** | 52876 | 39171 | 13705 (331) | 1 | $-19688.70 | -5.9% |
| **+20¢** | 47053 | 32640 | 14413 (408) | 5 | $-17782.06 | -6.0% |
| **+10¢ (15¢ stop)** | 103164 | 102881 | 283 (172) | 1 | $-37884.64 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-12 16:20 | +20 | NEAR | DOWN | 0.60 | open |  |
| 12-12 16:20 | +5 | NEAR | DOWN | 0.60 | 0.69 | 0.58 |
| 12-12 16:19 | +5 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-12 16:19 | +5 | BNB | DOWN | 0.68 | 0.82 | 1.13 |
| 12-12 16:19 | +5 | BTC | DOWN | 0.56 | 0.61 | 0.15 |
| 12-12 16:18 | +10 stop | SOL | DOWN | 0.69 | 0.81 | 0.93 |
| 12-12 16:18 | +10 | SOL | DOWN | 0.69 | 0.81 | 0.93 |
| 12-12 16:18 | +5 | SOL | DOWN | 0.69 | 0.79 | 0.76 |
| 12-12 16:18 | +5 | BTC | DOWN | 0.57 | 0.63 | 0.25 |
| 12-12 16:18 | +5 | HYPE | DOWN | 0.60 | 0.65 | 0.17 |
| 12-12 16:17 | +10 stop | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-12 16:17 | +15 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-12 16:17 | +10 | NEAR | DOWN | 0.62 | 0.78 | 1.30 |
| 12-12 16:17 | +5 | NEAR | DOWN | 0.63 | 0.71 | 0.48 |
| 12-12 16:17 | +10 stop | DOGE | DOWN | 0.63 | open |  |
| 12-12 16:17 | +10 stop | HYPE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-12 16:17 | +10 stop | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-12 16:17 | +10 stop | HYPE | UP | 0.44 | 0.64 | 1.65 |
| 12-12 16:16 | +10 stop | NEAR | DOWN | 0.49 | 0.66 | 1.36 |
| 12-12 16:16 | +20 | NEAR | DOWN | 0.49 | 0.71 | 1.87 |
| 12-12 16:16 | +15 | NEAR | DOWN | 0.49 | 0.66 | 1.36 |
| 12-12 16:16 | +10 | NEAR | DOWN | 0.51 | 0.66 | 1.16 |
| 12-12 16:16 | +5 | NEAR | DOWN | 0.51 | 0.56 | 0.14 |
| 12-12 16:16 | +10 stop | BTC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-12 16:16 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-12 16:16 | +15 | BTC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-12 16:16 | +10 | BTC | DOWN | 0.55 | 0.70 | 1.17 |
| 12-12 16:16 | +5 | BTC | DOWN | 0.55 | 0.63 | 0.45 |
| 12-12 16:16 | +10 stop | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-12 16:16 | +20 | SOL | DOWN | 0.61 | 0.81 | 1.72 |
| 12-12 16:16 | +15 | SOL | DOWN | 0.61 | 0.79 | 1.51 |
| 12-12 16:16 | +10 | SOL | DOWN | 0.61 | 0.72 | 0.78 |
| 12-12 16:16 | +5 | SOL | DOWN | 0.61 | 0.69 | 0.48 |
| 12-12 16:16 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-12 16:16 | +20 | ETH | DOWN | 0.65 | 0.86 | 1.85 |
| 12-12 16:16 | +15 | ETH | DOWN | 0.65 | 0.86 | 1.85 |
| 12-12 16:16 | +10 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-12 16:16 | +5 | ETH | DOWN | 0.65 | 0.70 | 0.19 |
| 12-12 16:16 | +10 stop | DOGE | DOWN | 0.64 | 0.42 | -2.55 |
| 12-12 16:16 | +20 | DOGE | DOWN | 0.64 | open |  |

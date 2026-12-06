# Range-Scalp Bot

*Updated Sun Dec 06 23:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 81043 | 70689 | 10354 (187) | 0 | $-21960.64 | -4.3% |
| **+10¢** | 60255 | 48132 | 12123 (233) | 0 | $-20817.74 | -5.5% |
| **+15¢** | 50485 | 37434 | 13051 (295) | 0 | $-18759.03 | -5.9% |
| **+20¢** | 44936 | 31206 | 13730 (369) | 0 | $-16956.57 | -6.0% |
| **+10¢ (15¢ stop)** | 98414 | 98165 | 249 (149) | 0 | $-36272.76 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-06 23:32 | +5 | ZEC | DOWN | 0.68 | 0.76 | 0.51 |
| 12-06 23:31 | +10 stop | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 23:31 | +20 | ZEC | DOWN | 0.57 | 0.77 | 1.69 |
| 12-06 23:31 | +15 | ZEC | DOWN | 0.57 | 0.76 | 1.59 |
| 12-06 23:31 | +10 | ZEC | DOWN | 0.57 | 0.67 | 0.66 |
| 12-06 23:31 | +5 | ZEC | DOWN | 0.57 | 0.66 | 0.56 |
| 12-06 23:31 | +10 stop | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-06 23:31 | +20 | BNB | DOWN | 0.69 | 0.95 | 2.38 |
| 12-06 23:31 | +15 | BNB | DOWN | 0.69 | 0.84 | 1.25 |
| 12-06 23:31 | +10 | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-06 23:31 | +5 | BNB | DOWN | 0.69 | 0.83 | 1.15 |
| 12-06 23:31 | +10 stop | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-06 23:31 | +20 | HYPE | DOWN | 0.69 | 0.91 | 2.00 |
| 12-06 23:31 | +15 | HYPE | DOWN | 0.69 | 0.85 | 1.36 |
| 12-06 23:31 | +10 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-06 23:31 | +5 | HYPE | DOWN | 0.69 | 0.82 | 1.04 |
| 12-06 23:31 | +10 stop | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-06 23:31 | +20 | XRP | DOWN | 0.70 | 0.90 | 1.78 |
| 12-06 23:31 | +15 | XRP | DOWN | 0.70 | 0.88 | 1.57 |
| 12-06 23:31 | +10 | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-06 23:31 | +5 | XRP | DOWN | 0.70 | 0.81 | 0.84 |
| 12-06 23:28 | +10 stop | SOL | DOWN | 0.19 | 0.68 | 4.63 |
| 12-06 23:28 | +20 | SOL | DOWN | 0.20 | 0.68 | 4.52 |
| 12-06 23:28 | +15 | SOL | DOWN | 0.17 | 0.68 | 4.84 |
| 12-06 23:28 | +10 | SOL | DOWN | 0.17 | 0.68 | 4.84 |
| 12-06 23:28 | +5 | SOL | DOWN | 0.16 | 0.68 | 4.94 |
| 12-06 23:27 | +10 stop | DOGE | DOWN | 0.53 | 0.23 | -3.29 |
| 12-06 23:27 | +20 | DOGE | DOWN | 0.49 | yes | -5.04 |
| 12-06 23:27 | +15 | DOGE | DOWN | 0.49 | yes | -5.04 |
| 12-06 23:27 | +10 | DOGE | DOWN | 0.49 | 0.59 | 0.69 |
| 12-06 23:27 | +5 | DOGE | DOWN | 0.49 | 0.54 | 0.14 |
| 12-06 23:27 | +10 stop | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:27 | +20 | ETH | DOWN | 0.65 | yes | -6.66 |
| 12-06 23:27 | +15 | ETH | DOWN | 0.65 | yes | -6.66 |
| 12-06 23:27 | +10 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:27 | +5 | ETH | DOWN | 0.65 | 0.75 | 0.70 |
| 12-06 23:26 | +10 stop | BNB | DOWN | 0.64 | 0.74 | 0.69 |
| 12-06 23:26 | +20 | BNB | DOWN | 0.64 | yes | -6.52 |
| 12-06 23:26 | +15 | BNB | DOWN | 0.64 | 0.80 | 1.36 |
| 12-06 23:26 | +10 | BNB | DOWN | 0.64 | 0.74 | 0.69 |

# Range-Scalp Bot

*Updated Thu Dec 10 02:25 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83688 | 72988 | 10700 (200) | 2 | $-22735.82 | -4.3% |
| **+10¢** | 62142 | 49615 | 12527 (252) | 2 | $-21532.10 | -5.5% |
| **+15¢** | 52042 | 38554 | 13488 (316) | 3 | $-19482.82 | -6.0% |
| **+20¢** | 46329 | 32142 | 14187 (391) | 4 | $-17616.50 | -6.1% |
| **+10¢ (15¢ stop)** | 101595 | 101325 | 270 (162) | 2 | $-37542.66 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 02:25 | +10 stop | ETH | UP | 0.69 | open |  |
| 12-10 02:25 | +10 stop | SOL | UP | 0.65 | open |  |
| 12-10 02:24 | +10 stop | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 12-10 02:24 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-10 02:24 | +15 | BTC | DOWN | 0.67 | open |  |
| 12-10 02:24 | +10 | BTC | DOWN | 0.67 | 0.79 | 0.92 |
| 12-10 02:24 | +5 | BTC | DOWN | 0.67 | 0.75 | 0.50 |
| 12-10 02:23 | +10 stop | ETH | UP | 0.61 | 0.79 | 1.51 |
| 12-10 02:23 | +10 stop | BNB | UP | 0.54 | 0.67 | 0.93 |
| 12-10 02:23 | +10 | BNB | UP | 0.55 | 0.67 | 0.90 |
| 12-10 02:23 | +5 | BNB | UP | 0.55 | 0.64 | 0.59 |
| 12-10 02:23 | +10 stop | ETH | UP | 0.47 | 0.57 | 0.64 |
| 12-10 02:22 | +10 stop | SOL | UP | 0.70 | 0.84 | 1.17 |
| 12-10 02:22 | +10 stop | BNB | UP | 0.50 | 0.62 | 0.85 |
| 12-10 02:22 | +20 | BNB | UP | 0.50 | 0.73 | 1.98 |
| 12-10 02:22 | +15 | BNB | UP | 0.48 | 0.64 | 1.25 |
| 12-10 02:22 | +10 | BNB | UP | 0.47 | 0.62 | 1.15 |
| 12-10 02:22 | +5 | BNB | UP | 0.47 | 0.62 | 1.15 |
| 12-10 02:22 | +10 stop | ETH | UP | 0.48 | 0.62 | 1.05 |
| 12-10 02:21 | +10 stop | BTC | UP | 0.71 | 0.36 | -3.82 |
| 12-10 02:21 | +10 stop | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-10 02:21 | +20 | ZEC | UP | 0.66 | 0.90 | 2.17 |
| 12-10 02:21 | +15 | ZEC | UP | 0.66 | 0.90 | 2.17 |
| 12-10 02:21 | +10 | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-10 02:21 | +5 | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-10 02:20 | +10 stop | HYPE | UP | 0.66 | 0.81 | 1.23 |
| 12-10 02:20 | +20 | HYPE | UP | 0.67 | open |  |
| 12-10 02:20 | +15 | HYPE | UP | 0.67 | 0.82 | 1.23 |
| 12-10 02:20 | +10 | HYPE | UP | 0.67 | 0.81 | 1.13 |
| 12-10 02:20 | +5 | HYPE | UP | 0.68 | 0.81 | 1.04 |
| 12-10 02:18 | +10 stop | BTC | UP | 0.68 | 0.83 | 1.24 |
| 12-10 02:18 | +10 stop | ZEC | UP | 0.70 | 0.86 | 1.36 |
| 12-10 02:18 | +10 | ZEC | UP | 0.70 | 0.86 | 1.36 |
| 12-10 02:17 | +5 | ZEC | UP | 0.68 | 0.74 | 0.30 |
| 12-10 02:17 | +10 stop | HYPE | UP | 0.59 | 0.70 | 0.78 |
| 12-10 02:17 | +20 | HYPE | UP | 0.60 | 0.82 | 1.95 |
| 12-10 02:17 | +15 | HYPE | UP | 0.60 | 0.82 | 1.92 |
| 12-10 02:17 | +10 | HYPE | UP | 0.60 | 0.70 | 0.68 |
| 12-10 02:17 | +5 | HYPE | UP | 0.60 | 0.70 | 0.65 |
| 12-10 02:17 | +10 stop | SOL | DOWN | 0.58 | 0.41 | -2.05 |

# Range-Scalp Bot

*Updated Sat Dec 05 15:11 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 79514 | 69350 | 10164 (183) | 0 | $-21608.45 | -4.3% |
| **+10¢** | 59119 | 47221 | 11898 (229) | 0 | $-20462.02 | -5.5% |
| **+15¢** | 49515 | 36709 | 12806 (290) | 0 | $-18417.49 | -5.9% |
| **+20¢** | 44076 | 30599 | 13477 (364) | 0 | $-16684.74 | -6.0% |
| **+10¢ (15¢ stop)** | 96631 | 96389 | 242 (145) | 0 | $-35753.83 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-05 15:08 | +10 stop | HYPE | DOWN | 0.67 | 0.79 | 0.90 |
| 12-05 15:08 | +10 stop | BNB | DOWN | 0.69 | 0.80 | 0.83 |
| 12-05 15:08 | +10 stop | SOL | DOWN | 0.66 | 0.83 | 1.44 |
| 12-05 15:07 | +10 stop | BNB | DOWN | 0.67 | 0.52 | -1.84 |
| 12-05 15:07 | +15 | BNB | DOWN | 0.67 | 0.87 | 1.76 |
| 12-05 15:07 | +10 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-05 15:07 | +5 | BNB | DOWN | 0.67 | 0.77 | 0.71 |
| 12-05 15:07 | +5 | SOL | DOWN | 0.65 | 0.72 | 0.39 |
| 12-05 15:07 | +10 stop | ETH | DOWN | 0.61 | 0.74 | 0.99 |
| 12-05 15:07 | +5 | ETH | DOWN | 0.61 | 0.70 | 0.58 |
| 12-05 15:07 | +10 stop | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-05 15:07 | +10 | BTC | DOWN | 0.64 | 0.81 | 1.42 |
| 12-05 15:07 | +5 | BTC | DOWN | 0.64 | 0.72 | 0.48 |
| 12-05 15:06 | +5 | SOL | DOWN | 0.58 | 0.66 | 0.46 |
| 12-05 15:06 | +10 stop | ETH | DOWN | 0.53 | 0.65 | 0.86 |
| 12-05 15:06 | +5 | ETH | DOWN | 0.54 | 0.65 | 0.76 |
| 12-05 15:05 | +10 stop | SOL | DOWN | 0.62 | 0.47 | -1.85 |
| 12-05 15:05 | +10 | SOL | DOWN | 0.63 | 0.74 | 0.80 |
| 12-05 15:05 | +5 | SOL | DOWN | 0.62 | 0.69 | 0.38 |
| 12-05 15:05 | +10 stop | ETH | DOWN | 0.64 | 0.74 | 0.69 |
| 12-05 15:05 | +20 | ETH | DOWN | 0.64 | 0.84 | 1.73 |
| 12-05 15:05 | +15 | ETH | DOWN | 0.65 | 0.84 | 1.64 |
| 12-05 15:05 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-05 15:05 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.29 |
| 12-05 15:05 | +10 stop | HYPE | UP | 0.58 | 0.40 | -2.15 |
| 12-05 15:05 | +10 stop | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 15:05 | +10 | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 15:05 | +5 | BTC | DOWN | 0.61 | 0.72 | 0.78 |
| 12-05 15:05 | +10 stop | ZEC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-05 15:05 | +20 | ZEC | DOWN | 0.62 | 0.84 | 1.93 |
| 12-05 15:05 | +15 | ZEC | DOWN | 0.63 | 0.78 | 1.20 |
| 12-05 15:05 | +10 | ZEC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-05 15:05 | +5 | ZEC | DOWN | 0.64 | 0.75 | 0.79 |
| 12-05 15:02 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.29 |
| 12-05 15:02 | +10 stop | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-05 15:02 | +20 | BTC | DOWN | 0.66 | 0.89 | 2.07 |
| 12-05 15:02 | +15 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-05 15:02 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-05 15:02 | +5 | BTC | DOWN | 0.66 | 0.71 | 0.19 |
| 12-05 15:01 | +10 stop | BNB | DOWN | 0.63 | 0.77 | 1.10 |

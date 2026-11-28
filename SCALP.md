# Range-Scalp Bot

*Updated Sat Nov 28 13:56 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 74776 | 65254 | 9522 (171) | 0 | $-19968.67 | -4.2% |
| **+10¢** | 55702 | 44580 | 11122 (217) | 1 | $-18589.18 | -5.3% |
| **+15¢** | 46635 | 34657 | 11978 (275) | 1 | $-16650.06 | -5.7% |
| **+20¢** | 41494 | 28882 | 12612 (343) | 2 | $-15056.18 | -5.8% |
| **+10¢ (15¢ stop)** | 91009 | 90789 | 220 (136) | 0 | $-33636.38 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-28 13:54 | +10 stop | DOGE | UP | 0.69 | 0.83 | 1.15 |
| 11-28 13:54 | +5 | DOGE | UP | 0.70 | 0.83 | 1.05 |
| 11-28 13:54 | +10 stop | HYPE | UP | 0.67 | 0.78 | 0.81 |
| 11-28 13:54 | +10 stop | ETH | UP | 0.65 | 0.83 | 1.49 |
| 11-28 13:53 | +5 | ZEC | UP | 0.68 | 0.97 | 2.71 |
| 11-28 13:52 | +5 | DOGE | UP | 0.58 | 0.64 | 0.25 |
| 11-28 13:52 | +10 stop | NEAR | UP | 0.69 | 0.79 | 0.73 |
| 11-28 13:52 | +15 | NEAR | UP | 0.70 | 0.85 | 1.26 |
| 11-28 13:52 | +10 | NEAR | UP | 0.71 | 0.85 | 1.16 |
| 11-28 13:52 | +10 stop | HYPE | UP | 0.71 | 0.56 | -1.83 |
| 11-28 13:52 | +10 stop | XRP | UP | 0.58 | 0.72 | 1.07 |
| 11-28 13:52 | +10 stop | BTC | UP | 0.56 | 0.69 | 0.97 |
| 11-28 13:52 | +10 stop | ZEC | UP | 0.63 | 0.97 | 3.20 |
| 11-28 13:52 | +5 | ZEC | UP | 0.63 | 0.69 | 0.28 |
| 11-28 13:52 | +10 stop | DOGE | UP | 0.54 | 0.64 | 0.68 |
| 11-28 13:51 | +10 stop | BNB | UP | 0.64 | 0.75 | 0.79 |
| 11-28 13:51 | +10 stop | DOGE | DOWN | 0.61 | 0.45 | -1.95 |
| 11-28 13:50 | +10 stop | XRP | UP | 0.53 | 0.65 | 0.86 |
| 11-28 13:50 | +10 stop | HYPE | UP | 0.61 | 0.72 | 0.78 |
| 11-28 13:50 | +10 stop | ETH | DOWN | 0.61 | 0.38 | -2.64 |
| 11-28 13:50 | +5 | ZEC | DOWN | 0.50 | 0.55 | 0.14 |
| 11-28 13:50 | +10 stop | SOL | DOWN | 0.58 | 0.39 | -2.25 |
| 11-28 13:50 | +10 stop | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 11-28 13:50 | +10 stop | XRP | DOWN | 0.50 | 0.60 | 0.65 |
| 11-28 13:50 | +10 stop | BTC | DOWN | 0.59 | 0.41 | -2.14 |
| 11-28 13:49 | +10 stop | NEAR | UP | 0.55 | 0.69 | 1.07 |
| 11-28 13:49 | +10 | NEAR | UP | 0.55 | 0.69 | 1.07 |
| 11-28 13:49 | +5 | NEAR | UP | 0.63 | 0.69 | 0.30 |
| 11-28 13:48 | +10 stop | NEAR | UP | 0.50 | 0.60 | 0.65 |
| 11-28 13:48 | +5 | NEAR | UP | 0.50 | 0.58 | 0.44 |
| 11-28 13:48 | +5 | DOGE | UP | 0.57 | 0.62 | 0.15 |
| 11-28 13:48 | +10 stop | HYPE | UP | 0.69 | 0.52 | -2.03 |
| 11-28 13:48 | +20 | HYPE | UP | 0.69 | 0.89 | 1.78 |
| 11-28 13:48 | +15 | HYPE | UP | 0.70 | 0.89 | 1.68 |
| 11-28 13:48 | +10 | HYPE | UP | 0.70 | 0.89 | 1.68 |
| 11-28 13:48 | +5 | HYPE | UP | 0.70 | 0.78 | 0.52 |
| 11-28 13:48 | +10 stop | BNB | UP | 0.62 | 0.36 | -2.94 |
| 11-28 13:48 | +10 stop | ETH | UP | 0.60 | 0.35 | -2.83 |
| 11-28 13:48 | +10 stop | BTC | UP | 0.57 | 0.35 | -2.54 |
| 11-28 13:47 | +10 stop | SOL | UP | 0.65 | 0.42 | -2.64 |

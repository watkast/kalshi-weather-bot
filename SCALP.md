# Range-Scalp Bot

*Updated Sat Dec 26 17:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 101850 | 88888 | 12962 (268) | 0 | $-27080.26 | -4.2% |
| **+10¢** | 75313 | 60121 | 15192 (327) | 0 | $-25811.85 | -5.5% |
| **+15¢** | 62994 | 46670 | 16324 (410) | 0 | $-23069.78 | -5.8% |
| **+20¢** | 56038 | 38852 | 17186 (509) | 0 | $-20808.37 | -5.9% |
| **+10¢ (15¢ stop)** | 122606 | 122240 | 366 (219) | 0 | $-43632.07 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-26 17:39 | +10 stop | BTC | DOWN | 0.56 | 0.66 | 0.66 |
| 12-26 17:35 | +10 stop | BTC | DOWN | 0.69 | 0.48 | -2.43 |
| 12-26 17:34 | +10 stop | NEAR | DOWN | 0.60 | 0.74 | 1.09 |
| 12-26 17:34 | +5 | XRP | DOWN | 0.66 | 0.71 | 0.19 |
| 12-26 17:34 | +10 stop | XRP | DOWN | 0.68 | 0.84 | 1.34 |
| 12-26 17:33 | +10 stop | NEAR | UP | 0.56 | 0.40 | -1.95 |
| 12-26 17:32 | +10 stop | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-26 17:32 | +20 | BNB | DOWN | 0.52 | 0.72 | 1.67 |
| 12-26 17:32 | +15 | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-26 17:32 | +10 | BNB | DOWN | 0.52 | 0.70 | 1.47 |
| 12-26 17:32 | +5 | BNB | DOWN | 0.52 | 0.60 | 0.45 |
| 12-26 17:32 | +10 stop | XRP | DOWN | 0.56 | 0.35 | -2.44 |
| 12-26 17:32 | +20 | XRP | DOWN | 0.56 | 0.84 | 2.52 |
| 12-26 17:32 | +15 | XRP | DOWN | 0.56 | 0.71 | 1.17 |
| 12-26 17:32 | +10 | XRP | DOWN | 0.56 | 0.67 | 0.76 |
| 12-26 17:32 | +5 | XRP | DOWN | 0.56 | 0.62 | 0.25 |
| 12-26 17:31 | +10 stop | HYPE | DOWN | 0.64 | 0.45 | -2.25 |
| 12-26 17:31 | +20 | HYPE | DOWN | 0.65 | 0.85 | 1.75 |
| 12-26 17:31 | +15 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-26 17:31 | +10 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-26 17:31 | +5 | HYPE | DOWN | 0.65 | 0.81 | 1.33 |
| 12-26 17:31 | +10 stop | BTC | UP | 0.61 | 0.46 | -1.85 |
| 12-26 17:31 | +20 | BTC | UP | 0.61 | no | -6.27 |
| 12-26 17:31 | +15 | BTC | UP | 0.61 | no | -6.27 |
| 12-26 17:31 | +10 | BTC | UP | 0.61 | no | -6.27 |
| 12-26 17:31 | +5 | BTC | UP | 0.61 | no | -6.27 |
| 12-26 17:31 | +10 stop | ETH | DOWN | 0.55 | 0.67 | 0.86 |
| 12-26 17:31 | +20 | ETH | DOWN | 0.55 | 0.79 | 2.10 |
| 12-26 17:31 | +15 | ETH | DOWN | 0.55 | 0.74 | 1.58 |
| 12-26 17:31 | +10 | ETH | DOWN | 0.55 | 0.67 | 0.86 |
| 12-26 17:31 | +5 | ETH | DOWN | 0.55 | 0.61 | 0.25 |
| 12-26 17:31 | +10 stop | NEAR | DOWN | 0.59 | 0.44 | -1.85 |
| 12-26 17:31 | +20 | NEAR | DOWN | 0.59 | 0.83 | 2.13 |
| 12-26 17:31 | +15 | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-26 17:31 | +10 | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-26 17:31 | +5 | NEAR | DOWN | 0.59 | 0.74 | 1.19 |
| 12-26 17:31 | +10 stop | SOL | DOWN | 0.61 | 0.74 | 0.99 |
| 12-26 17:31 | +20 | SOL | DOWN | 0.61 | 0.81 | 1.72 |
| 12-26 17:31 | +15 | SOL | DOWN | 0.61 | 0.77 | 1.30 |
| 12-26 17:31 | +10 | SOL | DOWN | 0.61 | 0.74 | 0.99 |

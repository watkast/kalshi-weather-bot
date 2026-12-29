# Range-Scalp Bot

*Updated Tue Dec 29 22:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106069 | 92540 | 13529 (280) | 6 | $-28448.91 | -4.3% |
| **+10¢** | 78413 | 62554 | 15859 (349) | 8 | $-27116.74 | -5.5% |
| **+15¢** | 65576 | 48528 | 17048 (437) | 7 | $-24322.99 | -5.9% |
| **+20¢** | 58373 | 40442 | 17931 (538) | 7 | $-21850.54 | -6.0% |
| **+10¢ (15¢ stop)** | 127640 | 127259 | 381 (229) | 3 | $-45188.03 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-29 22:51 | +10 stop | DOGE | UP | 0.56 | 0.39 | -2.05 |
| 12-29 22:51 | +10 stop | ETH | UP | 0.69 | 0.52 | -2.03 |
| 12-29 22:51 | +10 stop | HYPE | UP | 0.66 | open |  |
| 12-29 22:51 | +5 | HYPE | UP | 0.66 | open |  |
| 12-29 22:51 | +10 stop | ZEC | DOWN | 0.50 | open |  |
| 12-29 22:51 | +20 | ZEC | DOWN | 0.50 | open |  |
| 12-29 22:51 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-29 22:51 | +10 | ZEC | DOWN | 0.50 | open |  |
| 12-29 22:51 | +5 | ZEC | DOWN | 0.50 | 0.57 | 0.35 |
| 12-29 22:51 | +10 stop | XRP | UP | 0.63 | open |  |
| 12-29 22:50 | +5 | BTC | UP | 0.71 | 0.76 | 0.22 |
| 12-29 22:49 | +10 stop | ETH | DOWN | 0.53 | 0.38 | -1.85 |
| 12-29 22:49 | +5 | SOL | DOWN | 0.52 | 0.59 | 0.35 |
| 12-29 22:49 | +10 stop | XRP | DOWN | 0.58 | 0.39 | -2.25 |
| 12-29 22:49 | +10 stop | BNB | DOWN | 0.65 | 0.48 | -2.04 |
| 12-29 22:49 | +10 stop | DOGE | DOWN | 0.70 | 0.47 | -2.63 |
| 12-29 22:49 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 12-29 22:49 | +20 | BTC | UP | 0.57 | 0.78 | 1.79 |
| 12-29 22:49 | +15 | BTC | UP | 0.58 | 0.76 | 1.49 |
| 12-29 22:49 | +10 | BTC | UP | 0.58 | 0.70 | 0.87 |
| 12-29 22:49 | +5 | BTC | UP | 0.58 | 0.63 | 0.15 |
| 12-29 22:48 | +10 stop | HYPE | UP | 0.60 | 0.70 | 0.68 |
| 12-29 22:48 | +20 | HYPE | UP | 0.60 | open |  |
| 12-29 22:48 | +15 | HYPE | UP | 0.60 | open |  |
| 12-29 22:48 | +10 | HYPE | UP | 0.61 | open |  |
| 12-29 22:48 | +5 | HYPE | UP | 0.61 | 0.70 | 0.58 |
| 12-29 22:48 | +10 stop | SOL | UP | 0.56 | 0.40 | -1.95 |
| 12-29 22:48 | +20 | SOL | UP | 0.56 | open |  |
| 12-29 22:48 | +15 | SOL | UP | 0.56 | open |  |
| 12-29 22:48 | +10 | SOL | UP | 0.56 | open |  |
| 12-29 22:48 | +5 | SOL | UP | 0.56 | 0.61 | 0.15 |
| 12-29 22:48 | +10 stop | ETH | UP | 0.67 | 0.51 | -1.94 |
| 12-29 22:48 | +20 | ETH | UP | 0.67 | open |  |
| 12-29 22:48 | +15 | ETH | UP | 0.67 | open |  |
| 12-29 22:48 | +10 | ETH | UP | 0.67 | open |  |
| 12-29 22:48 | +5 | ETH | UP | 0.66 | open |  |
| 12-29 22:48 | +10 stop | NEAR | DOWN | 0.67 | 0.45 | -2.54 |
| 12-29 22:48 | +10 | NEAR | DOWN | 0.67 | open |  |
| 12-29 22:48 | +5 | NEAR | DOWN | 0.67 | open |  |
| 12-29 22:48 | +10 stop | BNB | UP | 0.64 | 0.46 | -2.15 |

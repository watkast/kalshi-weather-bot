# Range-Scalp Bot

*Updated Fri Dec 25 21:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100573 | 87756 | 12817 (263) | 2 | $-26871.05 | -4.2% |
| **+10¢** | 74399 | 59386 | 15013 (321) | 3 | $-25564.00 | -5.5% |
| **+15¢** | 62247 | 46112 | 16135 (405) | 5 | $-22835.18 | -5.9% |
| **+20¢** | 55358 | 38369 | 16989 (504) | 7 | $-20641.19 | -5.9% |
| **+10¢ (15¢ stop)** | 121120 | 120760 | 360 (214) | 1 | $-43275.95 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 21:33 | +10 stop | BTC | UP | 0.69 | open |  |
| 12-25 21:32 | +10 stop | ETH | DOWN | 0.67 | 0.47 | -2.34 |
| 12-25 21:32 | +10 stop | BNB | UP | 0.60 | 0.75 | 1.19 |
| 12-25 21:32 | +10 stop | BTC | UP | 0.48 | 0.61 | 0.95 |
| 12-25 21:32 | +5 | BNB | UP | 0.64 | 0.69 | 0.18 |
| 12-25 21:31 | +10 stop | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-25 21:31 | +20 | SOL | UP | 0.66 | open |  |
| 12-25 21:31 | +15 | SOL | UP | 0.66 | open |  |
| 12-25 21:31 | +10 | SOL | UP | 0.66 | 0.77 | 0.81 |
| 12-25 21:31 | +5 | SOL | UP | 0.66 | 0.73 | 0.40 |
| 12-25 21:31 | +10 stop | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-25 21:31 | +20 | XRP | UP | 0.64 | open |  |
| 12-25 21:31 | +15 | XRP | UP | 0.64 | open |  |
| 12-25 21:31 | +10 | XRP | UP | 0.64 | 0.75 | 0.79 |
| 12-25 21:31 | +5 | XRP | UP | 0.64 | 0.73 | 0.59 |
| 12-25 21:31 | +10 stop | HYPE | UP | 0.68 | 0.86 | 1.55 |
| 12-25 21:31 | +20 | HYPE | UP | 0.68 | open |  |
| 12-25 21:31 | +15 | HYPE | UP | 0.68 | 0.86 | 1.55 |
| 12-25 21:31 | +10 | HYPE | UP | 0.68 | 0.86 | 1.55 |
| 12-25 21:31 | +5 | HYPE | UP | 0.68 | 0.73 | 0.20 |
| 12-25 21:31 | +10 stop | BNB | DOWN | 0.50 | 0.32 | -2.14 |
| 12-25 21:31 | +20 | BNB | DOWN | 0.50 | open |  |
| 12-25 21:31 | +15 | BNB | DOWN | 0.50 | open |  |
| 12-25 21:31 | +10 | BNB | DOWN | 0.50 | open |  |
| 12-25 21:31 | +5 | BNB | DOWN | 0.50 | 0.58 | 0.44 |
| 12-25 21:31 | +10 stop | BTC | DOWN | 0.55 | 0.40 | -1.85 |
| 12-25 21:31 | +20 | BTC | DOWN | 0.55 | open |  |
| 12-25 21:31 | +15 | BTC | DOWN | 0.55 | open |  |
| 12-25 21:31 | +10 | BTC | DOWN | 0.55 | open |  |
| 12-25 21:31 | +5 | BTC | DOWN | 0.55 | open |  |
| 12-25 21:31 | +10 stop | ETH | DOWN | 0.67 | 0.52 | -1.84 |
| 12-25 21:31 | +20 | ETH | DOWN | 0.67 | open |  |
| 12-25 21:31 | +15 | ETH | DOWN | 0.67 | open |  |
| 12-25 21:31 | +10 | ETH | DOWN | 0.67 | open |  |
| 12-25 21:31 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-25 21:31 | +10 stop | NEAR | UP | 0.67 | 0.80 | 1.02 |
| 12-25 21:31 | +20 | NEAR | UP | 0.67 | open |  |
| 12-25 21:31 | +15 | NEAR | UP | 0.67 | 0.85 | 1.55 |
| 12-25 21:31 | +10 | NEAR | UP | 0.67 | 0.80 | 1.02 |
| 12-25 21:31 | +5 | NEAR | UP | 0.67 | 0.73 | 0.30 |

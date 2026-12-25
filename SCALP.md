# Range-Scalp Bot

*Updated Fri Dec 25 11:40 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100022 | 87261 | 12761 (262) | 5 | $-26830.68 | -4.3% |
| **+10¢** | 74004 | 59061 | 14943 (319) | 5 | $-25517.66 | -5.5% |
| **+15¢** | 61926 | 45868 | 16058 (402) | 6 | $-22793.97 | -5.9% |
| **+20¢** | 55077 | 38181 | 16896 (498) | 6 | $-20548.30 | -6.0% |
| **+10¢ (15¢ stop)** | 120488 | 120133 | 355 (212) | 2 | $-43151.08 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 11:38 | +10 stop | BTC | UP | 0.70 | open |  |
| 12-25 11:38 | +20 | BTC | UP | 0.70 | open |  |
| 12-25 11:38 | +15 | BTC | UP | 0.69 | open |  |
| 12-25 11:38 | +10 | BTC | UP | 0.69 | open |  |
| 12-25 11:38 | +5 | BTC | UP | 0.69 | open |  |
| 12-25 11:38 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-25 11:38 | +20 | SOL | UP | 0.59 | open |  |
| 12-25 11:38 | +15 | SOL | UP | 0.59 | open |  |
| 12-25 11:38 | +10 | SOL | UP | 0.59 | open |  |
| 12-25 11:38 | +10 stop | XRP | UP | 0.70 | 0.81 | 0.84 |
| 12-25 11:35 | +10 | BTC | UP | 0.69 | 0.85 | 1.36 |
| 12-25 11:35 | +20 | SOL | UP | 0.66 | 0.86 | 1.75 |
| 12-25 11:35 | +10 stop | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-25 11:35 | +20 | BNB | UP | 0.67 | open |  |
| 12-25 11:35 | +15 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-25 11:35 | +10 | BNB | UP | 0.67 | 0.83 | 1.34 |
| 12-25 11:35 | +5 | BNB | UP | 0.67 | 0.76 | 0.61 |
| 12-25 11:34 | +10 stop | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-25 11:34 | +5 | BTC | UP | 0.71 | 0.85 | 1.16 |
| 12-25 11:34 | +10 stop | NEAR | UP | 0.61 | 0.80 | 1.61 |
| 12-25 11:34 | +10 stop | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-25 11:34 | +15 | SOL | UP | 0.70 | 0.86 | 1.36 |
| 12-25 11:34 | +10 | SOL | UP | 0.70 | 0.80 | 0.73 |
| 12-25 11:34 | +10 stop | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-25 11:34 | +20 | ETH | UP | 0.65 | 0.89 | 2.17 |
| 12-25 11:34 | +15 | ETH | UP | 0.65 | 0.81 | 1.33 |
| 12-25 11:34 | +10 | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-25 11:34 | +5 | ETH | UP | 0.65 | 0.77 | 0.91 |
| 12-25 11:34 | +10 stop | XRP | UP | 0.64 | 0.74 | 0.69 |
| 12-25 11:33 | +5 | BTC | UP | 0.62 | 0.67 | 0.17 |
| 12-25 11:33 | +10 stop | ZEC | UP | 0.71 | 0.82 | 0.84 |
| 12-25 11:33 | +15 | DOGE | DOWN | 0.70 | open |  |
| 12-25 11:33 | +5 | DOGE | DOWN | 0.70 | 0.75 | 0.21 |
| 12-25 11:33 | +10 stop | DOGE | DOWN | 0.69 | 0.51 | -2.13 |
| 12-25 11:33 | +10 | DOGE | DOWN | 0.69 | 0.81 | 0.94 |
| 12-25 11:33 | +5 | SOL | DOWN | 0.59 | open |  |
| 12-25 11:33 | +10 stop | XRP | DOWN | 0.61 | 0.44 | -2.05 |
| 12-25 11:33 | +20 | XRP | DOWN | 0.61 | open |  |
| 12-25 11:33 | +15 | XRP | DOWN | 0.61 | open |  |
| 12-25 11:33 | +10 | XRP | DOWN | 0.61 | open |  |

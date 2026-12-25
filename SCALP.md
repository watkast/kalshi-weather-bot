# Range-Scalp Bot

*Updated Fri Dec 25 12:34 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100101 | 87330 | 12771 (262) | 4 | $-26850.06 | -4.3% |
| **+10¢** | 74065 | 59111 | 14954 (319) | 6 | $-25527.49 | -5.5% |
| **+15¢** | 61974 | 45903 | 16071 (402) | 6 | $-22815.18 | -5.9% |
| **+20¢** | 55120 | 38210 | 16910 (498) | 9 | $-20569.39 | -6.0% |
| **+10¢ (15¢ stop)** | 120567 | 120212 | 355 (212) | 5 | $-43141.79 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 12:33 | +5 | DOGE | UP | 0.61 | open |  |
| 12-25 12:33 | +10 stop | NEAR | UP | 0.67 | open |  |
| 12-25 12:33 | +10 | NEAR | UP | 0.68 | open |  |
| 12-25 12:33 | +5 | NEAR | UP | 0.68 | open |  |
| 12-25 12:33 | +5 | SOL | UP | 0.56 | 0.62 | 0.25 |
| 12-25 12:33 | +10 stop | XRP | UP | 0.59 | 0.74 | 1.19 |
| 12-25 12:33 | +5 | XRP | UP | 0.58 | 0.74 | 1.28 |
| 12-25 12:33 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-25 12:32 | +5 | SOL | UP | 0.61 | 0.68 | 0.37 |
| 12-25 12:32 | +10 stop | BTC | UP | 0.59 | open |  |
| 12-25 12:31 | +10 stop | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 12:31 | +20 | ETH | DOWN | 0.56 | open |  |
| 12-25 12:31 | +15 | ETH | DOWN | 0.56 | 0.75 | 1.58 |
| 12-25 12:31 | +10 | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 12:31 | +5 | ETH | DOWN | 0.56 | 0.66 | 0.66 |
| 12-25 12:30 | +10 stop | BNB | UP | 0.55 | 0.69 | 1.07 |
| 12-25 12:30 | +20 | BNB | UP | 0.55 | open |  |
| 12-25 12:30 | +15 | BNB | UP | 0.55 | 0.70 | 1.17 |
| 12-25 12:30 | +10 | BNB | UP | 0.56 | 0.69 | 0.97 |
| 12-25 12:30 | +5 | BNB | UP | 0.56 | 0.69 | 0.97 |
| 12-25 12:30 | +10 stop | BTC | UP | 0.61 | 0.41 | -2.34 |
| 12-25 12:30 | +20 | BTC | UP | 0.62 | open |  |
| 12-25 12:30 | +15 | BTC | UP | 0.60 | open |  |
| 12-25 12:30 | +10 | BTC | UP | 0.60 | open |  |
| 12-25 12:30 | +5 | BTC | UP | 0.60 | open |  |
| 12-25 12:30 | +10 stop | DOGE | UP | 0.66 | open |  |
| 12-25 12:30 | +20 | DOGE | UP | 0.66 | open |  |
| 12-25 12:30 | +15 | DOGE | UP | 0.66 | open |  |
| 12-25 12:30 | +10 | DOGE | UP | 0.66 | open |  |
| 12-25 12:30 | +5 | DOGE | UP | 0.66 | 0.73 | 0.40 |
| 12-25 12:30 | +10 stop | HYPE | UP | 0.67 | 0.52 | -1.84 |
| 12-25 12:30 | +20 | HYPE | UP | 0.67 | open |  |
| 12-25 12:30 | +15 | HYPE | UP | 0.68 | open |  |
| 12-25 12:30 | +10 | HYPE | UP | 0.67 | open |  |
| 12-25 12:30 | +5 | HYPE | UP | 0.64 | open |  |
| 12-25 12:30 | +10 stop | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-25 12:30 | +20 | NEAR | UP | 0.62 | open |  |
| 12-25 12:30 | +15 | NEAR | UP | 0.62 | open |  |
| 12-25 12:30 | +10 | NEAR | UP | 0.62 | 0.75 | 0.99 |
| 12-25 12:30 | +5 | NEAR | UP | 0.62 | 0.68 | 0.27 |

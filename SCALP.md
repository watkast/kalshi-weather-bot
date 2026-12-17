# Range-Scalp Bot

*Updated Thu Dec 17 02:33 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87958 | 76696 | 11262 (224) | 4 | $-23850.88 | -4.3% |
| **+10¢** | 65283 | 52125 | 13158 (279) | 5 | $-22376.40 | -5.5% |
| **+15¢** | 54640 | 40477 | 14163 (353) | 7 | $-20178.83 | -5.9% |
| **+20¢** | 48626 | 33728 | 14898 (433) | 8 | $-18230.05 | -6.0% |
| **+10¢ (15¢ stop)** | 106501 | 106201 | 300 (182) | 1 | $-38802.45 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-17 02:33 | +15 | XRP | UP | 0.55 | open |  |
| 12-17 02:33 | +5 | XRP | UP | 0.55 | open |  |
| 12-17 02:33 | +10 stop | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +5 | SOL | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 stop | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +5 | NEAR | UP | 0.54 | 0.64 | 0.65 |
| 12-17 02:33 | +10 stop | ETH | UP | 0.62 | 0.45 | -2.05 |
| 12-17 02:33 | +10 stop | XRP | UP | 0.70 | 0.50 | -2.29 |
| 12-17 02:33 | +10 | XRP | UP | 0.67 | open |  |
| 12-17 02:32 | +10 stop | ETH | DOWN | 0.62 | 0.43 | -2.25 |
| 12-17 02:32 | +20 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +15 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +10 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +5 | ETH | DOWN | 0.62 | open |  |
| 12-17 02:32 | +10 stop | DOGE | DOWN | 0.65 | 0.50 | -1.84 |
| 12-17 02:32 | +20 | DOGE | DOWN | 0.65 | open |  |
| 12-17 02:32 | +15 | DOGE | DOWN | 0.65 | open |  |
| 12-17 02:32 | +10 | DOGE | DOWN | 0.65 | open |  |
| 12-17 02:32 | +5 | DOGE | DOWN | 0.65 | open |  |
| 12-17 02:32 | +10 stop | BTC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-17 02:32 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-17 02:32 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-17 02:32 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-17 02:32 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-17 02:32 | +10 stop | NEAR | UP | 0.56 | 0.70 | 1.07 |
| 12-17 02:32 | +20 | NEAR | UP | 0.56 | open |  |
| 12-17 02:32 | +15 | NEAR | UP | 0.56 | open |  |
| 12-17 02:32 | +10 | NEAR | UP | 0.56 | 0.70 | 1.07 |
| 12-17 02:32 | +5 | NEAR | UP | 0.56 | 0.70 | 1.07 |
| 12-17 02:31 | +10 stop | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-17 02:31 | +20 | SOL | UP | 0.57 | open |  |
| 12-17 02:31 | +15 | SOL | UP | 0.57 | open |  |
| 12-17 02:31 | +10 | SOL | UP | 0.57 | 0.69 | 0.87 |
| 12-17 02:31 | +5 | SOL | UP | 0.57 | 0.63 | 0.25 |
| 12-17 02:31 | +10 stop | BNB | UP | 0.53 | 0.67 | 1.06 |
| 12-17 02:31 | +20 | BNB | UP | 0.53 | open |  |
| 12-17 02:31 | +15 | BNB | UP | 0.53 | 0.71 | 1.47 |
| 12-17 02:31 | +10 | BNB | UP | 0.53 | 0.67 | 1.06 |

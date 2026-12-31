# Range-Scalp Bot

*Updated Thu Dec 31 11:50 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 108107 | 94314 | 13793 (284) | 3 | $-29062.70 | -4.3% |
| **+10¢** | 79916 | 63747 | 16169 (354) | 5 | $-27700.67 | -5.5% |
| **+15¢** | 66827 | 49445 | 17382 (446) | 5 | $-24856.95 | -5.9% |
| **+20¢** | 59464 | 41182 | 18282 (548) | 7 | $-22365.73 | -6.0% |
| **+10¢ (15¢ stop)** | 129958 | 129568 | 390 (235) | 4 | $-45908.27 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-31 11:50 | +10 stop | BNB | DOWN | 0.61 | open |  |
| 12-31 11:50 | +5 | BNB | DOWN | 0.61 | open |  |
| 12-31 11:50 | +5 | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-31 11:50 | +10 stop | DOGE | DOWN | 0.51 | 0.61 | 0.65 |
| 12-31 11:50 | +10 stop | XRP | DOWN | 0.61 | open |  |
| 12-31 11:50 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-31 11:50 | +5 | XRP | DOWN | 0.60 | open |  |
| 12-31 11:49 | +10 stop | BNB | UP | 0.58 | 0.35 | -2.64 |
| 12-31 11:49 | +10 stop | SOL | UP | 0.69 | open |  |
| 12-31 11:49 | +20 | SOL | UP | 0.69 | open |  |
| 12-31 11:49 | +15 | SOL | UP | 0.69 | open |  |
| 12-31 11:49 | +10 | SOL | UP | 0.69 | open |  |
| 12-31 11:49 | +5 | SOL | UP | 0.69 | open |  |
| 12-31 11:49 | +10 stop | XRP | DOWN | 0.45 | 0.57 | 0.84 |
| 12-31 11:49 | +15 | XRP | DOWN | 0.45 | 0.60 | 1.15 |
| 12-31 11:49 | +10 | XRP | DOWN | 0.45 | 0.57 | 0.84 |
| 12-31 11:49 | +5 | XRP | DOWN | 0.45 | 0.57 | 0.84 |
| 12-31 11:48 | +10 stop | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-31 11:48 | +20 | NEAR | UP | 0.63 | open |  |
| 12-31 11:48 | +15 | NEAR | UP | 0.63 | open |  |
| 12-31 11:48 | +10 | NEAR | UP | 0.63 | 0.74 | 0.79 |
| 12-31 11:48 | +5 | NEAR | UP | 0.63 | 0.72 | 0.58 |
| 12-31 11:48 | +5 | BTC | DOWN | 0.62 | 0.70 | 0.48 |
| 12-31 11:48 | +10 stop | DOGE | DOWN | 0.55 | 0.40 | -1.85 |
| 12-31 11:48 | +20 | DOGE | DOWN | 0.55 | open |  |
| 12-31 11:48 | +15 | DOGE | DOWN | 0.55 | open |  |
| 12-31 11:48 | +10 | DOGE | DOWN | 0.55 | open |  |
| 12-31 11:48 | +5 | DOGE | DOWN | 0.55 | 0.62 | 0.35 |
| 12-31 11:47 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 12-31 11:47 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-31 11:47 | +5 | ETH | DOWN | 0.66 | 0.74 | 0.50 |
| 12-31 11:47 | +10 stop | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-31 11:47 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-31 11:47 | +5 | XRP | DOWN | 0.61 | 0.68 | 0.37 |
| 12-31 11:46 | +10 stop | BNB | DOWN | 0.58 | 0.43 | -1.86 |
| 12-31 11:46 | +20 | BNB | DOWN | 0.58 | open |  |
| 12-31 11:46 | +15 | BNB | DOWN | 0.58 | open |  |
| 12-31 11:46 | +10 | BNB | DOWN | 0.58 | open |  |
| 12-31 11:46 | +5 | BNB | DOWN | 0.58 | 0.64 | 0.25 |
| 12-31 11:46 | +10 stop | BTC | DOWN | 0.57 | 0.70 | 0.97 |

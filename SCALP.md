# Range-Scalp Bot

*Updated Fri Dec 25 19:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 100409 | 87606 | 12803 (263) | 6 | $-26876.88 | -4.3% |
| **+10¢** | 74284 | 59292 | 14992 (321) | 6 | $-25544.89 | -5.5% |
| **+15¢** | 62158 | 46049 | 16109 (404) | 8 | $-22793.18 | -5.8% |
| **+20¢** | 55283 | 38326 | 16957 (503) | 8 | $-20555.81 | -5.9% |
| **+10¢ (15¢ stop)** | 120935 | 120575 | 360 (214) | 6 | $-43241.83 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 19:47 | +5 | DOGE | DOWN | 0.62 | open |  |
| 12-25 19:47 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-25 19:46 | +10 stop | NEAR | DOWN | 0.68 | open |  |
| 12-25 19:46 | +20 | NEAR | DOWN | 0.68 | open |  |
| 12-25 19:46 | +15 | NEAR | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 | NEAR | DOWN | 0.68 | open |  |
| 12-25 19:46 | +5 | NEAR | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 stop | BNB | DOWN | 0.68 | open |  |
| 12-25 19:46 | +20 | BNB | DOWN | 0.68 | open |  |
| 12-25 19:46 | +15 | BNB | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 | BNB | DOWN | 0.68 | open |  |
| 12-25 19:46 | +5 | BNB | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 stop | BTC | DOWN | 0.64 | open |  |
| 12-25 19:46 | +20 | BTC | DOWN | 0.64 | open |  |
| 12-25 19:46 | +15 | BTC | DOWN | 0.64 | open |  |
| 12-25 19:46 | +10 | BTC | DOWN | 0.64 | open |  |
| 12-25 19:46 | +5 | BTC | DOWN | 0.64 | open |  |
| 12-25 19:46 | +10 stop | DOGE | DOWN | 0.60 | open |  |
| 12-25 19:46 | +20 | DOGE | DOWN | 0.60 | open |  |
| 12-25 19:46 | +15 | DOGE | DOWN | 0.60 | open |  |
| 12-25 19:46 | +10 | DOGE | DOWN | 0.60 | open |  |
| 12-25 19:46 | +5 | DOGE | DOWN | 0.60 | 0.66 | 0.27 |
| 12-25 19:46 | +10 stop | ETH | DOWN | 0.68 | open |  |
| 12-25 19:46 | +20 | ETH | DOWN | 0.68 | open |  |
| 12-25 19:46 | +15 | ETH | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 | ETH | DOWN | 0.68 | open |  |
| 12-25 19:46 | +5 | ETH | DOWN | 0.68 | open |  |
| 12-25 19:46 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-25 19:46 | +20 | HYPE | DOWN | 0.65 | open |  |
| 12-25 19:46 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-25 19:46 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-25 19:46 | +5 | HYPE | DOWN | 0.65 | 0.73 | 0.50 |
| 12-25 19:46 | +10 stop | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-25 19:46 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-25 19:46 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-25 19:46 | +10 | SOL | DOWN | 0.65 | 0.76 | 0.81 |
| 12-25 19:46 | +5 | SOL | DOWN | 0.65 | 0.70 | 0.19 |
| 12-25 19:46 | +10 stop | ZEC | DOWN | 0.71 | 0.82 | 0.84 |
| 12-25 19:46 | +20 | ZEC | DOWN | 0.71 | open |  |
| 12-25 19:46 | +15 | ZEC | DOWN | 0.71 | open |  |

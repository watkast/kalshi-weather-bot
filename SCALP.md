# Range-Scalp Bot

*Updated Mon Dec 28 00:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 103944 | 90710 | 13234 (270) | 3 | $-27758.73 | -4.2% |
| **+10¢** | 76826 | 61309 | 15517 (329) | 5 | $-26534.23 | -5.5% |
| **+15¢** | 64257 | 47588 | 16669 (413) | 7 | $-23680.05 | -5.9% |
| **+20¢** | 57176 | 39637 | 17539 (513) | 7 | $-21321.30 | -6.0% |
| **+10¢ (15¢ stop)** | 125053 | 124686 | 367 (219) | 5 | $-44410.61 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 00:01 | +10 stop | BNB | DOWN | 0.71 | open |  |
| 12-28 00:01 | +20 | BNB | DOWN | 0.71 | open |  |
| 12-28 00:01 | +15 | BNB | DOWN | 0.69 | open |  |
| 12-28 00:01 | +10 | BNB | DOWN | 0.69 | open |  |
| 12-28 00:01 | +5 | BNB | DOWN | 0.69 | open |  |
| 12-28 00:01 | +10 stop | DOGE | DOWN | 0.57 | open |  |
| 12-28 00:01 | +20 | DOGE | DOWN | 0.57 | open |  |
| 12-28 00:01 | +15 | DOGE | DOWN | 0.57 | open |  |
| 12-28 00:01 | +10 | DOGE | DOWN | 0.57 | open |  |
| 12-28 00:01 | +5 | DOGE | DOWN | 0.57 | open |  |
| 12-28 00:01 | +10 stop | BTC | DOWN | 0.71 | open |  |
| 12-28 00:01 | +20 | BTC | DOWN | 0.71 | open |  |
| 12-28 00:01 | +15 | BTC | DOWN | 0.71 | open |  |
| 12-28 00:01 | +10 | BTC | DOWN | 0.71 | open |  |
| 12-28 00:01 | +5 | BTC | DOWN | 0.71 | 0.79 | 0.53 |
| 12-28 00:01 | +10 stop | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 00:01 | +20 | ETH | DOWN | 0.60 | open |  |
| 12-28 00:01 | +15 | ETH | DOWN | 0.60 | open |  |
| 12-28 00:01 | +10 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 00:01 | +5 | ETH | DOWN | 0.60 | 0.71 | 0.78 |
| 12-28 00:01 | +10 stop | HYPE | DOWN | 0.65 | open |  |
| 12-28 00:01 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-28 00:01 | +15 | HYPE | DOWN | 0.65 | open |  |
| 12-28 00:01 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-28 00:01 | +5 | HYPE | DOWN | 0.65 | 0.70 | 0.19 |
| 12-28 00:01 | +10 stop | SOL | DOWN | 0.64 | open |  |
| 12-28 00:01 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-28 00:01 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-28 00:01 | +10 | SOL | DOWN | 0.64 | open |  |
| 12-28 00:01 | +5 | SOL | DOWN | 0.64 | open |  |
| 12-28 00:01 | +10 stop | XRP | DOWN | 0.68 | 0.78 | 0.71 |
| 12-28 00:01 | +20 | XRP | DOWN | 0.68 | open |  |
| 12-28 00:01 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-28 00:01 | +10 | XRP | DOWN | 0.67 | 0.78 | 0.81 |
| 12-28 00:01 | +5 | XRP | DOWN | 0.67 | 0.75 | 0.50 |
| 12-27 23:57 | +10 stop | HYPE | UP | 0.57 | 0.32 | -2.84 |
| 12-27 23:56 | +10 stop | HYPE | UP | 0.51 | 0.67 | 1.23 |
| 12-27 23:55 | +10 stop | HYPE | UP | 0.47 | 0.58 | 0.74 |
| 12-27 23:48 | +10 stop | HYPE | UP | 0.67 | 0.77 | 0.72 |
| 12-27 23:48 | +10 stop | XRP | UP | 0.67 | 0.77 | 0.71 |

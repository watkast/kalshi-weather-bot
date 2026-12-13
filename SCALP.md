# Range-Scalp Bot

*Updated Sun Dec 13 23:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 85800 | 74817 | 10983 (215) | 7 | $-23299.93 | -4.3% |
| **+10¢** | 63716 | 50867 | 12849 (268) | 7 | $-22001.64 | -5.5% |
| **+15¢** | 53326 | 39490 | 13836 (338) | 8 | $-19929.95 | -6.0% |
| **+20¢** | 47454 | 32899 | 14555 (414) | 8 | $-18064.47 | -6.1% |
| **+10¢ (15¢ stop)** | 104107 | 103820 | 287 (174) | 0 | $-38285.47 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-13 23:01 | +10 stop | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +20 | BNB | DOWN | 0.52 | open |  |
| 12-13 23:01 | +15 | BNB | DOWN | 0.52 | open |  |
| 12-13 23:01 | +10 | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +5 | BNB | DOWN | 0.52 | 0.62 | 0.65 |
| 12-13 23:01 | +10 stop | NEAR | DOWN | 0.61 | 0.46 | -1.85 |
| 12-13 23:01 | +20 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +15 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +10 | NEAR | DOWN | 0.61 | open |  |
| 12-13 23:01 | +5 | NEAR | DOWN | 0.60 | open |  |
| 12-13 23:01 | +10 stop | BTC | DOWN | 0.68 | 0.40 | -3.13 |
| 12-13 23:01 | +20 | BTC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +15 | BTC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +10 stop | HYPE | DOWN | 0.63 | 0.47 | -1.95 |
| 12-13 23:01 | +20 | HYPE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +15 | HYPE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +10 | HYPE | DOWN | 0.65 | open |  |
| 12-13 23:01 | +5 | HYPE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +10 stop | DOGE | DOWN | 0.63 | 0.27 | -3.91 |
| 12-13 23:01 | +20 | DOGE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +15 | DOGE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +10 | DOGE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +5 | DOGE | DOWN | 0.63 | open |  |
| 12-13 23:01 | +10 stop | ZEC | DOWN | 0.68 | 0.51 | -2.04 |
| 12-13 23:01 | +20 | ZEC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +15 | ZEC | DOWN | 0.68 | open |  |
| 12-13 23:01 | +10 | ZEC | DOWN | 0.69 | open |  |
| 12-13 23:01 | +5 | ZEC | DOWN | 0.69 | open |  |
| 12-13 23:01 | +10 stop | XRP | DOWN | 0.71 | 0.44 | -3.03 |
| 12-13 23:01 | +20 | XRP | DOWN | 0.71 | open |  |
| 12-13 23:01 | +15 | XRP | DOWN | 0.71 | open |  |
| 12-13 23:01 | +10 | XRP | DOWN | 0.71 | open |  |
| 12-13 23:01 | +5 | XRP | DOWN | 0.71 | open |  |
| 12-13 23:01 | +10 stop | ETH | DOWN | 0.64 | 0.46 | -2.15 |
| 12-13 23:01 | +20 | ETH | DOWN | 0.64 | open |  |
| 12-13 23:01 | +15 | ETH | DOWN | 0.64 | open |  |
| 12-13 23:01 | +10 | ETH | DOWN | 0.65 | open |  |
| 12-13 23:01 | +5 | ETH | DOWN | 0.62 | open |  |

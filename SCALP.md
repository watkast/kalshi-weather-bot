# Range-Scalp Bot

*Updated Sat Dec 19 02:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 90826 | 79235 | 11591 (235) | 6 | $-24342.93 | -4.3% |
| **+10¢** | 67347 | 53789 | 13558 (292) | 7 | $-22895.00 | -5.4% |
| **+15¢** | 56388 | 41795 | 14593 (373) | 7 | $-20534.52 | -5.8% |
| **+20¢** | 50174 | 34833 | 15341 (457) | 7 | $-18408.54 | -5.9% |
| **+10¢ (15¢ stop)** | 109829 | 109520 | 309 (188) | 7 | $-39832.15 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 02:02 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-19 02:02 | +10 stop | BTC | DOWN | 0.68 | open |  |
| 12-19 02:02 | +10 | BTC | DOWN | 0.68 | open |  |
| 12-19 02:02 | +5 | BTC | DOWN | 0.68 | open |  |
| 12-19 02:02 | +5 | BNB | DOWN | 0.57 | 0.64 | 0.35 |
| 12-19 02:01 | +10 stop | HYPE | DOWN | 0.64 | open |  |
| 12-19 02:01 | +20 | HYPE | DOWN | 0.64 | open |  |
| 12-19 02:01 | +15 | HYPE | DOWN | 0.64 | open |  |
| 12-19 02:01 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-19 02:01 | +5 | HYPE | DOWN | 0.65 | open |  |
| 12-19 02:01 | +10 stop | ETH | DOWN | 0.57 | open |  |
| 12-19 02:01 | +20 | ETH | DOWN | 0.57 | open |  |
| 12-19 02:01 | +15 | ETH | DOWN | 0.57 | open |  |
| 12-19 02:01 | +10 | ETH | DOWN | 0.57 | open |  |
| 12-19 02:01 | +5 | ETH | DOWN | 0.58 | open |  |
| 12-19 02:01 | +10 stop | BNB | DOWN | 0.56 | open |  |
| 12-19 02:01 | +20 | BNB | DOWN | 0.56 | open |  |
| 12-19 02:01 | +15 | BNB | DOWN | 0.56 | open |  |
| 12-19 02:01 | +10 | BNB | DOWN | 0.56 | open |  |
| 12-19 02:01 | +5 | BNB | DOWN | 0.56 | 0.65 | 0.56 |
| 12-19 02:01 | +10 stop | XRP | UP | 0.67 | open |  |
| 12-19 02:01 | +20 | XRP | UP | 0.68 | open |  |
| 12-19 02:01 | +15 | XRP | UP | 0.68 | open |  |
| 12-19 02:01 | +10 | XRP | UP | 0.68 | open |  |
| 12-19 02:01 | +5 | XRP | UP | 0.68 | open |  |
| 12-19 02:01 | +10 stop | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 02:01 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-19 02:01 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-19 02:01 | +10 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 02:01 | +5 | BTC | DOWN | 0.60 | 0.70 | 0.68 |
| 12-19 02:01 | +10 stop | ZEC | UP | 0.64 | open |  |
| 12-19 02:01 | +20 | ZEC | UP | 0.64 | open |  |
| 12-19 02:01 | +15 | ZEC | UP | 0.64 | open |  |
| 12-19 02:01 | +10 | ZEC | UP | 0.65 | open |  |
| 12-19 02:01 | +5 | ZEC | UP | 0.65 | open |  |
| 12-19 02:01 | +10 stop | DOGE | UP | 0.63 | open |  |
| 12-19 02:01 | +20 | DOGE | UP | 0.60 | open |  |
| 12-19 02:01 | +15 | DOGE | UP | 0.60 | open |  |
| 12-19 02:01 | +10 | DOGE | UP | 0.60 | open |  |
| 12-19 02:01 | +5 | DOGE | UP | 0.60 | 0.67 | 0.37 |

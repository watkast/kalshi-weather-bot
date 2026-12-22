# Range-Scalp Bot

*Updated Tue Dec 22 10:02 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95840 | 83608 | 12232 (251) | 3 | $-25699.05 | -4.3% |
| **+10¢** | 70961 | 56649 | 14312 (307) | 3 | $-24340.93 | -5.5% |
| **+15¢** | 59404 | 44010 | 15394 (391) | 3 | $-21783.11 | -5.8% |
| **+20¢** | 52820 | 36631 | 16189 (481) | 3 | $-19617.17 | -5.9% |
| **+10¢ (15¢ stop)** | 115691 | 115354 | 337 (202) | 3 | $-41775.91 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 10:01 | +10 stop | XRP | DOWN | 0.58 | open |  |
| 12-22 10:01 | +20 | XRP | DOWN | 0.58 | open |  |
| 12-22 10:01 | +15 | XRP | DOWN | 0.58 | open |  |
| 12-22 10:01 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-22 10:01 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-22 10:01 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 12-22 10:01 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-22 10:01 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-22 10:01 | +10 | BTC | DOWN | 0.57 | open |  |
| 12-22 10:01 | +5 | BTC | DOWN | 0.57 | open |  |
| 12-22 10:01 | +5 | ZEC | DOWN | 0.64 | open |  |
| 12-22 10:00 | +10 stop | ZEC | DOWN | 0.61 | open |  |
| 12-22 10:00 | +20 | ZEC | DOWN | 0.59 | open |  |
| 12-22 10:00 | +15 | ZEC | DOWN | 0.59 | open |  |
| 12-22 10:00 | +10 | ZEC | DOWN | 0.59 | open |  |
| 12-22 10:00 | +5 | ZEC | DOWN | 0.59 | 0.64 | 0.16 |
| 12-22 09:58 | +10 stop | BTC | UP | 0.17 | 0.67 | 4.74 |
| 12-22 09:57 | +10 stop | ETH | DOWN | 0.59 | 0.36 | -2.64 |
| 12-22 09:57 | +5 | ETH | DOWN | 0.59 | yes | -6.07 |
| 12-22 09:56 | +10 stop | ETH | UP | 0.32 | 0.58 | 2.26 |
| 12-22 09:56 | +5 | ETH | UP | 0.32 | 0.58 | 2.26 |
| 12-22 09:55 | +20 | ETH | UP | 0.71 | 0.93 | 2.02 |
| 12-22 09:55 | +5 | BTC | UP | 0.59 | 0.67 | 0.47 |
| 12-22 09:54 | +10 stop | BTC | UP | 0.66 | 0.51 | -1.84 |
| 12-22 09:54 | +15 | BTC | UP | 0.66 | no | -6.76 |
| 12-22 09:54 | +10 | BTC | UP | 0.68 | no | -6.96 |
| 12-22 09:54 | +5 | BTC | UP | 0.68 | 0.75 | 0.40 |
| 12-22 09:54 | +10 stop | ZEC | UP | 0.62 | 0.47 | -1.85 |
| 12-22 09:54 | +15 | ZEC | UP | 0.62 | 0.78 | 1.30 |
| 12-22 09:54 | +10 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-22 09:54 | +5 | ZEC | UP | 0.62 | 0.72 | 0.68 |
| 12-22 09:53 | +15 | ETH | UP | 0.70 | 0.93 | 2.12 |
| 12-22 09:53 | +10 stop | NEAR | DOWN | 0.68 | 0.82 | 1.13 |
| 12-22 09:53 | +15 | NEAR | DOWN | 0.69 | 0.85 | 1.36 |
| 12-22 09:53 | +10 | NEAR | DOWN | 0.67 | 0.82 | 1.23 |
| 12-22 09:53 | +10 stop | BTC | UP | 0.57 | 0.67 | 0.66 |
| 12-22 09:53 | +5 | BTC | UP | 0.61 | 0.67 | 0.27 |
| 12-22 09:52 | +5 | ETH | UP | 0.65 | 0.70 | 0.19 |
| 12-22 09:52 | +10 stop | ETH | UP | 0.64 | 0.77 | 1.00 |
| 12-22 09:52 | +5 | ZEC | UP | 0.61 | 0.67 | 0.27 |

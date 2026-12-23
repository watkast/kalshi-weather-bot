# Range-Scalp Bot

*Updated Wed Dec 23 21:06 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 97764 | 85281 | 12483 (251) | 5 | $-26348.52 | -4.3% |
| **+10¢** | 72361 | 57751 | 14610 (307) | 5 | $-25000.47 | -5.5% |
| **+15¢** | 60580 | 44871 | 15709 (391) | 6 | $-22358.21 | -5.9% |
| **+20¢** | 53871 | 37349 | 16522 (483) | 6 | $-20138.80 | -6.0% |
| **+10¢ (15¢ stop)** | 117929 | 117587 | 342 (203) | 0 | $-42436.79 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-23 21:05 | +10 stop | BNB | DOWN | 0.65 | 0.77 | 0.91 |
| 12-23 21:04 | +10 stop | HYPE | DOWN | 0.64 | 0.74 | 0.69 |
| 12-23 21:04 | +10 stop | DOGE | UP | 0.49 | 0.29 | -2.33 |
| 12-23 21:04 | +10 stop | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-23 21:04 | +20 | ETH | DOWN | 0.69 | open |  |
| 12-23 21:04 | +15 | ETH | DOWN | 0.69 | open |  |
| 12-23 21:04 | +10 | ETH | DOWN | 0.69 | 0.81 | 0.94 |
| 12-23 21:04 | +5 | ETH | DOWN | 0.68 | 0.74 | 0.30 |
| 12-23 21:03 | +10 stop | ZEC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-23 21:02 | +10 stop | DOGE | DOWN | 0.60 | 0.45 | -1.85 |
| 12-23 21:02 | +20 | DOGE | DOWN | 0.60 | 0.84 | 2.13 |
| 12-23 21:02 | +15 | DOGE | DOWN | 0.60 | 0.77 | 1.40 |
| 12-23 21:02 | +10 | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-23 21:02 | +5 | DOGE | DOWN | 0.60 | 0.70 | 0.68 |
| 12-23 21:02 | +10 stop | HYPE | UP | 0.63 | 0.46 | -2.05 |
| 12-23 21:02 | +20 | HYPE | UP | 0.63 | open |  |
| 12-23 21:02 | +15 | HYPE | UP | 0.63 | open |  |
| 12-23 21:02 | +10 | HYPE | UP | 0.63 | open |  |
| 12-23 21:02 | +5 | HYPE | UP | 0.63 | open |  |
| 12-23 21:02 | +10 stop | XRP | UP | 0.63 | 0.41 | -2.54 |
| 12-23 21:02 | +20 | XRP | UP | 0.63 | open |  |
| 12-23 21:02 | +15 | XRP | UP | 0.63 | open |  |
| 12-23 21:02 | +10 | XRP | UP | 0.63 | open |  |
| 12-23 21:02 | +5 | XRP | UP | 0.63 | open |  |
| 12-23 21:02 | +5 | NEAR | DOWN | 0.64 | 0.73 | 0.59 |
| 12-23 21:02 | +10 stop | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-23 21:02 | +20 | NEAR | DOWN | 0.55 | 0.79 | 2.10 |
| 12-23 21:02 | +15 | NEAR | DOWN | 0.55 | 0.73 | 1.48 |
| 12-23 21:02 | +10 | NEAR | DOWN | 0.55 | 0.68 | 0.96 |
| 12-23 21:02 | +5 | NEAR | DOWN | 0.55 | 0.60 | 0.15 |
| 12-23 21:01 | +10 stop | SOL | UP | 0.67 | 0.51 | -1.94 |
| 12-23 21:01 | +20 | SOL | UP | 0.67 | open |  |
| 12-23 21:01 | +15 | SOL | UP | 0.67 | open |  |
| 12-23 21:01 | +10 | SOL | UP | 0.67 | open |  |
| 12-23 21:01 | +5 | SOL | UP | 0.67 | open |  |
| 12-23 21:01 | +10 stop | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-23 21:01 | +20 | BTC | DOWN | 0.68 | 0.90 | 2.00 |
| 12-23 21:01 | +15 | BTC | DOWN | 0.68 | 0.84 | 1.34 |
| 12-23 21:01 | +10 | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-23 21:01 | +5 | BTC | DOWN | 0.67 | 0.72 | 0.19 |

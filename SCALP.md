# Range-Scalp Bot

*Updated Fri Dec 25 03:46 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 99609 | 86886 | 12723 (258) | 2 | $-26853.52 | -4.3% |
| **+10¢** | 73709 | 58816 | 14893 (315) | 5 | $-25518.20 | -5.5% |
| **+15¢** | 61682 | 45679 | 16003 (399) | 5 | $-22786.06 | -5.9% |
| **+20¢** | 54857 | 38019 | 16838 (495) | 5 | $-20567.74 | -6.0% |
| **+10¢ (15¢ stop)** | 120028 | 119676 | 352 (209) | 5 | $-43036.75 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-25 03:45 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-25 03:45 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-25 03:45 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-25 03:45 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-25 03:45 | +5 | BNB | DOWN | 0.65 | 0.74 | 0.60 |
| 12-25 03:45 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-25 03:45 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-25 03:45 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-25 03:45 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-25 03:45 | +5 | BTC | DOWN | 0.60 | open |  |
| 12-25 03:45 | +10 stop | DOGE | DOWN | 0.61 | open |  |
| 12-25 03:45 | +20 | DOGE | DOWN | 0.61 | open |  |
| 12-25 03:45 | +15 | DOGE | DOWN | 0.61 | open |  |
| 12-25 03:45 | +10 | DOGE | DOWN | 0.61 | open |  |
| 12-25 03:45 | +5 | DOGE | DOWN | 0.61 | 0.67 | 0.27 |
| 12-25 03:45 | +10 stop | SOL | DOWN | 0.65 | open |  |
| 12-25 03:45 | +20 | SOL | DOWN | 0.65 | open |  |
| 12-25 03:45 | +15 | SOL | DOWN | 0.65 | open |  |
| 12-25 03:45 | +10 | SOL | DOWN | 0.65 | open |  |
| 12-25 03:45 | +5 | SOL | DOWN | 0.65 | open |  |
| 12-25 03:45 | +10 stop | XRP | DOWN | 0.60 | open |  |
| 12-25 03:45 | +20 | XRP | DOWN | 0.60 | open |  |
| 12-25 03:45 | +15 | XRP | DOWN | 0.60 | open |  |
| 12-25 03:45 | +10 | XRP | DOWN | 0.60 | open |  |
| 12-25 03:45 | +5 | XRP | DOWN | 0.60 | 0.67 | 0.37 |
| 12-25 03:42 | +10 stop | HYPE | DOWN | 0.63 | 0.45 | -2.15 |
| 12-25 03:42 | +5 | HYPE | DOWN | 0.60 | 0.72 | 0.88 |
| 12-25 03:42 | +10 stop | HYPE | UP | 0.59 | 0.69 | 0.68 |
| 12-25 03:42 | +15 | HYPE | UP | 0.60 | no | -6.17 |
| 12-25 03:42 | +10 | HYPE | UP | 0.60 | no | -6.17 |
| 12-25 03:42 | +5 | HYPE | UP | 0.63 | 0.69 | 0.28 |
| 12-25 03:40 | +10 stop | HYPE | DOWN | 0.62 | 0.37 | -2.84 |
| 12-25 03:39 | +10 stop | BNB | UP | 0.59 | 0.74 | 1.19 |
| 12-25 03:38 | +10 stop | ZEC | UP | 0.70 | 0.80 | 0.73 |
| 12-25 03:37 | +10 stop | XRP | UP | 0.63 | 0.75 | 0.89 |
| 12-25 03:37 | +10 | ZEC | UP | 0.60 | 0.73 | 0.99 |
| 12-25 03:37 | +5 | BNB | DOWN | 0.67 | yes | -6.86 |
| 12-25 03:37 | +5 | ZEC | UP | 0.65 | 0.73 | 0.50 |
| 12-25 03:36 | +10 stop | BTC | UP | 0.68 | 0.82 | 1.13 |
| 12-25 03:36 | +10 | BTC | UP | 0.68 | 0.82 | 1.13 |

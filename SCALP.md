# Range-Scalp Bot

*Updated Sat Dec 19 15:55 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 91796 | 80077 | 11719 (236) | 5 | $-24658.70 | -4.3% |
| **+10¢** | 68055 | 54346 | 13709 (293) | 6 | $-23230.36 | -5.4% |
| **+15¢** | 56967 | 42212 | 14755 (374) | 6 | $-20873.55 | -5.8% |
| **+20¢** | 50685 | 35174 | 15511 (458) | 7 | $-18744.77 | -5.9% |
| **+10¢ (15¢ stop)** | 110994 | 110681 | 313 (189) | 2 | $-40269.63 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-19 15:55 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-19 15:54 | +10 | BNB | DOWN | 0.70 | open |  |
| 12-19 15:54 | +10 stop | SOL | UP | 0.58 | open |  |
| 12-19 15:54 | +10 stop | BNB | DOWN | 0.59 | open |  |
| 12-19 15:54 | +10 stop | ETH | UP | 0.68 | 0.53 | -1.84 |
| 12-19 15:54 | +10 stop | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-19 15:54 | +15 | BTC | DOWN | 0.62 | 0.85 | 2.04 |
| 12-19 15:54 | +10 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-19 15:54 | +5 | BTC | DOWN | 0.62 | 0.75 | 0.99 |
| 12-19 15:53 | +10 stop | BNB | DOWN | 0.58 | 0.37 | -2.45 |
| 12-19 15:52 | +10 stop | XRP | UP | 0.61 | 0.75 | 1.09 |
| 12-19 15:52 | +10 stop | SOL | DOWN | 0.68 | 0.52 | -1.94 |
| 12-19 15:52 | +20 | SOL | DOWN | 0.67 | open |  |
| 12-19 15:52 | +10 | SOL | DOWN | 0.67 | open |  |
| 12-19 15:52 | +5 | SOL | DOWN | 0.67 | open |  |
| 12-19 15:51 | +10 stop | XRP | UP | 0.53 | 0.64 | 0.75 |
| 12-19 15:51 | +10 stop | ZEC | DOWN | 0.66 | 0.78 | 0.93 |
| 12-19 15:51 | +5 | ZEC | DOWN | 0.66 | 0.71 | 0.21 |
| 12-19 15:51 | +10 stop | DOGE | UP | 0.66 | 0.77 | 0.81 |
| 12-19 15:51 | +10 stop | NEAR | DOWN | 0.66 | 0.80 | 1.12 |
| 12-19 15:51 | +10 stop | BTC | DOWN | 0.70 | 0.85 | 1.26 |
| 12-19 15:49 | +10 stop | DOGE | UP | 0.70 | 0.55 | -1.83 |
| 12-19 15:49 | +10 stop | ETH | UP | 0.64 | 0.78 | 1.10 |
| 12-19 15:49 | +10 stop | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-19 15:49 | +10 | HYPE | DOWN | 0.69 | 0.79 | 0.73 |
| 12-19 15:49 | +5 | HYPE | DOWN | 0.69 | 0.75 | 0.31 |
| 12-19 15:48 | +5 | SOL | DOWN | 0.61 | 0.66 | 0.17 |
| 12-19 15:48 | +5 | ETH | DOWN | 0.54 | open |  |
| 12-19 15:48 | +5 | XRP | DOWN | 0.53 | open |  |
| 12-19 15:48 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 15:48 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-19 15:48 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-19 15:48 | +10 stop | NEAR | UP | 0.67 | 0.45 | -2.54 |
| 12-19 15:48 | +20 | NEAR | UP | 0.67 | open |  |
| 12-19 15:48 | +15 | NEAR | UP | 0.67 | open |  |
| 12-19 15:48 | +10 | NEAR | UP | 0.67 | open |  |
| 12-19 15:48 | +5 | NEAR | UP | 0.67 | open |  |
| 12-19 15:47 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.21 |
| 12-19 15:46 | +5 | ZEC | DOWN | 0.54 | 0.62 | 0.45 |
| 12-19 15:46 | +10 stop | DOGE | UP | 0.68 | 0.52 | -1.94 |

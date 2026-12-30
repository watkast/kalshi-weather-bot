# Range-Scalp Bot

*Updated Wed Dec 30 07:14 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 106659 | 93064 | 13595 (281) | 4 | $-28547.79 | -4.3% |
| **+10¢** | 78861 | 62922 | 15939 (350) | 4 | $-27192.63 | -5.5% |
| **+15¢** | 65943 | 48810 | 17133 (440) | 4 | $-24379.65 | -5.9% |
| **+20¢** | 58685 | 40664 | 18021 (542) | 4 | $-21915.75 | -6.0% |
| **+10¢ (15¢ stop)** | 128308 | 127927 | 381 (229) | 0 | $-45315.35 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-30 07:12 | +10 stop | ETH | DOWN | 0.61 | 0.77 | 1.30 |
| 12-30 07:12 | +20 | ETH | DOWN | 0.61 | 0.93 | 2.93 |
| 12-30 07:12 | +15 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-30 07:12 | +10 | ETH | DOWN | 0.60 | 0.77 | 1.40 |
| 12-30 07:12 | +5 | ETH | DOWN | 0.60 | 0.69 | 0.58 |
| 12-30 07:12 | +10 stop | NEAR | UP | 0.63 | 0.43 | -2.35 |
| 12-30 07:12 | +20 | NEAR | UP | 0.62 | open |  |
| 12-30 07:12 | +15 | NEAR | UP | 0.53 | open |  |
| 12-30 07:12 | +10 | NEAR | UP | 0.53 | open |  |
| 12-30 07:12 | +5 | NEAR | UP | 0.53 | open |  |
| 12-30 07:12 | +10 stop | SOL | UP | 0.71 | 0.18 | -5.56 |
| 12-30 07:12 | +20 | SOL | UP | 0.71 | open |  |
| 12-30 07:12 | +15 | SOL | UP | 0.71 | open |  |
| 12-30 07:12 | +10 | SOL | UP | 0.71 | open |  |
| 12-30 07:12 | +5 | SOL | UP | 0.71 | open |  |
| 12-30 07:11 | +10 stop | DOGE | DOWN | 0.35 | 0.62 | 2.37 |
| 12-30 07:10 | +10 stop | XRP | DOWN | 0.58 | 0.17 | -4.38 |
| 12-30 07:10 | +10 | XRP | DOWN | 0.58 | open |  |
| 12-30 07:10 | +5 | XRP | DOWN | 0.58 | open |  |
| 12-30 07:08 | +10 stop | DOGE | DOWN | 0.65 | 0.34 | -3.42 |
| 12-30 07:06 | +10 stop | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 07:06 | +15 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-30 07:06 | +10 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 07:06 | +5 | BTC | DOWN | 0.65 | 0.75 | 0.70 |
| 12-30 07:06 | +10 stop | DOGE | UP | 0.65 | 0.46 | -2.24 |
| 12-30 07:05 | +10 stop | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 07:05 | +20 | SOL | DOWN | 0.64 | 0.84 | 1.73 |
| 12-30 07:05 | +15 | SOL | DOWN | 0.64 | 0.81 | 1.42 |
| 12-30 07:05 | +10 | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 07:05 | +5 | SOL | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 07:05 | +10 stop | HYPE | DOWN | 0.46 | 0.64 | 1.45 |
| 12-30 07:05 | +20 | HYPE | DOWN | 0.46 | 0.70 | 2.07 |
| 12-30 07:05 | +15 | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 12-30 07:05 | +10 | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 12-30 07:05 | +5 | HYPE | DOWN | 0.47 | 0.64 | 1.35 |
| 12-30 07:03 | +10 stop | NEAR | DOWN | 0.66 | 0.77 | 0.81 |
| 12-30 07:03 | +10 | NEAR | DOWN | 0.65 | 0.77 | 0.91 |
| 12-30 07:03 | +5 | NEAR | DOWN | 0.65 | 0.70 | 0.19 |
| 12-30 07:03 | +10 | DOGE | DOWN | 0.67 | open |  |
| 12-30 07:02 | +10 stop | DOGE | DOWN | 0.69 | 0.39 | -3.32 |

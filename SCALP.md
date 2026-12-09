# Range-Scalp Bot

*Updated Wed Dec 09 23:52 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83494 | 72809 | 10685 (200) | 6 | $-22744.05 | -4.3% |
| **+10¢** | 61996 | 49487 | 12509 (252) | 6 | $-21564.56 | -5.5% |
| **+15¢** | 51922 | 38457 | 13465 (316) | 7 | $-19496.29 | -6.0% |
| **+20¢** | 46223 | 32060 | 14163 (391) | 8 | $-17639.13 | -6.1% |
| **+10¢ (15¢ stop)** | 101357 | 101087 | 270 (162) | 6 | $-37529.01 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-09 23:51 | +5 | HYPE | DOWN | 0.57 | 0.70 | 0.97 |
| 12-09 23:51 | +10 stop | NEAR | UP | 0.60 | open |  |
| 12-09 23:50 | +10 stop | XRP | UP | 0.68 | open |  |
| 12-09 23:50 | +10 stop | BNB | DOWN | 0.67 | open |  |
| 12-09 23:50 | +10 stop | HYPE | UP | 0.50 | 0.28 | -2.53 |
| 12-09 23:50 | +10 stop | DOGE | UP | 0.61 | 0.71 | 0.68 |
| 12-09 23:50 | +5 | HYPE | UP | 0.50 | 0.55 | 0.14 |
| 12-09 23:50 | +10 | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-09 23:49 | +10 stop | SOL | UP | 0.59 | open |  |
| 12-09 23:49 | +5 | DOGE | DOWN | 0.66 | open |  |
| 12-09 23:49 | +5 | ETH | DOWN | 0.70 | 0.76 | 0.32 |
| 12-09 23:48 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-09 23:48 | +10 stop | BNB | DOWN | 0.69 | 0.47 | -2.53 |
| 12-09 23:48 | +10 stop | ETH | DOWN | 0.68 | open |  |
| 12-09 23:48 | +10 stop | SOL | DOWN | 0.70 | 0.37 | -3.62 |
| 12-09 23:48 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-09 23:48 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-09 23:48 | +10 | SOL | DOWN | 0.70 | open |  |
| 12-09 23:48 | +5 | SOL | DOWN | 0.69 | open |  |
| 12-09 23:48 | +10 stop | DOGE | DOWN | 0.70 | 0.41 | -3.22 |
| 12-09 23:48 | +10 stop | XRP | UP | 0.54 | 0.64 | 0.65 |
| 12-09 23:47 | +10 stop | BNB | UP | 0.52 | 0.35 | -2.04 |
| 12-09 23:47 | +10 stop | BTC | UP | 0.68 | 0.48 | -2.34 |
| 12-09 23:47 | +10 stop | DOGE | UP | 0.63 | 0.40 | -2.64 |
| 12-09 23:47 | +10 stop | ETH | UP | 0.63 | 0.46 | -2.05 |
| 12-09 23:47 | +5 | XRP | UP | 0.70 | open |  |
| 12-09 23:46 | +10 stop | HYPE | DOWN | 0.60 | 0.41 | -2.24 |
| 12-09 23:46 | +20 | HYPE | DOWN | 0.60 | open |  |
| 12-09 23:46 | +15 | HYPE | DOWN | 0.60 | open |  |
| 12-09 23:46 | +10 | HYPE | DOWN | 0.59 | 0.70 | 0.78 |
| 12-09 23:46 | +5 | HYPE | DOWN | 0.59 | 0.64 | 0.16 |
| 12-09 23:46 | +10 stop | XRP | DOWN | 0.51 | 0.28 | -2.63 |
| 12-09 23:46 | +20 | XRP | DOWN | 0.52 | open |  |
| 12-09 23:46 | +15 | XRP | DOWN | 0.52 | open |  |
| 12-09 23:46 | +10 | XRP | DOWN | 0.52 | open |  |
| 12-09 23:46 | +5 | XRP | DOWN | 0.52 | 0.59 | 0.35 |
| 12-09 23:46 | +10 stop | BNB | DOWN | 0.68 | 0.47 | -2.44 |
| 12-09 23:46 | +20 | BNB | DOWN | 0.68 | open |  |
| 12-09 23:46 | +15 | BNB | DOWN | 0.68 | open |  |
| 12-09 23:46 | +10 | BNB | DOWN | 0.68 | open |  |

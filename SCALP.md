# Range-Scalp Bot

*Updated Thu Dec 24 02:01 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 98121 | 85601 | 12520 (251) | 3 | $-26399.75 | -4.3% |
| **+10¢** | 72619 | 57959 | 14660 (307) | 3 | $-25079.96 | -5.5% |
| **+15¢** | 60796 | 45027 | 15769 (391) | 3 | $-22474.64 | -5.9% |
| **+20¢** | 54065 | 37478 | 16587 (485) | 3 | $-20261.14 | -6.0% |
| **+10¢ (15¢ stop)** | 118342 | 117999 | 343 (203) | 3 | $-42582.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-24 02:01 | +10 stop | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:01 | +20 | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:01 | +15 | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:01 | +10 | ZEC | DOWN | 0.51 | open |  |
| 12-24 02:01 | +5 | ZEC | DOWN | 0.50 | open |  |
| 12-24 02:01 | +10 stop | BTC | UP | 0.67 | open |  |
| 12-24 02:01 | +20 | BTC | UP | 0.67 | open |  |
| 12-24 02:01 | +15 | BTC | UP | 0.68 | open |  |
| 12-24 02:01 | +10 | BTC | UP | 0.68 | open |  |
| 12-24 02:01 | +5 | BTC | UP | 0.68 | open |  |
| 12-24 02:01 | +10 stop | XRP | UP | 0.62 | open |  |
| 12-24 02:01 | +20 | XRP | UP | 0.62 | open |  |
| 12-24 02:01 | +15 | XRP | UP | 0.62 | open |  |
| 12-24 02:01 | +10 | XRP | UP | 0.62 | open |  |
| 12-24 02:01 | +5 | XRP | UP | 0.62 | open |  |
| 12-24 01:58 | +10 stop | NEAR | DOWN | 0.29 | 0.65 | 3.29 |
| 12-24 01:55 | +10 stop | DOGE | UP | 0.70 | 0.89 | 1.68 |
| 12-24 01:55 | +5 | DOGE | UP | 0.70 | 0.78 | 0.52 |
| 12-24 01:54 | +10 stop | HYPE | UP | 0.69 | 0.80 | 0.83 |
| 12-24 01:54 | +10 stop | ETH | DOWN | 0.57 | 0.37 | -2.35 |
| 12-24 01:54 | +10 stop | BTC | DOWN | 0.66 | 0.51 | -1.84 |
| 12-24 01:54 | +15 | BTC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-24 01:54 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-24 01:54 | +5 | BTC | DOWN | 0.69 | 0.77 | 0.52 |
| 12-24 01:54 | +20 | BTC | DOWN | 0.71 | 0.97 | 2.45 |
| 12-24 01:54 | +10 stop | XRP | UP | 0.60 | 0.71 | 0.78 |
| 12-24 01:54 | +10 stop | BNB | UP | 0.53 | 0.69 | 1.27 |
| 12-24 01:53 | +10 stop | ETH | UP | 0.66 | 0.42 | -2.74 |
| 12-24 01:53 | +5 | ETH | UP | 0.66 | 0.71 | 0.19 |
| 12-24 01:53 | +5 | DOGE | UP | 0.59 | 0.65 | 0.27 |
| 12-24 01:53 | +10 stop | HYPE | UP | 0.63 | 0.48 | -1.85 |
| 12-24 01:52 | +10 stop | SOL | UP | 0.67 | 0.78 | 0.81 |
| 12-24 01:52 | +10 stop | DOGE | DOWN | 0.55 | 0.34 | -2.44 |
| 12-24 01:52 | +20 | DOGE | DOWN | 0.55 | yes | -5.68 |
| 12-24 01:52 | +15 | DOGE | DOWN | 0.55 | yes | -5.68 |
| 12-24 01:52 | +10 | DOGE | DOWN | 0.55 | yes | -5.68 |
| 12-24 01:52 | +5 | DOGE | DOWN | 0.55 | 0.60 | 0.15 |
| 12-24 01:52 | +5 | ETH | DOWN | 0.52 | 0.62 | 0.65 |
| 12-24 01:51 | +10 stop | HYPE | DOWN | 0.69 | 0.50 | -2.23 |
| 12-24 01:51 | +15 | HYPE | DOWN | 0.69 | 0.92 | 2.10 |

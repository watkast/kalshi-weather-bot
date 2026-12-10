# Range-Scalp Bot

*Updated Thu Dec 10 14:59 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 84081 | 73328 | 10753 (207) | 2 | $-22806.38 | -4.3% |
| **+10¢** | 62427 | 49838 | 12589 (259) | 2 | $-21595.13 | -5.5% |
| **+15¢** | 52266 | 38710 | 13556 (324) | 3 | $-19573.11 | -6.0% |
| **+20¢** | 46522 | 32267 | 14255 (400) | 3 | $-17665.47 | -6.1% |
| **+10¢ (15¢ stop)** | 102049 | 101773 | 276 (167) | 0 | $-37717.90 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 14:58 | +10 stop | HYPE | UP | 0.31 | 0.65 | 3.12 |
| 12-10 14:58 | +20 | HYPE | UP | 0.34 | 0.65 | 2.78 |
| 12-10 14:58 | +15 | HYPE | UP | 0.36 | 0.65 | 2.57 |
| 12-10 14:58 | +10 | HYPE | UP | 0.42 | 0.65 | 1.96 |
| 12-10 14:58 | +5 | HYPE | UP | 0.43 | 0.65 | 1.86 |
| 12-10 14:57 | +10 stop | XRP | UP | 0.58 | 0.40 | -2.15 |
| 12-10 14:57 | +10 stop | SOL | UP | 0.63 | 0.35 | -3.13 |
| 12-10 14:55 | +10 stop | SOL | DOWN | 0.65 | 0.38 | -3.03 |
| 12-10 14:55 | +10 stop | XRP | DOWN | 0.55 | 0.26 | -3.21 |
| 12-10 14:55 | +10 stop | BTC | UP | 0.69 | 0.86 | 1.46 |
| 12-10 14:54 | +10 stop | DOGE | UP | 0.70 | 0.51 | -2.23 |
| 12-10 14:54 | +10 stop | SOL | DOWN | 0.67 | 0.83 | 1.34 |
| 12-10 14:52 | +10 stop | XRP | UP | 0.54 | 0.27 | -3.02 |
| 12-10 14:52 | +10 stop | ETH | UP | 0.66 | 0.76 | 0.71 |
| 12-10 14:52 | +10 stop | BTC | UP | 0.61 | 0.41 | -2.34 |
| 12-10 14:52 | +10 stop | BNB | UP | 0.63 | 0.36 | -3.04 |
| 12-10 14:51 | +10 stop | XRP | DOWN | 0.57 | 0.40 | -2.04 |
| 12-10 14:51 | +10 stop | HYPE | UP | 0.70 | 0.85 | 1.26 |
| 12-10 14:51 | +10 | HYPE | UP | 0.70 | 0.85 | 1.26 |
| 12-10 14:51 | +5 | HYPE | UP | 0.70 | 0.75 | 0.21 |
| 12-10 14:51 | +10 stop | DOGE | UP | 0.53 | 0.65 | 0.86 |
| 12-10 14:51 | +10 stop | BTC | UP | 0.51 | 0.63 | 0.85 |
| 12-10 14:51 | +10 stop | BNB | UP | 0.47 | 0.61 | 1.05 |
| 12-10 14:51 | +10 stop | ETH | UP | 0.47 | 0.59 | 0.85 |
| 12-10 14:50 | +10 stop | HYPE | UP | 0.54 | 0.64 | 0.65 |
| 12-10 14:49 | +10 stop | BNB | DOWN | 0.64 | 0.45 | -2.25 |
| 12-10 14:48 | +10 stop | ZEC | UP | 0.65 | 0.75 | 0.70 |
| 12-10 14:48 | +20 | ZEC | UP | 0.65 | 0.85 | 1.75 |
| 12-10 14:48 | +15 | ZEC | UP | 0.65 | 0.80 | 1.22 |
| 12-10 14:48 | +10 | ZEC | UP | 0.66 | 0.80 | 1.12 |
| 12-10 14:48 | +5 | ZEC | UP | 0.64 | 0.70 | 0.28 |
| 12-10 14:48 | +10 stop | SOL | DOWN | 0.70 | 0.55 | -1.83 |
| 12-10 14:48 | +10 stop | XRP | DOWN | 0.66 | 0.51 | -1.84 |
| 12-10 14:48 | +10 stop | ETH | DOWN | 0.70 | 0.47 | -2.63 |
| 12-10 14:48 | +10 stop | BTC | DOWN | 0.66 | 0.40 | -2.93 |
| 12-10 14:48 | +10 stop | DOGE | DOWN | 0.60 | 0.39 | -2.42 |
| 12-10 14:47 | +10 stop | HYPE | UP | 0.58 | 0.39 | -2.25 |
| 12-10 14:47 | +20 | HYPE | UP | 0.57 | 0.79 | 1.90 |
| 12-10 14:47 | +15 | HYPE | UP | 0.57 | 0.75 | 1.48 |
| 12-10 14:47 | +10 | HYPE | UP | 0.57 | 0.69 | 0.87 |

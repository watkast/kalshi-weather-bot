# Range-Scalp Bot

*Updated Tue Dec 22 01:43 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 95437 | 83258 | 12179 (250) | 2 | $-25562.73 | -4.3% |
| **+10¢** | 70689 | 56445 | 14244 (306) | 2 | $-24146.03 | -5.4% |
| **+15¢** | 59149 | 43826 | 15323 (390) | 4 | $-21632.92 | -5.8% |
| **+20¢** | 52600 | 36487 | 16113 (480) | 4 | $-19461.18 | -5.9% |
| **+10¢ (15¢ stop)** | 115230 | 114899 | 331 (199) | 0 | $-41626.66 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-22 01:41 | +5 | BTC | DOWN | 0.68 | 0.80 | 0.92 |
| 12-22 01:41 | +10 stop | BTC | DOWN | 0.64 | 0.80 | 1.31 |
| 12-22 01:41 | +10 stop | BNB | DOWN | 0.70 | 0.82 | 0.95 |
| 12-22 01:41 | +5 | BNB | DOWN | 0.70 | 0.82 | 0.95 |
| 12-22 01:40 | +10 stop | BTC | UP | 0.38 | 0.60 | 1.86 |
| 12-22 01:39 | +10 stop | BTC | DOWN | 0.59 | 0.38 | -2.44 |
| 12-22 01:39 | +5 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 12-22 01:39 | +10 stop | ETH | UP | 0.65 | 0.47 | -2.14 |
| 12-22 01:39 | +10 stop | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-22 01:39 | +20 | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-22 01:39 | +15 | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-22 01:39 | +10 | XRP | DOWN | 0.64 | 0.86 | 1.94 |
| 12-22 01:39 | +5 | XRP | DOWN | 0.64 | 0.73 | 0.59 |
| 12-22 01:37 | +10 stop | BTC | DOWN | 0.64 | 0.76 | 0.90 |
| 12-22 01:37 | +15 | BNB | DOWN | 0.71 | open |  |
| 12-22 01:37 | +10 | BNB | DOWN | 0.71 | 0.82 | 0.84 |
| 12-22 01:37 | +5 | BNB | DOWN | 0.71 | 0.78 | 0.42 |
| 12-22 01:36 | +10 stop | ETH | DOWN | 0.58 | 0.35 | -2.64 |
| 12-22 01:36 | +10 stop | ETH | UP | 0.44 | 0.63 | 1.55 |
| 12-22 01:36 | +10 stop | DOGE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-22 01:36 | +10 | DOGE | DOWN | 0.64 | 0.78 | 1.10 |
| 12-22 01:36 | +5 | DOGE | DOWN | 0.64 | 0.73 | 0.59 |
| 12-22 01:36 | +5 | SOL | DOWN | 0.64 | 0.69 | 0.18 |
| 12-22 01:35 | +10 stop | BTC | DOWN | 0.69 | 0.47 | -2.53 |
| 12-22 01:35 | +20 | BTC | DOWN | 0.71 | open |  |
| 12-22 01:35 | +15 | BTC | DOWN | 0.69 | open |  |
| 12-22 01:35 | +10 | BTC | DOWN | 0.69 | 0.80 | 0.83 |
| 12-22 01:35 | +5 | BTC | DOWN | 0.69 | 0.76 | 0.42 |
| 12-22 01:34 | +5 | SOL | DOWN | 0.69 | 0.74 | 0.21 |
| 12-22 01:34 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-22 01:34 | +5 | XRP | DOWN | 0.69 | 0.74 | 0.21 |
| 12-22 01:34 | +10 stop | HYPE | DOWN | 0.64 | 0.47 | -2.05 |
| 12-22 01:34 | +10 | HYPE | DOWN | 0.64 | open |  |
| 12-22 01:33 | +5 | HYPE | DOWN | 0.71 | open |  |
| 12-22 01:32 | +10 stop | NEAR | DOWN | 0.60 | 0.83 | 2.03 |
| 12-22 01:32 | +10 | NEAR | DOWN | 0.60 | 0.83 | 2.03 |
| 12-22 01:32 | +10 stop | HYPE | DOWN | 0.57 | 0.68 | 0.76 |
| 12-22 01:32 | +20 | HYPE | DOWN | 0.57 | open |  |
| 12-22 01:32 | +15 | HYPE | DOWN | 0.57 | open |  |
| 12-22 01:32 | +10 | HYPE | DOWN | 0.57 | 0.68 | 0.76 |

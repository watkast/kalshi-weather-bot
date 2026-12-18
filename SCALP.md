# Range-Scalp Bot

*Updated Fri Dec 18 04:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 89376 | 77942 | 11434 (230) | 6 | $-24150.26 | -4.3% |
| **+10¢** | 66316 | 52946 | 13370 (286) | 6 | $-22719.84 | -5.5% |
| **+15¢** | 55518 | 41133 | 14385 (363) | 7 | $-20415.81 | -5.9% |
| **+20¢** | 49406 | 34285 | 15121 (445) | 8 | $-18328.54 | -5.9% |
| **+10¢ (15¢ stop)** | 108176 | 107871 | 305 (185) | 4 | $-39314.95 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-18 04:39 | +10 stop | NEAR | UP | 0.58 | 0.69 | 0.77 |
| 12-18 04:39 | +10 stop | ETH | DOWN | 0.66 | open |  |
| 12-18 04:39 | +20 | ETH | DOWN | 0.66 | open |  |
| 12-18 04:39 | +15 | ETH | DOWN | 0.66 | open |  |
| 12-18 04:39 | +10 | ETH | DOWN | 0.66 | open |  |
| 12-18 04:39 | +5 | ETH | DOWN | 0.67 | open |  |
| 12-18 04:39 | +10 stop | BTC | DOWN | 0.61 | open |  |
| 12-18 04:39 | +15 | BTC | DOWN | 0.61 | open |  |
| 12-18 04:39 | +10 | BTC | DOWN | 0.61 | open |  |
| 12-18 04:39 | +5 | BTC | DOWN | 0.61 | open |  |
| 12-18 04:38 | +5 | BNB | DOWN | 0.64 | open |  |
| 12-18 04:38 | +10 stop | ZEC | UP | 0.70 | 0.83 | 1.05 |
| 12-18 04:37 | +10 stop | NEAR | UP | 0.62 | 0.47 | -1.85 |
| 12-18 04:35 | +10 stop | BNB | DOWN | 0.64 | open |  |
| 12-18 04:35 | +10 | BNB | DOWN | 0.64 | open |  |
| 12-18 04:35 | +5 | BNB | DOWN | 0.64 | 0.69 | 0.18 |
| 12-18 04:35 | +5 | ETH | DOWN | 0.68 | 0.76 | 0.51 |
| 12-18 04:34 | +10 stop | NEAR | UP | 0.58 | 0.70 | 0.88 |
| 12-18 04:33 | +10 stop | DOGE | DOWN | 0.61 | 0.72 | 0.78 |
| 12-18 04:33 | +10 stop | NEAR | UP | 0.50 | 0.65 | 1.16 |
| 12-18 04:33 | +5 | HYPE | UP | 0.68 | 0.74 | 0.30 |
| 12-18 04:33 | +10 stop | XRP | UP | 0.53 | open |  |
| 12-18 04:33 | +10 stop | ZEC | UP | 0.43 | 0.54 | 0.74 |
| 12-18 04:33 | +5 | ETH | DOWN | 0.60 | 0.70 | 0.68 |
| 12-18 04:33 | +5 | BTC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-18 04:32 | +5 | ETH | DOWN | 0.57 | 0.63 | 0.25 |
| 12-18 04:30 | +10 stop | SOL | DOWN | 0.70 | 0.84 | 1.15 |
| 12-18 04:30 | +20 | SOL | DOWN | 0.70 | open |  |
| 12-18 04:30 | +15 | SOL | DOWN | 0.70 | open |  |
| 12-18 04:30 | +10 | SOL | DOWN | 0.70 | 0.84 | 1.15 |
| 12-18 04:30 | +5 | SOL | DOWN | 0.70 | 0.76 | 0.32 |
| 12-18 04:30 | +10 stop | NEAR | DOWN | 0.57 | 0.36 | -2.45 |
| 12-18 04:30 | +20 | NEAR | DOWN | 0.57 | open |  |
| 12-18 04:30 | +15 | NEAR | DOWN | 0.57 | open |  |
| 12-18 04:30 | +10 | NEAR | DOWN | 0.57 | open |  |
| 12-18 04:30 | +5 | NEAR | DOWN | 0.57 | open |  |
| 12-18 04:30 | +10 stop | HYPE | UP | 0.60 | 0.74 | 1.09 |
| 12-18 04:30 | +20 | HYPE | UP | 0.60 | 0.88 | 2.55 |
| 12-18 04:30 | +15 | HYPE | UP | 0.60 | 0.88 | 2.55 |
| 12-18 04:30 | +10 | HYPE | UP | 0.61 | 0.74 | 1.03 |

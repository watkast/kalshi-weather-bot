# Range-Scalp Bot

*Updated Wed Dec 16 17:37 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 87434 | 76245 | 11189 (224) | 1 | $-23650.02 | -4.3% |
| **+10¢** | 64906 | 51827 | 13079 (278) | 1 | $-22233.17 | -5.5% |
| **+15¢** | 54325 | 40244 | 14081 (352) | 2 | $-20070.43 | -5.9% |
| **+20¢** | 48353 | 33540 | 14813 (432) | 4 | $-18118.90 | -6.0% |
| **+10¢ (15¢ stop)** | 105906 | 105606 | 300 (182) | 0 | $-38702.64 | -5.8% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-16 17:33 | +10 stop | DOGE | UP | 0.54 | 0.35 | -2.24 |
| 12-16 17:33 | +10 stop | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-16 17:33 | +15 | XRP | DOWN | 0.64 | 0.83 | 1.63 |
| 12-16 17:33 | +10 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-16 17:33 | +5 | XRP | DOWN | 0.64 | 0.74 | 0.69 |
| 12-16 17:32 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-16 17:32 | +20 | SOL | DOWN | 0.68 | 0.90 | 1.97 |
| 12-16 17:32 | +15 | SOL | DOWN | 0.68 | 0.83 | 1.24 |
| 12-16 17:32 | +10 | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 12-16 17:32 | +5 | SOL | DOWN | 0.68 | 0.74 | 0.30 |
| 12-16 17:32 | +10 stop | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 17:32 | +10 | ETH | DOWN | 0.58 | 0.74 | 1.28 |
| 12-16 17:32 | +5 | ETH | DOWN | 0.58 | 0.63 | 0.15 |
| 12-16 17:31 | +10 stop | DOGE | DOWN | 0.70 | 0.54 | -1.92 |
| 12-16 17:31 | +20 | DOGE | DOWN | 0.70 | open |  |
| 12-16 17:31 | +15 | DOGE | DOWN | 0.70 | 0.87 | 1.48 |
| 12-16 17:31 | +10 | DOGE | DOWN | 0.70 | 0.82 | 0.95 |
| 12-16 17:31 | +5 | DOGE | DOWN | 0.70 | 0.82 | 0.95 |
| 12-16 17:31 | +10 stop | BTC | DOWN | 0.67 | 0.50 | -2.04 |
| 12-16 17:31 | +20 | BTC | DOWN | 0.67 | open |  |
| 12-16 17:31 | +15 | BTC | DOWN | 0.67 | 0.85 | 1.55 |
| 12-16 17:31 | +10 | BTC | DOWN | 0.66 | 0.76 | 0.71 |
| 12-16 17:31 | +5 | BTC | DOWN | 0.66 | 0.73 | 0.40 |
| 12-16 17:30 | +10 stop | ETH | DOWN | 0.66 | 0.76 | 0.71 |
| 12-16 17:30 | +20 | ETH | DOWN | 0.65 | 0.85 | 1.75 |
| 12-16 17:30 | +15 | ETH | DOWN | 0.65 | 0.80 | 1.22 |
| 12-16 17:30 | +10 | ETH | DOWN | 0.65 | 0.76 | 0.81 |
| 12-16 17:30 | +5 | ETH | DOWN | 0.65 | 0.71 | 0.29 |
| 12-16 17:30 | +10 stop | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-16 17:30 | +20 | HYPE | DOWN | 0.58 | open |  |
| 12-16 17:30 | +15 | HYPE | DOWN | 0.58 | open |  |
| 12-16 17:30 | +10 | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-16 17:30 | +5 | HYPE | DOWN | 0.58 | 0.69 | 0.77 |
| 12-16 17:30 | +10 stop | XRP | DOWN | 0.66 | 0.83 | 1.44 |
| 12-16 17:30 | +20 | XRP | DOWN | 0.66 | 0.92 | 2.34 |
| 12-16 17:30 | +15 | XRP | DOWN | 0.66 | 0.83 | 1.44 |
| 12-16 17:30 | +10 | XRP | DOWN | 0.66 | 0.83 | 1.44 |
| 12-16 17:30 | +5 | XRP | DOWN | 0.67 | 0.83 | 1.34 |
| 12-16 17:30 | +10 stop | BNB | DOWN | 0.61 | 0.76 | 1.20 |
| 12-16 17:30 | +20 | BNB | DOWN | 0.61 | 0.84 | 2.03 |

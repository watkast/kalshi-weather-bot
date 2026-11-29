# Range-Scalp Bot

*Updated Sun Nov 29 02:39 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 75317 | 65724 | 9593 (172) | 0 | $-20150.90 | -4.3% |
| **+10¢** | 56099 | 44908 | 11191 (218) | 0 | $-18664.96 | -5.3% |
| **+15¢** | 46972 | 34919 | 12053 (276) | 0 | $-16687.56 | -5.7% |
| **+20¢** | 41790 | 29105 | 12685 (344) | 0 | $-15031.95 | -5.7% |
| **+10¢ (15¢ stop)** | 91637 | 91417 | 220 (136) | 0 | $-33839.58 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 11-29 02:35 | +5 | HYPE | DOWN | 0.68 | 0.78 | 0.71 |
| 11-29 02:33 | +5 | BTC | DOWN | 0.68 | 0.79 | 0.82 |
| 11-29 02:33 | +10 stop | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 11-29 02:33 | +10 | DOGE | DOWN | 0.63 | 0.76 | 1.00 |
| 11-29 02:33 | +5 | DOGE | DOWN | 0.63 | 0.71 | 0.48 |
| 11-29 02:32 | +5 | BNB | DOWN | 0.63 | 0.70 | 0.38 |
| 11-29 02:32 | +5 | ZEC | DOWN | 0.59 | 0.68 | 0.57 |
| 11-29 02:32 | +5 | ETH | DOWN | 0.63 | 0.73 | 0.69 |
| 11-29 02:32 | +10 stop | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 11-29 02:32 | +20 | BTC | DOWN | 0.58 | 0.79 | 1.80 |
| 11-29 02:32 | +15 | BTC | DOWN | 0.57 | 0.79 | 1.90 |
| 11-29 02:32 | +10 | BTC | DOWN | 0.58 | 0.69 | 0.77 |
| 11-29 02:32 | +5 | BTC | DOWN | 0.58 | 0.63 | 0.15 |
| 11-29 02:32 | +10 stop | ZEC | DOWN | 0.55 | 0.68 | 0.96 |
| 11-29 02:32 | +20 | ZEC | DOWN | 0.55 | 0.78 | 1.99 |
| 11-29 02:32 | +15 | ZEC | DOWN | 0.55 | 0.70 | 1.17 |
| 11-29 02:32 | +10 | ZEC | DOWN | 0.55 | 0.68 | 0.96 |
| 11-29 02:32 | +5 | ZEC | DOWN | 0.55 | 0.62 | 0.35 |
| 11-29 02:32 | +10 stop | NEAR | DOWN | 0.57 | 0.68 | 0.76 |
| 11-29 02:32 | +20 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
| 11-29 02:32 | +15 | NEAR | DOWN | 0.57 | 0.78 | 1.79 |
| 11-29 02:32 | +10 | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 11-29 02:32 | +5 | NEAR | DOWN | 0.58 | 0.68 | 0.66 |
| 11-29 02:32 | +10 stop | HYPE | DOWN | 0.61 | 0.78 | 1.42 |
| 11-29 02:32 | +20 | HYPE | DOWN | 0.61 | 0.88 | 2.47 |
| 11-29 02:32 | +15 | HYPE | DOWN | 0.61 | 0.78 | 1.42 |
| 11-29 02:32 | +10 | HYPE | DOWN | 0.61 | 0.78 | 1.42 |
| 11-29 02:32 | +5 | HYPE | DOWN | 0.61 | 0.67 | 0.29 |
| 11-29 02:31 | +10 stop | ETH | DOWN | 0.60 | 0.73 | 0.99 |
| 11-29 02:31 | +20 | ETH | DOWN | 0.59 | 0.79 | 1.71 |
| 11-29 02:31 | +15 | ETH | DOWN | 0.60 | 0.79 | 1.61 |
| 11-29 02:31 | +10 | ETH | DOWN | 0.60 | 0.73 | 0.99 |
| 11-29 02:31 | +5 | ETH | DOWN | 0.60 | 0.65 | 0.17 |
| 11-29 02:31 | +10 stop | SOL | DOWN | 0.68 | 0.79 | 0.82 |
| 11-29 02:31 | +20 | SOL | DOWN | 0.68 | 0.89 | 1.87 |
| 11-29 02:31 | +15 | SOL | DOWN | 0.69 | 0.85 | 1.36 |
| 11-29 02:31 | +10 | SOL | DOWN | 0.66 | 0.76 | 0.71 |
| 11-29 02:31 | +5 | SOL | DOWN | 0.65 | 0.71 | 0.29 |
| 11-29 02:31 | +10 stop | DOGE | DOWN | 0.52 | 0.62 | 0.65 |
| 11-29 02:31 | +20 | DOGE | DOWN | 0.52 | 0.76 | 2.09 |

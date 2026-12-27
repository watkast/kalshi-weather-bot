# Range-Scalp Bot

*Updated Sun Dec 27 07:21 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 102802 | 89725 | 13077 (269) | 1 | $-27328.09 | -4.2% |
| **+10¢** | 75993 | 60658 | 15335 (328) | 1 | $-26116.83 | -5.5% |
| **+15¢** | 63563 | 47089 | 16474 (411) | 1 | $-23308.98 | -5.8% |
| **+20¢** | 56547 | 39205 | 17342 (511) | 4 | $-21010.12 | -5.9% |
| **+10¢ (15¢ stop)** | 123711 | 123345 | 366 (219) | 0 | $-43981.81 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-27 07:18 | +5 | HYPE | DOWN | 0.69 | open |  |
| 12-27 07:17 | +5 | BTC | DOWN | 0.69 | 0.74 | 0.21 |
| 12-27 07:16 | +10 stop | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 07:16 | +20 | BTC | DOWN | 0.65 | 0.85 | 1.75 |
| 12-27 07:16 | +15 | BTC | DOWN | 0.65 | 0.81 | 1.33 |
| 12-27 07:16 | +10 | BTC | DOWN | 0.65 | 0.77 | 0.91 |
| 12-27 07:16 | +5 | BTC | DOWN | 0.65 | 0.71 | 0.29 |
| 12-27 07:16 | +10 stop | DOGE | DOWN | 0.68 | 0.79 | 0.83 |
| 12-27 07:16 | +20 | DOGE | DOWN | 0.67 | open |  |
| 12-27 07:16 | +15 | DOGE | DOWN | 0.66 | 0.84 | 1.54 |
| 12-27 07:16 | +10 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-27 07:16 | +5 | DOGE | DOWN | 0.67 | 0.79 | 0.92 |
| 12-27 07:16 | +10 stop | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-27 07:16 | +20 | ETH | DOWN | 0.68 | open |  |
| 12-27 07:16 | +15 | ETH | DOWN | 0.68 | 0.84 | 1.34 |
| 12-27 07:16 | +10 | ETH | DOWN | 0.68 | 0.78 | 0.71 |
| 12-27 07:16 | +5 | ETH | DOWN | 0.68 | 0.73 | 0.20 |
| 12-27 07:16 | +10 stop | HYPE | DOWN | 0.66 | 0.50 | -1.93 |
| 12-27 07:16 | +20 | HYPE | DOWN | 0.66 | open |  |
| 12-27 07:16 | +15 | HYPE | DOWN | 0.66 | open |  |
| 12-27 07:16 | +10 | HYPE | DOWN | 0.66 | open |  |
| 12-27 07:16 | +5 | HYPE | DOWN | 0.66 | 0.72 | 0.30 |
| 12-27 07:16 | +10 stop | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 07:16 | +20 | NEAR | DOWN | 0.71 | 0.92 | 1.85 |
| 12-27 07:16 | +15 | NEAR | DOWN | 0.71 | 0.88 | 1.47 |
| 12-27 07:16 | +10 | NEAR | DOWN | 0.71 | 0.82 | 0.84 |
| 12-27 07:16 | +5 | NEAR | DOWN | 0.71 | 0.76 | 0.22 |
| 12-27 07:16 | +10 stop | XRP | DOWN | 0.62 | 0.74 | 0.89 |
| 12-27 07:16 | +20 | XRP | DOWN | 0.61 | 0.81 | 1.72 |
| 12-27 07:16 | +15 | XRP | DOWN | 0.61 | 0.77 | 1.30 |
| 12-27 07:16 | +10 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 07:16 | +5 | XRP | DOWN | 0.61 | 0.71 | 0.68 |
| 12-27 07:16 | +10 stop | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 07:16 | +20 | ZEC | DOWN | 0.66 | open |  |
| 12-27 07:16 | +15 | ZEC | DOWN | 0.66 | 0.81 | 1.23 |
| 12-27 07:16 | +10 | ZEC | DOWN | 0.66 | 0.79 | 1.02 |
| 12-27 07:16 | +5 | ZEC | DOWN | 0.66 | 0.74 | 0.50 |
| 12-27 07:15 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-27 07:15 | +20 | SOL | DOWN | 0.64 | 0.85 | 1.84 |
| 12-27 07:15 | +15 | SOL | DOWN | 0.64 | 0.81 | 1.42 |

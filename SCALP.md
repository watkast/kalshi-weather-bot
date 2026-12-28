# Range-Scalp Bot

*Updated Mon Dec 28 22:48 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 105042 | 91654 | 13388 (273) | 7 | $-28147.54 | -4.3% |
| **+10¢** | 77648 | 61959 | 15689 (334) | 7 | $-26870.47 | -5.5% |
| **+15¢** | 64940 | 48080 | 16860 (418) | 8 | $-24048.98 | -5.9% |
| **+20¢** | 57802 | 40064 | 17738 (519) | 8 | $-21625.13 | -6.0% |
| **+10¢ (15¢ stop)** | 126381 | 126012 | 369 (221) | 6 | $-44679.60 | -5.7% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-28 22:48 | +10 stop | ETH | DOWN | 0.52 | open |  |
| 12-28 22:47 | +10 stop | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:47 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-28 22:47 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-28 22:47 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-28 22:47 | +5 | NEAR | DOWN | 0.65 | open |  |
| 12-28 22:46 | +5 | HYPE | DOWN | 0.59 | open |  |
| 12-28 22:46 | +10 stop | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +20 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +15 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +10 | SOL | DOWN | 0.62 | open |  |
| 12-28 22:46 | +5 | SOL | DOWN | 0.62 | 0.67 | 0.17 |
| 12-28 22:46 | +10 stop | ETH | DOWN | 0.53 | 0.63 | 0.65 |
| 12-28 22:46 | +10 | ETH | DOWN | 0.54 | open |  |
| 12-28 22:46 | +5 | XRP | DOWN | 0.67 | open |  |
| 12-28 22:46 | +10 stop | BNB | DOWN | 0.65 | open |  |
| 12-28 22:46 | +20 | BNB | DOWN | 0.65 | open |  |
| 12-28 22:46 | +15 | BNB | DOWN | 0.65 | open |  |
| 12-28 22:46 | +10 | BNB | DOWN | 0.65 | open |  |
| 12-28 22:46 | +5 | BNB | DOWN | 0.65 | open |  |
| 12-28 22:46 | +10 stop | BTC | DOWN | 0.56 | open |  |
| 12-28 22:46 | +20 | BTC | DOWN | 0.56 | open |  |
| 12-28 22:46 | +15 | BTC | DOWN | 0.56 | open |  |
| 12-28 22:46 | +10 | BTC | DOWN | 0.56 | open |  |
| 12-28 22:46 | +5 | BTC | DOWN | 0.56 | open |  |
| 12-28 22:46 | +5 | ETH | DOWN | 0.59 | open |  |
| 12-28 22:46 | +10 stop | ZEC | DOWN | 0.55 | open |  |
| 12-28 22:46 | +20 | ZEC | DOWN | 0.55 | open |  |
| 12-28 22:46 | +15 | ZEC | DOWN | 0.62 | open |  |
| 12-28 22:46 | +10 | ZEC | DOWN | 0.62 | open |  |
| 12-28 22:46 | +5 | ZEC | DOWN | 0.62 | open |  |
| 12-28 22:45 | +10 stop | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-28 22:45 | +20 | ETH | DOWN | 0.54 | open |  |
| 12-28 22:45 | +15 | ETH | DOWN | 0.54 | open |  |
| 12-28 22:45 | +10 | ETH | DOWN | 0.54 | 0.64 | 0.65 |
| 12-28 22:45 | +5 | ETH | DOWN | 0.54 | 0.60 | 0.25 |
| 12-28 22:45 | +10 stop | HYPE | DOWN | 0.61 | 0.46 | -1.85 |
| 12-28 22:45 | +20 | HYPE | DOWN | 0.61 | open |  |
| 12-28 22:45 | +15 | HYPE | DOWN | 0.61 | open |  |
| 12-28 22:45 | +10 | HYPE | DOWN | 0.61 | open |  |

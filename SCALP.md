# Range-Scalp Bot

*Updated Tue Dec 08 09:36 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 82426 | 71881 | 10545 (195) | 5 | $-22432.55 | -4.3% |
| **+10¢** | 61247 | 48910 | 12337 (243) | 6 | $-21202.60 | -5.5% |
| **+15¢** | 51290 | 38015 | 13275 (308) | 7 | $-19096.33 | -5.9% |
| **+20¢** | 45654 | 31685 | 13969 (383) | 7 | $-17305.22 | -6.0% |
| **+10¢ (15¢ stop)** | 100113 | 99851 | 262 (156) | 4 | $-36988.94 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-08 09:36 | +10 stop | ETH | DOWN | 0.70 | open |  |
| 12-08 09:36 | +15 | ETH | DOWN | 0.70 | open |  |
| 12-08 09:36 | +10 | ETH | DOWN | 0.70 | open |  |
| 12-08 09:36 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-08 09:35 | +5 | BNB | DOWN | 0.66 | 0.73 | 0.36 |
| 12-08 09:35 | +10 stop | HYPE | UP | 0.53 | open |  |
| 12-08 09:34 | +10 stop | BNB | DOWN | 0.58 | 0.73 | 1.20 |
| 12-08 09:34 | +5 | ETH | DOWN | 0.66 | 0.73 | 0.40 |
| 12-08 09:34 | +5 | BNB | DOWN | 0.48 | 0.59 | 0.75 |
| 12-08 09:34 | +10 stop | HYPE | UP | 0.47 | 0.58 | 0.74 |
| 12-08 09:34 | +10 stop | BTC | DOWN | 0.62 | 0.72 | 0.68 |
| 12-08 09:34 | +20 | BTC | DOWN | 0.62 | open |  |
| 12-08 09:34 | +15 | BTC | DOWN | 0.63 | open |  |
| 12-08 09:34 | +10 | BTC | DOWN | 0.63 | 0.73 | 0.69 |
| 12-08 09:34 | +5 | BTC | DOWN | 0.63 | 0.72 | 0.58 |
| 12-08 09:34 | +10 stop | SOL | UP | 0.68 | 0.53 | -1.84 |
| 12-08 09:34 | +10 | SOL | UP | 0.68 | open |  |
| 12-08 09:34 | +5 | DOGE | UP | 0.71 | open |  |
| 12-08 09:33 | +5 | BNB | UP | 0.55 | 0.65 | 0.66 |
| 12-08 09:32 | +5 | SOL | UP | 0.71 | open |  |
| 12-08 09:32 | +10 stop | BNB | UP | 0.63 | 0.39 | -2.74 |
| 12-08 09:32 | +15 | BNB | UP | 0.63 | open |  |
| 12-08 09:32 | +10 | BNB | UP | 0.63 | open |  |
| 12-08 09:32 | +5 | BNB | UP | 0.63 | 0.69 | 0.32 |
| 12-08 09:32 | +10 stop | DOGE | UP | 0.67 | open |  |
| 12-08 09:32 | +20 | DOGE | UP | 0.67 | open |  |
| 12-08 09:32 | +15 | DOGE | UP | 0.67 | open |  |
| 12-08 09:32 | +10 | DOGE | UP | 0.67 | open |  |
| 12-08 09:32 | +5 | DOGE | UP | 0.67 | 0.73 | 0.30 |
| 12-08 09:31 | +10 stop | SOL | UP | 0.63 | 0.74 | 0.79 |
| 12-08 09:31 | +20 | SOL | UP | 0.63 | open |  |
| 12-08 09:31 | +15 | SOL | UP | 0.61 | open |  |
| 12-08 09:31 | +10 | SOL | UP | 0.61 | 0.71 | 0.68 |
| 12-08 09:31 | +5 | SOL | UP | 0.61 | 0.66 | 0.17 |
| 12-08 09:31 | +10 stop | BNB | UP | 0.50 | 0.65 | 1.16 |
| 12-08 09:31 | +20 | BNB | UP | 0.50 | open |  |
| 12-08 09:31 | +15 | BNB | UP | 0.50 | 0.65 | 1.16 |
| 12-08 09:31 | +10 | BNB | UP | 0.50 | 0.65 | 1.16 |
| 12-08 09:31 | +5 | BNB | UP | 0.50 | 0.55 | 0.14 |
| 12-08 09:31 | +10 stop | ZEC | UP | 0.63 | 0.74 | 0.79 |

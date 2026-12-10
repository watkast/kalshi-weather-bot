# Range-Scalp Bot

*Updated Thu Dec 10 01:03 UTC. Paper money. Kalshi's 15-minute crypto up/down markets: when either side's price holds between 55¢ and 70¢ for 20 seconds, buy 10 contracts, sell at +5/+10/+15/+20¢, plus a +10¢ version that also cuts losses at −15¢ (five versions side by side), then look for the next one. Anything not sold rides to the close.*

[← Back to all bots](README.md)

## Verdict

🔴 **Losing overall.** The quick wins aren't covering the trades that never get there.

| Sell at | Trades | Sold early | Held to close (won) | Open | P&L | Return |
|---|---|---|---|---|---|---|
| **+5¢** | 83585 | 72892 | 10693 (200) | 3 | $-22753.37 | -4.3% |
| **+10¢** | 62061 | 49544 | 12517 (252) | 6 | $-21553.69 | -5.5% |
| **+15¢** | 51978 | 38503 | 13475 (316) | 8 | $-19485.93 | -6.0% |
| **+20¢** | 46275 | 32102 | 14173 (391) | 8 | $-17612.09 | -6.1% |
| **+10¢ (15¢ stop)** | 101456 | 101186 | 270 (162) | 5 | $-37526.75 | -5.9% |

## Latest trades

| Time (UTC) | Version | Coin | Side | Paid | Sold / result | P&L |
|---|---|---|---|---|---|---|
| 12-10 01:03 | +5 | ETH | DOWN | 0.70 | open |  |
| 12-10 01:03 | +5 | BTC | DOWN | 0.63 | open |  |
| 12-10 01:02 | +10 stop | BTC | DOWN | 0.60 | open |  |
| 12-10 01:02 | +20 | BTC | DOWN | 0.60 | open |  |
| 12-10 01:02 | +15 | BTC | DOWN | 0.60 | open |  |
| 12-10 01:02 | +10 | BTC | DOWN | 0.60 | open |  |
| 12-10 01:02 | +5 | BTC | DOWN | 0.60 | 0.65 | 0.17 |
| 12-10 01:02 | +10 stop | HYPE | DOWN | 0.69 | open |  |
| 12-10 01:01 | +10 stop | XRP | DOWN | 0.69 | open |  |
| 12-10 01:01 | +20 | XRP | DOWN | 0.70 | open |  |
| 12-10 01:01 | +15 | XRP | DOWN | 0.68 | open |  |
| 12-10 01:01 | +10 | XRP | DOWN | 0.68 | open |  |
| 12-10 01:01 | +5 | XRP | DOWN | 0.67 | 0.72 | 0.21 |
| 12-10 01:01 | +10 stop | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 01:01 | +20 | BNB | DOWN | 0.60 | open |  |
| 12-10 01:01 | +15 | BNB | DOWN | 0.60 | open |  |
| 12-10 01:01 | +10 | BNB | DOWN | 0.61 | 0.71 | 0.68 |
| 12-10 01:01 | +5 | BNB | DOWN | 0.60 | 0.71 | 0.76 |
| 12-10 01:01 | +10 stop | DOGE | DOWN | 0.64 | open |  |
| 12-10 01:01 | +20 | DOGE | DOWN | 0.64 | open |  |
| 12-10 01:01 | +15 | DOGE | DOWN | 0.64 | open |  |
| 12-10 01:01 | +10 | DOGE | DOWN | 0.64 | open |  |
| 12-10 01:01 | +5 | DOGE | DOWN | 0.64 | 0.71 | 0.38 |
| 12-10 01:01 | +10 stop | NEAR | DOWN | 0.64 | 0.74 | 0.74 |
| 12-10 01:01 | +20 | NEAR | DOWN | 0.64 | open |  |
| 12-10 01:01 | +15 | NEAR | DOWN | 0.65 | open |  |
| 12-10 01:01 | +10 | NEAR | DOWN | 0.65 | open |  |
| 12-10 01:01 | +5 | NEAR | DOWN | 0.65 | 0.71 | 0.30 |
| 12-10 01:01 | +5 | HYPE | DOWN | 0.70 | open |  |
| 12-10 01:01 | +10 stop | ETH | DOWN | 0.63 | open |  |
| 12-10 01:01 | +20 | ETH | DOWN | 0.63 | open |  |
| 12-10 01:01 | +15 | ETH | DOWN | 0.63 | open |  |
| 12-10 01:01 | +10 | ETH | DOWN | 0.63 | open |  |
| 12-10 01:01 | +5 | ETH | DOWN | 0.63 | 0.68 | 0.17 |
| 12-10 01:01 | +10 stop | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-10 01:01 | +20 | SOL | DOWN | 0.64 | open |  |
| 12-10 01:01 | +15 | SOL | DOWN | 0.64 | open |  |
| 12-10 01:01 | +10 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-10 01:01 | +5 | SOL | DOWN | 0.64 | 0.74 | 0.69 |
| 12-10 01:00 | +10 stop | ZEC | DOWN | 0.62 | 0.77 | 1.20 |

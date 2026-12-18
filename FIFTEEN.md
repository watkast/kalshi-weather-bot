# 15-Minute 1¢ Study

*Updated Fri Dec 18, 2:56 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5868 finished bets | 1% | $221.30 | +35% | +3.77¢ | $89.10 / $132.20 |

*Expect about **72 buys a day** (~$10.79/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5594 | $137.75 | +23% |
| Volatility model ≥ 2%, hold to the close | 11060 | $6.65 | +1% |
| Momentum model ≥ 2%, hold to the close | 9215 | -$16.90 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84101 | 84013 | 317 (0%) | 1.07% | -$5,709.65 (-56%) | Hold to the close: -$5,709.65 (-56%) |

*In play or awaiting result: 14. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 48854 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 48854 | 4.4% | 0.4% (201) | -657% | ❌ Worse |
| Mean-reversion model | 48854 | 7.9% | 0.4% (201) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48854 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11060 | 94 | +1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5868 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3386 | 38 | +69% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9215 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5594 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3646 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20088 | 132 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13989 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9224 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49066 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20078 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14869 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84013 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 317 | 0% | -$5,709.65 | -56% | — |
| Sell at 2¢ | 3552 | 4% | -$8,846.13 | -87% | 47 sec |
| Sell at 3¢ | 2383 | 3% | -$8,840.28 | -87% | 49 sec |
| Sell at 5¢ | 1598 | 2% | -$8,702.95 | -86% | 63 sec |
| Sell at 10¢ | 959 | 1% | -$8,387.36 | -83% | 65 sec |
| Sell at 25¢ | 521 | 1% | -$7,737.14 | -76% | 80 sec |
| Sell at 50¢ | 330 | 0% | -$6,982.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4731 | 19 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 27449 | 142 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20522 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31298 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5485 | 26 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5479 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5467 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5463 | 17 | 5% | 2% | -60% | -86% | -86% |
| ETH | 5461 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5452 | 26 | 5% | 2% | -38% | -86% | -85% |
| XRP | 5426 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5420 | 28 | 5% | 2% | -29% | -86% | -87% |
| NEAR | 5413 | 21 | 5% | 2% | -48% | -86% | -87% |
| GOLD | 2915 | 10 | 6% | 2% | -58% | -82% | -83% |
| WTI | 2913 | 11 | 4% | 1% | -53% | -78% | -79% |
| SILVER | 2857 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2595 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2549 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2522 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2455 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2443 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2433 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2362 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2052 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1934 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1548 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 707 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 706 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 682 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 635 | 4 | 3% | 1% | -41% | -65% | -64% |
| USDMXN | 364 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42551 | 173 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41462 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6683 | 26 | 2% | 1% | -26% | -80% | -80% |
| 0.05–0.1% | 7437 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11796 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15876 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7259 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20400 | 101 | 4% | 2% | -41% | -84% | -84% |
| Evening (6pm–12am) | 23143 | 64 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,222 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 2:55:18 PM | ETH | DOWN | 4.7 min | +1.279% | — | In play | — |
| 12/18 2:55:18 PM | HYPE | DOWN | 4.7 min | +0.673% | — | In play | — |
| 12/18 2:55:02 PM | ZEC | DOWN | 5.0 min | +1.432% | — | In play | — |
| 12/18 2:55:02 PM | DOGE | DOWN | 5.0 min | +1.269% | — | In play | — |
| 12/18 2:55:02 PM | XRP | DOWN | 5.0 min | +1.159% | — | In play | — |
| 12/18 2:55:02 PM | SOL | DOWN | 5.0 min | +1.078% | — | In play | — |
| 12/18 2:55:02 PM | BNB | DOWN | 5.0 min | +0.749% | — | In play | — |
| 12/18 2:54:11 PM | NEAR | DOWN | 5.8 min | +0.771% | — | In play | — |
| 12/18 2:44:51 PM | WTI | DOWN | 9 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:35 PM | EURUSD | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:19 PM | NATGAS | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:44:19 PM | USDMXN | UP | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:43:48 PM | PLATINUM | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:43:16 PM | NEAR | DOWN | 1.7 min | +0.262% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:43:00 PM | XRP | DOWN | 2.0 min | +0.274% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:43:00 PM | HYPE | DOWN | 2.0 min | +0.235% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:43:00 PM | BNB | DOWN | 2.0 min | +0.100% | 0¢ | ❌ Lost | $0.00 |
| 12/18 2:42:44 PM | DOGE | DOWN | 2.3 min | +0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:42:44 PM | 5YRRATE | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:42:44 PM | 30YRRATE | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:42:44 PM | BTC | DOWN | 2.3 min | +0.203% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:41:09 PM | ETH | DOWN | 3.8 min | +0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:41:09 PM | SOL | DOWN | 3.8 min | +0.256% | 2¢ | ❌ Lost | -$0.15 |
| 12/18 2:39:50 PM | PALLADIUM | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:39:02 PM | GOLD | DOWN | 6.0 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/18 2:38:31 PM | COPPER | DOWN | 6.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:38:15 PM | SILVER | DOWN | 6.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:37:59 PM | ZEC | DOWN | 7.0 min | +0.779% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 2:29:44 PM | COPPER | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/18 2:29:28 PM | PALLADIUM | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

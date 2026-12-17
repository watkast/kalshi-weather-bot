# 15-Minute 1¢ Study

*Updated Thu Dec 17, 1:06 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5778 finished bets | 1% | $174.90 | +28% | +3.03¢ | $94.05 / $80.85 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5508 | $76.45 | +13% |
| Volatility model ≥ 2%, hold to the close | 10884 | -$70.35 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5778 | -$84.35 | -14% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82270 | 82190 | 298 (0%) | 1.07% | -$5,755.45 (-58%) | Hold to the close: -$5,755.45 (-58%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 48014 | 4.5% | 0.4% (190) | -653% | ❌ Worse |
| Momentum model | 48014 | 4.4% | 0.4% (190) | -677% | ❌ Worse |
| Mean-reversion model | 48014 | 7.9% | 0.4% (190) | -799% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48014 | 190 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10884 | 87 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5778 | 57 | +28% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3333 | 35 | +58% | -64% | -62% | -59% |
| Momentum model ≥ 2% | 9062 | 66 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5508 | 47 | +13% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3587 | 31 | +26% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19740 | 124 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13749 | 102 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9065 | 73 | -8% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48226 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19579 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14385 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82190 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 298 | 0% | -$5,755.45 | -58% | — |
| Sell at 2¢ | 3461 | 4% | -$8,691.59 | -88% | 47 sec |
| Sell at 3¢ | 2320 | 3% | -$8,686.65 | -88% | 49 sec |
| Sell at 5¢ | 1556 | 2% | -$8,552.05 | -86% | 63 sec |
| Sell at 10¢ | 933 | 1% | -$8,243.22 | -83% | 65 sec |
| Sell at 25¢ | 503 | 1% | -$7,618.52 | -77% | 80 sec |
| Sell at 50¢ | 316 | 0% | -$6,926.45 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4575 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26830 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20181 | 70 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30591 | 75 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5392 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5387 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5376 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5369 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5363 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5360 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5331 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5324 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5324 | 26 | 5% | 2% | -33% | -86% | -87% |
| GOLD | 2847 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2844 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2797 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2534 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2480 | 7 | 3% | 1% | -74% | -91% | -91% |
| GBPUSD | 2459 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2399 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2377 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2367 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2303 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1991 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1868 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1488 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 685 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 680 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 659 | 3 | 3% | 2% | -58% | -94% | -95% |
| 2YRRATE | 617 | 4 | 3% | 1% | -39% | -64% | -63% |
| USDMXN | 315 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 254 | 1 | 3% | 1% | -63% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41601 | 162 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40589 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6600 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7339 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11617 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15541 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7114 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19815 | 91 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,249 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 12:59:57 PM | AUDUSD | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:57 PM | PALLADIUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:57 PM | COPPER | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:57 PM | DOGE | UP | 3 sec | -0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:42 PM | XRP | UP | 17 sec | -0.038% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:42 PM | GOLD | DOWN | 17 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:42 PM | BRENT | DOWN | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:42 PM | ZEC | DOWN | 17 sec | +0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:42 PM | 30YRRATE | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:42 PM | SOL | UP | 17 sec | -0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:22 PM | GBPUSD | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:22 PM | BNB | DOWN | 38 sec | +0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:06 PM | USDCAD | UP | 54 sec | — | 3¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:06 PM | ETH | UP | 54 sec | -0.068% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:35 PM | NEAR | DOWN | 84 sec | +0.276% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:35 PM | INX | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:35 PM | ZEC | UP | 84 sec | -0.276% | 100¢ | ✅ Won | $13.85 |
| 12/17 12:57:59 PM | EURUSD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:56:52 PM | BTC | UP | 3.1 min | -0.254% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:56:21 PM | HYPE | UP | 3.6 min | -0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:55:39 PM | USDJPY | DOWN | 4.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:54 PM | XRP | UP | 5 sec | -0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:54 PM | 10YRRATE | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:38 PM | HYPE | DOWN | 22 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:38 PM | 5YRRATE | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:38 PM | 30YRRATE | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:38 PM | 2YRRATE | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:19 PM | BTC | DOWN | 40 sec | +0.089% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:19 PM | COPPER | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:43:47 PM | USDMXN | UP | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

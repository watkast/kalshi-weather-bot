# 15-Minute 1¢ Study

*Updated Tue Dec 29, 6:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6742 finished bets | 1% | $152.85 | +21% | +2.27¢ | $113.65 / $39.20 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6369 | $70.15 | +10% |
| Momentum model ≥ 2%, hold to the close | 10466 | -$103.25 | -9% |
| Volatility model ≥ 2%, hold to the close | 12693 | -$104.05 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95251 | 95162 | 358 (0%) | 1.07% | -$6,443.50 (-56%) | Hold to the close: -$6,443.50 (-56%) |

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
| Volatility model | 55749 | 4.5% | 0.4% (226) | -641% | ❌ Worse |
| Momentum model | 55749 | 4.4% | 0.4% (226) | -665% | ❌ Worse |
| Mean-reversion model | 55749 | 7.9% | 0.4% (226) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55749 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12693 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6742 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3902 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10466 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6369 | 53 | +10% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4139 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23031 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16078 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10609 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56008 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22379 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16775 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95162 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 358 | 0% | -$6,443.50 | -56% | — |
| Sell at 2¢ | 4127 | 4% | -$9,934.48 | -87% | 47 sec |
| Sell at 3¢ | 2772 | 3% | -$9,912.42 | -87% | 49 sec |
| Sell at 5¢ | 1835 | 2% | -$9,772.75 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,404.15 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,675.84 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,824.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5569 | 23 | 11% | 4% | -61% | -81% | -82% |
| 2–5 min | 31283 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23000 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35295 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6253 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6250 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6244 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6232 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6231 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6227 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6199 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6189 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6183 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3264 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3197 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3135 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2860 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2807 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2783 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2718 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2712 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2702 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2613 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2330 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2190 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1880 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 815 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 787 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 776 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 697 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 549 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48107 | 196 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 47055 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7497 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8472 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13608 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18300 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8069 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,620 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 5:59:54 AM | BRENT | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:54 AM | NEAR | UP | 5 sec | +0.067% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:38 AM | DOGE | DOWN | 21 sec | -0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:59:38 AM | HYPE | DOWN | 21 sec | +0.014% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:38 AM | USDJPY | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:59:22 AM | XRP | UP | 37 sec | -0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:59:06 AM | COPPER | UP | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:50 AM | 5YRRATE | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:50 AM | EURUSD | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:33 AM | 10YRRATE | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:33 AM | 30YRRATE | UP | 86 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:58:17 AM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:28 AM | BTC | DOWN | 2.5 min | +0.139% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:57:28 AM | SOL | DOWN | 2.5 min | +0.176% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:56:40 AM | BNB | DOWN | 3.3 min | +0.133% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:56:40 AM | ETH | DOWN | 3.3 min | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:54:33 AM | ZEC | DOWN | 5.4 min | +0.657% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:44:57 AM | DOGE | DOWN | 2 sec | -0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:44:57 AM | HYPE | UP | 2 sec | -0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:44:57 AM | USDCAD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:44:41 AM | NATGAS | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:44:41 AM | ZEC | DOWN | 18 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:44:25 AM | SOL | UP | 35 sec | -0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/29 5:43:49 AM | GOLD | UP | 70 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:49 AM | XRP | UP | 70 sec | -0.119% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:17 AM | BNB | UP | 1.7 min | -0.126% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:43:17 AM | GBPUSD | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:42:59 AM | 2YRRATE | UP | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:42:43 AM | 10YRRATE | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 5:42:43 AM | 30YRRATE | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

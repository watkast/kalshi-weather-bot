# 15-Minute 1¢ Study

*Updated Tue Dec 29, 12:01 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6732 finished bets | 1% | $153.45 | +21% | +2.28¢ | $114.10 / $39.35 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6358 | $70.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10441 | -$100.55 | -9% |
| Volatility model ≥ 2%, hold to the close | 12665 | -$101.05 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94932 | 94843 | 357 (0%) | 1.07% | -$6,418.05 (-56%) | Hold to the close: -$6,418.05 (-56%) |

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
| Volatility model | 55618 | 4.5% | 0.4% (226) | -640% | ❌ Worse |
| Momentum model | 55618 | 4.4% | 0.4% (226) | -664% | ❌ Worse |
| Mean-reversion model | 55618 | 7.9% | 0.4% (226) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55618 | 226 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12665 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6732 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3895 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10441 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6358 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4131 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22980 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16042 | 119 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10586 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55877 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22289 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16677 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94843 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 357 | 0% | -$6,418.05 | -56% | — |
| Sell at 2¢ | 4102 | 4% | -$9,901.53 | -87% | 47 sec |
| Sell at 3¢ | 2755 | 3% | -$9,879.60 | -87% | 49 sec |
| Sell at 5¢ | 1821 | 2% | -$9,742.40 | -85% | 63 sec |
| Sell at 10¢ | 1076 | 1% | -$9,376.49 | -82% | 66 sec |
| Sell at 25¢ | 583 | 1% | -$8,646.32 | -76% | 80 sec |
| Sell at 50¢ | 371 | 0% | -$7,791.80 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5523 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 31164 | 157 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22935 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35206 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6238 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6236 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6230 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6217 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6217 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6212 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6184 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6174 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6169 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3253 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3186 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3122 | 13 | 6% | 3% | -50% | -83% | -80% |
| PLATINUM | 2848 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2794 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2770 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2708 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2701 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2691 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2603 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2320 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2178 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1868 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 541 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47920 | 195 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46923 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7481 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8451 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13566 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18253 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8064 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,640 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 11:59:44 PM | AUDUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | GBPUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | SILVER | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:44 PM | XRP | UP | 16 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | BNB | UP | 32 sec | -0.030% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | SOL | UP | 32 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:28 PM | ZEC | UP | 32 sec | -0.071% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:59:12 PM | BTC | UP | 48 sec | -0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:59:12 PM | PLATINUM | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:58:57 PM | DOGE | UP | 62 sec | -0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:58:23 PM | GOLD | UP | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:58:23 PM | NATGAS | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:58:07 PM | PALLADIUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:56:24 PM | ETH | UP | 3.6 min | -0.207% | 3¢ | ❌ Lost | -$0.15 |
| 12/28 11:55:37 PM | NEAR | DOWN | 4.4 min | +0.621% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:44:43 PM | DOGE | DOWN | 17 sec | -0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:44:27 PM | ETH | UP | 33 sec | -0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:44:27 PM | NEAR | UP | 33 sec | -0.252% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:44:27 PM | PALLADIUM | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:44:27 PM | ZEC | UP | 33 sec | -0.153% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:43:56 PM | COPPER | DOWN | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:56 PM | PLATINUM | DOWN | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:56 PM | USDCAD | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:56 PM | WTI | DOWN | 63 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:40 PM | BNB | DOWN | 80 sec | +0.009% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:40 PM | BTC | DOWN | 80 sec | +0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:43:24 PM | XRP | DOWN | 1.6 min | +0.117% | 0¢ | ❌ Lost | $0.00 |
| 12/28 11:42:52 PM | NATGAS | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 11:42:52 PM | SILVER | DOWN | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 11:42:29 PM | HYPE | DOWN | 2.5 min | +0.166% | 1¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

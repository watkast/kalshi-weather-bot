# 15-Minute 1¢ Study

*Updated Sat Dec 26, 1:18 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6518 finished bets | 1% | $163.15 | +23% | +2.50¢ | $97.65 / $65.50 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6172 | $90.25 | +14% |
| Volatility model ≥ 2%, hold to the close | 12281 | -$69.45 | -5% |
| Momentum model ≥ 2%, hold to the close | 10138 | -$108.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92294 | 92205 | 346 (0%) | 1.07% | -$6,260.20 (-56%) | Hold to the close: -$6,260.20 (-56%) |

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
| Volatility model | 53955 | 4.5% | 0.4% (220) | -640% | ❌ Worse |
| Momentum model | 53955 | 4.4% | 0.4% (220) | -665% | ❌ Worse |
| Mean-reversion model | 53955 | 7.9% | 0.4% (220) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53955 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12281 | 99 | -5% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6518 | 62 | +23% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3776 | 39 | +54% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10138 | 74 | -9% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6172 | 53 | +14% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4012 | 35 | +27% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22287 | 144 | -29% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 15547 | 118 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10259 | 85 | -5% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54213 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92205 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,260.20 | -56% | — |
| Sell at 2¢ | 3940 | 4% | -$9,631.80 | -87% | 47 sec |
| Sell at 3¢ | 2629 | 3% | -$9,630.89 | -87% | 49 sec |
| Sell at 5¢ | 1744 | 2% | -$9,494.60 | -86% | 63 sec |
| Sell at 10¢ | 1036 | 1% | -$9,145.04 | -82% | 66 sec |
| Sell at 25¢ | 565 | 1% | -$8,436.05 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,610.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5316 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30172 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22395 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34307 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6056 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6054 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6043 | 27 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6033 | 24 | 5% | 2% | -48% | -87% | -87% |
| BNB | 6031 | 27 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 6028 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 5994 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5992 | 32 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 5982 | 23 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3183 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46587 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45618 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7249 | 27 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 8160 | 33 | 3% | 1% | -32% | -90% | -89% |
| 0.1–0.2% | 13118 | 45 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17684 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7941 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23108 | 65 | 4% | 2% | -68% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22308 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,530 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 1:13:47 PM | NEAR | UP | 72 sec | -0.211% | 0¢ | ❌ Lost | $0.00 |
| 12/26 1:12:58 PM | DOGE | UP | 2.0 min | -0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:12:26 PM | XRP | UP | 2.6 min | -0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:12:06 PM | BTC | UP | 2.9 min | -0.157% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:11:34 PM | SOL | UP | 3.4 min | -0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:09:56 PM | BNB | UP | 5.1 min | -0.199% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:09:24 PM | ZEC | UP | 5.6 min | -0.379% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:09:07 PM | ETH | UP | 5.9 min | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 1:09:07 PM | HYPE | UP | 5.9 min | -0.304% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:58:42 PM | DOGE | DOWN | 78 sec | +0.039% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:58:27 PM | HYPE | DOWN | 1.6 min | +0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:58:11 PM | SOL | DOWN | 1.8 min | +0.097% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:57:29 PM | BTC | DOWN | 2.5 min | +0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:56:32 PM | BNB | DOWN | 3.5 min | +0.069% | 2¢ | ❌ Lost | -$0.15 |
| 12/26 12:55:27 PM | XRP | DOWN | 4.5 min | +0.174% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:55:12 PM | ETH | DOWN | 4.8 min | +0.183% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:55:12 PM | NEAR | DOWN | 4.8 min | +0.364% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:54:55 PM | ZEC | DOWN | 5.1 min | +0.348% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:44:55 PM | SOL | DOWN | 4 sec | +0.009% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:55 PM | ZEC | DOWN | 4 sec | +0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:39 PM | BNB | UP | 20 sec | -0.045% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:20 PM | BTC | UP | 39 sec | -0.046% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:20 PM | DOGE | UP | 39 sec | -0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:20 PM | ETH | UP | 39 sec | -0.070% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:04 PM | NEAR | UP | 55 sec | -0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:43:32 PM | HYPE | DOWN | 88 sec | +0.112% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:43:32 PM | XRP | UP | 88 sec | -0.087% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:29:38 PM | ZEC | DOWN | 21 sec | -0.018% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:29:01 PM | SOL | DOWN | 59 sec | +0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:29:01 PM | XRP | DOWN | 59 sec | +0.025% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

# 15-Minute 1¢ Study

*Updated Wed Dec 23, 5:20 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6295 finished bets | 1% | $173.90 | +26% | +2.76¢ | $81.65 / $92.25 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5978 | $96.50 | +15% |
| Volatility model ≥ 2%, hold to the close | 11843 | -$44.50 | -3% |
| Momentum model ≥ 2%, hold to the close | 9825 | -$86.50 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89707 | 89618 | 339 (0%) | 1.07% | -$6,067.95 (-56%) | Hold to the close: -$6,067.95 (-56%) |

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
| Volatility model | 52038 | 4.5% | 0.4% (216) | -633% | ❌ Worse |
| Momentum model | 52038 | 4.4% | 0.4% (216) | -658% | ❌ Worse |
| Mean-reversion model | 52038 | 7.9% | 0.4% (216) | -774% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52038 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11843 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6295 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3639 | 38 | +56% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9825 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5978 | 52 | +15% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3883 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21490 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14974 | 116 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9887 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52295 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21326 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15997 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89618 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 339 | 0% | -$6,067.95 | -56% | — |
| Sell at 2¢ | 3819 | 4% | -$9,415.01 | -87% | 47 sec |
| Sell at 3¢ | 2554 | 3% | -$9,411.89 | -87% | 49 sec |
| Sell at 5¢ | 1698 | 2% | -$9,276.25 | -86% | 63 sec |
| Sell at 10¢ | 1014 | 1% | -$8,925.61 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,234.14 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,429.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5123 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29329 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21796 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33355 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5845 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5836 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5828 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5823 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5819 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5815 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5781 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5778 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5770 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3086 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3077 | 11 | 4% | 1% | -55% | -78% | -79% |
| SILVER | 3017 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2750 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2697 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2662 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2604 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2594 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2571 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2509 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2210 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2078 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1712 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 460 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45318 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44300 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7001 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7860 | 33 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 12619 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16987 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7768 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21740 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,348 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 5:14:59 PM | AUDUSD | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:14:59 PM | BRENT | UP | 0 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:14:40 PM | BNB | UP | 19 sec | -0.059% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:14:24 PM | ETH | DOWN | 35 sec | +0.048% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:13:51 PM | USDJPY | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:51 PM | HYPE | UP | 68 sec | -0.154% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:51 PM | BTC | UP | 68 sec | -0.129% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:51 PM | XRP | UP | 68 sec | -0.129% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:51 PM | DOGE | UP | 68 sec | -0.163% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:51 PM | SOL | UP | 68 sec | -0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:13:16 PM | NATGAS | DOWN | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:12:26 PM | ZEC | UP | 2.6 min | -0.580% | 1¢ | ❌ Lost | $0.00 |
| 12/23 5:11:17 PM | NEAR | UP | 3.7 min | -0.456% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:09:31 PM | EURUSD | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:59:55 PM | USDCAD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:59:55 PM | BNB | DOWN | 4 sec | -0.024% | 0¢ | ❌ Lost | $0.00 |
| 12/23 4:59:55 PM | BTC | DOWN | 4 sec | +0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/23 4:59:55 PM | ZEC | UP | 4 sec | -0.128% | 0¢ | ❌ Lost | $0.00 |
| 12/23 4:59:55 PM | PALLADIUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:59:14 PM | GBPUSD | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:59:14 PM | XRP | UP | 46 sec | -0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/23 4:59:14 PM | AUDUSD | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:58:58 PM | SOL | DOWN | 62 sec | +0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 4:58:58 PM | NATGAS | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:58:43 PM | DOGE | DOWN | 76 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/23 4:58:43 PM | USDMXN | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:58:07 PM | PLATINUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 4:57:35 PM | SILVER | UP | 2.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 4:57:18 PM | HYPE | DOWN | 2.7 min | +0.220% | 7¢ | ❌ Lost | -$0.15 |
| 12/23 4:57:18 PM | COPPER | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

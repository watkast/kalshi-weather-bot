# 15-Minute 1¢ Study

*Updated Wed Dec 23, 6:52 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6301 finished bets | 1% | $173.45 | +25% | +2.75¢ | $81.65 / $91.80 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5984 | $95.90 | +15% |
| Volatility model ≥ 2%, hold to the close | 11852 | -$45.40 | -3% |
| Momentum model ≥ 2%, hold to the close | 9833 | -$87.25 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89823 | 89733 | 339 (0%) | 1.07% | -$6,082.50 (-56%) | Hold to the close: -$6,082.50 (-56%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 52091 | 4.5% | 0.4% (216) | -634% | ❌ Worse |
| Momentum model | 52091 | 4.4% | 0.4% (216) | -659% | ❌ Worse |
| Mean-reversion model | 52091 | 7.9% | 0.4% (216) | -775% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52091 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11852 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6301 | 61 | +25% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3644 | 38 | +56% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9833 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5984 | 52 | +15% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3886 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21517 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14991 | 116 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9897 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52348 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21366 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16019 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89733 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 339 | 0% | -$6,082.50 | -56% | — |
| Sell at 2¢ | 3824 | 4% | -$9,428.26 | -87% | 47 sec |
| Sell at 3¢ | 2557 | 3% | -$9,425.27 | -87% | 49 sec |
| Sell at 5¢ | 1699 | 2% | -$9,290.15 | -86% | 63 sec |
| Sell at 10¢ | 1014 | 1% | -$8,940.16 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,248.69 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,444.00 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5133 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29379 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21817 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33389 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5851 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5842 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5834 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5829 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5825 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5821 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5787 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5784 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5775 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3089 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3083 | 11 | 4% | 1% | -55% | -79% | -80% |
| SILVER | 3022 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2756 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2699 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2666 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2607 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2600 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2577 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2515 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2214 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2082 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1717 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 462 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45378 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44355 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7004 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7866 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12639 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17010 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7769 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24425 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,349 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 6:51:18 PM | EURUSD | DOWN | 8.7 min | — | — | In play | — |
| 12/23 6:44:53 PM | USDJPY | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:44:27 PM | XRP | DOWN | 33 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:44:10 PM | ZEC | DOWN | 50 sec | +0.197% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:44:10 PM | SOL | DOWN | 50 sec | +0.062% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:43:48 PM | BTC | DOWN | 71 sec | +0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:43:48 PM | BNB | DOWN | 71 sec | +0.004% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:43:16 PM | DOGE | DOWN | 1.7 min | +0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:43:16 PM | NEAR | DOWN | 1.7 min | +0.109% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 6:42:59 PM | HYPE | DOWN | 2.0 min | +0.266% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 6:42:59 PM | ETH | DOWN | 2.0 min | +0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:42:26 PM | EURUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:42:10 PM | COPPER | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:41:54 PM | PALLADIUM | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:41:54 PM | BRENT | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:41:19 PM | USDCAD | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:40:47 PM | NATGAS | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:40:31 PM | AUDUSD | DOWN | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:39:24 PM | GBPUSD | DOWN | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:39:24 PM | PLATINUM | DOWN | 5.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:38:33 PM | GOLD | DOWN | 6.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 6:37:53 PM | WTI | DOWN | 7.1 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/23 6:37:21 PM | SILVER | DOWN | 7.6 min | — | 8¢ | ❌ Lost | -$0.15 |
| 12/23 6:29:47 PM | NEAR | UP | 12 sec | +0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:29:31 PM | ZEC | UP | 28 sec | -0.246% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:29:31 PM | XRP | UP | 28 sec | -0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:29:31 PM | NATGAS | UP | 28 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 6:29:31 PM | HYPE | UP | 28 sec | -0.156% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:29:31 PM | SOL | UP | 28 sec | -0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/23 6:29:15 PM | DOGE | UP | 44 sec | -0.137% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

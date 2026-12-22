# 15-Minute 1¢ Study

*Updated Tue Dec 22, 11:53 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6208 finished bets | 1% | $183.95 | +27% | +2.96¢ | $86.00 / $97.95 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5897 | $104.90 | +17% |
| Volatility model ≥ 2%, hold to the close | 11654 | -$35.10 | -3% |
| Momentum model ≥ 2%, hold to the close | 9680 | -$69.40 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87920 | 87831 | 329 (0%) | 1.07% | -$5,986.55 (-57%) | Hold to the close: -$5,986.55 (-57%) |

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
| Volatility model | 51186 | 4.5% | 0.4% (211) | -640% | ❌ Worse |
| Momentum model | 51186 | 4.4% | 0.4% (211) | -665% | ❌ Worse |
| Mean-reversion model | 51186 | 7.9% | 0.4% (211) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51186 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11654 | 96 | -3% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6208 | 61 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3593 | 38 | +58% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9680 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5897 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3835 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21119 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14713 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9717 | 82 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51443 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20829 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15559 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87831 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,986.55 | -57% | — |
| Sell at 2¢ | 3721 | 4% | -$9,247.09 | -87% | 47 sec |
| Sell at 3¢ | 2490 | 3% | -$9,243.45 | -87% | 49 sec |
| Sell at 5¢ | 1661 | 2% | -$9,106.90 | -86% | 63 sec |
| Sell at 10¢ | 994 | 1% | -$8,772.41 | -83% | 66 sec |
| Sell at 25¢ | 542 | 1% | -$8,098.53 | -76% | 80 sec |
| Sell at 50¢ | 344 | 0% | -$7,304.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4996 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28730 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21391 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32700 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5750 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5741 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5730 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5727 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5726 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5722 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5689 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5682 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5676 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3022 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3017 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2945 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2686 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2638 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2607 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2543 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2535 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2513 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2451 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2147 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2025 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1652 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 755 | 1 | 2% | 1% | -88% | -96% | -94% |
| 10YRRATE | 744 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 721 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 664 | 4 | 3% | 2% | -44% | -66% | -66% |
| USDMXN | 421 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 302 | 1 | 3% | 1% | -69% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44448 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43383 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6925 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7783 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12439 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16700 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7536 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20657 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,347 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 11:44:47 AM | GOLD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:47 AM | ZEC | DOWN | 13 sec | +0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:44:47 AM | HYPE | UP | 13 sec | -0.032% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:31 AM | NEAR | DOWN | 29 sec | +0.034% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:31 AM | PALLADIUM | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:31 AM | USDJPY | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:31 AM | DOGE | UP | 29 sec | -0.069% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:14 AM | 30YRRATE | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:14 AM | AUDUSD | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:44:14 AM | 10YRRATE | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:56 AM | BNB | DOWN | 64 sec | +0.043% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:24 AM | 5YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:24 AM | SOL | DOWN | 1.6 min | +0.188% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:24 AM | COPPER | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:24 AM | PLATINUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:24 AM | XRP | DOWN | 1.6 min | +0.122% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:08 AM | BTC | DOWN | 1.9 min | +0.203% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:08 AM | 2YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:08 AM | SILVER | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:43:08 AM | BRENT | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:42:08 AM | WTI | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:36 AM | ETH | DOWN | 3.4 min | +0.284% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:41:01 AM | INX | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:29:42 AM | GOLD | DOWN | 18 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:29:42 AM | PALLADIUM | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:29:26 AM | BRENT | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:29:26 AM | PLATINUM | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 11:29:10 AM | SILVER | DOWN | 50 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 11:28:55 AM | ZEC | DOWN | 64 sec | +0.264% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 11:28:34 AM | EURUSD | DOWN | 86 sec | — | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

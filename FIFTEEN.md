# 15-Minute 1¢ Study

*Updated Wed Dec 23, 5:52 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6259 finished bets | 1% | $178.25 | +26% | +2.85¢ | $83.15 / $95.10 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5944 | $100.40 | +16% |
| Volatility model ≥ 2%, hold to the close | 11761 | -$48.15 | -3% |
| Momentum model ≥ 2%, hold to the close | 9770 | -$79.90 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89002 | 88913 | 337 (0%) | 1.07% | -$6,010.30 (-56%) | Hold to the close: -$6,010.30 (-56%) |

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
| Volatility model | 51709 | 4.5% | 0.4% (215) | -633% | ❌ Worse |
| Momentum model | 51709 | 4.4% | 0.4% (215) | -658% | ❌ Worse |
| Mean-reversion model | 51709 | 7.9% | 0.4% (215) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51709 | 215 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11761 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6259 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3620 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9770 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5944 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3862 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21357 | 141 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14878 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9822 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51966 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21134 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15813 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88913 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 337 | 0% | -$6,010.30 | -56% | — |
| Sell at 2¢ | 3790 | 4% | -$9,350.90 | -87% | 47 sec |
| Sell at 3¢ | 2536 | 3% | -$9,347.26 | -87% | 49 sec |
| Sell at 5¢ | 1689 | 2% | -$9,210.45 | -86% | 63 sec |
| Sell at 10¢ | 1011 | 1% | -$8,857.89 | -83% | 66 sec |
| Sell at 25¢ | 550 | 1% | -$8,165.80 | -76% | 80 sec |
| Sell at 50¢ | 349 | 0% | -$7,364.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5059 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29138 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21628 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33074 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5809 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5798 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5790 | 26 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5786 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5783 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5781 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5744 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5741 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5734 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3060 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3056 | 11 | 4% | 2% | -55% | -78% | -79% |
| SILVER | 2990 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2727 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2677 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2642 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2580 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2571 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2548 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2485 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2185 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2060 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1688 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 767 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 754 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 731 | 3 | 3% | 2% | -62% | -95% | -96% |
| 2YRRATE | 671 | 4 | 3% | 1% | -44% | -66% | -66% |
| USDMXN | 444 | 1 | 1% | 0% | -79% | -78% | -78% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44976 | 183 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43937 | 154 | 4% | 2% | -59% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6961 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7820 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12536 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16885 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7704 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22489 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21391 | 105 | 5% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,351 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 5:44:46 AM | BTC | UP | 13 sec | -0.036% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:44:46 AM | COPPER | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:44:46 AM | PLATINUM | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:44:46 AM | GBPUSD | DOWN | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:44:46 AM | SOL | UP | 13 sec | -0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:44:30 AM | NATGAS | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:44:14 AM | ZEC | DOWN | 46 sec | +0.278% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:43:58 AM | NEAR | DOWN | 62 sec | +0.262% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:43:58 AM | HYPE | UP | 62 sec | -0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:42:12 AM | ETH | UP | 2.8 min | -0.190% | 4¢ | ❌ Lost | -$0.15 |
| 12/23 5:41:56 AM | BNB | UP | 3.0 min | -0.245% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 5:41:40 AM | EURUSD | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:40:34 AM | XRP | UP | 4.4 min | -0.364% | 7¢ | ❌ Lost | -$0.15 |
| 12/23 5:39:26 AM | SILVER | UP | 5.6 min | — | 24¢ | ❌ Lost | -$0.15 |
| 12/23 5:29:45 AM | GBPUSD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:29:08 AM | DOGE | DOWN | 52 sec | +0.065% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:29:08 AM | USDJPY | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:29:08 AM | BTC | DOWN | 52 sec | +0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:29:08 AM | NEAR | DOWN | 52 sec | +0.221% | 0¢ | ❌ Lost | $0.00 |
| 12/23 5:29:08 AM | HYPE | DOWN | 52 sec | +0.106% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:28:19 AM | BNB | DOWN | 1.7 min | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:28:03 AM | EURUSD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:27:13 AM | XRP | DOWN | 2.8 min | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:26:57 AM | ETH | DOWN | 3.0 min | +0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:26:57 AM | SOL | DOWN | 3.0 min | +0.314% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:26:41 AM | WTI | DOWN | 3.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:25:49 AM | ZEC | DOWN | 4.2 min | +0.764% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:24:26 AM | BRENT | DOWN | 5.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/23 5:23:54 AM | USDMXN | DOWN | 6.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 5:14:55 AM | PALLADIUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

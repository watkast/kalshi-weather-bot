# 15-Minute 1¢ Study

*Updated Tue Dec 22, 9:26 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6198 finished bets | 1% | $184.85 | +28% | +2.98¢ | $86.30 / $98.55 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5888 | $105.50 | +17% |
| Volatility model ≥ 2%, hold to the close | 11638 | -$33.45 | -2% |
| Momentum model ≥ 2%, hold to the close | 9667 | -$68.20 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 87692 | 87599 | 329 (0%) | 1.07% | -$5,957.30 (-56%) | Hold to the close: -$5,957.30 (-56%) |

*In play or awaiting result: 10. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 51102 | 4.5% | 0.4% (211) | -639% | ❌ Worse |
| Momentum model | 51102 | 4.4% | 0.4% (211) | -664% | ❌ Worse |
| Mean-reversion model | 51102 | 7.9% | 0.4% (211) | -780% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51102 | 211 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11638 | 96 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6198 | 61 | +28% | -73% | -71% | -68% |
| Volatility model ≥ 10% | 3586 | 38 | +58% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9667 | 73 | -6% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5888 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3828 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21087 | 137 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14691 | 112 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9701 | 82 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51359 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20760 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15480 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 87599 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 329 | 0% | -$5,957.30 | -56% | — |
| Sell at 2¢ | 3709 | 4% | -$9,220.96 | -87% | 47 sec |
| Sell at 3¢ | 2483 | 3% | -$9,216.93 | -87% | 49 sec |
| Sell at 5¢ | 1660 | 2% | -$9,078.30 | -86% | 63 sec |
| Sell at 10¢ | 994 | 1% | -$8,743.16 | -83% | 66 sec |
| Sell at 25¢ | 542 | 1% | -$8,069.28 | -76% | 80 sec |
| Sell at 50¢ | 344 | 0% | -$7,275.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4984 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28646 | 147 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21337 | 77 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32618 | 85 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5740 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5733 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5720 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5718 | 23 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5716 | 18 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5712 | 27 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5681 | 20 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5672 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5667 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3013 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3007 | 10 | 6% | 2% | -59% | -82% | -84% |
| SILVER | 2935 | 11 | 5% | 2% | -55% | -84% | -85% |
| PLATINUM | 2677 | 5 | 3% | 1% | -83% | -95% | -94% |
| EURUSD | 2632 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2599 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2535 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2527 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2509 | 11 | 3% | 1% | -59% | -80% | -80% |
| PALLADIUM | 2442 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2138 | 10 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2017 | 5 | 3% | 1% | -77% | -91% | -90% |
| BRENT | 1642 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 747 | 1 | 2% | 1% | -88% | -96% | -94% |
| 10YRRATE | 736 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 715 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 658 | 4 | 3% | 2% | -43% | -66% | -65% |
| USDMXN | 417 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 294 | 1 | 3% | 1% | -68% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44339 | 180 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43260 | 149 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6914 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7779 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12417 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16664 | 79 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7525 | 31 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20425 | 96 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21001 | 101 | 4% | 2% | -43% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,356 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 9:25:46 AM | PALLADIUM | UP | 4.2 min | — | — | In play | — |
| 12/22 9:25:15 AM | INX | UP | 4.7 min | — | — | In play | — |
| 12/22 9:24:22 AM | SILVER | UP | 5.6 min | — | — | In play | — |
| 12/22 9:24:22 AM | PLATINUM | UP | 5.6 min | — | — | In play | — |
| 12/22 9:14:49 AM | COPPER | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:14:30 AM | AUDUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:14:30 AM | NATGAS | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:14:30 AM | GOLD | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 9:14:14 AM | GBPUSD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:14:14 AM | INX | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:12:50 AM | 2YRRATE | DOWN | 2.2 min | — | 17¢ | ❌ Lost | -$0.15 |
| 12/22 9:12:35 AM | EURUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:12:35 AM | SILVER | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:12:15 AM | BRENT | DOWN | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:11:59 AM | BNB | UP | 3.0 min | -0.255% | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:11:59 AM | BTC | UP | 3.0 min | -0.412% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:11:03 AM | XRP | UP | 4.0 min | -0.336% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:10:47 AM | PLATINUM | UP | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:10:16 AM | SOL | UP | 4.7 min | -0.526% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:10:16 AM | ZEC | UP | 4.7 min | -0.830% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:10:16 AM | ETH | UP | 4.7 min | -0.455% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:10:16 AM | NEAR | UP | 4.7 min | -1.601% | 0¢ | ❌ Lost | $0.00 |
| 12/22 9:10:16 AM | HYPE | UP | 4.7 min | -0.674% | 0¢ | ❌ Lost | $0.00 |
| 12/22 9:09:09 AM | PALLADIUM | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 9:08:50 AM | WTI | DOWN | 6.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 9:08:34 AM | DOGE | UP | 6.4 min | -0.657% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 8:59:59 AM | PLATINUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 8:59:43 AM | XRP | UP | 17 sec | -0.081% | 0¢ | ❌ Lost | $0.00 |
| 12/22 8:59:28 AM | SOL | DOWN | 31 sec | +0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/22 8:59:28 AM | DOGE | DOWN | 31 sec | +0.071% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

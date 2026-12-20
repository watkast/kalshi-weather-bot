# 15-Minute 1¢ Study

*Updated Sun Dec 20, 9:40 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6057 finished bets | 1% | $198.80 | +30% | +3.28¢ | $79.65 / $119.15 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5765 | $117.35 | +19% |
| Volatility model ≥ 2%, hold to the close | 11379 | -$32.05 | -2% |
| Momentum model ≥ 2%, hold to the close | 9468 | -$47.20 | -4% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85257 | 85176 | 320 (0%) | 1.07% | -$5,790.65 (-56%) | Hold to the close: -$5,790.65 (-56%) |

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
| Volatility model | 49941 | 4.5% | 0.4% (204) | -644% | ❌ Worse |
| Momentum model | 49941 | 4.4% | 0.4% (204) | -667% | ❌ Worse |
| Mean-reversion model | 49941 | 7.9% | 0.4% (204) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49941 | 204 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11379 | 94 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6057 | 61 | +30% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3511 | 38 | +61% | -64% | -64% | -60% |
| Momentum model ≥ 2% | 9468 | 73 | -4% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5765 | 52 | +19% | -74% | -74% | -71% |
| Momentum model ≥ 10% | 3758 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20589 | 133 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14351 | 109 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9479 | 79 | -5% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50197 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85176 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 320 | 0% | -$5,790.65 | -56% | — |
| Sell at 2¢ | 3600 | 4% | -$8,956.65 | -87% | 47 sec |
| Sell at 3¢ | 2413 | 3% | -$8,951.58 | -87% | 49 sec |
| Sell at 5¢ | 1617 | 2% | -$8,813.60 | -86% | 63 sec |
| Sell at 10¢ | 968 | 1% | -$8,498.57 | -83% | 65 sec |
| Sell at 25¢ | 527 | 1% | -$7,840.28 | -76% | 80 sec |
| Sell at 50¢ | 334 | 0% | -$7,078.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4815 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27835 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20791 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31721 | 83 | 1% | 0% | -62% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5608 | 20 | 5% | 2% | -53% | -88% | -87% |
| ZEC | 5607 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5590 | 25 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5590 | 22 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5588 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5580 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5553 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5545 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5536 | 21 | 5% | 2% | -49% | -86% | -87% |
| WTI | 2922 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2916 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2858 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2596 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2550 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2522 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2456 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2444 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2435 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2362 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2053 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1935 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1556 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 365 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43085 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42091 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6797 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7608 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12118 | 42 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16226 | 75 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7389 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19835 | 90 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20551 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,387 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 9:29:29 AM | BNB | DOWN | 30 sec | +0.013% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:28:41 AM | XRP | DOWN | 79 sec | +0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:28:22 AM | ETH | DOWN | 1.6 min | +0.227% | 1¢ | ❌ Lost | $0.00 |
| 12/20 9:27:50 AM | NEAR | DOWN | 2.1 min | +0.324% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:25:52 AM | ZEC | UP | 4.1 min | -0.639% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:25:36 AM | HYPE | DOWN | 4.4 min | +0.529% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:14:27 AM | BNB | DOWN | 32 sec | +0.051% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:14:11 AM | XRP | DOWN | 48 sec | +0.090% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:14:11 AM | NEAR | UP | 48 sec | -0.224% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 9:14:11 AM | HYPE | UP | 48 sec | -0.171% | 0¢ | ❌ Lost | $0.00 |
| 12/20 9:13:39 AM | ETH | DOWN | 81 sec | +0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:12:12 AM | BTC | DOWN | 2.8 min | +0.295% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:11:25 AM | ZEC | DOWN | 3.6 min | +0.563% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 9:11:05 AM | DOGE | DOWN | 3.9 min | +0.455% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:59:48 AM | DOGE | DOWN | 12 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:59:13 AM | ZEC | UP | 46 sec | -0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:59:13 AM | BTC | DOWN | 46 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:59:13 AM | XRP | DOWN | 46 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:59:13 AM | HYPE | DOWN | 46 sec | +0.107% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:58:57 AM | NEAR | DOWN | 62 sec | +0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:58:41 AM | SOL | DOWN | 79 sec | +0.290% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:58:41 AM | ETH | DOWN | 79 sec | +0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:58:41 AM | BNB | DOWN | 79 sec | +0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:44:44 AM | ETH | DOWN | 16 sec | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 8:44:25 AM | BNB | UP | 34 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:43:18 AM | SOL | UP | 1.7 min | -0.332% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:43:18 AM | HYPE | UP | 1.7 min | -0.219% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 8:43:18 AM | DOGE | UP | 1.7 min | -0.345% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:43:18 AM | ZEC | UP | 1.7 min | -0.551% | 0¢ | ❌ Lost | $0.00 |
| 12/20 8:42:10 AM | NEAR | UP | 2.8 min | -0.627% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health

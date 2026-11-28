# 1¢ Study

*Updated Sat Nov 28, 3:06 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🟡 **Unproven.** Profitable overall, but not in both the earlier and later halves of the data.

1. **Watch** every live game in **ESPN win probability ≥ 5%**.
2. **Buy** when a team or player's YES price hits **1¢**: **14 contracts** with a 1¢ limit order (cost 15¢ including the fee). One buy per outcome.
3. **Hold** every position until the game ends. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 89 finished bets | 1% | $0.65 | +5% | +0.73¢ | $7.40 / -$6.75 |

*Expect about **2 buys a day**, roughly **$0.24/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 2%, hold to the end | 223 | -$5.45 | -16% |
| ESPN win probability ≥ 5%, sell at 50¢ | 89 | -$6.60 | -49% |
| ESPN win probability ≥ 5%, sell at 25¢ | 89 | -$6.73 | -50% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 78880 | 4362 | 21 (0%) | 1.1% | -$360.30 (-55%) | Hold to the end: -$360.30 (-55%) |

*In play right now: 51. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1180 | 2.8% | 0.3% (4) | -160% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1180 | 4 | -68% | -70% | -68% | -69% |
| ESPN win probability ≥ 2% | 223 | 2 | -16% | -57% | -55% | -57% |
| ESPN win probability ≥ 5% | 89 | 1 | +5% | -82% | -85% | -85% |
| ESPN win probability ≥ 10% | 60 | 1 | +56% | -83% | -83% | -86% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 4362 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 74467 | 4% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 21 | 0% | -$360.30 | -55% |
| Sell at 2¢ | 614 | 14% | -$494.66 | -76% |
| Sell at 3¢ | 439 | 10% | -$483.09 | -74% |
| Sell at 5¢ | 293 | 7% | -$463.85 | -71% |
| Sell at 10¢ | 124 | 3% | -$491.86 | -75% |
| Sell at 25¢ | 50 | 1% | -$488.80 | -75% |
| Sell at 50¢ | 34 | 1% | -$424.80 | -65% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 37833 | 29 | 1% | 1% | -93% | -98% | 3 min |
| Russia Liga Pro Match | ✘ | 4999 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 3768 | 8 | 4% | 2% | -80% | -91% | 3 min |
| ITF Women's Match | ✘ | 2171 | 8 | 14% | 6% | -66% | -76% | 4 min |
| ITF Men's Match | ✘ | 2071 | 5 | 14% | 6% | -77% | -76% | 5 min |
| Counter-Strike 2 Game | ✘ | 1978 | 4 | 6% | 3% | -81% | -90% | 11 min |
| Challenger ATP  | ✘ | 1419 | 6 | 12% | 5% | -61% | -78% | 5 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| Men's College Basketball Game | partly | 1126 | 5 | 19% | 9% | -59% | -67% | 24 min |
| Women's College Basketball Game | partly | 1057 | 3 | 14% | 6% | -74% | -75% | 29 min |
| eFootball Game | ✘ | 876 | 2 | 2% | 1% | -79% | -97% | 2 min |
| College Football Game | partly | 746 | 5 | 11% | 5% | -37% | -81% | 23 min |
| Darts Match | ✘ | 511 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Dota 2 Game | ✘ | 473 | 1 | 1% | 1% | -80% | -98% | 32 min |
| Women's College Volleyball Match | ✘ | 464 | 2 | 4% | 2% | -60% | -94% | 40 min |
| Serie C Game | ✘ | 461 | 2 | 6% | 3% | -60% | -90% | 8 min |
| Men's T20 Cricket Match | ✘ | 455 | 2 | 15% | 6% | -59% | -74% | 27 min |
| NHL Game | ✔ | 406 | 4 | 16% | 8% | -8% | -73% | 5 min |
| Challenger WTA | ✘ | 333 | 1 | 13% | 4% | -72% | -78% | 9 min |
| NBA Game | partly | 322 | 0 | 20% | 8% | -100% | -66% | 11 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| AHL Game | ✘ | 311 | 0 | 4% | 2% | -100% | -93% | 6 min |
| College Hockey Game | ✘ | 281 | 0 | 1% | 0% | -100% | -99% | 16 min |
| Valorant game winner | ✘ | 242 | 0 | 3% | 2% | -100% | -95% | 21 min |
| Major League Soccer Game | partly | 241 | 1 | 10% | 5% | -61% | -82% | 8 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Japan J2 League Game | ✘ | 211 | 1 | 11% | 5% | -56% | -81% | 7 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| EFL Championship Game | ✔ | 198 | 1 | 8% | 5% | -53% | -87% | 8 min |
| English National League Game | ✘ | 193 | 1 | 8% | 5% | -52% | -87% | 11 min |
| KHL Game | ✘ | 192 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Liga DIMAYOR Game | ✘ | 191 | 1 | 10% | 3% | -51% | -83% | 8 min |
| Argentina Primera Division Game | ✘ | 187 | 2 | 16% | 9% | -0% | -72% | 9 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Brasileiro Serie B Game | ✘ | 168 | 1 | 7% | 3% | -44% | -88% | 10 min |
| EFL League One Game | ✔ | 167 | 1 | 9% | 2% | -44% | -84% | 9 min |
| Women's T20 Match | ✘ | 166 | 0 | 16% | 6% | -100% | -73% | 29 min |
| Argentine Nacional B Game | ✘ | 165 | 0 | 8% | 5% | -100% | -86% | 8 min |
| League of Legends Game | ✘ | 165 | 0 | 7% | 2% | -100% | -87% | 12 min |
| Brasileiro Serie A Game | partly | 158 | 1 | 12% | 6% | -41% | -79% | 8 min |
| Japan J League Game | ✘ | 158 | 2 | 17% | 6% | +18% | -70% | 11 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| LaLiga 2 Game | partly | 155 | 1 | 17% | 8% | -40% | -71% | 9 min |
| Serie B Game | ✘ | 150 | 0 | 12% | 5% | -100% | -79% | 10 min |
| German 3. Liga Game | ✘ | 147 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Liiga Game | ✘ | 143 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Liga MX Game | ✔ | 136 | 0 | 14% | 7% | -100% | -76% | 6 min |
| Overwatch Game | ✘ | 133 | 0 | 2% | 1% | -100% | -96% | 6 min |
| Serie A Game | ✔ | 133 | 0 | 10% | 6% | -100% | -83% | 13 min |
| Eerste Divisie Game | ✘ | 132 | 0 | 9% | 5% | -100% | -84% | 12 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| Peru Liga 1 Game | ✘ | 120 | 0 | 15% | 7% | -100% | -74% | 14 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Japan B League Game | ✘ | 119 | 0 | 8% | 1% | -100% | -87% | 13 min |
| National League Game | ✘ | 118 | 1 | 1% | 1% | -21% | -99% | 6 min |
| NFL Game | ✔ | 118 | 2 | 19% | 8% | +58% | -68% | 9 min |
| Tweede Divisie Game | ✘ | 118 | 0 | 2% | 1% | -100% | -97% | 9 min |
| English Premier League Game | ✔ | 117 | 1 | 8% | 4% | -20% | -87% | 10 min |
| TFF 1. Lig Game | ✘ | 114 | 0 | 11% | 6% | -100% | -82% | 11 min |
| La Liga Game | ✔ | 114 | 0 | 18% | 11% | -100% | -68% | 7 min |
| UEFA Champions League Game | partly | 114 | 1 | 12% | 5% | -18% | -79% | 10 min |
| ELH Game | ✘ | 112 | 0 | 1% | 1% | -100% | -98% | 5 min |
| Indonesia Super League Game | ✘ | 111 | 0 | 13% | 8% | -100% | -78% | 12 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| EuroCup Basketball Game | ✘ | 109 | 0 | 5% | 4% | -100% | -92% | 11 min |
| UEFA Conference League Game | partly | 108 | 0 | 13% | 8% | -100% | -78% | 13 min |
| International Friendly Game | partly | 106 | 1 | 16% | 5% | -12% | -72% | 17 min |
| Polish Ekstraklasa Game | ✘ | 105 | 0 | 12% | 6% | -100% | -79% | 14 min |
| Bundesliga Game | ✔ | 105 | 1 | 14% | 8% | -11% | -75% | 9 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| Euroleague Game | ✘ | 103 | 0 | 19% | 6% | -100% | -66% | 12 min |
| SHL Game | ✘ | 103 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| DEL Game | ✘ | 101 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Italy Serie A2 Game | ✘ | 101 | 1 | 2% | 1% | -8% | -97% | 6 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Liga Leumit Game | ✘ | 100 | 0 | 5% | 3% | -100% | -91% | 18 min |
| Men's ODI Cricket Match | ✘ | 100 | 3 | 20% | 8% | +180% | -65% | 55 min |
| Korea K-League 2 Game | ✘ | 100 | 0 | 10% | 5% | -100% | -83% | 10 min |
| Ligue 1 Game | ✔ | 99 | 1 | 15% | 8% | -6% | -74% | 8 min |
| Uruguay Primera Division Game | ✘ | 96 | 0 | 12% | 6% | -100% | -78% | 10 min |
| Ecuador Liga Pro Game | ✘ | 96 | 0 | 6% | 2% | -100% | -89% | 11 min |
| Chinese Basketball Association Game  | ✘ | 95 | 0 | 8% | 2% | -100% | -85% | 10 min |
| Czech First League Game | ✘ | 94 | 0 | 10% | 1% | -100% | -83% | 13 min |
| Bundesliga 2 Game | ✔ | 94 | 1 | 13% | 6% | -1% | -78% | 8 min |
| Eliteserien Game | ✘ | 94 | 0 | 14% | 3% | -100% | -76% | 15 min |
| Turkish Super Lig Game | ✘ | 94 | 0 | 20% | 5% | -100% | -65% | 15 min |
| Eredivisie Game | ✔ | 94 | 0 | 11% | 7% | -100% | -82% | 6 min |
| Ligue 2 Game | ✘ | 94 | 0 | 7% | 5% | -100% | -87% | 12 min |
| Allsvenskan Game | ✘ | 93 | 1 | 14% | 8% | +0% | -76% | 12 min |
| AFC Champions League Game | ✘ | 93 | 1 | 8% | 3% | +0% | -87% | 11 min |
| Bolivia Premier Division Game | ✘ | 90 | 0 | 7% | 1% | -100% | -88% | 11 min |
| APF Division de Honor Game | ✘ | 89 | 0 | 17% | 4% | -100% | -71% | 13 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Saudi Pro League Game | ✘ | 88 | 2 | 17% | 11% | +112% | -70% | 13 min |
| Belgian Pro League Game | ✘ | 87 | 0 | 10% | 2% | -100% | -82% | 17 min |
| Copa Del Rey Game | ✘ | 85 | 0 | 6% | 5% | -100% | -90% | 40 min |
| Thai League 1 Game | ✘ | 84 | 0 | 13% | 6% | -100% | -77% | 15 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| England Women's Super League Game | ✘ | 81 | 0 | 14% | 6% | -100% | -76% | 20 min |
| Mobile Legends Bang Bang Game | ✘ | 81 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Serbian SuperLiga Game | ✘ | 81 | 0 | 6% | 1% | -100% | -89% | 16 min |
| Chile Liga de Primera Game | ✘ | 79 | 0 | 15% | 4% | -100% | -74% | 13 min |
| Scottish Premiership Game | ✘ | 79 | 0 | 9% | 1% | -100% | -85% | 13 min |
| Brazil NBB Basketball Game | ✘ | 79 | 0 | 6% | 3% | -100% | -89% | 18 min |
| Israeli Premier League Game | ✘ | 78 | 0 | 6% | 1% | -100% | -89% | 13 min |
| FIBA Europe Cup Game | ✘ | 78 | 0 | 6% | 3% | -100% | -89% | 9 min |
| Spanish Liga F Game | ✘ | 78 | 0 | 10% | 6% | -100% | -82% | 14 min |
| LNB Elite 2 Game | ✘ | 77 | 0 | 1% | 0% | -100% | -98% | 6 min |
| Serie A Femminile Game | ✘ | 77 | 1 | 8% | 4% | +21% | -86% | 15 min |
| Super League Greece Game | ✘ | 77 | 0 | 14% | 3% | -100% | -75% | 14 min |
| Romanian Liga I Game | ✘ | 77 | 1 | 12% | 4% | +21% | -80% | 13 min |
| Korea K League Game | ✘ | 76 | 1 | 14% | 7% | +23% | -75% | 9 min |
| Liga Portugal Game | ✘ | 73 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Taca de Portugal Game | ✘ | 73 | 0 | 16% | 5% | -100% | -72% | 14 min |
| Vietnam V-League 1 Game | ✘ | 72 | 1 | 4% | 3% | +30% | -93% | 10 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Finland Korisliiga Game | ✘ | 68 | 1 | 6% | 3% | +37% | -90% | 9 min |
| Adriatic ABA Game | ✘ | 67 | 1 | 6% | 3% | +39% | -90% | 9 min |
| Spain Liga ACB Game | ✘ | 67 | 0 | 6% | 3% | -100% | -90% | 14 min |
| Egyptian Premier League Game | ✘ | 64 | 0 | 14% | 6% | -100% | -76% | 8 min |
| EFL League Two Game | ✔ | 64 | 0 | 6% | 3% | -100% | -89% | 4 min |
| FIFA Women's Game | ✘ | 63 | 1 | 14% | 8% | +48% | -75% | 47 min |
| Qatar Stars League | ✘ | 63 | 0 | 14% | 8% | -100% | -75% | 11 min |
| Czech NBL Game | ✘ | 62 | 0 | 3% | 2% | -100% | -94% | 15 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| LNB Elite Game | ✘ | 61 | 0 | 2% | 0% | -100% | -97% | 9 min |
| Italy Serie A Game | ✘ | 60 | 0 | 3% | 2% | -100% | -94% | 7 min |
| Venezuela Liga FUTVE game | ✘ | 60 | 0 | 18% | 12% | -100% | -68% | 8 min |
| Coupe de France Game | ✘ | 60 | 0 | 3% | 3% | -100% | -94% | 113 min |
| Bundesliga Basketball Game | ✘ | 59 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Croatia HNL Game | ✘ | 59 | 0 | 7% | 3% | -100% | -88% | 11 min |
| Hungarian NB I Game | ✘ | 58 | 0 | 7% | 5% | -100% | -88% | 8 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| Australia NBL Game | ✘ | 57 | 0 | 7% | 5% | -100% | -88% | 10 min |
| Danish Superliga Game | ✘ | 57 | 0 | 9% | 5% | -100% | -85% | 12 min |
| Slovenian Prva Liga Game | ✘ | 57 | 0 | 9% | 2% | -100% | -85% | 14 min |
| Swiss Super League Game | ✘ | 57 | 1 | 7% | 4% | +64% | -88% | 8 min |
| Liga Nacional de Basquetbol Game | ✘ | 56 | 0 | 2% | 0% | -100% | -97% | 7 min |
| French Women's Première Ligue Game | ✘ | 55 | 0 | 11% | 7% | -100% | -81% | 14 min |
| Champions League Women's Game | partly | 54 | 1 | 20% | 9% | +73% | -65% | 26 min |
| Sweden SBL Game | ✘ | 52 | 0 | 6% | 6% | -100% | -90% | 13 min |
| Indian Super League Game | ✘ | 52 | 0 | 12% | 6% | -100% | -80% | 9 min |
| Austria BSL Game | ✘ | 50 | 0 | 6% | 4% | -100% | -90% | 9 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Korea KBL Game | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Australian A League Game | ✘ | 50 | 0 | 10% | 4% | -100% | -83% | 11 min |
| German Women's Bundesliga Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 22 min |
| Austrian Bundesliga Game | ✘ | 50 | 0 | 8% | 6% | -100% | -86% | 12 min |
| Turkey BSL Game | ✘ | 49 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Eredivisie Vrouwen Game | ✘ | 48 | 0 | 4% | 4% | -100% | -93% | 8 min |
| KNVB Cup Game | ✘ | 47 | 0 | 17% | 11% | -100% | -70% | 13 min |
| Russia VTB United Game | ✘ | 45 | 0 | 4% | 0% | -100% | -92% | 16 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| Slovakia SBL Game | ✘ | 42 | 0 | 2% | 0% | -100% | -96% | 15 min |
| BNXT League Game | ✘ | 42 | 0 | 5% | 2% | -100% | -92% | 11 min |
| Polish Hockey Game | ✘ | 42 | 0 | 2% | 2% | -100% | -96% | 7 min |
| Ligue Magnus Game | ✘ | 42 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| England Super League Basketball Game | ✘ | 40 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| UAE Pro League | ✘ | 40 | 0 | 5% | 5% | -100% | -91% | 15 min |
| EFL Trophy Game | ✘ | 39 | 0 | 10% | 5% | -100% | -82% | 46 min |
| FIBA Champions League Game | ✘ | 39 | 0 | 0% | 0% | -100% | -100% | 10 min |
| LKL Lithuania Game | ✘ | 37 | 0 | 3% | 0% | -100% | -95% | 10 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Croatia Premijer Liga Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Lithuania NKL Game | ✘ | 36 | 0 | 3% | 3% | -100% | -95% | 70 min |
| Slovenia 1. SKL Game | ✘ | 33 | 0 | 3% | 3% | -100% | -95% | 15 min |
| Women's ODI Cricket Match | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 45 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| South African Premiership Game | ✘ | 31 | 0 | 0% | 0% | -100% | -100% | 6 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| Japan B.League One Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 378 min |
| Slovakia Niké liga Game | ✘ | 29 | 0 | 7% | 0% | -100% | -88% | 16 min |
| Malaysia Super League Game | ✘ | 28 | 0 | 7% | 0% | -100% | -88% | 9 min |
| Men's Iceland Basketball Premier League Game | ✘ | 27 | 0 | 15% | 7% | -100% | -74% | 7 min |
| Call of Duty Games | ✘ | 27 | 0 | 0% | 0% | -100% | -100% | 38 min |
| EuroLeague (W) Game | ✘ | 26 | 0 | 8% | 0% | -100% | -87% | 17 min |
| Liga Portugal 2 Game | ✘ | 26 | 0 | 12% | 8% | -100% | -80% | 16 min |
| Mexican Pacific League | ✘ | 23 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Israel Super League Game | ✘ | 21 | 0 | 5% | 5% | -100% | -92% | 5 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Belgium Challenger Pro League Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Philippines PBA Game | ✘ | 17 | 0 | 0% | 0% | -100% | -100% | 11 min |
| Bulgaria First League Game | ✘ | 17 | 0 | 12% | 12% | -100% | -80% | 7 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| EFL Cup Game | ✘ | 16 | 0 | 19% | 0% | -100% | -68% | 15 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| Ukrainian Premier League Game | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Dominican Winter League (LIDOM) | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 56 min |
| GBL Basketball Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Women's Bundesliga Basketball Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Australia A League Women Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 5 min |
| Scottish Championship Game | ✘ | 14 | 0 | 14% | 14% | -100% | -75% | 25 min |
| Venezuelan Winter League (LVBP) | ✘ | 14 | 0 | 0% | 0% | -100% | -100% | 53 min |
| Ukraine SuperLeague Game | ✘ | 13 | 0 | 8% | 0% | -100% | -87% | 12 min |
| Poland PLK Game | ✘ | 13 | 0 | 0% | 0% | -100% | -100% | 14 min |
| RAF Match Result | ✘ | 13 | 0 | 0% | 0% | -100% | -100% | 2840 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Portugal LPB Game | ✘ | 12 | 0 | 8% | 8% | -100% | -86% | 8 min |
| USL Super League Women Game | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 7 min |
| NBL Australia (W) Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Uruguay LUB Basketball Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 8 min |
| FIBA Game | ✘ | 11 | 0 | 18% | 9% | -100% | -68% | 20 min |
| United Rugby Championship Match | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 5 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Scottish Women Premier League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 8 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| Turkey TBL Game | ✘ | 10 | 0 | 30% | 20% | -100% | -48% | 22 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 94 min |
| Israel National League Game | ✘ | 9 | 1 | 11% | 11% | +937% | -81% | 18 min |
| Serbia KLS Game | ✘ | 8 | 0 | 12% | 12% | -100% | -78% | 8 min |
| Copa do Brasil Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 17 min |
| Liga MX Women Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 12 min |
| Latvian-Estonian Basketball League Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 7 min |
| China CBA (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 9 min |
| T10 Match | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 16 min |
| PREM Rugby Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 13 min |
| CONMEBOL Libertadores Game | ✘ | 7 | 0 | 29% | 0% | -100% | -50% | 12 min |
| Korea KBL (W) Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Puerto Rico BSN (W) Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Romania Division A Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Padel Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| AFC Champions League Two Game | ✘ | 6 | 0 | 33% | 17% | -100% | -42% | 18 min |
| Bosnia Division I Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 309 min |
| Italy Serie A (W) Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Davis Cup Match | ✘ | 5 | 0 | 40% | 0% | -100% | -31% | 12 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Womens TGL Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 71 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| England Women League Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 75 min |
| Colombian Winter League (LPB) | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Denmark Basketligaen Game | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 38 min |
| Australian Baseball League (ABL) | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 3 min |
| Men's Rugby Union Nations Championship Match | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 52 min |
| France Top 14 Rugby Match | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 26 min |
| Club Friendlies | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Hungary NB I. A Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Women's PPL Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| France National Division 1 Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Men's Test Cricket Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2598 min |
| FIDE World Chess Championship Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 209 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Europe Adriatic League 2 Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 10 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1551 | 3% | 1% | 0% | -94% |
| 5–15 min | 984 | 16% | 8% | 1% | -72% |
| 15–30 min | 694 | 24% | 12% | 0% | -58% |
| 30–60 min | 544 | 20% | 12% | 1% | -66% |
| Over 60 min | 558 | 23% | 10% | 0% | -61% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 38 sec later |
| Time from 1¢ to its best bounce (bounced bets) | 6 min |
| Contracts traded at 1¢ after our buy (how much you could buy) | 0 |

![Price paths](study/charts/paths.png)

## Latest bets

*Times are UTC. Peak = best bid after our buy.*

| When | League | Pick | Verified | Situation at 1¢ | Peak | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11-28 22:06 | Men's College Basketball Game | Southeast Missouri St. | ✘ | — | — | In play | — |
| 11-28 22:06 | Russia Liga Pro Match | Lanin Sergey | ✘ | — | — | In play | — |
| 11-28 22:06 | Women's College Basketball Game | Towson | ✔ | 7:43 - 3rd · MD 42 - TOW 30 | — | In play | — |
| 11-28 22:05 | Men's College Basketball Game | Western Illinois | ✘ | — | — | In play | — |
| 11-28 22:05 | eSoccer Game | Spurs (Mei) | ✘ | — | — | In play | — |
| 11-28 22:05 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 11-28 22:04 | CONMEBOL Libertadores Game | Reg Time: Tie | ✘ | — | — | In play | — |
| 11-28 22:04 | eSoccer Game | River Plate (Castle) | ✘ | — | — | In play | — |
| 11-28 22:04 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 11-28 22:04 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 11-28 22:03 | Russia Liga Pro Match | Chernov Vyacheslav | ✘ | — | — | In play | — |
| 11-28 22:03 | eSoccer Game | Flamengo (Bradley) | ✘ | — | — | In play | — |
| 11-28 22:02 | eSoccer Game | Chelsea (Olive) | ✘ | — | — | In play | — |
| 11-28 22:02 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 11-28 22:01 | Women's College Basketball Game | Texas Tech | ✘ | — | — | In play | — |
| 11-28 22:01 | College Football Game | LIU | ✘ | — | — | In play | — |
| 11-28 22:00 | College Football Game | Georgia St. | ✔ | 1:52 - 4th · UL 39 - GAST 31 | — | In play | — |
| 11-28 21:57 | France Top 14 Rugby Match | Stade Toulousain | ✘ | — | — | In play | — |
| 11-28 21:57 | CONMEBOL Libertadores Game | Reg Time: Estudiantes La Plata | ✘ | — | — | In play | — |
| 11-28 21:57 | Russia Liga Pro Match | Fursov Pavel | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-28 21:57 | Men's College Basketball Game | UT Rio Grande Valley | ✘ | — | — | In play | — |
| 11-28 21:57 | Men's College Basketball Game | Toledo | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-28 21:57 | Men's College Basketball Game | Denver | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 11-28 21:57 | Men's College Basketball Game | Eastern Kentucky | ✘ | — | — | In play | — |
| 11-28 21:57 | College Football Game | Rice | ✔ | 1:59 - 4th · ARMY 35 - RICE 17 | — | In play | — |
| 11-28 21:57 | College Football Game | Georgia Tech | ✔ | 3:22 - 2nd · GT 0 - UGA 28 | — | In play | — |
| 11-28 21:57 | College Football Game | UCF | ✔ | 8:30 - 4th · UCF 14 - COLO 45 | — | In play | — |
| 11-28 21:57 | College Football Game | Kansas St. | ✔ | 4:50 - 4th · KSU 13 - ISU 38 | — | In play | — |
| 11-28 21:57 | College Football Game | Coastal Carolina | ✔ | 6:20 - 4th · CCU 10 - JMU 59 | — | In play | — |
| 11-28 21:57 | College Football Game | New Mexico St. | ✔ | 5:16 - 4th · NMSU 21 - MTSU 49 | — | In play | — |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet

# 1¢ Study

*Updated Fri Dec 4, 7:06 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 95 finished bets | 1% | -$0.25 | -2% | -0.26¢ | $6.95 / -$7.20 |

*Expect about **2 buys a day**, roughly **$0.23/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 2%, hold to the end | 236 | -$7.40 | -21% |
| ESPN win probability ≥ 5%, sell at 50¢ | 95 | -$7.50 | -53% |
| ESPN win probability ≥ 5%, sell at 25¢ | 95 | -$7.63 | -54% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 83115 | 4518 | 21 (0%) | 1.1% | -$383.70 (-57%) | Hold to the end: -$383.70 (-57%) |

*In play right now: 49. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1236 | 2.8% | 0.3% (4) | -161% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1236 | 4 | -70% | -70% | -68% | -69% |
| ESPN win probability ≥ 2% | 236 | 2 | -21% | -58% | -56% | -60% |
| ESPN win probability ≥ 5% | 95 | 1 | -2% | -84% | -86% | -86% |
| ESPN win probability ≥ 10% | 62 | 1 | +51% | -83% | -83% | -86% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 4518 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 78548 | 4% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 21 | 0% | -$383.70 | -57% |
| Sell at 2¢ | 642 | 14% | -$510.78 | -75% |
| Sell at 3¢ | 459 | 10% | -$498.69 | -74% |
| Sell at 5¢ | 305 | 7% | -$479.45 | -71% |
| Sell at 10¢ | 132 | 3% | -$504.78 | -74% |
| Sell at 25¢ | 52 | 1% | -$505.58 | -75% |
| Sell at 50¢ | 36 | 1% | -$434.70 | -64% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 40154 | 34 | 1% | 1% | -92% | -98% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 4002 | 8 | 4% | 2% | -81% | -90% | 3 min |
| ITF Women's Match | ✘ | 2274 | 8 | 13% | 6% | -67% | -77% | 4 min |
| ITF Men's Match | ✘ | 2166 | 5 | 14% | 6% | -78% | -76% | 5 min |
| Counter-Strike 2 Game | ✘ | 2055 | 4 | 6% | 4% | -82% | -90% | 11 min |
| Challenger ATP  | ✘ | 1515 | 6 | 13% | 5% | -63% | -78% | 5 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| Men's College Basketball Game | partly | 1189 | 5 | 19% | 8% | -61% | -67% | 23 min |
| Women's College Basketball Game | partly | 1126 | 4 | 14% | 6% | -67% | -75% | 28 min |
| eFootball Game | ✘ | 993 | 2 | 2% | 2% | -81% | -97% | 2 min |
| College Football Game | partly | 777 | 5 | 11% | 5% | -40% | -81% | 23 min |
| Darts Match | ✘ | 516 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Serie C Game | ✘ | 495 | 2 | 6% | 3% | -62% | -90% | 8 min |
| Dota 2 Game | ✘ | 488 | 1 | 1% | 1% | -81% | -98% | 32 min |
| Men's T20 Cricket Match | ✘ | 469 | 2 | 14% | 6% | -60% | -75% | 27 min |
| Women's College Volleyball Match | ✘ | 466 | 2 | 4% | 2% | -60% | -94% | 40 min |
| NHL Game | ✔ | 415 | 4 | 15% | 8% | -10% | -74% | 5 min |
| Challenger WTA | ✘ | 344 | 1 | 13% | 4% | -73% | -78% | 9 min |
| NBA Game | partly | 334 | 0 | 20% | 8% | -100% | -66% | 10 min |
| AHL Game | ✘ | 327 | 0 | 4% | 2% | -100% | -94% | 6 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| College Hockey Game | ✘ | 302 | 0 | 1% | 0% | -100% | -99% | 16 min |
| Valorant game winner | ✘ | 271 | 0 | 3% | 3% | -100% | -94% | 22 min |
| Major League Soccer Game | partly | 246 | 1 | 11% | 5% | -62% | -82% | 8 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Japan J2 League Game | ✘ | 211 | 1 | 11% | 5% | -56% | -81% | 7 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| EFL Championship Game | ✔ | 202 | 1 | 8% | 5% | -54% | -86% | 8 min |
| KHL Game | ✘ | 200 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Liga DIMAYOR Game | ✘ | 195 | 1 | 10% | 3% | -52% | -83% | 8 min |
| English National League Game | ✘ | 195 | 1 | 8% | 5% | -52% | -87% | 11 min |
| Argentina Primera Division Game | ✘ | 193 | 2 | 16% | 8% | -3% | -73% | 9 min |
| Women's T20 Match | ✘ | 182 | 0 | 16% | 7% | -100% | -72% | 28 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| Argentine Nacional B Game | ✘ | 167 | 0 | 8% | 5% | -100% | -85% | 8 min |
| EFL League One Game | ✔ | 167 | 1 | 9% | 2% | -44% | -84% | 9 min |
| League of Legends Game | ✘ | 165 | 0 | 7% | 2% | -100% | -87% | 12 min |
| LaLiga 2 Game | partly | 163 | 1 | 18% | 9% | -43% | -69% | 9 min |
| Japan J League Game | ✘ | 160 | 2 | 17% | 6% | +17% | -71% | 11 min |
| Serie B Game | ✘ | 160 | 0 | 11% | 4% | -100% | -80% | 10 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| German 3. Liga Game | ✘ | 153 | 0 | 10% | 5% | -100% | -82% | 11 min |
| Liiga Game | ✘ | 149 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Eerste Divisie Game | ✘ | 144 | 0 | 10% | 5% | -100% | -82% | 12 min |
| Serie A Game | ✔ | 143 | 0 | 11% | 6% | -100% | -81% | 13 min |
| Liga MX Game | ✔ | 141 | 0 | 16% | 7% | -100% | -73% | 6 min |
| Overwatch Game | ✘ | 141 | 0 | 2% | 1% | -100% | -96% | 6 min |
| English Premier League Game | ✔ | 129 | 1 | 9% | 5% | -28% | -84% | 10 min |
| Japan B League Game | ✘ | 126 | 1 | 8% | 2% | -26% | -86% | 13 min |
| ELH Game | ✘ | 125 | 0 | 1% | 1% | -100% | -99% | 5 min |
| National League Game | ✘ | 125 | 1 | 1% | 1% | -25% | -99% | 6 min |
| La Liga Game | ✔ | 124 | 0 | 19% | 10% | -100% | -68% | 7 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| NFL Game | ✔ | 121 | 2 | 18% | 7% | +54% | -68% | 9 min |
| Peru Liga 1 Game | ✘ | 120 | 0 | 15% | 7% | -100% | -74% | 14 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| TFF 1. Lig Game | ✘ | 120 | 0 | 10% | 6% | -100% | -83% | 12 min |
| Tweede Divisie Game | ✘ | 118 | 0 | 2% | 1% | -100% | -97% | 9 min |
| Indonesia Super League Game | ✘ | 117 | 0 | 12% | 8% | -100% | -79% | 12 min |
| Polish Ekstraklasa Game | ✘ | 115 | 0 | 12% | 5% | -100% | -79% | 14 min |
| UEFA Champions League Game | partly | 114 | 1 | 12% | 5% | -18% | -79% | 10 min |
| DEL Game | ✘ | 113 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Bundesliga Game | ✔ | 111 | 1 | 14% | 7% | -16% | -75% | 9 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| EuroCup Basketball Game | ✘ | 109 | 0 | 5% | 4% | -100% | -92% | 11 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| UEFA Conference League Game | partly | 108 | 0 | 13% | 8% | -100% | -78% | 13 min |
| Italy Serie A2 Game | ✘ | 107 | 1 | 2% | 1% | -13% | -97% | 6 min |
| Eliteserien Game | ✘ | 107 | 0 | 15% | 5% | -100% | -74% | 15 min |
| International Friendly Game | partly | 106 | 1 | 16% | 5% | -12% | -72% | 17 min |
| Liga Leumit Game | ✘ | 106 | 0 | 5% | 3% | -100% | -92% | 18 min |
| Euroleague Game | ✘ | 106 | 0 | 20% | 6% | -100% | -66% | 13 min |
| Men's ODI Cricket Match | ✘ | 106 | 3 | 20% | 8% | +164% | -66% | 55 min |
| Ligue 2 Game | ✘ | 106 | 0 | 8% | 5% | -100% | -87% | 12 min |
| Ligue 1 Game | ✔ | 105 | 1 | 14% | 8% | -11% | -75% | 8 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| Czech First League Game | ✘ | 104 | 0 | 9% | 1% | -100% | -85% | 12 min |
| Turkish Super Lig Game | ✘ | 104 | 0 | 19% | 5% | -100% | -67% | 15 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| SHL Game | ✘ | 103 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Bundesliga 2 Game | ✔ | 103 | 1 | 15% | 8% | -9% | -75% | 8 min |
| Eredivisie Game | ✔ | 102 | 0 | 11% | 7% | -100% | -81% | 6 min |
| AFC Champions League Game | ✘ | 101 | 1 | 9% | 4% | -8% | -85% | 12 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| APF Division de Honor Game | ✘ | 99 | 0 | 17% | 5% | -100% | -70% | 13 min |
| Ecuador Liga Pro Game | ✘ | 99 | 0 | 7% | 2% | -100% | -88% | 11 min |
| Bolivia Premier Division Game | ✘ | 98 | 0 | 6% | 1% | -100% | -89% | 11 min |
| Uruguay Primera Division Game | ✘ | 96 | 0 | 12% | 6% | -100% | -78% | 10 min |
| Chile Liga de Primera Game | ✘ | 95 | 0 | 17% | 5% | -100% | -71% | 13 min |
| Chinese Basketball Association Game  | ✘ | 95 | 0 | 8% | 2% | -100% | -85% | 10 min |
| Belgian Pro League Game | ✘ | 93 | 0 | 13% | 3% | -100% | -78% | 19 min |
| Saudi Pro League Game | ✘ | 90 | 2 | 17% | 11% | +107% | -71% | 13 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Thai League 1 Game | ✘ | 86 | 0 | 13% | 6% | -100% | -78% | 13 min |
| Copa Del Rey Game | ✘ | 85 | 0 | 6% | 5% | -100% | -90% | 40 min |
| Serbian SuperLiga Game | ✘ | 85 | 0 | 6% | 1% | -100% | -90% | 17 min |
| Romanian Liga I Game | ✘ | 85 | 1 | 11% | 4% | +10% | -82% | 14 min |
| LNB Elite 2 Game | ✘ | 84 | 0 | 2% | 1% | -100% | -96% | 7 min |
| Super League Greece Game | ✘ | 83 | 0 | 13% | 2% | -100% | -77% | 15 min |
| Liga Portugal Game | ✘ | 82 | 0 | 7% | 2% | -100% | -87% | 14 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| England Women's Super League Game | ✘ | 81 | 0 | 14% | 6% | -100% | -76% | 20 min |
| Mobile Legends Bang Bang Game | ✘ | 81 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Scottish Premiership Game | ✘ | 81 | 0 | 9% | 1% | -100% | -85% | 13 min |
| Israeli Premier League Game | ✘ | 80 | 0 | 6% | 1% | -100% | -89% | 13 min |
| Brazil NBB Basketball Game | ✘ | 79 | 0 | 6% | 3% | -100% | -89% | 18 min |
| FIBA Europe Cup Game | ✘ | 78 | 0 | 6% | 3% | -100% | -89% | 9 min |
| Spanish Liga F Game | ✘ | 78 | 0 | 10% | 6% | -100% | -82% | 14 min |
| Coupe de France Game | ✘ | 78 | 0 | 3% | 3% | -100% | -96% | 105 min |
| Serie A Femminile Game | ✘ | 77 | 1 | 8% | 4% | +21% | -86% | 15 min |
| Korea K League Game | ✘ | 76 | 1 | 14% | 7% | +23% | -75% | 9 min |
| Taca de Portugal Game | ✘ | 73 | 0 | 16% | 5% | -100% | -72% | 14 min |
| Finland Korisliiga Game | ✘ | 72 | 1 | 6% | 3% | +30% | -90% | 9 min |
| Vietnam V-League 1 Game | ✘ | 72 | 1 | 4% | 3% | +30% | -93% | 10 min |
| Adriatic ABA Game | ✘ | 69 | 1 | 6% | 3% | +35% | -90% | 9 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Spain Liga ACB Game | ✘ | 67 | 0 | 6% | 3% | -100% | -90% | 14 min |
| Danish Superliga Game | ✘ | 67 | 0 | 7% | 4% | -100% | -87% | 13 min |
| Qatar Stars League | ✘ | 67 | 0 | 15% | 9% | -100% | -74% | 10 min |
| Egyptian Premier League Game | ✘ | 64 | 0 | 14% | 6% | -100% | -76% | 8 min |
| EFL League Two Game | ✔ | 64 | 0 | 6% | 3% | -100% | -89% | 4 min |
| FIFA Women's Game | ✘ | 63 | 1 | 14% | 8% | +48% | -75% | 47 min |
| Croatia HNL Game | ✘ | 63 | 0 | 8% | 3% | -100% | -86% | 13 min |
| Swiss Super League Game | ✘ | 63 | 1 | 8% | 3% | +48% | -86% | 8 min |
| Czech NBL Game | ✘ | 62 | 0 | 3% | 2% | -100% | -94% | 15 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Venezuela Liga FUTVE game | ✘ | 62 | 0 | 19% | 11% | -100% | -66% | 8 min |
| Hungarian NB I Game | ✘ | 62 | 0 | 8% | 6% | -100% | -86% | 8 min |
| Australia NBL Game | ✘ | 61 | 0 | 7% | 5% | -100% | -89% | 10 min |
| LNB Elite Game | ✘ | 61 | 0 | 2% | 0% | -100% | -97% | 9 min |
| Slovenian Prva Liga Game | ✘ | 61 | 0 | 8% | 2% | -100% | -86% | 13 min |
| Italy Serie A Game | ✘ | 60 | 0 | 3% | 2% | -100% | -94% | 7 min |
| Bundesliga Basketball Game | ✘ | 59 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Austrian Bundesliga Game | ✘ | 58 | 0 | 9% | 5% | -100% | -85% | 12 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| Sweden SBL Game | ✘ | 56 | 0 | 5% | 5% | -100% | -91% | 14 min |
| Liga Nacional de Basquetbol Game | ✘ | 56 | 0 | 2% | 0% | -100% | -97% | 7 min |
| French Women's Première Ligue Game | ✘ | 55 | 0 | 11% | 7% | -100% | -81% | 14 min |
| Champions League Women's Game | partly | 54 | 1 | 20% | 9% | +73% | -65% | 26 min |
| Korea KBL Game | ✘ | 54 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Indian Super League Game | ✘ | 54 | 0 | 11% | 6% | -100% | -81% | 9 min |
| Ligue Magnus Game | ✘ | 52 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Polish Hockey Game | ✘ | 51 | 0 | 4% | 2% | -100% | -93% | 7 min |
| Austria BSL Game | ✘ | 50 | 0 | 6% | 4% | -100% | -90% | 9 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Australian A League Game | ✘ | 50 | 0 | 10% | 4% | -100% | -83% | 11 min |
| German Women's Bundesliga Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 22 min |
| Turkey BSL Game | ✘ | 49 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Eredivisie Vrouwen Game | ✘ | 48 | 0 | 4% | 4% | -100% | -93% | 8 min |
| KNVB Cup Game | ✘ | 47 | 0 | 17% | 11% | -100% | -70% | 13 min |
| Russia VTB United Game | ✘ | 45 | 0 | 4% | 0% | -100% | -92% | 16 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| BNXT League Game | ✘ | 45 | 0 | 4% | 2% | -100% | -92% | 10 min |
| Slovakia SBL Game | ✘ | 43 | 0 | 2% | 0% | -100% | -96% | 15 min |
| England Super League Basketball Game | ✘ | 42 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| UAE Pro League | ✘ | 40 | 0 | 5% | 5% | -100% | -91% | 15 min |
| EFL Trophy Game | ✘ | 39 | 0 | 10% | 5% | -100% | -82% | 46 min |
| FIBA Champions League Game | ✘ | 39 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Croatia Premijer Liga Game | ✘ | 38 | 0 | 0% | 0% | -100% | -100% | 7 min |
| LKL Lithuania Game | ✘ | 37 | 0 | 3% | 0% | -100% | -95% | 10 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| South African Premiership Game | ✘ | 37 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Lithuania NKL Game | ✘ | 36 | 0 | 3% | 3% | -100% | -95% | 70 min |
| Slovenia 1. SKL Game | ✘ | 34 | 0 | 3% | 3% | -100% | -95% | 15 min |
| Slovakia Niké liga Game | ✘ | 33 | 0 | 9% | 3% | -100% | -84% | 16 min |
| Women's ODI Cricket Match | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 45 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Call of Duty Games | ✘ | 31 | 0 | 0% | 0% | -100% | -100% | 37 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| Men's Iceland Basketball Premier League Game | ✘ | 30 | 1 | 17% | 10% | +211% | -71% | 8 min |
| Malaysia Super League Game | ✘ | 30 | 0 | 7% | 0% | -100% | -88% | 9 min |
| Liga Portugal 2 Game | ✘ | 30 | 0 | 10% | 7% | -100% | -83% | 14 min |
| Japan B.League One Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 378 min |
| EuroLeague (W) Game | ✘ | 26 | 0 | 8% | 0% | -100% | -87% | 17 min |
| Belgium Challenger Pro League Game | ✘ | 25 | 1 | 8% | 4% | +273% | -86% | 7 min |
| Mexican Pacific League | ✘ | 24 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| Ukrainian Premier League Game | ✘ | 22 | 0 | 5% | 0% | -100% | -92% | 11 min |
| Dominican Winter League (LIDOM) | ✘ | 22 | 0 | 0% | 0% | -100% | -100% | 52 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Israel Super League Game | ✘ | 21 | 0 | 5% | 5% | -100% | -92% | 5 min |
| Venezuelan Winter League (LVBP) | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 50 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| USL Super League Women Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 7 min |
| Bulgaria First League Game | ✘ | 19 | 0 | 11% | 11% | -100% | -82% | 7 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Philippines PBA Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 12 min |
| Women's Bundesliga Basketball Game | ✘ | 18 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| Ukraine SuperLeague Game | ✘ | 16 | 0 | 6% | 0% | -100% | -89% | 12 min |
| EFL Cup Game | ✘ | 16 | 0 | 19% | 0% | -100% | -68% | 15 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| Scottish Championship Game | ✘ | 16 | 0 | 12% | 12% | -100% | -78% | 24 min |
| RAF Match Result | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 2815 min |
| GBL Basketball Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 10 min |
| NBL Australia (W) Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Poland PLK Game | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 48 min |
| Australia A League Women Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 5 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Portugal LPB Game | ✘ | 12 | 0 | 8% | 8% | -100% | -86% | 8 min |
| T10 Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 13 min |
| United Rugby Championship Match | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Serbia KLS Game | ✘ | 11 | 0 | 9% | 9% | -100% | -84% | 6 min |
| Uruguay LUB Basketball Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 8 min |
| China CBA (W) Game | ✘ | 11 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Israel National League Game | ✘ | 11 | 1 | 18% | 9% | +748% | -68% | 14 min |
| Turkey TBL Game | ✘ | 11 | 0 | 27% | 18% | -100% | -53% | 22 min |
| Italy Serie A (W) Game | ✘ | 11 | 0 | 9% | 0% | -100% | -84% | 8 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Scottish Women Premier League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 8 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Latvian-Estonian Basketball League Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Korea KBL (W) Game | ✘ | 9 | 0 | 0% | 0% | -100% | -100% | 14 min |
| PREM Rugby Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Copa do Brasil Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 17 min |
| Liga MX Women Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 12 min |
| Romania Division A Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| France National Division 1 Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIDE World Chess Championship Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 109 min |
| Puerto Rico BSN (W) Game | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Bosnia Division I Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 166 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Australian Baseball League (ABL) | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 27 min |
| Womens TGL Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 51 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| France Top 14 Rugby Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 25 min |
| Hungary NB I. A Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 9 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| England Women League Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 75 min |
| Colombian Winter League (LPB) | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 13 min |
| FA Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 18 min |
| Denmark Basketligaen Game | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 38 min |
| Women's PPL Match | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 17 min |
| National Lacrosse League Game | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 105 min |
| Club Friendlies | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 12 min |
| USL Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2 min |
| National League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 122 min |
| US Open Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 52 min |
| Premier League Cup Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 17 min |
| UEFA Women Europa Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 13 min |
| Argentina Super Cup Game | ✘ | 2 | 0 | 50% | 0% | -100% | -13% | 16 min |
| Argentina Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 24 min |
| USL League One Game | ✘ | 2 | 0 | 50% | 50% | -100% | -13% | 12 min |
| Peru League Cup Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 87 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| Men's Test Cricket Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 2598 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Europe Adriatic League 2 Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Georgia Superleague Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 94 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1613 | 4% | 1% | 0% | -94% |
| 5–15 min | 1016 | 17% | 8% | 1% | -71% |
| 15–30 min | 712 | 24% | 12% | 0% | -58% |
| 30–60 min | 569 | 20% | 12% | 1% | -66% |
| Over 60 min | 577 | 22% | 10% | 0% | -62% |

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
| 12-05 02:05 | eSoccer Game | Everton (Dzen) | ✘ | — | — | In play | — |
| 12-05 02:05 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 12-05 02:02 | College Hockey Game | Massachusetts Lowell | ✘ | — | — | In play | — |
| 12-05 02:02 | eBasketball Game | Dallas Mavericks (Clyde) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 02:02 | Women's College Basketball Game | North Florida | ✘ | — | — | In play | — |
| 12-05 02:00 | National Lacrosse League Game | Calgary Roughnecks | ✘ | — | — | In play | — |
| 12-05 02:00 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 02:00 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:59 | Padel Match | Houston Volts | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:59 | eSoccer Game | Flamengo (Rendeto) | ✘ | — | — | In play | — |
| 12-05 01:59 | Call of Duty Games | Gentle Green | ✘ | — | — | In play | — |
| 12-05 01:59 | eSoccer Game | Universitario (Nate) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:57 | Men's College Basketball Game | Merrimack | ✘ | — | — | In play | — |
| 12-05 01:57 | Men's College Basketball Game | Kansas St. | ✘ | — | — | In play | — |
| 12-05 01:57 | USL Super League Women Game | Carolina Ascent FC Women | ✘ | — | — | In play | — |
| 12-05 01:57 | Venezuelan Winter League (LVBP) | Tiburones De La Guaira | ✘ | — | — | In play | — |
| 12-05 01:53 | Women's College Basketball Game | Lindenwood | ✘ | — | — | In play | — |
| 12-05 01:53 | Women's College Basketball Game | Prairie View A&M | ✘ | — | — | In play | — |
| 12-05 01:52 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:51 | Women's College Volleyball Match | Miami Florida | ✘ | — | — | In play | — |
| 12-05 01:51 | eSoccer Game | Sevilla FC (Dzen) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:51 | Men's College Basketball Game | Canisius | ✘ | — | — | In play | — |
| 12-05 01:49 | Women's College Basketball Game | Hampton | ✘ | — | — | In play | — |
| 12-05 01:49 | eFootball Game | Cincinnati (Dexy) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-05 01:49 | USL Super League Women Game | Lexington SC Women | ✘ | — | — | In play | — |
| 12-05 01:48 | Men's College Basketball Game | Marist | ✘ | — | — | In play | — |
| 12-05 01:48 | Men's College Basketball Game | UConn | ✔ | 10:21 - 2nd · CONN 46 - ILL 64 | — | In play | — |
| 12-05 01:48 | Women's College Basketball Game | Seton Hall | ✘ | — | — | In play | — |
| 12-05 01:46 | Women's College Volleyball Match | Marquette | ✘ | — | — | In play | — |
| 12-05 01:45 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet

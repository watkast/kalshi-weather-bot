# 1¢ Study

*Updated Thu Dec 17, 3:00 PM MT. Paper money: each bet buys 14 contracts at 1¢ (14¢ + 1¢ fee). Prices come from Kalshi's own trade records and minute-by-minute bid/ask.*

[← Back to all bots](README.md)

## Current strategy

🔴 **Sit out.** No rule has made money yet, so if we turned it on now it would not buy anything.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| ESPN win probability ≥ 5%, hold to the end | 100 finished bets | 1% | -$1.00 | -7% | -1.00¢ | $6.50 / -$7.50 |

*Expect about **1 buys a day**, roughly **$0.20/day** at risk; max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| ESPN win probability ≥ 5%, sell at 50¢ | 100 | -$8.25 | -55% |
| ESPN win probability ≥ 5%, sell at 25¢ | 100 | -$8.38 | -56% |
| ESPN win probability ≥ 2%, hold to the end | 251 | -$9.65 | -26% |

</details>

*Re-picked automatically from the latest data every refresh. Rules only use what's knowable at the moment of buying (league, price, model reading), not hindsight like how the game ended.*

## Headline (verified live bets)

| 1¢ moments (all leagues) | Finished (verified) | Came back & won | Break-even win rate | Hold-to-end P&L | Best exit so far |
|---|---|---|---|---|---|
| 93673 | 4972 | 24 (0%) | 1.1% | -$409.80 (-55%) | Hold to the end: -$409.80 (-55%) |

*In play right now: 45. Verified = ESPN confirmed the game was still being played when we bought. Unverified leagues are shown separately below.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **ESPN win probability:** ESPN's live in-game win-probability model (NFL, NBA, WNBA, college football & basketball)

*Readings start with the next watch session (about 10:30 PM MT, Sep 27). Leagues ESPN doesn't model show no reading.*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| ESPN win probability | 1351 | 2.7% | 0.3% (4) | -160% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 1351 | 4 | -72% | -71% | -70% | -71% |
| ESPN win probability ≥ 2% | 251 | 2 | -26% | -61% | -59% | -62% |
| ESPN win probability ≥ 5% | 100 | 1 | -7% | -84% | -87% | -87% |
| ESPN win probability ≥ 10% | 66 | 1 | +41% | -84% | -84% | -87% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](study/charts/bounce.png)

## How high did the price bounce?

*Share of bets where someone later bid at least this much before the game ended.*

| Group | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Verified | 4972 | 14% | 10% | 7% | 3% | 1% | 1% |
| Unverified | 88656 | 4% | 3% | 2% | 1% | 0% | 0% |

## Exit strategies

*Sell the first time the bid reaches the target (after Kalshi's selling fee); if it never does, hold to the end. Based on the best bid each minute, assuming a 14-contract sale would fill.*

| Strategy | Hits | Hit rate | P&L | Return |
|---|---|---|---|---|
| Hold to the end | 24 | 0% | -$409.80 | -55% |
| Sell at 2¢ | 705 | 14% | -$562.50 | -75% |
| Sell at 3¢ | 500 | 10% | -$550.80 | -74% |
| Sell at 5¢ | 330 | 7% | -$531.30 | -71% |
| Sell at 10¢ | 149 | 3% | -$550.61 | -74% |
| Sell at 25¢ | 57 | 1% | -$557.13 | -75% |
| Sell at 50¢ | 41 | 1% | -$469.05 | -63% |

![Exit strategies](study/charts/exits.png)

## By league

| League | Verified | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ return | Typical time left |
|---|---|---|---|---|---|---|---|---|
| eSoccer Game | ✘ | 46004 | 51 | 1% | 1% | -90% | -97% | 3 min |
| Russia Liga Pro Match | ✘ | 5163 | 0 | 2% | 1% | -100% | -97% | 4 min |
| eBasketball Game | ✘ | 4570 | 12 | 5% | 3% | -75% | -89% | 3 min |
| ITF Women's Match | ✘ | 2277 | 8 | 13% | 6% | -67% | -77% | 4 min |
| Counter-Strike 2 Game | ✘ | 2271 | 4 | 6% | 3% | -84% | -90% | 12 min |
| ITF Men's Match | ✘ | 2171 | 5 | 14% | 6% | -79% | -76% | 5 min |
| Challenger ATP  | ✘ | 1524 | 6 | 13% | 5% | -63% | -78% | 5 min |
| Men's College Basketball Game | partly | 1468 | 6 | 20% | 9% | -62% | -66% | 24 min |
| Women's College Basketball Game | partly | 1368 | 5 | 14% | 6% | -66% | -76% | 29 min |
| TT Elite Series Match | ✘ | 1304 | 0 | 1% | 1% | -100% | -98% | 5 min |
| eFootball Game | ✘ | 1297 | 3 | 3% | 2% | -78% | -95% | 2 min |
| College Football Game | partly | 796 | 5 | 11% | 5% | -41% | -81% | 23 min |
| Darts Match | ✘ | 576 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Dota 2 Game | ✘ | 560 | 1 | 1% | 1% | -83% | -98% | 31 min |
| Serie C Game | ✘ | 555 | 2 | 5% | 3% | -66% | -91% | 8 min |
| Men's T20 Cricket Match | ✘ | 521 | 2 | 15% | 7% | -64% | -75% | 27 min |
| Women's College Volleyball Match | ✘ | 495 | 2 | 3% | 2% | -62% | -94% | 63 min |
| NHL Game | ✔ | 450 | 4 | 14% | 8% | -17% | -75% | 5 min |
| AHL Game | ✘ | 390 | 0 | 4% | 2% | -100% | -93% | 6 min |
| College Hockey Game | ✘ | 365 | 0 | 1% | 0% | -100% | -99% | 18 min |
| NBA Game | partly | 365 | 0 | 19% | 7% | -100% | -67% | 11 min |
| Challenger WTA | ✘ | 346 | 1 | 13% | 4% | -73% | -77% | 9 min |
| TT Star Series Match | ✘ | 320 | 1 | 2% | 2% | -71% | -97% | 5 min |
| Valorant game winner | ✘ | 310 | 0 | 4% | 3% | -100% | -93% | 23 min |
| Major League Soccer Game | partly | 254 | 1 | 10% | 5% | -63% | -82% | 8 min |
| ITF Women's Singles Match | ✘ | 251 | 2 | 17% | 9% | -26% | -71% | 10 min |
| EFL Championship Game | ✔ | 248 | 1 | 10% | 6% | -62% | -83% | 8 min |
| Japan J2 League Game | ✘ | 234 | 1 | 12% | 5% | -60% | -79% | 8 min |
| ITF Men's Singles Match | ✘ | 234 | 0 | 17% | 6% | -100% | -71% | 8 min |
| English National League Game | ✘ | 224 | 1 | 8% | 5% | -58% | -87% | 10 min |
| KHL Game | ✘ | 218 | 0 | 3% | 1% | -100% | -94% | 6 min |
| UEFA Nations League Game | ✔ | 215 | 0 | 13% | 7% | -100% | -78% | 10 min |
| Liga DIMAYOR Game | ✘ | 207 | 1 | 10% | 3% | -55% | -83% | 8 min |
| WTA Tennis Match | ✘ | 203 | 0 | 13% | 3% | -100% | -77% | 5 min |
| Women's T20 Match | ✘ | 202 | 0 | 15% | 7% | -100% | -73% | 28 min |
| Argentina Primera Division Game | ✘ | 197 | 2 | 16% | 8% | -5% | -73% | 9 min |
| LaLiga 2 Game | partly | 189 | 1 | 18% | 8% | -51% | -69% | 9 min |
| Japan J League Game | ✘ | 186 | 2 | 16% | 6% | +0% | -73% | 10 min |
| EFL League One Game | ✔ | 185 | 1 | 9% | 2% | -50% | -84% | 9 min |
| Serie B Game | ✘ | 184 | 0 | 11% | 5% | -100% | -80% | 10 min |
| Ettan Game | ✘ | 177 | 0 | 5% | 1% | -100% | -92% | 10 min |
| Argentine Nacional B Game | ✘ | 173 | 0 | 9% | 5% | -100% | -85% | 8 min |
| League of Legends Game | ✘ | 172 | 0 | 7% | 2% | -100% | -88% | 12 min |
| Brasileiro Serie B Game | ✘ | 170 | 1 | 8% | 3% | -45% | -87% | 10 min |
| German 3. Liga Game | ✘ | 169 | 0 | 10% | 5% | -100% | -83% | 11 min |
| Brasileiro Serie A Game | partly | 168 | 1 | 12% | 6% | -44% | -79% | 9 min |
| Eerste Divisie Game | ✘ | 162 | 0 | 10% | 5% | -100% | -83% | 12 min |
| Liiga Game | ✘ | 160 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Serie A Game | ✔ | 159 | 0 | 11% | 6% | -100% | -81% | 12 min |
| CONCACAF Nations League Game | partly | 156 | 2 | 20% | 8% | +20% | -66% | 20 min |
| ATP Tennis Match | ✘ | 155 | 0 | 15% | 6% | -100% | -73% | 4 min |
| English Premier League Game | ✔ | 153 | 2 | 13% | 8% | +22% | -77% | 9 min |
| Tweede Divisie Game | ✘ | 148 | 0 | 1% | 1% | -100% | -98% | 8 min |
| UEFA Champions League Game | partly | 147 | 2 | 13% | 5% | +27% | -78% | 8 min |
| Liga MX Game | ✔ | 146 | 0 | 15% | 7% | -100% | -74% | 6 min |
| Overwatch Game | ✘ | 146 | 0 | 2% | 1% | -100% | -96% | 6 min |
| Japan B League Game | ✘ | 146 | 1 | 8% | 2% | -36% | -86% | 13 min |
| Indonesia Super League Game | ✘ | 145 | 1 | 13% | 8% | -36% | -77% | 12 min |
| La Liga Game | ✔ | 141 | 0 | 16% | 9% | -100% | -72% | 8 min |
| National League Game | ✘ | 139 | 1 | 1% | 1% | -33% | -99% | 6 min |
| TFF 1. Lig Game | ✘ | 137 | 0 | 10% | 5% | -100% | -82% | 12 min |
| Men's ODI Cricket Match | ✘ | 136 | 3 | 18% | 7% | +106% | -69% | 56 min |
| ELH Game | ✘ | 135 | 0 | 1% | 1% | -100% | -99% | 5 min |
| Bundesliga Game | ✔ | 134 | 1 | 15% | 7% | -30% | -74% | 9 min |
| Polish Ekstraklasa Game | ✘ | 133 | 0 | 12% | 5% | -100% | -79% | 12 min |
| NFL Game | ✔ | 129 | 2 | 18% | 7% | +45% | -69% | 9 min |
| UEFA Conference League Game | partly | 127 | 0 | 13% | 8% | -100% | -78% | 14 min |
| Peru Liga 1 Game | ✘ | 124 | 0 | 15% | 6% | -100% | -75% | 14 min |
| DEL Game | ✘ | 124 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Italy Serie A2 Game | ✘ | 124 | 1 | 2% | 1% | -25% | -97% | 6 min |
| EuroCup Basketball Game | ✘ | 123 | 0 | 7% | 5% | -100% | -89% | 11 min |
| R6 Game | ✘ | 121 | 1 | 10% | 4% | -23% | -83% | 8 min |
| USL Championship Game | partly | 120 | 0 | 11% | 4% | -100% | -81% | 5 min |
| Czech First League Game | ✘ | 120 | 0 | 10% | 2% | -100% | -83% | 12 min |
| Turkish Super Lig Game | ✘ | 120 | 0 | 19% | 6% | -100% | -67% | 15 min |
| ATP Challenger Singles Match  | ✘ | 120 | 0 | 9% | 3% | -100% | -84% | 7 min |
| Ligue 1 Game | ✔ | 119 | 1 | 16% | 8% | -22% | -72% | 8 min |
| Bundesliga 2 Game | ✔ | 118 | 1 | 14% | 8% | -21% | -75% | 9 min |
| Eliteserien Game | ✘ | 117 | 0 | 15% | 4% | -100% | -73% | 16 min |
| Eredivisie Game | ✔ | 116 | 1 | 11% | 7% | -20% | -81% | 5 min |
| Liga Leumit Game | ✘ | 114 | 0 | 4% | 3% | -100% | -92% | 17 min |
| SHL Game | ✘ | 114 | 0 | 3% | 2% | -100% | -95% | 6 min |
| Ligue 2 Game | ✘ | 114 | 0 | 8% | 4% | -100% | -86% | 11 min |
| Bolivia Premier Division Game | ✘ | 114 | 0 | 7% | 2% | -100% | -88% | 11 min |
| AFC Champions League Game | ✘ | 113 | 1 | 12% | 5% | -17% | -79% | 14 min |
| Euroleague Game | ✘ | 112 | 0 | 20% | 6% | -100% | -66% | 12 min |
| Saudi Pro League Game | ✘ | 112 | 3 | 16% | 11% | +150% | -72% | 13 min |
| Chile Liga de Primera Game | ✘ | 111 | 0 | 15% | 5% | -100% | -73% | 13 min |
| International Friendly Game | partly | 110 | 1 | 15% | 5% | -15% | -73% | 17 min |
| AFCON Game Winner | ✘ | 109 | 1 | 17% | 6% | -14% | -71% | 20 min |
| Chinese Basketball Association Game  | ✘ | 109 | 0 | 9% | 3% | -100% | -84% | 10 min |
| Allsvenskan Game | ✘ | 109 | 1 | 12% | 6% | -14% | -79% | 12 min |
| Ecuador Liga Pro Game | ✘ | 109 | 0 | 10% | 4% | -100% | -83% | 11 min |
| Korea K-League 2 Game | ✘ | 104 | 0 | 10% | 5% | -100% | -83% | 9 min |
| UEFA Europa League Game | partly | 104 | 1 | 15% | 8% | -10% | -73% | 12 min |
| APF Division de Honor Game | ✘ | 103 | 0 | 17% | 5% | -100% | -70% | 12 min |
| Liga Expansion Game | ✘ | 103 | 0 | 7% | 3% | -100% | -88% | 13 min |
| Super League Greece Game | ✘ | 103 | 0 | 15% | 5% | -100% | -75% | 15 min |
| Copa Del Rey Game | ✘ | 101 | 0 | 6% | 5% | -100% | -90% | 39 min |
| Slovakian 2. Liga Game | ✘ | 100 | 0 | 5% | 4% | -100% | -91% | 44 min |
| Liga Portugal Game | ✘ | 99 | 0 | 10% | 3% | -100% | -82% | 13 min |
| Romanian Liga I Game | ✘ | 99 | 1 | 9% | 3% | -6% | -84% | 15 min |
| Uruguay Primera Division Game | ✘ | 98 | 0 | 12% | 6% | -100% | -79% | 10 min |
| Belgian Pro League Game | ✘ | 97 | 0 | 13% | 4% | -100% | -77% | 17 min |
| Scottish Premiership Game | ✘ | 97 | 0 | 8% | 1% | -100% | -86% | 13 min |
| Serbian SuperLiga Game | ✘ | 97 | 0 | 7% | 2% | -100% | -87% | 16 min |
| FIBA Europe Cup Game | ✘ | 95 | 0 | 6% | 3% | -100% | -89% | 11 min |
| LNB Elite 2 Game | ✘ | 94 | 0 | 2% | 1% | -100% | -96% | 7 min |
| Thai League 1 Game | ✘ | 92 | 0 | 12% | 5% | -100% | -79% | 15 min |
| Israeli Premier League Game | ✘ | 92 | 0 | 7% | 2% | -100% | -89% | 13 min |
| China League 1 Game | ✘ | 89 | 0 | 9% | 4% | -100% | -84% | 12 min |
| Mobile Legends Bang Bang Game | ✘ | 89 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Korea K League Game | ✘ | 88 | 1 | 14% | 6% | +6% | -76% | 9 min |
| Brazil NBB Basketball Game | ✘ | 88 | 0 | 7% | 3% | -100% | -88% | 18 min |
| EFL League Two Game | ✔ | 87 | 0 | 9% | 5% | -100% | -84% | 7 min |
| Spanish Liga F Game | ✘ | 86 | 0 | 13% | 7% | -100% | -78% | 14 min |
| Vietnam V-League 1 Game | ✘ | 85 | 1 | 5% | 2% | +10% | -92% | 11 min |
| England Women's Super League Game | ✘ | 82 | 0 | 15% | 7% | -100% | -75% | 21 min |
| NWSL Game | ✔ | 81 | 0 | 6% | 1% | -100% | -89% | 7 min |
| Serie A Femminile Game | ✘ | 81 | 1 | 7% | 4% | +15% | -87% | 15 min |
| Czech National Football League Game | ✘ | 81 | 0 | 14% | 7% | -100% | -76% | 11 min |
| Taca de Portugal Game | ✘ | 80 | 0 | 16% | 6% | -100% | -72% | 15 min |
| Coupe de France Game | ✘ | 78 | 0 | 3% | 3% | -100% | -96% | 105 min |
| Danish Superliga Game | ✘ | 77 | 0 | 8% | 5% | -100% | -86% | 13 min |
| Swiss Super League Game | ✘ | 77 | 1 | 9% | 4% | +21% | -84% | 8 min |
| Hungarian NB I Game | ✘ | 76 | 0 | 11% | 5% | -100% | -82% | 9 min |
| Finland Korisliiga Game | ✘ | 75 | 1 | 5% | 3% | +24% | -91% | 10 min |
| Adriatic ABA Game | ✘ | 74 | 1 | 8% | 4% | +26% | -86% | 9 min |
| Egyptian Premier League Game | ✘ | 73 | 0 | 15% | 8% | -100% | -74% | 9 min |
| Spain Liga ACB Game | ✘ | 72 | 0 | 7% | 3% | -100% | -88% | 14 min |
| FIFA Women's Game | ✘ | 72 | 1 | 12% | 7% | +30% | -78% | 43 min |
| Croatia HNL Game | ✘ | 72 | 1 | 8% | 4% | +30% | -86% | 14 min |
| Indian Super League Game | ✘ | 72 | 0 | 14% | 6% | -100% | -76% | 11 min |
| LNB Elite Game | ✘ | 69 | 1 | 4% | 1% | +35% | -92% | 9 min |
| Liga Nacional de Basquetbol Game | ✘ | 69 | 0 | 1% | 0% | -100% | -97% | 8 min |
| Qatar Stars League | ✘ | 69 | 0 | 14% | 9% | -100% | -75% | 10 min |
| LNBP Basketball Game | ✘ | 68 | 0 | 10% | 3% | -100% | -82% | 12 min |
| Bundesliga Basketball Game | ✘ | 68 | 0 | 6% | 3% | -100% | -90% | 13 min |
| Korea KBL Game | ✘ | 68 | 0 | 1% | 1% | -100% | -97% | 5 min |
| Austrian Bundesliga Game | ✘ | 68 | 0 | 10% | 4% | -100% | -82% | 13 min |
| Australia NBL Game | ✘ | 67 | 0 | 6% | 4% | -100% | -90% | 11 min |
| Czech NBL Game | ✘ | 67 | 0 | 3% | 1% | -100% | -95% | 16 min |
| Italy Serie A Game | ✘ | 67 | 0 | 3% | 1% | -100% | -95% | 8 min |
| Slovenian Prva Liga Game | ✘ | 67 | 0 | 9% | 1% | -100% | -84% | 12 min |
| Champions League Women's Game | partly | 66 | 1 | 20% | 9% | +41% | -66% | 36 min |
| French Women's Première Ligue Game | ✘ | 65 | 0 | 11% | 8% | -100% | -81% | 14 min |
| Venezuela Liga FUTVE game | ✘ | 64 | 0 | 19% | 11% | -100% | -68% | 8 min |
| Sweden SBL Game | ✘ | 62 | 0 | 5% | 5% | -100% | -92% | 14 min |
| Chinese Super League Game | ✘ | 62 | 1 | 11% | 6% | +51% | -80% | 19 min |
| Australian A League Game | ✘ | 61 | 1 | 13% | 7% | +53% | -77% | 10 min |
| Lithuania NKL Game | ✘ | 58 | 0 | 3% | 2% | -100% | -94% | 72 min |
| KBO Game | ✘ | 57 | 0 | 11% | 5% | -100% | -82% | 6 min |
| Turkey BSL Game | ✘ | 57 | 0 | 5% | 4% | -100% | -91% | 11 min |
| Mexican Pacific League | ✘ | 57 | 0 | 0% | 0% | -100% | -100% | 3 min |
| Polish Hockey Game | ✘ | 56 | 0 | 4% | 2% | -100% | -94% | 7 min |
| Japan B.League One Game | ✘ | 56 | 0 | 5% | 4% | -100% | -91% | 381 min |
| Austria BSL Game | ✘ | 55 | 0 | 5% | 4% | -100% | -91% | 10 min |
| KNVB Cup Game | ✘ | 55 | 0 | 18% | 13% | -100% | -68% | 15 min |
| Ligue Magnus Game | ✘ | 53 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Russia VTB United Game | ✘ | 52 | 0 | 6% | 2% | -100% | -90% | 16 min |
| EFL Trophy Game | ✘ | 51 | 0 | 10% | 4% | -100% | -83% | 43 min |
| BNXT League Game | ✘ | 51 | 0 | 6% | 2% | -100% | -90% | 10 min |
| Slovakia Niké liga Game | ✘ | 51 | 0 | 8% | 4% | -100% | -86% | 15 min |
| Rugby French 14 Match | ✘ | 50 | 0 | 0% | 0% | -100% | -100% | 8 min |
| German Women's Bundesliga Game | ✘ | 50 | 0 | 6% | 2% | -100% | -90% | 22 min |
| Slovakia SBL Game | ✘ | 48 | 0 | 2% | 0% | -100% | -96% | 14 min |
| Eredivisie Vrouwen Game | ✘ | 48 | 0 | 4% | 4% | -100% | -93% | 8 min |
| South African Premiership Game | ✘ | 48 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIBA Champions League Game | ✘ | 46 | 0 | 2% | 2% | -100% | -96% | 10 min |
| Call of Duty Games | ✘ | 46 | 0 | 0% | 0% | -100% | -100% | 35 min |
| England Super League Basketball Game | ✘ | 45 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Latvian Virsliga Game | ✘ | 45 | 0 | 16% | 7% | -100% | -73% | 22 min |
| UAE Pro League | ✘ | 45 | 0 | 4% | 4% | -100% | -92% | 15 min |
| LKL Lithuania Game | ✘ | 44 | 0 | 2% | 0% | -100% | -96% | 10 min |
| Venezuelan Winter League (LVBP) | ✘ | 42 | 0 | 0% | 0% | -100% | -100% | 51 min |
| Croatia Premijer Liga Game | ✘ | 41 | 0 | 0% | 0% | -100% | -100% | 8 min |
| Women's ODI Cricket Match | ✘ | 40 | 0 | 15% | 5% | -100% | -74% | 45 min |
| Canadian Premier League | ✘ | 40 | 1 | 15% | 12% | +133% | -74% | 17 min |
| Faroe Islands Premier League Game | ✘ | 40 | 0 | 2% | 0% | -100% | -96% | 31 min |
| Liga Portugal 2 Game | ✘ | 40 | 0 | 8% | 5% | -100% | -87% | 11 min |
| Belgium Challenger Pro League Game | ✘ | 40 | 2 | 12% | 8% | +367% | -78% | 9 min |
| FA Cup Game | ✘ | 38 | 0 | 18% | 11% | -100% | -68% | 34 min |
| Slovenia 1. SKL Game | ✘ | 37 | 0 | 3% | 3% | -100% | -95% | 15 min |
| Singapore Premier League Game | ✘ | 37 | 0 | 11% | 3% | -100% | -81% | 20 min |
| Japan NPB Game | ✘ | 36 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Malaysia Super League Game | ✘ | 36 | 0 | 6% | 0% | -100% | -90% | 9 min |
| Men's Iceland Basketball Premier League Game | ✘ | 34 | 1 | 15% | 9% | +175% | -75% | 9 min |
| Dominican Winter League (LIDOM) | ✘ | 33 | 0 | 0% | 0% | -100% | -100% | 51 min |
| EuroLeague (W) Game | ✘ | 32 | 0 | 6% | 0% | -100% | -89% | 24 min |
| DFB Pokal Game | ✘ | 32 | 0 | 16% | 6% | -100% | -73% | 18 min |
| Scottish Championship Game | ✘ | 32 | 0 | 9% | 6% | -100% | -84% | 23 min |
| Ukrainian Premier League Game | ✘ | 31 | 0 | 3% | 0% | -100% | -94% | 14 min |
| EuroBasket (W) Game | ✘ | 31 | 0 | 10% | 0% | -100% | -83% | 11 min |
| Slovakian Cup Game | ✘ | 30 | 0 | 7% | 3% | -100% | -88% | 16 min |
| T10 Match | ✘ | 30 | 0 | 10% | 7% | -100% | -83% | 11 min |
| Bulgaria First League Game | ✘ | 28 | 0 | 14% | 11% | -100% | -75% | 10 min |
| Israel Super League Game | ✘ | 27 | 0 | 11% | 11% | -100% | -81% | 9 min |
| GBL Basketball Game | ✘ | 25 | 0 | 4% | 0% | -100% | -93% | 13 min |
| Puerto Rican Winter League (LBPRC) | ✘ | 25 | 1 | 4% | 4% | +273% | -93% | 48 min |
| Turkey TBL Game | ✘ | 24 | 0 | 12% | 8% | -100% | -78% | 15 min |
| NBL Australia (W) Game | ✘ | 23 | 0 | 0% | 0% | -100% | -100% | 16 min |
| Professional Baseball Game | partly | 22 | 0 | 14% | 9% | -100% | -76% | 2 min |
| EFL Cup Game | ✘ | 22 | 0 | 18% | 0% | -100% | -68% | 17 min |
| USL Super League Women Game | ✘ | 22 | 0 | 9% | 5% | -100% | -84% | 8 min |
| Poland PLK Game | ✘ | 22 | 0 | 0% | 0% | -100% | -100% | 16 min |
| AFC Champions League Two Game | ✘ | 22 | 0 | 14% | 5% | -100% | -76% | 14 min |
| FIBA Game | ✘ | 22 | 0 | 14% | 9% | -100% | -76% | 16 min |
| Finnish Ykkosliiga Game | ✘ | 21 | 1 | 10% | 5% | +344% | -83% | 6 min |
| Colombia LBP Basketball Game | ✘ | 21 | 0 | 0% | 0% | -100% | -100% | 15 min |
| Portugal LPB Game | ✘ | 21 | 0 | 5% | 5% | -100% | -92% | 22 min |
| CFL Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 8 min |
| Women's Bundesliga Basketball Game | ✘ | 20 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Australia A League Women Game | ✘ | 20 | 0 | 5% | 0% | -100% | -91% | 5 min |
| Philippines PBA Game | ✘ | 19 | 0 | 5% | 0% | -100% | -91% | 11 min |
| Latvian-Estonian Basketball League Game | ✘ | 19 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Women's Pro Basketball Game | ✔ | 18 | 0 | 22% | 6% | -100% | -61% | 6 min |
| Powerslap Match Winner | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 6 min |
| Ukraine SuperLeague Game | ✘ | 18 | 0 | 6% | 0% | -100% | -90% | 12 min |
| England Women League Cup Game | ✘ | 18 | 0 | 6% | 6% | -100% | -90% | 60 min |
| Bare Knuckle Fight Match | ✘ | 17 | 0 | 12% | 0% | -100% | -80% | 23 min |
| Brasileiro Serie C Game | ✘ | 16 | 0 | 19% | 12% | -100% | -68% | 5 min |
| Coppa Italia Lega Pro Game | ✘ | 16 | 0 | 6% | 6% | -100% | -89% | 9 min |
| RAF Match Result | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 2815 min |
| China CBA (W) Game | ✘ | 16 | 0 | 0% | 0% | -100% | -100% | 12 min |
| Greek Cup Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 12 min |
| Italy Serie A (W) Game | ✘ | 15 | 0 | 7% | 0% | -100% | -88% | 11 min |
| Australian Baseball League (ABL) | ✘ | 15 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Uruguay LUB Basketball Game | ✘ | 14 | 0 | 7% | 7% | -100% | -88% | 9 min |
| Scottish Women Premier League Game | ✘ | 14 | 0 | 7% | 0% | -100% | -88% | 10 min |
| Korea KBL (W) Game | ✘ | 14 | 0 | 0% | 0% | -100% | -100% | 14 min |
| Romania Division A Game | ✘ | 14 | 0 | 7% | 7% | -100% | -88% | 16 min |
| Colombian Winter League (LPB) | ✘ | 14 | 0 | 0% | 0% | -100% | -100% | 19 min |
| United Rugby Championship Match | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Champions League Hockey | ✘ | 12 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIDE World Chess Championship Match | ✘ | 12 | 0 | 8% | 0% | -100% | -86% | 100 min |
| WTA Challenger Singles Match | ✘ | 12 | 0 | 17% | 17% | -100% | -71% | 11 min |
| Serbia KLS Game | ✘ | 11 | 0 | 9% | 9% | -100% | -84% | 6 min |
| Israel National League Game | ✘ | 11 | 1 | 18% | 9% | +748% | -68% | 14 min |
| CONMEBOL Sudamericana Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 10 min |
| SAFF Championship Game | ✘ | 10 | 0 | 30% | 10% | -100% | -48% | 31 min |
| Slovenian Cup Game | ✘ | 10 | 0 | 10% | 10% | -100% | -83% | 20 min |
| France National Division 1 Game | ✘ | 10 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Rocket League Game | ✘ | 10 | 0 | 10% | 0% | -100% | -83% | 39 min |
| CONMEBOL Libertadores Game | ✘ | 9 | 0 | 33% | 0% | -100% | -42% | 11 min |
| Copa do Brasil Game | ✘ | 9 | 0 | 22% | 0% | -100% | -61% | 19 min |
| PREM Rugby Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Denmark Basketligaen Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 22 min |
| Hungary NB I. A Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 10 min |
| Liga MX Women Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 12 min |
| Puerto Rico BSN (W) Game | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Padel Match | ✘ | 8 | 0 | 0% | 0% | -100% | -100% | 2 min |
| Morocco Botola Pro Game | ✘ | 8 | 0 | 12% | 0% | -100% | -78% | 139 min |
| Womens TGL Match | ✘ | 7 | 0 | 0% | 0% | -100% | -100% | 51 min |
| Professional Football Game | ✔ | 6 | 0 | 17% | 0% | -100% | -71% | 6 min |
| Bosnia Division I Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 166 min |
| Japan J League Cup Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Davis Cup Match | ✘ | 6 | 0 | 33% | 0% | -100% | -42% | 11 min |
| National Lacrosse League Game | ✘ | 6 | 0 | 0% | 0% | -100% | -100% | 107 min |
| Men's Rugby Union Nations Championship Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 52 min |
| France Top 14 Rugby Match | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 25 min |
| Switzerland SBL Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 9 min |
| Women's Global Lacrosse Games Game | ✘ | 5 | 0 | 0% | 0% | -100% | -100% | 78 min |
| State Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 137 min |
| Scottish Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Paraguay Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| Serbian Cup Game | ✘ | 4 | 0 | 25% | 25% | -100% | -57% | 12 min |
| Women's PPL Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 16 min |
| ATP Singles Match | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 4 min |
| FIFA Intercontinental Cup Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 60 min |
| European North Basketball League Game | ✘ | 4 | 0 | 0% | 0% | -100% | -100% | 49 min |
| Men's Test Cricket Match | ✘ | 3 | 0 | 33% | 0% | -100% | -42% | 2766 min |
| Georgia Superleague Game | ✘ | 3 | 0 | 0% | 0% | -100% | -100% | 76 min |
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
| Europe Adriatic League 2 Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| Sweden Superettan Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 121 min |
| Liga Sudamericana Game | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 6 min |
| FIVB Women's Club World Championship Match | ✘ | 2 | 0 | 0% | 0% | -100% | -100% | 34 min |
| England Super League Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 5 min |
| Rugby NRL Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 7 min |
| Men's Global Lacrosse Games Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 208 min |
| European Professional Club Rugby Match | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 283 min |
| East Asia Super League Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 99 min |
| Bulgaria NBL Game | ✘ | 1 | 0 | 0% | 0% | -100% | -100% | 11 min |

## By time left when it hit 1¢

| Time left in game | Bets | ≥2¢ | ≥5¢ | Won | Sell@2¢ return |
|---|---|---|---|---|---|
| Under 5 min | 1767 | 4% | 1% | 0% | -93% |
| 5–15 min | 1112 | 16% | 8% | 1% | -72% |
| 15–30 min | 793 | 24% | 11% | 1% | -59% |
| 30–60 min | 624 | 20% | 12% | 1% | -65% |
| Over 60 min | 644 | 22% | 10% | 0% | -62% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 39 sec later |
| Time from 1¢ to its best bounce (bounced bets) | 5 min |
| Contracts traded at 1¢ after our buy (how much you could buy) | 0 |

![Price paths](study/charts/paths.png)

## Latest bets

*Times are UTC. Peak = best bid after our buy.*

| When | League | Pick | Verified | Situation at 1¢ | Peak | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12-17 21:58 | Euroleague Game | Valencia Basket | ✘ | — | — | In play | — |
| 12-17 21:58 | Women's College Basketball Game | Texas A&M | ✘ | — | — | In play | — |
| 12-17 21:58 | Counter-Strike 2 Game | jouluposti2005 | ✘ | — | — | In play | — |
| 12-17 21:57 | EFL League Two Game | Salford | ✔ | 90'+7' · SAL 1 - CAX 1 | — | In play | — |
| 12-17 21:55 | UEFA Conference League Game | Tie | ✔ | 90'+4' · IBE 0 - JABL 1 | — | In play | — |
| 12-17 21:55 | eSoccer Game | Estudiantes (Endrick) | ✘ | — | — | In play | — |
| 12-17 21:55 | eSoccer Game | Universitario (Vini) | ✘ | — | — | In play | — |
| 12-17 21:55 | UEFA Conference League Game | Tie | ✔ | 90'+3' · GET 2 - AJA 1 | — | In play | — |
| 12-17 21:55 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 12-17 21:55 | UEFA Conference League Game | Brighton | ✔ | 90'+5' · BHA 1 - PAO 1 | — | In play | — |
| 12-17 21:55 | UEFA Conference League Game | Panathinaikos | ✔ | 90'+5' · BHA 1 - PAO 1 | — | In play | — |
| 12-17 21:54 | eSoccer Game | Flamengo (Hector) | ✘ | — | — | In play | — |
| 12-17 21:54 | UEFA Conference League Game | Midtjylland | ✔ | 90'+3' · HAJ 0 - MID 0 | — | In play | — |
| 12-17 21:53 | UEFA Conference League Game | Aarhus | ✘ | — | — | In play | — |
| 12-17 21:53 | UEFA Conference League Game | IC Escaldes | ✘ | — | — | In play | — |
| 12-17 21:53 | UEFA Conference League Game | Hajduk | ✔ | 90'+3' · HAJ 0 - MID 0 | — | In play | — |
| 12-17 21:53 | UEFA Conference League Game | Tie | ✘ | — | — | In play | — |
| 12-17 21:52 | UEFA Conference League Game | Tie | ✔ | 90'+3' · KAI 0 - TWE 1 | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:52 | eSoccer Game | Olympique de Marseille (Annie) | ✘ | — | — | In play | — |
| 12-17 21:52 | eSoccer Game | Tie | ✘ | — | — | In play | — |
| 12-17 21:49 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:49 | eSoccer Game | Paris Saint-Germain (Millie) | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:49 | UEFA Conference League Game | Ajax | ✔ | 87' · GET 1 - AJA 1 | — | In play | — |
| 12-17 21:46 | eSoccer Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:46 | UEFA Conference League Game | Tie | ✘ | — | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:46 | UEFA Conference League Game | Tie | ✔ | 86' · HOM 1 - PAF 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:45 | UEFA Conference League Game | Tie | ✔ | 82' · SKBR 0 - GENT 2 | 1¢ | ❌ Lost | -$0.15 |
| 12-17 21:45 | EFL League Two Game | Crewe | ✔ | 85' · SAL 1 - CAX 0 | — | In play | — |
| 12-17 21:45 | UEFA Conference League Game | Pafos | ✔ | 86' · HOM 1 - PAF 0 | 0¢ | ❌ Lost | -$0.15 |
| 12-17 21:44 | UEFA Conference League Game | Trabzonspor | ✘ | — | — | In play | — |

## Raw data

- [study/bets.csv](study/bets.csv) — one row per bet with every metric
- `study/ticks/` — every Kalshi trade from the first 1¢ trade to the end, per bet
- `study/candles/` — minute-by-minute bid / ask / volume, per bet

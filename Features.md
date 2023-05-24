
All features used are generated using:

- [Starting Pitcher Statistics](#pitcher-statistics)
- [Team Batting Statistics](#batter-statistics)
- [Team Pitching Statistics](#pitcher-statistics)
- [Team General Statistics](#team-statistics)

## Pitcher Statistics

All the statistics used for pitcher are applied for both the starting pitcher in team, and also the entire team
pitching. Although, only starting pitcher features are found to be useful, and team pitching features are not.
As, we are doing a prediction model, only games before that particular game is used for generating below stats.

#### 1. <a href="https://en.wikipedia.org/wiki/Bases_on_balls_per_nine_innings_pitched" target="_blank">BB9</a>

BB9 - BB/9 or Bases on balls per nine innings pitched

![BB9](https://wikimedia.org/api/rest_v1/media/math/render/svg/f5b6848533d6f61b342f22852807121e3ba72707)

#### 2. <a href="https://en.wikipedia.org/wiki/Batters_faced" target="_blank">BFP</a>

Total Batters Faced (TBF) or Batters Facing Pitcher (BFP): opponent team's total plate appearances

#### 3. <a href="https://en.wikipedia.org/wiki/Component_ERA" target="_blank">CERA</a>

CERA – Component ERA: an estimate of a pitcher's ERA based upon the individual components of his
statistical line (K, H, 2B, 3B, HR, BB, HBP)

![CERA](https://wikimedia.org/api/rest_v1/media/math/render/svg/90209c1cbb46b9f7b4c394bd8632de4308425ed9)

#### 4. <a href="https://en.wikipedia.org/wiki/Defense_independent_pitching_statistics" target="_blank">FIP</a>

FIP – Fielding independent pitching: a metric, scaled to resemble an ERA, that focuses on events within the
pitcher's control – home runs, walks, and strikeouts – but also uses in its denominator the number of outs the
team gets (see IP), which is not entirely within the pitcher's control.

![FIP](https://wikimedia.org/api/rest_v1/media/math/render/svg/f1e191329c2186b86bd563a0c50a30d6b7e37177)

#### 5. <a href="https://en.wikipedia.org/wiki/Hits_per_nine_innings" target="_blank">HA9</a>

H/9 (or HA/9) – Hits allowed per 9 innings pitched: hits allowed times nine divided by innings pitched
(also known as H/9IP)

![HA9](https://wikimedia.org/api/rest_v1/media/math/render/svg/1a02a83ef130a1e00ea85b76ecca163ee84fec65)

#### 6. <a href="https://en.wikipedia.org/wiki/Home_runs_per_nine_innings" target="_blank">HRA9</a>

HR/9 (or HRA/9) – Home runs per nine innings: home runs allowed times nine divided by innings pitched
(also known as HR/9IP)

![HRA9](https://wikimedia.org/api/rest_v1/media/math/render/svg/437d0aeb49cdfbc653e4066ef025e0b4ff2dda6d)

#### 7. <a href="https://en.wikipedia.org/wiki/Innings_pitched" target="_blank">IP</a>

IP – Innings pitched: the number of outs a team gets while a pitcher is pitching divided by 3

#### 8. <a href="https://en.wikipedia.org/wiki/Strikeouts_per_nine_innings_pitched" target="_blank">SO9</a>

K/9 (or SO/9) – Strikeouts per 9 innings pitched: strikeouts times nine divided by innings pitched

![SO9](https://wikimedia.org/api/rest_v1/media/math/render/svg/c121d6e8aa361b84119cd4154c246cc1f715f2f8)

#### 9. <a href="https://en.wikipedia.org/wiki/Strikeout-to-walk_ratio" target="_blank">SWR</a>

K/BB (or SO/BB) – Strikeout-to-walk ratio: number of strikeouts divided by number of base on balls

![SWR](https://wikimedia.org/api/rest_v1/media/math/render/svg/84fb775c0233dd0682348ddec8347cff3c4798c5)

#### 10. <a href="https://en.wikipedia.org/wiki/Batting_average_against" target="_blank">OBA</a>

OBA (or BAA) – Opponents batting average: hits allowed divided by at-bats faced

![OBA](https://wikimedia.org/api/rest_v1/media/math/render/svg/70cab89fb97c16f11148b8fe76311fe098fffb09)

#### 11. <a href="https://en.wikipedia.org/wiki/Power_finesse_ratio" target="_blank">PFR</a>

PFR – Power finesse ratio: The sum of strikeouts and walks divided by innings pitched.

PFR = (Strike Outs + Walks)/Innings Pitched

#### 12. <a href="https://en.wikipedia.org/wiki/Walks_plus_hits_per_inning_pitched" target="_blank">WHIP</a>

WHIP – Walks and hits per inning pitched: average number of walks and hits allowed by the pitcher per inning

![WHIP](https://wikimedia.org/api/rest_v1/media/math/render/svg/2c7b9b30611211c0392c356b4f3a1dbecc670064)

#### 13. SOPP

Strike Out Percentage or SOPP is calculated as the strike outs divided by Pitches Thrown.

`SOPP = Strike Outs/Pitches Thrown`

#### 14. RAA

Average of Runs Allowed or RAA is calculated as the Runs Allowed per nine innings pitched.

Runs Allowed is calculated as ((Hits + Walks) x Total Bases) ÷ (At Bats + Walks)

`RAA = 9 * Runs Allowed/Innings Pitched`

As there is not enough data or methods to determine Earned Runs, This custom calculation was used instead.

## Batter Statistics

#### 1. <a href="https://en.wikipedia.org/wiki/Batting_average_(baseball)" target="_blank">AVG</a>

BA – Batting average (also abbreviated AVG): hits divided by at bats (H/AB)

![AVG](https://wikimedia.org/api/rest_v1/media/math/render/svg/b1a9a962a9a544aa68480dfacb4a5d4f63ff92c0)

#### 2. <a href="https://en.wikipedia.org/wiki/Batting_average_on_balls_in_play" target="_blank">BABIP </a>

BABIP – Batting average on balls in play: frequency at which a batter reaches a base after putting the
ball in the field of play. Also, a pitching category.

![BABIP](https://wikimedia.org/api/rest_v1/media/math/render/svg/becbd42dc45a0c77096f388ec84c0e3f66380922)

#### 3. <a href="https://en.wikipedia.org/wiki/On-base_percentage" target="_blank">OBP</a>

OBP – On-base percentage: times reached base (H + BB + HBP) divided by at bats plus walks plus hit by pitch plus sacrifice flies (AB + BB + HBP + SF)

![OBP](https://wikimedia.org/api/rest_v1/media/math/render/svg/d497b106820c509fa8baa93f3c42cc5087fb0fea)

#### 4. <a href="https://en.wikipedia.org/wiki/Slugging_percentage" target="_blank">SLG</a>

SLG – Slugging percentage: total bases achieved on hits divided by at-bats (TB/AB)

![SLG](https://wikimedia.org/api/rest_v1/media/math/render/svg/adcf1ebdff1be4abc34a5942513e051cdc4dd284)

#### 5. <a href="https://en.wikipedia.org/wiki/On-base_plus_slugging" target="_blank">OPS</a>

OPS – On-base plus slugging: on-base percentage plus slugging average

![OPS1](https://wikimedia.org/api/rest_v1/media/math/render/svg/d2f05248e44c0ea077112665a20de975cc625f8e)

![OPS2](https://wikimedia.org/api/rest_v1/media/math/render/svg/367a75a5c5745cb8c41d8d351e4a1016c2b9f205)

## Team Statistics

#### 1. <a href="https://www.samford.edu/sports-analytics/fans/2022/MLB-Winning-Percentage-Breakdown-Which-Statistics-Help-Teams-Win-More-Games" target="_blank">RD</a>

Run Differential: Run differential is calculated by subtracting how many runs were allowed from how many runs a team scored.

`RD = RS - RA`

#### 2. <a href="https://en.wikipedia.org/wiki/Pythagorean_expectation" target="_blank">PYEX</a>

Pythagorean expectation: estimates a team's expected winning percentage based on runs scored and runs allowed

![PYEX](https://wikimedia.org/api/rest_v1/media/math/render/svg/e1d73404fdcf826af1a8d4f71bc8ae02b5a44136)

#### 3. <a href="https://www.samford.edu/sports-analytics/fans/2022/MLB-Winning-Percentage-Breakdown-Which-Statistics-Help-Teams-Win-More-Games" target="_blank">WP</a>

WP - Win Percentage: Number games won before by total numbers of games played
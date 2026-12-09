# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-09 05:00 PM EST

- **NFL week:** 14
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-09 week 14 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 84 | — | Brock Purdy | SF | 28.5 | QB1 | Healthy |  |  |
| 83 | -4 | Joe Burrow | CIN | 29.1 | QB1 | Questionable |  |  |
| 82 | — | Josh Allen | BUF | 25.3 | QB1 | Healthy |  |  |
| 77 | — | Jordan Love | GB | 23.9 | QB1 | Healthy |  |  |
| 73 | — | C.J. Stroud | HOU | 24.7 | QB1 | Healthy |  |  |
| 72 | — | Patrick Mahomes | KC | 22.7 | QB1 | Healthy |  |  |
| 71 | — | Trevor Lawrence | JAX | 22.3 | QB1 | Healthy |  |  |
| 68 | -1 | Caleb Williams | CHI | 23.0 | QB1 | Questionable |  |  |
| 66 | +1 | Jared Goff | DET | 22.4 | QB1 | Healthy |  |  |
| 64 | — | Cam Ward | TEN | 22.9 | QB1 | Healthy |  |  |
| 64 | — | Dak Prescott | DAL | 25.9 | QB1 | Healthy | BYE |  |
| 63 | — | Kirk Cousins | MIN | 22.1 | QB1 | Healthy |  |  |
| 59 | — | Bryce Young | CAR | 20.3 | QB1 | Healthy |  |  |
| 56 | +1 | Shedeur Sanders | CLE | 26.3 | QB1 | Healthy |  |  |
| 55 | — | Jayden Daniels | WAS | 18.4 | QB1 | Questionable |  |  |
| 47 GUESS (47.43) | — | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Bo Nix | DEN | 16.9 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Carson Wentz | MIN | 2.2 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.9 | QB1 | Healthy |  |  |
| 45 | — | Joe Milton | PHI | 14.5 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 16.5 | QB1 | Healthy |  |  |
| 45 | +21 | Tommy DeVito | NE | — | QB1 | Healthy |  | +21 vs last board; SF QB1 floor 45 |
| 43 | — | Matthew Stafford | LAR | 19.0 | QB1 | Questionable |  |  |
| 34 GUESS (34.18) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.60; GUESS inputs |
| 29 GUESS (29.24) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.60; GUESS inputs |
| 28 GUESS (27.8) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 23 GUESS (22.89) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |
| 15 GUESS (15.16) | +1 | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |
| 14 GUESS (13.99) | -2 | Michael Penix Jr. | ATL | 14.2 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | — | Jahmyr Gibbs | DET | 27.1 | RB1 | Questionable |  |  |
| 91 | -1 | Bijan Robinson | ATL | 18.1 | RB1 | Healthy |  |  |
| 91 | — | Chuba Hubbard | CAR | 20.4 | RB1 | Healthy |  |  |
| 91 | — | James Cook III | BUF | 17.7 | RB1 | Healthy |  |  |
| 91 | — | Kenneth Walker III | KC | 22.3 | RB1 | Healthy |  |  |
| 90 | -1 | Bucky Irving | TB | 17.8 | RB1 | Healthy |  |  |
| 89 | — | Christian McCaffrey | SF | 20.4 | RB1 | Healthy |  |  |
| 86 | -1 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy |  |  |
| 84 | -1 | Derrick Henry | BAL | 14.9 | RB1 | Healthy |  |  |
| 81 | -1 | Jonah Coleman | DEN | 17.2 | RB1 | Healthy |  |  |
| 81 | — | Tony Pollard | TEN | 14.5 | RB1 | Healthy |  |  |
| 75 | — | Ashton Jeanty | LV | 13.7 | RB1 | Healthy |  |  |
| 73 | — | Javonte Williams | DAL | 16.6 | RB1 | Questionable | BYE |  |
| 72 | -1 | D'Andre Swift | CHI | 15.2 | RB1-split | Healthy |  |  |
| 69 | +1 | Jaylen Warren | PIT | 12.8 | RB1 | Healthy |  |  |
| 69 | — | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  |  |
| 67 | — | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  |  |
| 61 | +1 | Chase Brown | CIN | 10.3 | RB1 | Healthy |  |  |
| 60 | +1 | Kyren Williams | LAR | 13.5 | RB1-split | Questionable |  |  |
| 60 | -3 | Quinshon Judkins | CLE | 10.2 | RB1 | Questionable |  |  |
| 59 | — | Saquon Barkley | PHI | 9.3 | RB1 | Healthy |  |  |
| 58 | +1 | Ollie Gordon II | MIA | 11.4 | RB1 | Questionable |  |  |
| 58 | -1 | Omarion Hampton | LAC | 9.4 | RB1 | Healthy |  |  |
| 56 | +1 | Aaron Jones Sr. | MIN | 10.5 | RB1 | Healthy |  |  |
| 54 | — | Cam Skattebo | NYG | 10.2 | RB1 | Questionable |  |  |
| 50 | +2 | Braelon Allen | NYJ | 10.3 | RB1 | Healthy |  |  |
| 47 | +1 | Jacory Croskey-Merritt | WAS | 9.8 | RB1-split | Healthy |  |  |
| 42 | +1 | Travis Etienne Jr. | NO | 8.6 | RB1-split | Healthy |  |  |
| 41 | +1 | Tyler Allgeier | ARI | 9.2 | RB1-split | Healthy | BYE |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 10.9 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.6 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 11.9 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.0 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 11.4 | committee | Healthy |  |  |
| 26 | +2 | Rico Dowdle | PIT | 4.0 | committee | Questionable |  |  |
| 25 | +2 | Alvin Kamara | NO | 7.8 | committee | Healthy |  |  |
| 25 | +2 | Chris Rodriguez Jr. | JAX | 6.8 | committee | Healthy |  |  |
| 25 | +2 | Rachaad White | WAS | 5.8 | committee | Healthy |  |  |
| 23 GUESS (23.46) | -7 | David Montgomery | HOU | 8.5 | committee | IR |  | IR x0.60; committee RB 39% cap 30; GUESS inputs |
| 22 | +1 | Devin Singletary | NYG | 7.5 | committee | Healthy |  |  |
| 22 | +2 | J.K. Dobbins | JAX | 5.8 | committee | Healthy |  |  |
| 22 GUESS (21.75) | +1 | Jeremiyah Love | ARI | 8.0 | committee | IR | BYE | IR x0.60; committee RB 27% cap 30; GUESS inputs |
| 16 GUESS (15.54) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.60; committee RB 21% cap 30; GUESS inputs |
| 16 | — | Kaleb Johnson | GB | 3.1 | committee | Healthy |  |  |
| 14 GUESS (14.5) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 13 | +1 | Kimani Vidal | LAC | 4.6 | committee | Doubtful |  |  |
| 11 | -1 | Sione Vaki | DET | — | committee | Healthy |  |  |
| 11 GUESS (11.39) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.60; committee RB 19% cap 30; GUESS inputs |
| 9 GUESS (8.73) | +1 | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.60; committee RB 18% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 20.9 | WR1 | Healthy |  |  |
| 95 | — | Amon-Ra St. Brown | DET | 15.9 | WR1 | Healthy |  |  |
| 93 | — | Ja'Marr Chase | CIN | 16.1 | WR1 | Healthy |  |  |
| 92 | — | Justin Jefferson | MIN | 13.4 | WR1 | Healthy |  |  |
| 88 | — | CeeDee Lamb | DAL | 18.7 | WR1 | Questionable | BYE |  |
| 84 | — | Christian Watson | GB | 15.9 | WR1 | Healthy |  |  |
| 83 | — | Zay Flowers | BAL | 13.3 | WR1 | Healthy |  |  |
| 82 | -4 | DeVonta Smith | PHI | 16.3 | WR1 | Questionable |  |  |
| 81 | — | Drake London | ATL | 12.2 | WR1 | Healthy |  |  |
| 81 | -4 | Matthew Golden | GB | 14.5 | WR2 | Questionable |  |  |
| 78 | — | Tetairoa McMillan | CAR | 12.8 | WR1 | Healthy |  |  |
| 76 | +1 | Chris Olave | NO | 12.5 | WR1 | Healthy |  |  |
| 75 | — | Parker Washington | JAX | 13.4 | WR1 | Questionable |  |  |
| 71 | — | Tee Higgins | CIN | 15.6 | WR2 | Questionable |  |  |
| 70 | -4 | Malik Nabers | NYG | 11.4 | WR1 | Questionable |  |  |
| 69 | — | Carnell Tate | TEN | 11.5 | WR1 | Healthy |  |  |
| 69 | — | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy |  |  |
| 68 | -1 | Nico Collins | HOU | 12.7 | WR1 | Healthy |  |  |
| 63 | +1 | George Pickens | DAL | 13.0 | WR2 | Healthy | BYE |  |
| 62 | — | Luther Burden III | CHI | 10.5 | WR2 | Healthy |  |  |
| 59 | — | Rome Odunze | CHI | 10.9 | WR1 | Healthy |  |  |
| 58 | -3 | Mike Evans | SF | 12.0 | WR1 | Questionable |  |  |
| 55 | — | Emeka Egbuka | TB | 9.0 | WR1 | Healthy |  |  |
| 54 | -3 | KC Concepcion Jr. | CLE | 11.4 | WR1 | Questionable |  |  |
| 54 | — | Stefon Diggs | WAS | 10.3 | WR1 | Healthy |  |  |
| 53 | — | Jameson Williams | DET | 10.8 | WR2 | Healthy |  |  |
| 49 | -1 | DJ Moore | BUF | 9.4 | WR1 | Healthy |  |  |
| 49 | -1 | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 48 | — | Jalen Coker | CAR | 9.5 | WR2 | Healthy |  |  |
| 47 | — | Khalil Shakir | BUF | 10.4 | WR2 | Healthy |  |  |
| 47 | +1 | Ladd McConkey | LAC | 8.9 | WR1 | Healthy |  |  |
| 45 | +25 | Jakobi Meyers | JAX | 8.4 | WR2 | Healthy |  | +25 vs last board; buy-low: volume > points |
| 45 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 40 | -1 | Rashee Rice | KC | 8.3 | WR1 | Healthy |  |  |
| 38 | -1 | Josh Downs | KC | 7.8 | WR2 | Healthy |  |  |
| 36 | — | Deebo Samuel Sr. | SF | 10.4 | WR2 | Questionable |  |  |
| 35 | +13 | Keenan Allen | SF | 8.7 | WR | Healthy |  | +13 vs last board |
| 35 GUESS (35.47) | — | Michael Wilson | ARI | 10.6 | WR | IR | BYE | IR x0.60; GUESS inputs |
| 31 | -2 | Denzel Boston | CLE | 6.0 | WR2 | Questionable |  |  |
| 31 | — | Makai Lemon | PHI | 6.1 | WR | Healthy |  |  |
| 30 GUESS (29.9) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 30 | -2 | Tre Tucker | LV | 6.1 | WR1 | Healthy |  |  |
| 28 | +1 | Jordan Addison | MIN | 6.1 | WR2 | Healthy |  |  |
| 27 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 22 | — | Marvin Harrison Jr. | HOU | 5.9 | WR2 | Healthy |  |  |
| 21 | -7 | Pat Bryant | DEN | — | WR2 | Healthy |  |  |
| 19 | -1 | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 19 | — | Malachi Fields | NYG | 3.4 | WR2 | Healthy |  |  |
| 19 | — | Xavier Worthy | KC | 5.4 | WR | Healthy |  |  |
| 18 GUESS (17.86) | -1 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.60; GUESS inputs |
| 16 | — | Tank Dell | HOU | 5.1 | WR | Healthy |  |  |
| 15 | — | Keon Coleman | BUF | 4.2 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.5 | WR | Healthy |  |  |
| 13 | -1 | Jerry Jeudy | CLE | 5.2 | WR | Questionable |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 88 | — | Trey McBride | ARI | 13.1 | TE1 | Healthy | BYE |  |
| 84 | — | Brock Bowers | LV | 15.6 | TE1 | Questionable |  |  |
| 84 | — | George Kittle | SF | 12.4 | TE1 | Healthy |  |  |
| 82 | — | Isaiah Likely | NYG | 11.6 | TE1 | Healthy |  |  |
| 67 | — | Travis Kelce | KC | 10.3 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  |  |
| 64 | +2 | Tyler Warren | IND | 7.8 | TE1 | Healthy |  |  |
| 63 | -4 | Harold Fannin Jr. | CLE | 8.6 | TE1 | Questionable |  |  |
| 62 | — | Sam LaPorta | DET | 8.5 | TE1 | Healthy |  |  |
| 60 | — | AJ Barner | SEA | 16.1 | TE1 | Healthy |  |  |
| 42 | — | Michael Mayer | LV | 9.7 | TE2 | Healthy |  |  |
| 39 | — | Dalton Kincaid | BUF | 8.3 | TE1 | Healthy |  |  |
| 39 | -2 | Tucker Kraft | GB | 6.6 | TE1 | Healthy |  |  |
| 31 | — | Chig Okonkwo | WAS | 5.2 | TE1 | Healthy |  |  |
| 28 | — | Brenton Strange | JAX | 6.4 | TE1 | Questionable |  |  |
| 28 | -2 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Questionable |  |  |
| 23 | -1 | Mark Andrews | BAL | 3.1 | TE1 | Healthy |  |  |
| 18 | — | Colston Loveland | CHI | 6.8 | TE | Out |  |  |
| 14 | — | Pat Freiermuth | PIT | 5.0 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 30 | 87 | 56 | IR x0.50; GUESS inputs |
| Carson Wentz | QB | 45 | 0 | 45 | SF QB1 floor 45; GUESS inputs |
| Tommy DeVito | QB | 45 | 0 | 45 | +21 vs last board; SF QB1 floor 45 |
| AJ Barner | TE | 60 | 100 | 40 | proj 56 / prod 100 / role 14 |
| Baker Mayfield | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Shedeur Sanders | QB | 56 | 94 | 38 | SF QB1 floor 45 |
| Justin Herbert | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Josh Jacobs | RB | 30 | 62 | 32 | committee RB 24% cap 30 |
| Breece Hall | RB | 30 | 60 | 30 | committee RB 38% cap 30 |
| Joe Milton | QB | 45 | 16 | 29 | SF QB1 floor 45; buy-low: volume > points |
| Dak Prescott | QB | 64 | 91 | 27 | SF QB1 floor 45 |
| Zach Charbonnet | RB | 30 | 56 | 26 | committee RB 26% cap 30 |
| J.J. McCarthy | QB | 45 | 19 | 26 | SF QB1 floor 45; buy-low: volume > points |
| Tyler Warren | TE | 64 | 39 | 25 | buy-low: volume > points |
| Drake Maye | QB | 47 | 72 | 25 | Out x0.65; GUESS inputs |

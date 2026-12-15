# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-15 07:00 AM EST

- **NFL week:** 14
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-15 week 14 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 85 | -3 | Joe Burrow | CIN | 27.9 | QB1 | Healthy |  |  |
| 85 | +3 | Josh Allen | BUF | 26.8 | QB1 | Healthy |  |  |
| 84 | — | Brock Purdy | SF | 28.1 | QB1 | Healthy |  |  |
| 78 | +1 | Jordan Love | GB | 24.7 | QB1 | Healthy |  |  |
| 70 | +3 | Jared Goff | DET | 22.9 | QB1 | Healthy |  |  |
| 68 | -4 | C.J. Stroud | HOU | 24.0 | QB1 | Healthy |  |  |
| 68 | -4 | Caleb Williams | CHI | 22.9 | QB1 | Healthy |  |  |
| 68 | -1 | Patrick Mahomes | KC | 22.5 | QB1 | Questionable |  |  |
| 65 | — | Dak Prescott | DAL | 25.9 | QB1 | Healthy | BYE |  |
| 63 | — | Cam Ward | TEN | 23.3 | QB1 | Healthy |  |  |
| 63 | -8 | Trevor Lawrence | JAX | 21.4 | QB1 | Questionable |  | -8 vs last board; Questionable x0.95 |
| 62 | +2 | Bryce Young | CAR | 21.6 | QB1 | Healthy |  |  |
| 58 | -4 | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 56 | -1 | Jayden Daniels | WAS | 18.2 | QB1 | Healthy |  |  |
| 48 | -8 | Shedeur Sanders | CLE | 23.4 | QB1 | Healthy |  | -8 vs last board; SF QB1 floor 45 |
| 47 | +2 | Anthony Richardson Sr. | IND | 25.2 | QB1 | Healthy |  |  |
| 47 | +2 | Bo Nix | DEN | 17.2 | QB1 | Healthy |  |  |
| 47 GUESS (46.98) | -1 | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 46 | +1 | Fernando Mendoza | LV | 17.0 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 16.1 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.9 | QB1 | Healthy |  |  |
| 45 | — | Joe Milton | PHI | 10.6 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.1 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.0 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 18.8 | QB1 | Healthy |  |  |
| 32 GUESS (32.13) | -2 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.60; GUESS inputs |
| 28 GUESS (27.6) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 28 GUESS (28.25) | -1 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.60; GUESS inputs |
| 20 GUESS (20.39) | -3 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |
| 20 | +6 | Tommy DeVito | NE | 4.8 | QB1 | Questionable |  |  |
| 15 GUESS (14.92) | +1 | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |
| 15 GUESS (15.41) | — | Michael Penix Jr. | ATL | 14.2 | QB1 | IR |  | IR x0.60; buy-low: volume > points; GUESS inputs |
| 5 GUESS (5.17) | -1 | Carson Wentz | MIN | 2.2 | QB1 | Out |  | Out x0.65; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | +1 | James Cook III | BUF | 18.3 | RB1 | Healthy |  |  |
| 91 | -1 | Bijan Robinson | ATL | 17.7 | RB1 | Healthy |  |  |
| 90 | -1 | Chuba Hubbard | CAR | 21.8 | RB1 | Healthy |  |  |
| 89 | -3 | Kenneth Walker III | KC | 21.0 | RB1 | Healthy |  |  |
| 88 | -1 | Christian McCaffrey | SF | 19.8 | RB1 | Healthy |  |  |
| 87 | -3 | Bucky Irving | TB | 17.0 | RB1 | Healthy |  |  |
| 87 | +1 | Jonathan Taylor | IND | 16.1 | RB1 | Healthy |  |  |
| 83 | +3 | Tony Pollard | TEN | 15.2 | RB1 | Healthy |  |  |
| 81 | -3 | Derrick Henry | BAL | 14.4 | RB1 | Healthy |  |  |
| 81 | — | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 74 | -1 | Ashton Jeanty | LV | 13.4 | RB1 | Healthy |  |  |
| 72 | -1 | Javonte Williams | DAL | 16.6 | RB1 | Questionable | BYE |  |
| 69 | — | Jaylen Warren | PIT | 12.5 | RB1 | Healthy |  |  |
| 66 | -1 | Blake Corum | LAR | 12.3 | RB1-split | Healthy |  |  |
| 66 | -2 | Rhamondre Stevenson | NE | 12.4 | RB1-split | Healthy |  |  |
| 65 | +4 | Chase Brown | CIN | 11.0 | RB1 | Healthy |  |  |
| 62 | -1 | Jahmyr Gibbs | DET | 27.1 | RB1 | Out |  |  |
| 61 | +1 | Omarion Hampton | LAC | 9.7 | RB1 | Healthy |  |  |
| 60 | +1 | Cam Skattebo | NYG | 9.8 | RB1 | Healthy |  |  |
| 59 | -3 | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 58 | -1 | Saquon Barkley | PHI | 8.9 | RB1 | Healthy |  |  |
| 55 | — | Aaron Jones Sr. | MIN | 10.3 | RB1 | Healthy |  |  |
| 50 | +3 | Jacory Croskey-Merritt | WAS | 10.3 | RB1-split | Healthy |  |  |
| 46 | -3 | Braelon Allen | NYJ | 10.1 | RB1 | Healthy |  |  |
| 45 | +1 | Travis Etienne Jr. | NO | 9.2 | RB1-split | Healthy |  |  |
| 41 | -2 | D'Andre Swift | CHI | 15.2 | RB1-split | Out |  |  |
| 41 | +1 | Woody Marks | HOU | 7.3 | RB1-split | Healthy |  |  |
| 40 | +1 | Tyler Allgeier | ARI | 9.2 | RB1-split | Healthy | BYE |  |
| 34 | -1 | Quinshon Judkins | CLE | 10.2 | RB1 | Out |  |  |
| 33 | -1 | Ollie Gordon II | MIA | 11.4 | RB1 | Out |  |  |
| 30 | — | Breece Hall | NYJ | 10.9 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 10.1 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.9 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.2 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 12.1 | committee | Healthy |  |  |
| 26 | +1 | Rico Dowdle | PIT | 3.9 | committee | Healthy |  |  |
| 24 | +3 | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 23 | — | Rachaad White | WAS | 5.4 | committee | Healthy |  |  |
| 21 GUESS (20.85) | — | Jeremiyah Love | ARI | 8.0 | committee | IR | BYE | IR x0.60; committee RB 27% cap 30; GUESS inputs |
| 18 | -2 | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 15 | -9 | Chris Rodriguez Jr. | JAX | 6.8 | committee | Out |  | -9 vs last board; Out x0.65; committee RB 20% cap 30 |
| 15 GUESS (15.03) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 15 GUESS (15.4) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.60; committee RB 19% cap 30; GUESS inputs |
| 14 | -2 | Kaleb Johnson | GB | 2.5 | committee | Healthy |  |  |
| 12 | +2 | Sione Vaki | DET | 5.4 | committee | Out |  |  |
| 11 GUESS (10.76) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.60; committee RB 18% cap 30; GUESS inputs |
| 10 | -1 | Kimani Vidal | LAC | 4.6 | committee | Out |  |  |
| 8 GUESS (8.39) | — | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.60; committee RB 18% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.3 | WR1 | Healthy |  |  |
| 95 | — | Amon-Ra St. Brown | DET | 16.2 | WR1 | Healthy |  |  |
| 92 | -1 | Ja'Marr Chase | CIN | 15.7 | WR1 | Healthy |  |  |
| 89 | -3 | Justin Jefferson | MIN | 13.3 | WR1 | Healthy |  |  |
| 87 | -1 | CeeDee Lamb | DAL | 18.7 | WR1 | Questionable | BYE |  |
| 87 | +3 | Matthew Golden | GB | 15.2 | WR1 | Healthy |  |  |
| 86 | +2 | Christian Watson | GB | 15.7 | WR2 | Healthy |  |  |
| 84 | +1 | Zay Flowers | BAL | 13.6 | WR1 | Healthy |  |  |
| 82 | +1 | Drake London | ATL | 13.0 | WR1 | Healthy |  |  |
| 79 | +3 | Chris Olave | NO | 13.4 | WR1 | Healthy |  |  |
| 79 | -7 | DeVonta Smith | PHI | 14.3 | WR1 | Healthy |  |  |
| 77 | -2 | Tetairoa McMillan | CAR | 13.0 | WR1 | Healthy |  |  |
| 73 | -2 | Tee Higgins | CIN | 14.8 | WR2 | Healthy |  |  |
| 72 | +2 | Carnell Tate | TEN | 12.6 | WR1 | Healthy |  |  |
| 72 | -3 | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 67 | -3 | Garrett Wilson | NYJ | 10.5 | WR1 | Healthy |  |  |
| 67 | -2 | Nico Collins | HOU | 12.6 | WR1 | Healthy |  |  |
| 63 | +1 | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 62 | — | George Pickens | DAL | 13.0 | WR2 | Healthy | BYE |  |
| 61 | +6 | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 58 | +2 | KC Concepcion Jr. | CLE | 11.6 | WR1 | Healthy |  |  |
| 57 | +31 | Pat Bryant | DEN | 15.9 | WR2 | Healthy |  | +31 vs last board |
| 57 | -2 | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 55 | -7 | Mike Evans | SF | 11.0 | WR1 | Questionable |  |  |
| 54 | +8 | Khalil Shakir | BUF | 11.7 | WR2 | Healthy |  | +8 vs last board |
| 52 | +2 | DJ Moore | BUF | 10.1 | WR1 | Healthy |  |  |
| 52 | +7 | Jakobi Meyers | JAX | 10.0 | WR1 | Healthy |  |  |
| 52 | -2 | Stefon Diggs | WAS | 10.0 | WR1 | Healthy |  |  |
| 50 | -5 | Emeka Egbuka | TB | 8.8 | WR1 | Healthy |  |  |
| 50 | +4 | Ladd McConkey | LAC | 9.5 | WR1 | Healthy |  |  |
| 49 | +1 | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 49 | -1 | Jalen Coker | CAR | 9.8 | WR2 | Healthy |  |  |
| 43 | -1 | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 41 | — | Rashee Rice | KC | 7.9 | WR1 | Healthy |  |  |
| 36 | -2 | Deebo Samuel Sr. | SF | 10.5 | WR2 | Questionable |  |  |
| 36 | -9 | Parker Washington | JAX | 13.4 | WR | Out |  | -9 vs last board; Out x0.65 |
| 36 | +5 | Tre Tucker | LV | 7.7 | WR1 | Healthy |  |  |
| 34 GUESS (34.02) | -1 | Michael Wilson | ARI | 10.6 | WR | IR | BYE | IR x0.60; GUESS inputs |
| 32 | -5 | Josh Downs | KC | 7.3 | WR2 | Healthy |  |  |
| 32 | -3 | Keenan Allen | SF | 7.8 | WR | Healthy |  |  |
| 31 | -1 | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 26 | — | Adonai Mitchell | NYJ | 6.4 | WR2 | Healthy |  |  |
| 25 | -1 | Jordan Addison | MIN | 6.3 | WR2 | Healthy |  |  |
| 24 GUESS (23.93) | -6 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 22 | — | Marvin Harrison Jr. | HOU | 5.9 | WR2 | Healthy |  |  |
| 20 | +1 | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 19 | -1 | Denzel Boston | CLE | 5.6 | WR2 | Out |  |  |
| 19 | -1 | Xavier Worthy | KC | 4.9 | WR | Healthy |  |  |
| 16 | — | Keon Coleman | BUF | 3.9 | WR | Healthy |  |  |
| 16 | -3 | Malachi Fields | NYG | 1.7 | WR2 | Healthy |  |  |
| 16 GUESS (16.18) | -1 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.60; GUESS inputs |
| 14 | +2 | Tank Dell | HOU | 5.0 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.4 | WR | Healthy |  |  |
| 13 | -1 | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | — | Brock Bowers | LV | 14.6 | TE1 | Healthy |  |  |
| 88 | -1 | Trey McBride | ARI | 13.1 | TE1 | Healthy | BYE |  |
| 85 | +1 | George Kittle | SF | 12.2 | TE1 | Healthy |  |  |
| 84 | +2 | Isaiah Likely | NYG | 12.0 | TE1 | Healthy |  |  |
| 73 | +5 | Travis Kelce | KC | 11.0 | TE1 | Healthy |  |  |
| 71 | +4 | Harold Fannin Jr. | CLE | 9.0 | TE1 | Healthy |  |  |
| 68 | +2 | T.J. Hockenson | MIN | 9.0 | TE1 | Healthy |  |  |
| 65 | — | Tyler Warren | IND | 7.6 | TE1 | Healthy |  |  |
| 63 | — | Sam LaPorta | DET | 8.2 | TE1 | Healthy |  |  |
| 47 | +5 | Dalton Kincaid | BUF | 8.1 | TE1 | Healthy |  |  |
| 43 | -19 | AJ Barner | SEA | 8.8 | TE1 | Healthy |  | -19 vs last board |
| 40 | +8 | Kyle Pitts Sr. | ATL | 6.0 | TE1 | Healthy |  | +8 vs last board; buy-low: volume > points |
| 40 | -4 | Michael Mayer | LV | 8.8 | TE2 | Healthy |  |  |
| 35 | +1 | Brenton Strange | JAX | 6.4 | TE1 | Healthy |  |  |
| 33 | — | Chig Okonkwo | WAS | 4.6 | TE1 | Healthy |  |  |
| 21 | -5 | Mark Andrews | BAL | 2.7 | TE1 | Healthy |  |  |
| 20 | -2 | Mike Gesicki | CIN | 4.9 | TE1 | Healthy |  |  |
| 20 | +4 | Pat Freiermuth | PIT | 5.4 | TE1 | Healthy |  |  |
| 19 | -1 | Colston Loveland | CHI | 6.8 | TE | Out |  |  |
| 16 | +1 | Tucker Kraft | GB | 6.6 | TE | Out |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 24 | 85 | 61 | IR x0.50; GUESS inputs |
| Parker Washington | WR | 36 | 77 | 41 | -9 vs last board; Out x0.65 |
| Anthony Richardson Sr. | QB | 47 | 88 | 41 | SF QB1 floor 45 |
| Josh Jacobs | RB | 30 | 71 | 41 | committee RB 30% cap 30 |
| Joe Milton | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Jahmyr Gibbs | RB | 62 | 100 | 38 | Out x0.65 |
| Pat Bryant | WR | 57 | 94 | 37 | +31 vs last board |
| D'Andre Swift | RB | 41 | 77 | 36 | Out x0.65 |
| Shedeur Sanders | QB | 48 | 79 | 31 | -8 vs last board; SF QB1 floor 45 |
| Zach Charbonnet | RB | 30 | 60 | 30 | committee RB 29% cap 30 |
| J.J. McCarthy | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points |
| Chig Okonkwo | TE | 33 | 5 | 28 | buy-low: volume > points |
| Justin Herbert | QB | 45 | 18 | 27 | SF QB1 floor 45; buy-low: volume > points |
| Saquon Barkley | RB | 58 | 31 | 27 | buy-low: volume > points |
| Dak Prescott | QB | 65 | 91 | 26 | SF QB1 floor 45 |

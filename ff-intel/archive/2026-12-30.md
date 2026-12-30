# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-30 07:00 AM EST

- **NFL week:** 17
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-30 week 17 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | — | Josh Allen | BUF | 28.1 | QB1 | Healthy |  |  |
| 85 | — | Joe Burrow | CIN | 27.6 | QB1 | Healthy |  |  |
| 81 | — | Dak Prescott | DAL | 26.1 | QB1 | Healthy |  |  |
| 79 | — | Brock Purdy | SF | 26.5 | QB1 | Healthy |  |  |
| 77 | — | Jordan Love | GB | 24.9 | QB1 | Healthy |  |  |
| 73 | — | Caleb Williams | CHI | 22.7 | QB1 | Healthy |  |  |
| 69 | +1 | Patrick Mahomes | KC | 21.2 | QB1 | Healthy |  |  |
| 66 | +1 | Bryce Young | CAR | 22.4 | QB1 | Healthy |  |  |
| 66 | -2 | Spencer Rattler | NO | 23.4 | QB1 | Healthy |  |  |
| 66 | -1 | Trevor Lawrence | JAX | 21.2 | QB1 | Healthy |  |  |
| 62 | -3 | Jared Goff | DET | 21.3 | QB1 | Healthy |  |  |
| 61 | -3 | C.J. Stroud | HOU | 22.9 | QB1 | Healthy |  |  |
| 60 | +7 | Jayden Daniels | WAS | 18.1 | QB1 | Healthy |  |  |
| 60 | — | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 56 | — | Fernando Mendoza | LV | 18.7 | QB1 | Healthy |  |  |
| 54 | -4 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 51 | +2 | Bo Nix | DEN | 18.2 | QB1 | Healthy |  |  |
| 50 | +1 | Anthony Richardson Sr. | IND | 22.3 | QB1 | Healthy |  |  |
| 48 | — | Shedeur Sanders | CLE | 18.7 | QB1 | Healthy |  |  |
| 47 | +2 | Sam Darnold | SEA | 18.5 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.3 | QB1 | Healthy |  |  |
| 45 | — | Carson Beck | ARI | 3.0 | QB1 | Healthy |  |  |
| 45 | — | Daniel Jones | ATL | 10.1 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 17.2 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 17.3 | QB1 | Healthy |  |  |
| 45 | — | Tommy DeVito | NE | 3.4 | QB1 | Healthy |  |  |
| 33 | — | Drake Maye | NE | 22.9 | QB1 | Out |  |  |
| 30 GUESS (29.59) | +13 | Geno Smith | NYJ | 16.2 | QB1 | Questionable |  | +13 vs last board; Questionable x0.95; buy-low: volume > points; GUESS inputs |
| 27 GUESS (27.08) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 27 GUESS (27.42) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 24 GUESS (23.78) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 19 GUESS (18.94) | +3 | J.J. McCarthy | NYG | 14.3 | QB1 | Out |  | Out x0.65; buy-low: volume > points; GUESS inputs |
| 18 GUESS (17.87) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 14 GUESS (13.63) | +2 | Malik Willis | MIA | 12.7 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 12 GUESS (12.38) | — | Will Howard | PIT | 0.6 | QB2 | Healthy |  | GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Chuba Hubbard | CAR | 21.6 | RB1 | Healthy |  |  |
| 92 | — | Jahmyr Gibbs | DET | 26.9 | RB1 | Questionable |  |  |
| 92 | — | Kenneth Walker III | KC | 20.8 | RB1 | Healthy |  |  |
| 90 | -1 | James Cook III | BUF | 17.4 | RB1 | Healthy |  |  |
| 88 | — | Christian McCaffrey | SF | 19.3 | RB1 | Healthy |  |  |
| 84 | +33 | Bijan Robinson | ATL | 17.2 | RB1 | Questionable |  | +33 vs last board; Questionable x0.95 |
| 80 | -3 | Jonathan Taylor | IND | 15.3 | RB1 | Healthy |  |  |
| 80 | -4 | Tony Pollard | TEN | 15.5 | RB1 | Healthy |  |  |
| 79 | -3 | Javonte Williams | DAL | 15.3 | RB1 | Healthy |  |  |
| 76 | — | D'Andre Swift | CHI | 15.5 | RB1-split | Healthy |  |  |
| 76 | — | Jonah Coleman | DEN | 15.1 | RB1 | Healthy |  |  |
| 74 | -3 | Ashton Jeanty | LV | 14.5 | RB1 | Healthy |  |  |
| 72 | +2 | Blake Corum | LAR | 13.1 | RB1-split | Healthy |  |  |
| 72 | -3 | Derrick Henry | BAL | 13.3 | RB1 | Healthy |  |  |
| 67 | -3 | Bhayshul Tuten | JAX | 14.2 | RB1-split | Healthy |  |  |
| 64 | +2 | Josh Jacobs | GB | 12.2 | RB1-split | Healthy |  |  |
| 64 | -1 | Omarion Hampton | LAC | 9.5 | RB1 | Healthy |  |  |
| 64 | — | Rhamondre Stevenson | NE | 12.1 | RB1-split | Healthy |  |  |
| 63 | +31 | Chase Brown | CIN | 10.9 | RB1 | Healthy |  | +31 vs last board |
| 60 | -2 | Cam Skattebo | NYG | 9.9 | RB1 | Healthy |  |  |
| 59 | -2 | Jaylen Warren | PIT | 11.3 | RB1 | Healthy |  |  |
| 55 | -3 | Braelon Allen | NYJ | 11.4 | RB1 | Healthy |  |  |
| 55 GUESS (54.58) | — | Bucky Irving | TB | 17.0 | RB1 | Out |  | Out x0.65; GUESS inputs |
| 55 | -2 | Kyren Williams | LAR | 12.3 | RB1-split | Healthy |  |  |
| 54 | -3 | Aaron Jones Sr. | MIN | 10.2 | RB1 | Healthy |  |  |
| 54 | +2 | Quinshon Judkins | CLE | 9.8 | RB1 | Healthy |  |  |
| 53 | — | Jacory Croskey-Merritt | WAS | 10.4 | RB1-split | Healthy |  |  |
| 45 | -5 | Travis Etienne Jr. | NO | 9.3 | RB1-split | Healthy |  |  |
| 42 | +2 | Woody Marks | HOU | 7.0 | RB1-split | Healthy |  |  |
| 40 | -3 | Emanuel Wilson | SEA | 11.8 | RB1-split | Healthy |  |  |
| 40 | -4 | Tyler Allgeier | ARI | 9.4 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 10.0 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.1 | committee | Healthy |  |  |
| 30 | — | Jeremiyah Love | ARI | 8.6 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 GUESS (30) | +6 | Kyle Monangai | CHI | 12.8 | committee | Out |  | Out x0.65; committee RB 30% cap 30; GUESS inputs |
| 30 | — | RJ Harvey | DEN | 10.1 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 20.9 | committee | Healthy |  |  |
| 30 | — | Tank Bigsby | PHI | 12.7 | committee | Healthy |  |  |
| 30 | +4 | Zach Charbonnet | SEA | 11.4 | committee | Questionable |  |  |
| 27 | — | J.K. Dobbins | JAX | 6.5 | committee | Healthy |  |  |
| 23 | -3 | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 19 | -2 | Brian Robinson Jr. | ATL | 3.3 | committee | Healthy |  |  |
| 19 | — | Rachaad White | WAS | 5.0 | committee | Healthy |  |  |
| 18 | -2 | Raheim Sanders | CLE | 6.0 | committee | Healthy |  |  |
| 14 | -3 | Chris Rodriguez Jr. | JAX | 6.0 | committee | Questionable |  |  |
| 14 GUESS (13.65) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 11% cap 30; GUESS inputs |
| 14 | — | Devin Singletary | NYG | 4.3 | committee | Healthy |  |  |
| 11 GUESS (11.39) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 9 GUESS (9.12) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 15% cap 30; GUESS inputs |
| 7 | +2 | Isiah Pacheco | DET | — | committee | Questionable |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 21.8 | WR1 | Healthy |  |  |
| 94 | — | Ja'Marr Chase | CIN | 15.9 | WR1 | Healthy |  |  |
| 92 | — | Amon-Ra St. Brown | DET | 15.2 | WR1 | Healthy |  |  |
| 90 | — | CeeDee Lamb | DAL | 17.1 | WR1 | Questionable |  |  |
| 85 | — | Tetairoa McMillan | CAR | 14.5 | WR1 | Healthy |  |  |
| 84 | — | Justin Jefferson | MIN | 13.1 | WR1 | Healthy |  |  |
| 83 | — | Matthew Golden | GB | 14.6 | WR1 | Healthy |  |  |
| 82 | — | Christian Watson | GB | 15.1 | WR2 | Healthy |  |  |
| 80 | — | Chris Olave | NO | 13.8 | WR1 | Healthy |  |  |
| 78 | — | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 77 | -1 | Zay Flowers | BAL | 12.8 | WR1 | Healthy |  |  |
| 75 | — | Tee Higgins | CIN | 14.4 | WR2 | Healthy |  |  |
| 71 | — | DeVonta Smith | PHI | 13.8 | WR1 | Healthy |  |  |
| 71 | -2 | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 71 | — | Pat Bryant | DEN | 18.6 | WR1 | Healthy |  |  |
| 68 | — | Parker Washington | JAX | 11.7 | WR1 | Healthy |  |  |
| 66 | +28 | Drake London | ATL | 12.1 | WR1 | Questionable |  | +28 vs last board; Questionable x0.95 |
| 65 | +1 | Garrett Wilson | NYJ | 11.7 | WR1 | Healthy |  |  |
| 63 | -1 | Khalil Shakir | BUF | 14.4 | WR2 | Healthy |  |  |
| 60 | -3 | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 59 | -2 | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 58 | — | DJ Moore | BUF | 11.5 | WR1 | Questionable |  |  |
| 58 | -1 | Nico Collins | HOU | 11.4 | WR1 | Healthy |  |  |
| 54 | -1 | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 53 | +24 | Mike Evans | SF | 11.2 | WR1 | Questionable |  | +24 vs last board; Questionable x0.95 |
| 48 | +1 | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 47 | -2 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 46 | -1 | Jalen Coker | CAR | 9.5 | WR2 | Healthy |  |  |
| 45 | -2 | Ladd McConkey | LAC | 8.8 | WR1 | Healthy |  |  |
| 44 | -4 | Stefon Diggs | WAS | 9.4 | WR1 | Questionable |  |  |
| 42 | -1 | Jaylen Waddle | DEN | 7.6 | WR2 | Healthy |  |  |
| 39 | -2 | Rashee Rice | KC | 8.0 | WR1 | Healthy |  |  |
| 35 | — | Denzel Boston | CLE | 6.3 | WR1 | Healthy |  |  |
| 34 | +16 | Deebo Samuel Sr. | SF | 10.1 | WR2 | Questionable |  | +16 vs last board; Questionable x0.95 |
| 33 | -1 | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 31 | -1 | Jahan Dotson | ATL | 10.2 | WR2 | Healthy |  |  |
| 31 | -1 | Jordan Addison | MIN | 7.4 | WR2 | Healthy |  |  |
| 30 | -1 | Tre Tucker | LV | 7.1 | WR1 | Healthy |  |  |
| 28 | — | Marvin Harrison Jr. | HOU | 7.4 | WR2 | Healthy |  |  |
| 25 GUESS (24.81) | -1 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 22 | -2 | Adonai Mitchell | NYJ | 5.4 | WR | Healthy |  |  |
| 20 GUESS (20.24) | +2 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 19 | -2 | Malachi Fields | NYG | 1.4 | WR2 | Healthy |  |  |
| 18 | -1 | Courtland Sutton | DEN | 4.1 | WR | Healthy |  |  |
| 18 | -1 | Keon Coleman | BUF | 4.3 | WR | Healthy |  |  |
| 16 | -1 | Xavier Worthy | KC | 4.4 | WR | Questionable |  |  |
| 15 | +7 | Tank Dell | HOU | 5.6 | WR | Questionable |  |  |
| 14 | -1 | Jerry Jeudy | CLE | 4.5 | WR | Healthy |  |  |
| 12 | — | Brian Thomas Jr. | JAX | 3.1 | WR | Questionable |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | — | Trey McBride | ARI | 12.2 | TE1 | Healthy |  |  |
| 92 | — | Brock Bowers | LV | 14.7 | TE1 | Healthy |  |  |
| 83 | — | Isaiah Likely | NYG | 11.9 | TE1 | Healthy |  |  |
| 80 | — | George Kittle | SF | 11.6 | TE1 | Healthy |  |  |
| 77 | — | Harold Fannin Jr. | CLE | 9.4 | TE1 | Healthy |  |  |
| 73 | — | Travis Kelce | KC | 10.7 | TE1 | Healthy |  |  |
| 69 | -4 | Tyler Warren | IND | 8.4 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.1 | TE1 | Healthy |  |  |
| 58 | +2 | Sam LaPorta | DET | 7.6 | TE1 | Healthy |  |  |
| 48 | +2 | Colston Loveland | CHI | 6.5 | TE1 | Healthy |  |  |
| 47 | — | Dalton Kincaid | BUF | 8.0 | TE1 | Questionable |  |  |
| 45 | — | Kyle Pitts Sr. | ATL | 6.5 | TE1 | Healthy |  |  |
| 43 | +2 | AJ Barner | SEA | 8.2 | TE1 | Healthy |  |  |
| 30 | +18 | Pat Freiermuth | PIT | 5.7 | TE1 | Questionable |  | +18 vs last board; Questionable x0.95 |
| 28 | -6 | Brenton Strange | JAX | 4.7 | TE1 | Healthy |  |  |
| 24 | -2 | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 23 | -2 | Mark Andrews | BAL | 3.4 | TE1 | Healthy |  |  |
| 18 | -2 | Mike Gesicki | CIN | 4.2 | TE1 | Healthy |  |  |
| 17 GUESS (16.64) | -2 | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 10 | — | Tommy Tremble | CAR | -0.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 18% cap 30 |
| Davante Adams | WR | 20 | 85 | 65 | IR x0.50; GUESS inputs |
| Drake Maye | QB | 33 | 82 | 49 | Out x0.65 |
| Carson Beck | QB | 45 | 3 | 42 | SF QB1 floor 45 |
| Tommy DeVito | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Daniel Jones | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Kyle Monangai | RB | 30 | 65 | 35 | Out x0.65; committee RB 30% cap 30; GUESS inputs |
| Tank Bigsby | RB | 30 | 63 | 33 | committee RB 19% cap 30 |
| Omarion Hampton | RB | 64 | 33 | 31 | buy-low: volume > points |
| Bucky Irving | RB | 55 | 86 | 31 | Out x0.65; GUESS inputs |
| Jayden Daniels | QB | 60 | 32 | 28 | SF QB1 floor 45; buy-low: volume > points |
| Baker Mayfield | QB | 45 | 18 | 27 | SF QB1 floor 45; buy-low: volume > points |
| Pat Bryant | WR | 71 | 98 | 27 | proj 85 / prod 98 / role 23 |
| Drew Lock | QB | 27 | 53 | 26 | IR x0.50; GUESS inputs |
| Tucker Kraft | TE | 17 | 42 | 25 | IR x0.50; GUESS inputs |

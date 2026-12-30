# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-30 05:00 PM EST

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
| 84 | -1 | Joe Burrow | CIN | 27.6 | QB1 | Healthy |  |  |
| 81 | — | Dak Prescott | DAL | 26.1 | QB1 | Healthy |  |  |
| 80 | +1 | Brock Purdy | SF | 26.5 | QB1 | Healthy |  |  |
| 77 | — | Jordan Love | GB | 24.9 | QB1 | Healthy |  |  |
| 73 | — | Caleb Williams | CHI | 22.7 | QB1 | Healthy |  |  |
| 69 | — | Patrick Mahomes | KC | 21.2 | QB1 | Healthy |  |  |
| 68 | +2 | Spencer Rattler | NO | 23.4 | QB1 | Healthy |  |  |
| 66 | — | Trevor Lawrence | JAX | 21.2 | QB1 | Healthy |  |  |
| 65 | -1 | Bryce Young | CAR | 22.4 | QB1 | Healthy |  |  |
| 62 | +1 | C.J. Stroud | HOU | 22.9 | QB1 | Healthy |  |  |
| 61 | -1 | Jared Goff | DET | 21.3 | QB1 | Healthy |  |  |
| 60 | — | Jayden Daniels | WAS | 18.1 | QB1 | Healthy |  |  |
| 60 | — | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 53 | -1 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 53 | -3 | Fernando Mendoza | LV | 18.7 | QB1 | Healthy |  |  |
| 50 | +10 | Jameis Winston | NYG | 18.6 | QB1 | Healthy |  | +10 vs last board; SF QB1 floor 45 |
| 49 | -1 | Anthony Richardson Sr. | IND | 22.3 | QB1 | Healthy |  |  |
| 49 | -2 | Bo Nix | DEN | 18.2 | QB1 | Healthy |  |  |
| 47 | -1 | Shedeur Sanders | CLE | 18.7 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.3 | QB1 | Healthy |  |  |
| 45 | — | Carson Beck | ARI | 3.0 | QB1 | Healthy |  |  |
| 45 | — | Daniel Jones | ATL | 10.1 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 17.2 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 17.3 | QB1 | Healthy |  |  |
| 45 | -2 | Sam Darnold | SEA | 18.5 | QB1 | Healthy |  |  |
| 33 | — | Drake Maye | NE | 22.9 | QB1 | Out |  |  |
| 28 | -2 | Geno Smith | NYJ | 16.2 | QB1 | Questionable |  |  |
| 28 GUESS (27.95) | +1 | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 27 GUESS (27.08) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 23 GUESS (22.87) | -1 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 18 GUESS (17.75) | -1 | J.J. McCarthy | NYG | 14.3 | QB1 | Out |  | Out x0.65; buy-low: volume > points; GUESS inputs |
| 17 GUESS (16.96) | -1 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 13 GUESS (12.71) | -1 | Malik Willis | MIA | 12.7 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 12 GUESS (12.38) | — | Will Howard | PIT | 0.6 | QB2 | Healthy |  | GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Chuba Hubbard | CAR | 21.6 | RB1 | Healthy |  |  |
| 92 | — | Jahmyr Gibbs | DET | 26.9 | RB1 | Questionable |  |  |
| 91 | -1 | Kenneth Walker III | KC | 20.8 | RB1 | Healthy |  |  |
| 90 | — | James Cook III | BUF | 17.4 | RB1 | Healthy |  |  |
| 89 | +5 | Bijan Robinson | ATL | 17.2 | RB1 | Healthy |  |  |
| 88 | — | Christian McCaffrey | SF | 19.3 | RB1 | Healthy |  |  |
| 82 | +2 | Tony Pollard | TEN | 15.5 | RB1 | Healthy |  |  |
| 80 | — | Jonathan Taylor | IND | 15.3 | RB1 | Healthy |  |  |
| 79 | — | Javonte Williams | DAL | 15.3 | RB1 | Healthy |  |  |
| 76 | — | D'Andre Swift | CHI | 15.5 | RB1-split | Healthy |  |  |
| 75 | +1 | Ashton Jeanty | LV | 14.5 | RB1 | Healthy |  |  |
| 75 | -1 | Jonah Coleman | DEN | 15.1 | RB1 | Healthy |  |  |
| 72 | — | Blake Corum | LAR | 13.1 | RB1-split | Healthy |  |  |
| 71 | -1 | Derrick Henry | BAL | 13.3 | RB1 | Healthy |  |  |
| 67 | — | Bhayshul Tuten | JAX | 14.2 | RB1-split | Healthy |  |  |
| 64 | — | Josh Jacobs | GB | 12.2 | RB1-split | Healthy |  |  |
| 64 | — | Omarion Hampton | LAC | 9.5 | RB1 | Healthy |  |  |
| 63 | — | Chase Brown | CIN | 10.9 | RB1 | Healthy |  |  |
| 61 | +1 | Cam Skattebo | NYG | 9.9 | RB1 | Healthy |  |  |
| 60 | -4 | Rhamondre Stevenson | NE | 12.1 | RB1-split | Questionable |  |  |
| 58 | -1 | Jaylen Warren | PIT | 11.3 | RB1 | Healthy |  |  |
| 55 GUESS (54.53) | — | Bucky Irving | TB | 17.0 | RB1 | Out |  | Out x0.65; GUESS inputs |
| 55 | — | Kyren Williams | LAR | 12.3 | RB1-split | Healthy |  |  |
| 54 | -1 | Braelon Allen | NYJ | 11.4 | RB1 | Healthy |  |  |
| 54 | — | Quinshon Judkins | CLE | 9.8 | RB1 | Healthy |  |  |
| 53 | -1 | Aaron Jones Sr. | MIN | 10.2 | RB1 | Healthy |  |  |
| 53 | — | Jacory Croskey-Merritt | WAS | 10.4 | RB1-split | Healthy |  |  |
| 45 | — | Travis Etienne Jr. | NO | 9.3 | RB1-split | Healthy |  |  |
| 41 | -1 | Woody Marks | HOU | 7.0 | RB1-split | Healthy |  |  |
| 39 | -1 | Emanuel Wilson | SEA | 11.8 | RB1-split | Healthy |  |  |
| 39 | -1 | Tyler Allgeier | ARI | 9.4 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 10.0 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.1 | committee | Healthy |  |  |
| 30 | — | Jeremiyah Love | ARI | 8.6 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 GUESS (30) | — | Kyle Monangai | CHI | 12.8 | committee | Out |  | Out x0.65; committee RB 30% cap 30; GUESS inputs |
| 30 | — | RJ Harvey | DEN | 10.1 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 20.9 | committee | Healthy |  |  |
| 30 | — | Tank Bigsby | PHI | 12.7 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 11.4 | committee | Questionable |  |  |
| 26 | +6 | Samaje Perine | CIN | — | committee | Healthy |  |  |
| 25 | -2 | J.K. Dobbins | JAX | 6.5 | committee | Healthy |  |  |
| 22 | -1 | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 18 | -1 | Rachaad White | WAS | 5.0 | committee | Healthy |  |  |
| 18 | — | Raheim Sanders | CLE | 6.0 | committee | Healthy |  |  |
| 15 | +1 | Chris Rodriguez Jr. | JAX | 6.0 | committee | Healthy |  |  |
| 13 GUESS (12.71) | -1 | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 11% cap 30; GUESS inputs |
| 13 | -1 | Devin Singletary | NYG | 4.3 | committee | Healthy |  |  |
| 11 GUESS (10.8) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 9 GUESS (8.87) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 15% cap 30; GUESS inputs |
| 7 | — | Isiah Pacheco | DET | — | committee | Questionable |  |  |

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
| 77 | — | Zay Flowers | BAL | 12.8 | WR1 | Healthy |  |  |
| 75 | — | Tee Higgins | CIN | 14.4 | WR2 | Healthy |  |  |
| 74 | +3 | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 71 | — | DeVonta Smith | PHI | 13.8 | WR1 | Healthy |  |  |
| 71 | — | Pat Bryant | DEN | 18.6 | WR1 | Healthy |  |  |
| 67 | +1 | Drake London | ATL | 12.1 | WR1 | Questionable |  |  |
| 67 | -1 | Parker Washington | JAX | 11.7 | WR1 | Healthy |  |  |
| 66 | +1 | Garrett Wilson | NYJ | 11.7 | WR1 | Healthy |  |  |
| 65 | +2 | Khalil Shakir | BUF | 14.4 | WR2 | Healthy |  |  |
| 60 | — | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 59 | — | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 59 | +1 | Nico Collins | HOU | 11.4 | WR1 | Healthy |  |  |
| 58 | — | DJ Moore | BUF | 11.5 | WR1 | Questionable |  |  |
| 55 | +1 | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 50 | +2 | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 48 | +1 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 47 | +1 | Jalen Coker | CAR | 9.5 | WR2 | Healthy |  |  |
| 46 | +1 | Ladd McConkey | LAC | 8.8 | WR1 | Healthy |  |  |
| 45 | +1 | Stefon Diggs | WAS | 9.4 | WR1 | Questionable |  |  |
| 42 | — | Jaylen Waddle | DEN | 7.6 | WR2 | Healthy |  |  |
| 41 | +2 | Rashee Rice | KC | 8.0 | WR1 | Healthy |  |  |
| 36 | +1 | Denzel Boston | CLE | 6.3 | WR1 | Healthy |  |  |
| 36 | -17 | Mike Evans | SF | 11.2 | WR1 | Questionable |  | -17 vs last board; Questionable x0.95 |
| 34 | +1 | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 33 | +2 | Jahan Dotson | ATL | 10.2 | WR2 | Healthy |  |  |
| 33 | +2 | Jordan Addison | MIN | 7.4 | WR2 | Healthy |  |  |
| 32 | +2 | Tre Tucker | LV | 7.1 | WR1 | Healthy |  |  |
| 29 | +1 | Marvin Harrison Jr. | HOU | 7.4 | WR2 | Healthy |  |  |
| 25 GUESS (25.19) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 24 | -10 | Deebo Samuel Sr. | SF | 10.1 | WR2 | Questionable |  | -10 vs last board; Questionable x0.95 |
| 23 | +1 | Adonai Mitchell | NYJ | 5.4 | WR | Healthy |  |  |
| 21 GUESS (20.99) | +1 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 19 | +1 | Keon Coleman | BUF | 4.3 | WR | Healthy |  |  |
| 18 | — | Courtland Sutton | DEN | 4.1 | WR | Healthy |  |  |
| 18 | -1 | Malachi Fields | NYG | 1.4 | WR2 | Healthy |  |  |
| 17 | +1 | Xavier Worthy | KC | 4.4 | WR | Questionable |  |  |
| 16 | +1 | Tank Dell | HOU | 5.6 | WR | Questionable |  |  |
| 14 | — | Jerry Jeudy | CLE | 4.5 | WR | Healthy |  |  |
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
| 73 | +4 | Tyler Warren | IND | 8.4 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.1 | TE1 | Healthy |  |  |
| 56 | -2 | Sam LaPorta | DET | 7.6 | TE1 | Healthy |  |  |
| 47 | — | Dalton Kincaid | BUF | 8.0 | TE1 | Questionable |  |  |
| 46 | -2 | Colston Loveland | CHI | 6.5 | TE1 | Healthy |  |  |
| 43 | — | AJ Barner | SEA | 8.2 | TE1 | Healthy |  |  |
| 43 | -2 | Kyle Pitts Sr. | ATL | 6.5 | TE1 | Questionable |  |  |
| 30 | — | Pat Freiermuth | PIT | 5.7 | TE1 | Questionable |  |  |
| 28 | — | Brenton Strange | JAX | 4.7 | TE1 | Healthy |  |  |
| 26 | +2 | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 23 | — | Mark Andrews | BAL | 3.4 | TE1 | Healthy |  |  |
| 17 GUESS (16.64) | — | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 16 | -2 | Mike Gesicki | CIN | 4.2 | TE1 | Healthy |  |  |
| 10 | — | Tommy Tremble | CAR | -0.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 18% cap 30 |
| Davante Adams | WR | 21 | 85 | 64 | IR x0.50; GUESS inputs |
| Drake Maye | QB | 33 | 82 | 49 | Out x0.65 |
| Carson Beck | QB | 45 | 3 | 42 | SF QB1 floor 45 |
| Daniel Jones | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Kyle Monangai | RB | 30 | 65 | 35 | Out x0.65; committee RB 30% cap 30; GUESS inputs |
| Omarion Hampton | RB | 64 | 31 | 33 | buy-low: volume > points |
| Tank Bigsby | RB | 30 | 62 | 32 | committee RB 19% cap 30 |
| Jayden Daniels | QB | 60 | 29 | 31 | SF QB1 floor 45; buy-low: volume > points |
| Bucky Irving | RB | 55 | 85 | 30 | Out x0.65; GUESS inputs |
| Baker Mayfield | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points |
| Pat Bryant | WR | 71 | 98 | 27 | proj 85 / prod 98 / role 23 |
| Samaje Perine | RB | 26 | 0 | 26 | committee RB 37% cap 30; buy-low: volume > points |
| Drew Lock | QB | 27 | 53 | 26 | IR x0.50; GUESS inputs |
| Cam Skattebo | RB | 61 | 35 | 26 | buy-low: volume > points |

# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-23 05:00 PM EST

- **NFL week:** 16
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-23 week 16 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 87 | — | Josh Allen | BUF | 27.8 | QB1 | Healthy |  |  |
| 82 | — | Brock Purdy | SF | 28.2 | QB1 | Healthy |  |  |
| 79 | — | Dak Prescott | DAL | 26.0 | QB1 | Healthy |  |  |
| 78 | — | Joe Burrow | CIN | 27.5 | QB1 | Questionable |  |  |
| 77 | — | Jordan Love | GB | 25.2 | QB1 | Healthy |  |  |
| 75 | — | Caleb Williams | CHI | 23.9 | QB1 | Healthy |  |  |
| 66 | — | Jared Goff | DET | 21.8 | QB1 | Healthy |  |  |
| 66 | — | Patrick Mahomes | KC | 21.4 | QB1 | Healthy |  |  |
| 65 | — | C.J. Stroud | HOU | 23.2 | QB1 | Healthy |  |  |
| 64 | -1 | Bryce Young | CAR | 22.9 | QB1 | Healthy |  |  |
| 63 | — | Trevor Lawrence | JAX | 21.4 | QB1 | Questionable |  |  |
| 62 | -2 | Cam Ward | TEN | 23.2 | QB1 | Healthy |  |  |
| 60 | — | Kirk Cousins | MIN | 21.4 | QB1 | Healthy |  |  |
| 59 | +1 | Fernando Mendoza | LV | 20.2 | QB1 | Healthy |  |  |
| 52 | — | Jayden Daniels | WAS | 18.3 | QB1 | Healthy |  |  |
| 48 | — | Shedeur Sanders | CLE | 19.2 | QB1 | Healthy |  |  |
| 47 | — | Bo Nix | DEN | 18.0 | QB1 | Healthy |  |  |
| 45 | — | Anthony Richardson Sr. | IND | 22.3 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.2 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.4 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.9 | QB1 | Healthy |  |  |
| 45 | — | Malik Willis | MIA | 13.4 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.1 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 19.0 | QB1 | Healthy |  |  |
| 45 | — | Spencer Rattler | NO | 16.3 | QB1 | Healthy |  |  |
| 29 | — | Drake Maye | NE | 22.9 | QB1 | Out |  |  |
| 27 GUESS (26.57) | +1 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (26.38) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 23 GUESS (22.93) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 20 | -12 | Tommy DeVito | NE | 4.8 | QB1 | Questionable |  | -12 vs last board; Questionable x0.95; buy-low: volume > points |
| 16 GUESS (15.58) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 9 GUESS (8.57) | — | Quinn Ewers | JAX | 2.9 | QB2 | Questionable |  | Questionable x0.95; backup QB cap 25; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 96 | — | Jahmyr Gibbs | DET | 27.2 | RB1 | Healthy |  |  |
| 92 | — | Chuba Hubbard | CAR | 22.0 | RB1 | Healthy |  |  |
| 91 | — | James Cook III | BUF | 17.8 | RB1 | Healthy |  |  |
| 89 | — | Kenneth Walker III | KC | 21.3 | RB1 | Healthy |  |  |
| 87 | — | Christian McCaffrey | SF | 20.1 | RB1 | Healthy |  |  |
| 84 | — | Bijan Robinson | ATL | 17.2 | RB1 | Questionable |  |  |
| 83 | +1 | Jonathan Taylor | IND | 15.5 | RB1 | Healthy |  |  |
| 82 | +1 | Javonte Williams | DAL | 16.0 | RB1 | Healthy |  |  |
| 81 | +1 | Tony Pollard | TEN | 15.3 | RB1 | Healthy |  |  |
| 79 | +1 | Derrick Henry | BAL | 14.2 | RB1 | Healthy |  |  |
| 79 | +2 | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 73 | +1 | Ashton Jeanty | LV | 14.0 | RB1 | Healthy |  |  |
| 68 | +1 | Blake Corum | LAR | 13.0 | RB1-split | Healthy |  |  |
| 67 | -2 | Bhayshul Tuten | JAX | 14.4 | RB1-split | Questionable |  |  |
| 64 | +1 | D'Andre Swift | CHI | 15.1 | RB1-split | Healthy |  |  |
| 63 | +1 | Jaylen Warren | PIT | 11.8 | RB1 | Healthy |  |  |
| 63 | — | Omarion Hampton | LAC | 9.4 | RB1 | Healthy |  |  |
| 61 | -20 | Bucky Irving | TB | 17.0 | RB1 | Doubtful |  | -20 vs last board; Doubtful x0.80 |
| 61 | -1 | Cam Skattebo | NYG | 10.5 | RB1 | Healthy |  |  |
| 61 | — | Chase Brown | CIN | 10.9 | RB1 | Questionable |  |  |
| 61 | -3 | Rhamondre Stevenson | NE | 12.5 | RB1 | Questionable |  |  |
| 55 | +1 | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 54 | — | Braelon Allen | NYJ | 10.8 | RB1 | Healthy |  |  |
| 51 | +1 | Travis Etienne Jr. | NO | 9.6 | RB1-split | Healthy |  |  |
| 49 | — | Aaron Jones Sr. | MIN | 10.1 | RB1 | Questionable |  |  |
| 43 | — | Quinshon Judkins | CLE | 10.2 | RB1 | Questionable |  |  |
| 41 | -1 | Jacory Croskey-Merritt | WAS | 9.3 | RB1-split | Healthy |  |  |
| 41 | — | Tyler Allgeier | ARI | 9.0 | RB1-split | Healthy |  |  |
| 39 | +15 | Emanuel Wilson | SEA | 11.5 | RB1-split | Healthy |  | +15 vs last board |
| 36 | +1 | Woody Marks | HOU | 6.7 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 10.3 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.5 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 13.5 | committee | Questionable |  |  |
| 30 | — | Kyle Monangai | CHI | 13.8 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.0 | committee | Healthy |  |  |
| 30 | — | Raheim Sanders | CLE | 11.2 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 21.3 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 11.4 | committee | Questionable |  |  |
| 26 | +1 | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 24 | — | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 24 GUESS (23.96) | -26 | Saquon Barkley | PHI | 8.7 | RB1 | IR |  | -26 vs last board; IR x0.50; buy-low: volume > points; GUESS inputs |
| 19 | — | Rachaad White | WAS | 5.3 | committee | Healthy |  |  |
| 17 | — | Brian Robinson Jr. | ATL | 3.1 | committee | Healthy |  |  |
| 17 GUESS (16.63) | +1 | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.50; committee RB 25% cap 30; GUESS inputs |
| 15 | -1 | Chris Rodriguez Jr. | JAX | 6.4 | committee | Questionable |  |  |
| 14 | -1 | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 13 GUESS (12.74) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 11 GUESS (10.59) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |
| 9 GUESS (8.71) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 7 | — | Isiah Pacheco | DET | — | committee | Questionable |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 21.8 | WR1 | Healthy |  |  |
| 95 | — | CeeDee Lamb | DAL | 17.6 | WR1 | Healthy |  |  |
| 93 | — | Ja'Marr Chase | CIN | 16.2 | WR1 | Healthy |  |  |
| 86 | — | Amon-Ra St. Brown | DET | 15.4 | WR1 | Questionable |  |  |
| 85 | — | Justin Jefferson | MIN | 13.4 | WR1 | Healthy |  |  |
| 84 | — | Matthew Golden | GB | 14.6 | WR2 | Healthy |  |  |
| 80 | -1 | Tetairoa McMillan | CAR | 14.3 | WR1 | Healthy |  |  |
| 79 | -1 | Christian Watson | GB | 15.6 | WR1 | Questionable |  |  |
| 78 | -1 | Chris Olave | NO | 13.7 | WR1 | Healthy |  |  |
| 78 | -1 | Zay Flowers | BAL | 13.1 | WR1 | Healthy |  |  |
| 75 | -2 | DeVonta Smith | PHI | 14.7 | WR1 | Healthy |  |  |
| 75 | — | Malik Nabers | NYG | 11.8 | WR1 | Healthy |  |  |
| 73 | -1 | Tee Higgins | CIN | 15.1 | WR2 | Healthy |  |  |
| 71 | -1 | George Pickens | DAL | 12.9 | WR2 | Healthy |  |  |
| 70 | -1 | Parker Washington | JAX | 12.7 | WR1 | Healthy |  |  |
| 66 | -2 | Drake London | ATL | 12.1 | WR1 | Questionable |  |  |
| 66 | — | Pat Bryant | DEN | 16.9 | WR1 | Healthy |  |  |
| 61 | -1 | Garrett Wilson | NYJ | 10.9 | WR1 | Healthy |  |  |
| 60 | -2 | Luther Burden III | CHI | 11.2 | WR2 | Healthy |  |  |
| 59 | — | Carnell Tate | TEN | 11.6 | WR1 | Questionable |  |  |
| 59 | -1 | Jameson Williams | DET | 12.1 | WR2 | Healthy |  |  |
| 59 | -1 | Khalil Shakir | BUF | 13.5 | WR2 | Healthy |  |  |
| 58 | -1 | Nico Collins | HOU | 12.1 | WR1 | Healthy |  |  |
| 57 | -1 | DJ Moore | BUF | 11.4 | WR1 | Healthy |  |  |
| 50 | — | Mike Evans | SF | 11.2 | WR1 | Questionable |  |  |
| 50 | -2 | Rome Odunze | CHI | 10.8 | WR1 | Healthy |  |  |
| 47 | — | Jakobi Meyers | JAX | 8.8 | WR2 | Healthy |  |  |
| 46 | — | Stefon Diggs | WAS | 10.0 | WR1 | Questionable |  |  |
| 44 | -3 | DK Metcalf | PIT | 8.3 | WR1 | Healthy |  |  |
| 44 | — | Emeka Egbuka | TB | 8.3 | WR1 | Healthy |  |  |
| 44 | -1 | Ladd McConkey | LAC | 8.9 | WR1 | Healthy |  |  |
| 43 | — | Jalen Coker | CAR | 9.3 | WR2 | Healthy |  |  |
| 40 | — | Jaylen Waddle | DEN | 7.7 | WR2 | Healthy |  |  |
| 36 | +1 | Tre Tucker | LV | 7.8 | WR1 | Healthy |  |  |
| 35 | -1 | Rashee Rice | KC | 7.4 | WR1 | Healthy |  |  |
| 34 | — | Deebo Samuel Sr. | SF | 10.1 | WR2 | Questionable |  |  |
| 32 GUESS (31.53) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 31 | — | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 30 | — | Jordan Addison | MIN | 7.7 | WR2 | Healthy |  |  |
| 29 | +1 | Denzel Boston | CLE | 5.2 | WR2 | Healthy |  |  |
| 29 | — | Keenan Allen | SF | 6.9 | WR | Healthy |  |  |
| 25 | +1 | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 25 GUESS (24.77) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 23 | — | Marvin Harrison Jr. | HOU | 6.7 | WR2 | Healthy |  |  |
| 19 | +1 | Xavier Worthy | KC | 4.7 | WR | Healthy |  |  |
| 18 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 18 | — | Keon Coleman | BUF | 4.6 | WR | Healthy |  |  |
| 18 | — | Malachi Fields | NYG | 1.5 | WR2 | Healthy |  |  |
| 14 | +1 | Tank Dell | HOU | 5.6 | WR | Questionable |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.1 | WR | Healthy |  |  |
| 13 | — | Jerry Jeudy | CLE | 4.7 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Trey McBride | ARI | 12.9 | TE1 | Healthy |  |  |
| 91 | +1 | Brock Bowers | LV | 14.7 | TE1 | Healthy |  |  |
| 81 | — | George Kittle | SF | 12.1 | TE1 | Healthy |  |  |
| 81 | — | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 77 | — | Harold Fannin Jr. | CLE | 9.4 | TE1 | Healthy |  |  |
| 72 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 67 | +1 | Tyler Warren | IND | 7.7 | TE1 | Healthy |  |  |
| 62 | +1 | Sam LaPorta | DET | 7.8 | TE1 | Healthy |  |  |
| 61 | +1 | T.J. Hockenson | MIN | 9.4 | TE1 | Questionable |  |  |
| 47 | +4 | Colston Loveland | CHI | 6.8 | TE1 | Healthy |  |  |
| 43 | — | Dalton Kincaid | BUF | 7.5 | TE1 | Healthy |  |  |
| 42 | -1 | Kyle Pitts Sr. | ATL | 6.6 | TE1 | Questionable |  |  |
| 41 | +2 | AJ Barner | SEA | 8.0 | TE1 | Healthy |  |  |
| 39 | +2 | Michael Mayer | LV | 8.0 | TE2 | Healthy |  |  |
| 34 | +4 | Brenton Strange | JAX | 4.5 | TE1 | Healthy |  |  |
| 29 | +2 | Pat Freiermuth | PIT | 5.7 | TE1 | Healthy |  |  |
| 27 | +2 | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 19 | +1 | Mark Andrews | BAL | 2.9 | TE1 | Healthy |  |  |
| 17 GUESS (17.13) | +1 | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 12 | +2 | Mike Gesicki | CIN | 2.5 | TE1 | Healthy |  |  |
| 12 | -4 | Tommy Tremble | CAR | — | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 11% cap 30 |
| Davante Adams | WR | 32 | 82 | 50 | IR x0.50; GUESS inputs |
| Drake Maye | QB | 29 | 72 | 43 | Out x0.65 |
| Malik Willis | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Kyle Monangai | RB | 30 | 67 | 37 | committee RB 30% cap 30 |
| J.J. McCarthy | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Josh Jacobs | RB | 30 | 65 | 35 | Questionable x0.95; committee RB 38% cap 30 |
| Baker Mayfield | QB | 45 | 12 | 32 | SF QB1 floor 45; buy-low: volume > points |
| Omarion Hampton | RB | 63 | 31 | 32 | buy-low: volume > points |
| Pat Bryant | WR | 66 | 96 | 30 | proj 80 / prod 96 / role 12 |
| Spencer Rattler | QB | 45 | 16 | 29 | SF QB1 floor 45 |
| Justin Herbert | QB | 45 | 19 | 26 | SF QB1 floor 45; buy-low: volume > points |
| Drew Lock | QB | 27 | 53 | 26 | IR x0.50; GUESS inputs |
| Bucky Irving | RB | 61 | 86 | 25 | -20 vs last board; Doubtful x0.80 |
| Rico Dowdle | RB | 26 | 2 | 24 | committee RB 27% cap 30; buy-low: volume > points |

# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-22 05:00 PM EST

- **NFL week:** 15
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-22 week 15 values 1.0.0`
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
| 78 | — | Dak Prescott | DAL | 26.0 | QB1 | Healthy |  |  |
| 78 | -4 | Joe Burrow | CIN | 27.5 | QB1 | Questionable |  |  |
| 78 | — | Jordan Love | GB | 25.2 | QB1 | Healthy |  |  |
| 77 | +2 | Caleb Williams | CHI | 23.9 | QB1 | Healthy |  |  |
| 69 | +2 | Bryce Young | CAR | 22.9 | QB1 | Healthy |  |  |
| 67 | — | Patrick Mahomes | KC | 21.4 | QB1 | Healthy |  |  |
| 66 | -1 | C.J. Stroud | HOU | 23.2 | QB1 | Healthy |  |  |
| 66 | +1 | Cam Ward | TEN | 23.2 | QB1 | Healthy |  |  |
| 65 | +2 | Jared Goff | DET | 21.8 | QB1 | Healthy |  |  |
| 63 | +1 | Kirk Cousins | MIN | 21.4 | QB1 | Healthy |  |  |
| 58 | +2 | Fernando Mendoza | LV | 20.2 | QB1 | Healthy |  |  |
| 51 | — | Jayden Daniels | WAS | 18.3 | QB1 | Questionable |  |  |
| 50 | +1 | Bo Nix | DEN | 18.0 | QB1 | Healthy |  |  |
| 49 | +2 | Shedeur Sanders | CLE | 19.2 | QB1 | Healthy |  |  |
| 48 | +1 | Sam Darnold | SEA | 19.0 | QB1 | Healthy |  |  |
| 45 | — | Anthony Richardson Sr. | IND | 22.3 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.2 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.4 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.9 | QB1 | Healthy |  |  |
| 45 | — | Malik Willis | MIA | 13.4 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.1 | QB1 | Healthy |  |  |
| 45 | — | Spencer Rattler | NO | 16.3 | QB1 | Healthy |  |  |
| 29 | -19 | Drake Maye | NE | 22.9 | QB1 | Out |  | -19 vs last board; Out x0.65 |
| 29 | -2 | Trevor Lawrence | JAX | 21.4 | QB1 | Out |  |  |
| 28 GUESS (27.5) | +1 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 27 GUESS (27.39) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 24 GUESS (24.06) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 16 GUESS (15.77) | +1 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 15 | — | Mason Rudolph | PIT | 16.3 | QB1 | Out |  |  |
| 12 | — | Quinn Ewers | JAX | 2.9 | QB2 | Healthy |  |  |
| 11 GUESS (11.42) | — | Michael Penix Jr. | ATL | 14.2 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 96 | — | Jahmyr Gibbs | DET | 27.2 | RB1 | Healthy |  |  |
| 92 | — | Chuba Hubbard | CAR | 22.0 | RB1 | Healthy |  |  |
| 91 | — | James Cook III | BUF | 17.8 | RB1 | Healthy |  |  |
| 89 | — | Kenneth Walker III | KC | 21.3 | RB1 | Healthy |  |  |
| 87 | — | Christian McCaffrey | SF | 20.1 | RB1 | Healthy |  |  |
| 84 | — | Bijan Robinson | ATL | 17.2 | RB1 | Questionable |  |  |
| 84 | — | Jonathan Taylor | IND | 15.5 | RB1 | Healthy |  |  |
| 83 | +1 | Tony Pollard | TEN | 15.3 | RB1 | Healthy |  |  |
| 81 | — | Javonte Williams | DAL | 16.0 | RB1 | Healthy |  |  |
| 78 | — | Derrick Henry | BAL | 14.2 | RB1 | Healthy |  |  |
| 78 | -2 | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 72 | — | Ashton Jeanty | LV | 14.0 | RB1 | Healthy |  |  |
| 69 | — | Blake Corum | LAR | 13.0 | RB1-split | Healthy |  |  |
| 66 | — | Bhayshul Tuten | JAX | 14.4 | RB1-split | Healthy |  |  |
| 65 | — | D'Andre Swift | CHI | 15.1 | RB1-split | Healthy |  |  |
| 64 | — | Rhamondre Stevenson | NE | 12.5 | RB1 | Healthy |  |  |
| 62 | — | Cam Skattebo | NYG | 10.5 | RB1 | Healthy |  |  |
| 62 | — | Chase Brown | CIN | 10.9 | RB1 | Questionable |  |  |
| 62 | — | Omarion Hampton | LAC | 9.4 | RB1 | Healthy |  |  |
| 61 | -2 | Jaylen Warren | PIT | 11.8 | RB1 | Healthy |  |  |
| 56 | — | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 53 | +4 | Braelon Allen | NYJ | 10.8 | RB1 | Healthy |  |  |
| 51 | +2 | Aaron Jones Sr. | MIN | 10.1 | RB1 | Healthy |  |  |
| 50 | — | Bucky Irving | TB | 17.0 | RB1 | Out |  |  |
| 50 | — | Travis Etienne Jr. | NO | 9.6 | RB1-split | Healthy |  |  |
| 42 | +1 | Tyler Allgeier | ARI | 9.0 | RB1-split | Healthy |  |  |
| 40 | +1 | Jacory Croskey-Merritt | WAS | 9.3 | RB1-split | Questionable |  |  |
| 35 | — | Woody Marks | HOU | 6.7 | RB1-split | Healthy |  |  |
| 32 | -1 | Saquon Barkley | PHI | 8.7 | RB1 | Out |  |  |
| 30 | — | Breece Hall | NYJ | 10.3 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.5 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 13.5 | committee | Questionable |  |  |
| 30 | — | Kyle Monangai | CHI | 13.8 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.0 | committee | Healthy |  |  |
| 30 | — | Raheim Sanders | CLE | 11.2 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 21.3 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 11.4 | committee | Out |  |  |
| 28 | — | Quinshon Judkins | CLE | 10.2 | RB1 | Out |  |  |
| 25 | — | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 25 | — | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 19 | — | Rachaad White | WAS | 5.3 | committee | Healthy |  |  |
| 17 | — | Brian Robinson Jr. | ATL | 3.1 | committee | Healthy |  |  |
| 16 | — | Chris Rodriguez Jr. | JAX | 6.4 | committee | Healthy |  |  |
| 15 | — | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 15 GUESS (15) | — | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.50; committee RB 25% cap 30; GUESS inputs |
| 14 GUESS (13.59) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 11 GUESS (11.42) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |
| 9 GUESS (8.75) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 5 | — | Isiah Pacheco | DET | — | committee | Out |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 21.8 | WR1 | Healthy |  |  |
| 95 | — | CeeDee Lamb | DAL | 17.6 | WR1 | Healthy |  |  |
| 93 | — | Ja'Marr Chase | CIN | 16.2 | WR1 | Healthy |  |  |
| 85 | -1 | Justin Jefferson | MIN | 13.4 | WR1 | Healthy |  |  |
| 84 | — | Matthew Golden | GB | 14.6 | WR2 | Healthy |  |  |
| 83 | +1 | Tetairoa McMillan | CAR | 14.3 | WR1 | Healthy |  |  |
| 80 | -5 | Christian Watson | GB | 15.6 | WR1 | Questionable |  |  |
| 80 | — | Zay Flowers | BAL | 13.1 | WR1 | Healthy |  |  |
| 79 | +2 | Chris Olave | NO | 13.7 | WR1 | Healthy |  |  |
| 74 | +2 | Malik Nabers | NYG | 11.8 | WR1 | Healthy |  |  |
| 74 | +1 | Tee Higgins | CIN | 15.1 | WR2 | Healthy |  |  |
| 72 | -1 | DeVonta Smith | PHI | 14.7 | WR1 | Questionable |  |  |
| 70 | -3 | George Pickens | DAL | 12.9 | WR2 | Healthy |  |  |
| 70 | — | Parker Washington | JAX | 12.7 | WR1 | Healthy |  |  |
| 66 | +1 | Pat Bryant | DEN | 16.9 | WR1 | Healthy |  |  |
| 63 | — | Garrett Wilson | NYJ | 10.9 | WR1 | Healthy |  |  |
| 62 | — | Luther Burden III | CHI | 11.2 | WR2 | Healthy |  |  |
| 60 | — | Jameson Williams | DET | 12.1 | WR2 | Healthy |  |  |
| 60 | +1 | Khalil Shakir | BUF | 13.5 | WR2 | Healthy |  |  |
| 60 | — | Nico Collins | HOU | 12.1 | WR1 | Healthy |  |  |
| 59 | — | Amon-Ra St. Brown | DET | 15.4 | WR1 | Out |  |  |
| 59 | +1 | DJ Moore | BUF | 11.4 | WR1 | Healthy |  |  |
| 53 | +1 | Rome Odunze | CHI | 10.8 | WR1 | Healthy |  |  |
| 51 | — | KC Concepcion Jr. | CLE | 10.6 | WR1 | Healthy |  |  |
| 49 | -1 | Drake London | ATL | 12.1 | WR1 | Out |  |  |
| 49 | +1 | Stefon Diggs | WAS | 10.0 | WR1 | Healthy |  |  |
| 47 | — | DK Metcalf | PIT | 8.3 | WR1 | Healthy |  |  |
| 47 | — | Emeka Egbuka | TB | 8.3 | WR1 | Healthy |  |  |
| 47 | — | Jakobi Meyers | JAX | 8.8 | WR2 | Healthy |  |  |
| 46 | +1 | Ladd McConkey | LAC | 8.9 | WR1 | Healthy |  |  |
| 43 | +1 | Carnell Tate | TEN | 11.6 | WR1 | Out |  |  |
| 43 | -1 | Jalen Coker | CAR | 9.3 | WR2 | Healthy |  |  |
| 41 | — | Jaylen Waddle | DEN | 7.7 | WR2 | Healthy |  |  |
| 35 | -1 | Mike Evans | SF | 11.2 | WR1 | Out |  |  |
| 35 | -1 | Rashee Rice | KC | 7.4 | WR1 | Healthy |  |  |
| 34 | — | Deebo Samuel Sr. | SF | 10.1 | WR2 | Questionable |  |  |
| 34 | — | Tre Tucker | LV | 7.8 | WR1 | Healthy |  |  |
| 31 | +1 | Jordan Addison | MIN | 7.7 | WR2 | Healthy |  |  |
| 31 | — | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 29 | — | Josh Downs | KC | 6.8 | WR2 | Healthy |  |  |
| 29 | — | Keenan Allen | SF | 6.9 | WR | Healthy |  |  |
| 27 | -1 | Denzel Boston | CLE | 5.2 | WR2 | Healthy |  |  |
| 26 GUESS (25.51) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 25 GUESS (24.6) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 24 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 23 | — | Marvin Harrison Jr. | HOU | 6.7 | WR2 | Healthy |  |  |
| 18 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 18 | — | Keon Coleman | BUF | 4.6 | WR | Healthy |  |  |
| 18 | — | Xavier Worthy | KC | 4.7 | WR | Healthy |  |  |
| 17 | — | Malachi Fields | NYG | 1.5 | WR2 | Healthy |  |  |
| 14 | — | Tank Dell | HOU | 5.6 | WR | Questionable |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.1 | WR | Healthy |  |  |
| 12 | — | Jerry Jeudy | CLE | 4.7 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Trey McBride | ARI | 12.9 | TE1 | Healthy |  |  |
| 90 | — | Brock Bowers | LV | 14.7 | TE1 | Healthy |  |  |
| 81 | — | George Kittle | SF | 12.1 | TE1 | Healthy |  |  |
| 81 | — | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 77 | +2 | Harold Fannin Jr. | CLE | 9.4 | TE1 | Healthy |  |  |
| 72 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 64 | -2 | T.J. Hockenson | MIN | 9.4 | TE1 | Healthy |  |  |
| 62 | — | Tyler Warren | IND | 7.7 | TE1 | Questionable |  |  |
| 61 | — | Sam LaPorta | DET | 7.8 | TE1 | Healthy |  |  |
| 46 | — | Kyle Pitts Sr. | ATL | 6.6 | TE1 | Healthy |  |  |
| 45 | — | Dalton Kincaid | BUF | 7.5 | TE1 | Healthy |  |  |
| 41 | -2 | AJ Barner | SEA | 8.0 | TE1 | Healthy |  |  |
| 39 | +4 | Michael Mayer | LV | 8.0 | TE2 | Healthy |  |  |
| 31 | +8 | Pat Freiermuth | PIT | 5.7 | TE1 | Healthy |  | +8 vs last board |
| 28 | -2 | Brenton Strange | JAX | 4.5 | TE1 | Healthy |  |  |
| 25 | -6 | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 20 | — | Colston Loveland | CHI | 6.8 | TE1 | Out |  |  |
| 18 | — | Mark Andrews | BAL | 2.9 | TE1 | Healthy |  |  |
| 17 GUESS (17) | -1 | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 10 | — | Mike Gesicki | CIN | 2.5 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 11% cap 30 |
| Davante Adams | WR | 25 | 83 | 58 | IR x0.50; GUESS inputs |
| Drake Maye | QB | 29 | 73 | 44 | -19 vs last board; Out x0.65 |
| Malik Willis | QB | 45 | 3 | 42 | SF QB1 floor 45; buy-low: volume > points |
| Kyle Monangai | RB | 30 | 67 | 37 | committee RB 30% cap 30 |
| J.J. McCarthy | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Bucky Irving | RB | 50 | 85 | 35 | Out x0.65 |
| Josh Jacobs | RB | 30 | 65 | 35 | Questionable x0.95; committee RB 38% cap 30 |
| Baker Mayfield | QB | 45 | 12 | 33 | SF QB1 floor 45; buy-low: volume > points |
| Trevor Lawrence | QB | 29 | 61 | 32 | Out x0.65 |
| Amon-Ra St. Brown | WR | 59 | 90 | 31 | Out x0.65 |
| Omarion Hampton | RB | 62 | 31 | 31 | buy-low: volume > points |
| Pat Bryant | WR | 66 | 96 | 30 | proj 81 / prod 96 / role 12 |
| Spencer Rattler | QB | 45 | 18 | 27 | SF QB1 floor 45 |
| Drew Lock | QB | 28 | 55 | 26 | IR x0.50; GUESS inputs |

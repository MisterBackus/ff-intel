# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-29 07:00 AM EST

- **NFL week:** 16
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-29 week 16 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | +1 | Josh Allen | BUF | 28.1 | QB1 | Healthy |  |  |
| 85 | +2 | Joe Burrow | CIN | 27.6 | QB1 | Healthy |  |  |
| 81 | +2 | Dak Prescott | DAL | 26.1 | QB1 | Healthy |  |  |
| 79 | -3 | Brock Purdy | SF | 26.5 | QB1 | Healthy |  |  |
| 77 | -1 | Jordan Love | GB | 24.9 | QB1 | Healthy |  |  |
| 73 | -2 | Caleb Williams | CHI | 22.7 | QB1 | Healthy |  |  |
| 68 | +1 | Patrick Mahomes | KC | 21.2 | QB1 | Healthy |  |  |
| 67 | — | Trevor Lawrence | JAX | 21.2 | QB1 | Healthy |  |  |
| 66 | — | C.J. Stroud | HOU | 22.9 | QB1 | Healthy |  |  |
| 65 | — | Bryce Young | CAR | 22.4 | QB1 | Healthy |  |  |
| 65 | -1 | Jared Goff | DET | 21.3 | QB1 | Healthy |  |  |
| 65 | +20 | Spencer Rattler | NO | 23.4 | QB1 | Healthy |  | +20 vs last board; SF QB1 floor 45 |
| 60 | -1 | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 58 | -6 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 56 | -4 | Fernando Mendoza | LV | 18.7 | QB1 | Healthy |  |  |
| 53 | — | Jayden Daniels | WAS | 18.1 | QB1 | Healthy |  |  |
| 49 | +1 | Bo Nix | DEN | 18.2 | QB1 | Healthy |  |  |
| 48 | +10 | Anthony Richardson Sr. | IND | 22.3 | QB1 | Questionable |  | +10 vs last board; Questionable x0.95 |
| 48 | -1 | Shedeur Sanders | CLE | 18.7 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.3 | QB1 | Healthy |  |  |
| 45 | — | Carson Beck | ARI | 3.0 | QB1 | Healthy |  |  |
| 45 | — | Daniel Jones | ATL | 10.1 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 17.2 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 17.3 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 18.5 | QB1 | Healthy |  |  |
| 45 | — | Tommy DeVito | NE | 3.4 | QB1 | Healthy |  |  |
| 36 | -9 | J.J. McCarthy | NYG | 14.3 | QB1 | Questionable |  | -9 vs last board; Questionable x0.95; buy-low: volume > points |
| 33 | +4 | Drake Maye | NE | 22.9 | QB1 | Out |  |  |
| 28 GUESS (27.61) | +1 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 27 GUESS (26.89) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 23 GUESS (23.25) | -1 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 17 GUESS (17.34) | -1 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 17 | — | Geno Smith | NYJ | 16.2 | QB1 | Out |  |  |
| 16 | -11 | Malik Willis | MIA | 12.7 | QB1 | Out |  | -11 vs last board; Out x0.65; buy-low: volume > points |
| 12 | — | Will Howard | PIT | 0.6 | QB2 | Healthy |  |  |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Chuba Hubbard | CAR | 21.6 | RB1 | Healthy |  |  |
| 92 | -4 | Jahmyr Gibbs | DET | 26.9 | RB1 | Questionable |  |  |
| 92 | +3 | Kenneth Walker III | KC | 20.8 | RB1 | Healthy |  |  |
| 91 | +1 | James Cook III | BUF | 17.4 | RB1 | Healthy |  |  |
| 88 | +1 | Christian McCaffrey | SF | 19.3 | RB1 | Healthy |  |  |
| 83 | +2 | Jonathan Taylor | IND | 15.3 | RB1 | Healthy |  |  |
| 83 | +4 | Tony Pollard | TEN | 15.5 | RB1 | Healthy |  |  |
| 82 | +2 | Javonte Williams | DAL | 15.3 | RB1 | Healthy |  |  |
| 76 | +3 | Ashton Jeanty | LV | 14.5 | RB1 | Healthy |  |  |
| 76 | +5 | D'Andre Swift | CHI | 15.5 | RB1-split | Healthy |  |  |
| 75 | -1 | Derrick Henry | BAL | 13.3 | RB1 | Healthy |  |  |
| 75 | -3 | Jonah Coleman | DEN | 15.1 | RB1 | Healthy |  |  |
| 70 | +1 | Bhayshul Tuten | JAX | 14.2 | RB1-split | Healthy |  |  |
| 69 | +2 | Blake Corum | LAR | 13.1 | RB1-split | Healthy |  |  |
| 65 | +2 | Omarion Hampton | LAC | 9.5 | RB1 | Healthy |  |  |
| 64 | +34 | Josh Jacobs | GB | 12.2 | RB1-split | Healthy |  | +34 vs last board |
| 64 | +1 | Rhamondre Stevenson | NE | 12.1 | RB1-split | Healthy |  |  |
| 63 | — | Cam Skattebo | NYG | 9.9 | RB1 | Healthy |  |  |
| 62 | -1 | Jaylen Warren | PIT | 11.3 | RB1 | Healthy |  |  |
| 58 | +3 | Braelon Allen | NYJ | 11.4 | RB1 | Healthy |  |  |
| 57 | — | Kyren Williams | LAR | 12.3 | RB1-split | Healthy |  |  |
| 56 | +3 | Aaron Jones Sr. | MIN | 10.2 | RB1 | Healthy |  |  |
| 55 GUESS (55.06) | -1 | Bucky Irving | TB | 17.0 | RB1 | Out |  | Out x0.65; GUESS inputs |
| 51 | — | Bijan Robinson | ATL | 17.2 | RB1 | Out |  |  |
| 51 | +8 | Jacory Croskey-Merritt | WAS | 10.4 | RB1-split | Healthy |  | +8 vs last board |
| 49 | — | Quinshon Judkins | CLE | 9.8 | RB1 | Healthy |  |  |
| 49 | -1 | Travis Etienne Jr. | NO | 9.3 | RB1-split | Healthy |  |  |
| 44 | +1 | Emanuel Wilson | SEA | 11.8 | RB1-split | Healthy |  |  |
| 44 | +1 | Tyler Allgeier | ARI | 9.4 | RB1-split | Healthy |  |  |
| 40 | — | Woody Marks | HOU | 7.0 | RB1-split | Questionable |  |  |
| 33 | — | Chase Brown | CIN | 10.9 | RB1 | Out |  |  |
| 30 | — | Breece Hall | NYJ | 10.0 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.1 | committee | Healthy |  |  |
| 30 | — | Jeremiyah Love | ARI | 8.6 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.1 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 20.9 | committee | Healthy |  |  |
| 30 | +6 | Tank Bigsby | PHI | 12.7 | committee | Healthy |  |  |
| 27 | +1 | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 26 | +1 | J.K. Dobbins | JAX | 6.5 | committee | Healthy |  |  |
| 26 | — | Zach Charbonnet | SEA | 11.4 | committee | Out |  |  |
| 24 | -1 | Kyle Monangai | CHI | 12.8 | committee | Out |  |  |
| 22 | -8 | Raheim Sanders | CLE | 6.0 | committee | Healthy |  | -8 vs last board; committee RB 19% cap 30 |
| 20 | +1 | Brian Robinson Jr. | ATL | 3.3 | committee | Healthy |  |  |
| 19 | -1 | Rachaad White | WAS | 5.0 | committee | Healthy |  |  |
| 17 | -1 | Chris Rodriguez Jr. | JAX | 6.0 | committee | Healthy |  |  |
| 14 GUESS (13.65) | +1 | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 11% cap 30; GUESS inputs |
| 14 | -1 | Devin Singletary | NYG | 4.3 | committee | Healthy |  |  |
| 11 GUESS (11.39) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 9 GUESS (9.12) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 15% cap 30; GUESS inputs |
| 5 | -2 | Isiah Pacheco | DET | — | committee | Out |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 21.8 | WR1 | Healthy |  |  |
| 94 | +1 | Ja'Marr Chase | CIN | 15.9 | WR1 | Healthy |  |  |
| 92 | +6 | Amon-Ra St. Brown | DET | 15.2 | WR1 | Healthy |  |  |
| 90 | — | CeeDee Lamb | DAL | 17.1 | WR1 | Questionable |  |  |
| 85 | +1 | Justin Jefferson | MIN | 13.1 | WR1 | Healthy |  |  |
| 84 | +1 | Matthew Golden | GB | 14.6 | WR2 | Healthy |  |  |
| 83 | +3 | Tetairoa McMillan | CAR | 14.5 | WR1 | Healthy |  |  |
| 82 | — | Christian Watson | GB | 15.1 | WR1 | Healthy |  |  |
| 78 | — | Chris Olave | NO | 13.8 | WR1 | Healthy |  |  |
| 78 | +6 | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 78 | — | Zay Flowers | BAL | 12.8 | WR1 | Healthy |  |  |
| 74 | -1 | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 74 | -1 | Tee Higgins | CIN | 14.4 | WR2 | Healthy |  |  |
| 71 | -3 | DeVonta Smith | PHI | 13.8 | WR1 | Healthy |  |  |
| 70 | +4 | Pat Bryant | DEN | 18.6 | WR1 | Healthy |  |  |
| 68 | -2 | Parker Washington | JAX | 11.7 | WR1 | Healthy |  |  |
| 64 | +4 | Garrett Wilson | NYJ | 11.7 | WR1 | Questionable |  |  |
| 64 | +3 | Khalil Shakir | BUF | 14.4 | WR2 | Healthy |  |  |
| 62 | +1 | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 61 | -2 | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 60 | -1 | Nico Collins | HOU | 11.4 | WR1 | Healthy |  |  |
| 58 | +1 | DJ Moore | BUF | 11.5 | WR1 | Questionable |  |  |
| 55 | +2 | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 49 | +3 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 48 | -1 | Stefon Diggs | WAS | 9.4 | WR1 | Healthy |  |  |
| 47 | +2 | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 47 | +2 | Jalen Coker | CAR | 9.5 | WR2 | Healthy |  |  |
| 47 | — | Ladd McConkey | LAC | 8.8 | WR1 | Healthy |  |  |
| 43 | +1 | Jaylen Waddle | DEN | 7.6 | WR2 | Healthy |  |  |
| 41 | +3 | Rashee Rice | KC | 8.0 | WR1 | Healthy |  |  |
| 35 | +5 | Denzel Boston | CLE | 6.3 | WR1 | Questionable |  |  |
| 34 | — | Jordan Addison | MIN | 7.4 | WR2 | Healthy |  |  |
| 34 | +2 | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 33 | +14 | Jahan Dotson | ATL | 10.2 | WR2 | Healthy |  | +14 vs last board |
| 32 | -5 | Drake London | ATL | 12.1 | WR1 | Out |  |  |
| 32 | -7 | Tre Tucker | LV | 7.1 | WR1 | Healthy |  |  |
| 29 | — | Mike Evans | SF | 11.2 | WR1 | Out |  |  |
| 28 | +3 | Marvin Harrison Jr. | HOU | 7.4 | WR2 | Healthy |  |  |
| 26 GUESS (25.57) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 25 | -2 | Adonai Mitchell | NYJ | 5.4 | WR | Healthy |  |  |
| 23 | +1 | Malachi Fields | NYG | 1.4 | WR2 | Healthy |  |  |
| 19 | -1 | Courtland Sutton | DEN | 4.1 | WR | Healthy |  |  |
| 19 GUESS (18.73) | +1 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 19 | — | Deebo Samuel Sr. | SF | 10.1 | WR2 | Out |  |  |
| 19 | — | Keon Coleman | BUF | 4.3 | WR | Healthy |  |  |
| 18 | -2 | Xavier Worthy | KC | 4.4 | WR | Healthy |  |  |
| 15 | +1 | Jerry Jeudy | CLE | 4.5 | WR | Healthy |  |  |
| 12 | — | Brian Thomas Jr. | JAX | 3.1 | WR | Questionable |  |  |
| 8 | — | Tank Dell | HOU | 5.6 | WR | Out |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | +1 | Trey McBride | ARI | 12.2 | TE1 | Healthy |  |  |
| 92 | +2 | Brock Bowers | LV | 14.7 | TE1 | Healthy |  |  |
| 85 | +4 | Isaiah Likely | NYG | 11.9 | TE1 | Healthy |  |  |
| 78 | -3 | George Kittle | SF | 11.6 | TE1 | Healthy |  |  |
| 77 | +1 | Harold Fannin Jr. | CLE | 9.4 | TE1 | Healthy |  |  |
| 73 | +2 | Travis Kelce | KC | 10.7 | TE1 | Healthy |  |  |
| 71 | +5 | Tyler Warren | IND | 8.4 | TE1 | Healthy |  |  |
| 65 | +2 | T.J. Hockenson | MIN | 9.1 | TE1 | Healthy |  |  |
| 58 | -3 | Sam LaPorta | DET | 7.6 | TE1 | Healthy |  |  |
| 47 | +8 | Dalton Kincaid | BUF | 8.0 | TE1 | Questionable |  | +8 vs last board; Questionable x0.95 |
| 47 | +1 | Kyle Pitts Sr. | ATL | 6.5 | TE1 | Healthy |  |  |
| 46 | -1 | Colston Loveland | CHI | 6.5 | TE1 | Healthy |  |  |
| 41 | — | AJ Barner | SEA | 8.2 | TE1 | Healthy |  |  |
| 32 | +1 | Brenton Strange | JAX | 4.7 | TE1 | Healthy |  |  |
| 26 | +1 | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 25 | +2 | Mark Andrews | BAL | 3.4 | TE1 | Healthy |  |  |
| 20 | +6 | Mike Gesicki | CIN | 4.2 | TE1 | Healthy |  |  |
| 19 GUESS (18.55) | +1 | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 12 | +1 | Pat Freiermuth | PIT | 5.7 | TE1 | Out |  |  |
| 10 | -7 | Tommy Tremble | CAR | -0.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 19 | 85 | 66 | IR x0.50; GUESS inputs |
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 18% cap 30 |
| Drake Maye | QB | 33 | 82 | 49 | Out x0.65 |
| Carson Beck | QB | 45 | 3 | 42 | SF QB1 floor 45 |
| Kyle Monangai | RB | 24 | 65 | 41 | Out x0.65; committee RB 30% cap 30 |
| Tommy DeVito | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Bijan Robinson | RB | 51 | 88 | 37 | Out x0.65 |
| Daniel Jones | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Tank Bigsby | RB | 30 | 63 | 33 | committee RB 19% cap 30 |
| Drake London | WR | 32 | 65 | 33 | Out x0.65 |
| Omarion Hampton | RB | 65 | 33 | 32 | buy-low: volume > points |
| Bucky Irving | RB | 55 | 86 | 31 | Out x0.65; GUESS inputs |
| Pat Bryant | WR | 70 | 98 | 28 | proj 83 / prod 98 / role 23 |
| Baker Mayfield | QB | 45 | 18 | 27 | SF QB1 floor 45; buy-low: volume > points |
| Zach Charbonnet | RB | 26 | 53 | 27 | Out x0.65; committee RB 29% cap 30 |

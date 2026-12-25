# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-25 05:00 PM EST

- **NFL week:** 16
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-25 week 16 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 88 | — | Josh Allen | BUF | 27.8 | QB1 | Healthy |  |  |
| 83 | — | Brock Purdy | SF | 28.2 | QB1 | Healthy |  |  |
| 82 | — | Joe Burrow | CIN | 27.5 | QB1 | Healthy |  |  |
| 79 | — | Dak Prescott | DAL | 26.0 | QB1 | Healthy |  |  |
| 78 | — | Jordan Love | GB | 25.2 | QB1 | Healthy |  |  |
| 75 | — | Caleb Williams | CHI | 23.9 | QB1 | Healthy |  |  |
| 67 | — | Patrick Mahomes | KC | 21.4 | QB1 | Healthy |  |  |
| 67 | — | Trevor Lawrence | JAX | 21.4 | QB1 | Healthy |  |  |
| 66 | — | Bryce Young | CAR | 22.9 | QB1 | Healthy |  |  |
| 66 | — | C.J. Stroud | HOU | 23.2 | QB1 | Healthy |  |  |
| 66 | — | Jared Goff | DET | 21.8 | QB1 | Healthy |  |  |
| 64 | +1 | Cam Ward | TEN | 23.2 | QB1 | Healthy |  |  |
| 61 | — | Kirk Cousins | MIN | 21.4 | QB1 | Healthy |  |  |
| 59 | — | Fernando Mendoza | LV | 20.2 | QB1 | Healthy |  |  |
| 53 | — | Jayden Daniels | WAS | 18.3 | QB1 | Healthy |  |  |
| 48 | — | Bo Nix | DEN | 18.0 | QB1 | Healthy |  |  |
| 48 | — | Shedeur Sanders | CLE | 19.2 | QB1 | Healthy |  |  |
| 45 | — | Anthony Richardson Sr. | IND | 22.3 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 15.2 | QB1 | Healthy |  |  |
| 45 | — | Carson Beck | ARI | — | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.4 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.9 | QB1 | Healthy |  |  |
| 45 | — | Malik Willis | MIA | 13.4 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.1 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 19.0 | QB1 | Healthy |  |  |
| 45 | — | Spencer Rattler | NO | 16.3 | QB1 | Healthy |  |  |
| 30 | +1 | Drake Maye | NE | 22.9 | QB1 | Out |  |  |
| 27 GUESS (26.8) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (26.38) | -1 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 24 GUESS (23.97) | +1 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 20 | -1 | Tommy DeVito | NE | 4.8 | QB1 | Questionable |  |  |
| 16 GUESS (16.18) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 9 GUESS (8.57) | — | Quinn Ewers | JAX | 2.9 | QB2 | Questionable |  | Questionable x0.95; backup QB cap 25; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 96 | — | Jahmyr Gibbs | DET | 27.2 | RB1 | Healthy |  |  |
| 92 | — | Chuba Hubbard | CAR | 22.0 | RB1 | Healthy |  |  |
| 92 | +1 | James Cook III | BUF | 17.8 | RB1 | Healthy |  |  |
| 89 | — | Kenneth Walker III | KC | 21.3 | RB1 | Healthy |  |  |
| 87 | — | Christian McCaffrey | SF | 20.1 | RB1 | Healthy |  |  |
| 83 | — | Jonathan Taylor | IND | 15.5 | RB1 | Healthy |  |  |
| 82 | — | Javonte Williams | DAL | 16.0 | RB1 | Healthy |  |  |
| 81 | — | Tony Pollard | TEN | 15.3 | RB1 | Healthy |  |  |
| 80 | +1 | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 79 | — | Derrick Henry | BAL | 14.2 | RB1 | Healthy |  |  |
| 73 | — | Ashton Jeanty | LV | 14.0 | RB1 | Healthy |  |  |
| 69 | +1 | Blake Corum | LAR | 13.0 | RB1-split | Healthy |  |  |
| 68 | +1 | Bhayshul Tuten | JAX | 14.4 | RB1-split | Questionable |  |  |
| 66 | +1 | D'Andre Swift | CHI | 15.1 | RB1-split | Healthy |  |  |
| 64 | — | Omarion Hampton | LAC | 9.4 | RB1 | Healthy |  |  |
| 63 | — | Jaylen Warren | PIT | 11.8 | RB1 | Healthy |  |  |
| 62 | — | Rhamondre Stevenson | NE | 12.5 | RB1 | Questionable |  |  |
| 61 | — | Cam Skattebo | NYG | 10.5 | RB1 | Healthy |  |  |
| 61 | — | Chase Brown | CIN | 10.9 | RB1 | Questionable |  |  |
| 56 | — | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 55 | — | Braelon Allen | NYJ | 10.8 | RB1 | Healthy |  |  |
| 52 | — | Aaron Jones Sr. | MIN | 10.1 | RB1 | Healthy |  |  |
| 52 | -32 | Bijan Robinson | ATL | 17.2 | RB1 | Out |  | -32 vs last board; Out x0.65 |
| 51 | — | Travis Etienne Jr. | NO | 9.6 | RB1-split | Healthy |  |  |
| 50 | -12 | Bucky Irving | TB | 17.0 | RB1 | Out |  | -12 vs last board; Out x0.65 |
| 48 | +3 | Quinshon Judkins | CLE | 10.2 | RB1 | Healthy |  |  |
| 42 | — | Jacory Croskey-Merritt | WAS | 9.3 | RB1-split | Healthy |  |  |
| 42 | — | Tyler Allgeier | ARI | 9.0 | RB1-split | Healthy |  |  |
| 40 | -3 | Emanuel Wilson | SEA | 11.5 | RB1-split | Healthy |  |  |
| 37 | — | Woody Marks | HOU | 6.7 | RB1-split | Questionable |  |  |
| 30 | — | Breece Hall | NYJ | 10.3 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 9.5 | committee | Healthy |  |  |
| 30 | — | Jeremiyah Love | ARI | 8.0 | committee | Questionable |  |  |
| 30 | — | Jordan Mason | MIN | 7.4 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 13.5 | committee | Healthy |  |  |
| 30 | — | Kyle Monangai | CHI | 13.8 | committee | Out |  |  |
| 30 | — | RJ Harvey | DEN | 10.0 | committee | Healthy |  |  |
| 30 | — | Raheim Sanders | CLE | 11.2 | committee | Healthy |  |  |
| 30 | — | Sean Tucker | TB | 21.3 | committee | Healthy |  |  |
| 26 | — | Zach Charbonnet | SEA | 11.4 | committee | Out |  |  |
| 25 | — | Rico Dowdle | PIT | 4.0 | committee | Healthy |  |  |
| 24 | -1 | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 23 | +1 | Tank Bigsby | PHI | — | committee | Healthy |  |  |
| 19 | +1 | Brian Robinson Jr. | ATL | 3.1 | committee | Healthy |  |  |
| 19 | -1 | Rachaad White | WAS | 5.3 | committee | Healthy |  |  |
| 17 | — | Chris Rodriguez Jr. | JAX | 6.4 | committee | Healthy |  |  |
| 15 | — | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 13 GUESS (12.79) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 11 GUESS (10.83) | — | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |
| 9 GUESS (8.92) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 16% cap 30; GUESS inputs |
| 7 | — | Isiah Pacheco | DET | — | committee | Questionable |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 21.8 | WR1 | Healthy |  |  |
| 95 | — | CeeDee Lamb | DAL | 17.6 | WR1 | Healthy |  |  |
| 93 | — | Ja'Marr Chase | CIN | 16.2 | WR1 | Healthy |  |  |
| 86 | — | Amon-Ra St. Brown | DET | 15.4 | WR1 | Questionable |  |  |
| 84 | — | Justin Jefferson | MIN | 13.4 | WR1 | Healthy |  |  |
| 84 | +1 | Matthew Golden | GB | 14.6 | WR2 | Healthy |  |  |
| 83 | — | Christian Watson | GB | 15.6 | WR1 | Healthy |  |  |
| 80 | — | Tetairoa McMillan | CAR | 14.3 | WR1 | Healthy |  |  |
| 79 | +1 | Zay Flowers | BAL | 13.1 | WR1 | Healthy |  |  |
| 78 | -1 | Chris Olave | NO | 13.7 | WR1 | Healthy |  |  |
| 75 | — | Malik Nabers | NYG | 11.8 | WR1 | Healthy |  |  |
| 74 | +1 | DeVonta Smith | PHI | 14.7 | WR1 | Healthy |  |  |
| 74 | +1 | Tee Higgins | CIN | 15.1 | WR2 | Healthy |  |  |
| 72 | +1 | George Pickens | DAL | 12.9 | WR2 | Healthy |  |  |
| 71 | +1 | Parker Washington | JAX | 12.7 | WR1 | Healthy |  |  |
| 66 | — | Pat Bryant | DEN | 16.9 | WR1 | Healthy |  |  |
| 64 | +2 | Garrett Wilson | NYJ | 10.9 | WR1 | Healthy |  |  |
| 63 | +2 | Luther Burden III | CHI | 11.2 | WR2 | Healthy |  |  |
| 62 | +2 | Jameson Williams | DET | 12.1 | WR2 | Healthy |  |  |
| 62 | +2 | Khalil Shakir | BUF | 13.5 | WR2 | Healthy |  |  |
| 61 | +2 | DJ Moore | BUF | 11.4 | WR1 | Healthy |  |  |
| 61 | +2 | Nico Collins | HOU | 12.1 | WR1 | Healthy |  |  |
| 53 | +2 | Rome Odunze | CHI | 10.8 | WR1 | Healthy |  |  |
| 51 | +2 | Stefon Diggs | WAS | 10.0 | WR1 | Healthy |  |  |
| 48 | +1 | DK Metcalf | PIT | 8.3 | WR1 | Healthy |  |  |
| 47 | +2 | Ladd McConkey | LAC | 8.9 | WR1 | Healthy |  |  |
| 44 | +1 | Emeka Egbuka | TB | 8.3 | WR1 | Healthy |  |  |
| 43 | +2 | Jalen Coker | CAR | 9.3 | WR2 | Questionable |  |  |
| 43 | +3 | Jaylen Waddle | DEN | 7.7 | WR2 | Healthy |  |  |
| 38 | -28 | Drake London | ATL | 12.1 | WR1 | Out |  | -28 vs last board; Out x0.65; buy-low: volume > points |
| 38 | +3 | Rashee Rice | KC | 7.4 | WR1 | Healthy |  |  |
| 37 | +1 | Tre Tucker | LV | 7.8 | WR1 | Healthy |  |  |
| 32 | +2 | Jordan Addison | MIN | 7.7 | WR2 | Healthy |  |  |
| 32 | — | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 31 | +1 | Keenan Allen | SF | 6.9 | WR | Healthy |  |  |
| 30 | +1 | Denzel Boston | CLE | 5.2 | WR1 | Healthy |  |  |
| 29 | -23 | Mike Evans | SF | 11.2 | WR1 | Out |  | -23 vs last board; Out x0.65 |
| 26 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 26 GUESS (25.96) | +1 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 25 GUESS (24.59) | +1 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 24 | — | Marvin Harrison Jr. | HOU | 6.7 | WR2 | Healthy |  |  |
| 20 | — | Xavier Worthy | KC | 4.7 | WR | Healthy |  |  |
| 19 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 19 | -15 | Deebo Samuel Sr. | SF | 10.1 | WR2 | Out |  | -15 vs last board; Out x0.65 |
| 19 | +3 | Jahan Dotson | ATL | — | WR2 | Healthy |  |  |
| 19 | — | Malachi Fields | NYG | 1.5 | WR2 | Healthy |  |  |
| 18 | — | Keon Coleman | BUF | 4.6 | WR | Healthy |  |  |
| 14 | — | Jerry Jeudy | CLE | 4.7 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.1 | WR | Healthy |  |  |
| 8 | — | Tank Dell | HOU | 5.6 | WR | Out |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | Trey McBride | ARI | 12.9 | TE1 | Healthy |  |  |
| 91 | — | Brock Bowers | LV | 14.7 | TE1 | Healthy |  |  |
| 81 | — | George Kittle | SF | 12.1 | TE1 | Healthy |  |  |
| 81 | — | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 77 | — | Harold Fannin Jr. | CLE | 9.4 | TE1 | Healthy |  |  |
| 72 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 67 | — | Tyler Warren | IND | 7.7 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.4 | TE1 | Healthy |  |  |
| 62 | — | Sam LaPorta | DET | 7.8 | TE1 | Healthy |  |  |
| 47 | — | Colston Loveland | CHI | 6.8 | TE1 | Healthy |  |  |
| 47 | +5 | Kyle Pitts Sr. | ATL | 6.6 | TE1 | Healthy |  |  |
| 41 | — | AJ Barner | SEA | 8.0 | TE1 | Healthy |  |  |
| 41 | -2 | Dalton Kincaid | BUF | 7.5 | TE1 | Healthy |  |  |
| 37 | — | Michael Mayer | LV | 8.0 | TE2 | Questionable |  |  |
| 32 | -2 | Brenton Strange | JAX | 4.5 | TE1 | Healthy |  |  |
| 28 | — | Pat Freiermuth | PIT | 5.7 | TE1 | Questionable |  |  |
| 27 | — | Chig Okonkwo | WAS | 3.9 | TE1 | Healthy |  |  |
| 19 | — | Mark Andrews | BAL | 2.9 | TE1 | Healthy |  |  |
| 17 GUESS (17.13) | — | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |
| 12 | — | Mike Gesicki | CIN | 2.5 | TE1 | Healthy |  |  |
| 11 | -1 | Tommy Tremble | CAR | — | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Sean Tucker | RB | 30 | 96 | 66 | committee RB 11% cap 30 |
| Davante Adams | WR | 25 | 81 | 56 | IR x0.50; GUESS inputs |
| Carson Beck | QB | 45 | 0 | 45 | SF QB1 floor 45 |
| Drake Maye | QB | 30 | 72 | 42 | Out x0.65 |
| Malik Willis | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Kyle Monangai | RB | 30 | 67 | 37 | Out x0.65; committee RB 30% cap 30 |
| J.J. McCarthy | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Bijan Robinson | RB | 52 | 88 | 36 | -32 vs last board; Out x0.65 |
| Bucky Irving | RB | 50 | 85 | 35 | -12 vs last board; Out x0.65 |
| Omarion Hampton | RB | 64 | 29 | 35 | buy-low: volume > points |
| Josh Jacobs | RB | 30 | 65 | 35 | committee RB 38% cap 30 |
| Baker Mayfield | QB | 45 | 12 | 32 | SF QB1 floor 45; buy-low: volume > points |
| Pat Bryant | WR | 66 | 96 | 30 | proj 82 / prod 96 / role 14 |
| Spencer Rattler | QB | 45 | 16 | 29 | SF QB1 floor 45 |
| Drew Lock | QB | 26 | 53 | 27 | IR x0.50; GUESS inputs |

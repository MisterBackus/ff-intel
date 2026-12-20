# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-20 05:00 PM EST

- **NFL week:** 15
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-20 week 15 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 86 | +1 | Josh Allen | BUF | 26.8 | QB1 | Healthy |  |  |
| 85 | — | Brock Purdy | SF | 28.1 | QB1 | Healthy |  |  |
| 84 | -1 | Joe Burrow | CIN | 27.9 | QB1 | Healthy |  |  |
| 79 | — | Dak Prescott | DAL | 25.9 | QB1 | Healthy |  |  |
| 78 | — | Jordan Love | GB | 24.7 | QB1 | Healthy |  |  |
| 70 | +1 | Caleb Williams | CHI | 22.9 | QB1 | Healthy |  |  |
| 70 | — | Patrick Mahomes | KC | 22.5 | QB1 | Healthy |  |  |
| 69 | -1 | C.J. Stroud | HOU | 24.0 | QB1 | Healthy |  |  |
| 66 | — | Jared Goff | DET | 22.9 | QB1 | Healthy |  |  |
| 62 | -1 | Cam Ward | TEN | 23.3 | QB1 | Healthy |  |  |
| 61 | — | Bryce Young | CAR | 21.6 | QB1 | Healthy |  |  |
| 59 | — | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 53 | +2 | Shedeur Sanders | CLE | 23.4 | QB1 | Healthy |  |  |
| 51 | +1 | Anthony Richardson Sr. | IND | 25.2 | QB1 | Healthy |  |  |
| 51 | -3 | Jayden Daniels | WAS | 18.2 | QB1 | Questionable |  |  |
| 48 | — | Bo Nix | DEN | 17.2 | QB1 | Healthy |  |  |
| 48 | +1 | Sam Darnold | SEA | 18.8 | QB1 | Healthy |  |  |
| 47 GUESS (46.88) | — | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 45 | — | Baker Mayfield | TB | 16.1 | QB1 | Healthy |  |  |
| 45 | — | Fernando Mendoza | LV | 17.0 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.9 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.1 | QB1 | Healthy |  |  |
| 45 | +22 | Malik Willis | MIA | 13.3 | QB1 | Healthy |  | +22 vs last board; SF QB1 floor 45; buy-low: volume > points |
| 45 | — | Mason Rudolph | PIT | — | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.0 | QB1 | Healthy |  |  |
| 45 | — | Spencer Rattler | NO | — | QB1 | Healthy |  |  |
| 31 | — | Trevor Lawrence | JAX | 21.4 | QB1 | Out |  |  |
| 27 GUESS (27.01) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (26.16) | -1 | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 24 GUESS (23.66) | +1 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 15 GUESS (14.72) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 13 | — | Quinn Ewers | JAX | — | QB2 | Healthy |  |  |
| 11 GUESS (10.92) | — | Michael Penix Jr. | ATL | 14.2 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 96 | — | Jahmyr Gibbs | DET | 27.1 | RB1 | Healthy |  |  |
| 92 | — | Chuba Hubbard | CAR | 21.8 | RB1 | Healthy |  |  |
| 92 | — | James Cook III | BUF | 18.3 | RB1 | Healthy |  |  |
| 89 | — | Kenneth Walker III | KC | 21.0 | RB1 | Healthy |  |  |
| 88 | — | Christian McCaffrey | SF | 19.8 | RB1 | Healthy |  |  |
| 87 | -1 | Jonathan Taylor | IND | 16.1 | RB1 | Healthy |  |  |
| 85 | -5 | Bijan Robinson | ATL | 17.7 | RB1 | Questionable |  |  |
| 84 | — | Javonte Williams | DAL | 16.6 | RB1 | Healthy |  |  |
| 83 | +1 | Tony Pollard | TEN | 15.2 | RB1 | Healthy |  |  |
| 81 | — | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 79 | -1 | Derrick Henry | BAL | 14.4 | RB1 | Healthy |  |  |
| 72 | — | Ashton Jeanty | LV | 13.4 | RB1 | Healthy |  |  |
| 67 | — | Bhayshul Tuten | JAX | 14.5 | RB1-split | Healthy |  |  |
| 67 | — | D'Andre Swift | CHI | 15.2 | RB1-split | Healthy |  |  |
| 66 | — | Jaylen Warren | PIT | 12.5 | RB1 | Healthy |  |  |
| 65 | -1 | Blake Corum | LAR | 12.3 | RB1-split | Healthy |  |  |
| 64 | — | Rhamondre Stevenson | NE | 12.4 | RB1-split | Healthy |  |  |
| 62 | -3 | Chase Brown | CIN | 11.0 | RB1 | Questionable |  |  |
| 62 | — | Omarion Hampton | LAC | 9.7 | RB1 | Healthy |  |  |
| 59 | -1 | Cam Skattebo | NYG | 9.8 | RB1 | Healthy |  |  |
| 55 | -1 | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 52 | — | Aaron Jones Sr. | MIN | 10.3 | RB1 | Healthy |  |  |
| 50 | — | Bucky Irving | TB | 17.0 | RB1 | Out |  |  |
| 47 | +1 | Travis Etienne Jr. | NO | 9.2 | RB1-split | Healthy |  |  |
| 46 | — | Braelon Allen | NYJ | 10.1 | RB1 | Healthy |  |  |
| 46 | -3 | Jacory Croskey-Merritt | WAS | 10.3 | RB1-split | Questionable |  |  |
| 44 | — | Tyler Allgeier | ARI | 9.2 | RB1-split | Healthy |  |  |
| 38 | — | Woody Marks | HOU | 7.3 | RB1-split | Healthy |  |  |
| 37 | +1 | Saquon Barkley | PHI | 8.9 | RB1 | Out |  |  |
| 30 | — | Breece Hall | NYJ | 10.9 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 10.1 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.9 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Healthy |  |  |
| 30 | — | Kyle Monangai | CHI | 14.2 | committee | Healthy |  |  |
| 30 | -2 | Quinshon Judkins | CLE | 10.2 | RB1 | Out |  |  |
| 30 | — | RJ Harvey | DEN | 10.2 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 12.1 | committee | Out |  |  |
| 25 | — | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 25 | — | Rico Dowdle | PIT | 3.9 | committee | Healthy |  |  |
| 20 | — | Rachaad White | WAS | 5.4 | committee | Healthy |  |  |
| 20 | +4 | Raheim Sanders | CLE | — | committee | Healthy |  |  |
| 18 | — | Chris Rodriguez Jr. | JAX | 6.8 | committee | Healthy |  |  |
| 16 | — | Brian Robinson Jr. | ATL | 2.2 | committee | Healthy |  |  |
| 16 | — | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 16 GUESS (16.04) | — | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.50; committee RB 27% cap 30; GUESS inputs |
| 14 GUESS (13.52) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 13 GUESS (12.57) | +1 | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 19% cap 30; GUESS inputs |
| 13 | — | Sean Tucker | TB | — | committee | Healthy |  |  |
| 9 GUESS (9.37) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |
| 5 | — | Isiah Pacheco | DET | — | committee | Out |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.3 | WR1 | Healthy |  |  |
| 96 | — | CeeDee Lamb | DAL | 18.7 | WR1 | Healthy |  |  |
| 95 | — | Amon-Ra St. Brown | DET | 16.2 | WR1 | Healthy |  |  |
| 91 | — | Ja'Marr Chase | CIN | 15.7 | WR1 | Healthy |  |  |
| 88 | — | Justin Jefferson | MIN | 13.3 | WR1 | Healthy |  |  |
| 86 | — | Christian Watson | GB | 15.7 | WR2 | Healthy |  |  |
| 86 | — | Matthew Golden | GB | 15.2 | WR1 | Healthy |  |  |
| 82 | — | Zay Flowers | BAL | 13.6 | WR1 | Healthy |  |  |
| 79 | +2 | Chris Olave | NO | 13.4 | WR1 | Healthy |  |  |
| 78 | — | Tetairoa McMillan | CAR | 13.0 | WR1 | Healthy |  |  |
| 73 | +1 | Parker Washington | JAX | 13.4 | WR1 | Healthy |  |  |
| 72 | — | George Pickens | DAL | 13.0 | WR2 | Healthy |  |  |
| 72 | — | Tee Higgins | CIN | 14.8 | WR2 | Healthy |  |  |
| 71 | — | DeVonta Smith | PHI | 14.3 | WR1 | Questionable |  |  |
| 70 | — | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 66 | +1 | Nico Collins | HOU | 12.6 | WR1 | Healthy |  |  |
| 62 | — | Garrett Wilson | NYJ | 10.5 | WR1 | Healthy |  |  |
| 59 | — | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 59 | +1 | Pat Bryant | DEN | 15.9 | WR1 | Healthy |  |  |
| 58 | — | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 57 | +1 | KC Concepcion Jr. | CLE | 11.6 | WR1 | Healthy |  |  |
| 55 | — | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 53 | -29 | Drake London | ATL | 13.0 | WR1 | Out |  | -29 vs last board; Out x0.65; buy-low: volume > points |
| 52 | — | DJ Moore | BUF | 10.1 | WR1 | Healthy |  |  |
| 52 | — | Khalil Shakir | BUF | 11.7 | WR2 | Healthy |  |  |
| 50 | +3 | Jakobi Meyers | JAX | 10.0 | WR2 | Healthy |  |  |
| 48 | -1 | Emeka Egbuka | TB | 8.8 | WR1 | Healthy |  |  |
| 48 | — | Stefon Diggs | WAS | 10.0 | WR1 | Healthy |  |  |
| 47 | -26 | Carnell Tate | TEN | 12.6 | WR1 | Out |  | -26 vs last board; Out x0.65 |
| 47 | — | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 47 | — | Ladd McConkey | LAC | 9.5 | WR1 | Healthy |  |  |
| 45 | — | Jalen Coker | CAR | 9.8 | WR2 | Healthy |  |  |
| 40 | — | Jaylen Waddle | DEN | 7.5 | WR2 | Healthy |  |  |
| 38 | — | Rashee Rice | KC | 7.9 | WR1 | Healthy |  |  |
| 35 | — | Mike Evans | SF | 11.0 | WR1 | Out |  |  |
| 34 | — | Deebo Samuel Sr. | SF | 10.5 | WR2 | Questionable |  |  |
| 33 | — | Josh Downs | KC | 7.3 | WR2 | Healthy |  |  |
| 33 | — | Tre Tucker | LV | 7.7 | WR1 | Healthy |  |  |
| 32 | — | Keenan Allen | SF | 7.8 | WR | Healthy |  |  |
| 31 | — | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 29 | +1 | Denzel Boston | CLE | 5.6 | WR2 | Healthy |  |  |
| 27 GUESS (26.6) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (26.48) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 25 | — | Adonai Mitchell | NYJ | 6.4 | WR2 | Healthy |  |  |
| 25 | — | Jordan Addison | MIN | 6.3 | WR2 | Healthy |  |  |
| 22 | — | Marvin Harrison Jr. | HOU | 5.9 | WR2 | Healthy |  |  |
| 20 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 19 | — | Xavier Worthy | KC | 4.9 | WR | Healthy |  |  |
| 18 | — | Malachi Fields | NYG | 1.7 | WR2 | Healthy |  |  |
| 17 | — | Keon Coleman | BUF | 3.9 | WR | Healthy |  |  |
| 14 | — | Tank Dell | HOU | 5.0 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.4 | WR | Healthy |  |  |
| 13 | — | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | — | Trey McBride | ARI | 13.1 | TE1 | Healthy |  |  |
| 89 | — | Brock Bowers | LV | 14.6 | TE1 | Healthy |  |  |
| 83 | — | George Kittle | SF | 12.2 | TE1 | Healthy |  |  |
| 82 | — | Isaiah Likely | NYG | 12.0 | TE1 | Healthy |  |  |
| 72 | — | Harold Fannin Jr. | CLE | 9.0 | TE1 | Healthy |  |  |
| 71 | — | Travis Kelce | KC | 11.0 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.0 | TE1 | Questionable |  |  |
| 62 | -3 | Tyler Warren | IND | 7.6 | TE1 | Questionable |  |  |
| 61 | — | Sam LaPorta | DET | 8.2 | TE1 | Healthy |  |  |
| 47 | — | Dalton Kincaid | BUF | 8.1 | TE1 | Healthy |  |  |
| 43 | -2 | AJ Barner | SEA | 8.8 | TE1 | Healthy |  |  |
| 42 | -2 | Kyle Pitts Sr. | ATL | 6.0 | TE1 | Healthy |  |  |
| 36 | — | Michael Mayer | LV | 8.8 | TE2 | Healthy |  |  |
| 33 | +2 | Chig Okonkwo | WAS | 4.6 | TE1 | Healthy |  |  |
| 31 | +6 | Brenton Strange | JAX | 4.8 | TE1 | Healthy |  |  |
| 22 | — | Pat Freiermuth | PIT | 5.4 | TE1 | Healthy |  |  |
| 20 | — | Mike Gesicki | CIN | 4.9 | TE1 | Healthy |  |  |
| 19 | — | Mark Andrews | BAL | 2.7 | TE1 | Healthy |  |  |
| 18 | — | Colston Loveland | CHI | 6.8 | TE | Out |  |  |
| 17 GUESS (17.27) | -2 | Tucker Kraft | GB | 6.6 | TE | IR |  | IR x0.50; GUESS inputs |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 26 | 85 | 59 | IR x0.50; GUESS inputs |
| Malik Willis | QB | 45 | 0 | 45 | +22 vs last board; SF QB1 floor 45; buy-low: volume > points |
| Spencer Rattler | QB | 45 | 0 | 45 | SF QB1 floor 45 |
| Mason Rudolph | QB | 45 | 0 | 45 | SF QB1 floor 45 |
| Kyle Monangai | RB | 30 | 70 | 40 | committee RB 28% cap 30 |
| J.J. McCarthy | QB | 45 | 7 | 38 | SF QB1 floor 45; buy-low: volume > points |
| Bucky Irving | RB | 50 | 87 | 37 | Out x0.65 |
| Anthony Richardson Sr. | QB | 51 | 87 | 36 | SF QB1 floor 45 |
| Pat Bryant | WR | 59 | 94 | 35 | proj 63 / prod 94 / role 8 |
| Josh Jacobs | RB | 30 | 65 | 35 | committee RB 33% cap 30 |
| Justin Herbert | QB | 45 | 10 | 35 | SF QB1 floor 45; buy-low: volume > points |
| Baker Mayfield | QB | 45 | 13 | 32 | SF QB1 floor 45; buy-low: volume > points |
| Omarion Hampton | RB | 62 | 33 | 29 | buy-low: volume > points |
| Geno Smith | QB | 45 | 17 | 28 | SF QB1 floor 45; buy-low: volume > points |
| Chig Okonkwo | TE | 33 | 5 | 28 | buy-low: volume > points |

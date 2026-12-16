# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-16 07:00 AM EST

- **NFL week:** 15
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-16 week 15 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 85 | — | Joe Burrow | CIN | 27.9 | QB1 | Healthy |  |  |
| 85 | — | Josh Allen | BUF | 26.8 | QB1 | Healthy |  |  |
| 84 | — | Brock Purdy | SF | 28.1 | QB1 | Healthy |  |  |
| 79 | +14 | Dak Prescott | DAL | 25.9 | QB1 | Healthy |  | +14 vs last board; SF QB1 floor 45 |
| 78 | — | Jordan Love | GB | 24.7 | QB1 | Healthy |  |  |
| 68 | -2 | C.J. Stroud | HOU | 24.0 | QB1 | Healthy |  |  |
| 67 | -1 | Caleb Williams | CHI | 22.9 | QB1 | Healthy |  |  |
| 66 | -2 | Patrick Mahomes | KC | 22.5 | QB1 | Questionable |  |  |
| 65 | -4 | Jared Goff | DET | 22.9 | QB1 | Healthy |  |  |
| 63 | — | Trevor Lawrence | JAX | 21.4 | QB1 | Questionable |  |  |
| 62 | -1 | Cam Ward | TEN | 23.3 | QB1 | Healthy |  |  |
| 61 | -1 | Bryce Young | CAR | 21.6 | QB1 | Healthy |  |  |
| 59 | +1 | Kirk Cousins | MIN | 21.0 | QB1 | Healthy |  |  |
| 55 | — | Jayden Daniels | WAS | 18.2 | QB1 | Healthy |  |  |
| 48 | — | Bo Nix | DEN | 17.2 | QB1 | Healthy |  |  |
| 48 | +1 | Shedeur Sanders | CLE | 23.4 | QB1 | Healthy |  |  |
| 46 | +1 | Anthony Richardson Sr. | IND | 25.2 | QB1 | Healthy |  |  |
| 46 GUESS (46.27) | -1 | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 46 | -1 | Fernando Mendoza | LV | 17.0 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 16.1 | QB1 | Healthy |  |  |
| 45 GUESS (45) | +40 | Carson Wentz | MIN | 2.2 | QB1 | Healthy |  | +40 vs last board; SF QB1 floor 45; GUESS inputs |
| 45 | — | Geno Smith | NYJ | 16.9 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 14.9 | QB1 | Healthy |  |  |
| 45 | — | Joe Milton | PHI | 10.6 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 16.1 | QB1 | Healthy |  |  |
| 45 | — | Matthew Stafford | LAR | 18.0 | QB1 | Healthy |  |  |
| 45 | — | Sam Darnold | SEA | 18.8 | QB1 | Healthy |  |  |
| 27 GUESS (27.06) | -1 | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (26.23) | -7 | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 24 GUESS (23.54) | -4 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 21 | — | Tommy DeVito | NE | 4.8 | QB1 | Questionable |  |  |
| 16 GUESS (16.44) | -4 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 14 GUESS (13.53) | — | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |
| 12 GUESS (12.29) | -3 | Michael Penix Jr. | ATL | 14.2 | QB1 | IR |  | IR x0.50; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 92 | — | James Cook III | BUF | 18.3 | RB1 | Healthy |  |  |
| 91 | — | Bijan Robinson | ATL | 17.7 | RB1 | Healthy |  |  |
| 91 | +1 | Chuba Hubbard | CAR | 21.8 | RB1 | Healthy |  |  |
| 91 | +29 | Jahmyr Gibbs | DET | 27.1 | RB1 | Questionable |  | +29 vs last board; Questionable x0.95 |
| 89 | — | Kenneth Walker III | KC | 21.0 | RB1 | Healthy |  |  |
| 88 | — | Christian McCaffrey | SF | 19.8 | RB1 | Healthy |  |  |
| 87 | — | Bucky Irving | TB | 17.0 | RB1 | Healthy |  |  |
| 87 | — | Jonathan Taylor | IND | 16.1 | RB1 | Healthy |  |  |
| 82 | -1 | Tony Pollard | TEN | 15.2 | RB1 | Healthy |  |  |
| 81 | -1 | Derrick Henry | BAL | 14.4 | RB1 | Healthy |  |  |
| 80 | -1 | Jonah Coleman | DEN | 16.2 | RB1 | Healthy |  |  |
| 78 | +6 | Javonte Williams | DAL | 16.6 | RB1 | Questionable |  |  |
| 72 | -2 | Ashton Jeanty | LV | 13.4 | RB1 | Healthy |  |  |
| 68 | -1 | Jaylen Warren | PIT | 12.5 | RB1 | Healthy |  |  |
| 67 | +27 | D'Andre Swift | CHI | 15.2 | RB1-split | Healthy |  | +27 vs last board |
| 65 | +1 | Chase Brown | CIN | 11.0 | RB1 | Healthy |  |  |
| 64 | -1 | Blake Corum | LAR | 12.3 | RB1-split | Healthy |  |  |
| 64 | -1 | Omarion Hampton | LAC | 9.7 | RB1 | Healthy |  |  |
| 64 | -2 | Rhamondre Stevenson | NE | 12.4 | RB1-split | Healthy |  |  |
| 60 | — | Cam Skattebo | NYG | 9.8 | RB1 | Healthy |  |  |
| 57 | -1 | Kyren Williams | LAR | 12.7 | RB1-split | Healthy |  |  |
| 56 | -2 | Saquon Barkley | PHI | 8.9 | RB1 | Healthy |  |  |
| 53 | -1 | Aaron Jones Sr. | MIN | 10.3 | RB1 | Healthy |  |  |
| 52 | +18 | Quinshon Judkins | CLE | 10.2 | RB1 | Questionable |  | +18 vs last board; Questionable x0.95; buy-low: volume > points |
| 49 | — | Jacory Croskey-Merritt | WAS | 10.3 | RB1-split | Healthy |  |  |
| 47 | -1 | Travis Etienne Jr. | NO | 9.2 | RB1-split | Healthy |  |  |
| 46 | -1 | Braelon Allen | NYJ | 10.1 | RB1 | Healthy |  |  |
| 46 | +13 | Ollie Gordon II | MIA | 11.4 | RB1 | Doubtful |  | +13 vs last board; Doubtful x0.80 |
| 42 | +2 | Tyler Allgeier | ARI | 9.2 | RB1-split | Healthy |  |  |
| 39 | -2 | Woody Marks | HOU | 7.3 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 10.9 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 10.1 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.9 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.2 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 12.1 | committee | Healthy |  |  |
| 26 | — | J.K. Dobbins | JAX | 6.2 | committee | Healthy |  |  |
| 25 | -1 | Rico Dowdle | PIT | 3.9 | committee | Healthy |  |  |
| 23 | — | Rachaad White | WAS | 5.4 | committee | Healthy |  |  |
| 20 | +7 | Chris Rodriguez Jr. | JAX | 6.8 | committee | Healthy |  |  |
| 19 GUESS (18.51) | -2 | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.50; committee RB 27% cap 30; GUESS inputs |
| 16 | -2 | Devin Singletary | NYG | 5.5 | committee | Healthy |  |  |
| 15 | +4 | Sione Vaki | DET | 5.4 | committee | Questionable |  |  |
| 14 GUESS (13.9) | -1 | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 12% cap 30; GUESS inputs |
| 14 | — | Kaleb Johnson | GB | 2.5 | committee | Healthy |  |  |
| 13 GUESS (12.83) | -2 | Jadarian Price | SEA | 6.1 | committee | IR |  | IR x0.50; committee RB 19% cap 30; GUESS inputs |
| 12 | +4 | Kimani Vidal | LAC | 4.6 | committee | Doubtful |  |  |
| 11 GUESS (10.85) | -2 | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |
| 8 GUESS (7.74) | -1 | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.50; committee RB 18% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.3 | WR1 | Healthy |  |  |
| 95 | — | Amon-Ra St. Brown | DET | 16.2 | WR1 | Healthy |  |  |
| 92 | — | Ja'Marr Chase | CIN | 15.7 | WR1 | Healthy |  |  |
| 91 | +3 | CeeDee Lamb | DAL | 18.7 | WR1 | Questionable |  |  |
| 89 | — | Justin Jefferson | MIN | 13.3 | WR1 | Healthy |  |  |
| 86 | — | Matthew Golden | GB | 15.2 | WR1 | Healthy |  |  |
| 85 | -1 | Christian Watson | GB | 15.7 | WR2 | Healthy |  |  |
| 83 | — | Zay Flowers | BAL | 13.6 | WR1 | Healthy |  |  |
| 81 | -1 | Drake London | ATL | 13.0 | WR1 | Healthy |  |  |
| 76 | -3 | Chris Olave | NO | 13.4 | WR1 | Healthy |  |  |
| 76 | -3 | DeVonta Smith | PHI | 14.3 | WR1 | Healthy |  |  |
| 76 | -2 | Tetairoa McMillan | CAR | 13.0 | WR1 | Healthy |  |  |
| 73 | — | Tee Higgins | CIN | 14.8 | WR2 | Healthy |  |  |
| 71 | +10 | George Pickens | DAL | 13.0 | WR2 | Healthy |  | +10 vs last board |
| 71 | -1 | Malik Nabers | NYG | 11.3 | WR1 | Healthy |  |  |
| 69 | -2 | Carnell Tate | TEN | 12.6 | WR1 | Healthy |  |  |
| 69 | +28 | Parker Washington | JAX | 13.4 | WR | Questionable |  | +28 vs last board; Questionable x0.95 |
| 66 | -1 | Nico Collins | HOU | 12.6 | WR1 | Healthy |  |  |
| 65 | — | Garrett Wilson | NYJ | 10.5 | WR1 | Healthy |  |  |
| 61 | -1 | Luther Burden III | CHI | 10.7 | WR2 | Healthy |  |  |
| 57 | -4 | Jameson Williams | DET | 12.2 | WR2 | Healthy |  |  |
| 57 | — | KC Concepcion Jr. | CLE | 11.6 | WR1 | Healthy |  |  |
| 56 | — | Pat Bryant | DEN | 15.9 | WR2 | Healthy |  |  |
| 55 | — | Mike Evans | SF | 11.0 | WR1 | Questionable |  |  |
| 53 | -1 | DJ Moore | BUF | 10.1 | WR1 | Healthy |  |  |
| 53 | — | Khalil Shakir | BUF | 11.7 | WR2 | Healthy |  |  |
| 53 | -2 | Rome Odunze | CHI | 10.7 | WR1 | Healthy |  |  |
| 52 | — | Jakobi Meyers | JAX | 10.0 | WR1 | Healthy |  |  |
| 50 | +1 | DK Metcalf | PIT | 8.2 | WR1 | Healthy |  |  |
| 49 | -1 | Stefon Diggs | WAS | 10.0 | WR1 | Healthy |  |  |
| 48 | -1 | Ladd McConkey | LAC | 9.5 | WR1 | Healthy |  |  |
| 47 | -2 | Emeka Egbuka | TB | 8.8 | WR1 | Healthy |  |  |
| 46 | -2 | Jalen Coker | CAR | 9.8 | WR2 | Healthy |  |  |
| 41 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 38 | -1 | Rashee Rice | KC | 7.9 | WR1 | Healthy |  |  |
| 36 | +1 | Tre Tucker | LV | 7.7 | WR1 | Healthy |  |  |
| 35 | — | Deebo Samuel Sr. | SF | 10.5 | WR2 | Questionable |  |  |
| 33 GUESS (32.67) | +4 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 32 | — | Josh Downs | KC | 7.3 | WR2 | Healthy |  |  |
| 32 | — | Keenan Allen | SF | 7.8 | WR | Healthy |  |  |
| 31 | — | Makai Lemon | PHI | 6.2 | WR2 | Healthy |  |  |
| 29 | +10 | Denzel Boston | CLE | 5.6 | WR2 | Questionable |  | +10 vs last board; Questionable x0.95 |
| 27 | +1 | Jordan Addison | MIN | 6.3 | WR2 | Healthy |  |  |
| 27 GUESS (27.33) | -6 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.50; GUESS inputs |
| 26 | — | Adonai Mitchell | NYJ | 6.4 | WR2 | Healthy |  |  |
| 22 | — | Marvin Harrison Jr. | HOU | 5.9 | WR2 | Healthy |  |  |
| 20 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 19 | — | Xavier Worthy | KC | 4.9 | WR | Healthy |  |  |
| 18 | +2 | Malachi Fields | NYG | 1.7 | WR2 | Healthy |  |  |
| 16 | — | Keon Coleman | BUF | 3.9 | WR | Healthy |  |  |
| 14 GUESS (13.67) | -2 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 14 | — | Tank Dell | HOU | 5.0 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.4 | WR | Healthy |  |  |
| 13 | — | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | +5 | Trey McBride | ARI | 13.1 | TE1 | Healthy |  |  |
| 89 | — | Brock Bowers | LV | 14.6 | TE1 | Healthy |  |  |
| 83 | -2 | George Kittle | SF | 12.2 | TE1 | Healthy |  |  |
| 82 | -2 | Isaiah Likely | NYG | 12.0 | TE1 | Healthy |  |  |
| 72 | — | Harold Fannin Jr. | CLE | 9.0 | TE1 | Healthy |  |  |
| 71 | -2 | Travis Kelce | KC | 11.0 | TE1 | Healthy |  |  |
| 68 | — | T.J. Hockenson | MIN | 9.0 | TE1 | Healthy |  |  |
| 65 | — | Tyler Warren | IND | 7.6 | TE1 | Healthy |  |  |
| 61 | — | Sam LaPorta | DET | 8.2 | TE1 | Healthy |  |  |
| 47 | — | Dalton Kincaid | BUF | 8.1 | TE1 | Healthy |  |  |
| 43 | -2 | AJ Barner | SEA | 8.8 | TE1 | Healthy |  |  |
| 42 | +2 | Kyle Pitts Sr. | ATL | 6.0 | TE1 | Healthy |  |  |
| 36 | -2 | Michael Mayer | LV | 8.8 | TE2 | Healthy |  |  |
| 31 | — | Brenton Strange | JAX | 4.8 | TE1 | Healthy |  |  |
| 31 | -2 | Chig Okonkwo | WAS | 4.6 | TE1 | Healthy |  |  |
| 23 GUESS (23.41) | +7 | Tucker Kraft | GB | 6.6 | TE | Out |  | Out x0.65; GUESS inputs |
| 22 | -2 | Pat Freiermuth | PIT | 5.4 | TE1 | Healthy |  |  |
| 20 | -2 | Mike Gesicki | CIN | 4.9 | TE1 | Healthy |  |  |
| 19 | -2 | Mark Andrews | BAL | 2.7 | TE1 | Healthy |  |  |
| 18 | -1 | Colston Loveland | CHI | 6.8 | TE | Out |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 33 | 85 | 52 | IR x0.50; GUESS inputs |
| Carson Wentz | QB | 45 | 0 | 45 | +40 vs last board; SF QB1 floor 45; GUESS inputs |
| Anthony Richardson Sr. | QB | 46 | 88 | 42 | SF QB1 floor 45 |
| Josh Jacobs | RB | 30 | 71 | 41 | committee RB 30% cap 30 |
| Joe Milton | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Pat Bryant | WR | 56 | 94 | 38 | proj 55 / prod 94 / role 8 |
| Shedeur Sanders | QB | 48 | 79 | 31 | SF QB1 floor 45 |
| Zach Charbonnet | RB | 30 | 60 | 30 | committee RB 29% cap 30 |
| J.J. McCarthy | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points |
| Michael Mayer | TE | 36 | 63 | 27 | proj 11 / prod 63 / role 37 |
| Justin Herbert | QB | 45 | 18 | 27 | SF QB1 floor 45; buy-low: volume > points |
| Omarion Hampton | RB | 64 | 38 | 26 | buy-low: volume > points |
| Chig Okonkwo | TE | 31 | 5 | 26 | buy-low: volume > points |
| Drew Lock | QB | 26 | 52 | 26 | IR x0.50; GUESS inputs |
| Saquon Barkley | RB | 56 | 31 | 25 | buy-low: volume > points |

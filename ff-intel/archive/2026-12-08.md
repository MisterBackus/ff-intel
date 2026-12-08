# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-08 05:00 PM EST

- **NFL week:** 13
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-08 week 13 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 87 | — | Joe Burrow | CIN | 29.1 | QB1 | Healthy |  |  |
| 84 | — | Brock Purdy | SF | 28.5 | QB1 | Healthy |  |  |
| 82 | — | Josh Allen | BUF | 25.3 | QB1 | Healthy |  |  |
| 77 | — | Jordan Love | GB | 23.9 | QB1 | Healthy |  |  |
| 73 | +1 | Patrick Mahomes | KC | 22.7 | QB1 | Healthy |  |  |
| 72 | +2 | C.J. Stroud | HOU | 24.7 | QB1 | Healthy |  |  |
| 69 | -2 | Trevor Lawrence | JAX | 22.3 | QB1 | Healthy |  |  |
| 68 | — | Caleb Williams | CHI | 23.0 | QB1 | Questionable |  |  |
| 67 | +1 | Dak Prescott | DAL | 25.9 | QB1 | Healthy |  |  |
| 67 | -1 | Jared Goff | DET | 22.4 | QB1 | Healthy |  |  |
| 64 | — | Cam Ward | TEN | 22.9 | QB1 | Healthy |  |  |
| 62 | -1 | Kirk Cousins | MIN | 22.1 | QB1 | Healthy |  |  |
| 59 | +1 | Bryce Young | CAR | 20.3 | QB1 | Healthy |  |  |
| 53 | — | Shedeur Sanders | CLE | 26.3 | QB1 | Healthy |  |  |
| 48 GUESS (48.09) | — | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 47 | — | Bo Nix | DEN | 16.9 | QB1 | Healthy |  |  |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy | BYE |  |
| 45 | — | Baker Mayfield | TB | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy | BYE |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy | BYE |  |
| 45 | — | J.J. McCarthy | NYG | 14.9 | QB1 | Healthy |  |  |
| 45 | — | Joe Milton | PHI | 14.5 | QB1 | Healthy |  |  |
| 45 | — | Justin Herbert | LAC | 13.9 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Kyler Murray | MIN | 14.4 | QB1 | Healthy |  | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| 45 | — | Sam Darnold | SEA | 16.5 | QB1 | Healthy |  |  |
| 44 | -1 | Matthew Stafford | LAR | 19.0 | QB1 | Questionable |  |  |
| 38 GUESS (38) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.67; GUESS inputs |
| 38 | — | Jayden Daniels | WAS | 18.4 | QB1 | Out |  |  |
| 34 GUESS (34.07) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR | BYE | IR x0.67; GUESS inputs |
| 28 GUESS (27.84) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 27 GUESS (27.06) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |
| 16 | — | Michael Penix Jr. | ATL | 14.2 | QB1 | Out |  |  |
| 15 GUESS (15.14) | — | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |
| 5 GUESS (5.42) | — | Carson Wentz | MIN | 2.2 | QB1 | Out |  | Out x0.65; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 93 | — | Jahmyr Gibbs | DET | 27.1 | RB1 | Questionable |  |  |
| 92 | — | Bijan Robinson | ATL | 18.1 | RB1 | Healthy |  |  |
| 91 | +2 | Bucky Irving | TB | 17.8 | RB1 | Healthy |  |  |
| 91 | +1 | Chuba Hubbard | CAR | 20.4 | RB1 | Healthy |  |  |
| 91 | -2 | James Cook III | BUF | 17.7 | RB1 | Healthy |  |  |
| 91 | — | Kenneth Walker III | KC | 22.3 | RB1 | Healthy |  |  |
| 89 | — | Christian McCaffrey | SF | 20.4 | RB1 | Healthy |  |  |
| 83 | +1 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy | BYE |  |
| 82 | — | Jonah Coleman | DEN | 17.2 | RB1 | Healthy |  |  |
| 82 | +1 | Tony Pollard | TEN | 14.5 | RB1 | Healthy |  |  |
| 79 | +1 | Derrick Henry | BAL | 14.9 | RB1 | Healthy | BYE |  |
| 79 | -1 | Javonte Williams | DAL | 16.6 | RB1 | Healthy |  |  |
| 74 | -1 | D'Andre Swift | CHI | 15.2 | RB1-split | Healthy |  |  |
| 71 | — | Jaylen Warren | PIT | 12.8 | RB1 | Healthy |  |  |
| 71 | — | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  |  |
| 70 | — | Ashton Jeanty | LV | 13.7 | RB1 | Healthy | BYE |  |
| 69 | — | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  |  |
| 61 | — | Chase Brown | CIN | 10.3 | RB1 | Healthy |  |  |
| 61 | +1 | Kyren Williams | LAR | 13.5 | RB1-split | Questionable |  |  |
| 60 | — | Omarion Hampton | LAC | 9.4 | RB1 | Healthy |  |  |
| 60 | — | Quinshon Judkins | CLE | 10.2 | RB1 | Questionable |  |  |
| 59 | — | Saquon Barkley | PHI | 9.3 | RB1 | Healthy |  |  |
| 58 | -6 | Ollie Gordon II | MIA | 11.4 | RB1 | Questionable |  |  |
| 56 | — | Aaron Jones Sr. | MIN | 10.5 | RB1 | Healthy |  |  |
| 48 | — | Jacory Croskey-Merritt | WAS | 9.8 | RB1-split | Healthy |  |  |
| 46 | -1 | Braelon Allen | NYJ | 10.3 | RB1 | Healthy | BYE |  |
| 43 | +1 | Tyler Allgeier | ARI | 9.2 | RB1-split | Healthy |  |  |
| 42 | -1 | Bhayshul Tuten | JAX | 14.5 | RB1-split | Out |  |  |
| 42 | +2 | Emanuel Wilson | SEA | 11.5 | RB1-split | Healthy |  |  |
| 42 | — | Travis Etienne Jr. | NO | 8.6 | RB1-split | Healthy |  |  |
| 34 | — | Cam Skattebo | NYG | 10.2 | RB1 | Out |  |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy | BYE |  |
| 30 | — | David Montgomery | HOU | 8.5 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 10.9 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.6 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 11.9 | committee | Healthy |  |  |
| 30 | — | RJ Harvey | DEN | 10.0 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 11.4 | committee | Healthy |  |  |
| 25 | -1 | Chris Rodriguez Jr. | JAX | 6.8 | committee | Healthy |  |  |
| 23 | -1 | Devin Singletary | NYG | 7.5 | committee | Healthy |  |  |
| 22 | — | Alvin Kamara | NO | 7.8 | committee | Healthy |  |  |
| 22 GUESS (21.56) | +1 | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.67; committee RB 27% cap 30; GUESS inputs |
| 22 | — | Rachaad White | WAS | 5.8 | committee | Healthy |  |  |
| 20 | -1 | J.K. Dobbins | JAX | 5.8 | committee | Healthy |  |  |
| 16 GUESS (15.92) | — | Jadarian Price | SEA | 6.1 | committee | Out |  | Out x0.65; committee RB 21% cap 30; GUESS inputs |
| 16 | — | Kaleb Johnson | GB | 3.1 | committee | Healthy |  |  |
| 16 | — | Rico Dowdle | PIT | 4.0 | committee | Out |  |  |
| 14 GUESS (13.94) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 12 GUESS (11.78) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.67; committee RB 19% cap 30; GUESS inputs |
| 10 | +1 | Kimani Vidal | LAC | 4.6 | committee | Out |  |  |
| 9 GUESS (8.89) | — | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.67; committee RB 18% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 20.9 | WR1 | Healthy |  |  |
| 95 | — | Amon-Ra St. Brown | DET | 15.9 | WR1 | Healthy |  |  |
| 94 | — | CeeDee Lamb | DAL | 18.7 | WR1 | Healthy |  |  |
| 93 | — | Ja'Marr Chase | CIN | 16.1 | WR1 | Healthy |  |  |
| 92 | — | Justin Jefferson | MIN | 13.4 | WR1 | Healthy |  |  |
| 87 | — | DeVonta Smith | PHI | 16.3 | WR1 | Healthy |  |  |
| 84 | — | Christian Watson | GB | 15.9 | WR1 | Healthy |  |  |
| 80 | — | Matthew Golden | GB | 14.5 | WR2 | Questionable |  |  |
| 80 | — | Tetairoa McMillan | CAR | 12.8 | WR1 | Healthy |  |  |
| 78 | — | Drake London | ATL | 12.2 | WR1 | Questionable |  |  |
| 77 | -1 | Chris Olave | NO | 12.5 | WR1 | Healthy |  |  |
| 77 | — | Zay Flowers | BAL | 13.3 | WR1 | Healthy | BYE |  |
| 75 | -1 | Malik Nabers | NYG | 11.4 | WR1 | Healthy |  |  |
| 71 | +2 | Carnell Tate | TEN | 11.5 | WR1 | Healthy |  |  |
| 71 | — | Nico Collins | HOU | 12.7 | WR1 | Healthy |  |  |
| 66 | — | George Pickens | DAL | 13.0 | WR2 | Healthy |  |  |
| 64 | -2 | Luther Burden III | CHI | 10.5 | WR2 | Healthy |  |  |
| 64 | — | Mike Evans | SF | 12.0 | WR1 | Healthy |  |  |
| 61 | -1 | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy | BYE |  |
| 60 | +1 | Rome Odunze | CHI | 10.9 | WR1 | Healthy |  |  |
| 56 | +1 | Emeka Egbuka | TB | 9.0 | WR1 | Healthy |  |  |
| 56 | — | KC Concepcion Jr. | CLE | 11.4 | WR1 | Healthy |  |  |
| 55 | — | Stefon Diggs | WAS | 10.3 | WR1 | Healthy |  |  |
| 52 | -1 | Jameson Williams | DET | 10.8 | WR2 | Questionable |  |  |
| 51 | -1 | DJ Moore | BUF | 9.4 | WR1 | Healthy |  |  |
| 51 | — | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 50 | — | Jalen Coker | CAR | 9.5 | WR2 | Healthy |  |  |
| 48 | — | Khalil Shakir | BUF | 10.4 | WR2 | Healthy |  |  |
| 47 | +4 | Ladd McConkey | LAC | 8.9 | WR1 | Healthy |  |  |
| 47 | — | Parker Washington | JAX | 13.4 | WR1 | Out |  |  |
| 46 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 46 | — | Tee Higgins | CIN | 15.6 | WR2 | Out |  |  |
| 43 | -1 | Rashee Rice | KC | 8.3 | WR1 | Healthy |  |  |
| 40 GUESS (40.04) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.67; GUESS inputs |
| 39 | +1 | Josh Downs | KC | 7.8 | WR2 | Healthy |  |  |
| 33 | — | Denzel Boston | CLE | 6.0 | WR2 | Healthy |  |  |
| 32 | -1 | Makai Lemon | PHI | 6.1 | WR | Healthy |  |  |
| 30 | -1 | Tre Tucker | LV | 6.1 | WR1 | Healthy | BYE |  |
| 29 | — | DeMario Douglas | NE | 7.6 | WR2 | Questionable |  |  |
| 29 | +1 | Germie Bernard | PIT | 6.4 | WR2 | Healthy |  |  |
| 26 GUESS (25.75) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 26 | -1 | Jordan Addison | MIN | 6.1 | WR2 | Questionable |  |  |
| 23 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy | BYE |  |
| 22 GUESS (21.58) | — | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.67; GUESS inputs |
| 22 | +2 | Marvin Harrison Jr. | HOU | 5.9 | WR | Healthy |  |  |
| 21 | — | Deebo Samuel Sr. | SF | 10.4 | WR2 | Out |  |  |
| 20 | — | Courtland Sutton | DEN | 4.3 | WR | Healthy |  |  |
| 20 | — | Xavier Worthy | KC | 5.4 | WR | Healthy |  |  |
| 18 | -2 | Malachi Fields | NYG | 3.4 | WR2 | Healthy |  |  |
| 16 | — | Tank Dell | HOU | 5.1 | WR | Questionable |  |  |
| 14 | — | Jerry Jeudy | CLE | 5.2 | WR | Healthy |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.5 | WR | Healthy |  |  |
| 9 | — | Keon Coleman | BUF | 4.2 | WR | Out |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 88 | — | Trey McBride | ARI | 13.1 | TE1 | Healthy |  |  |
| 84 | — | George Kittle | SF | 12.4 | TE1 | Healthy |  |  |
| 82 | — | Isaiah Likely | NYG | 11.6 | TE1 | Healthy |  |  |
| 67 | — | Harold Fannin Jr. | CLE | 8.6 | TE1 | Healthy |  |  |
| 67 | — | Travis Kelce | KC | 10.3 | TE1 | Healthy |  |  |
| 65 | +2 | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  |  |
| 62 | -2 | Sam LaPorta | DET | 8.5 | TE1 | Healthy |  |  |
| 60 | — | AJ Barner | SEA | 16.1 | TE1 | Healthy |  |  |
| 60 | — | Tyler Warren | IND | 7.8 | TE1 | Healthy | BYE |  |
| 58 | — | Brock Bowers | LV | 15.6 | TE1 | Out | BYE |  |
| 41 | +1 | Dalton Kincaid | BUF | 8.3 | TE1 | Healthy |  |  |
| 41 | — | Tucker Kraft | GB | 6.6 | TE1 | Healthy |  |  |
| 40 | — | Michael Mayer | LV | 9.7 | TE2 | Healthy | BYE |  |
| 33 | +2 | Chig Okonkwo | WAS | 5.2 | TE1 | Healthy |  |  |
| 32 | -2 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Healthy |  |  |
| 24 | +1 | Mark Andrews | BAL | 3.1 | TE1 | Healthy | BYE |  |
| 18 | — | Colston Loveland | CHI | 6.8 | TE | Out |  |  |
| 16 | — | Brenton Strange | JAX | 6.4 | TE1 | Out |  |  |
| 16 | — | Pat Freiermuth | PIT | 5.0 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 26 | 87 | 60 | IR x0.50; GUESS inputs |
| Tee Higgins | WR | 46 | 88 | 42 | Out x0.65 |
| Shedeur Sanders | QB | 53 | 94 | 41 | SF QB1 floor 45 |
| AJ Barner | TE | 60 | 100 | 40 | proj 56 / prod 100 / role 14 |
| Baker Mayfield | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Brock Bowers | TE | 58 | 94 | 36 | Out x0.65 |
| Justin Herbert | QB | 45 | 9 | 36 | SF QB1 floor 45; buy-low: volume > points |
| Bhayshul Tuten | RB | 42 | 76 | 34 | Out x0.65 |
| Parker Washington | WR | 47 | 81 | 34 | Out x0.65 |
| Josh Jacobs | RB | 30 | 62 | 32 | committee RB 24% cap 30 |
| Kyler Murray | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| Breece Hall | RB | 30 | 58 | 28 | committee RB 38% cap 30 |
| Deebo Samuel Sr. | WR | 21 | 48 | 27 | Out x0.65 |
| Joe Milton | QB | 45 | 18 | 27 | SF QB1 floor 45; buy-low: volume > points |
| Michael Mayer | TE | 40 | 67 | 27 | proj 11 / prod 67 / role 44 |

# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-05 07:00 AM EST

- **NFL week:** 13
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-05 week 13 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 82 | -5 | Joe Burrow | CIN | 30.7 | QB1 | Questionable |  |  |
| 80 | — | Josh Allen | BUF | 25.2 | QB1 | Healthy |  |  |
| 79 | — | Brock Purdy | SF | 27.6 | QB1 | Questionable |  |  |
| 77 | — | Patrick Mahomes | KC | 23.4 | QB1 | Healthy |  |  |
| 74 | — | Trevor Lawrence | JAX | 23.1 | QB1 | Healthy |  |  |
| 72 | — | C.J. Stroud | HOU | 25.6 | QB1 | Healthy |  |  |
| 72 | -1 | Jordan Love | GB | 23.2 | QB1 | Healthy |  |  |
| 71 | — | Dak Prescott | DAL | 27.0 | QB1 | Healthy |  |  |
| 70 | — | Jared Goff | DET | 22.8 | QB1 | Healthy |  |  |
| 68 | — | Caleb Williams | CHI | 22.5 | QB1 | Healthy |  |  |
| 62 | -1 | Jayden Daniels | WAS | 20.4 | QB1 | Healthy |  |  |
| 61 | -1 | Kirk Cousins | MIN | 21.8 | QB1 | Healthy |  |  |
| 57 | -1 | Bryce Young | CAR | 19.9 | QB1 | Healthy |  |  |
| 56 | -1 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 55 | -1 | Shedeur Sanders | CLE | 26.7 | QB2 | Healthy |  |  |
| 47 GUESS (46.96) | — | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 47 | -2 | Sam Darnold | SEA | 17.8 | QB1 | Healthy |  |  |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy | BYE |  |
| 45 | — | Baker Mayfield | TB | 12.9 | QB1 | Healthy |  |  |
| 45 | — | Bo Nix | DEN | 15.9 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Carson Wentz | MIN | 2.2 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy | BYE |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy | BYE |  |
| 45 | — | J.J. McCarthy | NYG | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Joe Milton | PHI | 13.2 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Kyler Murray | MIN | 14.4 | QB1 | Healthy |  | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| 45 | -1 | Matthew Stafford | LAR | 19.6 | QB1 | Questionable |  |  |
| 38 GUESS (37.71) | — | Drew Lock | SEA | 20.5 | QB1 | IR |  | IR x0.67; GUESS inputs |
| 36 | -2 | Justin Herbert | LAC | 14.6 | QB1 | Questionable |  |  |
| 36 | -9 | Michael Penix Jr. | ATL | 16.0 | QB1 | Questionable |  | -9 vs last board; Questionable x0.95; buy-low: volume > points |
| 33 GUESS (32.59) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR | BYE | IR x0.67; GUESS inputs |
| 28 GUESS (27.78) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 26 GUESS (25.66) | — | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |
| 16 GUESS (16.19) | -1 | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jahmyr Gibbs | DET | 27.7 | RB1 | Healthy |  |  |
| 92 | — | Bijan Robinson | ATL | 18.7 | RB1 | Healthy |  |  |
| 92 | +5 | James Cook III | BUF | 18.1 | RB1 | Healthy |  |  |
| 91 | — | Chuba Hubbard | CAR | 21.2 | RB1 | Healthy |  |  |
| 88 | — | Kenneth Walker III | KC | 22.9 | RB1 | Healthy |  |  |
| 87 | +1 | Bucky Irving | TB | 17.7 | RB1 | Healthy |  |  |
| 85 | — | Christian McCaffrey | SF | 20.2 | RB1 | Healthy |  |  |
| 82 | — | Jonah Coleman | DEN | 17.4 | RB1 | Healthy |  |  |
| 80 | +1 | Javonte Williams | DAL | 17.4 | RB1 | Healthy |  |  |
| 80 | +1 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy | BYE |  |
| 80 | +1 | Tony Pollard | TEN | 14.8 | RB1 | Healthy |  |  |
| 76 | +1 | Derrick Henry | BAL | 14.9 | RB1 | Healthy | BYE |  |
| 75 | +1 | D'Andre Swift | CHI | 16.2 | RB1-split | Healthy |  |  |
| 69 | +2 | Ashton Jeanty | LV | 13.7 | RB1 | Healthy | BYE |  |
| 68 | +2 | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  |  |
| 67 | +2 | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  |  |
| 67 | — | Jaylen Warren | PIT | 13.1 | RB1 | Healthy |  |  |
| 67 | +1 | Kyren Williams | LAR | 14.5 | RB1-split | Healthy |  |  |
| 67 | +2 | Ollie Gordon II | MIA | 12.3 | RB1 | Healthy |  |  |
| 66 | — | Quinshon Judkins | CLE | 10.3 | RB1 | Healthy |  |  |
| 63 | +1 | Chase Brown | CIN | 10.5 | RB1 | Healthy |  |  |
| 59 | +2 | Omarion Hampton | LAC | 9.8 | RB1 | Healthy |  |  |
| 55 | +1 | Aaron Jones Sr. | MIN | 10.0 | RB1 | Healthy |  |  |
| 52 | +4 | Saquon Barkley | PHI | 7.7 | RB1-split | Healthy |  |  |
| 47 | +1 | Jacory Croskey-Merritt | WAS | 9.5 | RB1-split | Healthy |  |  |
| 46 | +1 | Braelon Allen | NYJ | 10.3 | RB1 | Healthy | BYE |  |
| 45 | -26 | Bhayshul Tuten | JAX | 14.5 | RB1 | Out |  | -26 vs last board; Out x0.65 |
| 36 | -21 | Cam Skattebo | NYG | 10.2 | RB1 | Out |  | -21 vs last board; Out x0.65; buy-low: volume > points |
| 36 | +1 | Tyler Allgeier | ARI | 8.2 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy | BYE |  |
| 30 | — | David Montgomery | HOU | 8.8 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 11.4 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.0 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Questionable |  |  |
| 30 | — | Travis Etienne Jr. | NO | 7.9 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 7.8 | committee | Healthy |  |  |
| 29 | +2 | Chris Rodriguez Jr. | JAX | 7.2 | committee | Healthy |  |  |
| 26 | — | Alvin Kamara | NO | 8.5 | committee | Healthy |  |  |
| 25 | +1 | Jadarian Price | SEA | 6.1 | committee | Questionable |  |  |
| 25 | -1 | Rico Dowdle | PIT | 4.8 | committee | Healthy |  |  |
| 23 GUESS (23.43) | — | RJ Harvey | DEN | 9.2 | committee | IR |  | IR x0.67; committee RB 19% cap 30; GUESS inputs |
| 23 | +1 | Rachaad White | WAS | 6.7 | committee | Healthy |  |  |
| 22 | +1 | Will Shipley | PHI | 7.8 | committee | Healthy |  |  |
| 21 GUESS (21.29) | — | J.K. Dobbins | — | 5.8 | committee | Healthy |  | committee RB 20% cap 30; GUESS inputs |
| 21 GUESS (21.03) | — | Jeremiyah Love | ARI | 8.0 | committee | IR |  | IR x0.67; committee RB 31% cap 30; GUESS inputs |
| 15 | — | Kaleb Johnson | GB | 3.7 | committee | Healthy |  |  |
| 14 GUESS (13.9) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 13 GUESS (12.53) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.67; committee RB 21% cap 30; GUESS inputs |
| 9 GUESS (8.95) | — | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.67; committee RB 19% cap 30; GUESS inputs |
| 9 | -3 | Kimani Vidal | LAC | 4.6 | committee | Out |  |  |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.4 | WR1 | Healthy |  |  |
| 94 | — | Amon-Ra St. Brown | DET | 16.5 | WR1 | Healthy |  |  |
| 92 | — | CeeDee Lamb | DAL | 18.8 | WR1 | Healthy |  |  |
| 88 | — | Ja'Marr Chase | CIN | 15.4 | WR1 | Healthy |  |  |
| 82 | — | Justin Jefferson | MIN | 11.3 | WR1 | Healthy |  |  |
| 79 | — | Chris Olave | NO | 13.6 | WR1 | Healthy |  |  |
| 79 | — | DeVonta Smith | PHI | 16.7 | WR1 | Questionable |  |  |
| 79 | — | Drake London | ATL | 11.6 | WR1 | Healthy |  |  |
| 78 | — | Matthew Golden | GB | 13.8 | WR2 | Questionable |  |  |
| 77 | — | Christian Watson | GB | 15.7 | WR1 | Questionable |  |  |
| 75 | — | Malik Nabers | NYG | 12.1 | WR1 | Questionable |  |  |
| 75 | — | Tee Higgins | CIN | 15.6 | WR2 | Questionable |  |  |
| 74 | — | Tetairoa McMillan | CAR | 12.1 | WR1 | Healthy |  |  |
| 74 | — | Zay Flowers | BAL | 13.3 | WR1 | Healthy | BYE |  |
| 72 | — | Nico Collins | HOU | 13.8 | WR1 | Healthy |  |  |
| 68 | — | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 66 | — | Luther Burden III | CHI | 10.9 | WR1 | Healthy |  |  |
| 62 | — | Mike Evans | SF | 12.5 | WR1 | Questionable |  |  |
| 61 | — | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy | BYE |  |
| 60 | — | Jameson Williams | DET | 11.6 | WR2 | Healthy |  |  |
| 58 | -1 | Stefon Diggs | WAS | 10.9 | WR1 | Healthy |  |  |
| 56 | +1 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 52 | +1 | Carnell Tate | TEN | 8.8 | WR1 | Questionable |  |  |
| 51 | -1 | DJ Moore | BUF | 9.9 | WR1 | Healthy |  |  |
| 51 | — | Jalen Coker | CAR | 10.3 | WR2 | Healthy |  |  |
| 51 | +2 | KC Concepcion Jr. | CLE | 10.2 | WR1 | Healthy |  |  |
| 50 | +4 | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 48 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 48 | — | Rome Odunze | CHI | 9.4 | WR2 | Healthy |  |  |
| 47 | — | Rashee Rice | KC | 8.4 | WR1 | Healthy |  |  |
| 46 | -22 | Parker Washington | JAX | 13.4 | WR | Out |  | -22 vs last board; Out x0.65 |
| 43 | +1 | Khalil Shakir | BUF | 8.0 | WR2 | Healthy |  |  |
| 42 | — | Ladd McConkey | LAC | 8.3 | WR1 | Healthy |  |  |
| 41 GUESS (40.94) | — | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.67; GUESS inputs |
| 35 | +1 | Denzel Boston | CLE | 6.7 | WR2 | Questionable |  |  |
| 35 | — | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 33 | — | Josh Downs | KC | 7.2 | WR2 | Healthy |  |  |
| 31 GUESS (31.45) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 30 | — | Germie Bernard | PIT | 7.4 | WR2 | Healthy |  |  |
| 29 | — | Tre Tucker | LV | 6.1 | WR1 | Healthy | BYE |  |
| 27 | +1 | Jordan Addison | MIN | 6.4 | WR2 | Questionable |  |  |
| 26 | — | DeMario Douglas | NE | 7.1 | WR1 | Healthy |  |  |
| 24 GUESS (23.6) | +1 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.67; GUESS inputs |
| 23 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy | BYE |  |
| 21 | -15 | Deebo Samuel Sr. | SF | 10.4 | WR | Out |  | -15 vs last board; Out x0.65 |
| 20 | — | Courtland Sutton | DEN | 4.7 | WR2 | Healthy |  |  |
| 19 | — | Xavier Worthy | KC | 5.2 | WR | Healthy |  |  |
| 18 | — | Marvin Harrison Jr. | HOU | 5.8 | WR | Questionable |  |  |
| 17 | -1 | Keon Coleman | BUF | 4.2 | WR | Healthy |  |  |
| 17 | — | Ryan Flournoy | DAL | 5.9 | WR | Healthy |  |  |
| 17 | — | Tank Dell | HOU | 5.3 | WR2 | Questionable |  |  |
| 13 | — | Brian Thomas Jr. | JAX | 3.9 | WR | Healthy |  |  |
| 13 | — | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | — | Trey McBride | ARI | 13.2 | TE1 | Healthy |  |  |
| 85 | — | George Kittle | SF | 12.3 | TE1 | Healthy |  |  |
| 82 | — | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 67 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 65 | — | Sam LaPorta | DET | 8.9 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  |  |
| 61 | — | Harold Fannin Jr. | CLE | 8.6 | TE1 | Questionable |  |  |
| 58 | — | Brock Bowers | LV | 15.6 | TE | Out | BYE |  |
| 58 | +2 | Tyler Warren | IND | 7.8 | TE1 | Healthy | BYE |  |
| 48 | — | Tucker Kraft | GB | 7.0 | TE1 | Healthy |  |  |
| 41 | — | Dalton Kincaid | BUF | 7.9 | TE1 | Healthy |  |  |
| 38 | — | Michael Mayer | LV | 9.7 | TE1 | Healthy | BYE |  |
| 36 | — | Chig Okonkwo | WAS | 6.7 | TE1 | Healthy |  |  |
| 34 | +2 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Healthy |  |  |
| 25 | — | Colston Loveland | CHI | 6.8 | TE | Out |  |  |
| 22 | — | Mark Andrews | BAL | 3.1 | TE1 | Healthy | BYE |  |
| 19 | -13 | Brenton Strange | JAX | 6.4 | TE | Out |  | -13 vs last board; Out x0.65 |
| 14 | -4 | Dallas Goedert | PHI | 5.3 | TE | Out |  |  |
| 9 | — | Pat Freiermuth | PIT | 3.1 | TE1 | Questionable |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 31 | 87 | 56 | IR x0.50; GUESS inputs |
| Carson Wentz | QB | 45 | 0 | 45 | SF QB1 floor 45; GUESS inputs |
| Brock Bowers | TE | 58 | 100 | 42 | Out x0.65 |
| Baker Mayfield | QB | 45 | 3 | 42 | SF QB1 floor 45; buy-low: volume > points |
| Joe Milton | QB | 45 | 6 | 39 | SF QB1 floor 45 |
| Shedeur Sanders | QB | 55 | 91 | 36 | proj 52 / prod 91 / role 0 |
| Michael Mayer | TE | 38 | 72 | 34 | proj 11 / prod 72 / role 33 |
| Josh Jacobs | RB | 30 | 63 | 33 | Questionable x0.95; committee RB 18% cap 30 |
| J.J. McCarthy | QB | 45 | 12 | 33 | SF QB1 floor 45; buy-low: volume > points |
| Deebo Samuel Sr. | WR | 21 | 54 | 33 | -15 vs last board; Out x0.65 |
| Parker Washington | WR | 46 | 77 | 31 | -22 vs last board; Out x0.65 |
| Kyler Murray | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| Saquon Barkley | RB | 52 | 22 | 30 | buy-low: volume > points |
| Bhayshul Tuten | RB | 45 | 73 | 28 | -26 vs last board; Out x0.65 |
| Breece Hall | RB | 30 | 57 | 27 | committee RB 38% cap 30 |

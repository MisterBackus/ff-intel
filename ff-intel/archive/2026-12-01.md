# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-01 05:00 PM EST

- **NFL week:** 12
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-01 week 12 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 82 | +1 | Joe Burrow | CIN | 30.7 | QB1 | Questionable |  |  |
| 82 | +1 | Josh Allen | BUF | 25.2 | QB1 | Healthy |  |  |
| 78 | — | Patrick Mahomes | KC | 23.4 | QB1 | Healthy |  |  |
| 76 | — | Trevor Lawrence | JAX | 23.1 | QB1 | Healthy |  |  |
| 75 | — | C.J. Stroud | HOU | 25.6 | QB1 | Healthy |  |  |
| 74 | — | Jordan Love | GB | 23.2 | QB1 | Healthy |  |  |
| 72 | — | Dak Prescott | DAL | 27.0 | QB1 | Healthy |  |  |
| 70 | — | Jared Goff | DET | 22.8 | QB1 | Healthy |  |  |
| 64 | +1 | Caleb Williams | CHI | 22.5 | QB1 | Questionable |  |  |
| 62 | -1 | Jayden Daniels | WAS | 20.4 | QB1 | Healthy |  |  |
| 61 | -1 | Kirk Cousins | MIN | 21.8 | QB1 | Healthy |  |  |
| 58 | +1 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 56 GUESS (56.14) | — | Drew Lock | SEA | 20.5 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 55 | — | Bryce Young | CAR | 19.9 | QB1 | Healthy |  |  |
| 49 | — | Brock Purdy | SF | 27.6 | QB1 | Out |  |  |
| 48 | +1 | Matthew Stafford | LAR | 19.6 | QB1 | Healthy |  |  |
| 48 | +1 | Sam Darnold | SEA | 17.8 | QB1 | Healthy |  |  |
| 47 GUESS (47.06) | +1 | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 45 GUESS (45) | — | Aaron Rodgers | — | 17.9 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 12.9 | QB1 | Healthy |  |  |
| 45 | — | Bo Nix | DEN | 15.9 | QB1 | Healthy |  |  |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Jacoby Brissett | BAL | 12.3 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Kyler Murray | MIN | 14.4 | QB1 | Healthy |  | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| 45 | — | Michael Penix Jr. | ATL | 16.0 | QB1 | Healthy |  |  |
| 37 GUESS (36.58) | +2 | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.71; GUESS inputs |
| 28 GUESS (28.41) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 22 | +1 | Justin Herbert | LAC | 14.6 | QB1 | Out |  |  |
| 20 GUESS (20.04) | +1 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.71; buy-low: volume > points; GUESS inputs |
| 18 GUESS (17.68) | — | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.71; buy-low: volume > points; GUESS inputs |
| 5 GUESS (5.15) | — | Carson Wentz | MIN | 2.2 | QB1 | Out |  | Out x0.65; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jahmyr Gibbs | DET | 27.7 | RB1 | Healthy |  |  |
| 92 | +1 | Bijan Robinson | ATL | 18.7 | RB1 | Healthy |  |  |
| 92 | — | James Cook III | BUF | 18.1 | RB1 | Healthy |  |  |
| 90 | +2 | Chuba Hubbard | CAR | 21.2 | RB1 | Healthy |  |  |
| 87 | — | Bucky Irving | TB | 17.7 | RB1 | Healthy |  |  |
| 86 | -1 | Christian McCaffrey | SF | 20.2 | RB1 | Healthy |  |  |
| 81 | — | Javonte Williams | DAL | 17.4 | RB1 | Healthy |  |  |
| 81 | +1 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy |  |  |
| 80 | — | Tony Pollard | TEN | 14.8 | RB1 | Healthy |  |  |
| 76 | -2 | Derrick Henry | BAL | 14.9 | RB1 | Healthy |  |  |
| 75 | +1 | D'Andre Swift | CHI | 16.2 | RB1-split | Healthy |  |  |
| 68 | — | Ashton Jeanty | LV | 13.7 | RB1 | Healthy |  |  |
| 68 | +2 | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  |  |
| 67 | -1 | Jaylen Warren | PIT | 13.1 | RB1 | Healthy |  |  |
| 66 | — | Quinshon Judkins | CLE | 10.3 | RB1 | Healthy |  |  |
| 65 | — | Chase Brown | CIN | 10.5 | RB1 | Healthy |  |  |
| 64 | +5 | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  |  |
| 63 | -3 | Kyren Williams | LAR | 14.5 | RB1-split | Questionable |  |  |
| 63 | +2 | Ollie Gordon II | MIA | 12.3 | RB1 | Questionable |  |  |
| 58 | — | Cam Skattebo | NYG | 10.2 | RB1 | Questionable |  |  |
| 58 | — | Omarion Hampton | LAC | 9.8 | RB1 | Healthy |  |  |
| 56 | — | Kenneth Walker III | KC | 22.9 | RB1 | Out |  |  |
| 54 | — | Aaron Jones Sr. | MIN | 10.0 | RB1 | Healthy |  |  |
| 50 | — | Saquon Barkley | PHI | 7.7 | RB1-split | Questionable |  |  |
| 45 | -1 | Bhayshul Tuten | JAX | 14.5 | RB1 | Out |  |  |
| 45 | -1 | Braelon Allen | NYJ | 10.3 | RB1 | Healthy |  |  |
| 44 | +2 | Jacory Croskey-Merritt | WAS | 9.5 | RB1-split | Healthy |  |  |
| 36 | — | Tyler Allgeier | ARI | 8.2 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy |  |  |
| 30 | — | Chris Rodriguez Jr. | JAX | 7.2 | committee | Healthy |  |  |
| 30 | — | David Montgomery | HOU | 8.8 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 11.4 | committee | Healthy |  |  |
| 30 | — | Jonah Coleman | DEN | 17.4 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.0 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Out |  |  |
| 30 | — | Travis Etienne Jr. | NO | 7.9 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 7.8 | committee | Questionable |  |  |
| 28 | — | Alvin Kamara | NO | 8.5 | committee | Healthy |  |  |
| 26 | — | Jadarian Price | SEA | 6.1 | committee | Healthy |  |  |
| 26 | +1 | Rico Dowdle | PIT | 4.8 | committee | Healthy |  |  |
| 23 | +1 | Rachaad White | WAS | 6.7 | committee | Healthy |  |  |
| 20 GUESS (19.94) | +1 | RJ Harvey | DEN | 9.2 | committee | IR |  | IR x0.71; committee RB 11% cap 30; GUESS inputs |
| 18 GUESS (17.76) | — | J.K. Dobbins | DEN | 5.8 | RB1-split | Sus |  | Sus x0.71; buy-low: volume > points; GUESS inputs |
| 17 | — | Kaleb Johnson | GB | 3.7 | committee | Healthy |  |  |
| 16 | — | Corey Kiner | NE | 2.6 | committee | Healthy |  |  |
| 16 | -1 | Kimani Vidal | LAC | 4.6 | committee | Questionable |  |  |
| 14 GUESS (14.15) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 13 GUESS (12.74) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.71; committee RB 21% cap 30; GUESS inputs |
| 9 GUESS (9.25) | — | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.71; committee RB 19% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.4 | WR1 | Healthy |  |  |
| 94 | — | Amon-Ra St. Brown | DET | 16.5 | WR1 | Healthy |  |  |
| 94 | — | CeeDee Lamb | DAL | 18.8 | WR1 | Healthy |  |  |
| 88 | -1 | Ja'Marr Chase | CIN | 15.4 | WR1 | Healthy |  |  |
| 82 | +1 | Justin Jefferson | MIN | 11.3 | WR1 | Healthy |  |  |
| 82 | — | Matthew Golden | GB | 13.8 | WR2 | Healthy |  |  |
| 80 | -2 | Chris Olave | NO | 13.6 | WR1 | Healthy |  |  |
| 80 | — | Drake London | ATL | 11.6 | WR1 | Healthy |  |  |
| 80 | — | Malik Nabers | NYG | 12.1 | WR1 | Healthy |  |  |
| 77 | +2 | DeVonta Smith | PHI | 16.7 | WR1 | Questionable |  |  |
| 76 | — | Zay Flowers | BAL | 13.3 | WR1 | Healthy |  |  |
| 75 | — | Tetairoa McMillan | CAR | 12.1 | WR1 | Healthy |  |  |
| 74 | — | Nico Collins | HOU | 13.8 | WR1 | Healthy |  |  |
| 73 | +1 | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 67 | — | Luther Burden III | CHI | 10.9 | WR1 | Healthy |  |  |
| 65 | — | Mike Evans | SF | 12.5 | WR1 | Healthy |  |  |
| 63 | +1 | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy |  |  |
| 61 | — | Jameson Williams | DET | 11.6 | WR2 | Healthy |  |  |
| 61 | — | Stefon Diggs | WAS | 10.9 | WR1 | Healthy |  |  |
| 56 | +1 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 53 | — | Christian Watson | GB | 15.7 | WR1 | Out |  |  |
| 53 | +1 | DJ Moore | BUF | 9.9 | WR1 | Healthy |  |  |
| 53 | — | KC Concepcion Jr. | CLE | 10.2 | WR2 | Healthy |  |  |
| 52 | — | Jalen Coker | CAR | 10.3 | WR2 | Healthy |  |  |
| 51 | — | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 51 | +2 | Rome Odunze | CHI | 9.4 | WR2 | Healthy |  |  |
| 49 | +1 | Rashee Rice | KC | 8.4 | WR1 | Healthy |  |  |
| 48 | +1 | Tee Higgins | CIN | 15.6 | WR2 | Out |  |  |
| 47 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 44 | — | Khalil Shakir | BUF | 8.0 | WR2 | Healthy |  |  |
| 43 | — | Ladd McConkey | LAC | 8.3 | WR1 | Healthy |  |  |
| 43 GUESS (43.26) | +1 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.71; GUESS inputs |
| 43 | -4 | Parker Washington | JAX | 13.4 | WR1 | Out |  |  |
| 37 | — | Deebo Samuel Sr. | SF | 10.4 | WR2 | Questionable |  |  |
| 36 | — | Josh Downs | KC | 7.2 | WR2 | Healthy |  |  |
| 35 | — | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 32 | — | Germie Bernard | PIT | 7.4 | WR2 | Healthy |  |  |
| 32 | +1 | Tre Tucker | LV | 6.1 | WR1 | Healthy |  |  |
| 29 | — | DeMario Douglas | NE | 7.1 | WR1 | Healthy |  |  |
| 28 GUESS (27.98) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 25 | -1 | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 23 | — | Denzel Boston | CLE | 6.7 | WR1 | Out |  |  |
| 22 | +5 | Marvin Harrison Jr. | HOU | 5.8 | WR | Healthy |  |  |
| 21 | -1 | Courtland Sutton | DEN | 4.7 | WR2 | Healthy |  |  |
| 21 | — | Xavier Worthy | KC | 5.2 | WR | Healthy |  |  |
| 19 GUESS (18.51) | +2 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.71; GUESS inputs |
| 19 | -1 | Ryan Flournoy | DAL | 5.9 | WR | Healthy |  |  |
| 19 | +3 | Tank Dell | HOU | 5.3 | WR | Healthy |  |  |
| 18 | — | Jordan Addison | MIN | 6.4 | WR2 | Out |  |  |
| 18 | -1 | Keon Coleman | BUF | 4.2 | WR | Healthy |  |  |
| 17 | -1 | Antonio Williams | WAS | 5.2 | WR | Questionable |  |  |
| 15 | -1 | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |
| 14 | -1 | Brian Thomas Jr. | JAX | 3.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | -1 | Trey McBride | ARI | 13.2 | TE1 | Healthy |  |  |
| 87 | — | George Kittle | SF | 12.3 | TE1 | Healthy |  |  |
| 84 | +1 | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 67 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 65 | — | Harold Fannin Jr. | CLE | 8.6 | TE1 | Healthy |  |  |
| 65 | -1 | Sam LaPorta | DET | 8.9 | TE1 | Healthy |  |  |
| 65 | +1 | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  |  |
| 58 | — | Tyler Warren | IND | 7.8 | TE1 | Healthy |  |  |
| 55 | +1 | Brock Bowers | LV | 15.6 | TE | Out |  |  |
| 48 | — | Tucker Kraft | GB | 7.0 | TE1 | Healthy |  |  |
| 41 | — | Dalton Kincaid | BUF | 7.9 | TE1 | Healthy |  |  |
| 39 | — | Michael Mayer | LV | 9.7 | TE1 | Healthy |  |  |
| 36 | — | Chig Okonkwo | WAS | 6.7 | TE1 | Healthy |  |  |
| 34 | +3 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Healthy |  |  |
| 25 | — | Colston Loveland | CHI | 6.8 | TE2 | Out |  |  |
| 22 | — | Mark Andrews | BAL | 3.1 | TE1 | Healthy |  |  |
| 19 | +1 | Brenton Strange | JAX | 6.4 | TE1 | Out |  |  |
| 14 | -3 | Dallas Goedert | PHI | 5.3 | TE1 | Out |  |  |
| 10 | — | Pat Freiermuth | PIT | 3.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 28 | 87 | 58 | IR x0.50; GUESS inputs |
| Jonah Coleman | RB | 30 | 85 | 55 | committee RB 40% cap 30 |
| Brock Purdy | QB | 49 | 97 | 48 | Out x0.65 |
| Brock Bowers | TE | 55 | 100 | 45 | Out x0.65 |
| Tee Higgins | WR | 48 | 90 | 42 | Out x0.65 |
| Jacoby Brissett | QB | 45 | 3 | 42 | SF QB1 floor 45; buy-low: volume > points |
| Kenneth Walker III | RB | 56 | 98 | 42 | Out x0.65 |
| Christian Watson | WR | 53 | 92 | 39 | Out x0.65 |
| Baker Mayfield | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Parker Washington | WR | 43 | 77 | 34 | Out x0.65 |
| Michael Mayer | TE | 39 | 72 | 33 | proj 11 / prod 72 / role 33 |
| J.J. McCarthy | QB | 45 | 12 | 33 | SF QB1 floor 45; buy-low: volume > points |
| Josh Jacobs | RB | 30 | 62 | 32 | Out x0.65; committee RB 18% cap 30 |
| Kyler Murray | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| Drake Maye | QB | 47 | 76 | 29 | Out x0.65; GUESS inputs |

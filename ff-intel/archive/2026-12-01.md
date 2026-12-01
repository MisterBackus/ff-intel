# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-01 07:00 AM EST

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
| 81 | -2 | Joe Burrow | CIN | 30.7 | QB1 | Questionable |  |  |
| 81 | -2 | Josh Allen | BUF | 25.2 | QB1 | Healthy |  |  |
| 78 | -2 | Patrick Mahomes | KC | 23.4 | QB1 | Healthy |  |  |
| 76 | — | Trevor Lawrence | JAX | 23.1 | QB1 | Healthy |  |  |
| 75 | +1 | C.J. Stroud | HOU | 25.6 | QB1 | Healthy |  |  |
| 74 | -1 | Jordan Love | GB | 23.2 | QB1 | Healthy |  |  |
| 72 | -1 | Dak Prescott | DAL | 27.0 | QB1 | Healthy |  |  |
| 70 | -2 | Jared Goff | DET | 22.8 | QB1 | Healthy |  |  |
| 63 | +1 | Caleb Williams | CHI | 22.5 | QB1 | Questionable |  |  |
| 63 | -5 | Jayden Daniels | WAS | 20.4 | QB1 | Healthy |  |  |
| 62 | — | Kirk Cousins | MIN | 21.8 | QB1 | Healthy |  |  |
| 57 | +2 | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 56 GUESS (55.93) | +2 | Drew Lock | SEA | 20.5 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 55 | +3 | Bryce Young | CAR | 19.9 | QB1 | Healthy |  |  |
| 53 | +1 | Tyler Shough | NO | 20.6 | QB1 | Questionable |  |  |
| 49 | — | Brock Purdy | SF | 27.6 | QB1 | Out |  |  |
| 47 | -7 | Matthew Stafford | LAR | 19.6 | QB1 | Healthy |  |  |
| 47 | +1 | Sam Darnold | SEA | 17.8 | QB1 | Healthy |  |  |
| 46 GUESS (46.5) | +16 | Drake Maye | NE | 22.9 | QB1 | Out |  | +16 vs last board; Out x0.65; GUESS inputs |
| 45 GUESS (45) | — | Aaron Rodgers | — | 17.9 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy |  |  |
| 45 | — | Baker Mayfield | TB | 12.9 | QB1 | Healthy |  |  |
| 45 | -3 | Bo Nix | DEN | 15.9 | QB1 | Healthy |  |  |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy |  |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy |  |  |
| 45 | — | J.J. McCarthy | NYG | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Jacoby Brissett | BAL | 12.3 | QB1 | Healthy |  |  |
| 45 GUESS (45) | — | Kyler Murray | MIN | 14.4 | QB1 | Healthy |  | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| 45 | — | Michael Penix Jr. | ATL | 16.0 | QB1 | Healthy |  |  |
| 35 GUESS (35.14) | — | Lamar Jackson | BAL | 18.4 | QB1 | IR |  | IR x0.71; GUESS inputs |
| 28 GUESS (28.35) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 21 | -2 | Justin Herbert | LAC | 14.6 | QB1 | Out |  |  |
| 19 | +2 | Deshaun Watson | CLE | 17.0 | QB1 | Out |  |  |
| 18 GUESS (17.52) | — | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.71; buy-low: volume > points; GUESS inputs |
| 5 GUESS (5.12) | — | Carson Wentz | MIN | 2.2 | QB1 | Out |  | Out x0.65; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jahmyr Gibbs | DET | 27.7 | RB1 | Healthy |  |  |
| 92 | — | James Cook III | BUF | 18.1 | RB1 | Healthy |  |  |
| 91 | +1 | Bijan Robinson | ATL | 18.7 | RB1 | Healthy |  |  |
| 88 | +1 | Chuba Hubbard | CAR | 21.2 | RB1 | Healthy |  |  |
| 87 | +1 | Bucky Irving | TB | 17.7 | RB1 | Healthy |  |  |
| 87 | -2 | Christian McCaffrey | SF | 20.2 | RB1 | Healthy |  |  |
| 81 | +3 | Javonte Williams | DAL | 17.4 | RB1 | Healthy |  |  |
| 80 | +3 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy |  |  |
| 80 | -1 | Tony Pollard | TEN | 14.8 | RB1 | Healthy |  |  |
| 78 | -2 | Derrick Henry | BAL | 14.9 | RB1 | Healthy |  |  |
| 74 | +2 | D'Andre Swift | CHI | 16.2 | RB1-split | Healthy |  |  |
| 68 | — | Ashton Jeanty | LV | 13.7 | RB1 | Healthy |  |  |
| 68 | -2 | Jaylen Warren | PIT | 13.1 | RB1 | Healthy |  |  |
| 66 | -6 | Kyren Williams | LAR | 14.5 | RB1-split | Questionable |  |  |
| 66 | -1 | Quinshon Judkins | CLE | 10.3 | RB1 | Healthy |  |  |
| 66 | +11 | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  | +11 vs last board |
| 65 | -4 | Chase Brown | CIN | 10.5 | RB1 | Healthy |  |  |
| 61 | +1 | Ollie Gordon II | MIA | 12.3 | RB1 | Questionable |  |  |
| 59 | +29 | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  | +29 vs last board |
| 58 | -3 | Cam Skattebo | NYG | 10.2 | RB1 | Questionable |  |  |
| 58 | +3 | Omarion Hampton | LAC | 9.8 | RB1 | Healthy |  |  |
| 56 | -1 | Kenneth Walker III | KC | 22.9 | RB1 | Out |  |  |
| 54 | +1 | Aaron Jones Sr. | MIN | 10.0 | RB1 | Healthy |  |  |
| 50 | -4 | Saquon Barkley | PHI | 7.7 | RB1-split | Questionable |  |  |
| 46 | -1 | Bhayshul Tuten | JAX | 14.5 | RB1 | Out |  |  |
| 46 | — | Braelon Allen | NYJ | 10.3 | RB1 | Healthy |  |  |
| 42 | +2 | Jacory Croskey-Merritt | WAS | 9.5 | RB1-split | Healthy |  |  |
| 36 | +4 | Tyler Allgeier | ARI | 8.2 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy |  |  |
| 30 | +4 | Chris Rodriguez Jr. | JAX | 7.2 | committee | Healthy |  |  |
| 30 | — | David Montgomery | HOU | 8.8 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 11.4 | committee | Healthy |  |  |
| 30 | — | Jonah Coleman | DEN | 17.4 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.0 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Out |  |  |
| 30 | — | Travis Etienne Jr. | NO | 7.9 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 7.8 | committee | Questionable |  |  |
| 28 | -2 | Alvin Kamara | NO | 8.5 | committee | Healthy |  |  |
| 26 | — | Jadarian Price | SEA | 6.1 | committee | Healthy |  |  |
| 25 | — | Rico Dowdle | PIT | 4.8 | committee | Healthy |  |  |
| 22 | -4 | Rachaad White | WAS | 6.7 | committee | Healthy |  |  |
| 19 GUESS (19.35) | -1 | RJ Harvey | DEN | 9.2 | committee | IR |  | IR x0.71; committee RB 11% cap 30; GUESS inputs |
| 18 GUESS (17.71) | -1 | J.K. Dobbins | DEN | 5.8 | RB1-split | Sus |  | Sus x0.71; buy-low: volume > points; GUESS inputs |
| 17 | +1 | Kaleb Johnson | GB | 3.7 | committee | Healthy |  |  |
| 17 | — | Kimani Vidal | LAC | 4.6 | committee | Questionable |  |  |
| 16 | -1 | Corey Kiner | NE | 2.6 | committee | Healthy |  |  |
| 14 GUESS (14.12) | — | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 13 GUESS (12.71) | — | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.71; committee RB 21% cap 30; GUESS inputs |
| 9 GUESS (9.23) | -1 | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.71; committee RB 19% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | +1 | Jaxon Smith-Njigba | SEA | 22.4 | WR1 | Healthy |  |  |
| 94 | — | Amon-Ra St. Brown | DET | 16.5 | WR1 | Healthy |  |  |
| 94 | — | CeeDee Lamb | DAL | 18.8 | WR1 | Healthy |  |  |
| 89 | -3 | Ja'Marr Chase | CIN | 15.4 | WR1 | Healthy |  |  |
| 82 | +1 | Chris Olave | NO | 13.6 | WR1 | Healthy |  |  |
| 82 | -4 | Matthew Golden | GB | 13.8 | WR2 | Healthy |  |  |
| 81 | +3 | Justin Jefferson | MIN | 11.3 | WR1 | Healthy |  |  |
| 80 | +2 | Drake London | ATL | 11.6 | WR1 | Healthy |  |  |
| 80 | — | Malik Nabers | NYG | 12.1 | WR1 | Healthy |  |  |
| 76 | +1 | Zay Flowers | BAL | 13.3 | WR1 | Healthy |  |  |
| 75 | +14 | DeVonta Smith | PHI | 16.7 | WR1 | Questionable |  | +14 vs last board; Questionable x0.95 |
| 75 | — | Tetairoa McMillan | CAR | 12.1 | WR1 | Healthy |  |  |
| 74 | — | Nico Collins | HOU | 13.8 | WR1 | Healthy |  |  |
| 72 | +2 | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 67 | -4 | Luther Burden III | CHI | 10.9 | WR1 | Healthy |  |  |
| 65 | -2 | Mike Evans | SF | 12.5 | WR1 | Healthy |  |  |
| 62 | -1 | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy |  |  |
| 61 | — | Jameson Williams | DET | 11.6 | WR2 | Healthy |  |  |
| 61 | +2 | Stefon Diggs | WAS | 10.9 | WR1 | Healthy |  |  |
| 55 | +1 | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 53 | -2 | Christian Watson | GB | 15.7 | WR1 | Out |  |  |
| 53 | — | KC Concepcion Jr. | CLE | 10.2 | WR2 | Healthy |  |  |
| 52 | -3 | DJ Moore | BUF | 9.9 | WR1 | Healthy |  |  |
| 52 | +7 | Jalen Coker | CAR | 10.3 | WR2 | Healthy |  |  |
| 51 | +5 | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 49 | +4 | Rome Odunze | CHI | 9.4 | WR2 | Healthy |  |  |
| 48 | -1 | Rashee Rice | KC | 8.4 | WR1 | Healthy |  |  |
| 47 | +4 | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 47 | -2 | Parker Washington | JAX | 13.4 | WR1 | Out |  |  |
| 47 | -1 | Tee Higgins | CIN | 15.6 | WR2 | Out |  |  |
| 44 | -1 | Khalil Shakir | BUF | 8.0 | WR2 | Healthy |  |  |
| 43 | — | Ladd McConkey | LAC | 8.3 | WR1 | Healthy |  |  |
| 42 GUESS (42.16) | -1 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.71; GUESS inputs |
| 37 | +2 | Deebo Samuel Sr. | SF | 10.4 | WR2 | Questionable |  |  |
| 36 | -2 | Josh Downs | KC | 7.2 | WR2 | Healthy |  |  |
| 35 | +3 | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 32 | +2 | Germie Bernard | PIT | 7.4 | WR2 | Healthy |  |  |
| 31 | -1 | Tre Tucker | LV | 6.1 | WR1 | Healthy |  |  |
| 29 | -2 | DeMario Douglas | NE | 7.1 | WR1 | Healthy |  |  |
| 28 GUESS (27.91) | — | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 26 | +7 | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy |  |  |
| 23 | -1 | Denzel Boston | CLE | 6.7 | WR1 | Out |  |  |
| 22 | -2 | Courtland Sutton | DEN | 4.7 | WR2 | Healthy |  |  |
| 21 | -4 | Xavier Worthy | KC | 5.2 | WR | Healthy |  |  |
| 20 | -10 | Ryan Flournoy | DAL | 5.9 | WR | Healthy |  | -10 vs last board |
| 19 | -2 | Keon Coleman | BUF | 4.2 | WR | Healthy |  |  |
| 18 | +1 | Antonio Williams | WAS | 5.2 | WR | Questionable |  |  |
| 18 | +1 | Jordan Addison | MIN | 6.4 | WR2 | Out |  |  |
| 17 | -3 | Malik Washington | MIA | 7.5 | WR | Out |  |  |
| 17 | +2 | Marvin Harrison Jr. | HOU | 5.8 | WR | Healthy |  |  |
| 16 | +3 | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |
| 16 | +3 | Tank Dell | HOU | 5.3 | WR | Healthy |  |  |
| 15 | -2 | Brian Thomas Jr. | JAX | 3.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 90 | +2 | Trey McBride | ARI | 13.2 | TE1 | Healthy |  |  |
| 87 | +2 | George Kittle | SF | 12.3 | TE1 | Healthy |  |  |
| 83 | -2 | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 67 | +1 | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 66 | +1 | Sam LaPorta | DET | 8.9 | TE1 | Healthy |  |  |
| 65 | -6 | Harold Fannin Jr. | CLE | 8.6 | TE1 | Healthy |  |  |
| 64 | +11 | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  | +11 vs last board |
| 58 | +2 | Tyler Warren | IND | 7.8 | TE1 | Healthy |  |  |
| 54 | -2 | Brock Bowers | LV | 15.6 | TE | Out |  |  |
| 48 | +1 | Tucker Kraft | GB | 7.0 | TE1 | Healthy |  |  |
| 41 | -3 | Dalton Kincaid | BUF | 7.9 | TE1 | Healthy |  |  |
| 39 | +9 | Michael Mayer | LV | 9.7 | TE1 | Healthy |  | +9 vs last board |
| 36 | -8 | Chig Okonkwo | WAS | 6.7 | TE1 | Healthy |  | -8 vs last board |
| 31 | +1 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Healthy |  |  |
| 25 | -4 | Colston Loveland | CHI | 6.8 | TE1 | Out |  |  |
| 22 | +1 | Mark Andrews | BAL | 3.1 | TE1 | Healthy |  |  |
| 18 | +3 | Brenton Strange | JAX | 6.4 | TE1 | Out |  |  |
| 17 | -5 | Dallas Goedert | PHI | 5.3 | TE1 | Out |  |  |
| 10 | -3 | Pat Freiermuth | PIT | 3.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 28 | 87 | 58 | IR x0.50; GUESS inputs |
| Jonah Coleman | RB | 30 | 85 | 55 | committee RB 40% cap 30 |
| Brock Purdy | QB | 49 | 97 | 48 | Out x0.65 |
| Brock Bowers | TE | 54 | 100 | 46 | Out x0.65 |
| Tee Higgins | WR | 47 | 90 | 43 | Out x0.65 |
| Jacoby Brissett | QB | 45 | 3 | 42 | SF QB1 floor 45; buy-low: volume > points |
| Kenneth Walker III | RB | 56 | 98 | 42 | Out x0.65 |
| Christian Watson | WR | 53 | 92 | 39 | Out x0.65 |
| Baker Mayfield | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| J.J. McCarthy | QB | 45 | 12 | 33 | SF QB1 floor 45; buy-low: volume > points |
| Michael Mayer | TE | 39 | 72 | 33 | +9 vs last board |
| Josh Jacobs | RB | 30 | 62 | 32 | Out x0.65; committee RB 18% cap 30 |
| Drake Maye | QB | 46 | 76 | 30 | +16 vs last board; Out x0.65; GUESS inputs |
| Kyler Murray | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| Parker Washington | WR | 47 | 77 | 30 | Out x0.65 |

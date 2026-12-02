# FF Intel trade board — Bot or Not Fantasy

Generated 2026-12-02 07:00 AM EST

- **NFL week:** 13
- **League:** 10-team Superflex Half-PPR (Sleeper `1395904889149739008`)
- **Formula:** 1.0.0 — 35% ROS proj / 25% ppg / 20% role / 15% upside / 5% news
- **Commit:** `intel: 2026-12-02 week 13 values 1.0.0`
- **Sources:** Sleeper weekly projections (remaining regular-season weeks), converted to this league's Half-PPR / 6-pt pass TD scoring; Sleeper league matchup players_points for production (played weeks only); Sleeper weekly player stats for snap / carry / target share; Sleeper player directory for injury status, depth chart, search_rank; Sleeper trending adds (48h) for the news/trend component
- Values are 1–100 ROS trade prices for bots. `GUESS` = inferred role, return week, or projection.

## How to read a value

Value = stretch-to-98 of (weighted components × injury modifier), then Superflex floors/caps.
Healthy named QB1 floor **45**. Backup QB cap **25** (unless the starter is hurt). Committee/backup RB (<40% carry share) cap **30**. Out −35%. IR/PUP/SUS −50% scaled by return week. Q −5%.

## QB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 82 | — | Joe Burrow | CIN | 30.7 | QB1 | Questionable |  |  |
| 80 | -2 | Josh Allen | BUF | 25.2 | QB1 | Healthy |  |  |
| 79 | +30 | Brock Purdy | SF | 27.6 | QB1 | Questionable |  | +30 vs last board; Questionable x0.95 |
| 77 | -1 | Patrick Mahomes | KC | 23.4 | QB1 | Healthy |  |  |
| 74 | -2 | Trevor Lawrence | JAX | 23.1 | QB1 | Healthy |  |  |
| 73 | -1 | Jordan Love | GB | 23.2 | QB1 | Healthy |  |  |
| 72 | -3 | C.J. Stroud | HOU | 25.6 | QB1 | Healthy |  |  |
| 70 | -2 | Dak Prescott | DAL | 27.0 | QB1 | Healthy |  |  |
| 70 | — | Jared Goff | DET | 22.8 | QB1 | Healthy |  |  |
| 64 | — | Caleb Williams | CHI | 22.5 | QB1 | Questionable |  |  |
| 62 | — | Jayden Daniels | WAS | 20.4 | QB1 | Healthy |  |  |
| 61 | — | Kirk Cousins | MIN | 21.8 | QB1 | Healthy |  |  |
| 58 | — | Cam Ward | TEN | 21.8 | QB1 | Healthy |  |  |
| 57 | +2 | Bryce Young | CAR | 19.9 | QB1 | Healthy |  |  |
| 48 | — | Matthew Stafford | LAR | 19.6 | QB1 | Healthy |  |  |
| 48 | — | Sam Darnold | SEA | 17.8 | QB1 | Healthy |  |  |
| 47 GUESS (47.06) | — | Drake Maye | NE | 22.9 | QB1 | Out |  | Out x0.65; GUESS inputs |
| 45 GUESS (45) | — | Aaron Rodgers | — | 17.9 | QB1 | Healthy |  | SF QB1 floor 45; GUESS inputs |
| 45 | — | Anthony Richardson Sr. | IND | 17.9 | QB1 | Healthy | BYE |  |
| 45 | — | Baker Mayfield | TB | 12.9 | QB1 | Healthy |  |  |
| 45 | — | Bo Nix | DEN | 15.9 | QB1 | Healthy |  |  |
| 45 GUESS (45) | +40 | Carson Wentz | MIN | 2.2 | QB1 | Healthy |  | +40 vs last board; SF QB1 floor 45; GUESS inputs |
| 45 | — | Fernando Mendoza | LV | 19.2 | QB1 | Healthy | BYE |  |
| 45 | — | Geno Smith | NYJ | 17.0 | QB1 | Healthy | BYE |  |
| 45 | — | J.J. McCarthy | NYG | 13.9 | QB1 | Healthy |  |  |
| 45 | — | Jacoby Brissett | BAL | 12.3 | QB1 | Healthy | BYE |  |
| 45 GUESS (45) | — | Kyler Murray | MIN | 14.4 | QB1 | Healthy |  | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| 45 | — | Michael Penix Jr. | ATL | 16.0 | QB1 | Healthy |  |  |
| 38 GUESS (37.81) | -18 | Drew Lock | SEA | 20.5 | QB1 | IR |  | -18 vs last board; IR x0.67; GUESS inputs |
| 36 | +14 | Justin Herbert | LAC | 14.6 | QB1 | Questionable |  | +14 vs last board; Questionable x0.95; buy-low: volume > points |
| 33 GUESS (33.42) | -4 | Lamar Jackson | BAL | 18.4 | QB1 | IR | BYE | IR x0.67; GUESS inputs |
| 28 GUESS (27.86) | — | Jalen Hurts | PHI | 19.8 | QB1 | IR |  | IR x0.50; GUESS inputs |
| 25 GUESS (25.25) | +5 | Deshaun Watson | CLE | 17.0 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |
| 16 GUESS (15.78) | -2 | Malik Willis | MIA | 13.3 | QB1 | IR |  | IR x0.67; buy-low: volume > points; GUESS inputs |

## RB

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jahmyr Gibbs | DET | 27.7 | RB1 | Healthy |  |  |
| 92 | — | Bijan Robinson | ATL | 18.7 | RB1 | Healthy |  |  |
| 92 | — | James Cook III | BUF | 18.1 | RB1 | Healthy |  |  |
| 91 | +1 | Chuba Hubbard | CAR | 21.2 | RB1 | Healthy |  |  |
| 89 | +33 | Kenneth Walker III | KC | 22.9 | RB1 | Healthy |  | +33 vs last board |
| 86 | -1 | Bucky Irving | TB | 17.7 | RB1 | Healthy |  |  |
| 85 | -1 | Christian McCaffrey | SF | 20.2 | RB1 | Healthy |  |  |
| 80 | -1 | Javonte Williams | DAL | 17.4 | RB1 | Healthy |  |  |
| 79 | -2 | Jonathan Taylor | IND | 15.7 | RB1 | Healthy | BYE |  |
| 79 | -1 | Tony Pollard | TEN | 14.8 | RB1 | Healthy |  |  |
| 75 | — | D'Andre Swift | CHI | 16.2 | RB1-split | Healthy |  |  |
| 75 | -1 | Derrick Henry | BAL | 14.9 | RB1 | Healthy | BYE |  |
| 71 | +26 | Bhayshul Tuten | JAX | 14.5 | RB1 | Questionable |  | +26 vs last board; Questionable x0.95 |
| 68 | — | Ashton Jeanty | LV | 13.7 | RB1 | Healthy | BYE |  |
| 67 | — | Jaylen Warren | PIT | 13.1 | RB1 | Healthy |  |  |
| 67 | -1 | Rhamondre Stevenson | NE | 12.9 | RB1-split | Healthy |  |  |
| 66 | +2 | Blake Corum | LAR | 12.4 | RB1-split | Healthy |  |  |
| 66 | +3 | Ollie Gordon II | MIA | 12.3 | RB1 | Healthy |  |  |
| 66 | — | Quinshon Judkins | CLE | 10.3 | RB1 | Healthy |  |  |
| 63 | -2 | Chase Brown | CIN | 10.5 | RB1 | Healthy |  |  |
| 63 | — | Kyren Williams | LAR | 14.5 | RB1-split | Questionable |  |  |
| 58 | — | Omarion Hampton | LAC | 9.8 | RB1 | Healthy |  |  |
| 57 | -1 | Cam Skattebo | NYG | 10.2 | RB1 | Questionable |  |  |
| 54 | — | Aaron Jones Sr. | MIN | 10.0 | RB1 | Healthy |  |  |
| 49 | -1 | Saquon Barkley | PHI | 7.7 | RB1-split | Questionable |  |  |
| 46 | +1 | Braelon Allen | NYJ | 10.3 | RB1 | Healthy | BYE |  |
| 46 | +2 | Jacory Croskey-Merritt | WAS | 9.5 | RB1-split | Healthy |  |  |
| 37 | +1 | Tyler Allgeier | ARI | 8.2 | RB1-split | Healthy |  |  |
| 30 | — | Breece Hall | NYJ | 11.5 | committee | Healthy | BYE |  |
| 30 | — | David Montgomery | HOU | 8.8 | committee | Healthy |  |  |
| 30 | — | Emmett Johnson | KC | 11.4 | committee | Healthy |  |  |
| 30 | — | Jonah Coleman | DEN | 17.4 | committee | Healthy |  |  |
| 30 | — | Jordan Mason | MIN | 7.0 | committee | Healthy |  |  |
| 30 | — | Josh Jacobs | GB | 12.8 | committee | Questionable |  |  |
| 30 | — | Travis Etienne Jr. | NO | 7.9 | committee | Healthy |  |  |
| 30 | — | Zach Charbonnet | SEA | 7.8 | committee | Healthy |  |  |
| 28 | -2 | Chris Rodriguez Jr. | JAX | 7.2 | committee | Healthy |  |  |
| 27 | -1 | Alvin Kamara | NO | 8.5 | committee | Healthy |  |  |
| 27 | +1 | Rico Dowdle | PIT | 4.8 | committee | Healthy |  |  |
| 25 | +7 | J.K. Dobbins | DEN | 5.8 | RB1-split | Healthy |  |  |
| 25 | -1 | Jadarian Price | SEA | 6.1 | committee | Healthy |  |  |
| 24 | +1 | Rachaad White | WAS | 6.7 | committee | Healthy |  |  |
| 19 GUESS (19.11) | -1 | RJ Harvey | DEN | 9.2 | committee | IR |  | IR x0.67; committee RB 11% cap 30; GUESS inputs |
| 16 | — | Corey Kiner | NE | 2.6 | committee | Healthy |  |  |
| 15 GUESS (14.53) | +1 | De'Von Achane | MIA | 7.0 | committee | IR |  | IR x0.50; committee RB 14% cap 30; GUESS inputs |
| 15 | -2 | Kaleb Johnson | GB | 3.7 | committee | Healthy |  |  |
| 14 | -2 | Kimani Vidal | LAC | 4.6 | committee | Doubtful |  |  |
| 12 GUESS (12.39) | -1 | TreVeyon Henderson | NE | 5.2 | committee | IR |  | IR x0.67; committee RB 21% cap 30; GUESS inputs |
| 9 GUESS (9.13) | — | Brian Robinson Jr. | ATL | 2.2 | committee | IR |  | IR x0.67; committee RB 19% cap 30; GUESS inputs |

## WR

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 98 | — | Jaxon Smith-Njigba | SEA | 22.4 | WR1 | Healthy |  |  |
| 94 | — | Amon-Ra St. Brown | DET | 16.5 | WR1 | Healthy |  |  |
| 92 | -2 | CeeDee Lamb | DAL | 18.8 | WR1 | Healthy |  |  |
| 88 | — | Ja'Marr Chase | CIN | 15.4 | WR1 | Healthy |  |  |
| 82 | — | Justin Jefferson | MIN | 11.3 | WR1 | Healthy |  |  |
| 82 | — | Matthew Golden | GB | 13.8 | WR2 | Healthy |  |  |
| 79 | -1 | Chris Olave | NO | 13.6 | WR1 | Healthy |  |  |
| 79 | -1 | Drake London | ATL | 11.6 | WR1 | Healthy |  |  |
| 79 | -1 | Malik Nabers | NYG | 12.1 | WR1 | Healthy |  |  |
| 78 | +25 | Christian Watson | GB | 15.7 | WR1 | Questionable |  | +25 vs last board; Questionable x0.95 |
| 77 | — | DeVonta Smith | PHI | 16.7 | WR1 | Questionable |  |  |
| 75 | +27 | Tee Higgins | CIN | 15.6 | WR2 | Questionable |  | +27 vs last board; Questionable x0.95 |
| 74 | -1 | Tetairoa McMillan | CAR | 12.1 | WR1 | Healthy |  |  |
| 74 | -2 | Zay Flowers | BAL | 13.3 | WR1 | Healthy | BYE |  |
| 72 | -2 | Nico Collins | HOU | 13.8 | WR1 | Healthy |  |  |
| 70 | -3 | George Pickens | DAL | 13.8 | WR2 | Healthy |  |  |
| 68 | +25 | Parker Washington | JAX | 13.4 | WR | Questionable |  | +25 vs last board; Questionable x0.95 |
| 66 | -1 | Luther Burden III | CHI | 10.9 | WR1 | Healthy |  |  |
| 65 | — | Mike Evans | SF | 12.5 | WR1 | Healthy |  |  |
| 62 | -1 | Garrett Wilson | NYJ | 10.8 | WR1 | Healthy | BYE |  |
| 61 | — | Jameson Williams | DET | 11.6 | WR2 | Healthy |  |  |
| 59 | -2 | Stefon Diggs | WAS | 10.9 | WR1 | Healthy |  |  |
| 56 | — | Emeka Egbuka | TB | 9.1 | WR1 | Healthy |  |  |
| 53 | — | DJ Moore | BUF | 9.9 | WR1 | Healthy |  |  |
| 53 | — | KC Concepcion Jr. | CLE | 10.2 | WR2 | Healthy |  |  |
| 52 | — | Jalen Coker | CAR | 10.3 | WR2 | Healthy |  |  |
| 50 | -1 | DK Metcalf | PIT | 8.0 | WR1 | Healthy |  |  |
| 49 | -2 | Rome Odunze | CHI | 9.4 | WR2 | Healthy |  |  |
| 48 | -1 | Rashee Rice | KC | 8.4 | WR1 | Healthy |  |  |
| 47 | — | Jaylen Waddle | DEN | 7.5 | WR1 | Healthy |  |  |
| 43 | -1 | Khalil Shakir | BUF | 8.0 | WR2 | Healthy |  |  |
| 43 | — | Ladd McConkey | LAC | 8.3 | WR1 | Healthy |  |  |
| 40 GUESS (39.92) | -3 | Michael Wilson | ARI | 10.6 | WR | IR |  | IR x0.67; GUESS inputs |
| 37 | — | Deebo Samuel Sr. | SF | 10.4 | WR2 | Questionable |  |  |
| 36 | +13 | Denzel Boston | CLE | 6.7 | WR1 | Questionable |  | +13 vs last board; Questionable x0.95 |
| 34 | -2 | Josh Downs | KC | 7.2 | WR2 | Healthy |  |  |
| 34 | -1 | Makai Lemon | PHI | 6.3 | WR2 | Healthy |  |  |
| 32 | — | Germie Bernard | PIT | 7.4 | WR2 | Healthy |  |  |
| 31 GUESS (31.45) | +3 | Davante Adams | LAR | 14.5 | WR | IR |  | IR x0.50; GUESS inputs |
| 31 | -1 | Tre Tucker | LV | 6.1 | WR1 | Healthy | BYE |  |
| 28 | +10 | Jordan Addison | MIN | 6.4 | WR2 | Questionable |  | +10 vs last board; Questionable x0.95 |
| 27 | -2 | DeMario Douglas | NE | 7.1 | WR1 | Healthy |  |  |
| 25 | — | Adonai Mitchell | NYJ | 6.3 | WR2 | Healthy | BYE |  |
| 24 GUESS (24.2) | +5 | Malik Washington | MIA | 7.5 | WR | IR |  | IR x0.67; GUESS inputs |
| 21 | — | Xavier Worthy | KC | 5.2 | WR | Healthy |  |  |
| 20 | -1 | Courtland Sutton | DEN | 4.7 | WR2 | Healthy |  |  |
| 20 | -2 | Marvin Harrison Jr. | HOU | 5.8 | WR | Healthy |  |  |
| 19 | — | Tank Dell | HOU | 5.3 | WR2 | Healthy |  |  |
| 18 | — | Keon Coleman | BUF | 4.2 | WR | Healthy |  |  |
| 17 | -2 | Ryan Flournoy | DAL | 5.9 | WR | Healthy |  |  |
| 14 | -3 | Antonio Williams | WAS | 5.2 | WR | Doubtful |  |  |
| 14 | -1 | Jerry Jeudy | CLE | 4.9 | WR | Healthy |  |  |
| 13 | -1 | Brian Thomas Jr. | JAX | 3.9 | WR | Healthy |  |  |

## TE

| Val | Δ | Player | Team | PPG | Role | Inj | Bye | Why (moves ≥8) |
|---:|---:|---|---|---:|---|---|---|---|
| 89 | — | Trey McBride | ARI | 13.2 | TE1 | Healthy |  |  |
| 85 | -2 | George Kittle | SF | 12.3 | TE1 | Healthy |  |  |
| 82 | -2 | Isaiah Likely | NYG | 11.3 | TE1 | Healthy |  |  |
| 67 | — | Travis Kelce | KC | 10.8 | TE1 | Healthy |  |  |
| 65 | — | Harold Fannin Jr. | CLE | 8.6 | TE1 | Healthy |  |  |
| 65 | — | Sam LaPorta | DET | 8.9 | TE1 | Healthy |  |  |
| 65 | — | T.J. Hockenson | MIN | 9.3 | TE1 | Healthy |  |  |
| 58 | +3 | Brock Bowers | LV | 15.6 | TE | Out | BYE |  |
| 56 | -2 | Tyler Warren | IND | 7.8 | TE1 | Healthy | BYE |  |
| 48 | — | Tucker Kraft | GB | 7.0 | TE1 | Healthy |  |  |
| 41 | — | Dalton Kincaid | BUF | 7.9 | TE1 | Healthy |  |  |
| 38 | -1 | Michael Mayer | LV | 9.7 | TE1 | Healthy | BYE |  |
| 34 | +15 | Brenton Strange | JAX | 6.4 | TE1 | Questionable |  | +15 vs last board; Questionable x0.95 |
| 34 | -2 | Chig Okonkwo | WAS | 6.7 | TE1 | Healthy |  |  |
| 32 | -2 | Kyle Pitts Sr. | ATL | 6.1 | TE1 | Healthy |  |  |
| 25 | — | Colston Loveland | CHI | 6.8 | TE2 | Out |  |  |
| 22 | — | Mark Andrews | BAL | 3.1 | TE1 | Healthy | BYE |  |
| 21 | +7 | Dallas Goedert | PHI | 5.3 | TE1 | Questionable |  |  |
| 10 | — | Pat Freiermuth | PIT | 3.1 | TE1 | Healthy |  |  |

## Sanity: 15 biggest value vs production-percentile gaps

| Player | Pos | Value | Prod % | Gap | Why |
|---|---|---:|---:|---:|---|
| Davante Adams | WR | 31 | 87 | 56 | IR x0.50; GUESS inputs |
| Jonah Coleman | RB | 30 | 85 | 55 | committee RB 38% cap 30 |
| Carson Wentz | QB | 45 | 0 | 45 | +40 vs last board; SF QB1 floor 45; GUESS inputs |
| Brock Bowers | TE | 58 | 100 | 42 | Out x0.65 |
| Jacoby Brissett | QB | 45 | 3 | 42 | SF QB1 floor 45; buy-low: volume > points |
| Baker Mayfield | QB | 45 | 6 | 39 | SF QB1 floor 45; buy-low: volume > points |
| Michael Mayer | TE | 38 | 72 | 34 | proj 11 / prod 72 / role 33 |
| J.J. McCarthy | QB | 45 | 12 | 33 | SF QB1 floor 45; buy-low: volume > points |
| Josh Jacobs | RB | 30 | 62 | 32 | Questionable x0.95; committee RB 18% cap 30 |
| Kyler Murray | QB | 45 | 15 | 30 | SF QB1 floor 45; buy-low: volume > points; GUESS inputs |
| Drake Maye | QB | 47 | 76 | 29 | Out x0.65; GUESS inputs |
| Breece Hall | RB | 30 | 56 | 26 | committee RB 38% cap 30 |
| Emmett Johnson | RB | 30 | 54 | 24 | committee RB 34% cap 30 |
| Saquon Barkley | RB | 49 | 25 | 24 | Questionable x0.95; buy-low: volume > points |
| Dak Prescott | QB | 70 | 94 | 24 | SF QB1 floor 45 |

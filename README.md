# IPL Data Analysis using Power BI

An interactive Power BI dashboard that analyses **636 IPL matches (2008 - 2017)** and about **150,000 ball-by-ball records**. It finds the top teams and players, shows how much the toss matters, and shows which cities and stadiums host the most matches.

## Dashboard Preview

| Page 1: Toss analysis | Page 2: Team and player performance |
|---|---|

| Page 3: Top and lowest performance | Page 4: Bowling and wickets |
|---|---|

| Page 5: Toss decisions, cities and stadium |
|---|

## Project Goals

- Identify the most successful IPL teams and players.
- Find out whether winning the toss helps a team win the match.
- Find the best batsmen, bowlers and fielders, and the lowest scorers.
- Find which cities host the most matches and the lucky stadium of the top team.
- Turn the findings into advice for player selection and match strategy.

## Questions the Dashboard Answers

| Question | Dashboard page |
|---|---|
| Highest and lowest scorers | Page 3 |
| Bowlers with the most wickets and zero wickets | Pages 3 and 4 |
| Stats of the top 5 bowlers | Page 4 |
| Top fielders by catches and run-outs | Page 3 |
| Tosses won by each team and matches won after the toss | Page 1 |
| Most successful teams | Page 2 |
| Most sixes and fours by players and teams | Page 2 |
| Toss decisions, overall and team-wise | Pages 1 and 5 |
| Matches hosted by city and the lucky stadium | Page 5 |

Every page has a **Season** slicer that filters all charts on the page.

## Dataset

Two CSV files were used.

| File | Rows | Description |
|---|---|---|
| `matches.csv` | 636 | One row per match: season, city, venue, teams, toss, result, winner, Player of the Match |
| `deliveries.csv` | 150,460 | One row per ball: batsman, bowler, runs, extras, dismissal type, fielder |

The two files are linked by `deliveries[match_id]` to `matches[id]` (many-to-one).

## Data Cleaning (Power Query)

| Issue | Fix |
|---|---|
| Rising Pune Supergiant spelled two ways | Replaced with one name in all team columns |
| 7 blank cities | Set to `Dubai` (all played at Dubai International Cricket Stadium) |
| 3 blank winners and Player of the Match | Set to `No Result` and `N/A` (abandoned matches) |
| 1 match with blank umpires | Set to `Unknown` |
| Mohali stadium recorded under two names | Merged into one venue name |
| `umpire3` empty in every row | Column removed |
| No wicket in `dismissal_kind` and `fielder` is stored as the text `No` | Treated as no wicket when building the wicket flag |

Helper columns added: `IsFour`, `IsSix`, `IsBowlerWicket` (excludes run-outs, retired hurt and obstructing the field) and `toss_winner_won_match`.

## Key Findings

- **Most successful team:** Mumbai Indians, with 92 wins, followed by Chennai Super Kings (79) and Kolkata Knight Riders (77).
- **Lucky stadium:** Mumbai Indians won 34 matches at Wankhede Stadium, far more than at any other ground.
- **Toss:** teams that won the toss won the match only 51.1% of the time. Captains chose to field first in 57% of matches.
- **Batting:** SK Raina scored the most runs (4,540). CH Gayle hit the most sixes (265) and G Gambhir the most fours (484).
- **Bowling:** SL Malinga took the most wickets (154) with an economy of 6.88. 46 bowlers took no wickets.
- **Fielding:** KD Karthik has the most dismissals (127), and the top three fielders are wicket-keepers.
- **Venues:** Mumbai hosted the most matches (85), followed by Bangalore (66) and Kolkata (61).

## Recommendations

- In auctions, pay for bowlers with many wickets and a low economy, for big hitters, and for wicket-keepers who also score runs.
- Field first after winning the toss unless the pitch strongly favours batting.
- Prepare squads and pitches for the home ground.
- Track strike rate, economy and win % after the toss every season.

## How to Use

1. Download or clone this repository.
2. Open `IPL_Analysis.pbix` in **Power BI Desktop**.
3. If Power BI cannot find the data, go to **Home -> Transform data -> Data source settings**, and point both sources to the files in the `data/` folder.
4. Use the **Season** buttons on any page to filter the charts.

## Tools Used

Power BI Desktop, Power Query, DAX, Microsoft Word (report), screen recording (walkthrough video).

## Limitations

- The data covers the 2008 - 2017 seasons only.
- Player statistics exclude super overs. The headline cards on Page 1 include them, so small differences appear.
- Bowler runs exclude byes and leg-byes.
- Teams with few matches (Gujarat Lions, Pune Warriors, Kochi Tuskers Kerala) give weak percentages.
- The data shows patterns, not causes. It has no information on pitch, weather or player form.

# Why Did Arsenal Win the 2025/26 Premier League? — Power BI Analytics Project

An interactive **Power BI** data visualization project answering **"Why did Arsenal win the 2025/26 Premier League?"** using real match-level, expected goals (`xG`/`xGA`), shot-situation, and player statistics across the **2024/25** and **2025/26** Premier League seasons.

> **Course:** Data Visualization — Faculty of Computer and Data Sciences, Alexandria University

---

## Key Analytical Findings (2025/26 Season)

| Metric | Arsenal (2025/26) | Benchmark / Rival Comparison |
| :--- | :---: | :--- |
| **Final Record & Points** | **85 pts** (26W – 7D – 5L) | **+7 pts** ahead of Manchester City (78 pts); **+11 pts** vs 2024/25 (74 pts) |
| **Title Race Turning Point** | **Matchweek 34** | Reclaimed 1st after MW 33 tie with City and won final 5 matches |
| **Attack vs. Defence** | **71 GF / 27 GA** | Man City scored more (77), but Arsenal had the **#1 defence** (-25.3 vs League Avg 52.3; **19 Clean Sheets**) |
| **Expected Goals (`xG`/`xGA`)** | **77.49 xG / 33.13 xGA** | No finishing luck (`G - xG = -6.49`); prevented **+6.13 goals** above `xGA` (#1 `xGD = +44.35`) |
| **Set-Piece Dominance** | **23 goals (32.4%)** | Record **19 corner goals** — more than double Man City (**14.3%**, 11 goals) & above League Avg (**23.3%**) |
| **Home & Away Split** | **47 Home / 38 Away** | **+8 Home pts** jump vs 2024/25 (39 ➔ 47); **#1 Away record** (+5 ahead of City's 33) |
| **Big Games vs. Rest** | **1.10 PPG vs Top 6** | All 5 losses came vs Top 6, while Arsenal went **UNBEATEN in 28 games vs 7th–20th (23W–5D–0L, 2.64 PPG)** |
| **Game Control & Discipline** | **94.4% HT Lead Wins** | Won **17/18** when leading at HT (vs City's **66.7%**, 16/24); **0 Red Cards**, **0 Penalties Faced**, **51 Yellows** (#1 cleanest) |

---

## Dashboard Preview

### Star Schema Data Model
![Star Schema Data Model](assets/model_star_schema.png)

### Report Pages
| 1. Title Race & Executive Overview | 2. Attack, Defence & xG |
| :---: | :---: |
| ![Title Race](assets/page1_title_race.png) | ![Attack & xG](assets/page2_attack_xg.png) |

| 3. Set Pieces & Top 6 Big Games | 4. Home vs Away & England Map |
| :---: | :---: |
| ![Set Pieces & Top 6](assets/page3_set_pieces_top6.png) | ![Home vs Away](assets/page4_home_away.jpg) |

| 5. Key Players & Squad Engine | 6. Discipline & Control (Q8) |
| :---: | :---: |
| ![Key Players](assets/page5_key_players.jpg) | ![Discipline & Control](assets/page6_discipline_control.jpg) |

---

## Repository Structure

```text
.
├── 01_Raw_Data/
│   ├── matches_2025_26.csv                     # football-data.co.uk (380 matches)
│   ├── matches_2024_25.csv                     # football-data.co.uk (380 matches)
│   ├── understat_fixtures_2526.csv             # Understat archive match xG/xGA (380 matches)
│   ├── understat_fixtures_2425.csv             # Understat archive match xG/xGA (380 matches)
│   ├── understat_standings_2526.csv            # Understat archive 2025/26 xG table
│   ├── understat_standings_2425.csv            # Understat archive 2024/25 xG table
│   ├── understat_shots_2526.csv                # 9,524 Premier League shots with situation tags
│   ├── understat_goals_by_situation_2526.csv   # Aggregated Open Play / Set Piece / Corner / Penalty goals
│   ├── whoscored_goal_types_2526.csv           # Goals For & Against by type (all 20 teams)
│   ├── fbref_arsenal_players_2526.csv          # Arsenal player stats (Goals, Assists, Minutes)
│   ├── fbref_arsenal_gk_2526.csv               # Arsenal goalkeeping & Clean Sheets
│   ├── fbref_league_squad_stats_2526.csv       # 20-team squad stats, possession & cards
│   └── fbref_league_gk_stats_2526.csv          # 20-team goalkeeping, clean sheets & penalties faced
├── 02_Helper_Tables/
│   ├── Team_Mapping.csv                        # Unified club names across all 4 data sources
│   ├── Dim_Team_Info.csv                       # Ranks, tiers, stadiums & Lat/Long coordinates
│   └── Arsenal_Editorial_Theme.json            # Custom Power BI JSON theme
├── 03_PowerBI/
│   └── Football_project.pbix                   # Interactive Power BI report (40 visuals, 12 visual types)
├── 04_Deliverables/
│   ├── Arsenal_PowerBI_Study_Defense_Guide.pdf # Bilingual step-by-step study & oral defense guide
│   └── Report_Template_FillInYourWords.html    # Editable 6-page written report template
└── assets/                                     # Dashboard screenshots embedded in this README
```

---

## Architecture & Technical Highlights

- **Power Query ETL:** Unpivoted 760 matches across two seasons into **Team-Match Grain** (1,520 rows), merged Understat `xG`/`xGA` with 100% accuracy (380/380 per season), standardized club names via a staging `Team_Mapping` table (`Enable load = Off`), and constructed the mandatory **`Matchweek` (1–38)** column in Power Query via `Table.Group` + `Table.Sort` + `Table.AddIndexColumn`.
- **Star Schema:** 5 Dimension tables (`Dim_Team`, `Dim_Opponent` role-playing dimension, `Dim_Season`, `Dim_Matchweek`, `Dim_Date`) filtering 4 Fact tables (`Fact_TeamMatches`, `Fact_GoalsBySituation`, `Fact_PlayerStats`, `Fact_LeagueSquadStats`) via clean `1:*` single-direction relationships.
- **DAX Measures:** Running totals (`Cumulative Points`), Premier League tie-breaking `RANKX` (`League Rank`, `Weekly Rank`), `xG` overperformance (`G minus xG`, `xGA minus GA`), dynamic benchmarks (`AVERAGEX`), set-piece shares, YoY comparisons, and conditional highlighting (`Arsenal Bar Color`).
- **Interactivity:** Slicers (`Season`, `Venue`, `Opponent Tier`, `PrimaryPos`), vertical `Page Navigator`, hidden Drill-Through page (`Team Dossier`), and 3 Bookmarks (`Show Guide`, `Hide Guide`, `Reset Filters`).

---

## Data Sources

- **Match Results & Stats:** [football-data.co.uk](https://www.football-data.co.uk/englandm.php)
- **Expected Goals (`xG`/`xGA`) & Shots:** Understat Archive via [xGTables.io](https://www.xgtables.io)
- **Player & Squad Stats:** [FBref](https://fbref.com/en/comps/9/2025-2026)
- **Goal Type Verification:** [WhoScored](https://www.whoscored.com)

# WPL Dashboard: English Premier League 2024-25 (Power BI)

An interactive 3-page Power BI dashboard on the 2024-25 English Premier League season: the league table and title race, team performance, and player performance. Built with a pink and purple glass theme and a star schema.

![WPL Overview](screenshots/page1-overview.png)

---

## Business questions this dashboard answers

- Who won the title race, and how did each team's points build up week by week?
- Which teams score the most, concede the least, and create the best chances (xG)?
- Does more possession or a bigger wage bill lead to more points?
- How do home and away results differ, and how big are the crowds?
- Who are the top scorers and assisters, and who beats their expected goals?
- Which players are the highest paid?

---

## Dataset

| Item | Detail |
|---|---|
| Source | Eight CSV files: fixtures, player stats, player possession stats, player salaries, team stats, team possession stats, team salaries and standings |
| Coverage | 20 teams, 380 matches (16 Aug 2024 to 25 May 2025), 38 match weeks |
| Players | 571 player records from 64 nations |
| Wage figures | Shown in the currency of the source salary files |

---

## Data preparation

- **Rebuilt the league table from the 380 fixtures**, because the standings file was one match out of date (Liverpool showed 83 points instead of 84).
- **Fixed garbled player names** (72 accented names) in the possession file, so that all 571 players match across files.
- **Matched players on name plus team**, because 12 players moved clubs during the season.
- **Left 59 missing salaries blank** instead of filling them with zero, so averages and totals are not distorted.
- **Turned each fixture into two rows** (one per team), which makes wins, goals and points easy to total for each team.
- Cleaning was done in Python (pandas) and the clean files were loaded into Power BI.

---

## Data model

A **star schema** with one dimension table and two fact tables. Both relationships are many-to-one with single-direction filtering.

| Table | Type | Rows | Contents |
|---|---|---|---|
| `Dim_Team` | Dimension | 20 | Team details: squad size, average age, possession, cards, xG, wage bill |
| `Fact_TeamMatches` | Fact | 760 | One row per team per match: goals, points, result, stadium, attendance |
| `Fact_Players` | Fact | 571 | One row per player: goals, assists, xG, minutes, age, position, salary |
| `All Measure` | Measures | - | 29 measures for results, goals, players, xG and wages |

`Dim_Team[Team]` connects to both fact tables.

---

## Dashboard pages

### Page 1: Overview
The league at a glance.

![Overview](screenshots/page1-overview.png)

- KPI cards: **Matches**, **Goals For**, **Goals per Match**, **Avg Attendance**, **League Leader** and **Top Scorer**
- League table with **Matches, Wins, Draws, Losses, Goals For, Goals Against and Goal Difference**
- Line chart of **Cumulative Points by week** for each team (the title race)
- Column chart of **Goals by week**
- Bar chart of **Points by team**
- Slicers for **Home / Away** and **Team**, plus navigation buttons

### Page 2: Teams
How team style relates to results.

![Teams](screenshots/page2-teams.png)

- Scatter chart: **Goals For vs Goals Against**
- Scatter chart: **Points vs Possession**
- Scatter chart: **Points vs Wage Bill**
- Bar chart: **Player Goals vs Team xG** for each team
- Table of team details: squad size, average age, possession %, yellow cards, red cards and annual wage bill

### Page 3: Players
Who stands out.

![Players](screenshots/page3-players.png)

- Bar charts of **Top Scorers** and **Top Assisters**
- Scatter chart: **Goals vs xG** for each player
- Column chart of **annual wages by player**
- Player table: team, position, age, minutes, goals, assists and xG
- Slicers for **Team** and **Position**

---

## Interactivity

- **Navigation buttons** at the top of every page
- **Slicers** that filter every visual on the page (Home/Away, Team, Position)
- **Cross-filtering:** clicking a team, bar or bubble filters the other visuals
- Custom pink and purple **glass backgrounds** for each page

---

## Key insights

- **Liverpool won the title with 84 points** (25 wins, 9 draws, 4 losses, 86 goals scored, +45 goal difference). Arsenal finished second with 74, Manchester City third with 71, then Chelsea (69) and Newcastle (66).
- **Southampton (12 points), Ipswich Town (22) and Leicester City (25) finished in the bottom three.**
- **1,115 goals were scored in 380 matches, an average of 2.93 per match.**
- **Liverpool had the best attack (86 goals) and Arsenal the best defence (34 conceded).**
- **Home advantage was real:** 155 home wins (40.8%), 93 draws (24.5%) and 132 away wins (34.7%). Home teams scored 575 goals against 540 for away teams.
- **Mohamed Salah led the league with 28 goals and 18 assists** (46 goal contributions). Alexander Isak scored 23, Erling Haaland 21 and Chris Wood 20.
- **Chris Wood beat his expected goals by the most:** 20 goals from 12.6 xG (+7.4).
- **Manchester City had the most possession (61.6%)**, ahead of Liverpool (57.4%) and Chelsea (57.3%).
- **Average home attendance was about 40,400.** The biggest crowd was 73,839 at Old Trafford, and Manchester United had the highest average (about 73,700).
- **Manchester City had the highest annual wage bill (about 271M)**, followed by Manchester United (about 243M) and Chelsea (about 231M).
- **Money did not guarantee points:** Manchester United paid about 5.8M per point, while Brentford paid only about 1.0M per point.
- **Kevin De Bruyne was the highest-paid player** (about 25.4M a year).

---

## Design

| Element | Choice |
|---|---|
| Theme | Pink and purple glass |
| Backgrounds | A custom background for each of the 3 pages |
| Navigation | Buttons at the top of each page |
| Page size | 1920 x 1080 |

---

## Repository contents

```
.
├── README.md
├── report/        Power BI file (.pbix)
├── data/          Cleaned CSV files
└── screenshots/   Dashboard page images
```

To open the report, download the `.pbix` file from the `report` folder and open it in **Power BI Desktop**.

---

## Tools used

- **Python (pandas)**: cleaning and combining the eight source files
- **Power BI Desktop**: modelling, measures and report design
- **Power Query**: loading and shaping the data

---

## Author

**Uday Marathe**
Vadodara, Gujarat

- LinkedIn: [linkedin.com/in/uday-marathe](https://linkedin.com/in/uday-marathe)
- Email: udaymarathe00@gmail.com
- GitHub: [udaymarathe00](https://github.com/udaymarathe00)

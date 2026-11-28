
# 🏏 IPL Data Analysis Dashboard (Power BI)

An interactive Power BI dashboard analyzing Indian Premier League (IPL) match outcomes, venue pitch behavior, team win ratios, and individual player performance.

## 📊 Dashboard Overview

The dashboard provides a high-level summary of IPL statistics through KPI cards and detailed breakdowns across teams, venues, and players:

- **Key Performance Indicators (KPI Cards):**
  - **Total Matches:** 342
  - **Highest 1st Innings Score:** 244
  - **Toss Win to Match Win %:** 0.50 (50%)
  - **Featured Player Highlight:** Displays player name with a dynamic tooltip for `Runs_Scored`
- **Visualizations:**
  - **Team Performance (`Win_Ratio_Pct` by Team):** Horizontal bar chart comparing franchises including Chennai Super Kings, Delhi Capitals, Gujarat Titans, Kolkata Knight Riders, Lucknow Super Giants, Mumbai Indians, and Punjab Kings.
  - **Venue & Pitch Analysis (`Avg_1st_Inn_Score` by Venue and Pitch Type):** Compares scoring trends across major stadiums (Arun Jaitley Stadium, Eden Gardens, M. A. Chidambaram Stadium, M. Chinnaswamy Stadium, Narendra Modi Stadium) categorized by pitch type (*Balanced*, *Batting Friendly*, and *Spin Friendly*).
  - **Player Bowling & All-Round Impact (`Wickets` and `Economy rate` by Player):** Compares key players such as Andre Russell, Arshdeep Singh, and Hardik Pandya.

---

## 🛠️ Tech Stack & Tools

- **Data Source:** Microsoft Excel (`IPL_Data_Analysis_Portfolio.xlsx`)
- **BI & Visualization:** Microsoft Power BI Desktop
- **Data Transformation:** Power Query
- **Calculations:** DAX (Data Analysis Expressions)

---

## 🚀 How I Built This Dashboard

### 1. Data Ingestion & Cleaning (Power Query)
- Imported the Excel workbook (`IPL_Data_Analysis_Portfolio.xlsx`) into Power BI Desktop, loading the primary tables:
  - `Matches_Raw` (containing `Match_ID`, `Season`, `City`, `Venue`, `Pitch_Type`, `Team_1`, `Team_2`, `Toss_Winner`, `Toss_Decision`, `Innings_1_Score`, `Innings_2_Score`, `Winner`, and `Win_Margin`).
  - `Player_Stats_Raw` (containing `Player_Name`, `Matches`, `Balls_Faced`, `Fours`, `Overs_Bowled`, `Runs_Scored`, and `Wickets`).
- Verified and standardized column data types (numeric, text, and percentage formats) and checked for missing or inconsistent values in Power Query.

### 2. Data Modeling & Custom DAX Measures
Created custom DAX measures to drive the KPI cards and analytical visuals:
- **`Total Matches`** — Counts the total number of IPL matches in the dataset.
- **`highest 1st innings`** — Calculates the maximum score recorded in the first innings (`Innings_1_Score`).
- **`total win to match win %`** — Measures the proportion of matches where the team winning the toss also won the match (`Toss_Winner` = `Winner`).
- **`strike rate`** — Evaluates batting scoring efficiency.
- **`Economy rate`** — Calculates runs conceded per over bowled.

### 3. Dashboard Design & Visual Configuration
- **Top KPI Banner:** Added four Card visuals at the top of the canvas for immediate executive visibility into match volume, peak scoring, and toss impact.
- **Comparative Bar Charts:** Used clustered horizontal bar charts to make team names, stadium names, and player names easy to read without label truncation.
- **Color-Coded Legends & Tooltips:** Applied distinct color legends for `Pitch_Type` (*Balanced*, *Batting Friendly*, *Spin Friendly*) and configured custom tooltips (such as `Runs_Scored`) to surface extra context on hover without cluttering the layout.

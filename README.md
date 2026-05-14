# NFL Offensive Efficiency Analysis

## Project Overview

This project analyzes NFL offensive team statistics from the 2018–2025 seasons to explore which offensive efficiency metrics are most associated with winning games.

The analysis focuses on offensive efficiency rather than total production by creating team-level metrics such as:

- Yards per play
- Completion percentage
- Third down conversion percentage
- Red zone conversion percentage

The project includes data restructuring, feature engineering, correlation analysis, and visualizations to better understand offensive performance trends across NFL teams.

---

## Research Question

Which offensive metrics are most associated with winning NFL games?

---

## Dataset

- Source: NFL team game statistics dataset
- Seasons Used: 2018–2025
- Original Dataset Size: 6,499 games
- Filtered Dataset Size: 2,227 games
- Final Team-Level Dataset Size: 4,454 team performances

---

## Tools Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Project Workflow

1. Inspected and explored the raw NFL dataset
2. Filtered the dataset to modern NFL seasons (2018–2025)
3. Restructured game-level data into team-level format
4. Engineered offensive efficiency metrics
5. Compared winning and losing teams
6. Performed correlation analysis
7. Created visualizations to identify offensive trends
8. Aggregated team-level offensive performance

---

## Key Findings

- Completion percentage and yards per play showed the strongest relationships with winning
- Winning teams generally performed better across offensive efficiency metrics
- No single offensive metric fully determined game outcomes
- Offensive efficiency improves the probability of winning, but does not guarantee success

---

## Visualizations

### Correlation Heatmap

![Correlation Heatmap](images/offense_heatmap.png)

---

### Completion Percentage vs Yards Per Play

![Scatterplot](images/scatterplot.png)

---

### Third Down Percentage Distribution

![Third Down Boxplot](images/third_down_pct_boxplot.png)

---

### Top Teams by Yards Per Play

![Top Teams Bar Chart](images/top_teams_bar_chart.png)

---

### Yards Per Play Distribution

![Yards Per Play Boxplot](images/yards_per_play_boxplot.png)
# BI project: fitness watch activity data

When are fitness watch users most active, and when should the app send them a nudge to move?

Final project for a Business Intelligence course, built on the public [Fitbit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit) from Kaggle: 35 users, hourly steps, calories, intensity, heart rate, METs and sleep over two months.

## What was built

1. **ETL** (Python, pandas): quality checks for duplicates, missing and negative values, constant columns and text dates. About 1,000 duplicate sleep rows were removed, dates were converted to datetime, the two collection periods were merged, and hour and day-of-week features were added.
2. **Data warehouse**: a star schema with one fact table (`Fact_ACTIVITY`: steps, calories, intensity, heart rate per user per hour) and three dimensions (`DIM_USER`, `DIM_DATE`, `DIM_TIME`).
3. **Tableau dashboard**: KPIs, an hour × weekday activity heatmap, steps vs calories, METs vs heart rate, and sleep states by hour.
4. **Data mining**: K-Means clustering and association rules, explained below.

## K-Means: grouping users by when they move

**Goal:** find groups of users with similar daily rhythms, so each group gets notifications at its own best time.

**Features (one row per user):** the share of the user's steps taken in each part of the day (morning 05–11, midday 11–17, evening 17–21, night 21–05) and the share taken on weekends. Shares were used instead of raw step counts, so a very active user and a light user with the same rhythm land in the same group.

**Scaling:** all features were standardized first. Otherwise the four time-of-day columns would outweigh the single weekend column in the distance calculation.

**Choosing k:** K-Means was run for k = 2 to 7. The elbow curve had no clear bend, so k = 3 was chosen for having the highest silhouette score (0.32).

| Cluster | Users | Pattern | Notification timing |
|---|---|---|---|
| Morning people | 14 | The most morning activity of any group (37% of steps) | Early in the day |
| Midday people | 4 | 63% of steps between 11:00 and 17:00 | Around lunchtime |
| Evening / mixed | 17 | More evening and night activity than the other groups (47% of steps after 17:00) | Late afternoon and evening, especially weekends |

A silhouette of 0.32 means the groups are real but overlap; some users sit between two groups. The midday cluster has only 4 users, so it is a lead rather than a firm segment.

## Association rules: which days go together

**Goal:** find days of the week that tend to be active together, so a notification on one day can build on activity from the days before.

**How:** for each user and weekday, a day counted as "active" if the user's average steps that day were above their own overall average. Each user became a "basket" of active days, and the Apriori algorithm found day combinations that often appear together (support ≥ 15%, confidence ≥ 50%).

**Reading the numbers:** support = how many users show the whole pattern; confidence = how often the second part follows when the first part is true; lift = how much more likely that is than chance (above 1 = a real link).

| Rule | Confidence | Lift | What it suggests |
|---|---|---|---|
| Active Mon + Tue → active Thu | 86% | 2.14 | Users with a strong start to the week keep a routine; a Thursday reminder will likely land |
| Active Sun → active Sat | 83% | 1.39 | Weekend activity comes in pairs |

## Files

| Path | What it is |
|---|---|
| `notebooks/1_ETL.ipynb` | Load, clean and transform the raw CSVs |
| `notebooks/2_build_DWH.ipynb` | Build the fact and dimension tables |
| `notebooks/3_KMeans_clustering.ipynb` | User segments by time of day |
| `notebooks/4_association_rules.ipynb` | Day-of-week activity patterns |
| `tableau/fitbit_activity_dashboard.twbx` | The dashboard (open with Tableau Public or Desktop) |

**Tools:** Python (pandas, scikit-learn, mlxtend), Google Colab, Tableau.

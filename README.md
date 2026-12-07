# IPL Dataset Analysis 

### Developed by: Chidroop M J
### Registered number: 212225240029

## Experiment Title
**Exploratory Data Analysis (EDA) and Data Preprocessing on the IPL Matches Dataset**

---

## Aim
To perform dataset understanding, data cleaning, exploratory data analysis (EDA), and data transformation on the IPL matches dataset, deriving insights about matches per season, team performance, toss decisions, top venues, winning margins, and match result types.

---

## Dataset
- **File:** `matches.csv`
- **Records:** 1095 rows
- **Columns:** 21 (including `id`, `season`, `city`, `date`, `team1`, `team2`, `toss_winner`, `toss_decision`, `winner`, `result`, `result_margin`, `venue`, etc.)

---

## Tools & Libraries
- **Python 3.10**
- **pandas** — data manipulation and analysis
- **numpy** — numerical operations
- **matplotlib / seaborn** — (optional) visualization

---

## Algorithm / Procedure

1. **Import Libraries** — Import `pandas` and `numpy` for data handling and numerical operations.
2. **Load Dataset** — Read `matches.csv` using `pd.read_csv()`.
3. **Dataset Understanding** — Display the shape (rows × columns) and the first 5 records using `.shape` and `.head()`; display column names and data types using `.dtypes`.
4. **Primary Key Verification** — Check uniqueness of the `id` column using `is_unique` and `duplicated().sum()`.
5. **Data Cleaning** — Identify missing values using `.isnull().sum()`; fill missing values in the `city` column with `"Unknown"`; remove duplicate records using `.drop_duplicates()`.
6. **Matches per Season** — Group data by `season`, count matches using `.groupby()["id"].count()`, sort in descending order, and identify the season with the highest number of matches.
7. **Top Winning Teams** — Apply `value_counts()` on the `winner` column and display the top 5 teams.
8. **CSK Wins (Filtering)** — Filter rows where `winner == "Chennai Super Kings"` and display match details along with the total count.
9. **Toss Decision Analysis** — Use `value_counts()` and `value_counts(normalize=True)` on `toss_decision` to compute frequency and percentage; identify the most preferred decision.
10. **Season-wise Toss Analysis** — Apply `pd.crosstab()` on `season` vs `toss_decision` and use `idxmax(axis=1)` to find the most preferred decision per season.
11. **Top Venues** — Apply `value_counts()` on `venue` and display the top 5 venues.
12. **Winning Margin Analysis** — Create a `win_margin` column from `result_margin`; find the match with the largest margin using `idxmax()` and display the top 10 matches using `.sort_values()`.
13. **Match Result Types** — Apply `value_counts()` on the `result` column to find frequency of runs, wickets, tie, and no result.
14. **Datetime Conversion** — Convert `date` column using `pd.to_datetime()` and display data type before and after conversion.
15. **Year Extraction** — Create a new `year` column using `df["date"].dt.year`.
16. **Create `win_type` Column** — Apply a custom function mapping `result` values (`runs`, `wickets`, `tie`, `no result`) to meaningful descriptions (`Won by Runs`, `Won by Wickets`, `Tie`, `No Result`).
17. **Final Verification** — Display dataset shape and sample of newly created columns.

---

## Program

```python

# ============================================================
# EXPERIMENT 1: EXPLORATORY DATA ANALYSIS (EDA) ON IPL DATASET
# ============================================================

# 1. IMPORT LIBRARIES AND LOAD DATASET

import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

url = "https://raw.githubusercontent.com/mjchidroop/EDA_EXP_01/main/matches.csv"

df = pd.read_csv(url)

print("Dataset Shape:", df.shape)
display(df.head())
print("Data Types:\n", df.dtypes)
print("Columns:", df.columns.tolist())


# ============================================================
# 2. DATASET UNDERSTANDING
# ============================================================

print("\n--- DATASET UNDERSTANDING ---")

print("Number of Rows and Columns:", df.shape)
print("Column Names:\n", df.columns.tolist())
print("Data Types:\n", df.dtypes)

print("Unique Match IDs:", df['id'].nunique())
print("Are IDs Unique:", df['id'].is_unique)

print("\nDataset Information:")
df.info()

print("\nStatistical Summary:")
display(df.describe(include='all'))


# ============================================================
# 3. DATA CLEANING
# ============================================================

print("\n--- DATA CLEANING ---")

print("Missing Values Before Cleaning:\n", df.isnull().sum())

# Fill missing city values using the most frequent city for each venue
df['city'] = df.groupby('venue')['city'].transform(
    lambda x: x.fillna(
        x.mode().iloc[0] if not x.mode().empty else 'Unknown'
    )
)

df['city'] = df['city'].fillna('Unknown')

# Remove duplicate records
df.drop_duplicates(inplace=True)

print("\nMissing Values After Cleaning:\n", df.isnull().sum())
print("Duplicate Records:", df.duplicated().sum())

print("Dataset Shape After Cleaning:", df.shape)


# ============================================================
# 4. SEASON-WISE AND TEAM-WISE ANALYSIS
# ============================================================

print("\n--- A. MATCHES PLAYED IN EACH SEASON ---")

matches_per_season = df['season'].value_counts().sort_index()

print(matches_per_season)

matches_per_season.plot(
    kind='bar',
    figsize=(10, 5),
    title='Matches Played Per IPL Season'
)

plt.xlabel("Season")
plt.ylabel("Number of Matches")
plt.show()


# B. TOP 5 WINNING TEAMS

print("\n--- TOP 5 WINNING TEAMS ---")

wins = df['winner'].value_counts()

print(wins.head(5))

wins.head(5).plot(
    kind='bar',
    title='Top 5 Winning Teams'
)

plt.xlabel("Teams")
plt.ylabel("Number of Wins")
plt.show()


# C. CHENNAI SUPER KINGS ANALYSIS

print("\n--- CHENNAI SUPER KINGS ANALYSIS ---")

csk_matches = df[
    (df['team1'] == 'Chennai Super Kings') |
    (df['team2'] == 'Chennai Super Kings')
]

csk = df[df['winner'] == 'Chennai Super Kings']

print("Total CSK Matches:", len(csk_matches))
print("Total CSK Wins:", len(csk))

display(csk)


# ============================================================
# 5. TOSS ANALYSIS
# ============================================================

# A. TOSS DECISION FREQUENCY AND PERCENTAGE

print("\n--- TOSS DECISION ANALYSIS ---")

toss = df['toss_decision'].value_counts()

print("Toss Decision Frequency:\n", toss)

print(
    "\nToss Decision Percentage:\n",
    df['toss_decision'].value_counts(normalize=True) * 100
)

toss.plot(
    kind='bar',
    title='Toss Decision Analysis'
)

plt.xlabel("Toss Decision")
plt.ylabel("Frequency")
plt.show()


# B. SEASON-WISE TOSS DECISIONS

print("\n--- SEASON-WISE TOSS DECISIONS ---")

toss_season = pd.crosstab(
    df['season'],
    df['toss_decision']
)

display(toss_season)

print("Most Preferred Toss Decision Per Season:")
print(toss_season.idxmax(axis=1))


# ============================================================
# 6. VENUE AND MATCH RESULT ANALYSIS
# ============================================================

# A. TOP 5 STADIUMS HOSTING MAXIMUM MATCHES

print("\n--- TOP 5 IPL STADIUMS ---")

venues = df['venue'].value_counts().head(5)

print(venues)

venues.plot(
    kind='barh',
    figsize=(10, 5),
    title='Top 5 IPL Stadiums'
)

plt.xlabel("Number of Matches")
plt.ylabel("Stadiums")
plt.gca().invert_yaxis()
plt.show()


# B. LARGEST WINNING MARGIN AND TOP 10 MATCHES BY RUNS

print("\n--- LARGEST WINNING MARGIN ---")

top_runs = df[
    (df['result'] == 'runs') &
    (df['result_margin'].notna())
].sort_values(
    'result_margin',
    ascending=False
)

print("Largest Winning Margin (Runs):")
display(top_runs.head(1))

print("Top 10 Matches by Winning Margin (Runs):")

display(
    top_runs[
        ['season', 'team1', 'team2', 'winner',
         'venue', 'result_margin']
    ].head(10)
)


# C. MATCH RESULT FREQUENCY

print("\n--- MATCH RESULT FREQUENCY ---")

result_type = df['result'].value_counts().reindex(
    ['runs', 'wickets', 'tie', 'no result'],
    fill_value=0
)

result_type.index = [
    'Won by Runs',
    'Won by Wickets',
    'Tie',
    'No Result'
]

print(result_type)

result_type.plot(
    kind='bar',
    title='IPL Match Result Analysis'
)

plt.xlabel("Match Result")
plt.ylabel("Frequency")
plt.show()


# ============================================================
# 7. DATE CONVERSION AND YEAR EXTRACTION
# ============================================================

print("\n--- DATE CONVERSION AND YEAR EXTRACTION ---")

df['date'] = pd.to_datetime(
    df['date'],
    errors='coerce'
)

df['year'] = df['date'].dt.year

print("Date Column Data Type:", df['date'].dtype)

print("\nExtracted Years:")
print(df[['date', 'year']].head())

print("\nMatches Per Year:")
print(df['year'].value_counts().sort_index())


# ============================================================
# 8. CREATE WIN TYPE
# ============================================================

print("\n--- WIN TYPE CREATION ---")

df['win_type'] = 'No Result'

df.loc[
    df['result'] == 'runs',
    'win_type'
] = 'Won by Runs'

df.loc[
    df['result'] == 'wickets',
    'win_type'
] = 'Won by Wickets'

df.loc[
    df['result'] == 'tie',
    'win_type'
] = 'Tie'

print(
    df[
        ['winner', 'result', 'result_margin', 'win_type']
    ].head()
)

print("\nWin Type Distribution:")
print(df['win_type'].value_counts())


# ============================================================
# 9. SAVE CLEANED DATASET
# ============================================================

print("\n--- SAVE CLEANED DATASET ---")

df.to_csv(
    'IPL_Cleaned.csv',
    index=False
)

print("Cleaned Dataset Saved Successfully!")


# ============================================================
# 10. DOWNLOAD CLEANED DATASET
# ============================================================

print("\n--- DOWNLOAD CLEANED DATASET ---")

from google.colab import files

files.download('IPL_Cleaned.csv')

print("IPL_Cleaned.csv Downloaded Successfully!")


# ============================================================
# FINAL EDA SUMMARY
# ============================================================

print("\n========== IPL EDA SUMMARY ==========")

print(
    "Season with Most Matches:",
    df['season'].value_counts().idxmax()
)

print(
    "\nMost Successful Team:",
    wins.idxmax()
)

print(
    "\nMost Preferred Toss Decision:",
    toss.idxmax()
)

print(
    "\nMost Popular Stadium:",
    venues.idxmax()
)

if not top_runs.empty:
    print(
        "\nLargest Win by Runs:",
        top_runs['result_margin'].max()
    )
else:
    print("\nLargest Win by Runs: No data available")

print("\nTotal CSK Wins:", len(csk))

print("\nWin Type Distribution:")
print(df['win_type'].value_counts())

print("\n=====================================")
print("IPL EDA EXPERIMENT COMPLETED SUCCESSFULLY!")

```

---

## Outputs:
### IMPORT LIBRARIES AND LOAD DATASET:
<img width="1783" height="739" alt="image" src="https://github.com/user-attachments/assets/4344f46e-e848-4e82-9d80-7c099c833031" />

### Dataset Understanding:
<img width="1793" height="505" alt="image" src="https://github.com/user-attachments/assets/a09063f3-f6d6-43fe-b08e-42d1977b685f" />

### Data Cleaning:
<img width="1768" height="737" alt="image" src="https://github.com/user-attachments/assets/3f16aaaa-6822-420d-87d1-a75db81b3543" />

### Season-wise and Team-wise Analysis:
<img width="841" height="513" alt="image" src="https://github.com/user-attachments/assets/8431a310-a04d-4bf5-a8fd-4a2c9dcc5e57" />

<img width="571" height="641" alt="image" src="https://github.com/user-attachments/assets/87bdea66-1b08-4c75-b6ad-57ecd67c10e5" />

### Toss Analysis:
<img width="571" height="471" alt="image" src="https://github.com/user-attachments/assets/ba964634-c49d-4aa9-93df-820a689c168b" />

<img width="1117" height="470" alt="image" src="https://github.com/user-attachments/assets/1413d953-d9ff-441d-ae58-2035cda130fb" />


### Venue and Match Result Analysis:
<img width="1117" height="470" alt="image" src="https://github.com/user-attachments/assets/042fc488-ef8e-49f7-bdf1-470117f38226" />

<img width="571" height="551" alt="image" src="https://github.com/user-attachments/assets/a2532cf8-508a-4830-8081-a934597dd7ba" />


## Result

The experiment was executed successfully. Dataset understanding, cleaning, group-by analysis, filtering, cross-tabulation, aggregation, and data transformations — were completed. The dataset is now clean and enriched with new features (`year`, `win_margin`, `win_type`), revealing that Mumbai Indians are the most successful team, fielding first is the dominant toss choice, and M. Chinnaswamy Stadium, Eden Gardens, and Wankhede Stadium are the top IPL venues.

# 🎬 TMDb Movie Analytics Using REST API

## 📌 Objective

This project demonstrates an end-to-end data analysis workflow by collecting movie data from the **TMDb (The Movie Database) REST API** and transforming it into a structured dataset using **Python** and **Pandas**. The data is cleaned, enriched with genre information, and analyzed to identify trends in movie popularity, audience ratings, vote counts, genres, and language distribution.

The project showcases practical skills in **REST API integration, data preprocessing, exploratory data analysis (EDA), visualization, and business insight generation**.

---

## 🌐 About the TMDb API

The **TMDb REST API** provides access to movie and TV show information, including popularity, ratings, genres, release dates, and audience engagement.

This project uses:

- **`/movie/popular`** endpoint to collect popular movie data.
- **Bearer Token Authentication** for secure API access.
- **Pagination** to retrieve data from 20 pages.
- **`/genre/movie/list`** endpoint to convert genre IDs into readable genre names.

---

## 🔄 Project Workflow

```text
TMDb REST API
        │
        ▼
 Download JSON Data
        │
        ▼
 Convert to Pandas DataFrame
        │
        ▼
 Data Cleaning
        │
        ▼
 Feature Engineering
        │
        ▼
 Exploratory Data Analysis (EDA)
        │
        ▼
 Business Insights
```

---

## 📊 Analysis Performed

### 🎬 Dataset Overview

| Metric | Description |
|---------|-------------|
| Total Movies | Number of movies collected from the API |
| Language Distribution | Movies grouped by original language |
| Release Date Range | Oldest and newest movie in the dataset |

---

### 📈 Popularity Analysis

| Metric | Description |
|---------|-------------|
| Popularity Distribution | Distribution of popularity scores |
| Top 10 Popular Movies | Movies with the highest popularity |
| Average Popularity | Overall popularity across the dataset |

---

### ⭐ Rating Analysis

| Metric | Description |
|---------|-------------|
| Rating Distribution | Distribution of audience ratings |
| Top Rated Movies | Highest-rated movies (minimum 500 votes) |
| Average Rating | Overall movie rating |

---

### 🗳️ Vote Analysis

| Metric | Description |
|---------|-------------|
| Vote Count Distribution | Distribution of audience votes |
| Top 10 Most Voted Movies | Movies with the highest vote counts |
| Audience Engagement | Analysis of viewer participation |

---

### 🔗 Relationship Analysis

| Analysis | Purpose |
|----------|---------|
| Popularity vs Vote Count | Understand whether popularity relates to audience engagement |
| Rating vs Vote Count | Analyze the relationship between movie ratings and audience participation |

---

### 🎭 Genre Analysis

| Metric | Description |
|---------|-------------|
| Movies by Genre | Number of movies in each genre |
| Average Rating by Genre | Genre-wise audience ratings |
| Average Popularity by Genre | Genre-wise popularity trends |

---

## 🧠 Key Insights

- Drama and Action are the most represented genres in the dataset.
- Crime, Family, and Animation receive the highest average ratings among well-represented genres.
- Horror movies have the highest average popularity among the retrieved movies.
- Popularity and vote count show almost no linear relationship, indicating that popularity reflects current audience interest rather than historical engagement.
- Movies with higher ratings generally receive more audience votes, suggesting a moderate positive relationship between quality and engagement.
- The dataset includes movies from **19 different languages**, with English-language movies being the most common.
- The collected movies span from **1930 to 2026**, providing a mix of classic and recent releases.

---

## 🛠️ Technologies Used

- Python
- Requests
- Pandas
- Matplotlib
- Jupyter Notebook
- TMDb REST API

---

## 📂 Project Structure

```text
TMDb-Movie-Analytics/
│
├── data/
│   └── tmdb_movies.csv
│
├── notebooks/
│   └── TMDb_Movie_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

---

## 🚀 Skills Demonstrated

- REST API Integration
- Bearer Token Authentication
- API Pagination
- JSON Data Extraction
- Exploratory Data Analysis (EDA)
- Data Visualization

---

## 📌 Conclusion

This project demonstrates how movie data can be collected directly from the **TMDb REST API** and transformed into a structured dataset for analysis. After cleaning and preparing the data, exploratory data analysis was performed to examine movie popularity, audience ratings, vote counts, language distribution, and genre trends.

The analysis showed that **Drama** and **Action** are the most common genres, while **Crime**, **Family**, and **Animation** achieve the highest average ratings among well-represented genres. The results also indicate that popularity is largely independent of historical vote counts, whereas higher-rated movies generally attract greater audience participation.

Overall, this project demonstrates a complete API-driven analytics workflow, covering **data collection, preprocessing, visualization, exploratory analysis, and business insight generation using Python**.

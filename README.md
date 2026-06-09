# Netflix Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Netflix Titles Dataset to uncover patterns, trends, and insights about Netflix's content library. The analysis focuses on content types, country contributions, release trends, ratings, and genre distribution.

## Objective

* Analyze Netflix content using statistical summaries and visualizations.
* Identify patterns and trends in Netflix's catalog.
* Discover key factors influencing content distribution.
* Present findings through meaningful visualizations and business insights.

## Dataset Information

Dataset: Netflix Titles Dataset

Total Records: 8,790

Total Features: 12

Key Columns:

* Type
* Title
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre (Listed In)

## Data Cleaning

The following preprocessing steps were performed:

* Checked dataset structure and data types.
* Identified and handled missing values.
* Filled missing values in:

  * Director
  * Cast
  * Country
* Removed rows with missing:

  * Date Added
  * Rating
  * Duration
* Checked for duplicate records.
* Verified dataset consistency before analysis.

## Exploratory Data Analysis

### 1. Movies vs TV Shows

Results:

* Movies: 6,126
* TV Shows: 2,664

Insight:

Movies account for approximately 70% of Netflix's catalog, making them the dominant content type.

### 2. Top Content Producing Countries

Top Countries:

1. United States
2. India
3. United Kingdom
4. Japan
5. South Korea

Insight:

The United States contributes the highest number of titles, while India holds a strong second position, highlighting Netflix's global content strategy.

### 3. Content Release Trend

Key Findings:

* Steady growth from 2007 to 2014
* Rapid expansion between 2015 and 2018
* Peak content production in 2018
* Gradual decline after 2018

Insight:

Netflix experienced significant content growth during its global expansion period.

### 4. Content Ratings Analysis

Top Ratings:

* TV-MA
* TV-14
* TV-PG

Insight:

Netflix primarily targets mature and teenage audiences through its content offerings.

### 5. Genre Analysis

Most Common Genres:

* Dramas, International Movies
* Documentaries
* Stand-Up Comedy
* International Movie Combinations

Insight:

Drama and International content dominate the Netflix catalog, demonstrating Netflix's focus on global entertainment.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

## Visualizations

The following visualizations were created:

* Movies vs TV Shows
* Top 10 Content Producing Countries
* Netflix Release Trend
* Ratings Distribution
* Top Genres Analysis

## Project Structure

Netflix-EDA-Project/

├── netflix_titles.csv

├── Netflix_EDA.ipynb

├── README.md

├── report.pdf

└── images/

```
├── content_type.png

├── top_countries.png

├── release_trend.png

├── ratings_distribution.png

└── top_genres.png
```

## Conclusion

The Netflix dataset was analyzed using Exploratory Data Analysis techniques to uncover meaningful trends and patterns. The findings revealed that Movies dominate the platform, the United States and India are major content contributors, content production peaked in 2018, and mature audience content forms the majority of the catalog. The project demonstrates how EDA can transform raw data into valuable business insights that support data-driven decision-making.

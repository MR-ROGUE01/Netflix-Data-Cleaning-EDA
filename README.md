\# Netflix Data Cleaning and Exploratory Data Analysis (EDA)



\## Project Overview

This project focuses on cleaning and analyzing the Netflix Movies and TV Shows dataset.  

The goal is to prepare messy real-world data for analysis and extract meaningful insights using Exploratory Data Analysis (EDA).



Dataset Source: Kaggle – Netflix Movies and TV Shows



---



\## Objectives

\- Clean missing and inconsistent data

\- Perform feature engineering for time and duration analysis

\- Analyze Netflix content based on country, ratings, and duration

\- Visualize trends and patterns in the dataset



---



\## Data Cleaning Steps and Rationale



\### Handling Missing Values

\- `director`, `cast`, `country`, `rating`:

&nbsp; - Filled with `"unknown"` because these are descriptive fields and missing values do not invalidate records.

\- `date\_added`:

&nbsp; - Converted to datetime format.

&nbsp; - Rows with missing or invalid dates were removed since time-based analysis depends on this field.



\### Datatype Conversion

\- `date\_added` converted to datetime to enable time-series analysis.

\- Extracted `added\_year` from `date\_added` for yearly trend analysis.



\### Duration Processing

\- The `duration` column contained mixed units:

&nbsp; - Minutes for movies

&nbsp; - Seasons for TV shows

\- Extracted numeric values into a new column `duration\_num` while preserving the original column.



---



\## Exploratory Data Analysis (EDA)



\### Country-wise Movie Production

\- Identified top countries producing movies on Netflix.

\- Multi-country entries were split and analyzed correctly.



\### Content Rating Distribution

\- Analyzed the distribution of content ratings across all Netflix titles.

\- Observed dominance of mature and young-adult content ratings.



\### Longest Movie per Year

\- Analyzed the longest movie added to Netflix each year.

\- Used yearly aggregation to observe variation in maximum movie duration.



---



\## Key Insights

\- Netflix’s movie catalog is dominated by content from the United States, followed by India and the United Kingdom.

\- Mature and young-adult content (TV-MA, TV-14) forms a major portion of the catalog.

\- The length of the longest movies varies by year, indicating inclusion of extended-length films.

\- The dataset covers Netflix content added between \*\*2008 and 2020\*\*, spanning \*\*13 years\*\*.



---



\## Tools and Libraries Used

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Jupyter Notebook



---



\## Conclusion

This project demonstrates a complete workflow for real-world data cleaning and exploratory analysis, emphasizing logical decision-making and clear interpretation of results.




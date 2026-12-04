# World University Rankings Analysis

## About the Project

In this project I did exploratory data analysis on world university rankings from Times Higher Education, CWUR and Shanghai. I focused on 2015 because all three rankings have data for that year. I chose this dataset because I wanted to know why the same university can have a different position in different rankings, and I wanted to practice cleaning a real, messy dataset.

Data source: [World University Rankings on Kaggle](https://www.kaggle.com/datasets/mylesoneill/world-university-rankings)

The dataset has 6 CSV files. The main ones are timesData.csv, cwurData.csv and shanghaiData.csv. The other three have university countries, education spending and educational attainment.

## Requirements

Python 3, pandas, NumPy, Matplotlib and Jupyter Notebook (or a Kaggle account).

## Tools and Technologies

I used Python with pandas for cleaning and analysis, NumPy for missing values and Matplotlib for charts. I wrote the code in a Kaggle Notebook and shared the project on GitHub.

## Process

1. Loaded all 6 CSV files and checked their size.
2. Cleaned the data. I checked for duplicates (there were none), fixed country names like "USA" and "Unisted States of America", changed ranks like "=12" and "201 to 225" into numbers, removed "%" and "," from numeric columns and filled a few missing student values with the median. I left the missing total scores empty because they are only given for top universities.
3. Filtered the 2015 data and used groupby, averages and correlation to answer my questions.
4. Made 5 charts with Matplotlib, saved in the screenshots folder.

One mistake I made was that my first code turned the Shanghai rank ranges into missing values, so I lost 400 universities. I noticed it when Shanghai showed only 100 rows instead of 500 and fixed it.

## Insights

1. The USA has the most ranked universities (108), followed by the UK (45) and Germany (28).
2. The USA also leads the top 100 in both Times (45) and CWUR (55), but other countries like the UK and Germany have more top 100 universities in Times than in CWUR.
3. Among countries with at least 3 universities, the USA has the highest average score (62.86), then Switzerland (60.70) and South Korea (60.15).
4. Research (0.93) and teaching (0.91) are most related to the total score. International outlook (0.14) and income (0.18) matter the least.
5. Citations had the highest average score (68.48) and research had the lowest (37.20).
6. Harvard had the highest research score (98.6), followed by Caltech and Oxford.
7. Each ranking has a different number of universities: Times 401, Shanghai 500 and CWUR 1,000.

## Recommendations

1. Universities that want to rank higher should focus on research and teaching. Research has the lowest average score, so there is a lot of room to improve.
2. Getting more citations alone is not enough, because citations are only moderately related to the total score.
3. Students should compare more than one ranking before choosing a university, because the results are different.
4. Students looking outside the USA can consider Switzerland, South Korea and Canada, which have high average scores.
5. Students who want an international environment should check the international score separately, because it hardly affects the overall rank.

## Future Improvements

1. Use all years to see how rankings change over time.
2. Match university names across datasets to compare the same university in all three rankings.
3. Analyse the education spending and attainment data with the rankings.
4. Compare countries by universities per million people to make it fairer.

## What I Learned

I learned that data cleaning takes much more time than making charts, and that I should check the number of rows after every cleaning step. I also learned that averages can be misleading for small groups. Italy was in the top 3 countries with only one university, so I added a minimum of 3 universities.

## Project Folder

screenshots: 5 charts from the notebook

EDA_University Ranking: my analysis notebook from Kaggle

The 6 CSV files are the dataset.

## How to Run

Open the notebook on Kaggle and click Run All. To run it on your own computer, install the libraries with `pip install pandas numpy matplotlib jupyter`, open the notebook in Jupyter, change the path in the first cell to "./" and click Run All.

## Author

**Manisha Balbhim Mali**

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129/)

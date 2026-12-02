# World University Rankings Analysis

## About the Project

In this project I did exploratory data analysis on world university rankings. I used data from three ranking systems: Times Higher Education, CWUR (Center for World University Rankings) and Shanghai (ARWU). The dataset also had some extra data about education spending and educational attainment in different countries. I mainly focused on the year 2015 because all three rankings have data for that year.

I chose this dataset because I was curious about how universities are ranked and why the same university can have a different position in different rankings. I also wanted to practice data cleaning and analysis on a real dataset that was a bit messy.

I got the data from Kaggle: [World University Rankings](https://www.kaggle.com/datasets/mylesoneill/world-university-rankings)

These are the questions I wanted to answer:

1. What are the average scores of the Times ranking factors?
2. How many universities are included in each ranking?
3. Which countries have the most ranked universities?
4. Do Times and CWUR agree on which countries have the most universities in the top 100?
5. Which countries have the highest average university score?
6. Which ranking factors are most related to the total score?
7. Which universities have the highest research scores?

## Dataset

The dataset has 6 CSV files:

| File | What it contains |
|------|------------------|
| timesData.csv | Times Higher Education rankings from 2011 to 2016 |
| cwurData.csv | CWUR rankings from 2012 to 2015 |
| shanghaiData.csv | Shanghai rankings from 2005 to 2015 |
| school_and_country_table.csv | Country of each university |
| education_expenditure_supplementary_data.csv | Education spending by country |
| educational_attainment_supplementary_data.csv | Educational attainment by country |

## Requirements

1. Python 3
2. pandas
3. NumPy
4. Matplotlib
5. Jupyter Notebook or a Kaggle account
6. The World University Rankings dataset from Kaggle

## Tools and Technologies

I used Python for the whole project. I used pandas to load, clean and analyse the data, NumPy to handle missing values and Matplotlib to make the charts. I wrote and ran all the code in a Kaggle Notebook, which works the same way as Jupyter Notebook. I used GitHub to share the project.

## Process

### Step 1: Loading the data

I loaded all 6 CSV files using pandas and checked how many rows and columns each one had.

### Step 2: Data cleaning

This step took the most time. These are the things I did:

1. Checked for duplicate rows. I did not find any duplicates in the data.
2. Removed empty rows and extra spaces in country names.
3. Fixed spelling mistakes in country names. For example "Unisted States of America" and "USA" were changed to "United States of America" and "Unted Kingdom" was changed to "United Kingdom".
4. Fixed the rank columns. Some ranks were written like "=12" or as a range like "201 to 225", so I kept only the first number.
5. Removed symbols like "%" and "," from the Times columns and changed them to numbers.
6. Filled a few missing student values with the median.
7. Removed one Shanghai row that had no university name and removed the extra footer rows from the attainment file.
8. Did not fill the missing total scores because they are only given for the top universities, and filling them would mean making up data.

One problem I faced was with the Shanghai ranks. After rank 100 they are written as ranges, and my first code turned them into missing values. Because of this I lost 400 universities and the Shanghai 2015 data showed only 100 rows. After I fixed the rank cleaning it correctly showed 500 universities.

### Step 3: Analysis

I filtered the data for 2015 and used groupby, value counts, averages and correlation to answer my questions.

### Step 4: Visualisation

I made 5 charts using Matplotlib:

1. Top 10 countries by number of universities
2. Times vs CWUR countries in the top 100
3. Average university score by country
4. Correlation of ranking factors with total score
5. Top 10 universities by research score

All the charts are saved in the screenshots folder.

## Insights

1. Citations had the highest average score (68.48) among the Times ranking factors and research had the lowest (37.20). Teaching was also low at 38.37.
2. Each ranking covers a different number of universities. CWUR has 1,000, Shanghai has 500 and Times has 401.
3. The USA has the most ranked universities with 108 in the Times ranking. The UK has 45 and Germany has 28.
4. The USA has the most top 100 universities in both Times and CWUR, but more in CWUR (55) than in Times (45). The UK, Germany and the Netherlands have more top 100 universities in Times than in CWUR. This shows that the ranking we choose changes how countries compare.
5. The USA has the highest average score (62.86) among countries with at least 3 ranked universities, followed by Switzerland (60.70) and South Korea (60.15). I added this minimum because before that, Italy was in the top 3 with only one university, which was misleading.
6. Research (0.93) and teaching (0.91) have the strongest relationship with the total score. Citations has a moderate relationship (0.49), while income and international outlook have weak relationships.
7. Harvard University had the highest research score (98.6), followed by Caltech (98.1) and the University of Oxford (97.7). All of the top 10 universities scored above 90.

## Recommendations for Improvement

1. I only used 2015. Using all the years would show if countries and universities are moving up or down over time.
2. The same university can be written differently in each dataset. Matching the names would make it possible to compare the same university in all three rankings.
3. The Shanghai data does not have a country column, and the school and country table only matched about 68 of the top 100 universities. Better name matching would let me include Shanghai in the country comparison.
4. I cleaned the education spending and attainment data but did not analyse it. A next step could be checking if countries that spend more on education have more ranked universities.
5. Bigger countries naturally have more universities, so comparing universities per million people would be fairer.
6. Ranks like "201 to 225" are stored as 201, which loses some detail. Using the middle of the range could be better.
7. Using libraries like Seaborn or Plotly would make the charts more attractive and interactive.

## What I Learned

This project helped me understand how much time data cleaning really takes. Before this I thought most of the work would be making charts, but cleaning the data took longer than the analysis. The hardest part for me was the rank columns, because the ranges were turning into missing values and I did not notice it at first. When I saw Shanghai had only 100 universities instead of 500, I went back to the cleaning code and fixed it. This taught me to always check the number of rows after every cleaning step.

I also learned that averages can be misleading when a group is very small. Italy was showing in the top 3 countries only because it had one university with a score, so I added a minimum of 3 universities to make the comparison fair.

Overall, I got more comfortable with pandas, especially groupby, value counts and handling missing values, and with making simple charts in Matplotlib.

## Project Folder

screenshots: 5 charts from the notebook

EDA_University Ranking: my analysis notebook from Kaggle

README.md: project description

The 6 CSV files are the dataset from Kaggle.

## How to Run

The easiest way is to open the notebook on Kaggle and click Run All.

To run it on your own computer, first install the libraries:

```bash
pip install pandas numpy matplotlib jupyter
```

Then open Jupyter Notebook in the project folder:

```bash
jupyter notebook
```

Open the EDA_University Ranking notebook and change the path in the first cell to "./" because the CSV files are in the same folder as the notebook. Then click Run All.

## Author

**Manisha Balbhim Mali**

This project was done as part of my exploratory data analysis practice using Python.

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129/)

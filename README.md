# World University Rankings Analysis

In this project I did exploratory data analysis on world university rankings. I used three ranking systems, Times Higher Education, CWUR and Shanghai (ARWU), and focused on the year 2015 because all three rankings have data for that year.

I got the data from Kaggle: [World University Rankings](https://www.kaggle.com/datasets/mylesoneill/world-university-rankings)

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

## Tools Used

1. Python
2. pandas
3. NumPy
4. Matplotlib
5. Jupyter Notebook (Kaggle)

## Data Cleaning

These are the steps I followed to clean the data:

1. Checked for duplicate rows. I did not find any duplicates.
2. Removed empty rows and extra spaces in country names.
3. Fixed spelling mistakes in country names. For example "Unisted States of America" and "USA" were changed to "United States of America".
4. Fixed the rank columns. Some ranks were written like "=12" or as a range like "201 to 225", so I kept only the first number.
5. Removed symbols like "%" and "," from the Times columns and changed them to numbers.
6. Filled a few missing student values with the median.
7. Did not fill the missing total scores because they are only given for the top universities, and filling them would mean making up data.

## Questions I Answered

1. What are the average scores of the Times ranking factors?
2. How many universities are in each ranking?
3. Which countries have the most ranked universities?
4. Do Times and CWUR agree on which countries have the most top 100 universities?
5. Which countries have the highest average university score?
6. Which ranking factors are most related to the total score?
7. Which universities have the highest research score?

## What I Found

1. The USA has the most ranked universities (108 in Times), then the UK (45) and Germany (28).
2. The USA has the most top 100 universities in both Times (45) and CWUR (55).
3. Research (0.93) and teaching (0.91) have the strongest relationship with the total score.
4. Harvard has the highest research score (98.6), followed by Caltech and Oxford.
5. Each ranking covers a different number of universities: Times has 401, Shanghai has 500 and CWUR has 1,000.

## Project Folder

```
├── screenshots/                                    5 charts from the notebook
├── EDA_University Ranking                          my analysis notebook (from Kaggle)
├── README.md
├── cwurData.csv
├── education_expenditure_supplementary_data.csv
├── educational_attainment_supplementary_data.csv
├── school_and_country_table.csv
├── shanghaiData.csv
└── timesData.csv
```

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

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129/)

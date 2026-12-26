# Nobel Prize winners, 1901-2026

**About:** I am Mehrdad, a computer science student in Łódź. This is part of my data analytics portfolio.

## 1. My question
How have Nobel Prize winners changed by gender, country and age?

- In which prize categories do women win most often?
- Which countries of birth have the biggest share of winners, and has that changed?
- What about winners born in Poland, where I live, and Iran, where I come from?

## 2. Data and source
1,036 awards from 1901 to 2026, one row per award to one winner. Source: Nobel Prize API, Nobel Prize Outreach, nobelprize.org (CC0 licence). I use the CSV version from [datasets/nobel-prizes](https://github.com/datasets/nobel-prizes), downloaded in December 2026. A second table from the same source has the birth city and the old country name. This project is not connected to or endorsed by Nobel Prize Outreach.

## 3. Tools
Python, pandas, Matplotlib, Jupyter Notebook, Tableau ([dashboard](https://public.tableau.com/app/profile/mehrdad.shadan/viz/NobelWinnersSince1901/Dashboard1))

## 4. What I did
- Checked types, missing values and duplicates.
- Removed 31 awards to organisations, because they have no gender or age. 1,005 awards to people are left.
- Grouped the winners by decade and calculated shares, because the number of winners is different in each decade.
- Joined the second table to compare old and new country names.
- Made four charts.

## 5. What I found
**Women:** 70 of 1,005 awards went to women (7.0%). In the 2020s so far it is 19.5%.

![Women by decade](images/women_by_decade.png)

Women win most often in Peace (18.6%) and least often in Physics (2.2%).

**Country:** 30.0% of winners were born in the USA. Its share was 1.8% in the 1900s and 43.7% in the 2000s, the highest decade.

![Countries by decade](images/countries_by_decade.png)

**Age:** the average age went from 51.6 in the 1930s to 69.5 in the 2020s.

![Age by decade](images/age_by_decade.png)

**Poland:** 29 awards went to people born in today's Poland, but only 6 of them have Poland as the country of birth in the data. 15 have Germany or Prussia, because the borders were different.

![Born in Poland](images/born_in_poland.png)

**Iran:** three winners were born in today's Iran (Shirin Ebadi, Doris Lessing and Narges Mohammadi). All three are women.

## 6. What was tricky in this project
- Gender and age are missing in 31 rows. These rows are organisations, for example the Red Cross, so they are not mistakes.
- Decades have different numbers of winners. That is why I compare shares and not counts.
- The country of birth has two names, the old one and today's. They give very different results for Poland.

## 7. Limits
- Early decades have only 38 to 56 winners, so one or two people change the percentages a lot. The 2020s are not finished.
- Country means country of birth in today's borders, not nationality or workplace.
- The old country names are not always consistent in the data.

## 8. How to run it
```
pip install -r requirements.txt
jupyter notebook nobel_prize_analysis.ipynb
```
Then choose Run All. It also works in Google Colab.

Credit: project idea from [DataCamp](https://www.datacamp.com/blog/data-analytics-projects-all-levels).

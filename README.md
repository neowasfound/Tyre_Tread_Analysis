
<div align="center">

# 🛞 Tyre Treatment Analysis

### Does a spray on coating actually reduce tyre wear?

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Design](https://img.shields.io/badge/Design-Randomised%20%26%20Blind-1B4332?style=for-the-badge)
![Result](https://img.shields.io/badge/Wear%20Reduction-~40%25-2D9C4A?style=for-the-badge)
![p-value](https://img.shields.io/badge/p--value-%3C%200.001-C9822B?style=for-the-badge)

**30 cars. 4 tyres each. 5,112 car days of data.**

We wanted to find out whether a spray on tyre coating could actually make a difference. Here's what we found.

</div>

---

## 🎯 The Short Version

**Yes, the treated tyres showed less wear.**

Cars with the coating lost about **40% less tread per kilometre** than cars without it. The average wear rate was 0.061 compared to 0.102 mm per 1,000 km.

| | 🟢 Treated | 🔴 Control |
|---|:---:|:---:|
| **Mean wear (mm per 1,000 km)** | **0.061** | **0.102** |
| Standard deviation | 0.018 | 0.014 |
| Cars | 15 | 15 |

---

## 📖 About the Project

This was one of our first in-depth data analytics projects at university. We were given a dataset from a study that looked at whether a one off spray on coating could reduce tyre wear.

The study involved:

- 🚗 30 identical new cars, each fitted with four new tyres.
- 👥 30 sales representatives from a national supermarket chain who regularly drove long distances.
- 🎲 15 cars were randomly selected to receive the tyre treatment.
- 🙈 The drivers weren't told which cars had been treated.
- 📅 Data was collected from 1 January to 31 July 2024.

Drivers recorded their daily distance, tyre tread measurements and the number of road shocks experienced by each tyre.

Our job was to analyse the data and see whether the treatment made a statistically significant difference.

---

## ❓ Research Question

Does the tyre treatment reduce tread wear per kilometre driven?

We broke this down into three objectives:

| # | Objective | Outcome |
|:-:|---|:-:|
| **O1** | Compare wear rates between treated and untreated cars | ✅ |
| **O2** | Check whether the difference remains after accounting for distance and road shocks | ✅ |
| **O3** | Compare driving habits between the two groups | ✅ |

---

## 🧪 Experimental Design

We worked with a two group comparative experimental design.

- **Study type:** Randomised, blind experiment
- **Experimental unit:** The car and its driver
- **Treatment:** Treated or untreated tyres
- **Response variable:** Tread wear per 1,000 km
- **Covariates:** Total distance driven and total road shocks

Random assignment helped make the two groups comparable, while keeping drivers unaware of their treatment status reduced the chance of behavioural differences influencing the results.

---

## 🗂️ Data Preparation

The original data came in an Excel file. We kept that file unchanged and used Python for loading, cleaning and analysis.

The dataset contained 5,112 daily observations. Missing values were relatively uncommon, with no column having more than 0.33% missing data.

### Cleaning the data

| Variable | Missing | How we handled it |
|---|:---:|---|
| Tread measurements | 12, 12, 12, 7 | Linear interpolation |
| Distance | 8 | Replaced with the car's median daily distance |
| Road shocks | 17, 11, 10, 11 | Replaced with 0 |

We used interpolation for tread measurements because wear generally changes gradually over time. Median distance was used to avoid unusually long trips affecting the replacement value. Missing shock counts were treated as zero.

### Calculating tyre wear

We eventually reduced the daily observations to one row per car.

For each tyre, we calculated the difference between its first and last tread measurements. We then averaged the wear across all four tyres.

The final response variable was calculated as:

```python
Wear per 1000 km = (
    average tread loss in mm / total distance in km
) * 1000
```

---

## 🔬 How We Analysed the Data

We used a combination of exploratory analysis, hypothesis testing and regression.

1. **Exploratory analysis:** Used boxplots, scatter plots and pairwise relationships to understand the data.
2. **Assumption checks:** Tested normality, equal variance and potential outliers.
3. **Objective 1:** Used Welch's t-test to compare the two groups, with Mann-Whitney as an additional check.
4. **Objective 2:** Built a multiple linear regression model to account for treatment, total distance and road shocks.
5. **Objective 3:** Compared driving habits between the treated and control groups.

### Assumption checks

| Check | Result | Verdict |
|---|---|:-:|
| Shapiro Wilk, treated wear | W = 0.913, p = 0.152 | Normal |
| Shapiro Wilk, control wear | W = 0.952, p = 0.553 | Normal |
| Shapiro Wilk, regression residuals | W = 0.990, p = 0.993 | Normal |
| Levene's test | p = 0.488 | Equal variance |
| Studentised residuals | ID28 (2.46), ID6 (-2.26) | No extreme outliers |

Although the assumption checks looked reasonable, we still used Welch's t-test as a precaution. All 30 cars were retained in the analysis.

---

## 📊 Results

### O1: Comparing tyre wear

The treated group had a noticeably lower average wear rate.

| Statistic | Result |
|---|---|
| Welch t-test | t = -6.94, df ≈ 26 |
| p-value | **p < 0.001** |
| Mean difference | -0.041 mm per 1,000 km |
| 95% confidence interval | -0.053 to -0.029 |
| Mann-Whitney test | p < 0.001 |

Both tests pointed in the same direction. The difference between the groups was statistically significant.

### O2: Accounting for distance and road shocks

We then used multiple linear regression to check whether the treatment effect remained after including total distance driven and road shocks.

| Predictor | Estimate | p-value | 95% CI |
|---|:---:|:---:|:---:|
| Intercept | 1.0283 | 0.075 | -0.111 to 2.168 |
| **Treatment (treated)** | **-0.4456** | **< 0.001** | **-0.594 to -0.297** |
| Total distance | 0.00003 | 0.603 | -0.0001 to 0.0001 |
| Total shocks | -0.0062 | 0.263 | -0.017 to 0.005 |

**Model fit:** F = 14.04, p < 0.001, R² = 0.62, adjusted R² = 0.57.

The treatment coefficient was still statistically significant after accounting for distance and road shocks. This suggests that the difference wasn't simply due to one group driving further or experiencing more shocks.

### O3: Comparing driving habits

We also wanted to make sure the two groups weren't driving under noticeably different conditions.

| | All | Treated | Control |
|---|:---:|:---:|:---:|
| Mean daily distance (km) | 64.9 | 66.0 | 63.9 |
| Median daily distance (km) | 47 | 47 | 48 |
| Maximum daily distance (km) | 766 | 506 | 766 |
| Mean total distance per car (km) | 11,066 | 11,274 | 10,859 |
| Mean total shocks per car | 39.6 | 39.0 | 40.3 |

There were no statistically significant differences in total distance (p = 0.110) or total road shocks (p = 0.637).

This gave us more confidence that the groups were reasonably comparable.

---

## 🏁 What We Found

The results were fairly consistent across the different analyses.

- Treated cars lost about **40% less tread per kilometre**.
- The difference was statistically significant (p < 0.001).
- The regression model showed that the treatment effect remained after accounting for distance and road shocks.
- Both groups had similar driving patterns.
- Since the cars were randomly assigned to treatment groups, the results support the conclusion that the coating reduced tyre wear under the conditions of this study.

One thing worth keeping in mind is that the study only involved 30 cars over seven months. The results are promising, but a larger study would help establish how well they hold up across different vehicles, drivers and road conditions.

---

## 🛠️ Tools We Used

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4B6C8B?style=flat-square)
![seaborn](https://img.shields.io/badge/seaborn-4C8CBF?style=flat-square)

---

<div align="center">

A statistics and data science group project completed at **North-West University**.

⭐ If you found this project interesting, feel free to give the repository a star.

</div>

# Association Between Lifestyle Factors and Diabetes Prevalence Across Countries

![R](https://img.shields.io/badge/Language-R-276DC3)
![Research](https://img.shields.io/badge/Field-Public%20Health-2E8B57)
![Methods](https://img.shields.io/badge/Methods-Statistical%20Modeling-orange)
![Dataset](https://img.shields.io/badge/Dataset-100%20Countries-blue)

## Project Overview
Diabetes is one of the fastest-growing chronic diseases worldwide, with lifestyle factors such as physical inactivity and dietary patterns contributing to diabetes risk. This ecological study examines the association between physical inactivity, dietary patterns, and diabetes prevalence using publicly available data collected from 100 randomly selected countries. Missing data were handled using multiple imputation, and multiple linear regression was used to examine these associations while controlling for other country-level factors.

## Research Question

Are physical inactivity and dietary patterns associated with diabetes prevalence across countries after controlling for nominal GDP per capita, healthcare expenditure, and median population age?

## Data and Variables
Data were collected from publicly available sources, with reference years ranging from 2022 to 2024.
| Variable | Description | Role |
|---|---|---|
| Diabetes prevalence | Diabetes prevalence among adults aged 20–79 | Outcome |
| Physical inactivity | Population physical inactivity rate | Predictor |
| Composite Diet Score | Score constructed from four dietary consumption indicators | Predictor |
| GDP per capita | Nominal GDP per capita | Covariate |
| Healthcare expenditure | Healthcare expenditure per capita | Covariate |
| Median age | Median population age | Covariate |

##Data Sources
| Source | Variables |
|---|---|
| World Bank | Diabetes prevalence |
| World Health Organization (WHO) | Physical inactivity |
| World Population Review | Fruit, vegetable, wheat, and sugar consumption |
| National statistics compiled by Wikipedia | GDP per capita, healthcare expenditure, and median age |

Additional information about the dataset is available in the [data directory](data/). 

Full academic references are included in the [extended abstract](research/P_Abstract.pdf).

## Methodology
###1. Data Collection and Preprocessing

I initially randomly selected 100 countries and gathered data from several international sources.

Because the data came from different sources, not every country had observations for all the variables included in the study. Before conducting the analysis, I standardized variable formats and examined the extent and patterns of missing data.

### 2. Composite Diet Score
A composite diet score was constructed using four dietary consumption indicators:

- Fruit consumption per capita
- Vegetable consumption per capita
- Wheat consumption per capita
- Sugar consumption per capita

Each dietary component was standardized using z-scores. Sugar consumption per capita was reverse-coded before averaging the components.
The score was calculated as:

$$
\text{Diet Score} = \frac{z(F)+z(V)+z(W)-z(S)}{4}
$$



where F, V, W, and S represent fruit, vegetable, wheat, and sugar consumption, respectively.

The score was developed based on data availability and represents a simplified measure of dietary patterns. It should not be treated as a validated measure of overall diet quality.

### 3. Missing Data
To address missing data, Multiple Imputation with Chained Equations (MICE) was used with Predictive Mean Matching (PMM):
- Number of imputed datasets: 10
- Random seed: 50
- Missing outcome values were not imputed.

Multiple imputation allowed me to retain more observations while accounting for uncertainty associated with missing data.

### 4. Statistical Analysis
Since diabetes prevalence is a proportion bounded between zero and one, the outcome variable was converted to a proportion and logit-transformed before fitting the regression models.

$$
\operatorname{logit}(p)=\ln\left(\frac{p}{1-p}\right)
$$


The multiple linear regression model was specified as:

$$
\begin{aligned}
\operatorname{logit}(p_i) &= \beta_0+\beta_1 PI_i+\beta_2 DS_i \\
&+\beta_3 GDP_i+\beta_4 HE_i \\
&+\beta_5 MA_i+\epsilon_i
\end{aligned}
$$


where:

| Notation | Variable |
|---|---|
| p | Diabetes prevalence |
| PI | Physical inactivity rate |
| DS | Composite Diet Score |
| GDP | Nominal GDP per capita |
| HE | Healthcare expenditure |
| MA | Median population age |

A multiple linear regression model was fitted to each of the 10 imputed datasets. The coefficient estimates and their associated uncertainty were then pooled using Rubin's rules.

### 5. Model Diagnostics

The following diagnostic procedures were used to examine model assumptions and the imputation process:

- Residual distribution and Q-Q plots
- Shapiro-Wilk test for normality
- Breusch-Pagan test for heteroscedasticity
- Variance Inflation Factor (VIF) for multicollinearity
- Imputation trace plots

## Results
### Pooled Multiple Linear Regression Results
| Predictor | Coefficient | 95% CI | p-value |
|---|---:|---:|---:|
| Intercept | -2.949 | [-3.467, -2.431] | <0.001 |
| GDP per capita | -0.021 | [-0.062, 0.021] | 0.326 |
| Healthcare expenditure | 0.011 | [-0.028, 0.050] | 0.575 |
| Physical inactivity | 1.332 | [0.422, 2.242] | **0.005** |
| Median age | 0.006 | [-0.011, 0.023] | 0.458 |
| Composite Diet Score | 0.283 | [0.054, 0.512] | **0.016** |

Physical inactivity and composite diet score were positively associated with diabetes prevalence after adjusting for other covariates (𝑝 = 0.005 and 𝑝 = 0.016, respectively). Other covariates were not statistically significant.
Interpret the positive association cautiously. It does not imply that healthier diets increase diabetes risk.

[View full regression results](results/regression_results.csv)

## Data Visualizations

### Lifestyle Factors and Diabetes Prevalence

![Lifestyle associations](figures/lifestyle_associations.png)

*Figure 1. Unadjusted associations between physical inactivity, composite diet score, and diabetes prevalence across countries.*

Individual plots:

- [Physical inactivity and diabetes prevalence](figures/physical_inactivity.png)
- [Composite Diet Score and diabetes prevalence](figures/diet_score.png)

These plots show the unadjusted relationships between the two primary predictors and diabetes prevalence. The pooled regression results account for the additional covariates.

## Limitations
- Some independent variables were collected from different reference years (2022 - 2024) due to data availability
- Some missing value required multiple imputation.
- The Diet Score was based on only available dietary variables and did not include several unhealthy dietary components due to data unavailability.

## Tools and R Packages
| Package | Purpose |
|---|---|
| tidyverse | Data cleaning and manipulation |
| mice | Multiple imputation and pooled regression estimates |
| naniar | Missing data exploration |
| ggplot2 | Data visualization |
| patchwork | Combining plots |
| car | Multicollinearity diagnostics |
| lmtest | Regression diagnostics |
| gt | Regression results tables |
| KnoxStats | Statistical functions |

# Repository Structure

```text
diabetes-prevalence-analysis/
├── data/       # Dataset and documentation
├── figures/    # Statistical visualizations
├── research/   # Academic research materials
├── results/    # Pooled regression estimates
├── script/     # R analysis scripts
├── .gitignore
└── README.md
```

## Reproducing the Analysis

### Requirements

- R
- RStudio (recommended)
- Required R packages

Install the publicly available packages:

```r
install.packages(c(
  "tidyverse",
  "mice",
  "naniar",
  "patchwork",
  "car",
  "lmtest",
  "gt",
  "testthat"
))
```

The analysis also requires the `KnoxStats` package, which must be installed separately.

### Running the Analysis

Download or clone this repository and set the working directory to the repository root.

To reproduce the regression analysis, run:

```r
source("script/regression.R")
```
The regression script uses the prepared dataset available in the `data/` directory.

The original country sampling, data preparation, and composite diet score construction are documented in `script/data.R`.
## Research Materials

- [Research Poster](research/poster.pdf)
- [Extended Abstract](research/P_Abstract.pdf)
- [Thesis Statement](research/Thesis%20Statement.pdf)

The extended abstract includes further details about the methodology, statistical findings, limitations, and academic references.

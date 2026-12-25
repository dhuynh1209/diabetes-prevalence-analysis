# Data Sources and Documentation

## Dataset Overview

The dataset includes 100 randomly selected countries,
with variables collected from reference years between
2022 and 2024.

## Original Data Sources

| Variable | Source |
|---|---|
| Diabetes prevalence | World Bank / International Diabetes Federation |
| Physical inactivity | World Health Organization |
| Fruit consumption per capita | World Population Review |
| Vegetable consumption per capita | World Population Review |
| Wheat consumption per capita | World Population Review |
| Sugar consumption per capita | World Population Review |
| Nominal GDP per capita | Wikipedia |
| Healthcare expenditure per capita | Wikipedia |
| Median age | Wikipedia |

## Data Preprocessing

- Diabetes prevalence was converted from percentages
  to proportions and logit-transformed.
- Physical inactivity rates were converted from
  percentages to proportions.
- GDP per capita was rescaled by dividing by 10,000.
- Dietary consumption variables were standardized
  using z-scores.
- Sugar consumption was reverse-coded.
- The composite Diet Score was calculated by averaging
  available standardized dietary components.

## Missing Data

Missing predictor values were handled using multiple
imputation by chained equations (MICE) with predictive
mean matching (PMM).

Ten imputed datasets were generated using a random
seed of 50.

Missing outcome values were not imputed.

## Data Limitations

- Differences in reference years across variables.
- Missing observations across countries.
- Limited availability of dietary consumption indicators.
- Potential differences in measurement methods across
  international data sources.
- The composite Diet Score is not a validated measure
  of overall diet quality.

## References

Detailed references are provided in the
[extended abstract](../research/P_Abstract.pdf).

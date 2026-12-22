# Life Insurance & Pension Pricing with German Mortality Data

Pricing German life insurance and pension products from real mortality data, computing the reserves (Deckungsrückstellung) an insurer must hold, and measuring how sensitive long-term guarantees are to the interest rate.

## Question

What does a German life insurance or pension product cost, how much must the insurer hold in reserve over the contract term, and what happens to these values when interest rates fall?

## Data

- **Source:** Human Mortality Database (HMD), Germany, total population (`DEUTNP`), period life tables 1x1, males and females
- **Year used:** 2019, the last year before COVID-19 temporarily raised mortality in 2020–2022
- The data files are **not included** in this repository because HMD's terms of use do not allow redistribution. To run the notebook:
  1. Register for free at [mortality.org](https://www.mortality.org)
  2. Download `mltper_1x1.txt` and `fltper_1x1.txt` for Germany
  3. Place them in a folder called `data/` next to the notebook

## Method

All values are computed from one-year death probabilities $q_x$ with a technical interest rate $i$ (base case 1%).

| Step | What is computed |
|---|---|
| Survival probabilities | Probability of surviving $t$ years = product of the one-year survival probabilities $(1 - q)$ |
| Products | Lifelong annuity $\ddot a_x$, term life insurance, pure endowment, endowment insurance, deferred pension |
| Net premiums | Equivalence principle: present value of premiums = present value of benefits |
| Reserves | Prospective reserve: PV(future benefits) − PV(future premiums), for every policy year |
| Sensitivity | All values recomputed for interest rates from 0.25% to 4% |

**Checks built into the notebook**
- At 0% interest, $\ddot a_{65}$ equals the life expectancy $e_{65}$ + 0.5 (18.49 = 18.49 for men)
- The identity $A_{x:\overline{n}|} = 1 - d\,\ddot a_{x:\overline{n}|}$ holds to machine precision
- Reserves start at 0 (equivalence principle) and end at the sum insured (endowment) or 0 (term life)

## Results

**Annual net premiums** (age 35, interest rate 1%)

| Product | Men | Women |
|---|---:|---:|
| Term life, 20 years, 100,000 € | 208.84 € | 118.45 € |
| Endowment, 30 years, 100,000 € | 2,971.52 € | 2,916.13 € |
| Deferred pension, 12,000 €/year from age 67 | 4,303.27 € | 5,323.19 € |

**Reserves:** the endowment reserve grows almost linearly from 0 to 100,000 €. The term life reserve rises to a peak of about 1,016 € in year 12 and falls back to 0, because the level premium is higher than the annual risk early in the contract and lower later.

![Reserves](reserves.png)

**Interest-rate sensitivity**

![Interest-rate sensitivity](interest_sensitivity.png)

## Key findings

- When the technical interest rate falls from 3% to 0.5%, the annual premium for a 12,000 € lifelong pension from age 67, bought at age 35, rises by **96% for men** (2,513 € → 4,920 €) and **100% for women** (3,055 € → 6,116 €).
- For a pension starting immediately at 65, the same move in rates raises the annuity value by only about 27%. Payments further in the future are much more sensitive to interest rates (higher duration), which explains why long-term guarantees became so costly for German life insurers during the low-interest era.
- Women's pensions cost more at every interest rate because women live longer, while their term life premiums are lower. Since 2012, EU unisex rules require insurers to charge both sexes the same price, so these figures show the underlying risk, not market prices.

## Repository structure

```
├── life_insurance_pricing.ipynb   # full analysis with explanations
├── *.png                          # charts used in this README
├── requirements.txt
└── data/                          # not included, see "Data"
```

## How to run

```
pip install -r requirements.txt
jupyter notebook life_insurance_pricing.ipynb
```

## Possible extensions

- Gross premiums including costs (α-, β-, γ-costs) and Zillmerisation
- Checking the reserves with Thiele's recursion
- Comparing 2019 with 2021 mortality to measure the COVID-19 effect on annuity values
- Stochastic mortality projection with the Lee-Carter model (follow-up project)

## Data citation

Human Mortality Database. Max Planck Institute for Demographic Research (Germany), University of California, Berkeley (USA), and French Institute for Demographic Studies (France). Available at www.mortality.org.

## Author

Mohamed Omar · M.Sc. Financial and Insurance Mathematics, LMU Munich · [LinkedIn](https://www.linkedin.com/in/mohamed-omar-lmu)

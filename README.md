# Ecommerce A/B Testing Analysis

## Project Overview

This project analyzes an A/B testing experiment conducted on an ecommerce landing page. The objective is to determine whether a new landing page version improves conversion performance and customer spending compared with the current version.

The analysis is framed as a business decision-making problem: should the company implement landing page **B** instead of landing page **A**?

## Business Problem

An ecommerce company tested two landing page versions:

- **A:** Control version
- **B:** Test version

The company needs to decide which version should be implemented based on statistical evidence and business impact.

## Key Questions

1. Which landing page generates a higher conversion rate?
2. Which landing page generates higher average spending among converted users?
3. Are conversion rates associated with traffic source?
4. Does user type influence conversion?
5. What business recommendations can be derived from the experiment?

## Dataset

The dataset contains user-level records from the A/B test.

| Column | Description |
|---|---|
| `user_id` | Unique user identifier |
| `date` | Date when the user was exposed to the landing page |
| `landing` | Landing page version shown to the user: A or B |
| `region` | User geographic region |
| `dispositivo` | Device type used by the user |
| `traffic_source` | Acquisition channel |
| `user_type` | New or returning user |
| `converted` | Conversion flag: 1 if the user converted, 0 otherwise |
| `gasto` | Amount spent by the user; zero for users who did not convert |

## Methodology

The analysis followed a structured data analytics workflow:

1. Data loading and validation
2. Exploratory data analysis
3. Categorical variable validation
4. Average spending comparison
5. Conversion rate comparison
6. Traffic source analysis
7. User type analysis
8. Executive insight and business recommendations

## Statistical Tests Used

| Business Question | Method |
|---|---|
| Does average spending differ between landing pages? | Levene test + independent samples t-test |
| Does conversion rate differ between landing pages? | Two-proportion z-test |
| Is conversion associated with traffic source? | Chi-square test of independence |
| Is conversion associated with user type? | Chi-square test of independence |

## Main Findings

### Landing Page Performance

Landing page **B** outperformed landing page **A** in both core metrics:

- Higher conversion rate
- Higher average spending among converted users

The conversion rate lift from A to B was approximately **26.92%**, with an absolute increase of **3.38 percentage points**.

### Average Spending

Among users who converted:

- Landing A average spending: **$61.09**
- Landing B average spending: **$68.75**

The statistical test indicated that the difference in average spending was statistically significant.

### Traffic Source

Traffic source showed a statistically significant association with conversion behavior. This means that conversion performance differs by acquisition channel.

The highest conversion rate was observed in:

- **Email: 14.99%**

### User Type

User type did not show a statistically significant association with conversion. New and returning users had similar conversion behavior in this experiment.

## Business Recommendations

1. **Implement landing page B** as the main version, since it improves both conversion rate and average spending among converted users.
2. **Prioritize high-performing traffic sources** and evaluate budget allocation based on conversion efficiency.
3. **Avoid relying only on user type segmentation**, since the experiment does not provide enough evidence that new and returning users convert differently.
4. Continue post-launch monitoring to validate that the observed uplift remains stable in production.

## Repository Structure

```text
ecommerce-ab-testing-analysis/
│
├── data/
│   └── landing_experiment.csv
│
├── notebooks/
│   └── ecommerce_ab_testing_analysis.ipynb
│
├── images/
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/ecommerce-ab-testing-analysis.git
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook notebooks/ecommerce_ab_testing_analysis.ipynb
```

## Future Improvements

Potential next steps include:

- Adding acquisition cost by traffic source
- Estimating revenue lift and profit impact
- Adding confidence intervals for conversion lift
- Evaluating channel-level ROI
- Monitoring post-launch performance after implementing landing page B

## Project Status

Completed as a portfolio-ready data analytics project focused on A/B testing, statistical analysis, and business decision-making.

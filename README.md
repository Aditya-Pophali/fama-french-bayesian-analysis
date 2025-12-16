# Bayesian Hierarchical Fama-French Factor Model

A Bayesian hierarchical regression model for estimating stock-level factor exposures using the Fama-French Three-Factor framework. This project demonstrates advanced probabilistic programming techniques applied to quantitative finance, enabling robust estimation of market, size, and value factor betas with sector-level information pooling.

## Overview

Traditional factor model estimation using Ordinary Least Squares (OLS) treats each stock independently, often resulting in noisy and unstable beta estimates. This project implements a **Bayesian hierarchical model** that:

- **Pools information** across stocks within the same industry sector
- **Regularizes extreme estimates** through shrinkage toward sector means
- **Quantifies uncertainty** via full posterior distributions rather than point estimates
- **Compares results** against traditional OLS for validation

## Key Features

- **Hierarchical Prior Structure**: Sector-level hyperpriors govern stock-level beta distributions
- **Non-Centered Parameterization**: Improves MCMC sampling efficiency and reduces divergences
- **Multi-Sector Analysis**: Covers Technology, Healthcare, Financials, Energy, and Industrials
- **Comprehensive Comparison**: Side-by-side Bayesian vs. OLS beta estimates
- **Publication-Quality Visualizations**: Forest plots with 95% HDI and sector summary tables

## The Fama-French Three-Factor Model

The model estimates exposures to three systematic risk factors:

| Factor | Description |
|--------|-------------|
| **Mkt-RF** | Market excess return (market return minus risk-free rate) |
| **SMB** | Size factor (Small Minus Big: small-cap minus large-cap returns) |
| **HML** | Value factor (High Minus Low: value minus growth stock returns) |

**Model Equation:**
```
R_i - R_f = α_i + β_MKT × (R_M - R_f) + β_SMB × SMB + β_HML × HML + ε_i
```

## Project Structure

```
Fama-French-Bayesian-Hierarchical-Model/
├── fama-french-bayesian-analysis.ipynb    # Main analysis notebook
├── README.md                               # This file
├── trace_summary_nc_99.csv                 # MCMC trace summary statistics
├── sector_beta_summary.csv                 # Sector-level beta comparison
├── beta_coefficients_original_scale.csv   # Original-scale beta coefficients
├── fig_beta_mkt_forest_by_sector.png      # Market beta forest plot
├── fig_beta_smb_forest_by_sector.png      # SMB beta forest plot
├── fig_beta_hml_forest_by_sector.png      # HML beta forest plot
├── table_market_beta_summary.png          # Market beta summary table
├── table_smb_beta_summary.png             # SMB beta summary table
└── table_hml_beta_summary.png             # HML beta summary table
```

## Stock Universe

| Sector | Stocks |
|--------|--------|
| Technology | MSFT, AAPL, GOOGL, META, NVDA |
| Healthcare | JNJ, UNH, LLY, ABBV, PFE |
| Financials | JPM, BAC, WFC, GS, BLK |
| Energy | XOM, CVX, COP, SHEL, TTE |
| Industrials | BA, GE, CAT, RTX, LMT |

## Methodology

### Hierarchical Model Structure

**Sector-Level Hyperpriors:**
```
μ_factor ~ Normal(0, 2)      # Sector mean for each factor
τ_factor ~ HalfNormal(1)     # Sector standard deviation
```

**Stock-Level Priors (Non-Centered):**
```
z_i ~ Normal(0, 1)                    # Standard normal offset
β_i = μ_sector[i] + τ_sector[i] × z_i  # Reparameterized beta
α_i ~ Normal(0, 0.05)                 # Stock alpha (intercept)
ε_i ~ HalfNormal(0.5)                 # Residual volatility
```

**Likelihood:**
```
y_i ~ Normal(α_i + X × β_i, ε_i)
```

### Sampling Configuration

| Parameter | Value |
|-----------|-------|
| Draws | 5,000 |
| Tune (warmup) | 2,000 |
| Chains | 4 |
| Target Accept | 0.99 |
| Sampler | NUTS |

## Installation

### Requirements

Create a virtual environment and install dependencies:

```bash
# Create and activate virtual environment
python -m venv pymc_env
source pymc_env/bin/activate  # On Windows: pymc_env\Scripts\activate

# Install required packages
pip install pymc arviz numpy pandas matplotlib seaborn yfinance pandas-datareader scikit-learn
```

### Package Versions (Tested)

- Python 3.10+
- PyMC 5.x
- ArviZ 0.15+
- NumPy 1.24+
- Pandas 2.0+
- yfinance 0.2+

## Usage

1. **Open the notebook:**
   ```bash
   jupyter notebook fama-french-bayesian-analysis.ipynb
   ```

2. **Run all cells sequentially:**
   - Cells 1-22: Data loading and preprocessing
   - Cells 23-24: Bayesian model fitting (takes ~10-20 minutes)
   - Cells 25-40: Results analysis, comparison, and visualization

3. **Review outputs:**
   - Check `trace_summary_nc_99.csv` for convergence diagnostics (R-hat, ESS)
   - View forest plots comparing Bayesian vs. OLS estimates
   - Examine sector-level summary tables

## Results Interpretation

### Beta Interpretation

| Beta Value | Interpretation |
|------------|----------------|
| β_MKT > 1 | More volatile than market (aggressive) |
| β_MKT < 1 | Less volatile than market (defensive) |
| β_SMB > 0 | Small-cap characteristics |
| β_SMB < 0 | Large-cap characteristics |
| β_HML > 0 | Value stock characteristics |
| β_HML < 0 | Growth stock characteristics |

### Bayesian Advantages

1. **Shrinkage**: Extreme OLS estimates are pulled toward sector means
2. **Uncertainty Quantification**: 95% HDI provides credible intervals
3. **Robustness**: Less sensitive to outliers and noise
4. **Interpretability**: Sector-level patterns emerge clearly

## Visualizations

### Forest Plots
Compare Bayesian posterior means (with 95% HDI error bars) against OLS point estimates for each stock, grouped by sector.

### Summary Tables
Tabular comparison of mean betas and within-sector standard deviations for Bayesian vs. OLS approaches.

## Data Sources

| Data | Source | Access Method |
|------|--------|---------------|
| Stock Prices | Yahoo Finance | `yfinance` package |
| Fama-French Factors | Kenneth French Data Library | `pandas_datareader` |

## Limitations

- **Fixed Betas**: Assumes constant factor exposures over time
- **Three Factors**: Does not include momentum, profitability, or investment factors
- **Sample Period**: Results specific to 2020-2025 (includes COVID-19 period)
- **Sector Classification**: Based on simple industry grouping

## Future Extensions

- [ ] Time-varying betas using dynamic linear models
- [ ] Fama-French 5-Factor Model (add RMW and CMA)
- [ ] Momentum factor integration
- [ ] Portfolio optimization with estimated betas
- [ ] Cross-sectional return prediction

## References

1. Fama, E. F., & French, K. R. (1993). "Common Risk Factors in the Returns on Stocks and Bonds." *Journal of Financial Economics*, 33(1), 3-56.
2. Fama, E. F., & French, K. R. (2015). "A Five-Factor Asset Pricing Model." *Journal of Financial Economics*, 116(1), 1-22.
3. Gelman, A., et al. (2013). *Bayesian Data Analysis* (3rd ed.). CRC Press.
4. Salvatier, J., Wiecki, T. V., & Fonnesbeck, C. (2016). "Probabilistic programming in Python using PyMC3." *PeerJ Computer Science*, 2, e55.

## License

This project is for educational and research purposes.

## Author

**Aditya Pophali**  
December 2025

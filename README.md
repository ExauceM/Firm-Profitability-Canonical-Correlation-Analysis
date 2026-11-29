# Accounting Profitability and Market Value: A Canonical Correlation Analysis

Do firms that look profitable on paper also look valuable to the market? This project uses
canonical correlation analysis (CCA) to measure how strongly a firm's accounting measures of
profitability move together with its market measures of value, using data on 1,000 firms
in 1977.

## Data

A correlation matrix for 1,000 US firms, covering two groups of variables:

- **Accounting measures (6):** historical and replacement returns on assets, equity and sales
- **Market measures (2):** Tobin's q and a market-value ratio

The data are loaded from the `DataTidy23RodoHonsMult` R package, installed from GitHub.

## Method

CCA is implemented from first principles in base R, without `cancor()`:

1. Partition the correlation matrix into within-group blocks (ρ₁₁, ρ₂₂) and the
   between-group block (ρ₁₂).
2. Compute ρ₁₁^(-1/2) by eigen-decomposition, and form ρ₁₁^(-1/2) ρ₁₂ ρ₂₂⁻¹ ρ₂₁ ρ₁₁^(-1/2).
3. Its leading eigenvalue gives the first canonical correlation; its eigenvector gives the
   loadings for the accounting variate U₁, from which the market loadings for V₁ follow.
4. Interpret the variates through their correlations with the original variables.

## Results

- The first canonical correlation is **0.75**: a strong relationship between accounting
  profitability and market value.
- All six accounting measures correlate positively with U₁ (0.42 to 0.86), so U₁ represents
  a firm's **overall accounting profitability**.
- Both market measures correlate strongly with V₁ (0.99 and 0.88), so V₁ represents its
  **overall market value**.
- Firms that are more profitable across accounting measures tend to be valued more highly by
  the market.

## Repository contents

- `firm_profitability_cca.Rmd`: the analysis in R Markdown
- `firm_profitability_cca.pdf`: the knitted report

## Running it

Open the `.Rmd` in RStudio and knit. The first chunk installs the data package if needed.

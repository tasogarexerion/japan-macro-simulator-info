# Japan Macro Simulator

This repository is a public information page for a local research application that uses
official Japanese macroeconomic statistics, including CPI data from e-Stat, for
scenario-conditioned forecasting and probability simulation.

Purpose:

- retrieve official macroeconomic data
- build reproducible local research workflows
- support CPI, FX, and regime probability analysis for Japan

This repository exists as a public landing page for API registration and documentation.
The main application may be developed and operated in a separate private repository.

## Data Sources

- e-Stat CPI
- Bank of Japan market and policy-rate series
- Ministry of Finance JGB reference rates
- Cabinet Office CI coincident index
- U.S. EIA WTI crude oil benchmark

## Notes

- This project is research-oriented and auditability-focused.
- Probability outputs are treated as model-based approximations, not structural truth.
- Stagflation probability is defined as a model-internal regime probability.

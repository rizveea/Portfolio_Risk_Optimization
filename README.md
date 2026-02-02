# Portfolio Risk Optimization

## Business Context
Risk management is critical in both financial portfolios and supply chain operations. This project applies **Conditional Value-at-Risk (CVaR)** optimization the same mathematical frameworks used in supply chain risk management to construct portfolios that minimize downside risk while meeting return targets.

## Project Highlights

### Problem Addressed
Constructed an **optimized equity portfolio** that minimizes tail risk (worst-case losses) using mathematical programming techniques applicable to:
- Supplier risk diversification
- Inventory investment allocation
- Capital budgeting under uncertainty

### Key Outcomes
- **Risk Minimization**: Reduced portfolio CVaR by optimizing asset weights across 100 stocks
- **Efficient Frontier Analysis**: Mapped the risk-return tradeoff to identify optimal allocations
- **Out-of-Sample Validation**: Tested 2019-trained model on 2020 data, demonstrating real-world applicability
- **Benchmark Comparison**: Outperformed NASDAQ-100 index on risk-adjusted basis

## Methodology
1. **Data Processing**: Calculated daily returns for NASDAQ-100 constituents
2. **Optimization Model**: Linear Programming formulation to minimize CVaR at 95% confidence
3. **Constraint Handling**: Long-only positions, budget constraints, diversification limits
4. **Validation**: Rolling window backtesting and stress testing

## Technologies
| Category | Tools |
|----------|-------|
| Optimization | Gurobi, SciPy |
| Analytics | Python, Pandas, NumPy |
| Visualization | Matplotlib |

## How to Run
```bash
pip install pandas numpy matplotlib scipy gurobipy
jupyter notebook combined_submission.ipynb
```

## Skills Demonstrated
- **Mathematical Optimization** - Linear Programming, CVaR formulation, constraint modeling
- **Risk Analysis** - Value-at-Risk, tail risk metrics, portfolio theory
- **Quantitative Analysis** - Statistical analysis, return calculations, covariance estimation
- **Python Programming** - Optimization libraries, financial data processing
- **Decision Making Under Uncertainty** - Stochastic optimization, scenario analysis


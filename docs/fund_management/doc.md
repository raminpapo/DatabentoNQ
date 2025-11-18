# Fund Management Module - Documentation

## Purpose & Philosophy

The fund_management module implements sophisticated quantitative methods for position sizing, risk management, and trading performance optimization. The module is designed around modern portfolio theory and evidence-based trading principles.

## Core Concepts

### 1. Optimal f Position Sizing

**Mathematical Foundation:**
Optimal f is the fixed fractional betting strategy that maximizes geometric mean growth rate. For a series of trades with returns R₁, R₂, ..., Rₙ:

```
G(f) = Σ log(1 + f * Rᵢ) / n
```

Where:
- f = fraction of capital risked per trade
- Rᵢ = return of trade i (normalized to 1 lot)
- G(f) = geometric mean growth rate

**Implementation Details:**
The `fund_management.py` module extends basic Optimal f with:
- Statistical significance testing (t-tests, p-values)
- Confidence interval adjustments
- Sample size corrections
- Conservative safety factors

### 2. Monte Carlo Risk Simulation

**Methodology:**
The `monte_carlo.py` module simulates thousands of potential equity curves by randomly sampling from historical trade performance. This provides:

- Distribution of outcomes (not just point estimates)
- Probability of hitting targets vs hitting stops
- Stress testing under various scenarios

**Key Parameters:**
```python
initial_capital = 50_000  # Starting equity
profit_target = 3_000     # Success threshold
max_drawdown = 2_000      # Failure threshold
num_days = 20             # Trading period
num_simulations = 10_000  # Monte Carlo trials
```

### 3. Options Greeks Analysis

**Gamma Calculation:**
Both `gamma_T.py` and `ganma.py` implement Black-Scholes gamma:

```
Γ = N'(d₁) / (S * σ * √T)
```

Where:
- N'(d₁) = normal probability density function
- S = underlying price
- σ = volatility
- T = time to expiration

**Applications:**
- Understanding delta hedging frequency requirements
- Analyzing portfolio convexity
- Optimizing option strategies by expiration/volatility

## Module Architecture

```
fund_management/
│
├── Data Layer
│   ├── create_db.ipynb       # ETL: CSV → SQLite
│   ├── insert_db.py          # Production data insertion
│   └── check.py              # Schema validation
│
├── Analytics Layer
│   ├── fund_management.py    # Position sizing engine
│   ├── monte_carlo.py        # Risk simulation
│   ├── gamma_T.py            # Put option analysis
│   └── ganma.py              # Gamma scenarios
│
└── Trading Support
    ├── position_timemanegment.py  # Timer notifications
    ├── 4minutes.wav               # Alert audio
    └── 5minutes.wav               # Alert audio
```

## Data Flow

### Trade Analysis Pipeline

1. **Data Import:**
   ```
   CSV Trade Data → create_db.ipynb → trades.db
   ```

2. **Validation:**
   ```
   trades.db → check.py → Schema Verification
   ```

3. **Position Sizing:**
   ```
   trades.db → fund_management.py → Optimal Lots
   ```

4. **Risk Assessment:**
   ```
   trades.db → monte_carlo.py → Success Probability
   ```

### Database Schema

```sql
CREATE TABLE trades (
    id TEXT PRIMARY KEY,
    symbol TEXT NOT NULL,
    size INTEGER NOT NULL,
    entry_time TIMESTAMP NOT NULL,
    exit_time TIMESTAMP NOT NULL,
    entry_price REAL NOT NULL,
    exit_price REAL NOT NULL,
    pnl REAL NOT NULL,
    commission REAL NOT NULL,
    fees REAL NOT NULL,
    direction TEXT CHECK(direction IN ('Long', 'Short'))
);
```

## Key Algorithms

### Statistical Validation (fund_management.py)

```python
# Step 1: Calculate per-lot returns
returns = df['pnl'] / df['size']

# Step 2: Statistical significance test
t_stat, p_value = stats.ttest_1samp(returns, 0)

# Step 3: Confidence interval
confidence_interval = t.interval(0.95, df, loc=mean, scale=std/sqrt(n))

# Step 4: Conservative optimal f
conservative_f = optimal_f * (confidence_lower / mean) * p_value_factor
```

### Monte Carlo Simulation (monte_carlo.py)

```python
for simulation in range(num_simulations):
    capital = initial_capital
    peak_capital = capital

    for day in range(num_days):
        # Random sample from historical performance
        daily_pnl = np.random.choice(pnl_array)
        capital += daily_pnl

        # Update peak and check drawdown
        peak_capital = max(peak_capital, capital)
        dd_limit = peak_capital - max_drawdown

        # Check exit conditions
        if capital < dd_limit:
            break  # Failed
        if (capital - initial_capital) >= profit_target:
            success_count += 1
            break  # Success
```

## Best Practices

### 1. Position Sizing Workflow

1. Collect minimum 30 trades for statistical validity
2. Run `fund_management.py` to get recommendations
3. Cross-validate with `monte_carlo.py` simulations
4. Start with conservative lot size (conservative_lots)
5. Scale up gradually as performance proves consistent

### 2. Risk Management Guidelines

**Hard Rules:**
- Never exceed `pure_optimal_lots` recommendation
- Respect p-value warnings (p > 0.05 = insufficient evidence)
- Review position size after every 20 trades
- Reduce size immediately if drawdown exceeds 15%

**Soft Guidelines:**
- Use `conservative_lots` for new strategies
- Use `recommended_lots` for proven strategies (100+ trades)
- Consider Monte Carlo probability when choosing lot size
- Account for correlated positions across symbols

### 3. Database Maintenance

```bash
# Regular backup
cp trades.db trades.db.backup_$(date +%Y%m%d)

# Verify integrity
python check.py

# Validate new insertions
python insert_db.py  # Includes automatic validation
```

## Performance Considerations

### Computational Complexity

| Module | Time Complexity | Typical Runtime |
|--------|----------------|-----------------|
| fund_management.py | O(n log n) | < 1 second for 1000 trades |
| monte_carlo.py | O(simulations × days) | ~10 seconds for 10K sims |
| gamma_T.py | O(days × prices) | < 1 second |
| ganma.py | O(scenarios × prices) | ~2 seconds |

### Optimization Tips

1. **Monte Carlo:**
   - Cache historical data in memory
   - Use NumPy vectorization
   - Parallelize simulations across cores

2. **Database:**
   - Index on `entry_time` for chronological queries
   - Use prepared statements for inserts
   - Batch inserts in transactions

## Common Workflows

### Initial Capital Calculation

```python
from fund_management import calculate_initial_capital
from monte_carlo import MonteCarloProFirm

# Step 1: Find optimal lot via Monte Carlo
simulator = MonteCarloProFirm(initial_capital=50_000)
best_lot, best_prob = simulator.find_best_lot_in_range(5, 10)

# Step 2: Calculate required capital
initial_capital = calculate_initial_capital((best_lot, best_prob))

# Step 3: Position sizing with actual capital
optimizer = PositionSizeOptimizer(initial_capital=initial_capital)
metrics = optimizer.generate_report()

print(f"Recommended lots: {metrics.recommended_lots}")
```

### New Strategy Evaluation

```bash
# 1. Import trades
python insert_db.py

# 2. Verify data
python check.py

# 3. Position sizing analysis
python fund_management.py

# 4. Risk simulation
python monte_carlo.py

# Review all outputs before going live
```

## Related Resources

- [Module Index](index.md) - File listings
- [Global Keywords](../keywords.md) - Term definitions
- [Comprehensive Book](../comprehensive_book.md) - Full system documentation

---

**Last Updated:** 2025-11-18
**Module Version:** 1.0.0

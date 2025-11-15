# Fund Management - Technical Deep Dive

## Module Architecture

The fund_management module implements a sophisticated quantitative finance framework for trading risk management.

## Mathematical Foundations

### 1. Kelly Criterion

**Formula:**
```
f* = (p × b - q) / b
```

**For Trading (continuous returns):**
```
f* = μ / σ²
```
where:
- μ = expected return
- σ² = variance of returns

### 2. Optimal F (Ralph Vince)

Maximizes geometric growth:
```
max ∏(1 + f × Rᵢ)^(1/N)
```

Equivalent to:
```
max (1/N) Σ ln(1 + f × Rᵢ)
```

### 3. Growth Rate Optimization

The optimizer solves:
```
minimize -E[ln(1 + f × R)]
subject to: 0 < f < 1/(max_loss)
```

### 4. Statistical Confidence

**95% Confidence Interval:**
```
CI = μ ± t₉₅ × (σ / √n)
```

**T-Statistic:**
```
t = (μ - 0) / (σ / √n)
```

## Implementation Details

### Position Size Calculation

```python
# 1. Calculate Optimal F
optimal_f = optimize(growth_rate_function)

# 2. Apply statistical adjustment
conservative_f = optimal_f × (CI_lower / mean_return)

# 3. Apply safety factor
adjusted_f = conservative_f × safety_factor × p_value_factor

# 4. Calculate lots
recommended_lots = (adjusted_f × capital) / max_loss
```

### Monte Carlo Simulation

**Algorithm:**
```
for each simulation:
    capital = initial_capital
    peak = capital
    for each day (1 to 20):
        pnl = random_sample(historical_returns)
        pnl = min(pnl, 1499)  # daily cap
        capital += pnl
        peak = max(peak, capital)
        
        if capital < (peak - max_drawdown):
            break  # failed
        
        if (capital - initial) >= profit_target:
            success_count += 1
            break  # passed

success_rate = success_count / num_simulations
```

## Risk Management Framework

### Three-Layer Safety System

1. **Optimal F Layer** - Theoretical maximum
2. **Statistical Layer** - Confidence interval adjustment
3. **Safety Layer** - Conservative factor (0.95 × p-value factor)

### Drawdown Protection

**Trailing Drawdown:**
```
max_allowed_loss = peak_capital - max_drawdown
current_risk = peak_capital - current_capital
```

**Position Reduction Rules:**
- If risk > 50% of max: Reduce position by 50%
- If risk > 75% of max: Reduce position by 75%
- If risk > max: Stop trading

## Options Analysis

### Black-Scholes Put Option

**Price:**
```
P = K × e^(-rT) × N(-d₂) - S × N(-d₁)
```

**Gamma:**
```
Γ = N'(d₁) / (S × σ × √T)
```

where:
```
d₁ = [ln(S/K) + (r + σ²/2)T] / (σ√T)
d₂ = d₁ - σ√T
N'(x) = (1/√(2π)) × e^(-x²/2)  # Normal PDF
```

## Database Design

### ACID Compliance

**Atomic:** All-or-nothing transactions
**Consistent:** Validation before commit
**Isolated:** Transaction locking
**Durable:** Backup before modification

### Validation Rules

1. **Required fields:** All columns must be non-null
2. **Data types:** Strict type checking
3. **Temporal logic:** entry_time < exit_time
4. **Enum values:** direction ∈ {'Long', 'Short'}
5. **Numeric ranges:** Reasonable price/size values

## Performance Optimization

### Optimal F Calculation
- **Method:** L-BFGS-B (Limited-memory Broyden-Fletcher-Goldfarb-Shanno)
- **Complexity:** O(n) per iteration
- **Convergence:** Typically < 10 iterations

### Monte Carlo Simulation
- **Parallelization Potential:** Embarrassingly parallel
- **Memory:** O(num_days) per simulation
- **Time Complexity:** O(simulations × days × samples)

## Error Handling Strategies

1. **Validation Errors:** Return descriptive messages
2. **Database Errors:** Automatic rollback + restore from backup
3. **Optimization Failures:** Fall back to default safe values
4. **Statistical Warnings:** Flag insufficient data

## Testing Strategies

### Unit Tests (Recommended)
```python
test_optimal_f_bounds()
test_kelly_criterion()
test_monte_carlo_convergence()
test_database_validation()
test_backup_restore()
```

### Integration Tests
```python
test_full_workflow()
test_multi_lot_simulation()
test_position_sizing_pipeline()
```

## Related Documentation

- **[index.md](index.md)** - Module overview
- **[fund_management.py_docs.md](fund_management.py_docs.md)** - Main optimizer
- **[monte_carlo.py_docs.md](monte_carlo.py_docs.md)** - Simulator details

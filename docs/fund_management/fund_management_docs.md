# Documentation: fund_management/fund_management.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/fund_management.py`
- **File Type:** Python Module
- **Lines of Code:** 419
- **Language:** Python 3
- **Dependencies:** numpy, pandas, scipy (stats, optimize), sqlite3, dataclasses, typing, monte_carlo.MonteCarloProFirm

## Original Source

See original file at `/home/user/DatabentoNQ/fund_management/fund_management.py` (full source available in file - 419 lines).

## High-Level Overview

The `fund_management.py` module is the **core position sizing and risk management engine** for the trading system. It implements **Optimal f (Kelly Criterion variant)** position sizing with statistical adjustments, integrates Monte Carlo simulations for prop firm evaluation, and calculates dynamic initial capital based on recent trading performance.

### Key Features

- **Optimal f Calculation:** Maximizes long-term growth rate using Kelly-like formula
- **Statistical Validation:** t-tests, confidence intervals, p-value adjustments
- **Risk-Adjusted Sizing:** Conservative multipliers based on statistical confidence
- **Monte Carlo Integration:** Uses prop firm simulation results for capital calculation
- **Loss Analysis:** Comprehensive loss statistics (max, average, std dev)
- **Multiple Position Sizes:** Pure optimal, recommended, and conservative lot sizes
- **Dynamic Capital:** Adjusts initial capital based on recent P&L and MC probability
- **3-Sigma Filtering:** Removes outliers for robust calculations

### Architecture

```
                    ┌─────────────────┐
                    │  Database       │
                    │  (trades.db)    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ fetch_trade_    │
                    │     data()      │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
    ┌────▼────┐      ┌──────▼──────┐     ┌─────▼──────┐
    │ evaluate│      │ calculate_  │     │ calculate_ │
    │ _stats  │      │ optimal_f   │     │ lot_sizes  │
    └────┬────┘      └──────┬──────┘     └─────┬──────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
                    ┌────────▼────────┐
                    │ TradingMetrics  │
                    │   (output)      │
                    └─────────────────┘
```

## Detailed Walkthrough

### Data Classes and Named Tuples

#### StatisticalMetrics (NamedTuple)

```python
class StatisticalMetrics(NamedTuple):
    mean_return: float           # Average return per lot
    confidence_lower: float       # 95% CI lower bound
    confidence_upper: float       # 95% CI upper bound
    p_value: float               # Significance test p-value
    p_value_factor: float        # Confidence multiplier (0.6-1.0)
    t_statistic: float           # t-test statistic
```

**Purpose:** Holds statistical evaluation results for strategy validation.

#### TradingMetrics (dataclass)

```python
@dataclass
class TradingMetrics:
    optimal_f: float              # Calculated optimal fraction
    max_loss: float              # Largest single loss
    avg_loss: float              # Average loss
    loss_std: float              # Loss standard deviation
    expected_max_loss: float     # avg_loss + 2×std
    recommended_lots: float       # Statistically adjusted lots
    conservative_lots: float      # Extra conservative (95% safety)
    pure_optimal_lots: float      # Direct optimal f calculation
    expected_value: float         # 95% CI lower bound return
```

**Purpose:** Encapsulates all position sizing outputs.

### Class: PositionSizeOptimizer

**Purpose:** Main optimizer for calculating position sizes using Optimal f methodology.

#### Class Constants

```python
CONFIDENCE_LEVEL = 0.95           # 95% confidence for intervals
BASE_SAFETY_FACTOR = 0.95         # Default safety multiplier
MAX_RECOMMENDED_LOTS = 100        # Position size cap
DEFAULT_OPTIMAL_F = 0.02          # Fallback if calculation fails
SIGMA_THRESHOLD = 3               # Outlier removal (3-sigma rule)
```

#### Constructor: `__init__(self, db_path, initial_capital)`

```python
def __init__(self, db_path: str = "trades.db", initial_capital: float = 18000):
    self.db_path = db_path
    self.initial_capital = initial_capital
```

**Parameters:**
- `db_path`: Path to SQLite trades database
- `initial_capital`: Starting capital for position calculations

#### Method: `fetch_trade_data(self)`

**Signature:** `def fetch_trade_data(self) -> pd.DataFrame`

**SQL Query:**
```sql
SELECT * FROM trades ORDER BY entry_time
```

**Datetime Parsing:**
```python
df['entry_time'] = pd.to_datetime(df['entry_time'], format='ISO8601')
df['exit_time'] = pd.to_datetime(df['exit_time'], format='ISO8601')
```

**Statistics Output:**
```
=== 取引データの基本統計 ===
総取引数: 68
PnL統計:
count     68.000000
mean      21.558824
std      134.259065
min     -292.500000
...
```

#### Method: `evaluate_statistical_significance(self, returns)`

**Signature:** `def evaluate_statistical_significance(self, returns: pd.Series) -> StatisticalMetrics`

**Statistical Tests:**

1. **Confidence Interval (t-distribution):**
   ```python
   degrees_of_freedom = n_samples - 1
   t_value = stats.t.ppf((1 + 0.95) / 2, degrees_of_freedom)
   margin_of_error = t_value * (std_return / np.sqrt(n_samples))

   confidence_lower = mean_return - margin_of_error
   confidence_upper = mean_return + margin_of_error
   ```

2. **One-Sample t-Test:**
   ```python
   t_stat, p_value = stats.ttest_1samp(returns, 0)
   ```
   Tests null hypothesis: μ = 0 (no edge)

3. **P-Value Factor:**
   ```python
   p_value_factor = (
       1.0 if p_value < 0.01   # Highly significant
       else 0.8 if p_value < 0.05  # Significant
       else 0.6                 # Marginal/Not significant
   )
   ```

**Interpretation:**
- **p < 0.01:** Strong evidence of edge → full confidence (1.0×)
- **p < 0.05:** Moderate evidence → reduced confidence (0.8×)
- **p ≥ 0.05:** Weak evidence → conservative approach (0.6×)

#### Method: `calculate_pure_optimal_lots(self, optimal_f, max_loss)`

**Signature:** `def calculate_pure_optimal_lots(self, optimal_f: float, max_loss: float) -> float`

**Formula:**
```python
pure_lots = (optimal_f * initial_capital) / max_loss
return min(pure_lots, MAX_RECOMMENDED_LOTS)
```

**Example:**
```
optimal_f = 0.15
initial_capital = $18,000
max_loss = $292.50

pure_lots = (0.15 × $18,000) / $292.50
          = $2,700 / $292.50
          = 9.23 lots
          → Cap at 9 lots
```

#### Method: `calculate_optimal_f(self, returns)`

**Signature:** `def calculate_optimal_f(self, returns: np.ndarray) -> float`

**Objective Function:**
```python
def negative_growth_rate(f: float) -> float:
    max_loss = abs(min(returns))

    # Prevent ruin
    if f * max_loss >= 1:
        return np.inf

    # Geometric growth rate
    growth_terms = 1 + f * returns
    growth_rates = np.log(growth_terms)
    valid_rates = growth_rates[np.isfinite(growth_rates)]

    if len(valid_rates) == 0:
        return np.inf

    mean_growth = np.mean(valid_rates)
    return -mean_growth  # Maximize by minimizing negative
```

**Optimization:**
```python
max_loss = abs(min(returns))
kelly_fraction = 0.95 / max_loss
upper_bound = max(0.02, min(0.5, kelly_fraction))
lower_bound = min(0.01, upper_bound / 2)

result = minimize(
    negative_growth_rate,
    x0=[min(0.1, upper_bound / 2)],
    bounds=[(lower_bound, upper_bound)],
    method='L-BFGS-B'
)

return result.x[0] if result.success else DEFAULT_OPTIMAL_F
```

**L-BFGS-B Method:**
- Limited-memory BFGS (Broyden-Fletcher-Goldfarb-Shanno)
- Handles bound constraints efficiently
- Quasi-Newton optimization
- Converges quickly (~10-50 iterations)

#### Method: `calculate_lot_sizes(self, stats_metrics, optimal_f, max_loss)`

**Signature:**
```python
def calculate_lot_sizes(
    self,
    stats_metrics: StatisticalMetrics,
    optimal_f: float,
    max_loss: float
) -> Tuple[float, float]
```

**Returns:** `(recommended_lots, conservative_lots)`

**Calculations:**

1. **Conservative Optimal f:**
   ```python
   conservative_optimal_f = optimal_f * (confidence_lower / mean_return)
   ```
   Adjusts for statistical uncertainty.

2. **Adjusted Safety Factor:**
   ```python
   adjusted_safety_factor = BASE_SAFETY_FACTOR * p_value_factor
   ```
   Combines base safety (0.95) with p-value confidence.

3. **Recommended Lots:**
   ```python
   base_recommended_lots = (conservative_optimal_f * initial_capital) / max_loss
   recommended_lots = min(base_recommended_lots, MAX_RECOMMENDED_LOTS)
   ```

4. **Conservative Lots:**
   ```python
   base_conservative_lots = (
       conservative_optimal_f * initial_capital * adjusted_safety_factor
   ) / max_loss
   conservative_lots = min(base_conservative_lots, MAX_RECOMMENDED_LOTS)
   ```

**Example:**
```
optimal_f = 0.15
confidence_lower / mean_return = 0.8
initial_capital = $18,000
max_loss = $292.50
p_value_factor = 1.0 (p < 0.01)

conservative_optimal_f = 0.15 × 0.8 = 0.12
adjusted_safety_factor = 0.95 × 1.0 = 0.95

recommended_lots = (0.12 × $18,000) / $292.50 = 7.38 → 7 lots
conservative_lots = (0.12 × $18,000 × 0.95) / $292.50 = 7.01 → 7 lots
```

#### Method: `calculate_metrics(self, df)`

**Main Calculation Pipeline:**

1. **Normalize to Per-Lot:**
   ```python
   returns = df['pnl'] / df['size']
   ```

2. **Statistical Evaluation:**
   ```python
   stats_metrics = self.evaluate_statistical_significance(returns)
   ```

3. **Outlier Filtering (3-Sigma):**
   ```python
   threshold = returns.mean() + 3 * returns.std()
   filtered_returns = returns[np.abs(returns) < threshold]
   ```

4. **Optimal f Calculation:**
   ```python
   optimal_f = self.calculate_optimal_f(filtered_returns.values)
   ```

5. **Loss Statistics:**
   ```python
   losses = filtered_returns[filtered_returns < 0]
   max_loss = abs(losses.min())
   avg_loss = abs(losses.mean())
   loss_std = losses.std()
   expected_max_loss = avg_loss + (2 * loss_std)
   ```

6. **Position Sizes:**
   ```python
   recommended_lots, conservative_lots = self.calculate_lot_sizes(
       stats_metrics, optimal_f, max_loss
   )
   pure_optimal_lots = self.calculate_pure_optimal_lots(optimal_f, max_loss)
   ```

7. **Return Metrics:**
   ```python
   return TradingMetrics(
       optimal_f=optimal_f,
       max_loss=max_loss,
       # ... all metrics
       expected_value=stats_metrics.confidence_lower
   )
   ```

### Class: InitialCapitalCalculator

**Purpose:** Calculates starting capital based on recent trading performance.

#### Method: `calculate_recent_pnl(self, start_date)`

```python
def calculate_recent_pnl(self, start_date: str = "2025-01-08") -> float:
    query = """
    SELECT SUM(pnl) as total_pnl
    FROM trades
    WHERE entry_time >= ?
    """
    cursor = conn.execute(query, (start_date,))
    result = cursor.fetchone()
    return float(result[0]) if result[0] is not None else 0.0
```

### Function: `calculate_initial_capital(monte_carlo_result, start_date)`

**Signature:**
```python
def calculate_initial_capital(
    monte_carlo_result: Tuple[int, float],
    start_date: str = "2025-01-08"
) -> float
```

**Parameters:**
- `monte_carlo_result`: (best_lot, success_probability) from MC simulation
- `start_date`: Date to start recent P&L calculation

**Formula:**
```python
best_lot, probability = monte_carlo_result

base_capital = 2000 / (50 * probability + 200) * 2000

calculator = InitialCapitalCalculator()
recent_pnl = calculator.calculate_recent_pnl(start_date)

total_capital = base_capital + recent_pnl
return total_capital
```

**Example:**
```
MC result: (7 lots, 0.485 success rate)

base_capital = 2000 / (50 × 0.485 + 200) × 2000
             = 2000 / (24.25 + 200) × 2000
             = 2000 / 224.25 × 2000
             = 8.92 × 2000
             = $17,840

recent_pnl = $1,466 (from database)

total_capital = $17,840 + $1,466 = $19,306
```

### Function: `main()`

**Workflow:**

1. **Monte Carlo Simulation:**
   ```python
   simulator = MonteCarloProFirm(
       db_path="trades.db",
       initial_capital=50_000.0,
       profit_target=3_000.0,
       max_drawdown=2_000.0,
       num_days=20,
       num_simulations=10_000
   )
   best_lot, best_prob = simulator.find_best_lot_in_range(5, 10)
   ```

2. **Calculate Initial Capital:**
   ```python
   initial_capital = calculate_initial_capital((best_lot, best_prob))
   ```

3. **Position Size Optimization:**
   ```python
   optimizer = PositionSizeOptimizer(initial_capital=initial_capital)
   metrics = optimizer.generate_report()
   ```

4. **Output Results:**
   ```python
   print(f"口座資金: ${initial_capital:.2f}")
   print(f"Optimal f: {metrics.optimal_f:.4f}")
   print(f"純粋なOptimal fベースのロット数: {metrics.pure_optimal_lots:.1f}")
   print(f"統計調整ありの推奨ロット数: {metrics.recommended_lots:.1f}")
   print(f"統計調整ありの保守的ロット数: {metrics.conservative_lots:.1f}")
   ```

## Examples & Usage

### Basic Execution

```bash
python fund_management/fund_management.py
```

**Sample Output:**
```
最適ロット数: 7
成功確率: 0.4850

計算された初期資金: $19,306.00

=== 取引データの基本統計 ===
総取引数: 68
PnL統計:
mean      21.558824
std      134.259065
...

=== 最終分析結果 ===
口座資金: $19,306.00
1枚あたりの95%区間下限期待値: $-20.45
Optimal f: 0.1234
最大損失: $292.50
平均損失: $78.23
損失の標準偏差: $45.67
予想最大損失: $169.57
純粋なOptimal fベースのロット数: 8.1
統計調整ありの推奨ロット数: 6.5
統計調整ありの保守的ロット数: 6.2
```

### Custom Parameters

```python
from fund_management.fund_management import PositionSizeOptimizer

# Use custom initial capital
optimizer = PositionSizeOptimizer(
    db_path="trades.db",
    initial_capital=25_000.0
)

metrics = optimizer.generate_report()
print(f"Recommended position: {metrics.recommended_lots:.0f} lots")
```

### Analyze Specific Date Range

```python
from fund_management.fund_management import calculate_initial_capital, InitialCapitalCalculator

# Calculate P&L from custom start date
calculator = InitialCapitalCalculator()
pnl_2024 = calculator.calculate_recent_pnl("2024-12-01")
print(f"P&L since Dec 2024: ${pnl_2024:.2f}")
```

### Export Metrics to JSON

```python
import json
from dataclasses import asdict

optimizer = PositionSizeOptimizer()
metrics = optimizer.generate_report()

# Convert to dictionary
metrics_dict = asdict(metrics)

# Save to JSON
with open('position_metrics.json', 'w') as f:
    json.dump(metrics_dict, f, indent=2)
```

## Performance & Security Notes

### Performance Considerations

1. **Optimization Speed:**
   - L-BFGS-B typically converges in 10-50 iterations
   - Each iteration: ~0.1ms
   - Total optimization: < 10ms

2. **Database Query:**
   - Full table scan (no WHERE clause)
   - For 1000 trades: ~10-20ms
   - Consider adding index on entry_time

3. **Statistical Calculations:**
   - Vectorized numpy operations
   - O(n) complexity for most calculations
   - Bottleneck: scipy.optimize.minimize

### Best Practices

1. **Sufficient Data:**
   ```python
   if len(df) < 30:
       print("WARNING: Less than 30 trades - results may be unreliable")
   ```

2. **Outlier Detection:**
   ```python
   # Check how many trades were filtered
   original_count = len(returns)
   filtered_count = len(filtered_returns)
   removed = original_count - filtered_count

   if removed > 0:
       print(f"INFO: Removed {removed} outliers (3-sigma rule)")
   ```

3. **Validate Optimal f:**
   ```python
   if optimal_f > 0.5:
       print("WARNING: Optimal f > 0.5 suggests high risk")
   if optimal_f < 0.01:
       print("WARNING: Optimal f < 0.01 suggests low edge")
   ```

## Related Files

- [monte_carlo.py_docs.md](monte_carlo_docs.md) - Monte Carlo simulations
- [insert_db.py_docs.md](insert_db_docs.md) - Trade data insertion
- [check.py_docs.md](check_docs.md) - Database schema

## Tests / How to Run

### Unit Tests

```python
import pytest
from fund_management.fund_management import PositionSizeOptimizer

def test_optimal_f_calculation():
    """Test optimal f is positive and reasonable"""
    optimizer = PositionSizeOptimizer()
    df = optimizer.fetch_trade_data()
    returns = df['pnl'] / df['size']

    optimal_f = optimizer.calculate_optimal_f(returns.values)

    assert 0 < optimal_f < 1
    assert optimal_f < 0.5  # Kelly says never more than 50%
```

## Recommendations

1. **Add Risk of Ruin Calculation:**
   ```python
   def calculate_risk_of_ruin(self, optimal_f, num_trades=100):
       """Calculate probability of losing 50% of capital"""
       # Implementation using survival probability
   ```

2. **Add Sharpe Ratio:**
   ```python
   def calculate_sharpe_ratio(self, returns):
       """Calculate risk-adjusted return"""
       return returns.mean() / returns.std() * np.sqrt(252)
   ```

3. **Add Kelly Fraction Comparison:**
   ```python
   def compare_kelly_vs_optimal_f(self):
       """Compare different position sizing methods"""
       # Kelly, Half-Kelly, Optimal f, Fixed fraction
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**

# Documentation: fund_management/monte_carlo.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/monte_carlo.py`
- **File Type:** Python Module
- **Lines of Code:** 195
- **Language:** Python 3
- **Dependencies:** sqlite3, pandas, numpy, matplotlib.pyplot

## Original Source

See original file at `/home/user/DatabentoNQ/fund_management/monte_carlo.py` (full source available in file).

## High-Level Overview

The `monte_carlo.py` module implements a **Monte Carlo simulation framework for proprietary trading firm evaluation**. It simulates 10,000+ trading scenarios to determine the optimal position size (lot count) for passing a funded trading account evaluation with specific profit targets and maximum drawdown constraints.

### Key Features

- **Monte Carlo Simulation:** 10,000+ randomized scenarios per lot size
- **Profit Target Tracking:** Simulates reaching $3,000 profit goal
- **Drawdown Monitoring:** Enforces trailing $2,000 maximum drawdown
- **Daily Cap Implementation:** Limits daily profit to $1,499 (prop firm rule)
- **Success Rate Calculation:** Computes probability of passing evaluation
- **Position Size Optimization:** Finds optimal lot count (5-10 contracts)
- **Visualization:** Plots equity curves for successful scenarios
- **Database Integration:** Loads historical trade data from SQLite

### Use Cases

1. **Prop Firm Evaluation:** Optimize position size for passing evaluations
2. **Risk Management:** Understand probability of success at different sizes
3. **Capital Allocation:** Determine safe leverage levels
4. **Performance Prediction:** Estimate success rates before live trading
5. **Strategy Validation:** Verify strategy viability under constraints

## Detailed Walkthrough

### Class: MonteCarloProFirm

**Purpose:** Simulates prop firm evaluation scenarios with profit targets and drawdown limits.

#### Constructor: `__init__(self, ...)`

**Signature:**
```python
def __init__(
    self,
    db_path: str = "trades.db",
    initial_capital: float = 50_000.0,
    profit_target: float = 3_000.0,
    max_drawdown: float = 2_000.0,
    num_days: int = 20,
    num_simulations: int = 10_000
)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| db_path | str | "trades.db" | Path to SQLite database with trade history |
| initial_capital | float | 50,000.0 | Starting account balance |
| profit_target | float | 3,000.0 | Target profit to pass evaluation |
| max_drawdown | float | 2,000.0 | Maximum allowed drawdown from peak |
| num_days | int | 20 | Trading days in evaluation period |
| num_simulations | int | 10,000 | Number of Monte Carlo runs |

**Attributes:**
- `db_path`: Database file path
- `initial_capital`: Starting capital ($50,000)
- `profit_target`: Win threshold ($3,000)
- `max_drawdown`: Trailing DD limit ($2,000)
- `num_days`: Evaluation period (20 days)
- `num_simulations`: MC iterations (10,000)
- `df_trades`: Cached DataFrame of trade data
- `equity_curves`: List of (lot, curves) tuples for plotting

**Typical Prop Firm Rules:**
- Initial capital: $25,000 - $100,000
- Profit target: $1,500 - $5,000
- Max drawdown: $1,000 - $3,000
- Time limit: 10-30 trading days
- Daily profit cap: $1,000 - $2,000

#### Method: `fetch_trades(self)`

**Signature:** `def fetch_trades(self) -> pd.DataFrame`

**Returns:** DataFrame with columns:
- All trade table columns
- `pnl_per_lot`: Normalized P&L for 1 contract

**Implementation:**
```python
with sqlite3.connect(self.db_path) as conn:
    df = pd.read_sql_query("SELECT * FROM trades ORDER BY entry_time", conn)

df["pnl_per_lot"] = df["pnl"] / df["size"]
self.df_trades = df
return df
```

**Purpose:**
- Loads all historical trades
- Calculates per-lot P&L for scaling
- Caches result for repeated access

**Example Data:**
```
   id  symbol  size  pnl  pnl_per_lot
0  1    /MNQ     5   50         10.0
1  2    /MNQ     3  -30        -10.0
2  3    /MNQ     2   40         20.0
```

#### Method: `run_simulation_for_lot(self, lot, plot_simulations, max_plot_lines)`

**Signature:**
```python
def run_simulation_for_lot(
    self,
    lot: int,
    plot_simulations: bool = False,
    max_plot_lines: int = 50
) -> float
```

**Parameters:**
- `lot` (int): Number of contracts to trade
- `plot_simulations` (bool): Whether to save equity curves
- `max_plot_lines` (int): Maximum curves to save

**Returns:** Success probability (0.0 to 1.0)

**Algorithm:**

1. **Data Preparation:**
   ```python
   pnl_array = (df["pnl_per_lot"] * lot).values
   ```
   Scales historical P&L by lot size

2. **Simulation Loop:**
   ```python
   for sim_idx in range(self.num_simulations):
       capital = self.initial_capital
       peak_capital = capital
       daily_capitals = [capital]
   ```

3. **Daily Trading:**
   ```python
   for day in range(self.num_days):
       raw_pnl = np.random.choice(pnl_array)
       daily_pnl = min(raw_pnl, 1499.0)  # Daily cap
       capital += daily_pnl
   ```

4. **Drawdown Check:**
   ```python
   if capital > peak_capital:
       peak_capital = capital

   dd_limit = peak_capital - self.max_drawdown

   if capital < dd_limit:
       break  # Failed: breached drawdown
   ```

5. **Success Check:**
   ```python
   if (capital - self.initial_capital) >= self.profit_target:
       is_success = True
       break  # Passed evaluation
   ```

6. **Probability Calculation:**
   ```python
   success_prob = success_count / self.num_simulations
   ```

**Key Features:**

**Daily Profit Cap:**
```python
daily_pnl = min(raw_pnl, 1499.0)
```
- Limits single-day profit to $1,499
- Prop firm rule to prevent excessive risk
- Prevents "lucky day" strategies

**Trailing Drawdown:**
```python
peak_capital = max(peak_capital, capital)
dd_limit = peak_capital - self.max_drawdown
```
- Drawdown calculated from highest point
- More restrictive than fixed drawdown
- Protects profits after gains

**Random Sampling:**
```python
raw_pnl = np.random.choice(pnl_array)
```
- Bootstrapping from historical trades
- Assumes trades are i.i.d. (independent)
- Captures historical P&L distribution

#### Method: `find_best_lot_in_range(self, lot_min, lot_max)`

**Signature:**
```python
def find_best_lot_in_range(
    self,
    lot_min: int = 5,
    lot_max: int = 10
) -> tuple
```

**Parameters:**
- `lot_min` (int): Minimum lot size to test
- `lot_max` (int): Maximum lot size to test

**Returns:** `(best_lot, best_probability)`

**Algorithm:**
```python
best_lot = None
best_prob = -1.0

for lot in range(lot_min, lot_max + 1):
    prob = self.run_simulation_for_lot(lot=lot, plot_simulations=False)
    if prob > best_prob:
        best_prob = prob
        best_lot = lot

return best_lot, best_prob
```

**Purpose:**
- Tests each lot size in range
- Finds size with highest success rate
- Balances profit potential vs. risk

**Example Output:**
```
Testing lot = 5: 45.2% success
Testing lot = 6: 52.7% success
Testing lot = 7: 48.3% success  ← Optimal
Testing lot = 8: 42.1% success
...
Best lot: 6, Success rate: 52.7%
```

#### Method: `plot_all_equity_curves(self)`

**Signature:** `def plot_all_equity_curves(self) -> None`

**Purpose:** Visualizes equity curves from simulations

**Implementation:**
```python
plt.figure(figsize=(10, 6))
color_map = plt.cm.get_cmap('tab10')

for idx, (lot, curves) in enumerate(self.equity_curves):
    color = color_map(idx % 10)
    for curve in curves:
        plt.plot(curve, alpha=0.3, color=color)
    # Label one curve per lot
    plt.plot(curves[0], alpha=0.8, color=color, label=f"Lot {lot}")
```

**Chart Elements:**
- X-axis: Trading day (0-20)
- Y-axis: Account capital ($)
- Multiple curves: Individual simulation runs
- Colors: Different lot sizes
- Alpha: 0.3 for transparency (overlapping curves)

### Function: `main()`

**Entry Point:**

```python
def main():
    simulator = MonteCarloProFirm(
        db_path="trades.db",
        initial_capital=50_000.0,
        profit_target=3_000.0,
        max_drawdown=2_000.0,
        num_days=20,
        num_simulations=10_000
    )

    # Find best lot
    best_lot, best_prob = simulator.find_best_lot_in_range(5, 10)
    print(f"Best lot: {best_lot}, Success: {best_prob*100:.2f}%")

    # Plot equity curves
    simulator.run_simulation_for_lot(best_lot, plot_simulations=True, max_plot_lines=10_000)
    simulator.plot_all_equity_curves()
```

## Examples & Usage

### Basic Simulation

```bash
python fund_management/monte_carlo.py
```

**Output:**
```
【ロット範囲 5～10 の中で最も成功確率が高いロット】
  Lot = 7,  成功確率 = 48.50%
```
Displays matplotlib chart with equity curves.

### Custom Parameters

```python
from fund_management.monte_carlo import MonteCarloProFirm

# More aggressive evaluation
simulator = MonteCarloProFirm(
    db_path="trades.db",
    initial_capital=25_000.0,   # Smaller account
    profit_target=2_000.0,      # Lower target
    max_drawdown=1_000.0,       # Tighter DD
    num_days=15,                # Shorter period
    num_simulations=5_000       # Faster testing
)

best_lot, prob = simulator.find_best_lot_in_range(3, 8)
print(f"Optimal position: {best_lot} lots ({prob*100:.1f}% success)")
```

### Test Single Lot Size

```python
simulator = MonteCarloProFirm()
prob = simulator.run_simulation_for_lot(lot=5)
print(f"5-lot success rate: {prob*100:.2f}%")
```

### Analyze Trade Distribution

```python
simulator = MonteCarloProFirm()
df = simulator.fetch_trades()

print("Trade Statistics (1 lot):")
print(f"  Mean P&L: ${df['pnl_per_lot'].mean():.2f}")
print(f"  Std Dev: ${df['pnl_per_lot'].std():.2f}")
print(f"  Win Rate: {(df['pnl_per_lot'] > 0).mean()*100:.1f}%")
print(f"  Best Trade: ${df['pnl_per_lot'].max():.2f}")
print(f"  Worst Trade: ${df['pnl_per_lot'].min():.2f}")
```

### Sensitivity Analysis

```python
# Test different drawdown limits
for dd in [1000, 1500, 2000, 2500, 3000]:
    sim = MonteCarloProFirm(max_drawdown=dd, num_simulations=1000)
    best_lot, prob = sim.find_best_lot_in_range(5, 10)
    print(f"DD=${dd}: Best lot={best_lot}, Success={prob*100:.1f}%")
```

**Example Output:**
```
DD=$1000: Best lot=5, Success=32.5%
DD=$1500: Best lot=6, Success=41.2%
DD=$2000: Best lot=7, Success=48.7%
DD=$2500: Best lot=8, Success=52.3%
DD=$3000: Best lot=9, Success=54.1%
```

### Export Results

```python
import pandas as pd

results = []
for lot in range(5, 11):
    sim = MonteCarloProFirm()
    prob = sim.run_simulation_for_lot(lot)
    results.append({'lot': lot, 'success_rate': prob})

df_results = pd.DataFrame(results)
df_results.to_csv('mc_results.csv', index=False)
print(df_results)
```

## Performance & Security Notes

### Performance Considerations

1. **Computational Complexity:**
   - Time: O(lots × simulations × days)
   - 6 lots × 10,000 sims × 20 days = 1.2M iterations
   - Runtime: ~5-10 seconds on modern CPU

2. **Memory Usage:**
   - Trade data: ~100KB for 100 trades
   - Equity curves: 10,000 sims × 21 days × 8 bytes ≈ 1.7MB
   - Total: < 10MB

3. **Optimization:**
   ```python
   # Parallel processing
   from multiprocessing import Pool

   def run_lot_parallel(lot):
       sim = MonteCarloProFirm()
       return lot, sim.run_simulation_for_lot(lot)

   with Pool(processes=6) as pool:
       results = pool.map(run_lot_parallel, range(5, 11))
   ```

4. **Reduced Simulations for Testing:**
   ```python
   # Quick test (1 second)
   sim = MonteCarloProFirm(num_simulations=1_000)

   # Standard (10 seconds)
   sim = MonteCarloProFirm(num_simulations=10_000)

   # High precision (60 seconds)
   sim = MonteCarloProFirm(num_simulations=100_000)
   ```

### Statistical Validity

1. **Sample Size:**
   - 10,000 simulations → ±1% margin of error at 95% confidence
   - 100,000 simulations → ±0.3% margin of error
   - Law of large numbers applies

2. **Assumptions:**
   - **Independence:** Trades assumed independent (may not hold)
   - **Stationarity:** Distribution doesn't change over time
   - **No Market Regime:** Ignores volatility regimes
   - **Historical Repetition:** Past trades representative of future

3. **Confidence Intervals:**
   ```python
   from scipy import stats

   successes = 4850  # out of 10,000
   n = 10_000
   p_hat = successes / n

   # 95% confidence interval
   ci = stats.proportion_confint(successes, n, alpha=0.05, method='normal')
   print(f"Success rate: {p_hat*100:.2f}% ({ci[0]*100:.2f}% - {ci[1]*100:.2f}%)")
   ```

### Best Practices

1. **Validate Trade Data:**
   ```python
   df = simulator.fetch_trades()

   # Check for outliers
   q99 = df['pnl_per_lot'].quantile(0.99)
   q01 = df['pnl_per_lot'].quantile(0.01)
   print(f"P&L range (1%-99%): ${q01:.2f} to ${q99:.2f}")

   # Verify sufficient data
   if len(df) < 30:
       print("WARNING: Insufficient trade history (< 30 trades)")
   ```

2. **Sanity Checks:**
   ```python
   # Success rate should decrease with larger positions
   rates = [sim.run_simulation_for_lot(l) for l in range(5, 11)]
   assert rates == sorted(rates, reverse=True), "Unexpected rate pattern"
   ```

3. **Reproducibility:**
   ```python
   np.random.seed(42)  # Fixed seed for debugging
   sim = MonteCarloProFirm()
   prob1 = sim.run_simulation_for_lot(5)

   np.random.seed(42)
   prob2 = sim.run_simulation_for_lot(5)

   assert prob1 == prob2  # Reproducible results
   ```

## Related Files

- [fund_management.py_docs.md](fund_management_docs.md) - Uses Monte Carlo results for position sizing
- [insert_db.py_docs.md](insert_db_docs.md) - Populates trade database
- [check.py_docs.md](check_docs.md) - Database schema

## Tests / How to Run

### Basic Execution

```bash
python fund_management/monte_carlo.py
```

### Unit Tests

```python
import pytest
import numpy as np
from fund_management.monte_carlo import MonteCarloProFirm

def test_simulation_probability_range():
    """Success probability should be between 0 and 1"""
    sim = MonteCarloProFirm(num_simulations=100)
    prob = sim.run_simulation_for_lot(5)

    assert 0 <= prob <= 1

def test_higher_lot_lower_success():
    """Higher lot sizes should generally have lower success rates"""
    sim = MonteCarloProFirm(num_simulations=1000)

    prob_5 = sim.run_simulation_for_lot(5)
    prob_10 = sim.run_simulation_for_lot(10)

    # Generally true, but not guaranteed due to randomness
    # Use more simulations for stronger assertion
    assert prob_5 >= prob_10 - 0.1  # Allow 10% margin

def test_find_best_lot():
    """find_best_lot should return valid lot and probability"""
    sim = MonteCarloProFirm(num_simulations=100)
    best_lot, best_prob = sim.find_best_lot_in_range(5, 10)

    assert 5 <= best_lot <= 10
    assert 0 <= best_prob <= 1

def test_daily_cap_enforced():
    """Daily P&L should be capped at 1499"""
    sim = MonteCarloProFirm(num_simulations=10)

    # Mock huge winning trade
    sim.df_trades = pd.DataFrame({
        'pnl_per_lot': [10000.0] * 50  # Unrealistic wins
    })

    # Even with huge trades, daily cap applies
    # (Would need to inspect internal state to verify)
```

## Recommendations

1. **Add Strategy-Specific Simulations:**
   ```python
   def run_simulation_with_strategy(self, lot, strategy='conservative'):
       """Apply different trading strategies"""
       strategies = {
           'conservative': lambda pnl: min(pnl, 500),  # Cap at $500/day
           'aggressive': lambda pnl: pnl,               # No daily cap
           'scaling': lambda day, pnl: pnl * (1 + day/20)  # Scale up over time
       }

       # ... use strategy function in simulation
   ```

2. **Add Win/Loss Streak Analysis:**
   ```python
   def analyze_streaks(self, lot):
       """Calculate probability of N consecutive losses"""
       df = self.fetch_trades()
       losses = df[df['pnl_per_lot'] < 0]['pnl_per_lot'] * lot

       # Probability of 5 consecutive losses
       p_loss = len(losses) / len(df)
       p_5_losses = p_loss ** 5

       # Max loss from 5-loss streak
       max_5_loss = losses.nlargest(5).sum()

       print(f"P(5 consecutive losses): {p_5_losses*100:.2f}%")
       print(f"Max loss from 5-loss streak: ${abs(max_5_loss):.2f}")
   ```

3. **Add Time-Based Analysis:**
   ```python
   def run_simulation_with_time(self, lot):
       """Track average days to reach target"""
       days_to_success = []

       for _ in range(self.num_simulations):
           capital = self.initial_capital
           for day in range(self.num_days):
               # ... simulation logic

               if (capital - self.initial_capital) >= self.profit_target:
                   days_to_success.append(day + 1)
                   break

       avg_days = np.mean(days_to_success) if days_to_success else None
       print(f"Average days to target: {avg_days:.1f}")
   ```

4. **Add Risk Metrics:**
   ```python
   def calculate_risk_metrics(self, lot):
       """Calculate VaR and CVaR"""
       df = self.fetch_trades()
       daily_pnl = df['pnl_per_lot'] * lot

       # Value at Risk (95%)
       var_95 = daily_pnl.quantile(0.05)

       # Conditional VaR (expected loss in worst 5%)
       cvar_95 = daily_pnl[daily_pnl <= var_95].mean()

       print(f"VaR (95%): ${abs(var_95):.2f}")
       print(f"CVaR (95%): ${abs(cvar_95):.2f}")
   ```

5. **Add Multi-Phase Evaluation:**
   ```python
   # Many prop firms have Phase 1 + Phase 2
   def run_two_phase_simulation(self, lot):
       """Simulate two-phase evaluation"""
       phase1_passed = 0
       phase2_passed = 0

       for _ in range(self.num_simulations):
           # Phase 1: $3k target, $2k DD, 20 days
           if self.simulate_phase(lot, 3000, 2000, 20):
               phase1_passed += 1

               # Phase 2: $3k target, $2k DD, 20 days
               if self.simulate_phase(lot, 3000, 2000, 20):
                   phase2_passed += 1

       print(f"Phase 1 pass rate: {phase1_passed/self.num_simulations*100:.1f}%")
       print(f"Phase 2 pass rate: {phase2_passed/phase1_passed*100:.1f}%")
       print(f"Overall pass rate: {phase2_passed/self.num_simulations*100:.1f}%")
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**

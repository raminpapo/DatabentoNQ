# Documentation: fund_management/ganma.py

## File Metadata

- **File Path:** `/home/user/DatabentoNQ/fund_management/ganma.py`
- **File Type:** Python Module
- **Lines of Code:** 71
- **Language:** Python 3
- **Dependencies:** numpy, matplotlib.pyplot, scipy.stats.norm

## Original Source

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

def calculate_gamma(S, K, T, r, sigma):
    """
    Calculate gamma for European options using Black-Scholes model
    """
    d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
    N_prime_d1 = norm.pdf(d1)
    gamma = N_prime_d1 / (S * sigma * np.sqrt(T))
    return gamma

def plot_gamma_comparison():
    """異なるボラティリティと期間でのガンマを比較プロット"""

    # 基本パラメータ
    K = 100  # 権利行使価格
    r = 0.05  # 金利

    # 原資産価格の範囲
    S = np.linspace(60, 140, 200)

    # パラメータ設定
    sigmas = [0.1, 0.2, 0.3]  # ボラティリティ
    times = [1/12, 3/12, 6/12, 1.0]  # 期間（年）
    time_labels = ['1M', '3M', '6M', '1Y']  # 期間のラベル

    # 色とラインスタイルの設定
    colors = ['#1f77b4', '#ff7f0e', '#2ca02c']  # ボラティリティごとの色
    line_styles = ['-', '--', ':', '-.']  # 期間ごとの線種

    plt.figure(figsize=(15, 10))

    # 各ボラティリティと期間の組み合わせでプロット
    for i, (sigma, color) in enumerate(zip(sigmas, colors)):
        for T, style, time_label in zip(times, line_styles, time_labels):
            gamma = calculate_gamma(S, K, T, r, sigma)
            plt.plot(S, gamma,
                    label=f'σ = {sigma}, {time_label}',
                    color=color,
                    linestyle=style,
                    linewidth=2)

    # グラフの装飾
    plt.axvline(x=K, color='gray', linestyle='--', alpha=0.5, label='Strike Price')
    plt.grid(True, alpha=0.3)
    plt.xlabel('Underlying Price ($)', fontsize=12)
    plt.ylabel('Gamma', fontsize=12)
    plt.title('Option Gamma: Comparison of Different Volatilities and Time to Expiry',
             fontsize=14, pad=15)

    # 凡例の設定
    plt.legend(loc='upper right', fontsize=10, bbox_to_anchor=(1.15, 1))

    # 軸の設定
    plt.ylim(0, max(calculate_gamma(S, K, 1/12, r, 0.1)) * 1.1)
    plt.grid(True, alpha=0.3)

    # グラフ全体のレイアウト調整
    plt.tight_layout()

    return plt.gcf()

if __name__ == "__main__":
    # グラフ生成と保存
    fig = plot_gamma_comparison()
    fig.savefig('gamma_comparison_comprehensive.png', dpi=300, bbox_inches='tight')

    # グラフ表示
    plt.show()
```

## High-Level Overview

The `ganma.py` module (note: filename has typo - should be "gamma.py") is a **comprehensive gamma visualization tool** that generates comparison charts showing how option gamma varies across different volatilities, time to expiry, and underlying prices. It helps options traders and quants understand gamma behavior under various market conditions.

### Key Features

- **Multi-Parameter Analysis:** Compares 3 volatilities × 4 time periods = 12 gamma curves
- **Visual Comparison:** Color-coded by volatility, line-styled by time period
- **Strike Reference:** Vertical line showing at-the-money point
- **High-Resolution Output:** Saves 300 DPI PNG for presentations
- **Educational Tool:** Demonstrates gamma behavior patterns

### Use Cases

1. **Options Education:** Teaching gamma behavior and Greeks
2. **Risk Management:** Understanding gamma exposure across scenarios
3. **Strategy Selection:** Choosing optimal time periods for gamma strategies
4. **Hedging Analysis:** Identifying gamma-sensitive price ranges
5. **Documentation:** Generating charts for research papers and reports

## Detailed Walkthrough

### Function: `calculate_gamma(S, K, T, r, sigma)`

**Signature:** `def calculate_gamma(S, K, T, r, sigma) -> Union[float, np.ndarray]`

**Parameters:**
- `S` (float or np.ndarray): Underlying asset price(s)
- `K` (float): Strike price
- `T` (float): Time to expiration in years
- `r` (float): Risk-free interest rate (annualized)
- `sigma` (float): Volatility (annualized)

**Returns:** Gamma value(s) - can handle scalar or array inputs

**Formula:**

```
d1 = [ln(S/K) + (r + σ²/2)T] / (σ√T)
Gamma = N'(d1) / (S × σ × √T)
```

Where:
- `N'(d1)` = standard normal probability density function
- `ln` = natural logarithm
- `σ` = volatility (sigma)
- `T` = time in years

**Key Properties:**

1. **Gamma is Positive:** Always > 0 for both calls and puts
2. **Maximum at ATM:** Peaks when S = K
3. **Increases Near Expiry:** Gamma spikes for ATM options as T → 0
4. **Decreases with Volatility:** Higher σ → lower peak gamma
5. **Symmetric:** Same for calls and puts (put-call gamma parity)

**Vectorization:**
- Function accepts numpy arrays for `S`
- Returns array of gamma values
- Enables efficient bulk calculations

### Function: `plot_gamma_comparison()`

**Signature:** `def plot_gamma_comparison() -> matplotlib.figure.Figure`

**Parameters:** None (all parameters hardcoded)

**Returns:** matplotlib Figure object

**Configuration:**

1. **Fixed Parameters:**
   ```python
   K = 100       # Strike price
   r = 0.05      # 5% annual interest rate
   S = np.linspace(60, 140, 200)  # Price range 60% to 140% of strike
   ```

2. **Volatility Scenarios:**
   ```python
   sigmas = [0.1, 0.2, 0.3]  # 10%, 20%, 30% annual volatility
   colors = ['#1f77b4', '#ff7f0e', '#2ca02c']  # Blue, Orange, Green
   ```

3. **Time Periods:**
   ```python
   times = [1/12, 3/12, 6/12, 1.0]  # 1M, 3M, 6M, 1Y
   time_labels = ['1M', '3M', '6M', '1Y']
   line_styles = ['-', '--', ':', '-.']  # Solid, Dashed, Dotted, Dash-Dot
   ```

**Plotting Logic:**

```python
for i, (sigma, color) in enumerate(zip(sigmas, colors)):
    for T, style, time_label in zip(times, line_styles, time_labels):
        gamma = calculate_gamma(S, K, T, r, sigma)
        plt.plot(S, gamma,
                label=f'σ = {sigma}, {time_label}',
                color=color,
                linestyle=style,
                linewidth=2)
```

**Nested Loop Structure:**
- Outer loop: 3 volatilities (different colors)
- Inner loop: 4 time periods (different line styles)
- Total: 12 curves plotted

**Chart Elements:**

1. **X-Axis:** Underlying price ($60 to $140)
2. **Y-Axis:** Gamma value (0 to max gamma + 10% margin)
3. **Strike Line:** Vertical gray dashed line at K = 100
4. **Grid:** Light gray grid for readability
5. **Legend:** Upper right, shows all 12 combinations
6. **Title:** Descriptive title with newline

**File Output:**
```python
fig.savefig('gamma_comparison_comprehensive.png', dpi=300, bbox_inches='tight')
```
- Filename: `gamma_comparison_comprehensive.png`
- Resolution: 300 DPI (publication quality)
- Bbox: Tight (removes excess whitespace)

## Examples & Usage

### Basic Execution

```bash
python fund_management/ganma.py
```

**Output:**
- Displays interactive matplotlib window
- Saves `gamma_comparison_comprehensive.png` in current directory

### Custom Parameters

```python
from fund_management.ganma import calculate_gamma, plot_gamma_comparison
import numpy as np
import matplotlib.pyplot as plt

# Calculate gamma for specific scenario
S = 100  # At-the-money
K = 100
T = 0.25  # 3 months
r = 0.05
sigma = 0.20

gamma = calculate_gamma(S, K, T, r, sigma)
print(f"Gamma at ATM: {gamma:.6f}")

# Array calculation
S_range = np.array([90, 95, 100, 105, 110])
gammas = calculate_gamma(S_range, K, T, r, sigma)
print("Gammas:", gammas)
```

### Modified Volatilities

```python
# Edit the function to test different volatilities
def plot_custom_gamma():
    K = 100
    r = 0.05
    S = np.linspace(60, 140, 200)

    # Low, medium, high volatility
    sigmas = [0.05, 0.15, 0.40]
    times = [1/12, 6/12]  # 1M and 6M only

    for sigma in sigmas:
        for T in times:
            gamma = calculate_gamma(S, K, T, r, sigma)
            plt.plot(S, gamma, label=f'σ={sigma}, T={T:.2f}')

    plt.legend()
    plt.grid(True)
    plt.xlabel('Underlying Price')
    plt.ylabel('Gamma')
    plt.show()

plot_custom_gamma()
```

### Compare Gamma at Different Strikes

```python
import numpy as np
import matplotlib.pyplot as plt
from fund_management.ganma import calculate_gamma

# Multiple strikes
strikes = [90, 95, 100, 105, 110]
S = np.linspace(60, 140, 200)
T = 0.25
r = 0.05
sigma = 0.20

for K in strikes:
    gamma = calculate_gamma(S, K, T, r, sigma)
    plt.plot(S, gamma, label=f'K={K}')

plt.legend()
plt.xlabel('Underlying Price')
plt.ylabel('Gamma')
plt.title('Gamma for Different Strike Prices')
plt.grid(True)
plt.show()
```

### Export Data to CSV

```python
import pandas as pd
from fund_management.ganma import calculate_gamma

S_range = np.linspace(80, 120, 100)
K = 100
T = 0.25
r = 0.05

results = []
for sigma in [0.1, 0.2, 0.3]:
    gamma = calculate_gamma(S_range, K, T, r, sigma)
    for s, g in zip(S_range, gamma):
        results.append({
            'price': s,
            'volatility': sigma,
            'gamma': g
        })

df = pd.DataFrame(results)
df.to_csv('gamma_data.csv', index=False)
print("Data saved to gamma_data.csv")
```

## Performance & Security Notes

### Performance Considerations

1. **Computational Complexity:**
   - 200 price points × 3 volatilities × 4 time periods = 2,400 calculations
   - Each calculation: ~2-3 μs
   - Total compute time: < 10ms
   - Plotting overhead: ~100-200ms

2. **Memory Usage:**
   - 2,400 floats × 8 bytes = ~19KB data
   - Figure object: ~1-2MB
   - Saved PNG: ~50-200KB (depends on complexity)

3. **Vectorization Benefits:**
   ```python
   # Efficient (vectorized)
   S = np.linspace(60, 140, 200)
   gamma = calculate_gamma(S, K, T, r, sigma)  # Single call

   # Inefficient (loop)
   gammas = []
   for s in S:
       gammas.append(calculate_gamma(s, K, T, r, sigma))  # 200 calls
   ```

### Best Practices

1. **Parameter Validation:**
   ```python
   def calculate_gamma(S, K, T, r, sigma):
       # Add validation
       if np.any(S <= 0):
           raise ValueError("Price must be positive")
       if K <= 0:
           raise ValueError("Strike must be positive")
       if T <= 0:
           return np.zeros_like(S)  # Gamma is zero at expiry
       if sigma <= 0:
           raise ValueError("Volatility must be positive")

       # ... rest of calculation
   ```

2. **Handle Edge Cases:**
   ```python
   # Avoid division by zero
   if T <= 1e-10:  # Effectively zero
       return np.zeros_like(S)

   # Avoid extreme values
   if sigma > 5.0:  # 500% volatility
       warnings.warn("Extremely high volatility")
   ```

3. **Efficient Plotting:**
   ```python
   # Reuse figure
   fig, ax = plt.subplots(figsize=(15, 10))

   # Plot all curves
   # ...

   # Single save
   fig.savefig('output.png', dpi=300)
   ```

### Educational Value

**Gamma Insights from Chart:**

1. **Short-Dated Options:**
   - Highest peak gamma (solid lines)
   - Narrow gamma distribution
   - Steep gamma curve near strike

2. **Long-Dated Options:**
   - Lower peak gamma (dash-dot lines)
   - Wider gamma distribution
   - Flatter gamma curve

3. **Low Volatility:**
   - Higher peak gamma (blue lines)
   - Concentrated around strike
   - Sensitive to small price moves

4. **High Volatility:**
   - Lower peak gamma (green lines)
   - Broader distribution
   - Less sensitive to price moves

## Related Files

- [gamma_T.py_docs.md](gamma_T_docs.md) - Time series gamma analysis
- [fund_management.py_docs.md](fund_management_docs.md) - Position sizing with gamma considerations

## Tests / How to Run

### Basic Execution

```bash
cd /home/user/DatabentoNQ
python fund_management/ganma.py
```

### Unit Tests

```python
import pytest
import numpy as np
from fund_management.ganma import calculate_gamma

def test_gamma_positive():
    """Gamma should always be positive"""
    gamma = calculate_gamma(100, 100, 0.25, 0.05, 0.2)
    assert gamma > 0

def test_gamma_maximum_atm():
    """Gamma should be maximum at-the-money"""
    K = 100
    T = 0.25
    r = 0.05
    sigma = 0.2

    gamma_atm = calculate_gamma(100, K, T, r, sigma)
    gamma_itm = calculate_gamma(110, K, T, r, sigma)
    gamma_otm = calculate_gamma(90, K, T, r, sigma)

    assert gamma_atm > gamma_itm
    assert gamma_atm > gamma_otm

def test_gamma_decreases_with_time():
    """Gamma peak should decrease with longer time to expiry"""
    S = K = 100
    r = 0.05
    sigma = 0.2

    gamma_1m = calculate_gamma(S, K, 1/12, r, sigma)
    gamma_6m = calculate_gamma(S, K, 6/12, r, sigma)

    assert gamma_1m > gamma_6m

def test_gamma_vectorized():
    """Test vectorized calculation"""
    S = np.array([90, 95, 100, 105, 110])
    K = 100
    T = 0.25
    r = 0.05
    sigma = 0.2

    gammas = calculate_gamma(S, K, T, r, sigma)

    assert len(gammas) == 5
    assert all(g > 0 for g in gammas)
    assert gammas[2] == max(gammas)  # ATM has max gamma

def test_gamma_symmetry():
    """Gamma should be symmetric around strike"""
    K = 100
    T = 0.25
    r = 0.05
    sigma = 0.2

    gamma_95 = calculate_gamma(95, K, T, r, sigma)
    gamma_105 = calculate_gamma(105, K, T, r, sigma)

    # Should be approximately equal
    assert abs(gamma_95 - gamma_105) < 0.001
```

### Visual Verification Tests

```python
def test_plot_generation():
    """Test that plot is generated successfully"""
    from fund_management.ganma import plot_gamma_comparison
    import os

    fig = plot_gamma_comparison()

    # Check figure was created
    assert fig is not None

    # Check file was saved
    assert os.path.exists('gamma_comparison_comprehensive.png')

    # Cleanup
    os.remove('gamma_comparison_comprehensive.png')
```

## Recommendations

1. **Fix Filename Typo:**
   ```bash
   # Rename file
   mv fund_management/ganma.py fund_management/gamma.py

   # Update imports in other files
   from fund_management.gamma import calculate_gamma
   ```

2. **Add Command-Line Arguments:**
   ```python
   import argparse

   if __name__ == "__main__":
       parser = argparse.ArgumentParser()
       parser.add_argument('--strike', type=float, default=100)
       parser.add_argument('--rate', type=float, default=0.05)
       parser.add_argument('--min-price', type=float, default=60)
       parser.add_argument('--max-price', type=float, default=140)
       parser.add_argument('--output', default='gamma_comparison.png')
       args = parser.parse_args()

       # Use args for parameters
       # ...
   ```

3. **Add Delta Comparison:**
   ```python
   def calculate_delta(S, K, T, r, sigma):
       """Calculate delta alongside gamma"""
       d1 = (np.log(S/K) + (r + sigma**2/2)*T) / (sigma*np.sqrt(T))
       delta = norm.cdf(d1)
       return delta

   def plot_delta_gamma_comparison():
       """Plot both delta and gamma"""
       fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(15, 12))

       # Plot gamma on ax1
       # Plot delta on ax2
       # ...
   ```

4. **Add Interactive Features:**
   ```python
   import plotly.graph_objects as go

   def plot_interactive_gamma():
       """Create interactive Plotly chart"""
       S = np.linspace(60, 140, 200)

       fig = go.Figure()

       for sigma in [0.1, 0.2, 0.3]:
           for T in [1/12, 3/12, 6/12, 1.0]:
               gamma = calculate_gamma(S, 100, T, 0.05, sigma)
               fig.add_trace(go.Scatter(
                   x=S, y=gamma,
                   name=f'σ={sigma}, T={T:.2f}',
                   mode='lines'
               ))

       fig.update_layout(
           title='Interactive Gamma Comparison',
           xaxis_title='Underlying Price',
           yaxis_title='Gamma'
       )

       fig.show()
   ```

5. **Add Gamma P&L Estimation:**
   ```python
   def estimate_gamma_pnl(S0, S1, gamma, position_size):
       """
       Estimate P&L from gamma exposure
       P&L ≈ 0.5 × Gamma × (ΔS)² × Position Size
       """
       delta_S = S1 - S0
       gamma_pnl = 0.5 * gamma * (delta_S ** 2) * position_size
       return gamma_pnl

   # Example usage
   gamma = calculate_gamma(100, 100, 0.25, 0.05, 0.2)
   pnl = estimate_gamma_pnl(S0=100, S1=105, gamma=gamma, position_size=10)
   print(f"Estimated gamma P&L: ${pnl:.2f}")
   ```

---

**Last Updated:** 2025-11-18
**Auto-generated documentation for DatabentoNQ repository**

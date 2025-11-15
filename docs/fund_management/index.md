# Fund Management Module

## Overview

The **fund_management** module provides comprehensive risk management, position sizing, and trading analysis tools for the DatabentoNQ system.

## Module Purpose

This module implements advanced quantitative finance techniques for:
1. Optimal position sizing using Kelly Criterion
2. Monte Carlo simulation for performance evaluation
3. Trade database management and validation
4. Options Greeks analysis (Gamma)
5. Statistical trade analysis

## Files in This Module

### Core Risk Management

#### [fund_management.py](fund_management.py_docs.md)
**Position Sizing Optimizer**
- Kelly Criterion implementation
- Optimal F calculation
- Statistical significance testing
- Conservative position sizing recommendations
- Initial capital calculation based on Monte Carlo results

**Key Classes:**
- `PositionSizeOptimizer` - Main optimizer
- `StatisticalMetrics` - Statistical evaluation results
- `TradingMetrics` - Trading metrics container
- `InitialCapitalCalculator` - Capital calculation

#### [monte_carlo.py](monte_carlo.py_docs.md)
**Monte Carlo Simulator for Prop Firm Evaluation**
- Simulates prop firm 20-day challenges
- Tests different lot sizes (5-10 lots)
- Models profit targets (+$3,000) and drawdown limits (-$2,000)
- Visualizes equity curves
- Finds optimal lot size for maximum success probability

**Key Classes:**
- `MonteCarloProFirm` - Main simulator

### Database Management

#### [insert_db.py](insert_db.py_docs.md)
**Trade Database Management**
- Safe trade insertion with validation
- Duplicate prevention
- Automatic backup/restore
- Transaction management
- Data integrity checks

**Key Classes:**
- `TradeDatabase` - Database operations

#### [check.py](check.py_docs.md)
**Database Schema Checker**
- Display table structure
- Validate schema integrity
- Debug database issues

### Options Analysis

#### [gamma_T.py](gamma_T.py_docs.md)
**Put Option Gamma Analysis**
- European put option pricing (Black-Scholes)
- Gamma calculation over time
- Asset price simulation
- Options returns analysis
- Visualization of gamma behavior

#### [ganma.py](ganma.py_docs.md)
**Gamma Comparison Visualization**
- Multi-parameter gamma plots
- Different volatilities and time periods
- Comparative analysis
- Publication-quality charts

### Utilities

#### [position_timemanegment.py](position_timemanegment.py_docs.md)
**Position Timer Manager**
- 4-minute initial timer
- 5-minute recurring timers
- Audio notifications for trade management
- Multi-threaded timer execution

#### [create_db.ipynb](create_db_docs.md)
**Database Setup Notebook**
- Import historical trade data from CSV
- Create SQLite database schema
- Data transformation and validation
- Statistical analysis of trade data

## Typical Workflow

```
1. Import Trade Data
   ↓
   create_db.ipynb
   ↓
2. Validate Database
   ↓
   check.py
   ↓
3. Run Monte Carlo Simulation
   ↓
   monte_carlo.py → Optimal lot size
   ↓
4. Calculate Position Size
   ↓
   fund_management.py → Recommended lots
   ↓
5. Execute Trades (external system)
   ↓
6. Record Trades
   ↓
   insert_db.py
   ↓
7. Repeat analysis with new data
```

## Key Concepts

### Kelly Criterion
Optimal bet sizing formula:
```
f* = (bp - q) / b
```
where:
- f* = optimal fraction of capital to bet
- b = odds received on bet
- p = probability of winning
- q = probability of losing (1-p)

### Optimal F
Maximizes geometric growth rate:
```
max E[ln(1 + f × return)]
```

### Monte Carlo Simulation
Statistical method using random sampling to model complex systems and estimate probabilities.

## Dependencies

- **pandas** - Data manipulation
- **numpy** - Numerical computations
- **scipy** - Statistical functions, optimization
- **matplotlib** - Plotting and visualization
- **sqlite3** - Database operations

## Database Schema

### trades table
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
    direction TEXT NOT NULL  -- 'Long' or 'Short'
)
```

## Audio Resources

- **4minutes.wav** - 4-minute timer notification
- **5minutes.wav** - 5-minute recurring timer notification

## Related Documentation

- **[../index.md](../index.md)** - Main documentation index
- **[../main.py_docs.md](../main.py_docs.md)** - Main trading application
- **[sub.md](sub.md)** - Aggregated keywords

## Best Practices

1. Always validate trade data before insertion
2. Back up database before bulk operations
3. Use conservative position sizing (safety factors)
4. Consider statistical significance in analysis
5. Run Monte Carlo with sufficient simulations (10,000+)
6. Monitor maximum drawdown continuously

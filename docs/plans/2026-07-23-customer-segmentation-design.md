# Starbucks 6-Segment Customer Classification Design
**Planning Document**
**Date:** July 23, 2026
**Planning Agent:** Claude Sonnet 4.5
**Status:** Ready for Execution

---

## Executive Summary

This document specifies the design for a 6-segment customer classification system that combines **current customer value** with **behavioral patterns** and **lifecycle trends** to predict future 90-day customer value. The segmentation uses simple, interpretable business rules optimized via supervised learning (decision tree) to find data-driven thresholds.

**The 6 Segments:**
1. **Most Valuable** - Highest value, high engagement across products/channels
2. **Stable** - Consistent purchasers with solid engagement
3. **New & Reactivated** - Recently started or returned customers
4. **Declining** - Previously stronger customers whose behavior is weakening
5. **Lapsing** - Low recent activity, at risk of disengagement
6. **Unengaged** - No purchase in last 90 days

**Key Design Principles:**
- **Predictive**: Optimized to predict future 90-day value, not just describe past
- **Simple**: Business-rules based, explainable to executives
- **Recent data focus**: Train on last year only - business is changing rapidly
- **Value-first hierarchy**: Value tier drives classification, lifecycle/behavior refines it
- **Configurable**: All thresholds adjustable for calibration

---

## 1. Objective and Success Criteria

### Primary Objective
Create a customer segmentation that:
1. Separates customers by **predicted future 90-day value**
2. Captures meaningful **behavioral differences** (product exploration, channel usage)
3. Identifies **lifecycle stages** (new, stable, declining, lapsing)
4. Is **explainable** to executives and actionable for strategy/marketing

### Success Criteria

**Business Validation:**
- ✅ Each segment has distinct business meaning aligned with stakeholder intent
- ✅ Most Valuable customers show highest revenue per customer
- ✅ General value ordering: MV > Stable > Declining > New/Reactivated > Lapsing > Unengaged
- ✅ Segments are large enough to be strategically useful (each ≥ 7% of population)
- ✅ Top 2-3 segments represent 60-70% of total revenue

**Technical Validation:**
- ✅ Every customer assigned to exactly one segment
- ✅ All Unengaged customers have 90+ days since last purchase
- ✅ Segment assignments reconcile to input data (no missing customers)
- ✅ Results are stable when trained on recent data (last year)
- ✅ Decision tree achieves reasonable predictive accuracy (R² > 0.50)

**Usability:**
- ✅ Can explain segment logic to executive in < 5 minutes
- ✅ Stakeholders can understand why individual customers are in segments
- ✅ Calibration process allows threshold adjustment without methodology changes

---

## 2. Known Requirements and Constraints

### Hard Requirements
1. **90-day active customer definition**: Unengaged = no purchase in last 90 days
2. **Exactly 6 segments** with preserved business meanings
3. **Minimum segment size**: Each segment ≥ 7% of customer population
4. **Behavioral dimensions**: Must include Product Exploration and Channel Usage
5. **Predictive orientation**: Optimize for future value, not just current state
6. **Seasonality handling**: Avoid seasonal features, train across all seasons

### Data Constraints
1. **Available schemas**: Customer360 (daily summaries) and Transactions (order-line items)
2. **No perfect 90-day fields**: Customer360 has 30-day, 56-day, 91-day windows but not exact 90
3. **Product categories**: Only 3 categories (Beverage, Food, Modifiers)
4. **Channels**: Only 3 channels (MOP, OTW/Drive-through, Cafe)

### Timeline & Simplicity
1. **MVP focus**: Simple defensible methodology implementable in hours
2. **One Databricks notebook**: All logic in single notebook (modular cells)
3. **Human-readable code**: PySpark/SQL with clear variable names
4. **Configurable thresholds**: Parameters in one config section

### Comparison Baseline
- Existing 3-tier value system (High/Medium/Low) exists
- Use as validation check, NOT as hard constraint
- May need slight adjustment for balanced 6-segment distribution

---

## 3. Assumptions/Questions Requiring Resolution

### Assumptions Made (Validate with Data)

**A1: Data Availability**
- **Assumption**: Transactions table has `CustomerOrderChannelName` field for channel (Cafe, MOP, OTW)
- **Validation**: Execution Agent must confirm field exists and values match expected channels
- **Fallback**: If not available, use Customer360 MOP/POS flags to infer channel

**A2: 90-Day Approximation**
- **Assumption**: Can use combination of 30-day + 56-day fields to approximate 90-day metrics OR calculate from transactions
- **Decision needed**: Use Customer360 approximation (faster) or calculate exact from transactions (more accurate)?
- **Recommendation**: Start with transactions for accuracy; optimize later if performance is an issue

**A3: Spend vs Revenue**
- **Assumption**: "Accruable spend" fields in Customer360 represent customer value (net of discounts)
- **Validation**: Confirm with stakeholder that `CustomerTotalAccruableSpendAmount` is correct value measure
- **Alternative**: Use gross sales if accruable is wrong measure

**A4: Tenure Calculation**
- **Assumption**: `CustomerAccountCreateDate` represents first engagement
- **Validation**: Check if this is first transaction date or account creation date (could be different)
- **Alternative**: Use `CustomerFirstSVCSalesTransactionEverDate` or calculate from transactions

**A5: Training Data Timeframe**
- **Assumption**: Last year's data (approximately 12 months: Jul 2025 - Jun 2026) for training
- **Rationale**: Business is changing rapidly; older data is less relevant
- **Decision**: What specific as-of dates to use for training snapshots?
- **Recommendation**: Monthly snapshots (12 snapshots across the year)

### Questions for Stakeholder (If Data Doesn't Answer)

**Q1**: If Customer360 doesn't have exact 90-day metrics, is it acceptable to calculate from Transactions table (slower but accurate)?

**Q2**: Should "Declining" customers who drop into bottom value tier be classified as "Lapsing" instead, or remain "Declining"?

**Q3**: For "New & Reactivated" segment - should brand-new customers be separated from reactivated customers in reporting, or combined?

---

## 4. Data Assessment and Source-to-Feature Mapping

### Primary Data Sources

**Customer360 Table**: `edap_pub_customer.customer360_behavior_snapshot_restricted`
- Grain: One row per customer per day
- Updated: Daily
- Use: Pre-calculated summary metrics (when available)

**Transactions Table**: `edap_pub_customersales.customer_sales_transaction360_line_item`
- Grain: One row per line item per transaction
- Use: Calculate exact 90-day windows, product categories, channel usage
- **Required Filters** (US MSR Loyalty Members only):
  - `loyaltyProgramName = 'MSR_USA'`
  - `IsLoyaltyMemberInd = 1`
  - `VoidFlag = 'N'` (exclude voided transactions)
  - `StoreCountryCode = 'US'`
  - `AccountID IS NOT NULL`
  - `CustomerTransactionInd = 1`
- **Partition**: Filter by `BusinessDate` partition for performance

### Feature Calculation Strategy

| Feature | Calculation Method | Data Source | Fields Used |
|---------|-------------------|-------------|-------------|
| **Recency** (days since last purchase) | `AsOfDate - MAX(TransactionDate)` within customer | Transactions preferred OR Customer360 | `BusinessDate` (Transactions) OR `CustomerLastAccruableSalesTransactionDate` (C360) |
| **Frequency** (# transactions last 90 days) | `COUNT(DISTINCT SalesTransactionID)` where `BusinessDate BETWEEN AsOfDate-90 AND AsOfDate` | Transactions OR approximate from C360 | `BusinessDate`, `SalesTransactionID` OR approximate from 30d+56d fields |
| **Monetary (AOV)** (avg order value last 90 days) | `SUM(NetDiscountedSalesRevenueAmount) / COUNT(DISTINCT SalesTransactionID)` for 90-day window | Transactions preferred | `NetDiscountedSalesRevenueAmount`, `BusinessDate` |
| **Product Diversity** (unique categories / transactions) | `COUNT(DISTINCT ProductCategory) / COUNT(DISTINCT SalesTransactionID)` for freq > threshold | Transactions | Product category field (TBD - may need to derive from item descriptions) |
| **Channel Diversity** (unique channels / transactions) | `COUNT(DISTINCT Channel) / COUNT(DISTINCT SalesTransactionID)` for freq > threshold | Transactions | `CustomerOrderChannelName` |
| **Frequency Trend** (change weeks 1-8 vs 9-16) | `(Freq weeks 1-8) - (Freq weeks 9-16)` | Transactions OR use C360 8-week fields | Calculate from `BusinessDate` windows |
| **Spend Trend** (change weeks 1-8 vs 9-16) | `(Spend weeks 1-8) - (Spend weeks 9-16)` | Transactions | Calculate from `NetDiscountedSalesRevenueAmount` and `BusinessDate` |
| **Tenure** (days since first purchase) | `AsOfDate - MIN(FirstTransactionDate)` per customer | Customer360 preferred | `CustomerAccountCreateDate` or `CustomerFirstSVCSalesTransactionEverDate` |
| **Has Prior History** (for reactivation detection) | `EXISTS(Transaction WHERE BusinessDate < AsOfDate-90)` | Transactions | `BusinessDate` |

### Recommended Approach

**Phase 1 (MVP)**: Calculate all features from Transactions table for accuracy
- Exact 90-day windows
- Precise 8-week trend calculations
- Accurate product/channel diversity

**Phase 2 (Optimization)**: Migrate to Customer360 where possible after validating accuracy
- Faster execution
- Leverage pre-calculated metrics

### Data Quality Checks Required

1. **Loyalty Program Scope**: Filter to MSR_USA loyalty members only (US market)
   - `loyaltyProgramName = 'MSR_USA'`
   - `IsLoyaltyMemberInd = 1`
   - `StoreCountryCode = 'US'`
2. **Valid Transactions**: Exclude voided and non-customer transactions
   - `VoidFlag = 'N'`
   - `CustomerTransactionInd = 1`
3. **Completeness**: Ensure `AccountID` exists in both tables for joins
4. **Valid Dates**: Filter out transactions where `BusinessDate` is null or future-dated
5. **Valid Revenue**: Exclude $0 or negative revenue transactions
6. **Channel Values**: Validate `CustomerOrderChannelName` contains only expected values (Cafe, MOP, OTW)

---

## 5. Proposed Segmentation Methodology and Rationale

### Design Philosophy: Value-First Hierarchy

The segmentation uses a **hierarchical decision approach** where:

1. **Foundation**: Current value (RFM + behavioral engagement) establishes base tier
2. **Refinement**: Lifecycle trends and patterns distinguish segments within/across tiers
3. **Prediction**: All thresholds optimized via supervised learning to predict future 90-day value

This differs from traditional clustering approaches by being:
- **Supervised** (optimized for prediction) not unsupervised (pattern discovery)
- **Rule-based** (interpretable business logic) not black-box
- **Hierarchical** (clear precedence rules) not simultaneous evaluation

### Why Supervised Decision Tree?

**Rationale**: The instructions require both simplicity (business rules) AND predictive power (future value). A decision tree bridges this gap:

**Advantages:**
- Automatically finds optimal split points in data (no arbitrary percentiles)
- Optimizes for future value prediction (supervised on 90-day forward revenue)
- Produces interpretable rules (IF frequency > X AND AOV > Y THEN segment Z)
- Handles interactions naturally (e.g., frequency matters more for high AOV customers)
- Avoids seasonal bias when trained on full year

**How It Works:**
1. Train on 12 months of historical customer snapshots
2. For each snapshot, features = customer's 90-day behavior
3. Target = customer's ACTUAL next 90-day spend
4. Tree finds splits that best separate high-future-value from low-future-value
5. Extract threshold values from tree (e.g., "Frequency > 12 visits")
6. Convert tree splits into the 6-segment business rules

### Hierarchy of Segment Assignment

**Priority Order** (evaluated sequentially, first match wins):

```
1. IF Recency > 90 days
   → UNENGAGED (hard rule, highest priority)

2. ELSE IF Tenure < 90 days OR (HasPriorHistory=True AND was inactive days 91-180)
   → NEW & REACTIVATED (lifecycle override)

3. ELSE IF (FrequencyTrend < DECLINING_THRESHOLD OR SpendTrend < DECLINING_THRESHOLD)
       AND CurrentValue >= MEDIUM_TIER
   → DECLINING (negative trend in medium/high value customers)

4. ELSE IF Frequency < LAPSING_FREQ_THRESHOLD
       AND FrequencyTrend < 0
       AND CurrentValue < MEDIUM_TIER
   → LAPSING (low value + declining → at risk)

5. ELSE IF Frequency >= HIGH_FREQ_THRESHOLD
       AND AOV >= HIGH_AOV_THRESHOLD
       AND (ProductDiversity >= HIGH_DIV OR ChannelDiversity >= HIGH_DIV)
   → MOST VALUABLE (high value + high engagement)

6. ELSE
   → STABLE (active customers not fitting other categories)
```

**Rationale for Priority Order:**

1. **Unengaged first**: Hard 90-day rule is non-negotiable
2. **New/Reactivated second**: Lifecycle stage overrides current value tier (new high-spenders are still "new")
3. **Declining third**: Identifies valuable customers at risk before they fall too far
4. **Lapsing fourth**: Catches low-value customers on downward trend (includes single-transaction old customers)
5. **Most Valuable fifth**: Positive identification of top tier
6. **Stable sixth**: Active customers with consistent engagement (minimum 3 visits)
7. **Lapsing (fallback)**: Remaining active customers with insufficient frequency to be "Stable"

---

## 6. Feature Definitions

### 90-Day Base Features (Current State)

#### **Feature 1: Recency**
- **Definition**: Days since last purchase within 90-day lookback window
- **Calculation**: `AsOfDate - MAX(TransactionDate WHERE TransactionDate >= AsOfDate-90)`
- **Interpretation**: Lower recency = more recent engagement = better
- **Special Case**: If no transactions in 90 days, Recency > 90 → Unengaged
- **Data Source**: `BusinessDate` from Transactions table
- **Threshold**: Hard cutoff at 90 days for Unengaged

#### **Feature 2: Frequency**
- **Definition**: Number of distinct transactions in last 90 days
- **Calculation**: `COUNT(DISTINCT SalesTransactionID WHERE BusinessDate BETWEEN AsOfDate-90 AND AsOfDate)`
- **Interpretation**: Higher frequency = more consistent customer = more valuable
- **Data Source**: Transactions table
- **Thresholds** (from decision tree):
  - `HIGH_FREQ_THRESHOLD`: TBD from tree (e.g., >= 15 transactions)
  - `LAPSING_FREQ_THRESHOLD`: TBD from tree (e.g., < 3 transactions)

#### **Feature 3: Monetary (Average Order Value - AOV)**
- **Definition**: Average spend per transaction in last 90 days
- **Calculation**: `SUM(NetDiscountedSalesRevenueAmount) / COUNT(DISTINCT SalesTransactionID)` for 90-day window
- **Interpretation**: Higher AOV = higher value per visit
- **Data Source**: `NetDiscountedSalesRevenueAmount` from Transactions
- **Note**: Separates "how much per visit" from "how often they visit"
- **Thresholds** (from decision tree):
  - `HIGH_AOV_THRESHOLD`: TBD from tree (e.g., >= $10.50)

#### **Feature 4: Product Diversity Score**
- **Definition**: Ratio of unique product categories to total transactions
- **Calculation**: `COUNT(DISTINCT ProductCategory) / COUNT(DISTINCT SalesTransactionID)` for customers with Frequency > 5
- **Range**: 0.33 (always single category) to 1.0 (uses all 3 categories every visit)
- **Categories**: Beverage, Food, Modifiers
- **Interpretation**: Higher diversity = explores menu, not single-item buyer
- **Minimum Frequency Filter**: Only meaningful when Frequency >= 5 transactions
- **Threshold** (from decision tree):
  - `HIGH_DIV_THRESHOLD`: TBD (e.g., >= 0.7)

#### **Feature 5: Channel Diversity Score**
- **Definition**: Ratio of unique channels used to total transactions
- **Calculation**: `COUNT(DISTINCT Channel) / COUNT(DISTINCT SalesTransactionID)` for customers with Frequency > 5
- **Range**: 0.33 (single channel) to 1.0 (uses all channels equally)
- **Channels**: MOP (Mobile Order & Pay), OTW (Out-The-Window/Drive-through), Cafe
- **Interpretation**: Higher diversity = uses multiple interaction modes
- **Minimum Frequency Filter**: Only meaningful when Frequency >= 5 transactions
- **Threshold** (from decision tree):
  - `HIGH_DIV_THRESHOLD`: TBD (e.g., >= 0.6)

### 8-Week Trend Features (Lifecycle Detection)

#### **Feature 6: Frequency Trend**
- **Definition**: Change in transaction frequency between recent 8 weeks vs previous 8 weeks
- **Calculation**:
  ```
  Freq_Recent = COUNT(DISTINCT SalesTransactionID WHERE BusinessDate BETWEEN AsOfDate-56 AND AsOfDate)
  Freq_Prior = COUNT(DISTINCT SalesTransactionID WHERE BusinessDate BETWEEN AsOfDate-112 AND AsOfDate-57)
  FrequencyTrend = Freq_Recent - Freq_Prior
  ```
- **Interpretation**:
  - Positive = growing customer (more visits recently)
  - Negative = declining customer (fewer visits recently)
  - Zero = stable
- **Thresholds** (from decision tree):
  - `DECLINING_FREQ_THRESHOLD`: TBD (e.g., <= -2 visits)
  - Note: May use percentage change instead of absolute if tree suggests

#### **Feature 7: Spend Trend**
- **Definition**: Change in total spend between recent 8 weeks vs previous 8 weeks
- **Calculation**:
  ```
  Spend_Recent = SUM(NetDiscountedSalesRevenueAmount WHERE BusinessDate BETWEEN AsOfDate-56 AND AsOfDate)
  Spend_Prior = SUM(NetDiscountedSalesRevenueAmount WHERE BusinessDate BETWEEN AsOfDate-112 AND AsOfDate-57)
  SpendTrend = Spend_Recent - Spend_Prior
  ```
- **Interpretation**: Similar to Frequency Trend but for spend
- **Thresholds** (from decision tree):
  - `DECLINING_SPEND_THRESHOLD`: TBD (e.g., <= -$20 or -20% relative)

### Supporting Features (for segment assignment logic)

#### **Feature 8: Tenure**
- **Definition**: Days since customer's first purchase ever
- **Calculation**: `AsOfDate - CustomerAccountCreateDate` or `MIN(BusinessDate)` from transactions
- **Use**: Distinguish "New" (tenure < 90 days) from other segments
- **Threshold**: Hard cutoff at 90 days

#### **Feature 9: Has Prior History**
- **Definition**: Boolean - did customer have any purchases before the 90-day window?
- **Calculation**: `EXISTS(SELECT 1 FROM Transactions WHERE BusinessDate < AsOfDate-90 AND CustomerID = X)`
- **Use**: Distinguish "Reactivated" (has prior history + currently active) from "New"
- **Threshold**: Binary (True/False)

---

## 7. Segment Assignment Logic

### Configurable Thresholds (to be determined from decision tree)

These will be set in the notebook configuration section and can be adjusted during calibration:

```python
# ===== CONFIGURATION SECTION =====

# Hard Rules
UNENGAGED_RECENCY_DAYS = 90  # Fixed requirement
NEW_TENURE_DAYS = 90  # Fixed requirement

# Value Thresholds (from decision tree)
HIGH_FREQ_THRESHOLD = None  # TBD from tree, e.g., 15
HIGH_AOV_THRESHOLD = None  # TBD from tree, e.g., 10.50
HIGH_DIV_THRESHOLD = None  # TBD from tree, e.g., 0.70

# Lapsing Thresholds
LAPSING_FREQ_THRESHOLD = None  # TBD from tree, e.g., 3
MEDIUM_TIER_THRESHOLD = None  # TBD - distinguishes medium from low value

# Trend Thresholds (for Declining detection)
DECLINING_FREQ_THRESHOLD = None  # TBD from tree, e.g., -2
DECLINING_SPEND_THRESHOLD = None  # TBD from tree, e.g., -20

# Minimum Frequency Thresholds
MIN_FREQ_FOR_DIVERSITY = 5  # Don't calculate diversity for very low frequency
MIN_STABLE_FREQUENCY = 3  # Minimum visits to qualify as "Stable" (otherwise → Lapsing)
```

### Segment Assignment Pseudocode

```python
def assign_segment(customer):
    """
    Assign customer to one of 6 segments based on hierarchical rules.
    Priority order matters - first match wins.
    """

    # Calculate all features first
    recency = customer.recency
    frequency = customer.frequency_90d
    aov = customer.aov_90d
    product_div = customer.product_diversity if frequency >= MIN_FREQ_FOR_DIVERSITY else 0
    channel_div = customer.channel_diversity if frequency >= MIN_FREQ_FOR_DIVERSITY else 0
    freq_trend = customer.frequency_trend_8wk
    spend_trend = customer.spend_trend_8wk
    tenure = customer.tenure_days
    has_prior = customer.has_prior_history

    # 1. UNENGAGED (highest priority - hard rule)
    if recency > UNENGAGED_RECENCY_DAYS or frequency == 0:
        return "Unengaged"

    # 2. NEW & REACTIVATED (lifecycle override)
    if tenure < NEW_TENURE_DAYS:
        return "New & Reactivated"  # New customer

    if has_prior and customer.was_inactive_prior_window:
        return "New & Reactivated"  # Reactivated customer

    # Calculate current value tier for downstream logic
    is_high_value = (frequency >= HIGH_FREQ_THRESHOLD and
                     aov >= HIGH_AOV_THRESHOLD)
    is_medium_value = frequency >= MEDIUM_TIER_THRESHOLD  # TBD exact threshold

    # 3. DECLINING (negative trend in medium/high value)
    if (freq_trend <= DECLINING_FREQ_THRESHOLD or
        spend_trend <= DECLINING_SPEND_THRESHOLD):
        if is_medium_value or is_high_value:
            return "Declining"

    # 4. LAPSING (low value + declining)
    if frequency < LAPSING_FREQ_THRESHOLD and freq_trend < 0:
        return "Lapsing"

    # 5. MOST VALUABLE (high value + high engagement)
    if is_high_value and (product_div >= HIGH_DIV_THRESHOLD or
                          channel_div >= HIGH_DIV_THRESHOLD):
        return "Most Valuable"

    # 6. STABLE (active customers with sufficient frequency)
    if frequency >= MIN_STABLE_FREQUENCY:
        return "Stable"

    # 7. LAPSING (low frequency, not new, minimal engagement)
    # Catches single-transaction old customers and barely-engaged customers
    return "Lapsing"
```

### Decision Tree Training Approach

**Training Data Preparation:**
```python
# For each month in training period (12 months: Jul 2025 - Jun 2026)
for month in training_months:
    as_of_date = last_day_of_month(month)

    # Calculate features for each customer as of that date
    features = calculate_features(as_of_date, lookback_90_days)

    # Calculate target: actual spend in NEXT 90 days
    target = calculate_actual_spend(as_of_date + 1, as_of_date + 90)

    training_data.append({
        'customer_id': customer_id,
        'as_of_date': as_of_date,
        'frequency_90d': features.frequency,
        'aov_90d': features.aov,
        'product_diversity': features.product_div,
        'channel_diversity': features.channel_div,
        'frequency_trend': features.freq_trend,
        'spend_trend': features.spend_trend,
        'tenure': features.tenure,
        'target_next_90d_spend': target
    })
```

**Tree Training:**
```python
from sklearn.tree import DecisionTreeRegressor
import matplotlib.pyplot as plt

# Train decision tree
tree = DecisionTreeRegressor(
    max_depth=5,  # Keep interpretable
    min_samples_split=1000,  # Ensure robust splits
    min_samples_leaf=500  # Prevent tiny segments
)

X = training_data[['frequency_90d', 'aov_90d', 'product_diversity',
                   'channel_diversity', 'frequency_trend', 'spend_trend']]
y = training_data['target_next_90d_spend']

tree.fit(X, y)

# Extract thresholds from tree splits
# (Manual inspection of tree structure to extract values like "frequency > 12.5")
# These become the configurable thresholds

# Visualize tree
plot_tree(tree, feature_names=X.columns, filled=True)
```

**Threshold Extraction:**
- Inspect tree structure visually
- Identify split points (e.g., "freq_90d <= 3.5" at root node)
- Round to business-friendly values (3.5 → 3 or 4)
- Set as initial configuration values
- Allow calibration adjustment afterward

---

## 8. Notebook Architecture

### Notebook: `customer_segmentation_6states.ipynb`

**Purpose**: Single, self-contained notebook for training, threshold extraction, segment assignment, and validation

**Cell Structure** (modular, one task per cell):

#### **Block 1: Setup & Configuration** (Markdown + Code)

**Cell 1.1 - Markdown: Introduction**
```markdown
# Starbucks 6-Segment Customer Classification
## Purpose
This notebook segments customers into 6 states based on predicted future value:
1. Most Valuable
2. Stable
3. New & Reactivated
4. Declining
5. Lapsing
6. Unengaged

## Methodology
- Uses supervised decision tree to optimize for future 90-day spend
- Features: RFM metrics + Product/Channel diversity + 8-week trends
- Value-first hierarchy with lifecycle overlays
```

**Cell 1.2 - Code: Configuration**
```python
# ===== CONFIGURATION PARAMETERS =====

# Execution Mode
MODE = "TRAINING"  # or "PRODUCTION"
AS_OF_DATE = "2026-07-23"  # Segmentation snapshot date

# Data Sources
CUSTOMER360_TABLE = "edap_pub_customer.customer360_behavior_snapshot_restricted"
TRANSACTIONS_TABLE = "edap_pub_customersales.customer_sales_transaction360_line_item"

# Time Windows
LOOKBACK_DAYS = 90
TREND_WINDOW_WEEKS = 8
PREDICTION_WINDOW_DAYS = 90

# Segment Thresholds (INITIAL - adjust after training)
UNENGAGED_RECENCY_DAYS = 90  # Hard rule
NEW_TENURE_DAYS = 90  # Hard rule

# Value Thresholds (to be set from tree)
HIGH_FREQ_THRESHOLD = 15  # Initial guess
HIGH_AOV_THRESHOLD = 10.50  # Initial guess
HIGH_DIV_THRESHOLD = 0.70  # Initial guess
LAPSING_FREQ_THRESHOLD = 3
MEDIUM_TIER_THRESHOLD = 8
DECLINING_FREQ_THRESHOLD = -2
DECLINING_SPEND_THRESHOLD = -20
MIN_FREQ_FOR_DIVERSITY = 5
MIN_STABLE_FREQUENCY = 3  # Minimum visits to qualify as "Stable"

# Training Parameters (if MODE = "TRAINING")
# Use last year's data only - business changing rapidly
TRAINING_START_DATE = "2025-07-01"  # Approximately 1 year back
TRAINING_END_DATE = "2026-06-30"
TRAINING_FREQUENCY = "monthly"  # Monthly snapshots
TREE_MAX_DEPTH = 5
TREE_MIN_SAMPLES_LEAF = 500

# Output
OUTPUT_TABLE = "customer_segmentation_6states_output"
```

**Cell 1.3 - Code: Import Libraries**
```python
from pyspark.sql import functions as F, Window
from pyspark.sql.types import *
from datetime import datetime, timedelta
import matplotlib.pyplot as plt
import seaborn as sns

# If training mode
if MODE == "TRAINING":
    from sklearn.tree import DecisionTreeRegressor, plot_tree
    from sklearn.metrics import r2_score, mean_absolute_error
    import pandas as pd
    import numpy as np
```

#### **Block 2: Data Loading & Quality Checks**

**Cell 2.1 - Markdown: Data Loading**
```markdown
## Data Loading & Quality Checks
Load source tables and apply data quality filters
```

**Cell 2.2 - Code: Load Transactions**
```python
# Load transactions with quality filters
# NOTE: Filter by BusinessDate partition first for performance
transactions = spark.table(TRANSACTIONS_TABLE) \
    .filter(F.col("BusinessDate").isNotNull()) \
    .filter(F.col("BusinessDate") <= AS_OF_DATE) \
    .filter(F.col("loyaltyProgramName") == "MSR_USA") \
    .filter(F.col("IsLoyaltyMemberInd") == 1) \
    .filter(F.col("VoidFlag") == "N") \
    .filter(F.col("StoreCountryCode") == "US") \
    .filter(F.col("AccountID").isNotNull()) \
    .filter(F.col("CustomerTransactionInd") == 1) \
    .filter(F.col("NetDiscountedSalesRevenueAmount") > 0) \
    .select(
        "AccountID",
        "BusinessDate",
        "SalesTransactionID",
        "NetDiscountedSalesRevenueAmount",
        "CustomerOrderChannelName"
        # Add product category field when identified
    )

print(f"✓ Loaded {transactions.count():,} transaction line items")
print(f"✓ Date range: {transactions.agg(F.min('BusinessDate')).collect()[0][0]} to {transactions.agg(F.max('BusinessDate')).collect()[0][0]}")
```

**Cell 2.3 - Code: Aggregate to Transaction Level**
```python
# Aggregate line items to transaction level
transactions_agg = transactions.groupBy("AccountID", "BusinessDate", "SalesTransactionID", "CustomerOrderChannelName") \
    .agg(
        F.sum("NetDiscountedSalesRevenueAmount").alias("TransactionAmount"),
        F.countDistinct("ProductCategory").alias("UniqueCategories")  # When product category available
    )

print(f"✓ Aggregated to {transactions_agg.count():,} transactions")
```

**Cell 2.4 - Code: Data Quality Validation**
```python
# Data quality checks
quality_checks = {
    "Null AccountIDs": transactions.filter(F.col("AccountID").isNull()).count(),
    "Null BusinessDates": transactions.filter(F.col("BusinessDate").isNull()).count(),
    "Negative Amounts": transactions.filter(F.col("NetDiscountedSalesRevenueAmount") < 0).count(),
    "Future Dates": transactions.filter(F.col("BusinessDate") > AS_OF_DATE).count()
}

print("Data Quality Checks:")
for check, count in quality_checks.items():
    status = "✓ PASS" if count == 0 else "✗ FAIL"
    print(f"  {status}: {check} = {count}")
```

#### **Block 3: Feature Engineering**

**Cell 3.1 - Markdown: Feature Engineering**
```markdown
## Feature Engineering
Calculate 90-day RFM metrics, diversity scores, and 8-week trends
```

**Cell 3.2 - Code: Calculate 90-Day Features**
```python
from pyspark.sql import Window

# Define date windows
window_start_90d = F.date_sub(F.lit(AS_OF_DATE), LOOKBACK_DAYS)

# Filter to 90-day window
transactions_90d = transactions_agg.filter(
    F.col("BusinessDate").between(window_start_90d, F.lit(AS_OF_DATE))
)

# Calculate RFM metrics
rfm_features = transactions_90d.groupBy("AccountID").agg(
    # Recency: days since last transaction
    F.datediff(F.lit(AS_OF_DATE), F.max("BusinessDate")).alias("recency"),

    # Frequency: number of transactions
    F.count("*").alias("frequency_90d"),

    # Monetary: average order value
    (F.sum("TransactionAmount") / F.count("*")).alias("aov_90d"),

    # Total spend (for validation)
    F.sum("TransactionAmount").alias("total_spend_90d"),

    # Channel diversity (when >= MIN_FREQ_FOR_DIVERSITY)
    (F.countDistinct("CustomerOrderChannelName") / F.count("*")).alias("channel_diversity_raw"),

    # Product diversity (when >= MIN_FREQ_FOR_DIVERSITY)
    (F.sum("UniqueCategories") / F.count("*")).alias("product_diversity_raw")
)

# Apply diversity minimum frequency filter
rfm_features = rfm_features.withColumn(
    "channel_diversity",
    F.when(F.col("frequency_90d") >= MIN_FREQ_FOR_DIVERSITY, F.col("channel_diversity_raw")).otherwise(0)
).withColumn(
    "product_diversity",
    F.when(F.col("frequency_90d") >= MIN_FREQ_FOR_DIVERSITY, F.col("product_diversity_raw")).otherwise(0)
).drop("channel_diversity_raw", "product_diversity_raw")

print(f"✓ Calculated RFM features for {rfm_features.count():,} customers")
rfm_features.describe().show()
```

**Cell 3.3 - Code: Calculate 8-Week Trend Features**
```python
# Define 8-week windows
recent_8wk_start = F.date_sub(F.lit(AS_OF_DATE), TREND_WINDOW_WEEKS * 7)
recent_8wk_end = F.lit(AS_OF_DATE)
prior_8wk_start = F.date_sub(F.lit(AS_OF_DATE), TREND_WINDOW_WEEKS * 7 * 2)
prior_8wk_end = F.date_sub(F.lit(AS_OF_DATE), TREND_WINDOW_WEEKS * 7 + 1)

# Recent 8 weeks
recent_8wk = transactions_agg.filter(
    F.col("BusinessDate").between(recent_8wk_start, recent_8wk_end)
).groupBy("AccountID").agg(
    F.count("*").alias("freq_recent_8wk"),
    F.sum("TransactionAmount").alias("spend_recent_8wk")
)

# Prior 8 weeks
prior_8wk = transactions_agg.filter(
    F.col("BusinessDate").between(prior_8wk_start, prior_8wk_end)
).groupBy("AccountID").agg(
    F.count("*").alias("freq_prior_8wk"),
    F.sum("TransactionAmount").alias("spend_prior_8wk")
)

# Calculate trends
trend_features = recent_8wk.join(prior_8wk, "AccountID", "full_outer").fillna(0).withColumn(
    "frequency_trend",
    F.col("freq_recent_8wk") - F.col("freq_prior_8wk")
).withColumn(
    "spend_trend",
    F.col("spend_recent_8wk") - F.col("spend_prior_8wk")
).select("AccountID", "frequency_trend", "spend_trend")

print(f"✓ Calculated trend features for {trend_features.count():,} customers")
```

**Cell 3.4 - Code: Calculate Tenure & Prior History**
```python
# Tenure: days since first transaction
tenure = transactions.groupBy("AccountID").agg(
    F.min("BusinessDate").alias("first_transaction_date")
).withColumn(
    "tenure_days",
    F.datediff(F.lit(AS_OF_DATE), F.col("first_transaction_date"))
)

# Has prior history (any transaction > 90 days ago)
has_prior = transactions.filter(
    F.col("BusinessDate") < window_start_90d
).select("AccountID").distinct().withColumn("has_prior_history", F.lit(True))

print(f"✓ Calculated tenure for {tenure.count():,} customers")
print(f"✓ {has_prior.count():,} customers have prior history (> 90 days ago)")
```

**Cell 3.5 - Code: Join All Features**
```python
# Join all features into single customer feature table
customer_features = rfm_features \
    .join(trend_features, "AccountID", "left") \
    .join(tenure, "AccountID", "left") \
    .join(has_prior, "AccountID", "left") \
    .fillna({"frequency_trend": 0, "spend_trend": 0, "has_prior_history": False})

# Replace null recency with 999 (indicates no transactions in 90 days)
customer_features = customer_features.fillna({"recency": 999, "frequency_90d": 0})

print(f"✓ Final feature table: {customer_features.count():,} customers")
customer_features.show(10)
```

#### **Block 4: Training (Optional - Run Only in Training Mode)**

**Cell 4.1 - Markdown: Training Section**
```markdown
## Decision Tree Training (Optional)
**Run this section only when MODE = "TRAINING"**

This section trains a supervised decision tree to find optimal thresholds for segment assignment.
Skip to Block 5 if using pre-configured thresholds.
```

**Cell 4.2 - Code: Prepare Training Data (Training Mode Only)**
```python
if MODE == "TRAINING":
    # Generate monthly snapshots across training period
    # Using last year's data only - business is changing rapidly
    training_data = []

    for month_offset in range(12):  # 12 monthly snapshots
        snapshot_date = (datetime.strptime(TRAINING_START_DATE, "%Y-%m-%d") +
                        timedelta(days=30*month_offset)).strftime("%Y-%m-%d")

        # Calculate features as of snapshot date (reuse feature engineering logic)
        # Calculate target: actual spend in next 90 days
        # Append to training_data

        print(f"  Processing snapshot: {snapshot_date}")

    # Convert to pandas for sklearn
    train_df = pd.DataFrame(training_data)

    print(f"✓ Training dataset: {len(train_df)} customer-month snapshots")
else:
    print("⊘ Skipping training section (MODE != 'TRAINING')")
```

**Cell 4.3 - Code: Train Decision Tree (Training Mode Only)**
```python
if MODE == "TRAINING":
    # Prepare features and target
    X = train_df[['frequency_90d', 'aov_90d', 'product_diversity',
                  'channel_diversity', 'frequency_trend', 'spend_trend']]
    y = train_df['target_next_90d_spend']

    # Train tree
    tree = DecisionTreeRegressor(
        max_depth=TREE_MAX_DEPTH,
        min_samples_leaf=TREE_MIN_SAMPLES_LEAF,
        random_state=42
    )
    tree.fit(X, y)

    # Evaluate
    y_pred = tree.predict(X)
    r2 = r2_score(y, y_pred)
    mae = mean_absolute_error(y, y_pred)

    print(f"✓ Tree R²: {r2:.3f}")
    print(f"✓ Tree MAE: ${mae:.2f}")

    # Visualize tree
    plt.figure(figsize=(20, 10))
    plot_tree(tree, feature_names=X.columns, filled=True, rounded=True, fontsize=10)
    plt.title("Decision Tree for 90-Day Future Value Prediction")
    plt.show()

    # Extract thresholds (manual inspection + code extraction)
    print("\n📊 Inspect tree structure above to extract thresholds")
    print("   Update configuration section with extracted values")
```

#### **Block 5: Segment Assignment**

**Cell 5.1 - Markdown: Segment Assignment**
```markdown
## Segment Assignment
Apply hierarchical rules to assign each customer to one segment
```

**Cell 5.2 - Code: Define Segment Assignment UDF**
```python
from pyspark.sql.functions import udf
from pyspark.sql.types import StringType

def assign_segment_udf(recency, frequency, aov, product_div, channel_div,
                       freq_trend, spend_trend, tenure, has_prior):
    """
    Hierarchical segment assignment logic.
    Priority order: Unengaged → New/Reactivated → Declining → Lapsing → Most Valuable → Stable
    """
    # 1. UNENGAGED
    if recency > UNENGAGED_RECENCY_DAYS or frequency == 0:
        return "Unengaged"

    # 2. NEW & REACTIVATED
    if tenure < NEW_TENURE_DAYS:
        return "New & Reactivated"

    # Note: "was_inactive_prior_window" requires additional logic - simplified here
    # Full implementation: check if customer had 0 transactions in days 91-180

    # 3. DECLINING
    is_medium_or_high_value = frequency >= MEDIUM_TIER_THRESHOLD
    is_declining = (freq_trend <= DECLINING_FREQ_THRESHOLD or
                   spend_trend <= DECLINING_SPEND_THRESHOLD)
    if is_declining and is_medium_or_high_value:
        return "Declining"

    # 4. LAPSING
    if frequency < LAPSING_FREQ_THRESHOLD and freq_trend < 0:
        return "Lapsing"

    # 5. MOST VALUABLE
    is_high_value = (frequency >= HIGH_FREQ_THRESHOLD and aov >= HIGH_AOV_THRESHOLD)
    is_high_engagement = (product_div >= HIGH_DIV_THRESHOLD or
                         channel_div >= HIGH_DIV_THRESHOLD)
    if is_high_value and is_high_engagement:
        return "Most Valuable"

    # 6. STABLE (sufficient frequency)
    if frequency >= MIN_STABLE_FREQUENCY:
        return "Stable"

    # 7. LAPSING (fallback - low frequency, minimal engagement)
    return "Lapsing"

# Register UDF
assign_segment = udf(assign_segment_udf, StringType())
```

**Cell 5.3 - Code: Apply Segment Assignment**
```python
# Apply segment assignment to all customers
customer_segments = customer_features.withColumn(
    "segment",
    assign_segment(
        F.col("recency"),
        F.col("frequency_90d"),
        F.col("aov_90d"),
        F.col("product_diversity"),
        F.col("channel_diversity"),
        F.col("frequency_trend"),
        F.col("spend_trend"),
        F.col("tenure_days"),
        F.col("has_prior_history")
    )
).withColumn("as_of_date", F.lit(AS_OF_DATE))

print(f"✓ Assigned segments to {customer_segments.count():,} customers")
customer_segments.groupBy("segment").count().orderBy("count", ascending=False).show()
```

#### **Block 6: Validation & Profiling**

**Cell 6.1 - Markdown: Validation**
```markdown
## Validation & Quality Checks
Verify segmentation meets business requirements
```

**Cell 6.2 - Code: Completeness Validation**
```python
print("=" * 60)
print("VALIDATION CHECKS")
print("=" * 60)

# Check 1: Every customer assigned exactly once
total_customers = customer_features.count()
total_assigned = customer_segments.count()
assert total_customers == total_assigned, f"❌ Mismatch: {total_customers} customers but {total_assigned} assignments"
print(f"✓ Check 1: All {total_customers:,} customers assigned to exactly one segment")

# Check 2: No null segments
null_segments = customer_segments.filter(F.col("segment").isNull()).count()
assert null_segments == 0, f"❌ Found {null_segments} customers with null segment"
print(f"✓ Check 2: No null segments")

# Check 3: All Unengaged customers have recency > 90
unengaged_with_low_recency = customer_segments.filter(
    (F.col("segment") == "Unengaged") & (F.col("recency") <= UNENGAGED_RECENCY_DAYS) & (F.col("frequency_90d") > 0)
).count()
assert unengaged_with_low_recency == 0, f"❌ {unengaged_with_low_recency} Unengaged customers with recency <= 90"
print(f"✓ Check 3: All Unengaged customers meet 90-day rule")

# Check 4: All New customers have tenure < 90
new_with_high_tenure = customer_segments.filter(
    (F.col("segment") == "New & Reactivated") & (F.col("tenure_days") >= NEW_TENURE_DAYS) & (~F.col("has_prior_history"))
).count()
assert new_with_high_tenure == 0, f"❌ {new_with_high_tenure} New customers with tenure >= 90"
print(f"✓ Check 4: New customers meet tenure requirement")

print("\n✓ All validation checks passed!")
```

**Cell 6.3 - Code: Distribution Validation**
```python
# Segment size distribution
segment_distribution = customer_segments.groupBy("segment").agg(
    F.count("*").alias("customer_count"),
    (F.count("*") / total_customers * 100).alias("pct_customers")
).orderBy("customer_count", ascending=False)

print("\nSegment Distribution:")
segment_distribution.show()

# Check minimum size requirement (7%)
small_segments = segment_distribution.filter(F.col("pct_customers") < 7)
if small_segments.count() > 0:
    print("\n⚠️  WARNING: Following segments are below 7% minimum:")
    small_segments.show()
    print("   → Consider adjusting thresholds to increase segment size")
else:
    print("\n✓ All segments meet 7% minimum size requirement")
```

**Cell 6.4 - Code: Segment Profile Table**
```python
# Detailed segment profiling
segment_profile = customer_segments.groupBy("segment").agg(
    F.count("*").alias("customers"),
    (F.count("*") / total_customers * 100).alias("pct_customers"),
    F.sum("total_spend_90d").alias("total_revenue"),
    (F.sum("total_spend_90d") / F.sum("total_spend_90d").over(Window.partitionBy()) * 100).alias("pct_revenue"),
    (F.sum("total_spend_90d") / F.count("*")).alias("revenue_per_customer"),
    F.avg("recency").alias("avg_recency"),
    F.avg("frequency_90d").alias("avg_frequency"),
    F.avg("aov_90d").alias("avg_aov"),
    F.avg("product_diversity").alias("avg_product_diversity"),
    F.avg("channel_diversity").alias("avg_channel_diversity"),
    F.avg("frequency_trend").alias("avg_freq_trend"),
    F.avg("spend_trend").alias("avg_spend_trend")
).orderBy("revenue_per_customer", ascending=False)

print("\n" + "=" * 60)
print("SEGMENT PROFILE")
print("=" * 60)
segment_profile.show(truncate=False)

# Check value ordering
print("\n✓ Verifying segments are generally ordered by value:")
profile_pd = segment_profile.toPandas()
print(profile_pd[['segment', 'revenue_per_customer']].sort_values('revenue_per_customer', ascending=False))
```

**Cell 6.5 - Code: Visualizations**
```python
# Convert to pandas for plotting
profile_pd = segment_profile.toPandas()

fig, axes = plt.subplots(2, 2, figsize=(16, 12))

# 1. Customer distribution
axes[0, 0].bar(profile_pd['segment'], profile_pd['pct_customers'], color='steelblue')
axes[0, 0].axhline(y=7, color='red', linestyle='--', label='7% Minimum')
axes[0, 0].set_title('Customer Distribution by Segment')
axes[0, 0].set_ylabel('% of Customers')
axes[0, 0].tick_params(axis='x', rotation=45)
axes[0, 0].legend()

# 2. Revenue distribution
axes[0, 1].bar(profile_pd['segment'], profile_pd['pct_revenue'], color='green')
axes[0, 1].set_title('Revenue Distribution by Segment')
axes[0, 1].set_ylabel('% of Revenue')
axes[0, 1].tick_params(axis='x', rotation=45)

# 3. Revenue per customer
axes[1, 0].bar(profile_pd['segment'], profile_pd['revenue_per_customer'], color='coral')
axes[1, 0].set_title('Average Revenue per Customer by Segment')
axes[1, 0].set_ylabel('$ per Customer (90 days)')
axes[1, 0].tick_params(axis='x', rotation=45)

# 4. Frequency vs AOV scatter (colored by segment)
segment_sample = customer_segments.sample(0.1).toPandas()  # Sample for performance
for seg in segment_sample['segment'].unique():
    seg_data = segment_sample[segment_sample['segment'] == seg]
    axes[1, 1].scatter(seg_data['frequency_90d'], seg_data['aov_90d'], alpha=0.5, label=seg)
axes[1, 1].set_title('Frequency vs AOV by Segment')
axes[1, 1].set_xlabel('Frequency (90 days)')
axes[1, 1].set_ylabel('AOV ($)')
axes[1, 1].legend()

plt.tight_layout()
plt.show()
```

**Cell 6.6 - Code: Comparison to 3-Tier Baseline (if available)**
```python
# If existing 3-tier classification exists, cross-tabulate
# This section assumes a "customer_value_tier" table exists with High/Medium/Low

try:
    existing_tiers = spark.table("customer_value_tier_baseline").select("AccountID", "value_tier")

    comparison = customer_segments.join(existing_tiers, "AccountID", "left") \
        .groupBy("segment", "value_tier").count() \
        .orderBy("segment", "value_tier")

    print("\n" + "=" * 60)
    print("COMPARISON TO EXISTING 3-TIER SYSTEM")
    print("=" * 60)
    comparison.show(50)

except Exception as e:
    print(f"\n⊘ Existing 3-tier comparison skipped: {e}")
```

#### **Block 7: Output**

**Cell 7.1 - Markdown: Save Results**
```markdown
## Save Results
Write segmentation results to output table
```

**Cell 7.2 - Code: Write to Output Table**
```python
# Prepare output table
output_df = customer_segments.select(
    "AccountID",
    "segment",
    "as_of_date",
    "recency",
    "frequency_90d",
    "aov_90d",
    "total_spend_90d",
    "product_diversity",
    "channel_diversity",
    "frequency_trend",
    "spend_trend",
    "tenure_days"
)

# Write to table
output_df.write.mode("overwrite").saveAsTable(OUTPUT_TABLE)

print(f"✓ Saved segmentation results to {OUTPUT_TABLE}")
print(f"  Rows written: {output_df.count():,}")

# Display sample
output_df.show(20)
```

**Cell 7.3 - Code: Summary Statistics**
```python
print("\n" + "=" * 60)
print("FINAL SUMMARY")
print("=" * 60)
print(f"As-of Date: {AS_OF_DATE}")
print(f"Total Customers: {total_customers:,}")
print(f"Output Table: {OUTPUT_TABLE}")
print("\nSegment Counts:")
customer_segments.groupBy("segment").count().orderBy("segment").show()
print("\n✓ Segmentation complete!")
```

---

## 9. Validation Framework

### Automated Validation Checks (Built into Notebook)

All validations are executed automatically in Block 6 of the notebook. The following table summarizes the checks:

| Check ID | Validation | Expected Result | Action if Fails |
|----------|-----------|----------------|-----------------|
| **V1** | Every customer assigned exactly once | Count(customers) = Count(segments) | ERROR - investigate missing customers |
| **V2** | No null segments | NULL segment count = 0 | ERROR - logic error in assignment |
| **V3** | Unengaged recency rule | All Unengaged have recency > 90 | ERROR - logic error in Unengaged assignment |
| **V4** | New tenure rule | All New (non-reactivated) have tenure < 90 | ERROR - logic error in New assignment |
| **V5** | Segment size minimum | All segments >= 7% of population | WARNING - flag for threshold adjustment |
| **V6** | No tiny segments | All segments >= 2% of population | ERROR - segment too small to be useful |
| **V7** | Revenue reconciliation | SUM(segment revenue) = SUM(customer revenue) | ERROR - data loss in aggregation |
| **V8** | Value ordering | MostValuable RPU > Stable RPU > Declining RPU | WARNING - check threshold calibration |
| **V9** | Declining has negative trend | All Declining have freq_trend < 0 OR spend_trend < 0 | ERROR - logic error in Declining assignment |
| **V10** | Lapsing has low frequency | All Lapsing have frequency < threshold | ERROR - logic error in Lapsing assignment |

### Manual Review Checklist

After automated validations pass, analyst should manually review:

**Business Sense Checks:**
- [ ] Do segment sizes feel reasonable for the business?
- [ ] Does Most Valuable segment contain customers we'd recognize as top-tier?
- [ ] Are Declining customers actually showing concerning trends?
- [ ] Do New & Reactivated customers make sense (not just noise)?

**Calibration Indicators:**
- [ ] Is any segment unexpectedly large (> 40%)?
- [ ] Is any segment unexpectedly small (< 7% but not flagged)?
- [ ] Do segment profiles (avg frequency, AOV) show clear differentiation?
- [ ] Does the 3-tier comparison show sensible alignment?

**Threshold Review:**
- [ ] Do threshold values seem business-appropriate (not overly precise like 12.37)?
- [ ] Are thresholds consistent with stakeholder intuition?
- [ ] Do visualizations (scatter plots) show clear separation between segments?

---

## 10. Visualization/Output Requirements

### Required Visualizations (in Notebook)

**1. Segment Distribution Bar Chart**
- X-axis: Segment names
- Y-axis: % of customers
- Include 7% minimum threshold line
- Purpose: Verify segment sizes meet requirements

**2. Revenue Distribution Bar Chart**
- X-axis: Segment names
- Y-axis: % of total revenue
- Purpose: Show economic importance of each segment

**3. Revenue per Customer Bar Chart**
- X-axis: Segment names (sorted by RPU descending)
- Y-axis: $ revenue per customer (90-day)
- Purpose: Verify value ordering

**4. Frequency vs AOV Scatter Plot**
- X-axis: Frequency (90 days)
- Y-axis: AOV ($)
- Color: Segment
- Sample: 10% of customers (for performance)
- Purpose: Visualize segment separation in 2D value space

**5. Decision Tree Visualization** (Training Mode Only)
- Full tree structure with split points
- Feature names and threshold values labeled
- Color-coded by predicted value
- Purpose: Extract thresholds and verify tree logic

### Required Tables (in Notebook Output)

**1. Segment Profile Table**
| Column | Description |
|--------|-------------|
| segment | Segment name |
| customers | Count of customers |
| pct_customers | % of total customers |
| total_revenue | Sum of 90-day revenue |
| pct_revenue | % of total revenue |
| revenue_per_customer | Avg revenue per customer |
| avg_recency | Avg days since last purchase |
| avg_frequency | Avg # transactions |
| avg_aov | Avg order value |
| avg_product_diversity | Avg product diversity score |
| avg_channel_diversity | Avg channel diversity score |
| avg_freq_trend | Avg frequency trend (8-week) |
| avg_spend_trend | Avg spend trend (8-week) |

**2. 3-Tier Comparison Crosstab** (if baseline exists)
```
              | High Value | Medium Value | Low Value |
--------------|------------|--------------|-----------|
Most Valuable |    XX%     |     XX%      |    XX%    |
Stable        |    XX%     |     XX%      |    XX%    |
New & React.  |    XX%     |     XX%      |    XX%    |
Declining     |    XX%     |     XX%      |    XX%    |
Lapsing       |    XX%     |     XX%      |    XX%    |
Unengaged     |    XX%     |     XX%      |    XX%    |
```

### Output Data Table Schema

**Table:** `customer_segmentation_6states_output`

| Column | Type | Description |
|--------|------|-------------|
| AccountID | STRING | Customer unique identifier |
| segment | STRING | Assigned segment (one of 6) |
| as_of_date | DATE | Segmentation snapshot date |
| recency | INT | Days since last purchase |
| frequency_90d | INT | # transactions in last 90 days |
| aov_90d | DECIMAL(10,2) | Average order value (90 days) |
| total_spend_90d | DECIMAL(10,2) | Total spend (90 days) |
| product_diversity | DECIMAL(5,3) | Product diversity score |
| channel_diversity | DECIMAL(5,3) | Channel diversity score |
| frequency_trend | INT | Change in frequency (8-week) |
| spend_trend | DECIMAL(10,2) | Change in spend (8-week) |
| tenure_days | INT | Days since first purchase |

---

## 11. Execution Steps, in Exact Order

### Phase 1: Environment Setup (5 minutes)

**Step 1.1**: Create Databricks notebook
- Name: `customer_segmentation_6states`
- Cluster: Standard compute (medium size, 2-4 nodes)
- Runtime: DBR 13.0+ with ML libraries

**Step 1.2**: Copy notebook structure from Section 8
- Create all cells as specified
- Ensure markdown cells provide clear section headers

### Phase 2: Data Validation (15 minutes)

**Step 2.1**: Run Cells 2.1-2.4 (Data Loading & Quality)
- Verify tables are accessible
- Confirm data quality checks pass
- Note: Address any data quality failures before proceeding

**Step 2.2**: Inspect data distributions
- Check date ranges in transactions
- Verify customer counts match expectations
- Confirm channel and product category values

**Decision Point**: If data quality issues found, resolve before proceeding

### Phase 3: Feature Engineering (30 minutes)

**Step 3.1**: Run Cell 3.2 (90-Day Features)
- Calculate RFM metrics for all customers
- Review distribution statistics (`describe()` output)
- Verify distributions look reasonable (e.g., frequency not all zeros)

**Step 3.2**: Run Cell 3.3 (Trend Features)
- Calculate 8-week trend metrics
- Check that trends have both positive and negative values
- Verify majority of customers have trend data

**Step 3.3**: Run Cells 3.4-3.5 (Tenure & Join)
- Calculate tenure and prior history flags
- Join all features into single table
- Verify final customer count matches source data

**Decision Point**: If feature distributions look unusual (e.g., all customers have same frequency), investigate data issues

### Phase 4: Training (OPTIONAL - 1-2 hours if running)

**Step 4.1**: Set `MODE = "TRAINING"` in configuration

**Step 4.2**: Run Cells 4.2-4.3 (Training)
- Generate 12 monthly training snapshots
- Train decision tree
- Review R² and MAE metrics
  - Expected R² > 0.50 (if lower, may need more features or different approach)
- Visualize tree structure

**Step 4.3**: Extract thresholds from tree
- Manually inspect tree visualization
- Identify split points (e.g., "frequency <= 12.5")
- Round to business-friendly values
- Update configuration section with extracted values

**Example threshold extraction:**
```
Tree shows: "frequency_90d <= 12.5" at depth 1
→ Set HIGH_FREQ_THRESHOLD = 12 or 13 (round)

Tree shows: "aov_90d <= 10.23" at depth 2
→ Set HIGH_AOV_THRESHOLD = 10.00 or 10.50 (round to business-friendly)
```

**Step 4.4**: Document threshold rationale
- Add markdown cell explaining threshold choices
- Note any manual adjustments from tree values

**Decision Point**: If tree performance is poor (R² < 0.40), consider:
- Adding more features
- Using longer lookback windows
- Checking for data quality issues

### Phase 5: Segment Assignment (15 minutes)

**Step 5.1**: Set `MODE = "PRODUCTION"` (if was in training mode)

**Step 5.2**: Verify thresholds in configuration
- Ensure all thresholds are set (no `None` values)
- Review threshold values for business sense

**Step 5.3**: Run Cells 5.2-5.3 (Segment Assignment)
- Apply UDF to assign segments
- Review initial segment distribution
- Check that all 6 segments are present

**Decision Point**: If any segment is missing entirely, thresholds may be too extreme

### Phase 6: Validation & Calibration (30-60 minutes)

**Step 6.1**: Run Cell 6.2 (Completeness Validation)
- All checks must PASS
- If any check fails, fix logic error before proceeding

**Step 6.2**: Run Cell 6.3 (Distribution Validation)
- Check for segments < 7% minimum
- If violations found, note which thresholds to adjust

**Step 6.3**: Run Cell 6.4 (Segment Profile)
- Review revenue per customer ordering
- Verify Most Valuable is truly highest value
- Check that profiles make business sense

**Step 6.4**: Run Cell 6.5 (Visualizations)
- Review all charts
- Look for clear segment separation in scatter plot
- Verify no overlapping distributions

**Step 6.5**: Run Cell 6.6 (3-Tier Comparison) if available
- Check alignment with existing system
- Note any major misalignments for stakeholder discussion

**Step 6.6**: CALIBRATION LOOP (if needed)
- If validations fail or segments don't make sense:
  1. Identify which threshold(s) to adjust
  2. Update configuration section
  3. Re-run Cells 5.3 (assignment) through 6.6 (validation)
  4. Repeat until validations pass and results make sense
- Track threshold iterations in a markdown cell

**Calibration Guidelines:**
- Adjust one threshold at a time when possible
- Make small adjustments (± 10-20%) to see impact
- Prioritize fixing <7% segments first
- Don't force perfect value ordering if it breaks segment meaning

### Phase 7: Output & Documentation (15 minutes)

**Step 7.1**: Run Cells 7.2-7.3 (Save Results)
- Write to output table
- Verify row counts match input
- Check sample output looks correct

**Step 7.2**: Document final configuration
- Add markdown cell with final threshold values
- Note calibration iterations performed
- Record validation results (all pass/fail status)

**Step 7.3**: Export visualizations
- Save segment profile table as CSV for reporting
- Export charts as images if needed for presentation

**Step 7.4**: Run notebook end-to-end
- Restart kernel
- Run all cells from top to bottom
- Verify no errors and consistent results

### Phase 8: Stakeholder Review (Meeting)

**Step 8.1**: Present segment profiles to stakeholders
- Show segment distribution charts
- Explain segment definitions
- Walk through sample customers in each segment

**Step 8.2**: Gather feedback
- Do segment sizes feel right?
- Do segment descriptions match business intuition?
- Any segments need renaming or redefinition?

**Step 8.3**: Iterate if needed
- Adjust based on feedback
- Re-run calibration if major changes requested

---

## 12. Acceptance Criteria for Each Step

### Phase 2: Data Validation
✅ **Accept if:**
- All data quality checks return 0 violations
- Date range covers at least 12 months
- Customer count > 100,000 (or expected population size)
- Channel values are clean (only 3 expected channels)

❌ **Reject if:**
- >1% of transactions have null critical fields
- Date range too short to cover seasonality
- Unexpected channel or product values found

### Phase 3: Feature Engineering
✅ **Accept if:**
- All customers have at least one calculated feature (even if zero)
- Feature distributions are reasonable (not all same value)
- Recency ranges from 0 to >90 days
- Frequency has good spread (not all 1 or all 50)
- Trends have both positive and negative values

❌ **Reject if:**
- >5% of customers have NULL features
- All customers have identical values for any feature
- Obvious data errors (negative frequency, recency > 10,000 days)

### Phase 4: Training (if performed)
✅ **Accept if:**
- Decision tree R² > 0.50 on training data
- Tree depth <= 5 (interpretable)
- Can extract clear threshold values from tree
- Tree makes business sense (splits on expected features)

❌ **Reject if:**
- R² < 0.40 (poor predictive power)
- Tree is too deep (>7 levels, not interpretable)
- Tree splits on unexpected features or nonsensical thresholds

### Phase 5: Segment Assignment
✅ **Accept if:**
- All 6 segments are present (no empty segments)
- Segment distribution shows variation (not all in one segment)
- Logic runs without errors
- Execution time < 30 minutes for full population

❌ **Reject if:**
- Any segment is completely empty
- >80% of customers in single segment
- UDF throws errors
- Execution time > 2 hours (performance issue)

### Phase 6: Validation
✅ **Accept if:**
- ALL automated validation checks (V1-V10) pass
- All segments >= 7% of population (or close with plan to adjust)
- Revenue per customer shows general ordering by segment
- Segment profiles are distinct and interpretable
- Visualizations show clear separation

❌ **Reject if:**
- Any critical validation (V1-V4, V6-V7, V9-V10) fails
- Multiple segments < 5% of population
- No clear value ordering (random revenue per customer)
- Segments are indistinguishable in profiles
- Scatter plot shows complete overlap (no separation)

### Phase 7: Output
✅ **Accept if:**
- Output table written successfully
- Row count matches input customer count
- Schema matches specification
- Sample records look correct
- No NULL segments in output

❌ **Reject if:**
- Table write fails
- Row count mismatch (data loss)
- Schema incorrect
- NULL values in segment column

### Phase 8: Stakeholder Review
✅ **Accept if:**
- Stakeholders can explain segment definitions
- Stakeholders agree segments are actionable
- No major concerns about segment sizes or composition
- Approved to proceed to production use

❌ **Reject if:**
- Stakeholders confused about segment logic
- Segments don't match business reality
- Major concerns about usefulness or accuracy
- Request to completely redesign approach

---

## 13. Risks/Fallback Approaches

### Risk 1: Customer360 doesn't have adequate 90-day fields

**Impact**: Medium
**Probability**: Medium

**Mitigation**:
- PRIMARY: Calculate exact 90-day metrics from Transactions table (slower but accurate)
- FALLBACK: Approximate using existing 30-day + 56-day fields, validate accuracy
- WORST CASE: Use 91-day fields if close enough

**Decision Trigger**: If calculation time from Transactions > 2 hours, switch to approximation

### Risk 2: Decision tree produces poor predictions (R² < 0.40)

**Impact**: Medium
**Probability**: Low

**Mitigation**:
- Add more features (e.g., day-of-week patterns, LTO engagement)
- Try longer lookback windows (180 days instead of 90)
- Use ensemble methods (Random Forest instead of single tree)
- FALLBACK: Use percentile-based thresholds instead of tree-derived

**Decision Trigger**: If tree R² < 0.40 after feature engineering improvements, switch to percentile approach

### Risk 3: Segment distributions are highly imbalanced

**Impact**: High
**Probability**: Medium

**Example**: 60% Stable, 5% Most Valuable, 2% Declining

**Mitigation**:
- Adjust thresholds to rebalance (iterative calibration)
- Consider whether imbalance reflects reality (not all customers are equal)
- If necessary, redefine segment boundaries to force balance
- FALLBACK: Combine similar small segments (e.g., Declining + Lapsing)
- **Note**: If many single-transaction customers exist, "Lapsing" may be large (20-30%) - this is expected and indicates engagement challenge

**Decision Trigger**: If any segment < 5% after 3 calibration iterations, consider segment combination

### Risk 4: Product category field doesn't exist in Transactions

**Impact**: Medium
**Probability**: Low

**Mitigation**:
- PRIMARY: Derive from item descriptions using keyword matching
- FALLBACK: Use existing Customer360 product-related flags (if available)
- WORST CASE: Drop product diversity from MVP, use only channel diversity

**Decision Trigger**: If derivation takes > 1 day of work, drop from MVP

### Risk 5: Stakeholders reject the segmentation

**Impact**: High
**Probability**: Low

**Mitigation**:
- Involve stakeholders early (show segment profiles before finalizing)
- Have calibration options ready (can adjust thresholds quickly)
- Be prepared to iterate on segment definitions
- FALLBACK: Revert to simpler 3-tier value system with lifecycle flags

**Decision Trigger**: If major conceptual disagreement, pause for requirements clarification

### Risk 6: Seasonality creates unstable segments

**Impact**: Medium
**Probability**: Medium

**Example**: Customers move between segments month-to-month due to seasonal patterns

**Mitigation**:
- Train on full year to capture all seasons
- Avoid holiday-specific features (LTO engagement)
- Consider seasonal-adjusted metrics (compare to same-period-last-year)
- FALLBACK: Add seasonality flags to features

**Decision Trigger**: If segment membership changes >40% month-over-month, investigate seasonality

### Risk 7: Performance issues (notebook runs >2 hours)

**Impact**: Medium
**Probability**: Low

**Mitigation**:
- Optimize Spark queries (broadcast joins, partitioning)
- Cache intermediate results
- Sample data for development, full run for production
- Use Customer360 aggregates instead of Transactions where possible
- FALLBACK: Pre-aggregate Transactions into daily customer summaries

**Decision Trigger**: If execution time > 2 hours, implement optimization before proceeding

---

## 14. Final Deliverables

### Primary Deliverable
**Databricks Notebook**: `customer_segmentation_6states.ipynb`
- Complete, executable notebook with all sections
- Configurable parameters in dedicated section
- Inline documentation (markdown cells)
- Automated validation checks
- Visualizations and profiling

### Data Deliverable
**Output Table**: `customer_segmentation_6states_output`
- One row per customer
- Segment assignment + features
- As-of date for tracking history
- Schema as specified in Section 10

### Documentation Deliverables
1. **This Design Document**: `docs/plans/2026-07-23-customer-segmentation-design.md`
   - Complete methodology specification
   - Execution instructions
   - Validation framework

2. **Threshold Configuration Log** (in notebook or separate doc)
   - Initial threshold values (from tree or baseline)
   - Calibration iterations performed
   - Final threshold values with rationale
   - Validation results for each iteration

3. **Segment Profile Summary** (exported from notebook)
   - Segment profile table (CSV or screenshot)
   - Distribution charts (PNG)
   - Segment definitions (one-page summary for stakeholders)

### Optional Deliverables (Post-MVP)
- **Segment Transition Analysis**: Track how customers move between segments over time
- **Predictive Model Performance**: Validate future value predictions on held-out test set
- **Stakeholder Presentation**: Slides explaining segmentation for executive review
- **Integration Guide**: How to use segments in marketing/analytics tools

---

## 15. MVP vs. Future Enhancements

### MVP Scope (This Implementation)

**Included in MVP:**
✅ 6-segment classification with preserved business meanings
✅ RFM metrics (Recency, Frequency, AOV) for value measurement
✅ Product diversity and Channel diversity as behavioral signals
✅ 8-week trend analysis for lifecycle detection
✅ Supervised decision tree for threshold optimization
✅ 90-day lookback window (active customer definition)
✅ Seasonality-aware training (12-month history)
✅ Automated validation framework
✅ Configurable thresholds for calibration
✅ Single Databricks notebook (human-readable, modular)
✅ Segment profiling and visualizations
✅ Comparison to existing 3-tier system

**Explicitly OUT of MVP:**
❌ Real-time segmentation (daily batch is sufficient)
❌ Individual customer propensity scores (segment-level only)
❌ Segment transition prediction
❌ Integration with marketing automation tools
❌ Advanced behavioral features (daypart, LTO engagement, etc.)
❌ Multi-market segmentation (US-only for MVP)
❌ Experimentation framework (A/B testing)

### Phase 2 Enhancements (Post-MVP)

**Priority 1: Operational Integration**
- Automate daily/weekly segment refresh
- Build segment history tracking table
- Create segment transition reports (who moved up/down)
- Integrate with Adobe/marketing tools via API

**Priority 2: Enhanced Features**
- Add daypart preferences (morning vs afternoon customers)
- Include LTO (Limited Time Offer) engagement
- Add weekend vs weekday behavior patterns
- Consider payment method diversity (SVC, credit, mobile pay)

**Priority 3: Predictive Enhancements**
- Individual customer propensity models (probability to move segments)
- Segment transition prediction (who will decline next month?)
- Lifetime value forecasting by segment
- Churn risk scoring within segments

**Priority 4: Advanced Analytics**
- Cohort analysis (how do segments evolve over customer lifetime?)
- Seasonal segment patterns (holiday behavior)
- Regional segmentation differences
- Product affinity analysis within segments

**Priority 5: Business Use Cases**
- Segment-specific marketing campaigns
- Personalized offers by segment
- Retention interventions for Declining/Lapsing
- Onboarding programs for New customers

### Success Metrics for MVP

**Technical Success:**
- Notebook runs end-to-end without errors
- All validation checks pass
- Execution time < 2 hours
- Reproducible results (same thresholds = same segments)

**Business Success:**
- All 6 segments >= 7% of population
- Most Valuable segment has highest revenue per customer
- Stakeholders can explain segment logic
- Segments drive actionable insights (not just descriptive labels)

**Predictive Success:**
- Decision tree R² > 0.50 on training data
- Segment ordering roughly matches future value ordering
- Declining segment shows actual decline in subsequent period

---

## Execution Agent Handoff Specification

### To the Execution Agent:

You are responsible for **implementing this design as a Databricks notebook**. This document contains all methodological decisions - you should NOT make major design choices yourself.

### Your Tasks:

1. **Create notebook structure** exactly as specified in Section 8
   - Copy cell-by-cell layout
   - Use provided markdown headers
   - Implement code cells with specified logic

2. **Implement feature calculations** per Section 6 definitions
   - Use Transactions table for accuracy (primary approach)
   - Calculate exact 90-day windows
   - Apply all feature formulas as specified

3. **Implement segment assignment logic** per Section 7
   - Use hierarchical priority order exactly as specified
   - Apply thresholds from configuration section
   - Do NOT change precedence rules

4. **Implement all validations** per Section 9
   - Include every validation check (V1-V10)
   - Use specified error/warning messages
   - Halt execution on critical failures

5. **Create all visualizations** per Section 10
   - Generate exact charts specified
   - Use recommended libraries (matplotlib, seaborn)
   - Include all required tables

6. **Follow execution steps** per Section 11
   - Execute in specified order
   - Apply acceptance criteria at each phase
   - Flag issues that don't meet criteria

### What You Should NOT Do:

❌ Change the 6 segment definitions or business meanings
❌ Alter the hierarchical priority order
❌ Add/remove features without flagging
❌ Use different methodology (e.g., k-means clustering instead of decision tree)
❌ Hardcode thresholds instead of using configuration section
❌ Skip validation checks
❌ Change the 90-day or 8-week time windows

### What You SHOULD Do:

✅ Ask questions if data doesn't match assumptions (Section 3)
✅ Flag when you need to make implementation choices (e.g., field doesn't exist)
✅ Propose fallback approaches if primary approach fails (Section 13)
✅ Document any deviations from the plan with rationale
✅ Test incrementally (run each block before proceeding)

### Communication Protocol:

- **If you encounter missing data fields**: Flag immediately, propose closest alternative
- **If validation fails**: Report which check failed and why, don't proceed until resolved
- **If execution time > 2 hours**: Flag performance issue, propose optimization
- **If thresholds produce poor segments**: Flag and recommend calibration adjustments

### Definition of Done:

The implementation is complete when:
1. All cells execute without errors
2. All validations pass (V1-V10)
3. Segment distribution meets size requirements (>= 7%)
4. Output table is written successfully
5. Visualizations are generated
6. Notebook can run end-to-end from clean state

### Start Here:

Begin with **Phase 1** of Section 11 (Execution Steps). Follow the steps sequentially. Use the acceptance criteria in Section 12 to verify each phase before proceeding.

Good luck!

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-07-23 | Claude Sonnet 4.5 (Planning Agent) | Initial design specification |

---

**END OF DESIGN DOCUMENT**

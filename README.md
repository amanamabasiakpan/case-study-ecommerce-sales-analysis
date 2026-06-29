# E-Commerce Sales Analytics Case Study

## 📊 Project Overview

A complete end-to-end data analysis case study built from scratch — covering data generation, cleaning, transformation, KPI calculation, visualization, and strategic business reporting.

| Attribute | Details |
|-----------|---------|
| **Dataset Period** | July 2025 — June 2026 (12 months) |
| **Raw Records** | 5,050 |
| **Clean Records** | 5,003 |
| **Unique Customers** | 3,845 |
| **Product Categories** | 7 (Electronics, Clothing, Home & Garden, Sports, Books, Beauty, Toys) |
| **Regions** | 5 (North America, Europe, Asia Pacific, Latin America, Middle East) |
| **Total Revenue** | $1,477,425.85 |
| **Total Profit** | $625,871.65 |
| **Profit Margin** | 42.4% |

---

## 📁 File Structure

```
ecommerce_sales_analysis/
├── ecommerce_sales_report.html      # ⭐ Full interactive HTML report (873 KB)
├── ecommerce_sales_raw.csv          # Original dirty dataset (5,050 rows)
├── ecommerce_sales_cleaned.csv      # Cleaned dataset (5,003 rows, 25 cols)
├── chart_monthly_revenue.png        # Monthly revenue trend
├── chart_category_revenue.png       # Category revenue breakdown
├── chart_region_revenue.png         # Regional revenue comparison
├── chart_profit_margin.png          # Profit margin by category
├── chart_customer_segments.png      # Segment analysis (dual-axis)
├── chart_order_status.png           # Order status + monthly volume
├── chart_top_products.png           # Top 10 products by revenue
├── chart_weekday.png                # Revenue by day of week
├── chart_discount.png               # Discount impact analysis
└── chart_revenue_profit.png         # Monthly revenue vs profit
```

---

## 🔧 Data Cleaning Pipeline

| Issue | Action Taken | Records Affected |
|-------|------------|------------------|
| Duplicate rows | Removed | 47 |
| Missing ratings | Imputed with category median | 1,964 |
| Negative quantities | Converted to absolute values | 10 |
| Extreme price outliers (>$1,000) | Capped to median | 5 |
| Inconsistent category names | Standardized to Title Case | 30 |
| Revenue/profit | Recalculated after all fixes | All 5,003 |

**Derived features created:** `year_month`, `quarter`, `weekday`, `profit_margin`, `total_cost`, `order_count`, `avg_order_value`

---

## 📈 Key Performance Indicators

| KPI | Value | Status |
|-----|-------|--------|
| Total Revenue | $1,477,425.85 | ✅ Strong |
| Total Profit | $625,871.65 | ✅ Healthy |
| Profit Margin | 42.4% | ✅ Excellent |
| Total Orders | 5,000 | ✅ Solid |
| Unique Customers | 3,845 | ✅ Growing |
| Average Order Value | $295.31 | ✅ High |
| Order Completion Rate | 64.4% | ⚠️ **CRITICAL** |
| Cancellation Rate | 6.5% | ⚠️ Needs attention |
| Return Rate | 3.5% | ✅ Below threshold |
| Average Rating | 4.12/5.0 | ✅ Strong satisfaction |

---

## 🚨 Critical Findings

### 1. Order Completion Crisis
- Only **64.4%** of orders complete successfully
- **35.6%** are stuck in Processing, Cancelled, or Returned
- At $295 AOV, each failed order costs ~$190 in lost profit
- **Potential annual impact: $300,000+ in recoverable profit**

### 2. Revenue Concentration Risk
- Electronics = **40%** of total revenue but lowest margin (41.9%)
- Over-dependence on one category creates vulnerability

### 3. At-Risk Customer Churn
- **472 customers** showing churn signals
- These customers have the **highest AOV ($307.70)**
- **$152,939 in revenue at immediate risk**

### 4. Regional Expansion Opportunity
- Middle East has **highest AOV ($309.75)** but smallest market share (4.9%)
- Latin America shows consistent performance — under-invested

---

## 🎯 Strategic Recommendations

### 🔴 High Priority (Immediate Action)

| Recommendation | Impact | Timeline |
|---------------|--------|----------|
| Fix order fulfillment pipeline | +$300K annual profit | 30 days |
| Launch At-Risk customer win-back campaign | Retain $150K+ revenue | 7 days |
| Expand Home & Garden catalog (highest margin: 43.5%) | +$80K quarterly | 45 days |

### 🟡 Medium Priority (Next 60-90 Days)

| Recommendation | Impact | Timeline |
|---------------|--------|----------|
| Optimize new customer onboarding | +$50K annual revenue | 21 days |
| Regional expansion: Middle East & LATAM | +15-20% growth | 90 days |
| Dynamic pricing for Electronics | +$70K annual profit | 60 days |

### 🟢 Low Priority (Nice to Have)

| Recommendation | Impact | Timeline |
|---------------|--------|----------|
| Books category marketing push | +$20K quarterly | 30 days |
| Weekend sales optimization | +5% weekly revenue | 14 days |

---

## 📋 90-Day Action Plan

### Phase 1: Crisis Response (Week 1-2)
- Launch At-Risk customer win-back email campaign
- Audit order fulfillment pipeline — identify top 3 failure points
- Set up real-time order status dashboard
- **Target:** Reduce cancellation rate from 6.5% to 4.5%

### Phase 2: Operational Fixes (Week 3-4)
- Implement inventory alerts for low-stock items
- Fix payment gateway timeout issues
- Launch new customer welcome series
- **Target:** Increase completion rate to 72%

### Phase 3: Growth Initiatives (Week 5-6)
- Source and list 20 new Home & Garden products
- Run A/B test on Electronics pricing (5% increase on top 10 SKUs)
- Launch Middle East targeted ad campaigns
- **Target:** +$25K monthly revenue from new initiatives

### Phase 4: Regional Expansion (Week 7-8)
- Partner with local 3PL in Middle East
- Localize checkout for LATAM
- Launch "Book Lovers" marketing campaign
- **Target:** 10% revenue increase from underperforming regions

### Phase 5: Optimize & Scale (Week 9-12)
- Analyze pricing test results and roll out winners
- Implement dynamic discount engine by customer segment
- Build predictive model for At-Risk customer identification
- **Target:** 15% overall revenue growth, 45%+ profit margin

---

## 🎯 Success Metrics (90-Day Targets)

| Metric | Current | Target |
|--------|---------|--------|
| Revenue | $1.48M | $1.70M+ (15% growth) |
| Profit Margin | 42.4% | 45%+ |
| Completion Rate | 64.4% | 75%+ |
| Cancellation Rate | 6.5% | <4% |
| At-Risk Retention | — | 60%+ |
| New Customer AOV | $288 | $300+ |

---

## 🛠️ Tech Stack

| Layer | Tools |
|-------|-------|
| **Data Generation** | Python (Pandas, NumPy, Random) |
| **Data Cleaning** | Pandas (drop_duplicates, fillna, groupby, transform) |
| **Analysis** | Pandas aggregation, descriptive statistics |
| **Visualization** | Matplotlib (10 charts) |
| **Report** | HTML5 + CSS3 (custom responsive design) |
| **Embedding** | Base64-encoded PNG images (no external dependencies) |

---

## 🚀 How to Use

### View the Report
1. Open `ecommerce_sales_report.html` in any modern browser
2. Navigate using the sticky top navigation bar
3. All charts are embedded — works offline with zero dependencies

### Print to PDF
- Use browser Print (Ctrl+P / Cmd+P)
- CSS is optimized for print layout
- Navigation auto-hides when printing

### Analyze the Data
```python
import pandas as pd

# Load cleaned data
df = pd.read_csv('ecommerce_sales_cleaned.csv')

# Quick stats
print(df.describe())
print(df.groupby('category')['revenue'].sum().sort_values(ascending=False))
```

---

## 📄 License

This case study was generated for educational and portfolio purposes. The dataset is synthetic and does not represent real customer data.

---

*Generated: June 29, 2026*
*Pipeline: Python (Pandas, NumPy, Matplotlib) → HTML Report Generation*

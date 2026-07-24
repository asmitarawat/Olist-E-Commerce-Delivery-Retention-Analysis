# Olist E-Commerce Analysis: Delivery, Retention & Customer Insights

**A SQL + Tableau data analysis project examining delivery performance, customer satisfaction, and repeat-purchase behavior across Brazil's largest e-commerce marketplace.**

🔗 **[View Interactive Dashboard on Tableau Public](#)** *(https://public.tableau.com/views/OlistE-CommerceDeliveryRetentionAnalysis/Dashboard1?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)*

---

## Business Problem

Olist is a Brazilian e-commerce marketplace connecting small sellers to customers nationwide. Using ~100,000 real orders (2017–2018), this project answers four questions a real Analytics/Ops team would ask:

1. Where is delivery performance breaking down, and why?
2. Are customer complaints actually driven by shipping delays — or something else?
3. Is the business growing through genuine customer loyalty, or one-time acquisition?
4. Does a bad first delivery experience cost the business future revenue?

---

## Tools & Methods

| Tool | Purpose |
|---|---|
| **SQL (SQLite)** | All data extraction, joins, CTEs, and window-function analysis |
| **Python (pandas, Jupyter)** | Data loading pipeline, SQLite database construction |
| **Tableau Public** | Interactive dashboard and visual storytelling |

**Note on approach:** This is a *descriptive analytics* project by design — every finding comes from SQL aggregation, segmentation, and business-rule logic (e.g., manual RFM scoring), not machine learning. The goal was to answer "what happened and why does it matter," the core Data Analyst skill set, rather than to build predictive models.

---

## Key Findings

### 1. Delivery delays are a geography problem, not a company-wide failure
Sellers are heavily concentrated in São Paulo (**59.7%** of all sellers). States with minimal seller presence — Alagoas (0 sellers), Maranhão (1 seller) — show late-delivery rates of **20–24%**, roughly 3–4x São Paulo's own rate (**5.9%**). This points to a last-mile logistics gap in underserved regions, not a systemic breakdown.

### 2. Low reviews aren't mainly about shipping speed
Checking both directions — worst-reviewed categories and highest-late-percentage categories — showed **no consistent relationship** between delivery delay and review scores. Categories like technical books and food had some of the *highest* late rates yet some of the *best* reviews, while the worst-reviewed category (office furniture) had only moderately elevated delays. This suggests product/fit expectations, not logistics, drive most dissatisfaction.

### 3. Only 3% of customers ever come back
Of 96,096 unique customers, just **2,801 (3%)** made a second purchase. Olist's growth is overwhelmingly powered by new customer acquisition, not retention — a structural insight that reframes every other metric in the business.

### 4. RFM segmentation reveals where the real opportunity is
Manual RFM scoring (SQL-based, no clustering) found:
- **Champions**: just 0.13% of customers — but the highest average spend
- **Lost High-Value** (14.76% of customers): spent significantly above average, then vanished — the clearest, most actionable retention target
- **New/Promising** (39.87%): the largest segment, representing the highest-leverage opportunity to convert first-time buyers into repeat customers

### 5. A late first delivery measurably reduces repeat purchases
Customers whose *first* order arrived late returned at a **2.51%** rate, vs **3.04%** for on-time customers — a **~21% relative reduction** in the odds of ever coming back. This directly connects the delivery-delay problem (Finding #1) to lost future revenue (Finding #3), turning an operations metric into a revenue conversation.

---

## Dashboard Preview

![Dashboard Preview](Olist_E-Commerce_Dashboard.png)

---

## Project Structure

```
olist-ecommerce-analysis/
├── data/                          # Raw Olist CSVs (9 tables)
├── tableau_exports/               # Cleaned query outputs feeding the dashboard
├── 01_load_and_explore.ipynb      # Data loading, schema exploration, all SQL analysis
├── olist_dashboard.twbx           # Packaged Tableau workbook
├── dashboard_preview.png          # Static dashboard image
└── README.md
```

---

## Technical Skills Demonstrated

- **SQL**: multi-table joins, CTEs, window functions (`ROW_NUMBER`, `NTILE`, `LAG`), business-rule-based segmentation (RFM without ML)
- **Data grain & integrity**: identifying and correctly handling the `customer_id` vs `customer_unique_id` distinction — a common real-world data trap
- **Data visualization**: dual-axis comparisons, sorted rankings, dashboard information hierarchy
- **Analytical rigor**: testing a hypothesis from both directions (Finding #2) rather than accepting the first plausible pattern; explicitly flagging correlation vs. causation limits (Finding #5)

---

## Dataset

[Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle) — ~100,000 orders from 2016–2018 across 8 relational tables (orders, order items, customers, sellers, products, payments, reviews).

---

## Contact

**Asmita Rawat**
📧 rawatasmita06@gmail.com | 💼 [LinkedIn](https://linkedin.com/in/asmita-rawat05) | 💻 [GitHub](https://github.com/asmitarawat)

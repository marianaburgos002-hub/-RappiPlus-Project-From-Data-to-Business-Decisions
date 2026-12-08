# 🚀 RappiPlus Project: From Data to Business Decisions

**Overview:** Comprehensive end-to-end data analytics project designed to evaluate the commercial, operational, and product performance of **RappiPlus** across Argentina, Colombia, and Mexico. Through a progressive workflow in **Python**, **SQL**, **Inferential Statistics**, and **Business Intelligence**, this repository audits transactional data quality, calculates true business profitability, identifies conversion funnel bottlenecks, evaluates weekly cohort retention, and validates checkout UI changes through A/B testing.

---

## 🎯 Project Objectives

1. **Ensure Data Reliability:** Audit missing values, duplicates, arithmetic inconsistencies, and outliers before building business metrics.
2. **Evaluate Financial Profitability:** Determine total revenue, cost of goods sold (COGS), marketing acquisition spend, and net profit.
3. **Identify Conversion Friction:** Reconstruct the purchase funnel in SQL to pinpoint the stage with the highest user drop-off.
4. **Measure User Retention:** Analyze weekly user return rates across monthly registration cohorts.
5. **Validate Product Changes with Statistical Rigor:** Determine whether a checkout UI redesign produces a statistically significant lift in conversion rate.
6. **Communicate Executive Insights:** Export cleaned tables and key metrics ready for visualization in Business Intelligence tools.

---

## 🛠️ Tech Stack & Tools

* **Languages:** Python 3, SQL (PostgreSQL)
* **Data Manipulation & Cleaning:** `pandas`, `numpy`
* **Database Connectivity:** `SQLAlchemy`
* **Inferential Statistics:** `statsmodels` (`proportions_ztest`)
* **Visualization / BI:** Power BI / Tableau / Google Sheets (powered by exported datasets `orders_clean.csv`, `catalog_clean.csv`, and `marketing_clean.csv`)

---

## 📂 Data Architecture & Repository Structure

The project integrates five data sources (CSV files and relational tables in PostgreSQL):

| Source / Table | Raw Rows | Description |
| :--- | :---: | :--- |
| `rappiplus_orders_raw.csv` | 25,100 | Order history, quantities, unit prices, discounts, and total amounts. |
| `rappiplus_catalog.csv` | 7 | Master catalog with unit costs, product categories, and suppliers. |
| `rappiplus_marketing_spend.csv` | 1,620 | Daily marketing spend broken down by country and acquisition channel. |
| `events` (SQL) | — | Browsing and purchase events inside the platform (`first_visit` to `purchase`). |
| `users` & `user_activity` (SQL) | 8,000 | User registrations and weekly post-signup activity tracking. |
| `experiment_checkout_ui.csv` | 10,000 | Checkout A/B experiment results (`control` vs. `tratamiento`). |

### Suggested Repository Structure

```text
rappiplus-data-to-decisions/
├── data/
│   ├── orders_clean.csv
│   ├── catalog_clean.csv
│   └── marketing_clean.csv
├── notebooks/
│   └── 01_rappiplus_full_analysis.ipynb
├── sql/
│   ├── 01_funnel_conversion.sql
│   └── 02_cohort_retention.sql
└── README.md
```

---

## 🔍 Step-by-Step Walkthrough & Key Findings

### Step 1: Data Loading, Auditing & Cleaning (Python)

Before computing financial KPIs, a thorough audit was run on the raw datasets:

* **Deduplication:** Detected and removed **100 exact duplicate rows** in `orders` (reducing from 25,100 to 25,000 records).
* **Anomaly Control & Numeric Validation:**
  * Filtered out **4 rows** with invalid quantities (`cantidad <= 0`, including negative values such as `-2`).
  * Removed extreme out-of-scale outliers (`cantidad > 100`, such as isolated 20,000-unit records that skewed revenue and average order value).
  * Verified arithmetic consistency across `cantidad`, `precio_unitario`, `monto_descuento`, and `monto_total`.
* **Standardization & Imputation:**
  * Standardized country names (`str.title()`) and categories (`Electronica` → `Electrónica`).
  * Imputed missing product categories by mapping `nombre_producto` against `catalog`, dropping only **30 rows** without an identifiable product.
  * Filled missing contextual categorical variables (`pais`, `dispositivo`, `fuente_referencia`) with `'Desconocido'` to preserve financial records.
  * In `marketing`, reconstructed **101 missing `canal` values** by extracting the channel name from `id_campaña`.

```python
# Core cleaning and standardization
orders['fecha_hora_pedido'] = pd.to_datetime(orders['fecha_hora_pedido'])
marketing['fecha'] = pd.to_datetime(marketing['fecha'])

orders = orders.drop_duplicates()
orders = orders[(orders['cantidad'] > 0) & (orders['cantidad'] <= 100)]

orders['pais'] = orders['pais'].str.title()
orders['categoria_producto'] = orders['categoria_producto'].replace({'Electronica': 'Electrónica'})

mapa_categoria = catalog.set_index('nombre_producto')['categoria_producto']
orders['categoria_producto'] = orders['categoria_producto'].fillna(
    orders['nombre_producto'].map(mapa_categoria)
)
orders = orders.dropna(subset=['nombre_producto']).copy()
```

* **Outcome:** Consolidated dataset of **24,906 valid orders**, exported to `orders_clean.csv`, `catalog_clean.csv`, and `marketing_clean.csv` for BI reporting.

---

### Step 2: Profitability & Sales Performance Analysis

Joining `orders_clean` with unit costs from `catalog` and deducting total ad spend from `marketing` confirms that **RappiPlus is profitable**:

| Business Metric | Result | Interpretation |
| :--- | :---: | :--- |
| **Total Revenue** | **$9,610,018.94** | Gross revenue generated across 24,906 valid orders. |
| **Product Costs (COGS)** | **$3,828,869.01** | Direct cost associated with the units sold. |
| **Gross Profit (Pre-Marketing)** | **$5,781,149.93** | **60.16%** commercial gross margin on revenue before acquisition spend. |
| **Marketing Spend** | **$2,871,843.53** | Allocated across `social` ($976,818.37), `organic` ($972,650.96), and `paid_search` ($922,374.20). |
| **Net Profit** | **$2,909,306.40** | **Positive net profitability (30.27% net margin)** after product costs and marketing. |
| **Average Order Value (AOV)** | **$385.85** | Mean value per completed order. |
| **Items per Order** | **1.50 units** | Average number of items purchased per order. |
| **Top-Selling Product** | `Vacuum-Pro-Black` | Volume leader with **6,284 units** sold. |

---

### Step 3: Conversion Funnel (SQL - `events` Table)

Tracked the journey of **7,796 unique users** from their first visit through purchase completion:

```sql
WITH funnel AS (
    SELECT
        nombre_evento,
        COUNT(DISTINCT id_usuario) AS usuarios
    FROM events
    GROUP BY nombre_evento
)
SELECT
    nombre_evento,
    usuarios,
    ROUND(usuarios * 100.0 / MAX(usuarios) OVER (), 2) AS conversion_total
FROM funnel
ORDER BY
    CASE nombre_evento
        WHEN 'first_visit' THEN 1
        WHEN 'add_to_cart' THEN 2
        WHEN 'select_item' THEN 3
        WHEN 'begin_checkout' THEN 4
        WHEN 'add_payment_info' THEN 5
        WHEN 'purchase' THEN 6
    END;
```

| Funnel Stage | Unique Users | Cumulative Conversion (vs. Start) | Step-to-Step Conversion |
| :--- | :---: | :---: | :---: |
| 1. `first_visit` | 7,796 | 100.00% | — |
| 2. `add_to_cart` |

# Olist Brazilian E-Commerce Marketplace: Fulfillment, Freight Economics & Payment Friction Analysis

**Course:** Big Data Management & Analytics (BDMA) — Group Project  
**Database & Visualization Stack:** MongoDB Atlas (`olist_ecommerce_db`), MongoDB Compass Aggregation Framework, and MongoDB Atlas Charts  
**Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle / CC BY-NC-SA 4.0)  
**Team Members:** Ankur Sood (Team Lead), Chiranjeev Pandey, Anant Mittal, Himani Joshi, and Vidhushi Tondon

---

## 1. Team & Problem Statement Ownership Matrix

Each team member owns one distinct analytical problem statement (`PS-1` through `PS-5`), and all five members jointly own the shared marketplace baseline (`GS-1`).

| Problem ID | Assigned Owner | Roll Number | Analytical Focus | Pipeline File (`queries/`) | Materialized Mart | Dashboard Visual | Core Inference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GS-1** | **All Team Members (Shared)** | All | Monthly Marketplace GMV Trajectory & Rating Stability (`2017-01` to `2018-08`) | `gs1_monthly_baseline.json` | `mart_gs1_monthly` | Line / Combo Chart (`purchase_month` vs. `gmv_brl` & `avg_rating`) | Monthly GMV scaled steadily across 2017–2018 (peaking in Nov 2017), while mean ratings held near `4.0–4.2` stars except during peak-load fulfillment surges. |
| **PS-1** | **Ankur Sood (Team Lead)** | `[Roll No. 1]` | Carrier Delivery Delay Buckets vs. 1-Star Rating Collapse | `ps1_delivery_sla.json` | `mart_ps1_delay_sla` | Column / Combo Chart (`delay_bucket` vs. `one_star_rate_pct`) | Early/on-time deliveries sustain `~4.2–4.3` star ratings, whereas crossing `+1` day late triggers a sharp drop and `> 7` days late pushes 1-star complaint rates past `50%`. |
| **PS-2** | **Chiranjeev Pandey** | `[Roll No. 2]` | Regional Freight-to-Price Burden & Geographic Rating Gaps | `ps2_state_freight.json` | `mart_ps2_state_freight` | Horizontal Bar Chart (`customer_state` vs. `freight_to_price_pct`) | Outlying North/Northeast states (`RO`, `AC`, `PI`, `RN`, `AL`) face `~45%–53%` freight-to-price ratios (2×–3× Southeast hubs), compounding transit delays with elevated 1-star rates. |
| **PS-3** | **Anant Mittal** | `[Roll No. 3]` | SKU Weight, Volumetric Size & Category Rating Erosion | `ps3_category_weight.json` | `mart_ps3_category_weight` | Bubble Scatter / Top-10 Bar (`avg_weight_kg` vs. `avg_freight_ratio_pct`) | Heavy/bulky categories incur disproportionate shipping markups relative to unit price, depressing ratings compared to compact, lightweight categories. |
| **PS-4** | **Himani Joshi** | `[Roll No. 4]` | Credit Card Installment Elasticity vs. Order Cancellation Risk | `ps4_installments.json` | `mart_ps4_installments` | Column / Combo Chart (`installments` vs. `avg_payment_brl`) | Average payment value rises 2×–3× from `1x` to `10x–12x` installments while order cancellation rates stay low (`~0.5%–1.5%`), proving multi-month plans expand basket size safely. |
| **PS-5** | **Vidhushi Tondon** | `[Roll No. 5]` | Payment Method Clearing Lag & Non-Completion Leakage | `ps5_payment_methods.json` | `mart_ps5_payment_methods` | Donut / Column Chart (`payment_type` vs. `transactions` / `avg_approval_hours`) | `boleto` cash bank slips suffer `~30+` hour clearing delays (vs. `~4–5` hours for cards) and elevated cancellation rates, locking up seller inventory on unpaid orders. |

---

## 2. Business Problem Framing

| Workstream | Target Stakeholder | Business Decision Supported | Primary Metric(s) | Population & Filters | Time Window |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GS-1** | Marketplace Executive Leadership | Pre-allocate carrier & warehouse capacity ahead of seasonal demand spikes | Monthly GMV (`BRL`), Order Count, `avg_rating` (1–5) | All orders placed in active calendar months (`2017-01` to `2018-08`) | Jan 2017 – Aug 2018 |
| **PS-1** | Head of Logistics & Carrier Operations | Set pre-breach carrier escalation alerts (`Day -1`) and automated delay vouchers (`Day +1`) | `one_star_rate_pct`, `avg_rating`, `delivered_reviewed_orders` | Delivered orders with valid delivery & estimated timestamps and `>= 1` review | Full Dataset (`2016–2018`) |
| **PS-2** | Regional Supply Chain & Growth Strategy | Prioritize Northeast cross-docking hubs and state-tiered free-shipping minimums (`R$ 150+`) | `freight_to_price_pct`, `one_star_rate_pct`, `avg_delay_days` | Delivered orders with valid `customer_state` and `price > 0` in states with `>= 50` orders | Full Dataset (`2016–2018`) |
| **PS-3** | Category Management & Packaging Ops | Enforce bundling on heavy low-price SKUs (`> 3 kg`, `< R$ 80`) and negotiate bulky rate cards | `avg_freight_ratio_pct`, `avg_weight_kg`, `avg_volume_cm3`, `avg_rating` | Sold items (`price > 0`, `product_weight_g > 0`) in categories with `>= 30` items sold | Full Dataset (`2016–2018`) |
| **PS-4** | Checkout Financing & Payments Team | Gate `6x–10x` interest-free installments to baskets `> R$ 150` while capping low-ticket carts at `3x–4x` | `avg_payment_brl`, `cancellation_rate_pct`, `card_transactions` | `credit_card` transactions (`1` to `12` installments, `payment_value > 0`) linked to valid orders | Full Dataset (`2016–2018`) |
| **PS-5** | Checkout Conversion & Inventory Control | Trigger `12h`/`24h` Boleto reminders, shorten unpaid stock holds to `48h`, and promote instant settlement | `avg_approval_hours`, `cancellation_rate_pct`, `transactions` | Active payment rows (`credit_card`, `boleto`, `voucher`, `debit_card`) with `payment_value > 0` | Full Dataset (`2016–2018`) |

---

## 3. Data Source, Schema Modeling & Indexing Rationale

### 3.1 Dataset Source & Grain
* **Source & Licence:** Brazilian E-Commerce Public Dataset by Olist (publicly released on Kaggle under `CC BY-NC-SA 4.0`; contains anonymized real commercial orders made across multiple marketplaces in Brazil).
* **Core Collections (6 Normalized Collections in `olist_ecommerce_db`):**
  1. `orders` (`~99,441` docs): One document per customer order (`order_id` primary key).
  2. `order_items` (`~112,650` docs): One document per line item within an order (`order_id`, `order_item_id`).
  3. `order_reviews` (`~99,224` docs): One document per customer satisfaction survey submitted for an order (`review_id`, `order_id`).
  4. `customers` (`~99,441` docs): One document per order-level customer record (`customer_id`, `customer_state`).
  5. `order_payments` (`~103,886` docs): One document per payment instrument/installment entry (`order_id`, `payment_sequential`).
  6. `products` (`~32,951` docs): One document per unique catalog SKU (`product_id`).

### 3.2 Why Referenced (Normalized) Collections + Materialized `$out` Marts?
* **Avoiding One-to-Many Cartesian Fan-Out:** Embedding `order_items`, `order_payments`, and `order_reviews` directly inside a single `orders` document creates severe multiplicative duplication when joining multi-item orders with split payments and multiple reviews. Keeping six normalized collections and rolling up child records inside correlated `$lookup` sub-pipelines before `$unwind` guarantees exact revenue and order counts.
* **Sub-Second Atlas Charts Rendering:** Materializing six compact reporting marts (`mart_gs1_monthly` and `mart_ps1` through `mart_ps5`, each containing `4` to `~70` pre-aggregated documents) via `$out` lets MongoDB Atlas Charts render visuals instantaneously without scanning `100,000+` raw documents on every browser load.
* **Foreign-Key B-Tree Indexes:** Ascending indexes (`{ field: 1 }`) were created on `orders.order_id`, `orders.customer_id`, `order_items.order_id`, `order_items.product_id`, `order_reviews.order_id`, `customers.customer_id`, `order_payments.order_id`, and `products.product_id` to eliminate full collection scans during `$lookup` stages.

---

## 4. Master Data Dictionary (Engineered Mart Fields)

| Field Name | Mart Collection(s) | Data Type & Unit | Formula / Derivation Logic | Null / Edge-Case Handling |
| :--- | :--- | :--- | :--- | :--- |
| `purchase_month` | `mart_gs1_monthly` | `String` (`YYYY-MM`) | `$substrBytes(order_purchase_timestamp, 0, 7)` | Empty/null timestamps excluded; filtered to `2017-01`..`2018-08`. |
| `gmv_brl` | `mart_gs1_monthly` | `Double` (`BRL / R$`) | `$round($sum(price), 2)` per month | Orders without matching items default to `0` via `$ifNull`. |
| `delay_bucket` | `mart_ps1_delay_sla` | `String` (SLA Tier) | `$switch` on `delay_days = $dateDiff(estimated, delivered, "day")` | Malformed/null dates parsed via `$dateFromString` (`onError: null`) and excluded. |
| `delivered_reviewed_orders` | `mart_ps1_delay_sla` | `Int32` (Orders) | Count of delivered orders with valid dates and `>= 1` review | Unreviewed delivered orders excluded from satisfaction denominator. |
| `avg_rating` | `GS-1`, `PS-1`, `PS-2`, `PS-3`, `PS-5` | `Double` (`1–5` Stars) | `$round($avg(avg_order_score), 2)` | Multiple reviews per `order_id` averaged first to prevent fan-out. |
| `one_star_rate_pct` | `GS-1`, `PS-1`, `PS-2`, `PS-3`, `PS-5` | `Double` (`%`) | `(Count with avg_order_score <= 1.5 / Reviewed Count) * 100` | Captures single 1-star reviews and split `(1, 2)` multi-review orders. |
| `customer_state` | `mart_ps2_state_freight` | `String` (2-Letter UF) | `customers.customer_state` | Null/empty states excluded; states with `< 50` delivered orders excluded. |
| `freight_to_price_pct` | `mart_ps2_state_freight` | `Double` (`%`) | `$round($avg((total_freight / total_price) * 100), 1)` | Orders with `total_price <= 0` excluded to prevent divide-by-zero. |
| `product_category_name` | `mart_ps3_category_weight` | `String` (Category) | `products.product_category_name` | Missing/blank categories mapped to `"uncategorized"`; `< 30` items excluded. |
| `avg_weight_kg` | `mart_ps3_category_weight` | `Double` (`kg`) | `$round($avg(product_weight_g / 1000), 2)` | SKUs with `product_weight_g <= 0` or null excluded. |
| `avg_volume_cm3` | `mart_ps3_category_weight` | `Double` (`cm³`) | `$round($avg(length_cm * height_cm * width_cm), 0)` | Computed only when all 3 dimensions `> 0`; otherwise `null`. |
| `avg_freight_ratio_pct` | `mart_ps3_category_weight` | `Double` (`%`) | `$round($avg((freight_value / price) * 100), 1)` | Line items with `price <= 0` excluded. |
| `installments` | `mart_ps4_installments` | `Int32` (`1–12`) | `order_payments.payment_installments` | Restricted to `payment_type == "credit_card"` and `1 <= installments <= 12`. |
| `avg_payment_brl` | `mart_ps4`, `mart_ps5` | `Double` (`BRL / R$`) | `$round($avg(payment_value), 2)` | Rows with `payment_value <= 0` excluded. |
| `cancellation_rate_pct` | `mart_ps4`, `mart_ps5` | `Double` (`%`) | `(Transactions with order_status == "canceled" / Total Txns) * 100` | Joined to `orders` via `order_id`; unmatched rows excluded. |
| `payment_type` | `mart_ps5_payment_methods` | `String` (Instrument) | `credit_card`, `boleto`, `voucher`, `debit_card` | `not_defined` and zero-value rows excluded. |
| `avg_approval_hours` | `mart_ps5_payment_methods` | `Double` (`Hours`) | `$round($avg($dateDiff(purchase_ts, approved_at, "hour")), 1)` | Null/empty timestamps safely skipped via `$dateFromString`. |

---

## 5. Data Quality & Reconciliation Audit Summary

Every mart is accompanied by a standalone reconciliation pipeline (`queries/reconciliation_audits.json`) verifying that `Included Records + Excluded Records = Total Source Collection Count`:

| Mart | Source Collection | Total Source Rows | Included in Mart | Excluded Rows & Explicit Reason |
| :--- | :--- | :--- | :--- | :--- |
| `mart_gs1_monthly` | `orders` | `~99,441` | `2017-01` to `2018-08` orders | Sparse boundary months (`2016-09`..`2016-12` and `2018-09`..`2018-10`) excluded so partial months do not distort trends. |
| `mart_ps1_delay_sla` | `orders` | `~99,441` | `~95,824` delivered & reviewed orders | Non-delivered orders (`~2,971`), missing delivery dates, and unreviewed delivered orders (`~646`) excluded. |
| `mart_ps2_state_freight` | `orders` | `~99,441` | States with `>= 50` delivered orders | Non-delivered orders and small states with `< 50` delivered orders excluded for statistical stability. |
| `mart_ps3_category_weight` | `order_items` | `~112,650` | Categories with `>= 30` valid items | Zero-price/zero-weight SKUs and tiny niche categories (`< 30` items) excluded to prevent single-order outlier distortion. |
| `mart_ps4_installments` | `order_payments` | `~103,886` | `credit_card` rows (`1x`–`12x`) | Non-credit-card rows (`boleto`, `voucher`, `debit_card`) and rare `> 12` installment or zero-value rows excluded. |
| `mart_ps5_payment_methods` | `order_payments` | `~103,886` | 4 active payment types (`> 0 BRL`) | `not_defined` payment rows (`3` rows) and zero-value rows excluded. |

---

## 6. Reproducible Setup & Execution Order

### 6.1 Data Acquisition & Import
1. Download the six CSV files (`olist_orders_dataset.csv`, `olist_order_items_dataset.csv`, `olist_order_reviews_dataset.csv`, `olist_customers_dataset.csv`, `olist_order_payments_dataset.csv`, `olist_products_dataset.csv`) from Kaggle into a local `data/raw/` folder (not committed if large; see `data/README.md`).
2. Import each CSV into MongoDB Atlas (`olist_ecommerce_db`) using `mongoimport` or MongoDB Compass (`Add Data -> Import CSV`):
   ```bash
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection orders --type csv --headerline --file data/raw/olist_orders_dataset.csv
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection order_items --type csv --headerline --file data/raw/olist_order_items_dataset.csv
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection order_reviews --type csv --headerline --file data/raw/olist_order_reviews_dataset.csv
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection customers --type csv --headerline --file data/raw/olist_customers_dataset.csv
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection order_payments --type csv --headerline --file data/raw/olist_order_payments_dataset.csv
   mongoimport --uri "$MONGODB_URI" --db olist_ecommerce_db --collection products --type csv --headerline --file data/raw/olist_products_dataset.csv
   ```
   *(Note: Never commit `.env` or real MongoDB Atlas connection strings to GitHub.)*

### 6.2 Index Creation & Pipeline Execution Order
1. **Create Foreign-Key Indexes:** Run `queries/00_create_indexes.js` (or create ascending `1` indexes in Compass `Indexes` tab on `order_id`, `customer_id`, and `product_id`).
2. **Materialize Reporting Marts (in order):**
   * Run `queries/gs1_monthly_baseline.json` on `orders` -> creates `mart_gs1_monthly` (`20` documents).
   * Run `queries/ps1_delivery_sla.json` on `orders` -> creates `mart_ps1_delay_sla` (`5` documents).
   * Run `queries/ps2_state_freight.json` on `orders` -> creates `mart_ps2_state_freight` (`~22` documents).
   * Run `queries/ps3_category_weight.json` on `order_items` -> creates `mart_ps3_category_weight` (`~65` documents).
   * Run `queries/ps4_installments.json` on `order_payments` -> creates `mart_ps4_installments` (`12` documents).
   * Run `queries/ps5_payment_methods.json` on `order_payments` -> creates `mart_ps5_payment_methods` (`4` documents).
3. **Run Reconciliation Audits:** Execute `queries/reconciliation_audits.json` and compare outputs against `outputs/reconciliation_results.json`.
4. **View Dashboard:** Open the shared **MongoDB Atlas Charts** dashboard (`Olist Marketplace Fulfillment and Economics`) or inspect offline fallback captures in `dashboard/`.

---

## 7. Key Limitations & Analytical Caveats

1. **Observational Self-Selection (`PS-4`):** Customers choose their own installment plan at checkout; therefore, higher spend on `6x–12x` installments proves strong correlation rather than strict causation without an A/B checkout test.
2. **Order-Level Review Spillover (`PS-3`):** Olist collects `review_score` per `order_id` rather than per `product_id`, so multi-item baskets share a single order rating across co-purchased products.
3. **Missing Seller Origin Coordinates (`PS-2`):** Because the sellers table is outside the 6-collection schema, regional freight burden reflects destination state economics rather than exact origin-to-destination kilometer lanes.
4. **Padded Delivery Estimates (`PS-1`):** `delay_days` measures performance against Olist's conservative customer-facing estimated delivery date rather than raw carrier transit speed from seller dispatch.

---

## 8. AI Assistance Disclosure

This project was completed with the assistance of an AI coding and analytics assistant (Gemini). Specifically, the AI assistant was used to structure the MongoDB Aggregation Framework JSON pipelines (`$lookup` deduplication sub-pipelines, `$dateDiff` calculations, and `$out` reporting marts), design the reconciliation audit queries, troubleshoot MongoDB Atlas Charts axis/sorting configurations, and format the technical documentation. All pipelines were executed, validated against source record counts, and verified on MongoDB Atlas by the team members, who take full responsibility for all analytical outputs and business recommendations.

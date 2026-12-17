# Data Dictionary — Olist E-Commerce MongoDB Group Project

**Database:** `olist_ecommerce_db` (MongoDB Atlas)  
**Source Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle)  
**Project Scope:** Shared Group Baseline (`GS-1`) & Five Individual Problem Statements (`PS-1` – `PS-5`)  

---

## 1. Entity Relationships & Indexing Strategy

* **Referenced Model:** All source collections link via `order_id` (`M:1` to `orders`), `product_id`, or `customer_id`.
* **Fan-Out Prevention:** Because `order_items`, `order_payments`, and `order_reviews` can contain multiple rows per `order_id`, all aggregation pipelines roll up child collections to `order_id` grain inside correlated `$lookup` sub-pipelines before `$unwind`.
* **Recommended Indexes:** Ascending `{ order_id: 1 }` on `orders`, `order_items`, `order_payments`, and `order_reviews`.

---

## 2. Source Collections (`olist_ecommerce_db`)

### 2.1 `orders` (Parent Entity — 1 Document = 1 Order)
| Field | Type | Description / Allowed Values | Null / Missing Handling |
| :--- | :--- | :--- | :--- |
| `order_id` | String | Unique order identifier (Primary Key) | Not valid (`0` duplicates) |
| `customer_id` | String | Foreign key referencing `customers.customer_id` | Required |
| `order_status` | String | Lifecycle state (`delivered`, `shipped`, `canceled`, `invoiced`, etc.) | Filtered to `delivered` for SLA metrics |
| `order_purchase_timestamp` | String (ISO) | Timestamp when order was placed (`YYYY-MM-DD HH:MM:SS`) | Blank/null excluded in `GS-1` |
| `order_approved_at` | String (ISO) | Timestamp when payment was approved | May be empty for canceled orders |
| `order_delivered_carrier_date` | String (ISO) | Timestamp when parcel was handed to the carrier | Empty if not yet shipped |
| `order_delivered_customer_date` | String (ISO) | Actual customer delivery timestamp | Blank/null for non-delivered (`8` delivered also missing) |
| `order_estimated_delivery_date` | String (ISO) | Promised delivery date shown to the customer | Blank/null excluded in `PS-1` |

### 2.2 `order_items` (Line-Item Entity — `M:1` to `orders`)
| Field | Type | Units / Allowed Values | Null / Missing Handling |
| :--- | :--- | :--- | :--- |
| `order_id` | String | Foreign key referencing `orders.order_id` | `0` orphan references |
| `order_item_id` | Number | Sequential item number within an order (`1, 2, 3, ...`) | Required |
| `product_id` | String | Foreign key referencing `products.product_id` | Required |
| `seller_id` | String | Unique seller identifier | Required |
| `shipping_limit_date` | String (ISO) | Seller dispatch deadline | Optional |
| `price` | Number | Item merchandise price (`BRL / R$`, `> 0`) | `0` non-positive rows |
| `freight_value` | Number | Item shipping fee (`BRL / R$`, `>= 0`) | `0` negative; `383` zero-freight (free shipping) retained |

### 2.3 `order_reviews` (Review Entity — `M:1` to `orders`)
| Field | Type | Units / Allowed Values | Null / Missing Handling |
| :--- | :--- | :--- | :--- |
| `order_id` | String | Foreign key referencing `orders.order_id` | `768` orders unreviewed across all statuses |
| `review_score` | Number | Customer satisfaction score (`1` to `5` stars) | `0` invalid scores; `547` multi-review orders averaged per `order_id` |

### 2.4 `order_payments` (Payment Entity — `M:1` to `orders`)
| Field | Type | Units / Allowed Values | Null / Missing Handling |
| :--- | :--- | :--- | :--- |
| `order_id` | String | Foreign key referencing `orders.order_id` | Foreign key to `orders` |
| `payment_sequential` | Number | Sequence number for split payments on an order | Integer `>= 1` |
| `payment_type` | String | `credit_card`, `boleto`, `voucher`, `debit_card`, etc. | Used in `PS-5` |
| `payment_installments` | Number | Number of monthly installments chosen | Used in `PS-4` |
| `payment_value` | Number | Transaction amount (`BRL / R$`) | Required |

### 2.5 `customers` & `products` (Lookup Dimension Collections)
| Collection | Key Fields | Type | Description |
| :--- | :--- | :--- | :--- |
| `customers` | `customer_id`, `customer_unique_id`, `customer_state` | String | Buyer identifier and 2-letter Brazilian state code (used in `PS-2`) |
| `products` | `product_id`, `product_category_name`, `product_weight_g` | String / Number | Product category and shipping weight in grams (used in `PS-3`) |

---

## 3. Materialized Analytical Marts (`mart_*` Collections)

| Mart Collection | Problem ID | Grain / Row Count | Key Output Fields & Units |
| :--- | :--- | :--- | :--- |
| **`mart_gs1_monthly`** | **GS-1** (Shared Baseline) | `purchase_month` (`YYYY-MM`, 20 months: `2017-01` – `2018-08`) | `total_orders`, `delivered_orders`, `canceled_orders`, `gmv_brl` (`R$`), `freight_brl` (`R$`), `delivery_rate_pct` (`%`), `avg_rating` (`1–5`), `one_star_rate_pct` (`%`) |
| **`mart_ps1_delay_sla`** | **PS-1** (Ankur Sood) | `delay_bucket` (5 ordered SLA tiers) | `delivered_reviewed_orders`, `avg_delay_days` (`Days`), `avg_rating` (`1–5`), `one_star_rate_pct` (`%`), `five_star_rate_pct` (`%`) |
| **`mart_ps2_state_freight`** | **PS-2** (Chiranjeev) | `customer_state` (2-letter state code) | Order counts, average/total freight (`R$`), freight-to-price ratio (`%`), and rating metrics by state |
| **`mart_ps3_category_weight`** | **PS-3** (Anant) | Product category / weight tier | Average product weight (`g`), shipping cost (`R$`), and customer satisfaction by category |
| **`mart_ps4_installments`** | **PS-4** (Himani) | Installment count bucket | Order volume, average ticket value (`R$`), and payment value by installment tier |
| **`mart_ps5_payment_methods`** | **PS-5** (Vidhushi) | `payment_type` | Order count, total payment value (`R$`), revenue share (`%`), and average rating by payment method |

---

## 4. Metric Definitions & Formulas

* **GMV (`gmv_brl`):** Sum of `order_items.price` (`BRL / R$`), excluding shipping fees.
* **Delivery Delay (`delay_days`):** `order_delivered_customer_date - order_estimated_delivery_date` (in **Days**; negative = early, `0` = on time, positive = late).
* **Order-Level Rating (`avg_order_score`):** Mean of `order_reviews.review_score` grouped by `order_id` (`1–5` stars).
* **1-Star / Severe Dissatisfaction Rate (`one_star_rate_pct`):** `(orders with avg_order_score <= 1.5 / reviewed_orders) × 100`.
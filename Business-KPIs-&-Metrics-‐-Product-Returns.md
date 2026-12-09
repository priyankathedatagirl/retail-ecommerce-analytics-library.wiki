
# 📈 Business KPIs & Metrics – Product Returns

## 1. Purpose

This page defines the Key Performance Indicators (KPIs) we will use to investigate product returns at StyleKart.

KPIs help convert raw business data into measurable indicators that support decision-making.

## 2. Primary Business KPIs

| KPI | Definition | Business Purpose |
|---|---|---|
| Total Order Lines | Count of unique order line records | Understand sales activity |
| Returned Order Lines | Count of returned order line records | Measure return volume |
| Product Return Rate | Returned order lines / Delivered order lines × 100 | Measure the proportion of delivered items returned |
| Total Refund Amount | Sum of refund amounts | Understand the financial value of refunds |
| Average Refund Amount | Total refund amount / Returned order lines | Measure average refund per returned line |
| Category Return Rate | Returned lines in category / Delivered lines in category × 100 | Compare category performance |
| Product Return Rate | Returned lines for product / Delivered lines for product × 100 | Identify products with higher returns |
| Return Reason Distribution | Count of returns by reason | Understand why products are returned |

## 3. KPI Calculation Rules

### 3.1 Product Return Rate

Formula:

Returned Order Lines / Delivered Order Lines × 100

Example:

If 100 delivered order lines are recorded and 12 are returned:

Return Rate = (12 / 100) × 100 = 12%

### 3.2 Total Refund Amount

Formula:

Sum of Refund Amount

Business question:

How much money has StyleKart refunded for returned products?

### 3.3 Average Refund Amount

Formula:

Total Refund Amount / Number of Returned Order Lines

Business question:

What is the average refund value per returned order line?

### 3.4 Category Return Rate

Formula:

Returned Order Lines in a Category / Delivered Order Lines in that Category × 100

Business question:

Which product categories have relatively higher return rates?

### 3.5 Return Reason Distribution

Formula:

Number of returned order lines for a reason / Total returned order lines × 100

Business question:

What proportion of returns are associated with each reported reason?

## 4. KPI Interpretation Guidelines

- A high return rate may indicate a product, sizing, quality or customer-experience issue.
- A high refund amount indicates greater refund exposure, but does not automatically mean poor performance.
- Category return rates should be compared using percentages rather than return counts alone.
- Small product volumes should be interpreted carefully.
- Return reasons reflect reported reasons and may not establish the actual cause.

## 5. Data Requirements

The following fields are required for our KPI calculations:

- order_id
- product_id
- category
- quantity
- unit_price
- delivery_date
- return_status
- return_reason
- refund_amount

## 6. Important Calculation Assumptions

1. One row represents one product line within an order.
2. Return rate will be calculated using delivered order lines as the denominator.
3. Returned order lines will be counted once per product line.
4. Category and product return rates will use the same denominator logic.
5. Refund amount will be summed from the refund_amount field.
6. Returned items with missing delivery information will be investigated before KPI calculation.
7. The first version of this project measures return rates by order line, not by individual physical units.

## 7. Planned Dashboard KPIs

Our Power BI dashboard will include:

- Total Order Lines
- Returned Order Lines
- Product Return Rate
- Total Refund Amount
- Average Refund Amount
- Category-wise Return Rate
- Return Reason Distribution
- Product-wise Return Rate

## 8. Expected Outcome

These KPIs will help us understand the scale of product returns, identify areas requiring investigation and support evidence-based business recommendations.

---

**Retail Analytics Lab | Case Study 01**

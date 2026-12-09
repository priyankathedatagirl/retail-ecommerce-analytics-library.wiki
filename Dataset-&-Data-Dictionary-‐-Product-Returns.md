
# 📊 Dataset & Data Dictionary – Product Returns

## 1. Purpose

This page defines the dataset required to investigate product returns at StyleKart.

Before starting data analysis, a Data Analyst must understand:
- What data is available?
- What does each column represent?
- What does one row represent?
- Which fields are required for business calculations?

## 2. Dataset Overview

**Business:** StyleKart (Fictional Online Fashion Retailer)

**Industry:** Retail & E-commerce

**Dataset Type:** Synthetic Practice Dataset

**Primary Use:** Product Returns Analysis

**Planned Tools:** Excel, SQL and Power BI

## 3. Dataset Structure

For our first version, we will use one consolidated dataset.

**Data Grain:** One row represents one product line within an order.

For example, if a customer orders three different products, the order can have three separate rows.

This structure will help us analyse product-level and category-level returns.

## 4. Data Dictionary

| Column Name | Description | Data Type |
|---|---|---|
| order_id | Unique identifier for an order | Text |
| order_date | Date when the order was placed | Date |
| customer_id | Unique customer identifier | Text |
| customer_segment | Customer category or segment | Text |
| product_id | Unique product identifier | Text |
| product_name | Name of the purchased product | Text |
| category | Product category | Text |
| sub_category | Product sub-category | Text |
| size | Product size | Text |
| quantity | Number of units ordered | Integer |
| unit_price | Price per product unit | Decimal |
| discount_percent | Discount applied to the product | Decimal |
| delivery_date | Date when the product was delivered | Date |
| return_status | Whether the product was returned | Text |
| return_date | Date when the product was returned | Date |
| return_reason | Reason reported for the return | Text |
| refund_amount | Amount refunded to the customer | Decimal |

## 5. Important Business Rules

1. Each row represents one order line item.
2. Order IDs may repeat when an order contains multiple products.
3. Product IDs may repeat across different orders.
4. Return status will contain clearly defined values such as Returned and Not Returned.
5. Return date and return reason may be blank for products that were not returned.
6. Refund amount should be zero for products that were not returned.
7. Missing values must be checked before analysis.
8. Synthetic data must never be described as actual company data.

## 6. Data Quality Checks

We will check:

- Duplicate order line records.
- Missing customer and product IDs.
- Invalid order or delivery dates.
- Negative or zero quantities.
- Invalid prices and discount values.
- Inconsistent return status values.
- Missing return reasons for returned products.
- Refund amounts that do not match the business rules.

## 7. Planned Dataset Analysis

Using this dataset, we aim to investigate:

- Total order lines.
- Returned order lines.
- Product return rate.
- Category-wise return rate.
- Product-wise return rate.
- Common return reasons.
- Total refund amount.
- Delivery time patterns.

## 8. Future Dataset Expansion

After completing the first analysis, we may create separate tables for:

- Customers
- Products
- Orders
- Returns

This will allow us to practise relational database concepts and SQL joins.

## 9. Dataset Status

**Current Status:** Dataset structure defined.

**Next Activity:** Generate a synthetic practice dataset and validate its quality before analysis.

---

**Retail Analytics Lab | Case Study 01**

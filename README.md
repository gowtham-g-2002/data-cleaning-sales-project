<div align="center">

# 🧹 Sales Data Quality Pipeline

**From 12,550 messy rows to 11,387 validated ones: a rule-driven pandas cleaning project.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-success?style=for-the-badge)

</div>

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Results at a Glance](#-results-at-a-glance)
- [Problems in the Raw Data](#-problems-in-the-raw-data)
- [Before and After](#-before-and-after)
- [Pipeline](#-pipeline)
- [Design Decisions](#-design-decisions)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Skills Demonstrated](#-skills-demonstrated)
- [Next Steps](#-next-steps)
- [Author](#-author)

---

## 🎯 Overview

Real-world data is rarely clean. This project takes a deliberately messy retail
sales file (**12,550 rows, 17 columns**) and builds a **reproducible, rule-driven
pipeline** that:

- standardises headers, text, numbers and dates
- validates contact details
- removes duplicates
- applies business rules, **rejecting unrecoverable rows with a reason** instead of silently deleting them
- imputes recoverable values and **flags every assumption**
- proves the output is correct with automated checks

It is delivered two ways: a production-style **Python script** and a step-by-step
**Jupyter notebook** that shows the data before and after every step.

---

## 📊 Results at a Glance

| Metric | Value |
|---|---:|
| Raw rows | 12,550 |
| Duplicate orders removed | 550 |
| Rows rejected (quarantined with reason) | 613 |
| **Clean rows** | **11,387** |
| Distinct cities | 80 → **8** |
| Distinct payment modes | 38 → **5** |
| Distinct categories | 49 → **5** |
| Distinct delivery statuses | 47 → **5** |
| Validation checks passed | ✅ All |

<details>
<summary><b>Why were rows rejected?</b></summary>

| Reason | Rows |
|---|---:|
| Missing quantity | 241 |
| Missing or invalid order date | 150 |
| Invalid quantity (≤ 0 or > 100) | 144 |
| Unknown product | 37 |
| Order date outside 2024 to 2025 | 25 |
| Discount above 50% | 16 |

</details>

Full log: [reports/data_quality_report.md](reports/data_quality_report.md)

---

## 🧨 Problems in the Raw Data

| Area | Examples |
|---|---|
| **Headers** | `" Order Date"`, `"Unit Price (INR)"`, `"CUSTOMER NAME"` |
| **Dates** | 4 mixed formats, impossible dates, future dates, shipped before ordered |
| **Numbers** | `"₹1,250.00"`, `"Rs. 47"`, `"five"`, `"10%"`, negatives, quantity 9999 |
| **Text** | `CHENNAI`, `Madras`, `Chenai`, `Deliverd`, `Gpay` / `PhonePe` / `UPI` |
| **Contacts** | invalid emails, 5-digit phone numbers, `+91` and `0` prefixes |
| **Missing values** | blanks, `N/A`, `null`, `-`, `unknown` |
| **Duplicates** | exact copies and `ord105618` vs `ORD105618` |

---

## 🔄 Before and After

| Field | ❌ Messy | ✅ Clean |
|---|---|---|
| Column name | `" Order Date"` | `order_date` |
| Date | `Sep 22, 2024` / `18/08/2025` | `2024-09-22` / `2025-08-18` |
| Price | `Rs. 47` / `₹1,250.00` | `47.00` / `1250.00` |
| Quantity | `five` / `3 pcs` | `5` / `3` |
| Discount | `10%` / `10` / `0.1` | `0.10` |
| City | `chennai.` / `Madras` / `Chenai` | `Chennai` |
| Payment | `Gpay` / `PhonePe` | `UPI` |
| Status | `Deliverd` / `DELIVERED

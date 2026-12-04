# Student Performance EDA & Duka Electronics Board Report

This repository contains the exploratory data analysis, chart makeover, 4-panel board report, and interactive Looker Studio dashboard documentation for **Engagement 2**.

## 4-Panel Board Report
![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

## 5 Key EDA Insights (Duka Electronics H1 2026)
1. **Total H1 Revenue:** Across 1,000 orders (`2026-01-01` to `2026-06-29`), Duka Electronics generated **KES 71,792,500** in total revenue (`seed 2026`).
2. **Branch Concentration:** **Nairobi** leads all five branches with **KES 26,106,100** (**36.36%** share) across 376 orders, followed by **Mombasa** (**KES 14,003,700**), **Nakuru** (**KES 11,970,400**), **Kisumu** (**KES 10,868,100**), and **Eldoret** (**KES 8,844,200**).
3. **Revenue vs. Unit Volume by Product:** **Laptops** generate the highest revenue at **KES 41,535,000** (**57.85%** share, 639 units), while **Tablets** lead unit volume with **691 units** (**KES 19,348,000**).
4. **Monthly Trajectory:** Monthly revenue rises to a peak in **April 2026** at **KES 13,518,300** before softening to **KES 10,903,400** in **June 2026** (**-19.34%** from April to June).
5. **Channel Mix:** **In-store** leads sales channels with **KES 40,969,200** across 579 orders, ahead of **Online** (**KES 22,786,100**, 320 orders) and **Phone order** (**KES 8,037,200**, 101 orders).

## Board Summary
Across H1 2026 (Jan–Jun 2026), Duka Electronics generated **KES 71,792,500** across 1,000 orders, anchored by **Nairobi** (**KES 26,106,100**; 36.36% of revenue) and **In-store** sales (**KES 40,969,200**; 579 orders). **Laptops** are the primary revenue engine at **KES 41,535,000** (57.85% of revenue across 639 units), whereas **Tablets** move the highest volume at 691 units (**KES 19,348,000**). Revenue climbed to a high in **April** at **KES 13,518,300** before easing to **KES 10,903,400** in **June** (-19.34% from April's peak). For the board, near-term priorities should focus on protecting flagship **Laptop** and **In-store** execution in **Nairobi** and **Mombasa** (**KES 14,003,700**), supporting high-unit **Tablet** and **Online** (**KES 22,786,100**) conversion, and investigating the late-Q2 dip between April and June to stabilize second-half momentum.

## Deliverables & Links
* **Interactive Dashboard:** See [dashboard.md](dashboard.md) for the live Looker Studio link and screenshots.
* **Data & Notebooks:** `generate_data.py`, `student_eda.ipynb`, `board_report.ipynb`, `figures/before.png`, `figures/after.png`, `figures/dashboard_overview.png`, `figures/dashboard_filtered.png`, and `reports/duka_board_report.png`.

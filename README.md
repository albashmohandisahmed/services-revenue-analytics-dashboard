# 💼 Services Revenue Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Service_Analytics-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-green?style=for-the-badge)
![Author](https://img.shields.io/badge/Author-Ahmed_Mohamed-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

---

## 📌 Executive Summary

The **Services Revenue Analytics Dashboard** is a specialized Business Intelligence tool developed in **Power BI** for multi-branch service organizations. It provides comprehensive visibility into revenue streams, total service volume delivered, billable operational hours, active client accounts, branch efficiency, regional variance, and department-level revenue performance.

By structuring raw client service transactions and branch lookup tables into a clean semantic model, this solution equips operations managers and client leads with key indicators such as **Average Revenue per Service**, **Average Revenue per Client**, and **Billable Hour Utilization**.

---

## 🖼️ Visual Preview & Media Assets

### 📊 Interactive Dashboard Snapshot
![Services Revenue Analytics Dashboard](dashboard.png)

### 📄 Executive PDF Report & Video Demonstration
- 📄 **[Download / View PDF Executive Report](report.pdf)** - Full analytical documentation and branch breakdowns.
- 🎥 **[Watch MP4 Video Demo Walkthrough](demo.mp4)** - Interactive video walkthrough illustrating service filtering and branch performance.

---

## 🎯 Business Problem & Core Objectives

Service businesses face distinct analytical challenges compared to traditional product retail:
1. **Client Value Identification**: Which client accounts contribute the highest share of total revenue versus total operational service hours?
2. **Branch & Regional Benchmarking**: How do branch offices across regions perform in billable service volume and hourly rates?
3. **Department Revenue Breakdown**: Which service departments drive growth, and where are operational hours underutilized?

---

## 🏗️ Data Architecture & Star Schema Model

The dataset consists of `Services_data`, `Branch_data`, and a dedicated `Dim_Calendar` table modeled in **Power Query**:

```
                       ┌──────────────────────┐
                       │     Dim_Calendar     │
                       └──────────┬───────────┘
                                  │ (1:N)
 ┌─────────────────┐   (1:N)   ┌──┴───────────┐   (N:1)   ┌─────────────────┐
 │   Dim_Branch    ├──────────►│ Fact_Services│◄──────────┤   Dim_Client    │
 └─────────────────┘           └──────────────┘           └─────────────────┘
```

---

## 📐 Key DAX Measures

```dax
// 1. Total Service Revenue
Total Revenue = SUM(Fact_Services[RevenueAmount])

// 2. Total Services Completed
Total Services = COUNTROWS(Fact_Services)

// 3. Total Billable Hours
Total Hours = SUM(Fact_Services[ServiceHours])

// 4. Active Clients Count
Active Clients = DISTINCTCOUNT(Fact_Services[ClientID])

// 5. Average Revenue Per Service
Avg Revenue Per Service = DIVIDE([Total Revenue], [Total Services], 0)

// 6. Average Revenue Per Client
Avg Revenue Per Client = DIVIDE([Total Revenue], [Active Clients], 0)

// 7. Average Hourly Rate
Avg Hourly Revenue = DIVIDE([Total Revenue], [Total Hours], 0)
```

---

## 📈 Dashboard Structure & Analytical Views

1. **Executive Overview Page**:
   - Macro KPIs: Total Revenue, Total Services, Operational Hours, Active Clients, Avg Revenue/Service.
   - Monthly and quarterly revenue trajectory with department contribution charts.

2. **Branch & Service Performance Page**:
   - Regional branch rankings by revenue volume and average hourly yield.
   - Breakdown of service hours vs. revenue generated across distinct service categories.

3. **Client Concentration & Detail Analysis Page**:
   - Top 10 Client accounts by overall revenue contribution.
   - Detailed client ledger matrix with search, category filtering, and export capabilities.

---

## 💡 Key Business Recommendations

- **Client Portfolio Optimization**: Focus client success teams on expanding contracts with high average revenue per client.
- **Resource Allocation**: Reassign billable staff from low-yielding service lines to departments with superior average hourly rates.
- **Branch Standardization**: Benchmark best practices from top-performing branches to elevate underperforming locations.

---

## 🛠️ How to Open & Run

1. Clone this repository:
   ```bash
   git clone https://github.com/albashmohandisahmed/services-revenue-analytics-dashboard.git
   ```
2. Open `dashboard.png` or `report.pdf` to inspect the visualization layouts.
3. Review `demo.mp4` for a full video walkthrough.

---

## 👨‍💻 Author & Contact

**Ahmed Mohamed Abd El Hamid**  
*Data Analyst | Business Intelligence Analyst*  
📍 Cairo, Egypt  
📧 **Email**: [albashmohandisahmed@gmail.com](mailto:albashmohandisahmed@gmail.com)  
🔗 **LinkedIn**: [linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali](https://linkedin.com/in/ahmed-mohamed-abd-el-hamid-ali)  
🐙 **GitHub**: [github.com/albashmohandisahmed](https://github.com/albashmohandisahmed)

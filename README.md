# Quality Audit Dashboard (Power BI)

An interactive **3-page Power BI dashboard** built to monitor operational quality, sampling coverage, defects, fatal errors, and performance across employees, supervisors, auditors, and work locations (Jan–Aug 2020).

---

## 📌 Business Objectives
- Track overall **audit volume, sampling coverage, defect rate, and fatal error rate** in real time.
- Identify **monthly spikes in fatal errors** and compare quality volume across **supervisors**.
- Spot high-volume/high-defect employee outliers using **Samples vs. Defects** scatter analysis and geographic **Work Location** mapping.
- Benchmark **auditor sampling consistency** and rank **employee quality performance** fairly.  

---

## 📊 Key Metrics Snapshot (Jan–Aug 2020)
| Metric | Value | Definition |
| :--- | :---: | :--- |
| **Total Tasks** | 130,899 | Total operational tasks completed |
| **Total Samples** | 9,860 | Tasks selected for quality audit |
| **Sampling %** | 7.53% | `Total Samples / Total Tasks` |
| **Total Defects** | 1,984 | Defective samples identified |
| **Defect %** | 20.12% | `Total Defects / Total Samples` |
| **Total Fatal Errors** | 801 | Critical errors (subset of defects) |
| **Fatal Error %** | 8.12% | `Total Fatal Errors / Total Samples` |
| **Quality Score** | 7,876 | `Total Samples - Total Defects` (Defect-free samples) |
| **Quality Score %** | 79.88% | `Quality Score / Total Samples` |
| **Non-Fatal Defects** | 1,183 | `Total Defects - Total Fatal Errors` |
| **Fatal Share of Defects %** | 40.37% | `Total Fatal Errors / Total Defects` |
| **Weighted Quality Score** | 7,075 | `MAX(0, Total Samples - (Total Defects + Total Fatal Errors))` |
| **Weighted Quality Score %** | 71.75% | `Weighted Quality Score / Total Samples` |
| **Avg Samples / Audit** | 4.49 | Average samples audited per record |

---

## 🖼️ Dashboard Pages

### 1. Executive Overview (`Over-View`)
- **9 Core KPI Cards:** Tasks, Samples, Sampling %, Defects, Defect %, Fatal Errors, Fatal Error %, Quality Score, and Quality Score %.
- **Monthly Trend (Area Chart):** Fatal errors peaked in **March (111)** and stabilized around **96** in July–August.
- **Supervisor Breakdown (Donut Chart):** Volume-weighted Quality Score across **William (3,619 | 45.95%)**, **PK (2,552 | 32.40%)**, and **Jack (1,705 | 21.65%)**.

![Executive Overview](screenshots/01_overview.png)

### 2. Location & Employee Defect Analysis (`Analysis`)
- **3 Risk KPI Cards:** Non-Fatal Defects (`1,183`), Fatal Share of Defects % (`40.37%`), and Weighted Quality Score (`7,075`).
- **Scatter Chart:** Samples vs. Defects by Employee, colored by Supervisor.
- **Geo Map:** Quality Score distribution across **New York, Chicago, Houston, and Los Angeles**.

![Location & Employee Defect Analysis](screenshots/02_analysis.png)

### 3. Auditor Sampling & Employee Quality Performance (`Performance`)
- **3 Benchmark KPI Cards:** Top Employee Quality Score % (**Dalton Shaw – 81.04%**), Weighted Quality Score % (`71.75%`), and Avg Samples per Audit (`4.49`).
- **Bar Chart (Auditors):** Sampling % comparison — **Noel (7.78%)**, **Neha (7.45%)**, **Karla (7.37%)**.
- **Bar Chart (Employees):** Ranked Quality Score % from **Dalton Shaw (81.04%)** to **Henrietta O'Connor (79.33%)**.

![Auditor Sampling & Employee Quality Performance](screenshots/03_performance.png)

---

## 🗂️ Data Model & Tools
- **Tools:** Power BI Desktop, Power Query, DAX, Microsoft Excel
- **Dataset:** 3 tables — `Quality Data` (2,196 rows), `Emp Master` (9 employees, 3 supervisors, 4 cities), and `Auditors` (3 auditors).
- **Relationships:** Star-schema `1:*` single-direction links on `Emp ID` and `Auditor ID`.
- **Power Query Prep:** Extracted `Quarter`, `MonthNum`, and `Month Name` from `Date` (sorted chronologically via `Sort by column`), verified data types, and standardized column names.
- **Interactivity:** Synced **Quarter** and **Month** slicers across all 3 pages, Page Navigator buttons, cross-filtering, and exact whole-number formatting (`Display units: None`).

---

## 📂 How to Use
1. Clone or download this repository.
2. Open `dashboard/Quality_Audit_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted for the data path, update the source file path in **Transform data → Data source settings** to `data/Sample Data.xlsx`.
4. Click **Refresh** and explore using the **Quarter** / **Month** slicers and top-right navigation buttons.

---

## 👤 Author
**Utsav Modi**  
Business & Data Analytics | Power BI • SQL • Python • Excel  
- GitHub: [@BusinessAnalyst-Modi](https://github.com/BusinessAnalyst-Modi)
- LinkedIn: [linkedin.com/in/modi-mba-professional-data-analyst](https://www.linkedin.com/in/modi-mba-professional-data-analyst)  

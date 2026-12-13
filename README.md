# Branch Operations & Customer Queue Efficiency Dashboard

An end-to-end retail banking operations analytics project built with **Power Query** and **Microsoft Power BI**. Using a 10,000-row queue management dataset modeled on five Greater Accra bank branches, this project demonstrates data quality auditing, ETL transformation, Star Schema modeling, custom DAX measures, and executive dashboard design.

![Dashboard Preview](./dashboard-preview.png)

---

## Business Problem & Objectives
Retail bank branches face a constant trade-off between staffing costs and customer wait times. High wait times erode customer satisfaction, increase queue abandonment, and push branches below Service Level Agreement (SLA) targets.

This dashboard was built to answer four operational questions:
1. **Branch Performance:** Which branches fall below the 80% SLA compliance threshold (served within 10 minutes) and experience the longest wait times?
2. **Intraday & Weekly Demand:** Which hours of the day and days of the week generate peak customer foot traffic?
3. **Service Mix Bottlenecks:** Which transaction types drive ticket volume versus prolonged counter service duration?
4. **Data Integrity:** How can messy queue-system logs (clock drift, unclosed tickets, off-hours entries) be cleaned and audited without distorting operational KPIs?

---

## Dataset & Deliberate Data Quality Challenges
The dataset comprises **10,000 queue ticket records** across five branches (`Makola`, `Spintex`, `Osu`, `East Legon`, and `Tema`) and six service categories (`Cash Deposit`, `Withdrawal`, `Account Inquiry`, `FX / International Transfer`, `Account Opening`, and `General / Unspecified`).

To reflect real-world banking operations data, the raw log includes deliberate anomalies handled during ETL:
- **Negative Wait Times (Clock Drift):** Terminal clock desynchronization produced negative differences between arrival and service start timestamps.
- **Out-of-Hours Timestamps:** Corrupted arrival timestamps outside standard operating hours (`08:00–16:30`) created artificial multi-hour wait spikes.
- **Unclosed / Abandoned Tickets:** Missing `Service_End_Time` values on abandoned or incomplete sessions.
- **Inconsistent Text & Null Categories:** Mixed casing, trailing whitespace, and blank service labels.

---

## ETL, Data Modeling & DAX Architecture

### 1. Power Query Transformations
- Standardized text casing and trimmed whitespace across `Branch_Name`, `Service_Category`, and `Queue_Status`.
- Created **`Raw_Wait_Mins`** alongside **`Clean_Wait_Mins`** (clamping negative clock-drift values to `0` while preserving raw values for auditability).
- Engineered rule-based audit flag columns—**`Clock_Anomaly`**, **`Hours_Flag`** (`Within Hours` vs. `Outside Hours`), and **`Duration_Flag`**—so anomalous records can be isolated or inspected without deleting source rows.

### 2. Data Model (Star Schema)
- Built a dedicated **`Calendar`** dimension table (`Date`, `Month Name`, `Day of Week`, `Day Sort`) linked via a one-to-many relationship to `Arrival_Date`.
- Isolated all calculations inside a dedicated **`Key Measures`** table and hid raw/helper columns from Report View for a clean user interface.

### 3. Core DAX Measures
- **Total Tickets:** Count of all issued queue tickets (`10,000`).
- **Served Tickets:** Count of completed customer sessions (`9,222`).
- **Avg Wait Time (Mins):** Mean queue wait time (`9.33 mins`).
- **SLA Compliance %:** Share of served tickets attended within the 10-minute SLA target (`77.04%`).
- **Avg Service Time (Mins):** Mean teller handling duration across valid completed sessions (`8.78 mins`).
- **Abandonment Rate %:** Share of total tickets abandoned prior to service (`7.78%`).

---

## Key Analytical Insights
- **Branch Divergence:** **Makola** recorded the highest average wait time (**10.6 mins**) and lowest SLA compliance (**68.00%**), whereas **East Legon** (**8.5 mins**, **83.60% SLA**) and **Tema** (**7.8 mins**, **80.98% SLA**) consistently met the 80% target.
- **Morning Rush Peak:** Foot traffic surges sharply between **09:00 and 11:00**, peaking at **10:00 AM (1,784 tickets)**, with a secondary early-afternoon wave between **13:00 and 14:00**.
- **Volume vs. Complexity Split:** **Cash Deposit (27.94%)** and **Withdrawal (26.44%)** generate over half of served ticket volume with fast counter times (`6–7 mins`), whereas **Account Opening (16 mins)** and **FX / International Transfer (14 mins)** take more than twice as long per customer.
- **Steady Weekday Demand:** Daily demand remains consistent across Monday–Friday (`1.9K–2.1K` tickets/day), indicating that staffing adjustments should target **intraday peak hours** rather than specific weekdays.

---

## Operational Recommendations
1. **Dynamic Morning Shift Staggering:** Reallocate cross-trained staff to frontline teller windows between **08:45 AM and 11:30 AM**, especially at **Makola** and **Spintex**.
2. **Express vs. Complex Queue Routing:** Separate high-volume, short-duration transactions (`Cash Deposit`, `Withdrawal`) from complex advisory desks (`Account Opening`, `FX / International Transfer`) so long sessions do not block routine queue flow.
3. **Terminal Clock Sync Audit:** Schedule automated NTP time synchronization across branch ticket dispensers and teller workstations to eliminate negative clock-drift anomalies at the source.

---

## Tools Used
- **Power Query (M):** Data cleaning, anomaly flagging, schema standardization
- **Power BI Desktop:** Star Schema modeling, DAX measures, interactive visual design

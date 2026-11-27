# tawarruq-kuwait-cars-dashboard
Interactive Microsoft Excel dashboard analyzing H1 2026 automotive credit facilities &amp; installment collections ($149.3K total collection, $42.2K profit, 26% margin) for Tawarruq Company in Kuwait, featuring PivotCharts, KPI cards, and dynamic duration &amp; month slicers.
# 🚗 Tawarruq Kuwait — H1 2026 Automotive Credit Facilities Analysis & Dashboard

### تحليل عقود التمويل للنصف الأول 2026 — شركة تورق للتسهيلات (الكويت)

## 📌 Project Overview

This end-to-end Business Intelligence project delivers an **Executive H1 2026 Contract Analysis Report** and an interactive **Microsoft Excel Dashboard** for **Tawarruq Credit Facilities Company (شركة تورق للتسهيلات)** in Kuwait. Covering **44 newly originated commercial vehicle financing contracts** from **January to June 2026**, the analysis evaluates sales volume, financed capital, expected installment collections, partner profit projections, portfolio concentration risk, and data quality governance.

> **Key Analytical Distinction:** This Phase 1 analysis covers **Contract Origination (Issuance)** data—meaning all collection and profit figures represent **expected (theoretical) returns** upon full installment completion, distinct from actual realized cash collection (which is scoped for Phase 2 upon delivery of the payment ledger).

## 🖼️ Dashboard Preview

> *Note: Make sure your dashboard screenshot is named `tawarruq_kuwait_dashboard.png` in the repository root, or replace the link above with a GitHub-hosted image URL.*

## 🎯 Executive KPIs (H1 2026)

| Metric | Arabic Label | Value | Description | 
| ----- | ----- | ----- | ----- | 
| **Total New Contracts** | إجمالي عدد العقود | **44** | New vehicle financing contracts originated (Jan–Jun 2026). | 
| **Total Sales Value** | إجمالي قيمة المبيعات | **158,830 KWD** | Gross vehicle purchase value across all 44 contracts. | 
| **Total Down Payments** | إجمالي المقدم | **51,680 KWD** | Upfront customer deposits (**27.7%** average down payment ratio). | 
| **Total Financed Capital** | إجمالي التمويل الممنوح | **107,150 KWD** | Net principal financed by the company (`Sales - Down Payments`). | 
| **Expected Collection** | إجمالي التحصيل المتوقع | **149,376 KWD** | Total expected installments upon full maturity (`Monthly Installment × Term`). | 
| **Expected Net Profit** | إجمالي الربح المتوقع | **42,226 KWD** | Total expected return (**25.7%** avg. contract profit rate; **39.4%** margin on capital). | 
| **Expected Partner Profit** | الربح المتوقع للشريك | **45,131.25 KWD** | Projected partner return calculated at $25\%$ annualized rate pro-rated by contract term. | 

## 🎛️ Interactive Dashboard Features

* **Installment Duration Slicer (`مدة القسط`):** Dynamically slices portfolio metrics across `12`, `18`, `24`, and `36`-month terms.

* **Month Slicer (`شهر`):** Filters origination volume, financed capital, and expected returns across Months 1–6 (Jan–Jun 2026).

* **Executive Visuals:** Monthly origination trends, acquisition channel breakdown, business sector distribution, vehicle make mix, and top-contract risk views.

## 📈 Deep-Dive Analysis & Key Insights

### 1. Monthly Origination Performance (Jan–Jun 2026)

| Month | Contracts | Purchase Price (KWD) | Down Payment (KWD) | Financed Capital (KWD) | Expected Collection (KWD) | Expected Profit (KWD) | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| **January** | 9 | 31,200 | 8,050 | 23,150 | 33,156 | 10,006 | 
| **February** | 5 | 13,450 | 3,200 | 10,250 | 14,280 | 4,030 | 
| **March** | 7 | 41,700 | 17,400 | **24,300** | **35,130** | **10,830** | 
| **April** | 5 | 15,000 | 3,300 | 11,700 | 17,016 | 5,316 | 
| **May** | 8 | 19,150 | 4,400 | 14,750 | 21,090 | 6,340 | 
| **June** | **10** | 38,330 | 15,330 | 23,000 | 28,704 | 5,704 | 
| **Total** | **44** | **158,830** | **51,680** | **107,150** | **149,376** | **42,226** | 

* **Key Takeaway:** Contract volume peaked in **June (10 contracts)** and **January (9 contracts)**, while **March** recorded the highest financed capital (**24,300 KWD**) and expected profit (**10,830 KWD**). **February** and **April** marked the slowest origination months (5 contracts each).

### 2. Installment Term & Duration Risk Analysis (`مدة التسديد`)

| Term | Contracts | % of Contracts | Financed Capital (KWD) | Expected Collection (KWD) | Expected Profit (KWD) | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **12 Months** | 23 | **52%** | 40,850 | 50,964 | 10,114 | 
| **18 Months** | 7 | **16%** | 20,850 | 28,620 | 7,770 | 
| **24 Months** | 11 | **25%** | 27,950 | 41,856 | 13,906 | 
| **36 Months** | 3 | **7%** | 17,500 | 27,936 | 10,436 | 
| **Total** | **44** | **100%** | **107,150** | **149,376** | **42,226** | 

* **Long-Term Exposure:** While short-term **12-month** contracts make up over half of deal volume (**52%**), longer-term **24- and 36-month** contracts represent **32%** of contracts (14 deals) yet concentrate **41% (45,450 KWD)** of total financed capital—carrying higher credit duration exposure.

### 3. Capital Concentration Risk (Top 10 Contracts)

* The **Top 10 contracts** alone account for **45,100 KWD** out of **107,150 KWD** (**42.1%** of total financed capital), with the top 3 individual deals (5,500–6,000 KWD each, all on 36-month terms) representing **17,500 KWD** (**16.3%** of the entire H1 portfolio).

* *Client names are anonymized in this public repository to maintain strict corporate confidentiality.*

### 4. Acquisition Channels (`خط الإنتاج`) & Commercial Sectors

* **Cleaned Channel Split:**

  * **Market (`السوق`):** 24 contracts (**55%**)

  * **Portfolio (`المحفظة`):** 13 contracts (**30%**)

  * **Office (`المكتب`):** 4 contracts (**9%**)

  * **Hybrid Channels (`المكتب/المحفظة` & `المحفظة/وكالة`):** 3 contracts (**6%**)

* **Sector Concentration:** Commercial water-tanker distribution accounts for **59%** of expected collections (**45%** Al-Mutlaa Water Distribution + **14%** General Water Distribution), followed by **Amghara Ceramics (15%)**, **Camel Transport (15%)**, and **Carpentry/Furniture (11%)**.

### 5. Partner Profit Projection Formula

Calculated using the agreed annualized partner yield of **250 KWD per 1,000 KWD/year (**$25\%$**)**, pro-rated by actual capital deployment duration:

$$
\text{Partner Profit} = \text{Financed Capital} \times 0.25 \times \left(\frac{\text{Installment Duration (Months)}}{12}\right)
$$

Total projected partner return across H1 2026 originations equals **45,131.25 KWD**.

## 🔍 Data Quality Audit Findings

A dedicated data audit uncovered three critical source-data issues documented for remediation:

1. **Ambiguous Tracking Field (`التتبع`):** Contains inconsistent data types—text (`عندالتركيب`) across Jan–Mar (21 contracts) versus numeric values (`0` or `24`) across Apr–Jun (23 contracts)—excluded from analysis until operational definition is confirmed.

2. **Invalid Date Entry:** Contract `#2499` contains a malformed date string (`10/202026`), flagged for immediate source correction.

3. **Unstandardized Categorical Text:** Duplicate spellings and trailing spaces in `خط الإنتاج` (e.g., `سوق` vs. `السوق`) and `نوع السيارة` were cleaned and standardized for reporting, with Excel Data Validation dropdowns recommended going forward.

## 🚀 Phase 2 Roadmap & Executive Action Plan

To unlock **actual realized collection tracking**, **delinquency aging (`PAR30 / PAR60 / PAR90`)**, and **collection shortfall analysis** in **Power BI**, a dedicated Payment Ledger table is required with five core fields:

```
Payment_Ledger Schema:
- Contract_ID (Foreign Key -> Contracts Table)
- Due_Date
- Actual_Payment_Date (Blank if unpaid)
- Scheduled_Installment_Amount
- Actual_Collected_Amount

```

### Prioritized Action Plan

| Priority | Action Item | Timeline | Success KPI | 
| ----- | ----- | ----- | ----- | 
| **Urgent** | Launch a unified actual payment ledger (Date + Amount per contract) | 7 Days | 100% contract payment coverage | 
| **Urgent** | Correct invalid date on Contract `#2499` in source file | 3 Days | Verified clean date in source | 
| **High** | Define & standardize the `التتبع` (Tracking) field | 7 Days | Approved field specification | 
| **High** | Weekly monitoring of Top 10 financed contracts (42.1% of capital) | Weekly | Up-to-date repayment status | 
| **Strategic** | Enforce dropdown lists for Channel, Vehicle Make, and Sector | 14 Days | Zero text duplication in inputs | 
| **Strategic** | Integrate Payment Ledger into Power BI for PAR30/60/90 tracking | Upon Delivery | Full 8-metric BI suite active | 

## 🛠️ Tools & Skills Demonstrated

* **Tools:** Microsoft Excel (PivotTables, PivotCharts, Slicers, KPI Cards), Executive BI Reporting, Data Quality Auditing, Power BI Schema Design.

* **Domain Skills:** Credit Risk Concentration Analysis, Financial Modeling (KWD), Portfolio Duration Analysis, Stakeholder Action Planning.

## 📬 Contact

Prepared & Supervised by **Mohamed Essam** (Data Engineer / BI Analyst) – feel free to connect!

* **LinkedIn:** [Mohamed Essam](https://www.linkedin.com/in/mohamed-essam-009a2132a)

* **GitHub:** [me4094163-code](https://github.com/me4094163-code)

* **Email:** [Me4094163@gmail.com](mailto:Me4094163@gmail.com)
* 

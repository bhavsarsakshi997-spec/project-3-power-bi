<img src="images/banner.svg" width="100%" alt="Banking Performance Dashboard">

<div align="center">

# 🏦 HDFC Bank – Banking Performance Overview

**Data-driven insights for smarter decisions**

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-107C41?style=for-the-badge)
![Model](https://img.shields.io/badge/Data%20Model-7%20Tables-004C8F?style=for-the-badge)
![Pages](https://img.shields.io/badge/Home%20%2B%203%20Dashboards-E31837?style=for-the-badge)

[🏠 Home](#-home-page) • [💰 Deposits](#-1-deposits-vs-targets) • [📑 Loans](#-2-loan-portfolio-breakdown) • [🏢 Branches](#-3-branch-performance) • [🧹 Power Query](#-data-preparation-power-query) • [🧩 Model](#-data-model)

</div>

> [!NOTE]
> This is a portfolio / learning project. It is not an official HDFC Bank report and is not affiliated with the bank.

---

## 📑 Table of Contents

| Section | Section |
|---|---|
| [📌 Project Overview](#-project-overview) | [🏢 Business Background](#-business-background) |
| [🎯 Objectives](#-project-objectives) | [📖 Easy Words](#-easy-words-guide) |
| [🏠 Home Page](#-home-page) | [💰 Deposits](#-1-deposits-vs-targets) |
| [📑 Loans](#-2-loan-portfolio-breakdown) | [🏢 Branches](#-3-branch-performance) |
| [🧹 Power Query](#-data-preparation-power-query) | [🧩 Data Model](#-data-model) |
| [📚 Data Dictionary](#-data-dictionary) | [🕵️ Business Scenarios](#-business-scenarios) |
| [🧪 Testing Checklist](#-testing-checklist) | |

---

## 📌 Project Overview

This Power BI report turns banking data into a simple visual story. In one place, a user can check **deposits against targets**, understand the **loan book** and compare **branch performance**.

### ❗ Problem
Banking data covers many branches, products, accounts and transactions. Reading it in separate tables is slow, and weak areas are easy to miss.

### ✅ Solution
A connected report with a home page and three focused dashboards, with slicers to explore the data.

| 🎯 Question | 📍 Page |
|---|---|
| Are deposits meeting targets? | Deposits vs Targets |
| Which loan products make up the loan book? | Loan Portfolio |
| Which zones have the most branches and transactions? | Branch Performance |

## 🏢 Business Background

A bank mainly **collects money** through deposits and **lends money** through loans. Branches connect these two activities with customers. To run the business well, managers need to know:

- Whether deposits are reaching their targets.
- How large the loan book is and which products it contains.
- Whether borrowers' EMI payments are being collected.
- How branches and zones differ from each other.

This report places those topics in one navigation flow, so a user moves from a simple home page to the detail they need.

## 🎯 Project Objectives

1. **Track deposits:** compare actual deposits with targets and the previous year.
2. **Understand lending:** show loan book by product, location and quarter.
3. **Review repayments:** show EMI collection and average EMI.
4. **Compare branches:** summarise branches, transactions and loans by zone and region.
5. **Keep it easy:** use cards first, charts second and tables last.
6. **Allow exploration:** let users filter by period, location and product.

---

## 📖 Easy Words Guide

| Word | Simple meaning |
|---|---|
| **Deposit** | Money customers keep with the bank |
| **Deposit Target** | Amount of deposits the bank planned to collect |
| **Loan Book** | Total loan amount shown in the report |
| **EMI** | Fixed payment a borrower makes regularly |
| **YoY Growth** | Change compared with the previous year |
| **PY** | Previous year |
| **Slicer** | A filter button or list in Power BI |

---

## 🔄 How the Project Works

```mermaid
flowchart LR
    A[Source data] --> B[Power Query cleaning]
    B --> C[Data model]
    C --> D[Measures and KPIs]
    D --> E[Dashboards]
    E --> F[Business decisions]
    style A fill:#001A4D,color:#fff
    style B fill:#004C8F,color:#fff
    style C fill:#0F766E,color:#fff
    style D fill:#B45309,color:#fff
    style E fill:#E31837,color:#fff
    style F fill:#15803D,color:#fff
```

| Stage | Easy explanation |
|---|---|
| Source data | Raw records of branches, accounts, products, transactions and repayments |
| Cleaning | Set headers and data types, and remove unwanted rows |
| Data model | Connect tables using common columns |
| Measures | Calculate totals, averages and percentages |
| Dashboards | Show results as cards, charts, maps and tables |
| Decisions | Find gaps and plan action |

## 👥 Who Can Use This Report?

| User | Question they can ask | Page to open |
|---|---|---|
| Senior management | How far are we from the deposit target? | Deposits |
| Regional manager | How does my region compare? | Deposits, Branches |
| Loan team | Which loan products make up the book? | Loans |
| Operations team | Which zones handle more transactions? | Branches |

---

## 🏠 Home Page

<img width="1278" height="716" alt="Screenshot 2026-12-22 032104" src="https://github.com/user-attachments/assets/ba8df2ae-da88-44cc-9155-0fa99f8c8780" />

The home page is the **front door** of the report. It has three buttons: **Deposits vs Targets**, **Loan Portfolio** and **Branch Performance**. A user clicks a button to open that page.

---

### 🧭 Page Navigation Explained

| Button | Opens | Best used when you want to |
|---|---|---|
| Deposits vs Targets | Deposit dashboard | Check progress against the plan |
| Loan PortFolio | Loan dashboard | Study lending and EMI |
| Branch Performance | Branch dashboard | Compare zones and branches |

---

## 💰 1. Deposits vs Targets

<img width="1252" height="711" alt="Screenshot 2026-12-22 032644" src="https://github.com/user-attachments/assets/4c104a0c-da77-4380-92ce-2c824cd14dc5" />


![Deposits vs Targets Dashboard](images/02_deposits.png)

**🎯 Purpose:** Compare the deposits collected with the deposit target.

**🔎 Filters:** Financial Year, Quarter, Month Name, Zone, Region, Branch Name, Product Name

### 📌 KPI Cards

| KPI | Value | Easy explanation |
|---|:-:|---|
| Deposit Target | **49.32K** | What the bank planned |
| Total Deposits | **5.00K** | What was collected |
| YoY Growth | **50%** (shown as 0.50) | Deposits are about half as much again as the previous year |
| Achievement | **10%** (shown as 0.10) | About ₹10 collected for every ₹100 targeted |

### 📊 Visuals

| Visual | What it shows | How to use it |
|---|---|---|
| Deposits and Target by Month | Actual against target | Look for the gap |
| Deposits by Month | Monthly deposit level | Spot high and low months |
| Deposits by Product | Current, Salary, Savings, Fixed Deposit | See the product mix |
| Deposits by City | Map of major cities | See where deposits come from |
| Regional Summary | Target, actual, previous year and branches | Compare regions |

### 🗺️ Regional Result

| Region | Deposits | Target | Achievement | PY Deposits | Branches |
|---|--:|--:|:-:|--:|--:|
| North | 1,155.08 | 11,469.04 | 10% | 769.26 | 116 |
| South | 1,037.57 | 10,193.61 | 10% | 687.89 | 103 |
| Central | 968.10 | 9,454.80 | 10% | 644.85 | 97 |
| West | 960.08 | 9,447.24 | 10% | 639.79 | 96 |
| East | 883.74 | 8,756.34 | 10% | 590.34 | 88 |
| **Total** | **5,004.57** | **49,321.03** | **10%** | **3,332.12** | **500** |

> [!IMPORTANT]
> **Insights:** North collects the most deposits. All regions are at about 10% of target, so the gap is bank-wide. Monthly deposits stay fairly steady, from 391 to 428.

---

### 🧮 How the Numbers Work

| Measure | Calculation | Result |
|---|---|:-:|
| Achievement % | 5,004.57 ÷ 49,321.03 × 100 | **10.15%** |
| Target gap | 49,321.03 − 5,004.57 | **44,316.46** |
| YoY Growth % | (5,004.57 − 3,332.12) ÷ 3,332.12 × 100 | **50.19%** |

### 🔍 Chart-by-Chart Explanation

**Deposits and Target by Month** places two columns side by side for each month. The difference in height shows the gap. In this version the target is not connected to the date table, so use this chart carefully for month-wise comparison.

**Deposits by Month** shows the level of deposits for each month name. The months are arranged alphabetically in the screenshot, so read the labels instead of treating the line as a time trend.

**Deposits by Product** divides 5.00K into Current, Salary, Savings and Fixed Deposit. A larger slice means a larger share of deposits.

**Deposits by City** puts a bubble on each city, which helps a user see locations quickly.

**Regional Summary** gives exact figures. Deposits per branch are close to 10 in every region, so regions with more branches collect more in total.

---

## 🔬 Deposit Visuals in Detail

### 🔹 Deposit Target Card

| Point | Explanation |
|---|---|
| 📊 What it shows | The planned deposit amount, 49.32K. |
| 👀 How to read it | Treat it as the finishing line. |
| ❓ Question it answers | What did we plan to collect? |
| ✅ Possible action | Confirm how the target was set and its unit. |

### 🔹 Total Deposits Card

| Point | Explanation |
|---|---|
| 📊 What it shows | The actual deposit amount, 5.00K. |
| 👀 How to read it | Compare it with the target card. |
| ❓ Question it answers | What did we collect? |
| ✅ Possible action | Track it after every data refresh. |

### 🔹 YoY Growth Card

| Point | Explanation |
|---|---|
| 📊 What it shows | Change from the previous year, about 50%. |
| 👀 How to read it | A positive value means growth. |
| ❓ Question it answers | Are we better than last year? |
| ✅ Possible action | Find which regions and products drive the change. |

### 🔹 Achievement Card

| Point | Explanation |
|---|---|
| 📊 What it shows | Actual as a share of target, about 10%. |
| 👀 How to read it | 100% means the target is met. |
| ❓ Question it answers | How much of the plan is complete? |
| ✅ Possible action | Check target scope and period first, then plan action. |

### 🔹 Regional Summary Table

| Point | Explanation |
|---|---|
| 📊 What it shows | Deposits, target, achievement, previous year and branches. |
| 👀 How to read it | Read one row per region and check the total row. |
| ❓ Question it answers | Which region contributes most? |
| ✅ Possible action | Compare deposits per branch, not only totals. |

### 🔹 Product Donut

| Point | Explanation |
|---|---|
| 📊 What it shows | Share of Current, Salary, Savings and Fixed Deposit. |
| 👀 How to read it | Compare the slice sizes. |
| ❓ Question it answers | Which account types hold deposits? |
| ✅ Possible action | Plan product campaigns after checking exact values. |

---

## 📑 2. Loan Portfolio Breakdown

<img width="1273" height="711" alt="Screenshot 2026-12-22 032708" src="https://github.com/user-attachments/assets/bce91efb-c06c-4cc0-8c6c-1e3c817ce74b" />


**🎯 Purpose:** Understand the size and mix of loans and the EMI collection.

**🔎 Filters:** Year, Quarter, Region, Branch Name, Product Name, Month Name

### 📌 KPI Cards

| KPI | Value | Easy explanation |
|---|:-:|---|
| Total Loan Book | **37.57K** | Overall loan amount in the report |
| Active Loans | **78K** | Number of running loans |
| EMI Collection | **382.67** | EMI money collected |
| Avg EMI Amount | **25.51K** | Typical EMI payment |

### 📊 Visuals

| Visual | What it shows |
|---|---|
| Treemap, bar chart and donut | Loan book split by product |
| Quarterly trend | Loan book in each quarter |
| City and Region map | Where loans are located |
| Branch table | Loan book, EMI collection, average EMI and repayments |

### 🧺 Product Mix

The five loan products are **Business, Vehicle, Education, Home and Personal**. Each is about **7.5K**, or roughly one fifth of the loan book. Business Loan is slightly ahead at 7.6K.

### 📈 Quarterly Loan Book in Time Order

| Year | Q1 | Q2 | Q3 | Q4 |
|---|--:|--:|--:|--:|
| 2023 | 3,066 | 3,103 | 3,183 | 3,183 |
| 2024 | 3,112 | 3,078 | 3,139 | 3,157 |
| 2025 | 3,018 | 3,186 | 3,202 | 3,142 |

> [!IMPORTANT]
> **Insights:** The loan book is balanced across products. It stays between about 3,000 and 3,200 per quarter, with the highest value in Q3 2025.

---

### 🔍 Chart-by-Chart Explanation

**Treemap:** each box is one loan product, and a bigger box means a bigger loan book. Here the boxes are similar because the products are balanced.

**Product bar chart:** shows the same split with values, so small differences are easier to see.

**Donut chart:** shows each product as a share of the total 37.57K.

**Quarterly trend:** shows the loan book for each year and quarter. For a true time trend, the quarters must be arranged in date order, as in the table above.

**Map:** shows where the loan book is located, with colours for regions.

**Branch table:** lets a user compare single branches. Use it after finding an interesting pattern in the charts.

### 💡 Easy Example

If a manager selects **Home Loan** in the Product filter, the cards and charts show results for Home Loan only. The manager can then check which regions or branches hold more of it.

---

## 🔬 Loan Visuals in Detail

### 🔹 Total Loan Book Card

| Point | Explanation |
|---|---|
| 📊 What it shows | Overall loan amount, 37.57K. |
| 👀 How to read it | It changes when slicers change. |
| ❓ Question it answers | How large is the lending portfolio? |
| ✅ Possible action | Review it together with repayment information. |

### 🔹 Active Loans Card

| Point | Explanation |
|---|---|
| 📊 What it shows | About 78K running loans. |
| 👀 How to read it | K means thousand. |
| ❓ Question it answers | How many loans are being serviced? |
| ✅ Possible action | Compare with the loan amount. |

### 🔹 EMI Collection Card

| Point | Explanation |
|---|---|
| 📊 What it shows | 382.67 as shown in the report. |
| 👀 How to read it | Check the unit in the model before quoting it. |
| ❓ Question it answers | How much EMI has been collected? |
| ✅ Possible action | Compare with EMI due, if that data is available. |

### 🔹 Average EMI Card

| Point | Explanation |
|---|---|
| 📊 What it shows | 25.51K as shown. |
| 👀 How to read it | It is a typical value, not every borrower’s payment. |
| ❓ Question it answers | What is the usual EMI size? |
| ✅ Possible action | Verify the measure behind the card. |

### 🔹 Product Charts

| Point | Explanation |
|---|---|
| 📊 What it shows | Loan book by the five products. |
| 👀 How to read it | Similar sizes mean a balanced mix. |
| ❓ Question it answers | Do we depend on one product? |
| ✅ Possible action | Watch for changes in the mix over time. |

### 🔹 Branch Detail Table

| Point | Explanation |
|---|---|
| 📊 What it shows | Loan book, EMI and repayments by branch. |
| 👀 How to read it | Sort a column to rank branches. |
| ❓ Question it answers | Which branches need a closer look? |
| ✅ Possible action | Select a branch and review its trend. |

---

## 🏢 3. Branch Performance

<img width="1253" height="712" alt="Screenshot 2026-12-22 032731" src="https://github.com/user-attachments/assets/2c9624b3-ea94-4165-a824-e1ad08440112" />


**🎯 Purpose:** Compare zones, regions and cities by branches, transactions and loans.

### 📌 KPI Cards

| KPI | Value |
|---|:-:|
| Total Branches | **500** |
| Total Transactions | **500K** |
| Avg Transaction Value | **25.51K** |
| Best Performing Branch | **HDFC Branch 5** |

### 📊 Visuals

| Visual | What it shows |
|---|---|
| City map | Loan book by city |
| Transaction trend | Transactions by year and quarter |
| Product donut | Transactions by product |
| Region bar chart | Loan book by region |
| Column chart | Loan book and EMI collection by region |
| Zone table | Branches, transactions, repayments and average value |

### 🧭 Zone Comparison

| Zone | Branches | Transactions | Repayments | Avg Transaction Value |
|---|--:|--:|--:|--:|
| North | 113 | 112,856 | 34,014 | 25,496.09 |
| East | 112 | 111,789 | 33,527 | 25,477.59 |
| South | 99 | 99,085 | 29,901 | 25,518.69 |
| Central | 92 | 92,196 | 27,548 | 25,561.05 |
| West | 84 | 84,074 | 25,010 | 25,512.32 |

> [!IMPORTANT]
> **Insights:** North has the most branches and transactions. Average transaction value is very similar in every zone, so the difference in volume mainly follows the number of branches.

---

### 🔍 What Each Comparison Tells Us

| Point | Finding | Meaning |
|---|---|---|
| Branch share | North and East have 225 of 500 branches (45%) | Branch network is larger in these zones |
| Transactions per branch | About 1,000 in every zone | Workload per branch is very similar |
| Transaction value | About 25.5K in every zone | Typical transaction size is similar |

**Important:** A zone with the highest total is not always the most efficient. Comparing results **per branch** gives a fairer picture.

---

## 🔬 Branch Visuals in Detail

### 🔹 Total Branches Card

| Point | Explanation |
|---|---|
| 📊 What it shows | 500 branches. |
| 👀 How to read it | Count of branches in the current selection. |
| ❓ Question it answers | How big is the network? |
| ✅ Possible action | Use it to judge totals fairly. |

### 🔹 Transaction Cards

| Point | Explanation |
|---|---|
| 📊 What it shows | 500K transactions and 25.51K average value. |
| 👀 How to read it | One is volume and the other is size. |
| ❓ Question it answers | Is activity high, large in value, or both? |
| ✅ Possible action | Verify the average value measure. |

### 🔹 Best Performing Branch Card

| Point | Explanation |
|---|---|
| 📊 What it shows | HDFC Branch 5. |
| 👀 How to read it | The meaning depends on the measure used for ranking. |
| ❓ Question it answers | Which branch ranks first? |
| ✅ Possible action | Write down the ranking rule. |

### 🔹 Zone Table

| Point | Explanation |
|---|---|
| 📊 What it shows | Branches, transactions, repayments and average value. |
| 👀 How to read it | Compare rows and then per-branch results. |
| ❓ Question it answers | Which zone is busiest? |
| ✅ Possible action | Share good practices between zones. |

### 🔹 City Map

| Point | Explanation |
|---|---|
| 📊 What it shows | Loan book by city. |
| 👀 How to read it | Larger bubbles show larger values. |
| ❓ Question it answers | Where is lending concentrated? |
| ✅ Possible action | Study cities with smaller loan books. |

### 🔹 Region Charts

| Point | Explanation |
|---|---|
| 📊 What it shows | Loan book and EMI collection by region. |
| 👀 How to read it | Compare bar heights, and check the axis scale. |
| ❓ Question it answers | How do regions differ? |
| ✅ Possible action | Confirm with exact values in a table or tooltip. |

---

## 🧹 Data Preparation (Power Query)

<img width="1920" height="1080" alt="Screenshot 2026-12-22 032905" src="https://github.com/user-attachments/assets/7d248a2e-0556-45a1-bc01-bf5e42f6b4ee" />


The screenshot shows the **DimDate** table. These steps are applied to it:

| Step | What it does |
|---|---|
| Source | Loads the data |
| Promoted Headers | Uses the first row as column names |
| Changed Type | Sets the data type of each column |
| Removed Duplicates | Removes repeated rows |
| Filtered Rows | Keeps only rows that pass the filter, for example a non-blank month name |

The visible columns show **100% valid, 0% error and 0% empty** in the profiled top 1,000 rows.

## 🧩 Data Model

<img width="948" height="720" alt="Screenshot 2026-12-22 032752" src="https://github.com/user-attachments/assets/3d8d0c9a-1be9-4043-b546-173514ec4b93" />


A **fact table** stores events. A **dimension table** describes them. This model has two fact tables sharing dimensions.

| Table | Type | Main columns |
|---|---|---|
| FactTransactions | Fact | TransactionID, TransactionType, Amount |
| FactLoanRepayments | Fact | RepaymentID, EMIAmount, OutstandingBalance |
| BranchDepositTargets | Target | BranchID, Year, Month, DepositTarget |
| DimBranch | Dimension | BranchID, BranchName, City, Region, Zone |
| DimAccount | Dimension | AccountID, CustomerName, BranchID, ProductCode |
| DimProduct | Dimension | ProductCode, ProductName |
| DimDate | Dimension | DateKey, Date, Month, MonthName, Quarter, Year |

### 🔗 Relationships (one to many)

| From | To | Key |
|---|---|---|
| DimDate | Both fact tables | DateKey |
| DimBranch | Both fact tables, DimAccount, BranchDepositTargets | BranchID |
| DimProduct | Both fact tables, DimAccount | ProductCode |
| DimAccount | Both fact tables (dotted line = inactive) | AccountID |

**Easy example:** When you select one branch, DimBranch filters its transactions, repayments and targets.

---

### ⭐ Why This Model Is Useful

- **Less repetition:** branch and product names are stored once.
- **One filter, many visuals:** selecting a product can filter both fact tables.
- **Easy to grow:** new measures can be added without changing the source data.

### 🔀 Active and Inactive Relationships

A solid line is **active** and works automatically. A dotted line is **inactive**: it is used only when a measure asks for it, for example with `USERELATIONSHIP`.

## 📐 Example DAX Formulas

> [!NOTE]
> These are **examples for learning**. Replace them with the measures written in the PBIX file.

```DAX
Total Deposits = SUM(FactTransactions[Amount])   -- add the deposit filter used in the project

Deposit Target = SUM(BranchDepositTargets[DepositTarget])

Achievement % = DIVIDE([Total Deposits], [Deposit Target])

YoY Growth % = DIVIDE([Total Deposits] - [PY Deposits], [PY Deposits])

Total Branches = DISTINCTCOUNT(DimBranch[BranchID])
```

`DIVIDE` is safer than `/` because it handles division by zero.

## 📚 Data Dictionary

Column meanings below are explained from their names. Check them against the source data.

| Table | Column | Simple meaning |
|---|---|---|
| DimBranch | BranchID | Unique number or code of a branch |
| DimBranch | BranchName | Name of the branch |
| DimBranch | City / Region / Zone | Location grouping of the branch |
| DimAccount | AccountID | Unique account reference |
| DimAccount | CustomerName | Name of the account holder |
| DimProduct | ProductCode / ProductName | Code and name of a banking product |
| DimDate | DateKey | Date as a number, such as 20230101 |
| DimDate | Date / Month / MonthName | Calendar details |
| DimDate | Quarter / Year | Used for period analysis |
| FactTransactions | TransactionID | Reference of a transaction |
| FactTransactions | TransactionType | Kind of transaction |
| FactTransactions | Amount | Value of the transaction |
| FactLoanRepayments | RepaymentID | Reference of a repayment record |
| FactLoanRepayments | EMIAmount | EMI value |
| FactLoanRepayments | OutstandingBalance | Loan amount still to be paid |
| BranchDepositTargets | DepositTarget | Planned deposit for a branch |
| BranchDepositTargets | Month / Year | Period of the target |

> [!CAUTION]
> Customer names are personal information. Do not upload real customer data to a public repository.

---

## 🕵️ Business Scenarios

### Scenario 1: Deposits are far below target
1. Open **Deposits vs Targets** and note Achievement %.
2. Check that the target and actual cover the same period.
3. Compare regions and products.
4. Compare deposits per branch.
5. Agree an action with the regional teams and track it monthly.

### Scenario 2: A loan manager reviews Home Loan
1. Open **Loan Portfolio**.
2. Select Home Loan in the Product filter.
3. Read the loan book and EMI cards.
4. Check the regions and branch table.
5. Clear the filter and compare with the full portfolio.

### Scenario 3: A zone manager reviews workload
1. Open **Branch Performance**.
2. Read the zone table.
3. Divide transactions by branches.
4. Compare the result with other zones.

---

## 🧪 Testing Checklist

- [ ] Card totals match the table totals.
- [ ] Every slicer changes the expected visuals.
- [ ] Clear all slicers resets the page.
- [ ] Navigation buttons open the correct pages.
- [ ] Months and quarters appear in time order.
- [ ] Percentages have percentage format.
- [ ] Units such as K or Crore are clear.
- [ ] Insight text matches the visuals.
- [ ] Deposit targets respond correctly to date filters.

## ⚠️ Limitations

- Figures describe the loaded data only.
- A chart shows what happened, not why it happened.
- Month-wise target comparison needs a date connection for the target table.
- The rule for the best performing branch needs to be documented.

## 🧑‍💼 How to Use the Report

1. Start on the **Home Page** and choose a dashboard.
2. Read the KPI cards first.
3. Select a year, region, branch or product with the slicers.
4. Check the charts, then confirm details in the table.
5. Press **Clear all slicers** before a new analysis.

## 🚀 Recommendations

- Review how deposit targets were set, and why achievement is only 10%.
- Study North zone practices and test them in other zones.
- Track EMI collection by branch every month.
- Keep the loan mix balanced and monitor repayment quality.

## ❓ Common Questions

<details>
<summary><b>What is a fact table?</b></summary>

It stores events that can be counted or added, such as transactions and repayments.
</details>

<details>
<summary><b>What is a dimension table?</b></summary>

It describes the events, for example the branch, product, account or date.
</details>

<details>
<summary><b>Why use Power Query?</b></summary>

It cleans and shapes data, and repeats the same steps every time the data is refreshed.
</details>

<details>
<summary><b>Why is a date table needed?</b></summary>

It allows results to be grouped by month, quarter and year, and supports previous-year comparison.
</details>

<details>
<summary><b>What is the main finding?</b></summary>

Deposits are at about 10% of target, while the loan book is evenly spread across five products.
</details>

## 🔮 Future Improvements

- Connect deposit targets to the date table.
- Arrange months and quarters in time order.
- Add branch ranking with a clear rule for "Best Performing Branch".
- Add drill-through pages for branch details.

## 🛠️ Skills Shown

`Power BI` `Power Query` `Data Modeling` `KPI Design` `Data Visualization` `Banking Analytics`

---

<div align="center">

### ⭐ Thank you for visiting!

**Created by:** *Bhavsar Sakshi* • 

</div>

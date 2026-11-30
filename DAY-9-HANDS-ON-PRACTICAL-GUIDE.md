# Day 9 Hands-On Practical Field Guide
## Authoring Calculated Insights: Batch Spark SQL Aggregation on Unified Profiles
**Data Cloud & Agentforce Architect Curriculum • Lab 9 Runbook**

---

> [!IMPORTANT]
> **Who is this guide for?**
> This self-paced laboratory guide is designed for Salesforce engineers and trainees completing **Day 9: Calculated Insights (Spark vs. Flink)**. 
> 
> Follow these step-by-step instructions. By the end of this lab, you will author, validate, activate, and verify a production ANSI SQL Calculated Insight (**`Customer_Spend_Metrics__cio`**) that computes Customer Lifetime Spend and Order Count on top of your Day 8 Golden Record (`UnifiedssotIndividualC360__dlm`).

---

## 📋 Table of Contents
1. [Prerequisites & Org Readiness Checklist](#1-prerequisites--org-readiness-checklist)
2. [Step 1: Navigating to Calculated Insights & Selecting Processing Mode](#2-step-1-navigating-to-calculated-insights--selecting-processing-mode)
3. [Step 2: Selecting the Authoring Tool (SQL Insights Builder)](#3-step-2-selecting-the-authoring-tool-sql-insights-builder)
4. [Step 3: Setting Insight Name, API Name & Description](#4-step-3-setting-insight-name-api-name--description)
5. [Step 4: Writing ANSI SQL, Syntax Validation & Activation](#5-step-4-writing-ansi-sql-syntax-validation--activation)
6. [Step 5: Immediate Execution via "Run Now" (Triggering Apache Spark)](#6-step-5-immediate-execution-via-run-now-triggering-apache-spark)
7. [Step 6: Executing the Verification Query in Query Editor](#7-step-6-executing-the-verification-query-in-query-editor)
8. [Step 7: Grounding Agentforce with Calculated Insights](#8-step-7-grounding-agentforce-with-calculated-insights)
9. [Troubleshooting & Trainee FAQ Matrix](#9-troubleshooting--trainee-faq-matrix)

---

## 1. Prerequisites & Org Readiness Checklist

Before building your Calculated Insight, verify that your Data Cloud org has completed Days 7 & 8:

- [ ] **Data Cloud Active:** In the App Launcher (9 dots), search for and open **Data Cloud**.
- [ ] **Golden Record Individual Created:** Navigate to **Identity Resolution** tab. Confirm ruleset `Customer_360_Resolution` shows status **Published** and total unified profiles (e.g. 123 Unified Profiles). This powers `UnifiedssotIndividualC360__dlm`.
- [ ] **Opportunity / Orders Mapped:** Ensure the Opportunity DMO (`ssot__Opportunity__dlm`) contains mapped transactional rows linked to Accounts.

---

## 2. Step 1: Navigating to Calculated Insights & Selecting Processing Mode

1. In Data Cloud, click the **Calculated Insights** tab in the main navigation bar.
2. In the top-right corner of the list view, click the blue **New** button.
3. The **"New Insight"** modal will appear with the heading:
   > *"Gain valuable business insights by calculating metrics across multiple dimensions from mapped objects and fields."*

### Field Selections on this Modal:
* **Data Space:** Leave set to **`default`**.
* **Choose the insight type and processing method:**
  * Click directly on the first card: **`Calculated Insight`** *(blue calendar icon: "Create an insight on a data model object and run it on a schedule.")*
  * *Note for Trainees:* Do NOT select *Streaming Insight* (which uses Apache Flink for real-time windowing) or *Real-Time Insight*. We are executing batch aggregations over historical transactions via distributed **Apache Spark**.

---

## 3. Step 2: Selecting the Authoring Tool (SQL Insights Builder)

Once you click the **Calculated Insight** card, a new sub-section appears directly beneath it:
> **`* Select a tool to create your insight.`**

You will see three options:
1. **`Use SQL Insights Builder`** *(Create insights with Data 360 SQL and Data Lens powered previews.)* ➔ **SELECT THIS OPTION**
2. **`Use Visual Builder`** *(Build insights without writing code.)*
3. **`Use Legacy SQL`** *(Create insights with the calculated insights SQL syntax.)*

### Action:
1. Click on **`Use SQL Insights Builder`**.
2. Click the blue **Next** button in the bottom right corner of the modal.

---

## 4. Step 3: Setting Insight Name, API Name & Description

A new browser tab opens loading the **SQL Insights Builder**. A **"New Insight"** configuration dialog will pop up automatically.

### Enter the following configuration:
| Field | Value to Enter | Notes |
| :--- | :--- | :--- |
| **Insight Name\*** | `Customer_Spend_Metrics` | Human-readable label displayed in Console & Agentforce. |
| **API Name\*** | `Customer_Spend_Metrics` | Click into the field — it auto-populates. Data Cloud automatically manages the `__cio` suffix. |
| **Description** | `Calculates total customer lifetime spend and order count aggregated on Unified Individual C360 records using batch Apache Spark.` | Critical for Agentforce semantic grounding & metadata cataloging. |

### Action:
Click the blue **Next** button. The modal closes, positioning your cursor directly in the **SQL Query Editor**.

---

## 5. Step 4: Writing ANSI SQL, Syntax Validation & Activation

In the central **SQL Query** code panel, you will compose the ANSI SQL aggregation query.

### The Production ANSI SQL Code:
Copy and paste this verified query into the editor (ensure there is **no trailing semicolon `;`**):

```sql
SELECT
    u.ssot__Id__c AS UnifiedCustomerId__c,
    SUM(o.ssot__TotalAmount__c) AS Total_Spend__c,
    COUNT(o.ssot__Id__c) AS Order_Count__c
FROM UnifiedssotIndividualC360__dlm u
JOIN ssot__Opportunity__dlm o
    ON u.ssot__PrimaryAccountId__c = o.ssot__CustomerAccountId__c
GROUP BY u.ssot__Id__c
```

### Architecture Breakdown of the SQL:
1. **Dimensions (GROUP BY):**
   * `u.ssot__Id__c AS UnifiedCustomerId__c`: The unique primary key of the Golden Record (`UnifiedssotIndividualC360__dlm`). Every row in the insight represents one unified human customer.
2. **Measures (Aggregations):**
   * `SUM(o.ssot__TotalAmount__c) AS Total_Spend__c`: Lifetime dollar value of all closed deals / orders.
   * `COUNT(o.ssot__Id__c) AS Order_Count__c`: Total transactional volume for frequency and churn scoring.
3. **Multi-Hop Join:**
   * Joins the Golden Record Individual to Opportunities via the unified primary account ID (`u.ssot__PrimaryAccountId__c = o.ssot__CustomerAccountId__c`).

### Syntax Validation:
1. At the bottom of the SQL Query window, click the **Check Syntax** button.
2. Confirm that a green notification appears:
   > **`✔ Valid Syntax`**
3. *(Optional - Live Preview)* Click the **Preview Insight** button in the top-left toolbar. The Data Lens engine will preview sample rows showing your dimension and measures.

### Activation:
In the top-right corner, click the blue **Activate** button.
* When prompted for schedule, keep the default (**Every 1 Hour** or **Daily**).
* You will be redirected to the **Customer_Spend_Metrics** detail record page.

---

## 6. Step 5: Immediate Execution via "Run Now" (Triggering Apache Spark)

By default, Salesforce schedules batch insights to run on an hourly interval. To test and verify your data immediately without waiting an hour:

1. On the **Customer_Spend_Metrics** record page, locate the action buttons in the top right:
   * `[ + Follow ]` `[ Create Report ]` `[ Edit ]` `[ Disable ]` `[ ▼ ]`
2. Click the **Utility / Dropdown Arrow (`▼`)** directly next to the **Disable** button.
3. In the dropdown menu, you will see:
   * *Clone*
   * **`Run Now`** ➔ **CLICK THIS**
   * *View Lineage*
   * *Track History*
   * *Schedule*
   * *Delete*
4. A green toast confirmation will appear: *"Run initiated"*.
5. In the top summary bar, observe **Last Run Status**:
   * It transitions to **`In Progress`** while distributed Apache Spark executes the SQL query across your lakehouse partitions.
   * Within 1–2 minutes, refresh the page to observe **`Success`**.

---

## 7. Step 6: Executing the Verification Query in Query Editor

Once the Spark run completes, verify that your Calculated Insight records are live and queryable:

1. In the main Data Cloud navigation bar, click **More ➔ Query Editor** (or click the **Query Editor** tab).
2. If prompted for a Workspace, click **New**, enter:
   * **Workspace Name:** `Day9_Lab_Verification`
   * **Data Space:** `default`
   * Click **Save**.
3. In the SQL query window, enter the verification query:

```sql
SELECT 
    UnifiedCustomerId__c, 
    Total_Spend__c, 
    Order_Count__c 
FROM Customer_Spend_Metrics__cio 
ORDER BY Total_Spend__c DESC 
LIMIT 15
```

4. Click the blue **Run** button.
5. **Expected Results:**
   * You should see rows returned representing unified customers, their total spend (e.g. top customers exceeding \$8,000,000+), and order counts.
   * Note the API object suffix: **`__cio`** (*Calculated Insight Object*).

---

## 8. Step 7: Grounding Agentforce with Calculated Insights

Why did we build this Calculated Insight? Look at how it powers autonomous AI reasoning:

```mermaid
flowchart LR
    A["Unified Individual (Day 8 Golden Record)"] --> B["Customer_Spend_Metrics__cio (Day 9 Spark CI)"]
    B --> C["Data Graph / DataCloud.SqlQuery"]
    C --> D["Atlas Reasoning Engine (Agentforce)"]
    D --> E["Autonomous VIP Concession & Tier Routing"]
```

1. **Sub-second Retrieval via Data Graphs:** In Day 11, we embed `Customer_Spend_Metrics__cio` directly inside our Unified Customer 360 Data Graph.
2. **Atlas Decision Grounding:** When a customer asks: *"Can I waive the $50 fee?"*, Agentforce inspects `Total_Spend__c`.
   * If `Total_Spend__c >= $5,000`, Atlas autonomously grants the fee waiver based on grounded enterprise policy, without opening a support ticket!
3. **Winter '27 Apex SQL Access:** Programmatic access in Apex via `sfsqlquery.SqlStatement`:
   ```apex
   sfsqlquery.SqlStatement stmt = sfsqlquery.SqlStatement.create(
       'SELECT Total_Spend__c, Order_Count__c FROM Customer_Spend_Metrics__cio WHERE UnifiedCustomerId__c = :custId'
   );
   ```

---

## 9. Troubleshooting & Trainee FAQ Matrix

| Issue Encountered | Root Cause | Exact Resolution |
| :--- | :--- | :--- |
| **"Syntax Error: Trailing token ';'"** | Trailing semicolon in SQL editor | Remove the `;` at the end of the query. Data 360 SQL queries must not have semicolons. |
| **"Measure without aggregate function"** | Missing `SUM()`, `COUNT()`, `AVG()` on metric field | Every metric in the SELECT list that is not in the GROUP BY must wrap in an aggregate function. |
| **"Object or field does not exist"** | Typo in DMO API name or ruleset ID | Check your Day 8 Ruleset ID. In our org, the table is `UnifiedssotIndividualC360__dlm` and Opportunity is `ssot__Opportunity__dlm`. |
| **"Query Editor returns 0 rows"** | Spark job has not run yet | Return to the Insight detail page, click the action dropdown arrow `▼`, and select **`Run Now`**. Wait for status `Success`. |
| **"Which authoring tool should I pick?"** | Confusion on initial modal | Always select **`Use SQL Insights Builder`**. Do NOT select Visual Builder or Legacy SQL. |

---

*Authored by Monty for the Agentforce & Data 360 Architect Masterclass.*

# 📊 **Food Manufacturing Company – Data Infrastructure & Sales Performance Analytics**

## 📑 Table of Contents

- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Business Questions](#-business-questions)
- [Tools & Technologies](#️-tools--technologies)
- [Solution Architecture](#️-solution-architecture)
  - [Data Consolidation & Engineering](#1-data-consolidation--engineering)
  - [Data Capture Layer](#2-data-capture-layer)
  - [Data Transformation (Power Query)](#3-data-transformation-power-query)
  - [Data Modelling & Analytics (Power BI)](#4-data-modelling--analytics-power-bi)
- [Key Metrics (YTD 2026)](#-key-metrics-ytd-2026)
- [Key Insights](#-key-insights)
- [Recommendations](#-recommendations)
- [Profitability Insight](#profitability-insight)
- [Business Impact](#-business-impact)
- [Analytical Approach](#-analytical-approach)
- [Project Assets](#-project-assets)
- [Note](#-note)
  
## 📖 **Overview**

This project demonstrates an end-to-end data analytics engagement where I transformed fragmented, unstructured business data into a **scalable data system and decision-support solution**.

The organisation lacked a centralised data structure, making it difficult to track performance or understand key business drivers. The objective was to:

* Build a **reliable data infrastructure**
* Analyse **year-to-date performance**
* Diagnose **monthly revenue fluctuations**
* Provide **actionable insights for growth**

---

## 💼 **Business Problem**

The company faced three core challenges:

* **Data Fragmentation**
  Sales and expense data were stored across multiple Excel sheets and Word documents

* **Lack of Data Governance**
  No validation processes, resulting in inconsistencies and unreliable reporting

* **Limited Business Visibility**
  Inability to clearly understand:

  * Revenue decline patterns
  * Profit drivers
  * Product performance

---

## ❓ **Business Questions**

* What caused the **revenue decline in February**?
* What drove the **recovery in March**?
* Which products contribute most to **revenue vs profit**?
* How can the business **sustain consistent growth**?

---

## 🛠️ **Tools & Technologies**

* **Excel** – Data storage & database design
* **Python** – Data entry web application
* **Power BI** – Data modelling, DAX, and dashboarding
* **Power Query** – Data cleaning and transformation

---

## 🏗️ **Solution Architecture**

### **1. Data Consolidation & Engineering**

* Collected data from multiple Excel and Word sources
* Standardised and merged into a unified dataset
* Designed structured Excel tables (lightweight database)
* Implemented **data validation rules** to ensure quality

---

### **2. Data Capture Layer**

* Developed a **Python-based web application** for data entry
* Connected directly to the Excel database
* Reduced manual errors and improved consistency

---

### **3. Data Transformation (Power Query)**

* Cleaned and standardised raw data
* Resolved inconsistencies and missing values
* Prepared analysis-ready datasets

---

### **4. Data Modelling & Analytics (Power BI)**

* Built relationships across datasets
* Created calculated columns and DAX measures
* Developed an **interactive dashboard** for decision-making

---

## 📊 **Key Metrics (YTD 2026)**

* **Orders:** 47 (↓40%)
* **Revenue:** ₦876K (↓60%)
* **Profit:** ₦443.7K (↓65%)
* **Gross Profit Margin:** 50% (↓14%) 

---

## 📈 **Key Insights**

### **1. Revenue Decline Driver**

* February was the primary driver of decline
* Driven by reduced demand and weak sales performance

---

### **2. Product Mix Inefficiency**

* ~61% of orders came from **low-margin products**
* High-margin products were **underutilised**

👉 Insight: Revenue decline was not just volume-related—it was **margin inefficiency caused by poor product mix** 

---

### **3. March Recovery**

* **Revenue:** ₦343K
* **Profit:** ₦176K
* **Margin:** 51%

Indicates improved performance and recovery trend 

---

## 💡 **Recommendations**

* Promote **high-margin products**
* Optimise pricing for low-margin items
* Increase overall order volume
* Replicate strategies that drove March recovery 

---
### Profitability Insight

The business operates at a 50% gross profit margin, indicating strong pricing power and efficient control of direct production costs.

This performance is largely driven by a lean, home-based production model, which eliminates major fixed overheads such as commercial rent and reduces utility expenses.

However, this margin may compress as the business scales and introduces additional operating costs such as dedicated production space, staffing, and expanded logistics.

## 🚀 **Business Impact**

* Established a **single source of truth** for business data
* Improved **data quality and reporting accuracy**
* Enabled **clear visibility into revenue and profit drivers**
* Supported **data-driven decision-making**
* Shifted focus from **sales volume → profit optimisation**

---

## 🧠 **Analytical Approach**

This project reflects my approach to analytics:

* Start with the **business problem, not the tool**
* Build **data systems before dashboards**
* Ensure **data quality before analysis**
* Deliver insights that drive **real business decisions**

---

## 📎 **Project Assets**

* Power BI Dashboard (.pbix)
* Excel Database Model
* Python Data Entry Application
* Data Dictionary & KPI Definitions

---

## 🔒 **Note**

Client details have been anonymised for confidentiality.

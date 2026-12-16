# HR Employee Engagement & Job Satisfaction Analysis (Power BI)

An interactive 3-page Power BI report analyzing employee engagement and job satisfaction using **Maven Analytics’ Employee Survey Responses** dataset.

---

## 📊 Dataset Overview

* **Source:** Actual employee engagement survey responses conducted by **Pierce County, WA**, completed voluntarily by government employees.
* **Scale & Volume:** Started at **14,725 rows** (`14,710` unique responses after deduplication) and cleaned down to **14,182 valid responses**.
* **Structure:** Covers **10 survey questions (`Q1–Q10`)** scored on a **4.0 Likert scale** (`1 = Strongly Disagree` to `4 = Strongly Agree`), segmented across **21 departments** and **5 role categories** (`Director`, `Manager`, `Supervisor`, `Staff`, and `Unspecified`).

> **Limitations & Caveats:** Because responses were voluntary, the report excludes `N/A` and `Incomplete` records, and there is a sizeable `Unspecified` role group, results should be interpreted as directional indicators across valid respondents rather than a mandatory census of every employee.

---

## ❓ Business Questions Answered

1. Which survey questions did respondents agree with or disagree with most?
2. What patterns or trends emerge across departments and organizational roles?
3. What concrete steps can HR and leadership take to improve employee satisfaction based on the survey results?

---

## 🗂️ Report Structure

### Page 1 — Executive Overview
Establishes organization-wide satisfaction baselines, top-line KPI cards (`14,182` valid responses, `77.3%` Overall Agree, `3.07` Average Score, `76.2%` Q10 Job Satisfaction), full survey question definitions, and a 100% stacked response breakdown across all 10 questions.

### Page 2 — Department & Role Deep Dive
Pinpoints organizational disparities across seniority levels (`Director` to `Staff`), highlights the widest leadership vs. staff gaps, and maps average scores across all 21 departments and 10 questions in a conditional heatmap matrix.

### Page 3 — Key Drivers & Strategic Focus
Ranks driver questions from lowest to highest `% Agree` against the organizational benchmark, pairs them with Power BI's AI **Key Influencers** model on job satisfaction, and summarizes evidence-based HR recommendations.

---

## 💡 Key Insights

* **Strong Overall Baseline, Clear Bottom Drivers:** Overall agreement stands at **77.3%** (`3.07` average score), led by **Q1: Role Clarity (`92.6%` Agree)** and **Q4: Care & Support (`86.4%` Agree)**, while **Q6: Workplace Friendship (`52.4%` Agree / `47.6%` Disagree)** and **Q3: Recognition (`65.2%` Agree / `34.8%` Disagree)** show the largest opportunity gaps.
* **Steady Seniority Drop:** Average sentiment declines consistently from **Director (`3.41`, `86.6%` Agree)** to **Manager (`3.27`)**, **Supervisor (`3.20`)**, **Unspecified (`3.03`)**, and **Staff (`2.97`, `74.0%` Agree)**—creating a **0.44-point** overall Director vs. Staff gap, widest in **Q7: Growth & Learning (`0.78`)** and **Q3: Recognition (`0.77`)**.
* **Severe Departmental Outlier:** **Sheriff's Department** is a clear organizational outlier at **2.46** overall average score, scoring critically low in **Q3: Recognition (`1.94`)** and **Q10: Overall Satisfaction (`2.21`)**.
* **Top Positive Influencers of Q10 Overall Satisfaction:** In the Key Influencers model, respondents in **Emergency Management (`1.32x`)**, **Facilities Management (`1.19x`)**, and **Prosecuting Attorney's Office (`1.17x`)** are significantly more likely to report job satisfaction compared to the rest of the organization.

---

## 🎯 Recommendations

1. **Targeted Departmental Intervention:** Launch a targeted audit in the **Sheriff's Department** to address critical gaps in **Q3: Recognition** and **Q10: Overall Satisfaction**.
2. **Strengthen Day-to-Day Recognition:** Operationalize consistent supervisor recognition habits to lift **Q3: Recognition** (`65.2%` Agree).
3. **Close Leadership vs. Staff Development Gaps:** Bridge the **0.78-point** **Q7: Growth & Learning** disparity between Directors and frontline Staff.

---

## 🛠️ Technical Implementation

### 1. Data Preparation & Cleaning (Excel)
* Removed duplicate records (`14,725` rows down to `14,710` unique responses).
* Excluded `N/A` and `Incomplete` rows (`14,182` valid responses) so unsubmitted surveys and non-applicable answers do not distort Likert averages or `% Agree` denominators.
* Consolidated separate role flags into a single `Role` column (`Director`, `Manager`, `Supervisor`, `Staff`, `Unspecified`).
* Added helper columns (`Q Label` and `Q Short`) for cleaner visual readability.

### 2. DAX Measures & Calculated Columns
* **Core Aggregation Measures (`Valid Responses`, `% Agree`, `Avg Score`):** Ensures uniform KPI and chart calculations across all pages.
* **Role Comparison Measures (`Director Avg Score`, `Staff Avg Score`, `Director vs. Staff Gap`):** Quantifies seniority sentiment disparities across survey dimensions.
* **Calculated Column (`Satisfaction Status`):** Groups Q10 complete responses into a binary `"Satisfied"` (`3, 4`) vs. `"Not Satisfied"` (`1, 2`) target column to power the Key Influencers visual.

### 3. Visual Selection Rationale
* **KPI Cards & 100% Stacked Bar Chart (Page 1):** Provides immediate top-line benchmarks alongside full Likert distribution visibility (`Strongly Disagree` through `Strongly Agree`) for all 10 questions.
* **Clustered Bar Charts & Conditional Heatmap Matrix (Page 2):** Clearly illustrates the sentiment drop across roles, ranks the largest Director vs. Staff gaps, and lets HR scan 21 departments × 10 questions simultaneously via color-coded average scores.
* **Sorted Driver Bar Chart & Key Influencers Visual (Page 3):** Ranks survey drivers in an ascending `% Agree` bar chart benchmarked against the organizational average so HR can immediately pinpoint the lowest-scoring areas, paired with the native AI Key Influencers visual to dynamically isolate the departments and segments most strongly driving overall job satisfaction.

---

## 📸 Dashboard Preview

### Page 1: Executive Overview
![Executive Overview](image1.png)

### Page 2: Department & Role Deep Dive
![Department & Role Deep Dive](image2.png)

### Page 3: Key Drivers & Strategic Focus
![Key Drivers & Strategic Focus](image3.png)

# 🧪 A/B Testing Analysis — Conversion Optimization

## 🚀 Project Overview
This project performs a **complete statistical A/B test analysis** to determine whether a new webpage improves user conversion compared to the old version.

Using real-world experiment data (`ab_data.csv` + `countries.csv`), we apply **data cleaning, exploratory analysis, probability, hypothesis testing, regression modeling, and statistical validation** to reach a **data-driven decision**.

---

## 🎯 Objective
To determine:

> **Should the company launch the new page or keep the old one?**

---

## 📂 Dataset Description

### 1. `ab_data.csv`
- `user_id` — unique user identifier  
- `timestamp` — time of visit  
- `group` — control / treatment  
- `landing_page` — old_page / new_page  
- `converted` — 1 (converted), 0 (not converted)

### 2. `countries.csv`
- `user_id` — user identifier  
- `country` — user location (US, UK, CA)

---

## ⚙️ Workflow / Methodology

### 🔹 Step 1: Data Cleaning
- Remove mismatched rows (group ≠ landing_page)
- Drop duplicate users
- Ensure one observation per user

---

### 🔹 Step 2: Exploratory Data Analysis (EDA)
- Conversion rate by group
- Distribution of users
- Sample size validation
- Basic sanity checks

---

### 🔹 Step 3: Probability Analysis
- Overall conversion probability
- Conversion probability for:
  - Control group (old page)
  - Treatment group (new page)

---

### 🔹 Step 4: Hypothesis Testing

#### Null Hypothesis (H₀):
> New page is **not better** than old page

#### Alternative Hypothesis (H₁):
> New page is **better** than old page

- Perform **bootstrapping simulation**
- Compute **p-value**
- Compare with α = 0.05

---

### 🔹 Step 5: Logistic Regression Modeling
- Predict conversion using:
  - Page type (new vs old)
  - Country (US, UK, CA)
- Evaluate statistical significance of coefficients

---

### 🔹 Step 6: Country Impact Analysis
- Check if conversion differs across regions
- Add interaction terms (page × country)

---

## 🧠 Methodology Diagram
            ┌────────────────────┐
            │   Raw Data Input   │
            │ (ab_data + country)│
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │   Data Cleaning    │
            │ Remove errors, dup │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │        EDA         │
            │ Conversion stats   │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │ Probability Calc   │
            │ Baseline metrics   │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │ Hypothesis Testing │
            │  (Bootstrap + p)   │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │ Logistic Regression│
            │  + Feature Impact  │
            └─────────┬──────────┘
                      │
                      ▼
            ┌────────────────────┐
            │  Final Conclusion  │
            │ Business Decision  │
            └────────────────────┘
     
---

## 📊 Key Findings

- Conversion rate difference between new and old page is **statistically insignificant**
- High p-value → **fail to reject null hypothesis**
- Logistic regression confirms:
  - New page **does not significantly improve conversion**
- Country factors have **minimal impact**

---

## ✅ Final Conclusion

> 🚫 **Do NOT launch the new page yet**

The new page **does not provide a statistically significant improvement** in conversion rate. Rolling it out would be a **decision without strong evidence**.

---

## 📌 Business Recommendations

- Run experiment longer (increase sample size)
- Test multiple variations (A/B/n testing)
- Optimize UX instead of full redesign
- Segment users more deeply (device, behavior)

---

## 🛠️ Tech Stack

- **Python**
- **Pandas** — Data manipulation  
- **NumPy** — Numerical operations  
- **Matplotlib / Seaborn** — Visualization  
- **Statsmodels** — Regression analysis  

---

## 📈 Skills Demonstrated

- Data Cleaning & Validation  
- Exploratory Data Analysis (EDA)  
- Statistical Inference  
- A/B Testing  
- Hypothesis Testing  
- Logistic Regression  
- Business Decision Making  

---

## 📌 How to Run

```bash
git clone <repo-link>
cd ab-testing-analysis
pip install -r requirements.txt
jupyter notebook       

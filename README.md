Here’s a **clean, professional GitHub summary** you can paste directly into your **README.md** for your **Kaggle Data Science Survey EDA project** 👇

---

## 📊 Data Science Survey Analysis (Kaggle 2017–2021)

**Dataset:** [Kaggle Data Science & Machine Learning Survey (2017–2021)](https://www.kaggle.com/datasets/kaggle/kaggle-survey-2021)
**Goal:** Explore responses from data science professionals and enthusiasts to understand trends in demographics, participation, and behavior.

---

### 🔍 Steps Performed

* Cleaned survey data: handled missing values, duplicates, and inconsistent categorical formatting.
* Applied **label encoding and mapping** for categorical responses (e.g., gender, age group).
* Extracted the **top 5 responses** for key questions (Year, Completion Time, Age Group, Gender Identity, and Country).
* Visualized results with bar charts using **Python (Pandas, Matplotlib, Seaborn)** or **Excel**.

---

### 📈 Key Insights from Charts

#### **Chart 1: Top 5 Responses for – (Year)**

* Only **2021** data available (~2050 responses).
* Indicates a limited dataset or filter issue — no data from other years.

> 📌 *Action:* Verify if earlier survey years are included or filtered out.

---

#### **Chart 2: Top 5 Responses for Time from Start to Finish (seconds)**

| Time (sec) | Count | Insight                              |
| ---------- | ----- | ------------------------------------ |
| 539        | ~9    | Most common completion time (~9 min) |
| 366        | ~7    | Fastest completions (~6 min)         |
| 743        | ~6    | Moderate                             |
| 866        | ~6    | Longest (~14.5 min)                  |
| 386        | ~6    | Also within quick range              |

> ⏱️ *Most respondents completed the survey in 6–15 minutes.*

---

#### **Chart 3: Top 5 Responses for Q1 (Age Group)**

| Age Group | Responses |
| --------- | --------- |
| 25–29     | ~22,500   |
| 22–24     | ~19,000   |
| 30–34     | ~15,500   |
| 18–21     | ~14,500   |
| 35–39     | ~10,500   |

> 👥 *The survey audience is predominantly young adults, especially ages 22–29.*

---

#### **Chart 4: Top 5 Responses for Q2 (Gender Identity)**

| Response          | Count   |
| ----------------- | ------- |
| male              | ~45,000 |
| man               | ~37,000 |
| female            | ~10,000 |
| woman             | ~9,000  |
| prefer not to say | ~1,500  |

> 🧑‍🤝‍🧑 *Gender responses show variations (“male” vs. “man”, “female” vs. “woman”), indicating inconsistent data entry.*

---

#### **Chart 5: Top 5 Responses for Q3 (Country)**

| Country | Count   |
| ------- | ------- |
| India   | ~24,000 |
| USA     | ~13,000 |
| Other   | ~5,500  |
| China   | ~4,000  |
| Russia  | ~3,500  |

> 🌍 *India and the United States dominate survey participation, followed by China and Russia.*

---

### ✅ **Summary Report**

| Chart               | Key Finding                                       |
| ------------------- | ------------------------------------------------- |
| **Year**            | Only 2021 data (~2050 responses) — incomplete.    |
| **Completion Time** | Most respondents took ~9 minutes.                 |
| **Age (Q1)**        | Young adults (22–29) dominate responses.          |
| **Gender (Q2)**     | “Male” + “Man” = ~82K; “Female” + “Woman” = ~19K. |
| **Country (Q3)**    | India leads (~24K), followed by USA (~13K).       |

---






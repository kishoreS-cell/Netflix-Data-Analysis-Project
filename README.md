# Netflix Data Analysis Project

An exploratory data analysis (EDA) and data cleaning project on the Netflix Movies & TV Shows dataset using Python, Pandas, Matplotlib, and Seaborn. This project was completed as part of the AI & ML Internship at Pluto Academy.

## 🛠️ Project Steps Completed
* **Step 1: Load & Inspect** — Checked the shape, missing values, duplicates, and data types.
* **Step 2: Data Cleaning** — Handled missing categorical values with "Unknown", dropped minor missing rows, corrected data types (`date_added` to datetime), and removed irrelevant columns (`show_id`).
* **Step 3: Exploratory Data Analysis** — Evaluated content distribution, top producing countries, and year-over-year growth metrics.
* **Step 4: Visualizations** — Generated 6 distinct charts (Pie, Bar, Line, Histogram, Scatter Plot, and Heatmap) to map trends visually.
* **Step 5: Insights Report** — Derived actionable business recommendations based on the findings.

## 📊 Key Insights & Business Recommendations

1. **Invest in TV Shows for Retention (Ref: Pie Chart):** The catalog is heavily skewed toward Movies (~70%). While movies draw initial views, TV shows generally keep subscribers engaged longer. Netflix should shift more budget toward multi-season TV shows to reduce subscriber churn.
2. **Expand the Indian TV Market (Ref: Bar Chart & Heatmap):** India is the second-largest content producer overall. However, the heatmap reveals a massive imbalance: India has produced nearly 900 movies but fewer than 100 TV shows. Netflix should aggressively invest in Indian TV series.
3. **Re-accelerate Production Pipelines (Ref: Line Chart):** Content acquisition peaked aggressively around 2019, followed by a noticeable dip in 2020. Netflix must ensure its production pipelines have fully recovered from this operational gap to maintain fresh catalog volume.
4. **Acquire Classic Content (Ref: Histogram):** The distribution shows a massive left skew, meaning the vast majority of the catalog is recent (post-2015). To appeal to cross-generational nostalgia, Netflix could strategically license more classic movies and shows from the 1980s and 1990s.
5. **Maintain Rapid Acquisition (Ref: Scatter Plot):** The data shows tight clustering in the top right, indicating that the gap between a modern title's original release and its addition to Netflix is extremely short. Netflix must maintain this rapid strategy to stay competitive with other streaming platforms.

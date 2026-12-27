https://github.com/user-attachments/assets/245425ef-b797-4972-bb81-2264cb6dfe4c

---


#  Ultra-Marathon Race Analytics Engine

A production-ready data analysis and visualization pipeline built to ingest, clean, and process a massive 258 MB global dataset containing over 7 million individual ultra-marathon race finishes. 

This project uncovers the deep behavioral demographics of endurance athletes, operational scheduling patterns of race organizers, and performance degradation dynamics across multi-variable categories.

---

## Quick Overview

1. **Why It Was Required (Business Problem):** Processing 7.4M+ raw race records caused local RAM bottlenecks, while coaches, athletes, and race organizers lacked empirical data on ultra-distance aging curves, pacing stability, gender physiology, and geographic event economics.
2. **How It Was Found (Methodology & Pipeline):** Built a decoupled Python/Pandas chunking pipeline that standardized 7.4M+ raw records into 26,784 clean 50km/50mi production rows, compressed them into Parquet format, and powered a sub-second Power BI DAX dashboard.
3. **What It Found (Key Analytical Insights):** Participation peaks between ages 38–41 (age 41 is the largest cohort with 1,088 finishers). 50-mile runners maintain flat velocity stability from ages 30–60, and the male-female speed gap narrows sharply from 0.64 MPH at 50km (7.73 vs. 7.09) to 0.41 MPH at 50mi (7.23 vs. 6.82). US public lands and sports tourism drive global event dominance.
4. **Business Benefits of the Data (Impact):** Demonstrates scalable big-data engineering on commodity hardware, gives endurance athletes age-graded pacing benchmarks (e.g., 8:48 min/mi elite 45+ 50K pace), and quantifies rural tourism ROI for event directors.

---

## 🌎 Project Scope: Why Focus on the United States (USA)?



When working with large-scale global behavioral data, arbitrary aggregation introduces administrative and geographic noise. This pipeline systematically isolates and zooms in on the **United States (USA)** market for several strategic, data-backed reasons:

1. **Market Mass & Sample Size Stability:** The USA represents the largest, most mature market in the world for organized ultra-marathons. Filtering for this subset yields hundreds of thousands of pristine records, creating a statistically significant sample space that eliminates outlier noise and guarantees smooth, reliable distributions.
2. **Standardization of Racing Distances:** Global ultra-marathon datasets frequently suffer from fragmented tracking due to the Metric vs. Imperial split. The USA provides a unique environmental microcosm where Imperial benchmarks (**50-mile and 100-mile**) are just as culturally institutionalized and tracked as standard Metric distances (**50km and 100km**), allowing for clean, head-to-head comparisons.
3. **Unified Operational & Permit Infrastructure:** Global cross-border comparisons suffer from wildly different regulatory frameworks. By holding the country constant to the USA, we look at events governed by similar trail permit structures and federal land limits. For example, the discovery that race sizes heavily peak under 100 finishers directly reflects the strict participant caps enforced by US land management agencies.
4. **Reliable Climate Variance:** The geographic footprint of the USA spans nearly every major climate zone—from alpine conditions to desert expanses. This wide variety within a single nation makes it an unparalleled proxy to study how extreme seasonal weather variations affect global athletic scheduling.

---

## 📊 Core Findings & Discoveries from the Dataset

Below are the definitive real-world insights, behavioral patterns, and operational truths discovered within the multi-million-row ultra-marathon dataset:

### 1. The Global Race Calendar & The "Blackout" Months
* **The Finding:** Ultra-marathon events do not happen evenly throughout the year. There is a massive, near-total drop-off in race finishes globally during **April** and **November**. Instead, race finishes peak drastically in deep winter and early autumn.
* **The Takeaway:** The ultra-running industry is entirely controlled by the weather. Organizers intentionally schedule a "blackout" during early spring and late autumn transitions because weather conditions are too unpredictable. They heavily favor cold-weather months to prevent runners from overheating over grueling distances.

* <img width="1016" height="782" alt="image" src="https://github.com/user-attachments/assets/63089e8d-0a66-48b1-b85b-ee8c468129f7" />


### 2. The 50km Commercial Dominance & Small Field Sizes
* **The Finding:** 50km races are overwhelmingly the most popular distance, outnumbering 50-mile races by a massive **4-to-1 margin**. Furthermore, despite the millions of rows in the total dataset, the vast majority of individual races are incredibly small, peaking sharply at fewer than 100 total finishers per event.
* **The Takeaway:** The 50km distance is the universal gateway for the sport. Because 50km (approx. 31 miles) is just a short step above a standard road marathon, it attracts the highest consumer demand. However, even with high demand, organizers purposely keep individual event sizes small and intimate to safely manage runner logistics and medical safety on isolated trails.

* <img width="1016" height="782" alt="image" src="https://github.com/user-attachments/assets/54241509-9b64-46c6-83c2-814765a220bc" />


### 3. Aging Lifespans vs. High-Velocity Outliers
* **The Finding:** There is a clear, steady decline in running speed as athletes get older. However, the data shows an incredibly dense population of active runners pushing well into their 60s, 70s, and 80s. 
* **The Takeaway:** While raw physical speed inevitably slows down with age, the dataset proves that ultra-running supports incredible athletic longevity. When looking at top speeds, the absolute fastest, extreme speed outliers in the data skew male, whereas female runners show a much tighter, highly consistent pace distribution with less erratic variance.

* <img width="1016" height="782" alt="image" src="https://github.com/user-attachments/assets/73d1c9d8-b2cf-4b6b-9cef-49ba0dc2961d" />


### 4. The Universal Runner Profile (40-42 Years Old)
* **The Finding:** In a massive dataset spanning multiple decades, countries, and climates, one exact number never changes: **the median age of an ultra-marathon finisher sits flawlessly between 40 and 42 years old.** This number remains mathematically identical whether the athlete is male or female, and whether they are running a race in the winter, spring, summer, or fall.
* **The Takeaway:** Ultra-marathon running is fundamentally a sport of maturity. The extreme physical and mental demands of surviving distances beyond a marathon do not favor young, explosive sprinters. Instead, the sport is globally dominated by a specific mature demographic that has spent years building both a deep aerobic base and the mental grit required to endure hours of physical discomfort.

<img width="1016" height="782" alt="image" src="https://github.com/user-attachments/assets/7f1050bb-1bd7-4225-a52d-636a2fdf2fa0" />



### 5. Athlete Demographics: Age Distribution by Gender

Evaluating the distribution of athlete ages across gender categories reveals a striking structural symmetry, highlighting a foundational characteristic of the ultra-marathon community.

* **Statistical Invariance:** The median age for both male and female competitors sits identically between **41 and 42 years old**. Furthermore, the Interquartile Range (IQR)—representing the middle 50% of the racing population—safely spans from **35 to 49 years old** for both groups. This mathematical alignment proves that the demographic core of the sport is perfectly independent of gender.
* **The Maturity Engine:** This uniform distribution underscores that ultra-endurance performance relies heavily on traits that come with age: a multi-year baseline of aerobic conditioning and the psychological resilience necessary to manage prolonged physical distress. 
* **Extrema & Lifespan Longevity:** While the core distributions match, the tails show unique variance. Both genders display remarkable athletic longevity with a steady trail of active outliers over the age of 70. However, the male distribution exhibits the widest overall lifespan range, capturing the absolute oldest competitors in the dataset up to age 85, while the female distribution sees slightly younger anomalous outliers descending down to age 9.

<img width="1016" height="782" alt="image" src="https://github.com/user-attachments/assets/5702391d-3c52-4748-996e-bd3ec421a1aa" />
 
---


## Repository Structure

```text
bitcoin-market-analytics/
├── Ultra_Marathon_Project.ipynb/    # Jupyter Notebook & exploratory visualizations
├── powerbi_dashboard/               # Power BI (.pbix), JSON theme, Figma SVG & dashboard preview
├── DATASET.md/                      # Dataset Infromation
└── README.md                        # Project documentation & key findings
```


---
## 👤 Contact & Connect

This end-to-end pipeline and analytical report was developed by **Tejas Jagtap**. 

I am a **Data Analytics learner** focused on bridging the gap between robust data infrastructure and executive decision-making. I specialize in designing clean ETL architectures, authoring complex server-side analytical data models, and translating tracking metrics into high-impact interactive visual stories.

* **Core Competencies:** Full-Stack Data Engineering, Database Modeling (SQL/PostgreSQL), Python Automation, UI/UX Dashboard Design (Power BI).
* **Let's Connect:** www.linkedin.com/in/tejasjagtap01 | [GitHub] https://github.com/tejasjagtap-01
* **Portfolio/Website:** https://www.datascienceportfol.io/tejasjagtap/projects/0 

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.

# Setu Dashboard Project

## 📊 Project Overview

**Domain:** Education / Training & Development  
**Difficulty:** Intermediate  
**Duration:** [Estimated completion time]  
**Status:** Completed

## 🎯 Objectives

- Analyze feedback from Setu Skill Enhancement Sessions
- Track student engagement and satisfaction across multiple workshops
- Evaluate trainer effectiveness and session interactivity
- Measure real-world application likelihood of learned skills

## 📁 Dataset Description

**Source:** Feedback forms from Setu Skill Enhancement Sessions  
**Size:** 30 students  
**Time Period:** Across 5 workshops

### Workshop Topics Covered:
1. **Communication Skills** (23.33% of participants)
2. **Canva** (23.33% of participants)
3. **Power BI** (20% of participants)
4. **Generative AI Tools** (16.67% of participants)
5. **Resume Building** (16.67% of participants)

### Data Files
Place your feedback data files in the `Data/` folder.

## 🔍 Business Questions

1. How effective are the different workshops in engaging students?
2. How likely are students to apply the learned skills in real life?
3. What aspects of the sessions do students value the most?
4. How effective are trainers across different workshop topics?
5. What is the overall satisfaction and confidence improvement among students?
6. How likely are students to recommend these workshops to others?

## 📈 Key Metrics & KPIs

- **Total Students Taught:** 30 students across all workshops
- **Average Age:** 22.70 years
- **Workshops Organised:** 5 different skill enhancement sessions
- **Overall Rating:** Distribution across Excellent, Average, Good, and Poor
- **Engagement Level:** Measured on scale from Somewhat to Not Engaging
- **Confidence Increase:** Tracked from "Not really" to "Yes a lot"
- **Skill Application Likelihood:** Rated on 1-5 scale
- **Trainer Effectiveness:** Measured by workshop title
- **Recommendation Likelihood:** Willingness to recommend workshops to others
- **Most Liked Aspects:** Clear explanation (76.67%) vs Hands-on activity (23.33%)

## 🛠️ Technical Implementation

### Data Preparation
- Data cleaning steps
- Transformations applied
- Data quality checks

### Data Model
- Fact tables
- Dimension tables
- Relationships
- Star/Snowflake schema

### DAX Measures
```dax
Total Sales = SUM(Sales[Amount])

Sales YoY Growth = 
DIVIDE(
    [Total Sales] - CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date])),
    0
)
```

### Visualizations

#### Page 1: Feedback Dashboard Overview
1. **Count of Email Address by Workshop Title** (Pie Chart) - Workshop participation distribution
2. **How likely are students to apply skills in real life?** (Line Chart) - Skill application likelihood
3. **Overall Rating of Students Workshop** (Bar Chart) - Rating distribution
4. **Confidence Increased** (Line Chart) - Confidence improvement levels
5. **Was the workshop interactive and engaging?** (Bar Chart) - Engagement assessment
6. **What did students like most about session?** (Donut Chart) - Preferred session aspects
7. **Key Metrics Cards** - Students Taught (30), Average Age (22.70), Workshops Organised (5)

#### Page 2: Trainer Effectiveness & Recommendations
1. **Sum of Trainer Effectiveness by Workshop Title** (Pie Chart) - Trainer performance analysis
2. **Likeliness to Recommend Others** (Area Chart) - Recommendation likelihood distribution

## 💡 Key Insights

- **Equal Popularity:** Communication Skills and Canva workshops had the highest participation (23.33% each)
- **Student Satisfaction:** Majority of students rated workshops as "Excellent" (~10 students)
- **Clear Communication Wins:** 76.67% of students appreciated clear explanations over hands-on activities
- **High Engagement:** Most workshops were rated "Somewhat" engaging, with room for improvement
- **Confidence Boost:** Significant confidence increase observed across participants
- **Trainer Performance:** Communication Skills trainer showed highest effectiveness (25.6%)
- **Young Demographic:** Average student age of 22.70 indicates primarily college-aged participants
- **Strong Recommendation:** High likelihood of students recommending workshops to others (peak at rating 5)

## 📊 Analysis

Documentation and analysis files can be found in the `Analysis/` folder.

### 📸 Dashboard Screenshots

**Page 1: Feedback Dashboard Overview**
![Setu Dashboard - Feedback Overview](Analysis/Screenshot%202025-12-30%20023644.png)

**Page 2: Trainer Effectiveness & Recommendations**
![Setu Dashboard - Trainer Effectiveness](Analysis/Screenshot%202025-12-30%20023728.png)

## 🚀 How to Run

1. Download or place your dataset in the `Data/` folder
2. Open `setu_dashboard.pbix` in Power BI Desktop
3. Refresh the data connections if needed
4. Explore the interactive dashboards

## 🎓 Skills Demonstrated

- [x] Power Query transformations
- [x] Data modeling (feedback survey data)
- [x] DAX calculations (aggregations, percentages)
- [ ] Time intelligence
- [x] Interactive visualizations (pie charts, line charts, bar charts, donut charts, area charts)
- [x] Performance optimization
- [ ] Row-level security
- [x] Custom visuals and formatting
- [x] KPI cards and metrics display
- [x] Survey data analysis
- [x] Educational analytics

---
**Date Created:** [Date]  
**Last Updated:** December 30, 2025

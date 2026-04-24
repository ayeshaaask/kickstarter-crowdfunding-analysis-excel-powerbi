# 📊 Kickstarter Crowdfunding Dashboard – Power BI

_Analyzing Kickstarter crowdfunding data to uncover project success patterns, backer behavior, and category performance using Power BI and Excel._

---

## 📌 Table of Contents
- <a href="#overview">Overview</a>
- <a href="#business-problem">Business Problem</a>
- <a href="#what-is-kickstarter">What is Kickstarter?</a>
- <a href="#dataset">Dataset</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#key-metrics--insights">Key Metrics & Insights</a>
- <a href="#dashboard-features">Dashboard Features</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Final Recommendations</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>Overview</h2>

This project delivers a comprehensive analysis of Kickstarter crowdfunding campaigns through an interactive Power BI dashboard. It explores what makes a project succeed or fail — across categories, countries, goal ranges, and time periods — enabling data-driven decisions for creators, investors, and analysts interested in the crowdfunding space.

---
<h2><a class="anchor" id="business-problem"></a>Business Problem</h2>

With over 365,000 projects launched on Kickstarter and only a 38.35% success rate, understanding what drives a campaign to succeed is critical. This project aims to:
- Identify which categories and countries have the highest success rates
- Understand how funding goal size impacts the likelihood of success
- Analyze backer behavior and pledge patterns
- Track platform growth trends over time (2010–2018)
- Surface top-performing projects and what they have in common

---
<h2><a class="anchor" id="what-is-kickstarter"></a>What is Kickstarter?</h2>

Kickstarter is a global crowdfunding platform where creators — filmmakers, musicians, artists, and designers — launch projects and raise funds from backers (the public). Key characteristics:
- **All-or-Nothing Model** — Backers are only charged if the project hits its full funding goal. If it falls short, no one is charged.
- **Reward-Based** — Backers receive perks (product copies, exclusive editions, experiences) in return — not equity or financial returns.
- **Creator Owned** — Project creators retain 100% ownership of their work.
- **Platform Fee** — Kickstarter earns 5% of successfully funded projects, plus ~3–5% payment processing via Stripe.

---
<h2><a class="anchor" id="dataset"></a>Dataset</h2>

- **Source**: Microsoft Excel data files
- **Scope**: Kickstarter project-level data across all major categories and countries
- **Key Fields**: Project name, category, country, funding goal, amount pledged, backer count, outcome (successful/failed/cancelled/live), campaign duration (days), launch year
- **Time Period**: 2009–2018

---
<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

- Microsoft Power BI (Interactive Dashboard, DAX Calculations)
- Microsoft Excel (Data Source, Data Preparation)
- Data Modeling (Relationships, Calculated Columns, Time Intelligence)
- GitHub

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
kickstarter-crowdfunding-analysis/
│
├── README.md
├── data/
│   ├── Calender.xlsx                    # Date/time dimension table
│   ├── crowdfunding_Category.xlsx       # Category-level data
│   ├── Crowdfunding_Creator.xlsx        # Creator-level data
│   ├── Crowdfunding_Location.xlsx       # Country/location data
│   └── Crowdfunding_projects_1.xlsx     # Main projects dataset
│
├── dashboard/
│   └── kickstarter-crowdfunding-analysis-dashboard.pbix   # Power BI dashboard file
│
├── images/
│   ├── dashboard_overview.png           # Main dashboard screenshot
│   └── dashboard_overview1.png         # Total vs Successful projects view
```

---
<h2><a class="anchor" id="key-metrics--insights"></a>Key Metrics & Insights</h2>

**Performance Overview:**
- Total Projects: 365,890
- Successful Projects: 38.35%
- Failed Projects: 51.45%
- Avg Days to Complete (Successful): 80.36 days
- Total Backers (Successful): 39.97M
- Total Amount Raised (Successful): $3.53 Billion

**Top Categories by Success Rate:**
1. Chiptune — 76.32%
2. Residencies — 73.97%
3. Anthologies — 70.10%
4. Dance — 65.50%
5. Indie Rock — 65.24%

**Success Rate by Goal Range:**
- < $5,000 → 49.14%
- $5,000 – $20,000 → 36.48%
- $20,000 – $50,000 → 27.54%
- $50,000 – $100,000 → 18.73%
- > $100,000 → 9.03%

**Key Findings:**
- Peak Platform Activity: 2014–2015 saw the highest number of project launches
- US Dominance: The US accounts for 278.52K projects — far ahead of GB (34.07K) and CA (14.77K)
- Goal Size Paradox: Projects with goals above $100K have a 95.33% success rate
- Small Goal Risk: Projects under $5,000 have the lowest success rate at 24.05%
- Top Earner: Pebble Time Smartwatch raised $20.33M with 78,471 backers in just 46 days

---
<h2><a class="anchor" id="dashboard-features"></a>Dashboard Features</h2>

Power BI Dashboard includes:
  - KPI Cards — Success rate, avg completion days, total backers, total amount raised
  - Donut Chart — Project outcome breakdown (successful / failed / cancelled / live)
  - Bar Chart (Country) — Total projects by country
  - Bar Chart (Category) — Total projects by category
  - Success Rate by Goal Range — Horizontal bar chart showing how funding goals relate to success
  - Top 20 Successful Categories — Ranked by success rate percentage
  - Project Trends Over Time — Year-wise total vs successful projects (2010–2018)
  - Successful Projects Table — Top campaigns by pledged amount, backers, and days
  - Dynamic Filters — Filter by category, country, and year

![Kickstarter Dashboard](images/dashboard_overview.png)
![Total vs Successful Projects](images/dashboard_overview1.png)

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/ayeshaaask/kickstarter-crowdfunding-analysis.git
```
2. Open Power BI Desktop

3. Load the dashboard:
```
File → Open → dashboard/kickstarter-crowdfunding-analysis-dashboard.pbix
```
4. Refresh data connections:
```
Home → Refresh → Refresh All
```
5. Interact with dashboard:
   - Use filters for category, country, and year analysis
   - Hover over charts for detailed insights
   - Click on elements for cross-filtering

---
<h2><a class="anchor" id="final-recommendations"></a>Final Recommendations</h2>

- Target niche music & art categories — Chiptune, Residencies, and Anthologies have the highest success rates despite lower volume
- Set ambitious but realistic goals — Projects with goals above $50K show surprisingly high success rates; don't undersell your campaign
- Plan for ~80 days — Successful projects average 80 days to completion; build timelines accordingly
- Focus on the US market — 76% of all projects originate from the US; English-language campaigns with US appeal dominate
- Invest in backer outreach — Top campaigns like Pebble and COOLEST COOLER built massive communities before launch
- Avoid the sub-$5K trap — Low goal projects have the worst success rate; it signals low seriousness to backers

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Ayesha Shaikh**  
Data Analyst  
📧 Email: skayesha318siddiqa@gmail.com  
🔗 [LinkedIn](https://www.linkedin.com/in/sk-ayesha-siddiqa)

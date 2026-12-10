# Rishi Nahar | Data Visualization Portfolio 2026

**Business Analytics Student, University of Arizona** · Aiming for analyst roles in consulting and business analytics

[Tableau Public](https://public.tableau.com/app/profile/rishi.nahar/vizzes) · [LinkedIn](https://www.linkedin.com/in/rishi-nahar/)

---

## 1. About Me

I'm a senior at the University of Arizona's Eller College of Management studying Accounting, Business Analytics and MIS, graduating in Spring 2027. I'm currently a Finance Analyst Intern with the City of Tucson, where I build financial projections and reports for leadership, and I've interned with Komatsu, CopperPoint Insurance and Deloitte.

This portfolio covers business intelligence, data analysis and visualization projects that turn data into business recommendations. It shows profitability analysis, data preparation, interactive reporting and data-driven decision-making using Tableau, Power BI, Excel, SQL and Python.

---

## 2. Featured Work

### 2.1 IMDb Movie Trends: Which Genres Should Lead Next Year's Ad Packages

**Client:** Student project, not affiliated with IMDb · **For:** Dana Ruiz, VP of Advertising Sales · **Decision:** which two or three genres should lead next year's genre-targeted ad packages

**Business Question:** Which genres should lead next year's genre-targeted ad packages for studios?

**Key Finding / Recommendation:** Lead with Sci-Fi, Biography and Action, the top genres for engagement per movie that aren't losing ground. Sci-Fi movies drew 4.9x the average movie's votes in 2012–2022, up from 4.3x. Biography held at 3.6x and Action grew to 1.9x. Animation and Fantasy still rank high, but their engagement fell 23% and 38%, so they're left out.

**Design Choice:** A dumbbell chart shows each genre's engagement level and its change over time in one row, with the three picks grouped at the top. I rejected a stacked area chart of total votes because totals reward the genres that release the most movies, like Drama. I rebuilt the dashboard to IMDb's brand standards, and since IMDb Gold reaches only 1.50:1 contrast on white, I used a black background, where it reaches 11.10:1.

**Built with:** Tableau (custom IMDb brand palette, Roboto typeface, contrast checking, navigation buttons), 105,199 movies from 2000 to 2022

**Dashboard:** [View the IMDb dashboard on Tableau Public](https://public.tableau.com/views/IMDbMovieTrends2000-2022ReleasesLanguagesGenresandRatings/IMDbMoviesDashboard)

### 2.2 Netflix Content Trends: Genre Mix, Production Hubs and Growth Markets

**Client:** Independent project, September 2025

**Overview:** Explores Netflix's global content trends, genre mix and production hubs, with insights on emerging markets, loyal creators and growth opportunities across audience segments. Inspired by a Netflix infographic by Pastor Emanuel Villagomez.

**Built with:** Tableau

**Dashboard:** [View the Netflix dashboard on Tableau Public]([https://public.tableau.com/views/NetflixProject_17581284905350/MainDashboard](https://public.tableau.com/views/NetflixProject_17581284905350/MainMenu?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link))

### 2.3 Wildcat Rewards Card Growth Analysis

**Client:** Bear Down Bank · **For:** VP Jordan Ellis · **Decision:** which customer group gets the Wildcat Rewards Card pilot mailing, and how many qualify

**Business Question:** Which customer markets should Bear Down Bank prioritize to grow its Wildcat Rewards credit card portfolio?

**Key Finding / Recommendation:** Send the pilot to Texas, Colorado, Nevada and Utah, where credit card penetration is below 35%. Together, these states have 92 eligible customers out of 207 (44.44%). Eligibility requires a FICO score of at least 670, no existing Bear Down Bank credit card, and a debt-to-income ratio below 2.0. DC is also below 35% but has only one customer, so it's excluded.

**Built with:** Tableau (relationships, FIXED LOD calculations, parameters, navigation buttons), Excel

**Dashboard:** [View the Wildcat Rewards Card Growth Analysis on Tableau Public](https://public.tableau.com/views/CardGrowthAnalysis-WildcatRewardOffers/ExploratoryDashboard)

---

## 3. More Work

### 3.1 Product Pitch with Generative AI in Adobe Express

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** whether to approve a six-week first phase to plan the early replacement of 355 non-contactless cards before April 2027

**Key Finding / Recommendation:** Approve the first phase. The deck is built around the toughest objection: "Why spend $2,840 when these cards will renew on their own?" On the normal schedule, the 355 cards trickle out at 32 to 55 a month through December 2027, while one April batch gets them to customers 4.2 months sooner on average for 20.97% of what a full replacement would cost.

**Built with:** Adobe Express

**Pitch deck:** [Pitch deck (PDF)](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/adobe)

**Training completed:** November 16, 2026

**AI use:** Claude (Anthropic, Claude Opus 5.5), November 8 and November 16, 2026, used to refine slide text, find errors and typos, and review the deck.

### 3.2 Data Storytelling with Adobe Express

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** whether to replace the 355 non-contactless cards expiring April through December 2027 early, for $2,840

**Key Finding / Recommendation:** Replace the 355 non-contactless cards expiring April through December 2027 early, for $2,840.

**Design Choice:** I paired a donut chart of all 1,693 non-contactless cards with a quarterly bar chart of the 440 that won't renew on schedule, because Renee's decision depends on separating cards that will be replaced anyway from the ones worth paying to replace early. I removed the month-by-month 2028–2030 detail, since those 85 cards are years from expiring and only pulled attention away from the 355-card batch.

**Built with:** Adobe Express

**Work sample:** [Work sample (PDF)](https://github.com/Rishi1725/Data_visualization_portfolio_2026/blob/main/adobe/nahar-data-storytelling.pdf) · [Adobe Express infographic](https://new.express.adobe.com/id/urn:aaid:sc:VA6C2:cab7c3fb-7c5a-5991-ac8c-c53dc82354a1?accept=true&invite=true&promoid=Z2G1FQKR&mv=other)

**Training completed:** November 2, 2026

**AI use:** Anthropic. (2026). Claude (Opus 5.5) [Large language model]. https://claude.ai. Used November 2, 2026, for logo design, page design ideas, and cross-checking calculations.

### 3.3 Card Portfolio Review: Contactless Readiness

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** which cards go in one early-replacement batch this quarter, and what it will cost

**Business Question:** Which non-contactless cards should Bear Down Bank replace early this quarter to get the most impact for the least cost?

**Key Finding / Recommendation:** Replace the 355 non-contactless cards expiring April through December 2027 now, for $2,840. Of the bank's 1,693 non-contactless cards, the 1,253 expiring by March 2027 renew automatically within six months, so replacing them early would waste money. Of the 440 left, 81% expire in just 9 of 42 months, so one batch covers most of the problem. The other 85 cards don't expire until 2028 or later and can wait.

**Design Choice:** A quarterly bar chart with the three 2027 quarters in navy and everything else in gray, plus labeled bands showing 355 cards in this batch and 85 in a later one. Monthly bars spread 42 months across the axis and made the labels too small to read, and a table would have hidden the 2027 cluster the recommendation rests on.

**Built with:** Tableau, Excel (5,802 cards across 2,000 customers)

**Dashboard:** [View the Contactless Readiness Analysis on Tableau Public](https://public.tableau.com/views/CardPortfolioReviewContactlessReadiness_17923951667150/ExploratoryDashboard)

### 3.4 Southwest Office Solutions Account Portfolio Analysis

**Client:** Southwest Office Solutions · **For:** Director of Sales · **Decision:** how to tier and serve the company's accounts

**Business Question:** Which customer segments and service tiers should be reviewed to improve net contribution?

**Key Finding / Recommendation:** Consumer and Corporate Inside Sales are the only two of nine segment-tier groups with negative net contribution: -$21,535 on $987,975 in revenue. Each Inside Sales account costs $400 to serve, but the average Consumer account earns $291 in gross profit and the average Corporate account earns $383. Move lower-profit accounts to the $60 Self-serve tier, or assign tiers by profit instead of revenue.

**Built with:** Tableau, Excel

**Dashboard:** [View the Account Portfolio Analysis on Tableau Public](https://public.tableau.com/views/Retail_Order_Analysis/AccountPortfolioDashboard)

### 3.5 E-Commerce Profitability Analysis

**Client:** Southwest Office Solutions · **For:** Anita Reyes, VP of Merchandising · **Decision:** which product subcategory gets the first margin-recovery review

**Business Question:** Which product subcategory should receive the first margin-recovery review?

**Key Finding / Recommendation:** Start with Tables, the lowest-margin subcategory at -8.46%, ahead of Bookcases (-2.93%) and Supplies (-2.69%). Investigate the cost and revenue drivers behind Tables' losses to find margin-recovery opportunities.

**Built with:** Tableau, Excel

**Dashboard:** [View the Profitability Analysis on Tableau Public](https://public.tableau.com/app/profile/rishi.nahar/viz/Retail_Profitability_Analysis/ExploratoryDashboard)

---

## 4. Training and Credentials

**Power BI story:** [View my Power BI certificates on Tableau Public](https://public.tableau.com/views/PowerBI-DatacampTrainingCertificate/PowerBIStory) · [Certificates folder](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/power-bi)

### 4.1 Introduction to Power BI

**Completion Date:** September 29, 2026 · **Provider:** DataCamp, in collaboration with Microsoft

**Professional Reflection:** Power BI provides an integrated environment for transforming business data into interactive reports that support decision-making. In earlier Excel projects, I manually summarized data to prepare results for analysis, while Power BI can aggregate data directly within visuals and refresh results as the underlying data changes. I would choose Power BI for recurring reporting because its data preparation, modeling and visualization capabilities support consistent analysis across larger datasets. This lets business stakeholders compare performance, explore trends and find insights without relying on manually updated summaries.

**Key Insights**

- **Data Preparation:** Power Query supports repeatable data-cleaning and transformation workflows.
- **Interactive Reporting:** Filters, slicers and drill-downs help users investigate trends and compare business performance.
- **Reporting Efficiency:** Integrated data modeling and visualization can reduce manual reporting work and simplify recurring updates.

### 4.2 Introduction to DAX in Power BI

**Completion Date:** October 4, 2026 · **Provider:** DataCamp

**Professional Reflection:** One calculation I created was `AvgProfit_x = AVERAGEX(Sales, Sales[ItemPrice] - Sales[ItemCost])`, which calculates the average difference between item price and item cost across the Sales table. I would use this as a measure when the goal is to analyze average profit across product categories or other report filters. It turns transaction-level price and cost data into a profitability metric that helps stakeholders compare products and spot stronger performers, without recalculating results for each category by hand.

**Key Insights**

- **DAX Calculations:** AVERAGEX evaluates an expression for each row and averages the results.
- **Measures and Filter Context:** Measures recalculate based on the current report context, which supports interactive comparisons.
- **Business Application:** Average price-cost differences help stakeholders compare products, within the costs included in the source data.

### 4.3 Data Visualization in Power BI

**Completion Date:** October 12, 2026 · **Provider:** DataCamp

**Professional Reflection:** One calculation I created was `Orders Above Target Profit Margin = SUMX(Orders, IF(Orders[Profit_Margin] > Orders[Target Profit Margin], 1, 0))`, which counts rows where actual profit margin beats the target. I would use this as a measure to show how many orders meet the profitability goal and let stakeholders explore the results with interactive filters. Turning row-level comparisons into one clear indicator makes it easier to track target attainment and find the products or categories that need attention.

**Key Insights**

- **KPI Development:** Conditional DAX logic can turn row-level comparisons into an aggregate performance indicator.
- **Visual Design:** Clear charts, focused KPIs and relevant filters help stakeholders see patterns without clutter.
- **Business Application:** Comparing actual and target margins helps stakeholders monitor profitability goals.

### 4.4 Adobe Digital Academy

- **Product Pitch with Generative AI in Adobe Express:** completed November 16, 2026
- **Data Storytelling with Adobe Express:** completed November 2, 2026

[Adobe work samples and badges](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/adobe)

### 4.5 AI Fluency: Framework & Foundations

[Certificate](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/ai)

### 4.6 Technical Skills

**Business Intelligence:** Power BI report development and dashboard creation · Data modeling and table relationships · Interactive reporting for performance monitoring

**Data Preparation:** Data cleaning and transformation in Power Query · Organizing data for analysis · Repeatable preparation workflows for report refreshes

**DAX and Calculations:** Measures and calculated columns · Iterator functions such as AVERAGEX and SUMX · Conditional logic and filter-responsive calculations

**Data Visualization:** Choosing the right chart for the business question · KPI indicators and conditional formatting · Slicers, filters and drill-downs

**Business Analysis:** Product profitability from price and cost data · Actual vs. target profit margins · Performance comparisons across products and categories

**Analytical Communication:** Turning technical calculations into business insights · Clear, focused visualizations · Communicating findings that support decisions

---

## 5. How I Use AI

I use AI as a second reviewer. I ask it to critique my dashboards against the Storytelling with Data framework, proofread my text, and double-check my calculations, then I decide what to keep. I don't use it to choose a recommendation or to produce numbers. Every figure in my work comes from my own Tableau and Excel analysis, and I've turned down AI suggestions when the data didn't support them. [See my AI work and certificate](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/ai)

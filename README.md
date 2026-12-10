# Rishi Nahar | Data Visualization Portfolio

**Business Analytics Student, University of Arizona** · Tableau · Power BI · Excel · Adobe Express

[Tableau Public](https://public.tableau.com/app/profile/rishi.nahar/vizzes) · [LinkedIn](https://www.linkedin.com/in/rishi-nahar/)

---

## 1. About Me

I'm a senior at the University of Arizona's Eller College of Management studying Accounting, Business Analytics and MIS, graduating in Spring 2027. I'm aiming for analyst roles in consulting and business analytics.

Every dashboard I build starts with one decision maker and one question, and every recommendation comes with the numbers behind it. I'm currently a Finance Analyst Intern with the City of Tucson, where I build financial projections and reports for leadership, and I've interned with Komatsu, CopperPoint Insurance and Deloitte.

**Tools:** Tableau, Power BI (DAX, Power Query), Excel, Adobe Express, SQL, Python

---

## 2. Featured Work

### All projects at a glance

| Project | Client | Built with | Link |
|---|---|---|---|
| ★ Wildcat Rewards pilot targeting | Bear Down Bank | Tableau, Excel | [Dashboard](https://public.tableau.com/views/CardGrowthAnalysis-WildcatRewardOffers/ExploratoryDashboard) |
| ★ Contactless card replacement batch | Bear Down Bank | Tableau, Excel | [Dashboard](https://public.tableau.com/views/CardPortfolioReviewContactlessReadiness_17923951667150/ExploratoryDashboard) |
| ★ Account tier profitability | Southwest Office Solutions | Tableau, Excel | [Dashboard](https://public.tableau.com/views/Retail_Order_Analysis/AccountPortfolioDashboard) |
| IMDb genre ad packages | IMDb | Tableau | [Dashboard](https://public.tableau.com/app/profile/rishi.nahar/vizzes) |
| Early replacement pitch deck | Bear Down Bank | Adobe Express | [Pitch deck](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/adobe) |
| Early replacement infographic | Bear Down Bank | Adobe Express | [PDF](https://github.com/Rishi1725/Data_visualization_portfolio_2026/blob/main/adobe/nahar-data-storytelling.pdf) |
| Product margin recovery | Southwest Office Solutions | Tableau, Excel | [Dashboard](https://public.tableau.com/app/profile/rishi.nahar/viz/Retail_Profitability_Analysis/ExploratoryDashboard) |
| Netflix content trends | Independent project | Tableau | [Dashboard](https://public.tableau.com/views/NetflixProject_17581284905350/MainDashboard) |

★ Featured below as full case studies.

### Send the Wildcat Rewards pilot to 92 eligible customers in Texas, Colorado, Nevada and Utah

**Client:** Bear Down Bank · **For:** VP Jordan Ellis · **Decision:** which customer group gets the Wildcat Rewards Card pilot mailing, and how many qualify

**Recommendation:** These four states have credit card penetration below 35%, and 92 of their 207 customers (44%) qualify: a FICO score of at least 670, no existing Bear Down credit card, and a debt-to-income ratio below 2.0. DC is also under 35% but has only one customer, so it's excluded.

**Design choice:** A filled map with the four target states in red and every other state in gray, each labeled with its eligible count. A bar chart compares rates well, but the map shows the four states sit together in the western half of the country, which matters for a regional mailing.

**Built with:** Tableau (customer and card files related on User, FIXED LOD calculations to count customers instead of cards, a FICO-cutoff parameter, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/views/CardGrowthAnalysis-WildcatRewardOffers/ExploratoryDashboard)

### Replace 355 non-contactless cards expiring Apr–Dec 2027 now, for $2,840

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** which cards go in one early-replacement batch this quarter, and what it will cost

**Recommendation:** Bear Down Bank has 1,693 non-contactless cards. The 1,253 expiring by March 2027 will renew on their own within six months, so paying to replace them early would waste money. Of the 440 left, 355 (81%) fall in one nine-month window, April through December 2027. One batch at $8 a card covers them for $2,840, and the other 85 cards don't expire until 2028 or later.

**Design choice:** A quarterly bar chart with the three 2027 quarters in navy and everything else in gray. Monthly bars spread 42 months across the axis and made the labels too small to read, and a table would have hidden the 2027 cluster the recommendation rests on.

**Built with:** Tableau (5,802 cards across 2,000 customers, replacement-window calculations, filter actions, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/views/CardPortfolioReviewContactlessReadiness_17923951667150/ExploratoryDashboard)

### Move lower-profit Inside Sales accounts to Self-serve: they bring in $988K but lose $21.5K

**Client:** Southwest Office Solutions · **For:** Director of Sales · **Decision:** how to tier and serve the company's accounts

**Recommendation:** Consumer and Corporate Inside Sales are the only two of nine segment-tier groups losing money, with -$21,535 in net contribution on $987,975 in revenue. Discounts aren't the cause. Each Inside Sales account costs $400 to serve, while the average Consumer account earns $291 in gross profit and the average Corporate account earns $383. Move lower-profit accounts to the $60 Self-serve tier, or assign tiers by profit instead of revenue.

**Design choice:** A bubble chart grouped by service tier, with size showing revenue and color showing net contribution. The two biggest Inside Sales bubbles are the two losing money, which is the whole story in one view.

**Built with:** Tableau (three source systems joined on order ID and reconciled to 9,906 records, calculated fields, filter actions, navigation buttons), Excel

[View the interactive dashboard on Tableau Public](https://public.tableau.com/views/Retail_Order_Analysis/AccountPortfolioDashboard)

---

## 3. More Work

### Lead next year's genre ad packages with Sci-Fi, Biography and Action

**Client:** IMDb · **For:** Dana Ruiz, VP of Advertising Sales · **Decision:** which two or three genres should lead next year's genre-targeted ad packages

**Recommendation:** Sci-Fi movies drew 4.9x the average movie's votes in 2012–2022, up from 4.3x. Biography held at 3.6x and Action grew to 1.9x. Animation and Fantasy still rank high, but they fell 23% and 38%, so I left them out.

**Design choice:** A dumbbell chart shows each genre's engagement and its change over time in one row. I rebuilt the dashboard to IMDb's brand standards and used its black background, since IMDb Gold reaches only 1.50:1 contrast on white but 11.10:1 on black.

**Built with:** Tableau (custom brand palette, Roboto typeface, calculated fields, navigation buttons)

[View on Tableau Public](https://public.tableau.com/app/profile/rishi.nahar/vizzes)

### Approve a six-week first phase to replace 355 cards before April 2027

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** whether to fund planning for an early card-replacement batch

**Recommendation:** Approve the first phase. On the normal schedule, the 355 cards trickle out at 32 to 55 a month through December 2027. One April batch gets contactless cards to customers 4.2 months sooner on average, for 20.97% of what a full replacement would cost.

**Design choice:** I built the deck around the toughest objection, "Why spend $2,840 when these cards will renew on their own?", and answered it on its own slide.

**Built with:** Adobe Express, generative AI

[Pitch deck](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/adobe)

### Replace 355 non-contactless cards early for $2,840, in one page

**Client:** Bear Down Bank · **For:** Renee Castillo, Director of Card Operations · **Decision:** whether to pay for early replacement of cards that won't renew on schedule

**Recommendation:** Replace the 355 non-contactless cards expiring April through December 2027 early, for $2,840.

**Design choice:** A donut chart of all 1,693 non-contactless cards next to a quarterly bar chart of the 440 that won't renew on schedule, because the decision depends on separating cards that will be replaced anyway from the ones worth paying for. I cut the 2028–2030 monthly detail so it wouldn't pull attention from the 355-card batch.

**Built with:** Adobe Express

[Work sample (PDF)](https://github.com/Rishi1725/Data_visualization_portfolio_2026/blob/main/adobe/nahar-data-storytelling.pdf) · [Adobe Express](https://new.express.adobe.com/id/urn:aaid:sc:VA6C2:cab7c3fb-7c5a-5991-ac8c-c53dc82354a1?accept=true&invite=true&promoid=Z2G1FQKR&mv=other)

### Start the margin-recovery review with Tables, at a -8.46% margin

**Client:** Southwest Office Solutions · **For:** Anita Reyes, VP of Merchandising · **Decision:** which product subcategory gets the first margin-recovery review

**Recommendation:** Tables has the lowest profit margin of any subcategory at -8.46%, ahead of Bookcases (-2.93%) and Supplies (-2.69%). Start there, and look at pricing, product costs and shipping before making changes.

**Design choice:** A treemap shows every subcategory's margin at once, with color separating the three money-losing subcategories from the rest of the product mix.

**Built with:** Tableau, Excel

[View on Tableau Public](https://public.tableau.com/app/profile/rishi.nahar/viz/Retail_Profitability_Analysis/ExploratoryDashboard)

### Netflix content trends: genre mix, production hubs and growth markets

**Client:** Independent project · **Focus:** where Netflix's content is produced, what it's made of, and where it's growing

**What it shows:** Netflix's global catalog by genre mix, production country and growth over time, to spot emerging markets and opportunities across audience segments.

**Design choice:** Inspired by an infographic by Pastor Emanuel Villagomez.

**Built with:** Tableau

[View on Tableau Public](https://public.tableau.com/views/NetflixProject_17581284905350/MainDashboard)

---

## 4. Training and Credentials

**Adobe Digital Academy** · [Work samples and badges](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/adobe)

- **Product Pitch with Generative AI in Adobe Express** (November 16, 2026): badge earned
- **Data Storytelling with Adobe Express** (November 2, 2026): badge earned

**Power BI (DataCamp, in collaboration with Microsoft)** · [Certificates](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/power-bi) · [Power BI story on Tableau Public](https://public.tableau.com/views/PowerBI-DatacampTrainingCertificate/PowerBIStory)

- **Data Visualization in Power BI** (October 12, 2026): I can build KPI measures with SUMX and conditional logic to track how many orders hit a target profit margin.
- **Introduction to DAX in Power BI** (October 4, 2026): I can write DAX measures like AVERAGEX to compare average profit across products as report filters change.
- **Introduction to Power BI** (September 29, 2026): I can build Power BI reports that refresh when the data changes, which replaces summaries I used to rebuild by hand in Excel.

**AI Fluency: Framework & Foundations** (September 2026) · [Certificate](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/ai)

---

## 5. How I Use AI

I use AI as a second reviewer. I ask it to critique my dashboards against the Storytelling with Data framework, proofread my text, and double-check my calculations, then I decide what to keep. I don't use it to choose a recommendation or to produce numbers. Every figure in my work comes from my own Tableau and Excel analysis, and I've turned down AI suggestions when the data didn't support them. [See my AI work and certificate](https://github.com/Rishi1725/Data_visualization_portfolio_2026/tree/main/ai)

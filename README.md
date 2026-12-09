# ShopZone: Why Did Conversions Drop in September?

A diagnostic analysis of an e-commerce store's performance across two months. In September, ShopZone got **44% more sessions** and spent **62.5% more on ads**, but **revenue fell 13%** and the **conversion rate dropped from 7.4% to 4.2%**. This project uses pandas and statistical testing to find out why.

## The question

More traffic and a bigger marketing budget should mean more sales. When they don't, the cause is usually one of three things: lower-quality traffic, a broken user experience, or both. This analysis checks each one.

## Data

Three related datasets (Excel), joined on `session_id`:

| File | Contents |
|---|---|
| `shopzone_sessions.xlsx` | 3,050 sessions: customer, traffic source, device, funnel steps (cart → checkout → purchase), order value |
| `shopzone_marketing.xlsx` | Ad spend by channel and month |
| `shopzone_technical_report.xlsx` | Page load time, technical errors and checkout outcome per session |

## Key findings

**1. The new traffic was low quality**
- TikTok ad spend went up more than 4x (1,800 → 7,700 AZN), and TikTok sessions grew from 120 to 750.
- But TikTok converted at only **2.1%**, the lowest of any channel. Most of the extra traffic came from the channel least likely to buy.
- Google Ads and Organic conversion also fell (9.8% → 5.1% and 8.2% → 5.9%).

**2. Mobile had a technical problem in September**
- August had 0 technical issues. September had **279, every one of them on mobile**. That is 23.6% of September mobile sessions.
- In September, sessions with a technical issue converted at **1.1%**, compared with **4.7%** for sessions without one.
- Average mobile page load time rose from **3.20s to 3.92s**, while desktop and tablet stayed flat.

**3. The load-time increase is statistically significant**
- A Shapiro–Wilk test showed September mobile load times are not normally distributed, so I used a non-parametric **Kolmogorov–Smirnov test**: the August and September distributions differ (p < 0.001).
- As a baseline, a **one-way ANOVA** on August data (after checking normality with Shapiro–Wilk and equal variances with Levene's test) followed by **Tukey HSD** showed that all three devices differ in load time: desktop is fastest, then mobile, then tablet.

## Conclusion

The September drop has two causes that add up. Budget moved toward a channel (TikTok) that brings many visitors but few buyers, and at the same moment a mobile-only technical issue slowed pages and blocked purchases for about a quarter of mobile users. **Recommendations:** fix the mobile issue first, since it affects every channel, then review TikTok spend based on cost per purchase rather than sessions.

## Tools

Python · pandas · NumPy · SciPy (Shapiro–Wilk, Levene, ANOVA, Kolmogorov–Smirnov) · statsmodels (Tukey HSD)

## How to run

```bash
pip install pandas numpy scipy statsmodels openpyxl
jupyter notebook E-commerce_project.ipynb
```
Put the three Excel files in a `data/` folder next to the notebook.


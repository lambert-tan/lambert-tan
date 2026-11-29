# Hi, I’m Lambert 👋

### I like turning messy data into answers people can actually use.

I’m studying for a Master of Management in Analytics at Queen’s University. Before grad school, I studied statistics and worked with banking clients at RBC and TD. What drew me to analytics was the part between “we have data” and “so what should we do?”

Outside my analytics work, I’m building [CanadaGo](#canadago), a mobile app for those days when you want to get outside but have no idea where to go.

📍 Toronto · 🐶 Usually working with my dog, Amiu, nearby

## 🧰 Skills in practice

| Skill | How I use it | Work sample |
|---|---|---|
| SQL and data quality | Aggregate items and payments before joining them to orders, so a basket with three items still counts as one customer outcome. | [DuckDB order pipeline](https://github.com/lambert-tan/olist-negative-review-prediction/blob/main/sql/01_build_master_orders.sql) |
| Customer segmentation and model validation | Use Python to identify order patterns, then evaluate how well risk scores concentrate negative reviews within a service team’s review capacity. | [Clustering notebook](https://github.com/lambert-tan/olist-negative-review-prediction/blob/main/notebooks/02_clustering.ipynb) · [Score validation](https://github.com/lambert-tan/olist-negative-review-prediction/blob/main/docs/model_validation_report.md) |
| Statistical modelling and communication | Estimate how listing characteristics relate to asking price, build a Tableau view for exploring comparable properties, and explain the estimates in a short memo for hosts. | [Tableau dashboard](https://public.tableau.com/views/Toronto_Airbnb_Pricing_Analytics/Dashboard01MarketPulse) · [Pricing memo](https://github.com/lambert-tan/toronto-airbnb-pricing-analytics/blob/main/reports/business_memo.md) |
| Operational planning | Simulate the same nights under two transfer policies to isolate the effect of bed availability on unmet demand. | [Python sensitivity analysis](https://github.com/lambert-tan/toronto-warming-centre-optimization/blob/main/notebooks/warming_centre_end_to_end.ipynb) |

## 📂 Selected projects

<a id="canadago"></a>

### 📱 CanadaGo · Mobile app in development

Sometimes I have twenty minutes for a walk and want to see a different part of Toronto. With CanadaGo, you pick how long you want to walk and the app takes you on a mystery trip. You get directions along the way, but the destination stays hidden until you arrive. Once there, you can check in, collect a stamp and keep a postcard from the walk in your trip journal.

I’m building it with **React Native, Expo and TypeScript**. On the High Park route, the app checks two GPS readings near the destination before revealing it, so a stray reading won’t spoil the surprise. I’m also designing the community side around what happens after a walk, when you can share a discovery and hear from other people who’ve been there.

### 📈 Testing a quarterly stock-picking strategy

For a graduate project at Queen’s, I compared three models that ranked stocks in technology, industrials and energy. Each quarter, we put equal amounts into the random forest’s top 30 picks. Over 67 quarters, those picks returned **15.3% a year before trading costs**, against **13.0%** for holding every eligible stock in equal amounts. What gave me pause was how small the margin became once we accounted for trading. At an assumed cost of 0.5% per dollar traded, the annual advantage fell to 0.3 percentage points. I’d want to see that edge hold up in live testing before recommending the strategy to clients.

[Project and results](https://github.com/lambert-tan/factor-investing-backtest) · [Research notebook](https://github.com/lambert-tan/factor-investing-backtest/blob/main/research.ipynb)

### 🛒 Prioritizing customer follow-up at Olist

If a service team can review one in ten orders, when should it choose them? I built an order-level dataset from eight source tables and compared two rankings on the same held-out orders. At placement, the highest-risk 1,917 orders included **567** that received a one- or two-star review. At delivery, the same number of review slots identified **1,071**. Waiting gives the team a better-targeted list, but less time to resolve a problem before the customer experiences it.

[Project and results](https://github.com/lambert-tan/olist-negative-review-prediction) · [SQL pipeline](https://github.com/lambert-tan/olist-negative-review-prediction#sql-pipeline-duckdb) · [Validation report](https://github.com/lambert-tan/olist-negative-review-prediction/blob/main/docs/model_validation_report.md)

### 🏙️ Benchmarking Toronto Airbnb asking prices

For a host choosing a nightly rate, the first decision is which listings belong in the comparison. I led the original graduate project and rebuilt the analysis and pricing app for this portfolio. Across 15,332 listings, entire homes had a median asking price of CAD 167, compared with CAD 65 for private rooms. In the regression, the estimated difference was **43.8%** at comparable capacity, location and other measured characteristics. I’d use the dashboard to find comparable properties before using the model to explore a rate.

[Project and SQL](https://github.com/lambert-tan/toronto-airbnb-pricing-analytics#sql-layer-duckdb) · [Tableau dashboard](https://public.tableau.com/views/Toronto_Airbnb_Pricing_Analytics/Dashboard01MarketPulse) · [Pricing app](https://toronto-airbnb-pricing-analytics-jthhn2unchpj3ewyfbnyfq.streamlit.app/)

### ❄️ Stress-testing Toronto warming centre capacity

Our graduate team developed a staffing plan for seven warming centres. I rebuilt the demand simulation in Python to see where that plan could fall short. In the original extreme-weather scenario, nine people were turned away. Across 574 simulated extreme nights, the average was **17 per night**. I also tested what happens when two extreme-weather sites cannot receive transfers on moderate nights. With the same arrivals and staff, unmet demand appeared on **29.7% of moderate nights**. Before requesting more beds, I’d ask operators which sites can actually receive a referral on each shift.

[Project and scenario results](https://github.com/lambert-tan/toronto-warming-centre-optimization) · [Simulation notebook](https://github.com/lambert-tan/toronto-warming-centre-optimization/blob/main/notebooks/warming_centre_end_to_end.ipynb)

![Physical beds and the number of clients staff can support at each of seven Toronto warming centres](https://raw.githubusercontent.com/lambert-tan/toronto-warming-centre-optimization/main/assets/capacity_by_centre.svg)

I also use Excel in my banking and portfolio analysis work.

[LinkedIn](https://www.linkedin.com/in/lamberttan/) · [Email](mailto:tanjianglin845@gmail.com)

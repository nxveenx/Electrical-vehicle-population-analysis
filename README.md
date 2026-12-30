# Electric Vehicle Population Analysis

SQL analysis of electric vehicle (EV) registrations in the United States, with a Power BI report on Tesla models.

![Power BI report: Tesla count, models, range and location](images/tesla-power-bi-report.png)

## Questions answered

- Which cities, counties and states have the most EVs?
- Which makes and models are the most common?
- What is the average electric range of each model?
- How are Tesla's models split by count, range and location?

## How it works

1. Loaded the EV population data, published on a US government website, into a SQL database.
2. Explored it in SQL: counts by city, county and state, the most common models, and average range by make and model.
3. Built a Power BI report focused on Tesla.

The report covers about 26,000 Teslas. Model 3 is the most common, followed by Model S.

## Files

| File | What it is |
|---|---|
| [`Ev_pop.sql`](Ev_pop.sql) | The SQL queries |
| [`Tesla Vehicle Distribution Analysis.pbix`](Tesla%20Vehicle%20Distribution%20Analysis.pbix) | Power BI report, opens in Power BI Desktop |
| [`Tesla Vehicle Distribution Analysis.pdf`](Tesla%20Vehicle%20Distribution%20Analysis.pdf) | The same report as a PDF |

**Tools:** SQL, Power BI

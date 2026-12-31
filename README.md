<p align="center"><img src="header.svg" width="100%" alt="Salman Asif, Data Science + AI Engineering at Penn State"></p>

<p align="center">
<a href="https://www.linkedin.com/in/salmanaasif/"><img src="https://img.shields.io/badge/LinkedIn-333333" alt="LinkedIn"></a>
<a href="https://walk-psu-nittany-ai.vercel.app"><img src="https://img.shields.io/badge/WalkPSU-333333" alt="WalkPSU"></a>
</p>

---

## About

I'm studying Data Science Engineering at Penn State with a minor in AI Engineering, and I like taking messy data and turning it into something people can use.

As a data and software intern, I replaced a manual review with Python and SQL checks that caught bad records before analysis, and delivered six Excel and Power BI reports a week. Outside of class I work in retail at Target.

I graduate in May 2027 and I'm looking for full-time data analyst or analytics engineering roles.

---

## Projects

| Project | What it does |
|---|---|
| **[WalkPSU](https://github.com/srivkl1/WalkPSU-NittanyAI)** · [live app](https://walk-psu-nittany-ai.vercel.app) | Live map of Penn State campus events, with 18,000 visits |
| **[Nursing Home Risk Model](https://github.com/aasifsalmann/nursing-home-risk)** | Predicts which U.S. nursing homes will have a serious violation at their next inspection |

---

### [WalkPSU](https://github.com/srivkl1/WalkPSU-NittanyAI) — live campus events map

Students find events, walk there and check in. Clubs see how many people came, and how many came back. I helped build it, sharing work across the data pipeline, dashboards and AI features.

- Events sync into PostgreSQL every 30 minutes and are matched to 958 campus building footprints
- Club dashboards show whether attendees return, using only aggregate counts to protect student privacy
- A Gemini assistant finds events, handles RSVPs and plans walking routes, with server-side checks on what the model returns
- A photo of a flyer becomes a draft event for an organizer and admin to review

`TypeScript` `PostgreSQL` `Supabase` `Gemini API` `Vercel`

---

### [Nursing Home Risk Model](https://github.com/aasifsalmann/nursing-home-risk) — which homes should inspectors check first?

It uses public Medicare inspection, complaint and staffing records. I wrote down the test rules first, then scored the model once on 7,437 inspections from 2026.

- Flagging 10% of homes in each state caught 19.5% of serious violations, against 14.2% using the last inspection alone
- Nationally, it did not clearly beat simply using each state's past rate
- Serious violation rates ran from 1.1% in Arizona to 33.6% in Utah, and home size and staffing explained little of the gap
- A three-page Power BI dashboard shows which homes to check first, state gaps and what the model gets wrong

<a href="https://github.com/aasifsalmann/nursing-home-risk#dashboard"><img src="https://raw.githubusercontent.com/aasifsalmann/nursing-home-risk/main/docs/images/state_gaps.jpg" width="100%" alt="Dashboard page showing serious violation rates by state"></a>

`SQL (DuckDB)` `Python` `pandas` `scikit-learn` `Power BI`

---

## Tools

**Languages:** Python, SQL, R, TypeScript  
**Data:** pandas, scikit-learn, PostgreSQL, DuckDB  
**Reporting:** Power BI, Excel

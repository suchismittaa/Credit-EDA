# Credit Risk EDA — an interactive data investigation

An exploratory data analysis of a 1,000-applicant credit risk dataset, presented as a single self-contained website rather than a notebook export.

**Live structure:** raw data → cleaning → borrower profiles → default patterns → previous-application history → insights.

---

## Project overview

The dataset:

- `credit.csv` — 1,000 loan applications (`customer_id`, `application_date`, `income`, `education`, `age`, `loan_amount`, `default`)
- `previous_applications.csv` — 2,000 historical applications, joined back to `credit.csv` on `customer_id`
- `credit_eda.ipynb` — the original analysis notebook: the source of truth for every method used on the website

The notebook walks through five stages: cleaning (part 1 and 2), univariate analysis, bivariate/multivariate analysis, and a historical merge with feature engineering (`past_default_count`). `index.html` re-implements that exact pipeline in the browser — duplicate removal, numeric coercion, missing-value flagging and median imputation, education standardisation, IQR outlier capping, and the customer-level merge — so the numbers on the page are computed live from the CSVs, not typed in by hand.

## What was improved

**Presentation**

- Turned a linear notebook into a scroll-driven, story-structured website (data → borrower → distribution → default → differences → history → insights), with an interactive applicant explorer, a previous-application timeline, live-filterable charts, and expandable "why" explanations for each cleaning step.

**Analysis honesty**

- The notebook's initial inspection reports zero duplicates and zero missing values, while a later cell still builds an `income_missing` flag and imputes. The site keeps both facts visible and explains the distinction (the flag is a defensive safeguard that happens not to trigger on this particular file, not a contradiction).
- Surfaced a genuine limitation in `past_default_count`: it's built as `groupby('customer_id')['default_prev'].transform('sum')` after a left join, so a customer with **no** previous-application record and a customer with previous applications but **no** prior defaults both end up with the same value, `0`. That ambiguity is called out explicitly in Section 05 rather than glossed over.
- The correlation section states plainly that every numeric variable (income, age, loan amount) correlates with `default` at close to zero in this sample — the honest reading of the data, not an inflated claim.
- Every "Key Insight" is generated from the same computed statistics shown elsewhere on the page, not asserted independently of them.

**What was *not* added:** no predictive model, no AI chatbot, no fake "risk score." This stays an EDA project.

## Frontend

- **One file:** `index.html` contains all HTML, CSS, and JavaScript, plus the two CSVs pre-converted into compact embedded JS arrays — so it works by opening the file directly (`file://`), with no build step, no server, and no dependency install.
- **One external dependency:** [Chart.js](https://www.chartjs.org/) via CDN, for the income histogram, education bar chart, and past-default-count distribution. The box plot, correlation heatmap, timeline, and hero visualization are hand-drawn SVG/Canvas to avoid pulling in a second charting library.
- **Design direction:** an editorial-financial aesthetic — warm off-white background, charcoal text, deep navy and muted emerald accents, hairline borders — deliberately avoiding the dark-mode/glassmorphism/neon look common to AI-generated portfolio sites.
- Responsive down to mobile, with visible keyboard focus states, semantic HTML, and `prefers-reduced-motion` support.

## How to run it

Just open `index.html` in a browser — double-click it, or:

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

No installation, build step, or local server required. (Chart.js loads from a CDN, so an internet connection is needed for that one library; everything else — data, layout, interactivity — is fully local.)

## How to deploy it

Any static host works, since this is a static site with no backend:

- **GitHub Pages:** push this repository to GitHub, then enable Pages on the `main` branch (root) in repo settings.
- **Vercel / Netlify:** import the repository and deploy with no build command and `/` as the output directory.

## Technologies used

| Layer | Technology |
|---|---|
| Structure & styling | Hand-written HTML5 / CSS3 |
| Interactivity | Vanilla JavaScript (ES6+) |
| Charting | Chart.js (CDN) |
| Custom visuals | Inline SVG + Canvas 2D |
| Fonts | Newsreader, Inter, IBM Plex Mono (Google Fonts) |
| Source analysis | Jupyter / pandas (`credit_eda.ipynb`) |

## Limitations

- The dataset is small (1,000 applications) and, as the analysis shows, no single variable in it correlates strongly with default — so this project intentionally stops at exploration rather than modelling.
- `past_default_count` conflates "no history" with "clean history" (see above); a production feature would separate the two.
- Sample sizes shrink quickly for customers with 2+ prior defaults, so those buckets are shown but flagged as directional rather than conclusive.

## Repository structure

```
Credit-EDA/
├── index.html                  # the entire website
├── credit_eda.ipynb            # source notebook (analysis of record)
├── credit.csv                  # primary dataset
├── previous_applications.csv   # historical applications
├── README.md
├── LICENSE
└── .gitignore
```

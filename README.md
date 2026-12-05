# Rentickle Prototype

A static front-end prototype of a product-rental website, built with HTML, CSS and JavaScript and deployed on Vercel.

**Live demo:** [https://retickledeploy.vercel.app/#home]

---

## Overview

This project is a lightweight website prototype for a rental platform where users can browse products and explore the brand experience. It has no backend or build step, so it can be hosted for free as a static site.

> **Note:** Replace the bracketed items below with the real details of the project (pages, features, your role) before publishing.

## Features

- [Home page with branding and product sections]
- [Responsive layout for desktop and mobile]
- [Brand assets and product images]
- Deployed with automatic redeploys on every push to `main`

## Tech Stack

| Area | Tool |
|---|---|
| Markup and styling | HTML5, CSS3 |
| Interactivity | JavaScript |
| Hosting | Vercel |
| Version control | Git and GitHub |

## Project Structure

```
├── index.html     # Entry point
├── src/           # Styles and scripts
├── images/        # Product and page images
└── brand/         # Logos and brand assets
```

## How to Run Locally

No installation is needed.

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/rentickle-prototype.git
   cd rentickle-prototype
   ```
2. Open `index.html` in your browser.
   Or serve it locally with Python:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deployment (Vercel)

1. Push the project to GitHub.
2. On [vercel.com](https://vercel.com), choose **Add New → Project** and import the repo.
3. Set **Framework Preset** to `Other`, and leave the build and output settings empty.
4. Click **Deploy**.

---

## Analytics Perspective (Proposed Extension)

This prototype does not collect or analyze data yet. If it were extended into a data-driven product, these are the analyses I would set up:

| Business question | Metric | Possible tool |
|---|---|---|
| Which products attract the most interest? | Views and clicks per product | Google Analytics 4 events |
| Where do users drop off before enquiring? | Funnel conversion rate | GA4 funnel exploration |
| Which traffic sources bring the best leads? | Conversion rate by source | GA4 / UTM tracking |
| Which categories and rental durations are most popular? | Share of enquiries by category and tenure | SQL on an enquiries table |
| How are users engaging on mobile vs desktop? | Sessions, bounce rate, time on page | GA4 |

**Next steps:** add event tracking, store enquiries in a database (PostgreSQL), analyze them with SQL, and visualize them in a Power BI dashboard.

> This section describes planned work, not completed analysis. See my [Customer Behavior Analysis](https://github.com/HarshMagarde/Customer_Behavior_Analysis) project for a full analytics workflow (Python, PostgreSQL, Power BI).

---

## My Contribution

[Describe exactly what you did, for example: deployed the site on Vercel, fixed file paths, wrote documentation, proposed the analytics plan. Be specific and accurate.]

## Author

**Harsh Magarde**
[GitHub](https://github.com/HarshMagarde) · [LinkedIn](https://www.linkedin.com/in/harsh-magarde-4680902a6/) · harshmagarde123@gmail.com

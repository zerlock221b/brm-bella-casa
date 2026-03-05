# Bella Casa Café — Customer Experience Report

An interactive, single-file web report presenting the findings of a quantitative customer experience survey conducted at Bella Casa Café, a neighbourhood café near the main gate of IIM Bodh Gaya. Built as part of the **Business Research Methods** course assignment (Exploratory Sequential Design).

---

## 📁 Project Resources

| Resource | Link |
|---|---|
| 📂 Main Folder | [SharePoint](https://iimbodhgaya-my.sharepoint.com/:f:/g/personal/md_zakirnaseem2029i_iimbodhgaya_onmicrosoft_com/IgDN81qvFAfFT4UrkfHTObZdAWz_YYr3-iydHoAZVUv7EfQ?e=geRhg0) |
| 📊 Form Data | [SharePoint](https://iimbodhgaya-my.sharepoint.com/:x:/g/personal/md_zakirnaseem2029i_iimbodhgaya_onmicrosoft_com/IQDpu7rAF3y1SLEJXo7e7PbiAewUpnb7symWUyPm1rAXFkc?e=4YGL22) |
| 📈 Analysed Data | [SharePoint](https://iimbodhgaya-my.sharepoint.com/:x:/g/personal/md_zakirnaseem2029i_iimbodhgaya_onmicrosoft_com/IQCnWuOPhx2uSbFXl7l_h23ZAcdQVXqbgiqHbgzWQaCIkZw?e=JQ4YlQ) |
| 📝 Main Report | [SharePoint](https://iimbodhgaya-my.sharepoint.com/:w:/g/personal/md_zakirnaseem2029i_iimbodhgaya_onmicrosoft_com/IQBc-2TZfkGlQ6yFWJxB6up6AQOqI4BGwAnNI3UK_efd-9w?e=s4Eux4) |
| 🐍 Python Code | [SharePoint](https://iimbodhgaya-my.sharepoint.com/:u:/g/personal/md_zakirnaseem2029i_iimbodhgaya_onmicrosoft_com/IQAPClrAyGy4Q6AokL-STR7KAUU8iixi03LzJpst4B4R2Mo?e=a2uiw9) |

---

## 👥 Research Team

| Name | ID |
|---|---|
| Mohammed Zakir Naseem | IPM/2143/04 |
| Aishvin Kainth | IPM/2103/04 |
| Akshit Bhran | IPM/2105/04 |
| Arnav Chatterjee | IPM/2177/04 |
| Ashutosh Patel | IPM/2118/04 |
| Atharv Gupta | IPM/2119/04 |
| Mansha Tushamar | IPM/2140/04 |
| Russhil Chawla | IPM/2174/04 |
| Yuvraj Garg | IPM/2168/04 |

---

## 📋 About the Report

### Context
This report is the output of a two-phase research study on the customer experience at a local café near IIM Bodh Gaya's entrance. Phase 1 involved qualitative in-depth interviews (~10 customers) to identify key CX drivers. Phase 2 translated those findings into a structured 25-question Likert-scale survey administered to ~100 customers.

### Key Findings
- **Overall Satisfaction: 2.82 / 5** — below neutral, with 40% of customers rating their experience 1 or 2 out of 5
- **Location Score: 4.35 / 5** — the highest-rated item in the entire survey and the café's primary competitive advantage
- **Smoker Satisfaction Gap: +1.19** — smokers rate the café 3.43 vs non-smokers at 2.24, representing two very different experiences within the same space

### Report Sections
1. **Survey Scores** — All 18 Likert items scored 1–5 with animated bar visualisations
2. **Visit Patterns** — Frequency and duration charts (Chart.js bar + doughnut)
3. **The Divide** — Smoker vs non-smoker satisfaction comparison
4. **Key Insights** — Six thematic findings derived from the data
5. **Correlations** — Pearson correlation of each construct against overall satisfaction (Q23)
6. **Recommendations** — Six prioritised, actionable recommendations
7. **Customer Voices** — Verbatim open-ended responses from Q25

---

## 🛠 Technical Details

### File Structure
```
index_.html       # Single self-contained HTML file — no build step required
README.md         # This file
```

### Dependencies (loaded via CDN — no installation needed)
| Library | Version | Purpose |
|---|---|---|
| Chart.js | 4.4.1 | Bar and doughnut charts |
| Google Fonts | — | Playfair Display & DM Sans typefaces |

### Running Locally
Simply open `index_.html` in any modern web browser — no server, no build tool, no dependencies to install.

```bash
# macOS
open index_.html

# Windows
start index_.html

# Linux
xdg-open index_.html
```

### Deploying to GitHub Pages
1. Push `index_.html` (and optionally this `README.md`) to a GitHub repository
2. Go to **Settings → Pages**
3. Set the source to **GitHub Actions** or the branch containing the file
4. GitHub will serve the file at `https://<username>.github.io/<repo>/`

> If the deployment shows **Queued** status, wait a minute — GitHub runners are sometimes briefly busy. If it persists, check Settings → Pages to confirm the source is correctly configured.

---

## 📊 Data & Methodology

| Detail | Value |
|---|---|
| Surveys distributed | 110 |
| Valid responses used | 95 |
| Survey questions | 25 (18 Likert + 4 categorical + 1 open-ended) |
| Sampling method | On-site convenience sampling |
| Target demographic | Students & young professionals, 18–25 |
| Analysis performed | Descriptive statistics, Pearson correlation, subgroup comparison |
| Key constructs | Convenience, Social Comfort, Service, Price, Smoking, Habit & Loyalty |

---

## 📄 License

This project is an academic submission for the Business Research Methods course at IIM Bodh Gaya. All data was collected with participant consent and anonymised. Not for commercial use.

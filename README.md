# Md. Siyam Hossain Nisha — Portfolio

> Transforming financial data into meaningful insights through analytics, forecasting models, and responsible AI applications.

A single-file, dependency-free personal portfolio site for a BBA student specializing in **Financial Analytics**. Built for GitHub Pages: no build step, no frameworks, no external CSS or JS — just `index.html`.

🔗 **Live site:** `https://<your-username>.github.io/<repo-name>/`

---

## Highlights

- **One file, zero dependencies** — pure HTML5, CSS3, and vanilla JavaScript
- **Responsive** across desktop, tablet, and mobile, with a mobile hamburger menu
- **Dark mode** toggle that remembers your choice (`localStorage`)
- **Typing effect**, animated counters, and progress bars that fill on scroll
- **Floating particle background** on a lightweight `<canvas>`
- **Glassmorphism** cards, smooth scrolling, scroll-reveal animations, sticky nav, back-to-top button
- **`prefers-reduced-motion`** respected — animations stand down for users who ask
- **Editable prompt-engineering table** — cells are `contenteditable` for quick edits in the browser

---

## Sections

| Section | What's inside |
|---|---|
| Hero | Name, animated taglines, avatar placeholder, résumé / LinkedIn / GitHub buttons, stats strip |
| About | Short bio and a four-step timeline infographic |
| Skills | Five categories (Programming, Financial Analytics, Forecasting, Visualization, AI & Ethics) with progress bars |
| Responsible AI Practice | AI-usage disclosure with Audited / Verified / Ethical Use badges |
| Projects | (1) Monthly analytics-ready dataset, (2) GARCH volatility & market risk, (3) ARIMA vs LSTM forecasting |
| AI Prompt Engineering | Editable step-by-step prompt → output → issue → verification table |
| Downloads | Memo PDF, Jupyter notebook, GitHub repo, Google Drive folder |
| Contact | Email, LinkedIn, GitHub |

---

## Deploy to GitHub Pages

1. Create a new repository and add `index.html` (and this `README.md`) to the root.
2. Push to the `main` branch.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, pick `main` and the `/ (root)` folder, then **Save**.
5. Wait about a minute — your site goes live at `https://<your-username>.github.io/<repo-name>/`.

> Tip: to use the cleaner `https://<your-username>.github.io/` URL, name the repository `<your-username>.github.io`.

---

## Before you publish — swap these placeholders

The site ships with placeholder links and figures. Update them in `index.html`:

**Files to add to the repo root (or repoint the links):**

- `Md_Siyam_Hossain_Nisha_Resume.pdf` — résumé download button
- `Project_Memo.pdf` — Downloads section
- `analysis_notebook.ipynb` — Downloads section

**Links to update:**

- **GitHub handle** — appears in the hero, Downloads, and Contact; currently points to `https://github.com/`
- **Google Drive folder** — currently `https://drive.google.com/`

**Numbers to replace with real results** (currently illustrative placeholders):

- Project 2 metrics — VaR, Expected Shortfall, conditional volatility, persistence
- Project 3 table — RMSE, MAE, MAPE for ARIMA and LSTM
- Hero stats strip — including the "AI Outputs Audited" figure (soften the wording if it feels too absolute)

> The project charts are hand-drawn SVG placeholders. Swap them for exported plots from your notebook when you have them.

---

## Customize

Everything lives in `index.html`:

- **Colors** — edit the CSS variables in the `:root` block (and `[data-theme="dark"]` for dark mode):
  ```css
  --primary:#2563EB;   /* main blue   */
  --secondary:#0F172A; /* deep navy   */
  --accent:#38BDF8;    /* sky accent  */
  --bg:#F8FAFC;        /* background  */
  ```
- **Taglines** — change the `phrases` array in the `<script>` block.
- **Skills** — adjust the `data-w` attribute on each `.bar i` (0–100) and the matching percentage label.
- **Avatar** — the placeholder shows initials; drop in an `<img>` inside `.avatar` to use a photo.

---

## Tech

`HTML5` · `CSS3` · `Vanilla JavaScript` · no Bootstrap · no React · no Tailwind · no external stylesheets

Fonts: [Poppins](https://fonts.google.com/specimen/Poppins) and [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.

---

## Responsible AI

AI tools such as ChatGPT were used for code generation, debugging, explanatory support, and content drafting. All outputs were critically reviewed, validated through independent testing, and modified where necessary. AI-generated materials are not presented as unaudited personal expertise.

---

## Contact

- **Email:** siyamzahlen@gmail.com
- **LinkedIn:** [md-siyam-hossain-nisha](http://www.linkedin.com/in/md-siyam-hossain-nisha-26b913363)

---

© 2026 Md. Siyam Hossain Nisha · Built with HTML, CSS, JavaScript, Python, and Responsible AI

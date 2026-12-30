<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yash Pandit — AI and Full-Stack Engineer" src="./assets/hero-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://yashpandit.dev"><strong>Portfolio ↗</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yashpandit09/"><strong>LinkedIn ↗</strong></a> &nbsp;·&nbsp;
  <a href="mailto:yash.pandit@universalai.in"><strong>Email</strong></a> &nbsp;·&nbsp;
  Thane / Mumbai, India
</p>

B.Tech student (2028) at Universal Ai University, Mumbai. Recently an **AI Enablement Intern at Adler's Den**, where I shipped two AI platforms to production and automated monthly GST reconciliation. I care about software that works outside a notebook — clear impact for the people using it, honest evaluation and guardrails underneath.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/outcomes-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/outcomes-light.svg" />
  <img alt="Selected outcomes: 2-3 days to under 30s competitor benchmarking, 68% B2B contact resolution, 11.5-12.1% Oct-Nov state MSE reduction, under 2 min GST reconciliation" src="./assets/outcomes-dark.svg" width="100%" />
</picture>

---

### Selected Work

*Each entry starts with the plain-English problem and result. Expand **Under the hood** for architecture, validation, and trade-offs.*

#### 1. [DhanDrishti](https://github.com/YashPandit09/DhanDrishti) &nbsp;·&nbsp; [Live App ↗](https://dhandrishti-app.onrender.com/)
Helps farmers and planners in Odisha see **how early weather can improve a rice yield forecast** across all 30 districts — in English or Odia.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Data:** 27 Kharif seasons of DES/UPAg rice statistics, NASA POWER daily weather, NOAA IBTrACS storm tracks, and geoBoundaries (`21,755` crop rows, `40` crops).
- **Modeling:** Per-district Huber trend with a rolling 8-season selector across trend, Ridge, LightGBM, and their average. Across `1,500` backtest forecasts (`2015–2024`), Oct–Nov cut **state MSE by 11.5–12.1%** (district `5.0–6.6%`) at `88–91%` coverage on the `80%` range. Earlier cutoffs hurt MSE, so the selector falls back to trend through September.
- **Product & Infra:** React + TypeScript + FastAPI, TreeSHAP + linear driver charts, SQLite-cached Open-Meteo → MET Norway fallback weather, non-root Docker on Render, scheduled drift monitoring (`data/frozen/` + optional MLflow), Playwright E2E, and CodeQL CI.

</details>

#### 2. [Adler's Den Intelligence Suite](https://github.com/YashPandit09/adlers-den-intelligence-suite) &nbsp;·&nbsp; [Interactive Demo ↗](https://yashpandit09.github.io/adlers-den-intelligence-suite/)
**Internship showcase.** Two tools built for a Mumbai confectionery brand: instant **competitor price benchmarking** (`2–3 days → <30s`, `18.4s` measured) and **B2B corporate lead outreach** (`68%` contact resolution, `10/10` mail-tester score). Public edition runs in your browser on fictional demo data.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Benchmarking:** 3-layer scraping waterfall (WooCommerce REST → Browserless → HTTP + LLM), Groq Llama 3.3 70B → Gemini cascade, and deterministic regex price/weight validation so LLMs never fabricate unit math.
- **Outreach:** FastAPI backend combining Google Places discovery, Apollo.io contact resolution (Hunter.io fallback), AI pitch generation, and Resend (AWS SES) with SPF, DKIM, and DMARC configured.
- **Privacy:** Production repositories remain private; this showcase ships saved catalog snapshots and fictional prospects with zero live credentials or outbound sending.

</details>

#### 3. [Portfolio Analytics Agent (`Yash_PLCapital`)](https://github.com/YashPandit09/Yash_PLCapital)
Ask plain-English questions about an investment portfolio and get **verified numbers back** — without worrying about an AI inventing calculations.

<details>
<summary>Under the hood (engineering notes)</summary>

- Multi-tool agent using **Gemini 2.5 Flash**, in-memory SQLite, and a Streamlit UI.
- Routes queries between an NL-to-SQL tool (guarded by a SQL safety validator + `EXPLAIN` check) and a deterministic sector-exposure calculator, paired with an evaluation harness.

</details>

#### 4. [SpaceGen AI (`DL_MiniProject`)](https://github.com/YashPandit09/DL_MiniProject)
Generates **valid, livable furniture layouts** for a room automatically — catching overlaps and blocked doors instead of just drawing pretty pictures.

<details>
<summary>Under the hood (engineering notes)</summary>

- Conditional VAE proposes layouts, latent optimization repairs constraint violations, a deterministic rule checker verifies outputs, and a CNN evaluator ranks survivors across `500` test rooms (`3` seeds).
- Trained checkpoints are committed so the Streamlit app runs from a fresh clone with no training step.

</details>

#### 5. [Gridium Protocol (`Live-Ai`)](https://github.com/YashPandit09/Live-Ai) &nbsp;·&nbsp; [Derm-X (`AcneSkinTags`)](https://github.com/YashPandit09/AcneSkinTags)
- **Gridium Protocol:** Neighborhood peer-to-peer solar trading prototype with a 3D live dashboard, dynamic AI fee balancing, and privacy-preserving energy-surplus proofs (`PyTorch DDPG`, `Solidity`, `Circom`, `React`, `Three.js`, `WebSockets`).
- **Derm-X:** Classifies `8` skin lesion categories (HAM10000 + Acne from DermNet) with visual heatmaps showing *where* the model looked (`PyTorch`, `MobileNetV2`, `Grad-CAM`).

#### Also public
- **[tally-gstr-reconciliation](https://github.com/YashPandit09/tally-gstr-reconciliation)** — Google Apps Script turning monthly Tally vs. GSTR-2A/2B reconciliation into a one-click `<2 min` workflow (2-pass matching, `₹1` rounding tolerance, ITC risk summary).
- **[portfolio](https://github.com/YashPandit09/portfolio)** — Personal site built with Next.js 16 and interactive SVG system diagrams.

---

### Core Stack

- **AI & ML:** Python · LightGBM · PyTorch · TensorFlow · TreeSHAP · Gemini · Groq
- **Web & APIs:** React · TypeScript · Next.js · FastAPI · Node.js · Flask · Streamlit
- **Data & Shipping:** PostgreSQL · SQLite · MongoDB · Docker · Render · Vercel · Playwright · GitHub Actions

---

<p align="center">
  <strong>Open to Summer 2027 internships</strong> in AI/ML, GenAI, or full-stack engineering.<br/>
  <a href="mailto:yash.pandit@universalai.in">yash.pandit@universalai.in</a> &nbsp;·&nbsp;
  <a href="https://yashpandit.dev">yashpandit.dev</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yashpandit09/">linkedin.com/in/yashpandit09</a>
</p>

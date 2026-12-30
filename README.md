<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Yash Pandit — AI and Full-Stack Engineer" src="./assets/hero-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/yashpandit09/"><strong>LinkedIn ↗</strong></a> &nbsp;·&nbsp;
  <a href="mailto:yash.pandit@universalai.in"><strong>yash.pandit@universalai.in</strong></a> &nbsp;·&nbsp;
  <a href="mailto:work.yashpandit@gmail.com"><strong>work.yashpandit@gmail.com</strong></a> &nbsp;·&nbsp;
  Thane / Mumbai, India
</p>

B.Tech student (2028) at Universal Ai University, Mumbai. Recently an **AI Enablement Intern at Adler's Den**, where I shipped two AI platforms to production and automated monthly GST reconciliation. I care about software that works outside a notebook — clear impact for the people using it, honest evaluation and guardrails underneath.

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

#### 2. Aegis Protocol *(Top 10, Mumbai Hacks · publishing soon)*
Grounded multi-agent misinformation defense and stock-anomaly watchdog built to check viral claims against retrieved evidence before assigning a confidence-capped verdict.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Architecture:** FastAPI multi-agent pipeline with evidence-capped LLM verdicts, prompt-injection delimiter neutralization, and XSS/SRI hardening.
- **Verification:** `194` pytest tests, `20/21` eval accuracy, `22/22` live Supabase end-to-end checks, hash-locked requirements, CI (`ruff`, `pip-audit`), and a non-root Dockerfile.
- **Status:** Repository link will be added once published publicly.

</details>

#### 3. [Gridium Protocol (Live AI Hackathon)](https://github.com/YashPandit09/Live-Ai)
Neighborhood peer-to-peer solar trading prototype with a 3D live dashboard, dynamic AI fee balancing, and privacy-preserving energy-surplus proofs.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Architecture:** ERC-1155 constant-product AMM (`AegisAMM.sol`), PyTorch DDPG fee-control agent (`7D` state → `[0.1%, 5.0%]` fee), Circom 2.0 surplus-proof circuit (`energy_proof.circom`), Node.js Socket.io gateway, and React + Three.js 3D UI.
- **Prototype boundaries:** On-chain `EnergyProofVerifier.sol` defaults to a development mock until `build.sh` compiles the Circom circuit, and `ai-engine/main.py` initializes an untrained actor unless `train_agent.py` weights are present.

</details>

#### 4. [Adler's Den Intelligence Suite (Internship)](https://github.com/YashPandit09/adlers-den-intelligence-suite) &nbsp;·&nbsp; [Interactive Demo ↗](https://yashpandit09.github.io/adlers-den-intelligence-suite/)
Two tools built during my **AI Enablement Internship**: instant **competitor price benchmarking** (`2–3 days → <30s`, `18.4s` measured) and **B2B corporate lead outreach** (`68%` contact resolution, `10/10` mail-tester score). Public edition runs in your browser on fictional demo data.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Benchmarking:** 3-layer scraping waterfall (WooCommerce REST → Browserless → HTTP + LLM), Groq Llama 3.3 70B → Gemini cascade, and deterministic regex price/weight validation so LLMs never fabricate unit math.
- **Outreach:** FastAPI backend combining Google Places discovery, Apollo.io contact resolution (Hunter.io fallback), AI pitch generation, and Resend (AWS SES) with SPF, DKIM, and DMARC configured.
- **Privacy:** Production repositories remain private; this showcase ships saved catalog snapshots and fictional prospects with zero live credentials or outbound sending.

</details>

#### 5. [Event Radar — MaukaScout](https://github.com/YashPandit09/event-radar)
Personal Android app that tracks **events and internships** in one place — with deadline reminders, a swipeable calendar, a conflict-aware weekly planner, and a home-screen widget.

<details>
<summary>Under the hood (engineering notes)</summary>

- **Stack:** Kotlin, Jetpack Compose, Material 3, and Supabase (Postgres, Auth, RLS), built with Gradle (`v4.1.0`, JDK 21, R8 minification & resource shrinking).
- **Reliability & Security:** AES-256-GCM Keystore token storage, `Mutex`-guarded token refresh, offline write queue with UTC conflict resolution, HTTPS-only network config, `allowBackup="false"`, and quiet-hours-aware WorkManager sync.
- **QA:** Offline Android emulator test suite (zero internet permission), standalone Kotlin logic tests, and backend tests. Personal scouting profile and scheduled workflow remain private.

</details>

#### Also public
- **[tally-gstr-reconciliation](https://github.com/YashPandit09/tally-gstr-reconciliation)** — Google Apps Script turning monthly Tally vs. GSTR-2A/2B reconciliation into a one-click `<2 min` workflow (2-pass matching, `₹1` rounding tolerance, ITC risk summary).

---

### Core Stack

- **AI & ML:** Python · LightGBM · PyTorch · TensorFlow · TreeSHAP · Gemini · Groq
- **Web, Mobile & APIs:** React · TypeScript · Next.js · FastAPI · Node.js · Flask · Streamlit · Kotlin (Jetpack Compose)
- **Data & Shipping:** PostgreSQL · Supabase · SQLite · MongoDB · Docker · Render · Vercel · Playwright · GitHub Actions

---

<p align="center">
  <strong>Open to Summer 2027 internships</strong> in AI/ML, GenAI, or full-stack engineering.<br/>
  <a href="mailto:yash.pandit@universalai.in">yash.pandit@universalai.in</a> &nbsp;·&nbsp;
  <a href="mailto:work.yashpandit@gmail.com">work.yashpandit@gmail.com</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/yashpandit09/">linkedin.com/in/yashpandit09</a>
</p>

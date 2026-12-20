# Tri-State Skills-First Hiring Lab

An interactive, zero-dependency web tool built to help employers in **Sussex County (NJ)**, **Orange County (NY)**, and **Pike County (PA)** calculate the real cost of long open-seat delays, simplify overloaded job postings, and test candidates on practical skills.

**[Live Interactive Tool (GitHub Pages)](https://codysteffen-sys.github.io/tri-state-hiring-lab/)**  
**[Source Repository](https://github.com/codysteffen-sys/tri-state-hiring-lab)**

---

## The Business Problem

Across the Tri-State border corridor, many entry-level office, operations, and coordinator roles sit open for months. Even when employers remove college degree requirements, postings often bundle four or more unrelated job functions into one seat while requiring 2–5 years of exact-title experience.

The result is a quiet financial drain: teams absorb months of lost productivity and supervisor spillover while capable local candidates—including business graduates and career-changers—are screened out before they ever get a chance to show what they can do.

This project pairs **Business Administration cost modeling** with **Industrial/Organizational (I/O) Psychology hiring methods** to give small and mid-sized employers a faster, lower-risk way to hire and train local talent.

---

## What's Inside the App

The application is built as a single, self-contained `index.html` file with three interactive modules and a one-click executive handout:

### 1. Hiring Cost Simulator (Wait for a Ready-Made Hire vs. Hire & Train)
* **Tri-State 2027 Context:** Switch between **Sussex County, NJ** ($16.48/hr Jan 2027 min wage; pay range required for 10+ staff), **Orange County, NY** ($16.00/hr min wage; pay range required for 4+ staff), and **Pike County, PA** ($7.25/hr federal floor; no statewide pay-posting law).
* **Honest Two-Sided Math:** Compares open-seat vacancy costs, equal baseline recruiting costs, **employer payroll burden (+20% default)**, supervisor coaching hours, and learning-curve ramp speed on *both* sides.
* **Real-World Risk Toggles:** Test what happens when an experienced hire asks for a **+10% or +15% pay premium**, or when an overloaded hire quits within **12 months** (triggering a full refill cycle).
* **Interactive SVG Chart:** Hover any stacked bar segment for exact formula breakdowns and live Year-1 savings.

### 2. Role Overload Check & Before / After Job Posting
* **Bundled Duties Score (1–8):** Select recurring duties across eight office and operations domains to spot slow-hiring friction (*Experience Gap Opportunity*, *Pay vs. Workload Gap*, *High-Turnover / Low-Growth Role*, and local pay-law checks).
* **Live Job-Posting Generator:** Automatically splits an overloaded ad into **Day-1 Must-Haves** and **First 90 Days (We Will Train You)**, with a one-click **Copy Improved Job Posting** button.

### 3. 30-Minute Skills Check & 90-Day Onboarding Plan
* **Practical Work Sample:** A ready-to-use 30-minute office and data exercise (15-row vendor expense cleanup + 4-sentence prioritization email).
* **1–5 Practical Scoring Guide:** Interactive candidate scorer built on Behaviorally Anchored Rating Scales (BARS) to reduce interviewer bias.
* **30–60–90 Day Onboarding Ladder:** A realistic quarterly roadmap for turning an entry-level seat into a skilled operations role.

### 4. Print / Save 1-Page Action Plan
* Compiles the user's live calculator numbers, redesigned job posting, and 30-minute skills check into a clean, single-page PDF/print handout for leadership meetings.

---

## Benchmarks & Methodology

Default assumptions are grounded in published national workforce research and are fully adjustable inside the simulator's **Customize Assumptions** panel:

* **SHRM (2025 Benchmarking Report):** $1,200 median direct cost-per-hire for non-executive roles.
* **Employ (2026 Hiring Benchmarks Report):** 63.5-day average time-to-fill baseline.
* **Indeed Hiring Lab (Jan 2026) & Harvard Business School / Burning Glass Institute:** Research documenting the gap between dropping formal degree requirements and updating actual hiring practices.

*Disclaimer: All dollar figures use user-adjustable estimates for planning purposes and are not formal accounting or legal advice.*

---

## Tech Stack & Design

* **Core:** Vanilla HTML5, CSS3, and JavaScript (ES6) — zero external libraries, frameworks, or build steps.
* **Visualizations:** Custom responsive SVG stacked bar chart with dynamic tooltips and smooth transitions.
* **Print Engineering:** Dedicated `@media print` stylesheet that formats a clean 1-page executive summary.

---

## AI Collaboration & Transparency

This interactive tool was developed through a human-directed collaboration with **Google Gemini**:

* **Human Direction & Verification (Cody Steffen):** Defined the Tri-State workforce problem, selected the SHRM and Employ labor benchmarks, set the financial assumptions (employer payroll burden, two-sided ramp-up, and 12-month turnover refill modeling), designed the I/O psychology work-sample criteria, and edited the copy for plain business English.
* **AI Assistance (Google Gemini):** Assisted with front-end web development (HTML, CSS, JavaScript, and SVG charting), iterative copy refinement, and documentation formatting.

All calculations, benchmark citations, and employer recommendations were reviewed and verified before publication.

---

## About the Author

**Cody Steffen**  
BS in Business Administration (Minor in Industrial/Organizational Psychology) · Google Data Analytics Certificate  

Explore my other data and operations projects on [GitHub](https://github.com/codysteffen-sys).

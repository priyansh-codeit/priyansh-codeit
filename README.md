<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/profile-light.svg">
  <img alt="Priyansh Yadav — ASCII portrait and developer profile" src="assets/profile-dark.svg" width="100%">
</picture>

<p align="center">
  <strong>Computer Science &amp; Engineering · Manipal Institute of Technology</strong>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&amp;weight=600&amp;size=18&amp;pause=1100&amp;color=9855DA&amp;center=true&amp;vCenter=true&amp;width=480&amp;lines=Full-Stack+Software+Development;Applied+Machine+Learning;Simulation+%26+Data+Visualization" alt="Full-stack software development, applied machine learning, simulation and data visualization" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/priyansh-yadav-8a6a22302/"><img src="https://img.shields.io/badge/LinkedIn-Connect-6F42C1?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Connect on LinkedIn" /></a>
  <a href="https://leetcode.com/u/bretschneiders/"><img src="https://img.shields.io/badge/LeetCode-bretschneiders-6F42C1?style=for-the-badge&amp;logo=leetcode&amp;logoColor=white" alt="LeetCode profile" /></a>
  <a href="https://github.com/priyansh-codeit?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-6F42C1?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub repositories" /></a>
</p>

---

## About me

I’m a Computer Science and Engineering student at **Manipal Institute of Technology (2025–2029)**. I build full-stack applications and explore how machine learning and simulation can support decisions. Recent work includes a job-search platform, a recruiter workspace with persistent memory, and a co-authored study on solar power nowcasting.

| Area | What I work on |
| --- | --- |
| Full-stack development | APIs, database-backed workflows, search, and interactive web interfaces |
| Applied AI and ML | Document extraction, retrieval and feedback, feature engineering, and model evaluation |
| Simulation and visualization | Dashboards for airport operations, race telemetry, geospatial hazards, and order-book signals |

## Technical toolkit

| Area | Tools and technologies |
| --- | --- |
| Languages | Python, Java, Go, JavaScript, TypeScript, C, SQL |
| Frontend | React, SvelteKit, Vite, Tailwind CSS, Web Speech and Web Audio APIs, Leaflet |
| Backend and data | FastAPI, REST APIs, PostgreSQL, MySQL, Meilisearch, WebSockets |
| AI and analytics | Gemini API, Cognee, PyMuPDF, LightGBM, XGBoost, scikit-learn, pandas, NumPy, Jupyter |
| Development and deployment | Git, GitHub Actions, Docker Compose, Vercel |

## Featured projects

<details open>
<summary><strong>hirePLZ</strong> · Job discovery and application workspace</summary>

An India-first workspace for finding job openings, comparing roles, preparing a CV, and tracking applications and follow-ups.

- Ingests listings from public Greenhouse and Lever job boards, deduplicates open postings, and marks listings inactive when a successful refresh no longer returns them.
- Combines a SvelteKit frontend with a Go API and PostgreSQL. The repository also documents optional Meilisearch ranking, semantic search, and a read-only MCP interface for job lookup.

[GitHub repository](https://github.com/priyansh-codeit/hirePLZ) · [Project site](https://hireplz.vercel.app/)

</details>

<details open>
<summary><strong>RecruitAIr</strong> · AI recruiter workspace with persistent memory</summary>

A team project from the **Cognee Hackathon** that preserves candidate context across screening, search, and feedback.

- Uses PyMuPDF to extract PDF text and Gemini to turn résumés into structured candidate records. Recruiters can search in natural language and ask the assistant to explain a match.
- Uses Cognee to retain shortlist, rejection, and interview feedback. A FastAPI backend serves a React and Vite dashboard for uploads, search, chat, and feedback.

[GitHub repository](https://github.com/priyansh-codeit/recruitAIr)

</details>

<details open>
<summary><strong>Photovoltaic power nowcasting</strong> · Co-authored research</summary>

Evaluates LightGBM on the public OPERA/UniVer dataset using irradiance, ambient temperature, and module temperature. The repository contains the manuscript, supplementary material, and a reproduction notebook.

| Evaluation | Result |
| --- | --- |
| Random holdout | 4,797 test samples |
| Mean absolute error | 140.21 W |
| Root mean squared error | 287.45 W |

The overlapping time windows make these scores primarily a measure of interpolation between nearby observations. The published Random Forest benchmark used a different validation protocol, so the comparison is descriptive.

[Manuscript and reproduction notebook](https://github.com/priyansh-codeit/researchwork)

</details>

<details>
<summary><strong>SkyOps AOCC</strong> · Airport operations simulation</summary>

A React and TypeScript dashboard for exploring aircraft movements, gate allocation, flight turnarounds, and disruption scenarios. The gate timeline checks aircraft-to-stand compatibility and timing conflicts. The simulator shows how weather and runway closures can propagate delays.

[GitHub repository](https://github.com/priyansh-codeit/SkyOps-AOCC)

</details>

<details>
<summary><strong>AegisLOB</strong> · Order-book analytics prototype</summary>

Explores how order-flow imbalance, market depth, and cancellation activity can be used to flag unusual conditions in a limit order book. The Python pipeline combines Isolation Forest anomaly scores with a calibrated XGBoost classifier. A browser dashboard visualizes risk scores and market regimes.

[GitHub repository](https://github.com/priyansh-codeit/AegisLOB)

</details>

## Repository index

| Area | Repositories |
| --- | --- |
| Interviews and LLM tools | [Verbalyze](https://github.com/priyansh-codeit/verbalyze) uses browser speech synthesis and transcription with a rubric-based feedback report. [PromptLab](https://github.com/priyansh-codeit/promptlab) is a browser demo for the Claude API. |
| Simulation and geospatial tools | [SARVAJIT](https://github.com/priyansh-codeit/Sarvajit) visualizes multi-hazard scenarios on a Leaflet map with timeline playback. The [SEVC Race Engineering Platform](https://github.com/priyansh-codeit/SEVC-Race-Engineering-Platform) displays simulated SolarMobil race telemetry. [Rydmate](https://github.com/priyansh-codeit/Rydmate) explores campus ride matching and aerodrome dispatch interfaces. |
| Web and desktop applications | The [Imagine.bo frontend](https://github.com/priyansh-codeit/valiant-apex-platform) uses React and Tailwind for menus, events, and reservation forms. The [Employee Management System](https://github.com/priyansh-codeit/EMPLOYEE_MANAGEMENT_SYSTEM) uses Java AWT and JDBC for CRUD operations in MySQL. |
| Data and ML notebooks | [Healthcare Data Analysis](https://github.com/priyansh-codeit/Healthcare-Data-Analysis) covers data cleaning, exploratory analysis, and visualization. [MCMC](https://github.com/priyansh-codeit/mcmc) contains modelling notebooks and a bike dataset. |
| Programming practice | [LeetCodeUnleashed](https://github.com/priyansh-codeit/LeetCodeUnleashed) is my DSA solutions repository. [100 Days of Python](https://github.com/priyansh-codeit/cwh100days) contains course exercises. |
| Upstream forks and references | [Daytona](https://github.com/priyansh-codeit/daytona), [Cal.diy](https://github.com/priyansh-codeit/cal.diy), [Microsoft ML for Beginners](https://github.com/priyansh-codeit/ML-For-Beginners), and [Machine Learning Algorithms PDF](https://github.com/priyansh-codeit/Machine-learning-algorithm-PDF). |

## Education and credentials

| Education or credential | Details |
| --- | --- |
| Computer Science and Engineering | Manipal Institute of Technology · 2025–2029 |
| AI Fundamentals | Google · June 2026 |
| Crash Course on Python | Google · June 2026 |

[Education and credentials on LinkedIn](https://www.linkedin.com/in/priyansh-yadav-8a6a22302/)

## LeetCode activity

<p align="center">
  <a href="https://leetcode.com/u/bretschneiders/">
    <img src="https://leetcard.jacoblin.cool/bretschneiders?theme=dark&amp;font=Inter&amp;border=0&amp;radius=16&amp;ext=heatmap" width="540" alt="LeetCode problem-solving stats and submission heatmap for bretschneiders" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/2026-50%20Days-6F42C1?style=flat-square&amp;logo=leetcode&amp;logoColor=white" alt="2026 LeetCode 50 Days Badge" />
  <img src="https://img.shields.io/badge/2026-100%20Days-7B2CBF?style=flat-square&amp;logo=leetcode&amp;logoColor=white" alt="2026 LeetCode 100 Days Badge" />
</p>

I primarily solve problems in **Java**, with a focus on arrays, hashing, two pointers, binary search, and dynamic programming.

[LeetCode profile](https://leetcode.com/u/bretschneiders/) · [DSA solutions on GitHub](https://github.com/priyansh-codeit/LeetCodeUnleashed)

## GitHub activity

<p align="center">
  <a href="https://github.com/priyansh-codeit">
    <img src="https://github-readme-activity-graph.vercel.app/graph?username=priyansh-codeit&amp;theme=tokyo-night&amp;hide_border=true" width="100%" alt="GitHub contribution activity for priyansh-codeit" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A241442%2C100%3A7B2CBF&amp;height=90&amp;section=footer" width="100%" alt="" />
</p>

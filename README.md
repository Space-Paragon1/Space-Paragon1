<p align="center">
  <img src="assets/profile-header.svg" width="100%" alt="Alex Chidera Umeasalugo — Computer Science · Applied AI · Tech for Social Impact">
</p>

<p align="center">
  <img src="assets/profile-intro.svg" width="520" alt="Applied AI · Systems · Quant Research">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alex-umeasa/"><img src="https://img.shields.io/badge/LinkedIn-Alex%20Umeasalugo-0A66C2?style=for-the-badge" alt="Connect with Alex on LinkedIn"></a>
  <a href="https://github.com/Space-Paragon1?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Explore%20my%20work-5031A5?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explore my repositories"></a>
</p>

<p align="center"><strong>I build software for everyday problems and run simulations to study how systems behave.</strong></p>

---

## 👋 About Me

```python
alex = {
    "education": "Computer Science at Grambling State University",
    "interests": [
        "Applied AI", "Systems engineering", "Developer tools",
        "Quantitative finance", "Data visualization", "Human-centered computing",
    ],
    "building": ["Cognitive Inference Engine", "RePark", "Market simulators"],
}
```

I’m a computer science student at **Grambling State University**. My projects range from privacy-minded apps and analytics dashboards to models of cognitive load, academic planning, and market behavior.

## ✨ Selected Highlights

- Built [RePark](https://github.com/Space-Paragon1/RePark) to relay blocked-vehicle reports to registered drivers via anonymous alerts.
- Built [AutoMCP](https://github.com/Space-Paragon1/AutoMCP) to turn recorded browser workflows into MCP integrations with a review step before code generation.
- Added time-zone-aware focus stats and cross-device timer sync to [Cognitive Inference Engine](https://github.com/Space-Paragon1/Cognitive-Inference-Engine).
- Deployed the [Baseball Analytics Dashboard](https://github.com/Space-Paragon1/Baseball-Analytics-Dashboard-BAD-) with MLB box-score imports, live game scoring, and batting and pitching leaderboards.
- Released [Event-Driven Trading System](https://github.com/Space-Paragon1/Event-Driven-Trading-System) 1.0, a Python engine for reproducible backtests and paper trading.
- Built [Academic Digital Twin Simulator](https://github.com/Space-Paragon1/Academic-digital-twin-simulator) to compare course schedules and estimate how they might affect GPA, cognitive load, and burnout risk.

## 🔭 What I’m Working On

| Project | Focus |
| :--- | :--- |
| [Cognitive Inference Engine](https://github.com/Space-Paragon1/Cognitive-Inference-Engine) | Helping people spot patterns in their focus and manage interruptions across devices. |
| [RePark](https://github.com/Space-Paragon1/RePark) | Improving the mobile reporting experience and the alerts drivers receive. |
| [AutoMCP](https://github.com/Space-Paragon1/AutoMCP) | Refining how developers review and edit tool definitions generated from browser workflows. |
| [Market Microstructure Simulator](https://github.com/Space-Paragon1/Market-Microstructure-Simulator) | Testing how order flow, latency, and market-making strategies affect execution quality. |
| [Hallucination Guard](https://github.com/Space-Paragon1/AI-Hallucination-Detection-in-Educational-Models) | Exploring symbolic checks and risk scoring for AI-generated algebra and calculus answers. |
| [Event-Driven Trading System](https://github.com/Space-Paragon1/Event-Driven-Trading-System) | Backtesting strategies and running them through the same event pipeline for paper trading. |
| [Statistical Arbitrage Pipeline](https://github.com/Space-Paragon1/Statistical-Arbitrage-pipeline) | Evaluating pairs trading and PCA residual strategies out of sample, with transaction costs. |
| [Low-Latency Limit Order Book](https://github.com/Space-Paragon1/Low-Latency-Limit-Order-Book) | Benchmarking C++ order matching and market data delivery. |
| [GPU-as-a-Service Simulator](https://github.com/Space-Paragon1/GPU-as-a-service-DGaaS-simulator) | Comparing GPU scheduling policies on utilization, tenant fairness, and service-level targets. |
| [Probability Puzzle Engine](https://github.com/Space-Paragon1/Probability-puzzle-Engine) | Comparing exact and Monte Carlo solutions to discrete probability puzzles. |
| [Market Data Simulator + Strategy Sandbox](https://github.com/Space-Paragon1/Market-Data-Simulator-Strategy-Sandbox) | Running repeatable strategy experiments against synthetic market data. |
| [Adaptive Learning via Cognitive Load Estimation](https://github.com/Space-Paragon1/Adaptive-learning-via-CLE) | Using estimated cognitive load to adjust the difficulty of programming exercises. |
| [Explainable AI for Educational Decision-Making](https://github.com/Space-Paragon1/Explainable-AI-XAI-for-education-decisions) | Testing model explanations and auditing performance across student groups. |
| [Federated Learning for Privacy](https://github.com/Space-Paragon1/Federated-learning-for-privacy) | Studying how differential privacy affects accuracy and fairness when schools train a shared model without pooling raw student data. |
| [Baseball Analytics Dashboard](https://github.com/Space-Paragon1/Baseball-Analytics-Dashboard-BAD-) | Bringing MLB box scores and live game scoring into player and team analytics. |
| [Academic Digital Twin Simulator](https://github.com/Space-Paragon1/Academic-digital-twin-simulator) | Comparing how course loads and schedules affect projected GPA, cognitive load, and burnout risk. |

---

## 🚀 Featured Projects

<h3 align="center">Academic Digital Twin Simulator</h3>

<p align="center"><strong>A simulator for comparing how different course loads and schedules could affect a student’s semester.</strong></p>

<p align="center">
  <a href="https://academic-digital-twin-simulator.vercel.app/"><img src="https://img.shields.io/badge/Live%20demo-Try%20the%20simulator-0C708B?style=for-the-badge" alt="Open the Academic Digital Twin Simulator demo"></a>
  <a href="https://github.com/Space-Paragon1/Academic-digital-twin-simulator"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Academic Digital Twin Simulator source code"></a>
</p>

### What It Does

- Compares schedules side by side using projected GPA, cognitive load, and burnout risk.
- Models uncertainty with Monte Carlo simulations and confidence bands.
- Offers an AI advisor and imports course information from Canvas LMS.

### How It’s Built

- Models workload, retention, and recovery in **Python** with **NumPy** and **SciPy**.
- Exposes simulation and planning endpoints through **FastAPI** with **SQLAlchemy** for persistence.
- Visualizes results with **Next.js**, **TypeScript**, and **Recharts**.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,nextjs,ts&amp;theme=dark" width="208" alt="Python, FastAPI, Next.js, and TypeScript">
</p>

---

<h3 align="center">RePark</h3>

<p align="center"><strong>A web and Android app that helps people reach a driver whose vehicle is blocking access.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/RePark"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View RePark source code"></a>
</p>

#### What It Does

- Lets people report a blocked vehicle from their phone and alerts the registered driver without sharing personal contact details.
- Lets drivers reply when they’re on their way or have moved the vehicle.

#### How It’s Built

- Uses **Next.js** for the web app and **React Native**, **Expo**, and **TypeScript** for the mobile app.
- Connects a **FastAPI** backend to **Supabase** for authentication, PostgreSQL, and realtime updates. Expo handles push notifications, with **Twilio** as an SMS fallback.

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,react,ts,supabase&amp;theme=dark" width="208" alt="Next.js, React, TypeScript, and Supabase">
</p>

---

<h3 align="center">AutoMCP</h3>

<p align="center"><strong>A Python toolkit that turns recorded browser workflows into reviewable Model Context Protocol tools.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/AutoMCP"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View AutoMCP source code"></a>
</p>

#### What It Does

- Proposes tool definitions from a recorded workflow so developers can edit and approve them before code generation.
- Serves the approved tools through an MCP server for use by compatible clients.

#### How It’s Built

- Uses **Python** and **Playwright** for browser recording, **Pydantic** for tool definitions, and **SQLite** for local storage.
- Uses **FastAPI** for the local dashboard, **Jinja2** to generate reviewed tools, and **FastMCP** to serve them.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sqlite,fastapi&amp;theme=dark" width="156" alt="Python, SQLite, and FastAPI">
</p>

---

<h3 align="center">Cognitive Inference Engine</h3>

<p align="center"><strong>A local-first system that helps people see when they focus best and manage interruptions across devices.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Cognitive-Inference-Engine"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Cognitive Inference Engine source code"></a>
</p>

#### What It Does

- Estimates cognitive load from browser, editor, and desktop activity to guide when interruptions surface.
- Displays focus patterns by time of day and keeps timers and focus directives in sync on paired devices.

#### How It’s Built

- Uses a **Python** inference and routing engine with a **FastAPI** API and **SQLite** storage.
- Connects a **React** and **Vite** dashboard with **TypeScript** browser and editor extensions and a **Capacitor** mobile app.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,react,ts&amp;theme=dark" width="208" alt="Python, FastAPI, React, and TypeScript">
</p>

---

<h3 align="center">Market Microstructure Simulator</h3>

<p align="center"><strong>A market simulator for studying order flow, liquidity, and execution quality.</strong></p>

<p align="center">
  <a href="https://space-paragon1.github.io/Market-Microstructure-Simulator/playground/"><img src="https://img.shields.io/badge/Playground-Try%20it%20in%20your%20browser-0C708B?style=for-the-badge" alt="Open the Market Maker Playground"></a>
  <a href="https://github.com/Space-Paragon1/Market-Microstructure-Simulator"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Market Microstructure Simulator source code"></a>
</p>

#### What It Does

- Matches orders by price and time and lets market makers trade against simulated noise and informed traders.
- Measures slippage, inventory, and markouts while varying latency and market conditions.

#### How It’s Built

- Implements the matching engine and seeded market simulations in **Python**, with property-based tests in **Hypothesis**.
- Runs the interactive playground in the browser with **Pyodide** and uses **GitHub Actions** for tests and publishing.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,githubactions&amp;theme=dark" width="104" alt="Python and GitHub Actions">
</p>

---

<h3 align="center">Event-Driven Trading System</h3>

<p align="center"><strong>An event-driven Python engine for reproducible backtests and paper trading.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Event-Driven-Trading-System"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Event-Driven Trading System source code"></a>
</p>

#### What It Does

- Runs strategies on historical or synthetic data and simulates orders, fills, fees, and risk limits.
- Runs the same strategy code against an Alpaca paper account and records orders, fills, and portfolio performance.

#### How It’s Built

- Connects market data, signals, orders, and portfolio updates through a typed **Python** publish/subscribe event bus.
- Persists run data in **SQLite**, checks event timing and accounting with **pytest**, and packages the paper trader with **Docker**.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sqlite,docker,githubactions&amp;theme=dark" width="208" alt="Python, SQLite, Docker, and GitHub Actions">
</p>

---

<h3 align="center">Statistical Arbitrage Pipeline</h3>

<p align="center"><strong>A research pipeline for testing pairs trading and principal-component strategies on unseen market data.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Statistical-Arbitrage-pipeline"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Statistical Arbitrage Pipeline source code"></a>
</p>

#### What It Does

- Runs walk-forward tests on pairs and principal-component residuals to assess performance outside the training period.
- Measures how trading costs and market impact affect results and shares the strategy logic with a paper-trading job.

#### How It’s Built

- Uses **Python**, **pandas**, **NumPy**, and **statsmodels** for data preparation, statistical analysis, and strategy evaluation.
- Packages the research pipeline with **Docker** and uses **GitHub Actions** for tests and scheduled paper-trading runs.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,docker,githubactions&amp;theme=dark" width="156" alt="Python, Docker, and GitHub Actions">
</p>

---

<h3 align="center">Low-Latency Limit Order Book</h3>

<p align="center"><strong>A C++17 matching engine and miniature exchange built around price-time priority.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Low-Latency-Limit-Order-Book"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Low-Latency Limit Order Book source code"></a>
</p>

#### What It Does

- Matches orders, streams live market data, and exposes order entry through a binary gateway.
- Records activity in a write-ahead journal and includes benchmarks and a web dashboard for inspecting the exchange.

#### How It’s Built

- Uses **C++17** for matching, the gateway, and a multicore pipeline that distributes symbols across threads.
- Uses **CMake** for builds and benchmarks, a **Python** client for the dashboard, and **Docker Compose** to run the demo.

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,cmake,python,docker&amp;theme=dark" width="208" alt="C++, CMake, Python, and Docker">
</p>

---

<h3 align="center">GPU-as-a-Service Simulator</h3>

<p align="center"><strong>A discrete-event simulator for comparing GPU cluster scheduling policies.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/GPU-as-a-service-DGaaS-simulator"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View GPU-as-a-Service Simulator source code"></a>
</p>

#### What It Does

- Runs competing schedulers against configurable workloads, cluster sizes, and tenants.
- Compares GPU utilization, fairness, and service-level targets in an interactive dashboard.

#### How It’s Built

- Uses a heap-based **Python** event loop and pluggable schedulers to model job arrivals and resource allocation.
- Uses **Streamlit** for the dashboard and **pytest** and **GitHub Actions** to test the simulation.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,githubactions&amp;theme=dark" width="104" alt="Python and GitHub Actions">
</p>

---

<h3 align="center">Probability Puzzle Engine</h3>

<p align="center"><strong>An interactive solver and generator for conditional probability puzzles.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Probability-puzzle-Engine"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Probability Puzzle Engine source code"></a>
</p>

#### What It Does

- Solves coin and dice problems by exact enumeration or Monte Carlo sampling, including problems with weighted outcomes.
- Shows how the result follows from the puzzle’s constraints and reports confidence intervals for estimates.

#### How It’s Built

- Models puzzles with **Python** and **Pydantic** and serves the solvers through **FastAPI**.
- Uses a browser UI to build puzzles, inspect outcomes, and compare exact and simulated results.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,html,js&amp;theme=dark" width="208" alt="Python, FastAPI, HTML, and JavaScript">
</p>

---

<h3 align="center">Market Data Simulator + Strategy Sandbox</h3>

<p align="center"><strong>A C++17 sandbox for testing strategies on reproducible synthetic market data.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Market-Data-Simulator-Strategy-Sandbox"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Market Data Simulator + Strategy Sandbox source code"></a>
</p>

#### What It Does

- Generates synthetic quotes and runs pluggable strategies against an exchange simulator with a limit order book.
- Applies portfolio risk checks and reports fills, drawdown, and other performance measures.

#### How It’s Built

- Uses an event-driven **C++17** loop to connect market data, strategy callbacks, matching, and portfolio updates.
- Uses **CMake** for builds and **nlohmann/json** for configuration and experiment output.

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,cmake&amp;theme=dark" width="104" alt="C++ and CMake">
</p>

---

<h3 align="center">Adaptive Learning via Cognitive Load Estimation</h3>

<p align="center"><strong>A programming tutor that adjusts practice difficulty based on estimated cognitive load.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Adaptive-learning-via-CLE"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Adaptive Learning via Cognitive Load Estimation source code"></a>
</p>

#### What It Does

- Uses interaction signals to decide when to offer a harder exercise or reduce the difficulty.
- Shows cognitive-load trends and lets researchers compare different exercise-sequencing approaches.

#### How It’s Built

- Uses **Python** and **scikit-learn** for load estimation, with **FastAPI** serving the model and recording progress.
- Uses **Next.js** and **TypeScript** for the tutoring interface and processes webcam features in the browser.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sklearn,fastapi,nextjs&amp;theme=dark" width="208" alt="Python, scikit-learn, FastAPI, and Next.js">
</p>

---

<h3 align="center">Hallucination Guard for Educational Math Models</h3>

<p align="center"><strong>A verification layer for AI-generated algebra and calculus answers.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/AI-Hallucination-Detection-in-Educational-Models"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Hallucination Guard for Educational Math Models source code"></a>
</p>

#### What It Does

- Checks whether algebra steps and calculus results agree with the underlying math.
- Scores the risk of an incorrect answer so the tutoring system can flag it or ask for clarification.

#### How It’s Built

- Uses **Python** and **SymPy** for symbolic checks and a **scikit-learn** random forest for risk scoring.
- Exposes the checks through **FastAPI** and presents the results in a **React** interface.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sklearn,fastapi,react&amp;theme=dark" width="208" alt="Python, scikit-learn, FastAPI, and React">
</p>

---

<h3 align="center">Explainable AI for Educational Decision-Making</h3>

<p align="center"><strong>A research pipeline for explaining student performance predictions and auditing model fairness.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Explainable-AI-XAI-for-education-decisions"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Explainable AI for Educational Decision-Making source code"></a>
</p>

#### What It Does

- Compares predictive models and shows which factors contributed to an individual prediction.
- Evaluates model performance across groups and explores how changes in inputs affect predictions.

#### How It’s Built

- Trains models with **scikit-learn**, **XGBoost**, and **LightGBM** and explains predictions with **SHAP** and **LIME**.
- Uses a **Streamlit** dashboard and a **FastAPI** API to present explanations and evaluation results.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,sklearn,fastapi&amp;theme=dark" width="156" alt="Python, scikit-learn, and FastAPI">
</p>

---

<h3 align="center">Baseball Analytics Dashboard</h3>

<p align="center"><strong>A full-stack dashboard for analyzing MLB stats and scoring games live.</strong></p>

<p align="center">
  <a href="https://github.com/Space-Paragon1/Baseball-Analytics-Dashboard-BAD-"><img src="https://img.shields.io/badge/View%20code-GitHub-6746CB?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="View Baseball Analytics Dashboard source code"></a>
</p>

#### What It Does

- Imports MLB box scores and CSV data or lets users score a game one plate appearance at a time.
- Turns game records into team standings, advanced leaderboards, and side-by-side player comparisons.

#### How It’s Built

- Uses **Next.js**, **TypeScript**, and **Recharts** for the dashboard and visualizations.
- Uses **FastAPI**, **pandas**, and **SQLAlchemy** for the stats pipeline, backed by **SQLite** or **PostgreSQL**.

<p align="center">
  <img src="https://skillicons.dev/icons?i=nextjs,ts,fastapi,postgres&amp;theme=dark" width="208" alt="Next.js, TypeScript, FastAPI, and PostgreSQL">
</p>

---

## 🧠 Research & Engineering Interests

- **Applied AI and model evaluation** for local language models, retrieval, and verifying generated answers.
- **Systems and infrastructure** with a focus on GPU scheduling, resource sharing, and performance tradeoffs.
- **Developer tools** for building MCP integrations and automating repetitive workflows.
- **Quantitative finance** through market microstructure, limit order books, and reproducible backtesting.
- **Data analytics and visualization** for exploring sports statistics and comparing simulation results.
- **Privacy-minded product engineering** for web and mobile tools that limit what personal information people share.
- **Human-centered computing** for modeling attention and workload and designing tools that adapt to how people work and learn.

## 🧰 Technical Toolkit

### Languages & Web

<img src="https://skillicons.dev/icons?i=python,cpp,ts,js,html,css&amp;theme=dark" width="288" alt="Python, C++, TypeScript, JavaScript, HTML, and CSS">

`Python` · `C++` · `TypeScript` · `JavaScript` · `HTML/CSS`

### Frameworks & Data

<img src="https://skillicons.dev/icons?i=fastapi,react,nextjs,tauri,sqlite,postgres&amp;theme=dark" width="288" alt="FastAPI, React, Next.js, Tauri, SQLite, and PostgreSQL">

`FastAPI` · `React` · `Next.js` · `Tauri` · `SQLite` · `PostgreSQL`

### Machine Learning & Development

<img src="https://skillicons.dev/icons?i=sklearn,git,github,docker&amp;theme=dark" width="192" alt="scikit-learn, Git, GitHub, and Docker">

`scikit-learn` · `sentence-transformers` · `llama.cpp` · `Git` · `GitHub` · `Docker`

---

## 📊 GitHub Activity

<p align="center">
  <a href="https://github.com/Space-Paragon1#js-contribution-activity-description"><img src="https://streak-stats.demolab.com/?user=Space-Paragon1&amp;theme=tokyonight&amp;hide_border=true&amp;disable_animations=true" width="495" alt="GitHub contribution totals and streaks for Space-Paragon1"></a>
</p>

<p align="center">
  <a href="https://github.com/Space-Paragon1#js-contribution-activity-description"><img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=Space-Paragon1&amp;theme=tokyo-night&amp;hide_border=true" width="100%" alt="GitHub contribution activity for Space-Paragon1 over the last 31 days"></a>
</p>

[View my contribution calendar on GitHub](https://github.com/Space-Paragon1#js-contribution-activity-description)

## 🤝 Let’s Connect

I’d like to hear from people building AI tools for education, experimenting with local models, or researching how people learn.

<p align="center">
  <a href="https://www.linkedin.com/in/alex-umeasa/"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/Space-Paragon1?tab=repositories"><img src="https://img.shields.io/badge/Explore%20my%20work-5031A5?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Explore my GitHub repositories"></a>
</p>

<p align="center">
  <img src="assets/profile-footer.svg" width="100%" alt="">
</p>

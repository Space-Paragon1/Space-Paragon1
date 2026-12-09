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

### RePark

A web and Android app for reporting vehicles that block access. RePark routes a report to the registered driver without sharing personal contact details. Drivers can reply when they’re moving or have cleared the obstruction.

[View RePark source code](https://github.com/Space-Paragon1/RePark)

### AutoMCP

A Python toolkit that turns recorded browser workflows into Model Context Protocol (MCP) tools. Developers review and edit the proposed tool definitions, then serve the approved tools through FastMCP.

[View AutoMCP source code](https://github.com/Space-Paragon1/AutoMCP)

### Cognitive Inference Engine

A local-first system that estimates cognitive load from browser, editor, and desktop activity. It uses those estimates to decide when to surface interruptions and records focus patterns in a dashboard.

[View Cognitive Inference Engine source code](https://github.com/Space-Paragon1/Cognitive-Inference-Engine)

### Market Microstructure Simulator

A Python simulator with a price-time priority matching engine and reproducible order flow. It lets you compare how market-making strategies, latency, and liquidity affect slippage and execution quality.

[View Market Microstructure Simulator source code](https://github.com/Space-Paragon1/Market-Microstructure-Simulator) · [Try the Market Maker Playground](https://space-paragon1.github.io/Market-Microstructure-Simulator/playground/)

### [Event-Driven Trading System](https://github.com/Space-Paragon1/Event-Driven-Trading-System)

A Python engine that connects market data, strategy signals, risk checks, and order fills through a single event bus. The same strategy code runs in backtests and paper trading.

### [Statistical Arbitrage Pipeline](https://github.com/Space-Paragon1/Statistical-Arbitrage-pipeline)

A research pipeline that tests pairs trades and principal-component signals on unseen data to measure how transaction costs affect performance.

### [Low-Latency Limit Order Book](https://github.com/Space-Paragon1/Low-Latency-Limit-Order-Book)

A C++17 price-time matching engine with a binary order gateway, UDP market data, and a live dashboard.

### [GPU-as-a-Service Simulator](https://github.com/Space-Paragon1/GPU-as-a-service-DGaaS-simulator)

A discrete-event simulator for testing how GPU cluster schedulers balance resource utilization, fairness across tenants, and service-level targets.

### [Probability Puzzle Engine](https://github.com/Space-Paragon1/Probability-puzzle-Engine)

An interactive solver and generator for coin and dice puzzles. It computes exact probabilities or Monte Carlo estimates and explains how it reached each result.

### [Market Data Simulator + Strategy Sandbox](https://github.com/Space-Paragon1/Market-Data-Simulator-Strategy-Sandbox)

A C++17 sandbox that combines synthetic quote generation, pluggable strategies, simulated fills, and risk checks for reproducible experiments.

### [Adaptive Learning via Cognitive Load Estimation](https://github.com/Space-Paragon1/Adaptive-learning-via-CLE)

A web-based computer science tutor that estimates cognitive load from interaction signals and adapts the difficulty of the next exercise.

### [Hallucination Guard for Educational Math Models](https://github.com/Space-Paragon1/AI-Hallucination-Detection-in-Educational-Models)

A verification layer that uses symbolic math and a risk classifier to flag unreliable algebra and calculus answers from AI tutors.

### [Explainable AI for Educational Decision-Making](https://github.com/Space-Paragon1/Explainable-AI-XAI-for-education-decisions)

An explainable AI pipeline that uses SHAP and LIME to show which factors drive student performance predictions and audits model performance across groups.

### [Baseball Analytics Dashboard](https://github.com/Space-Paragon1/Baseball-Analytics-Dashboard-BAD-)

A full-stack baseball app that imports MLB box scores, supports live scoring, and turns game data into leaderboards, standings, and player comparisons.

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

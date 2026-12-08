# ORVITALIS
### Astronaut Health Monitoring & Decision Support System

<p align="center">
  <strong>NASA Space Apps Challenge 2026 · Challenge 05</strong><br>
  Team ORVITALIS · Jeddah, Saudi Arabia
</p>

<p align="center">
  <a href="https://orvitalis.us">Live Demo</a> ·
  <a href="https://github.com/Fatima-Angawi/Astronaut-health-monitoring-software">Source Repository</a>
</p>

---

## Overview

**ORVITALIS** is an astronaut health monitoring and decision-support platform designed to support crew health and safety during space missions.

The system transforms daily crew health indicators and mission environmental data into actionable alerts. Each alert provides an explanation, a recommended action, and a traceable reference to the NASA evidence behind its threshold.

Our goal is to make astronaut health monitoring more transparent, evidence-based, and actionable.

## Key Features

- **Evidence-Based Monitoring:** A knowledge base of 76 values extracted from NASA research and standards.
- **Intelligent Alert System:** 34 enabled monitoring rules supported by daily health features and anomaly detection.
- **Personalized Baselines:** Uses seven-day averages and individual baselines to identify unusual changes.
- **Explainable Alerts:** Every alert provides its reason, recommended action, and supporting NASA document and page.
- **Role-Based Notifications:** Alerts are directed to the appropriate medical or crew personnel.
- **Mission Replay:** A live simulation replays one mission day per minute.

## How It Works

| Layer | Description |
|---|---|
| Knowledge Base | 76 evidence values from six HRP Evidence Reports and NASA-STD-3001 Volumes 1 and 2 |
| Data Inputs | Crew readings, cabin and radiation telemetry, and space weather |
| Processing Engine | Daily features, personal baselines, 34 enabled rules, and Isolation Forest anomaly detection |
| Decision Support | Alert classification and role-based routing |
| User Interface | React dashboard with an explainable "Why?" panel |

**Alert levels:**
- Yellow → Astronaut
- Orange → Crew Medical Officer
- Red → Flight Surgeon

## Data Sources

**Real NASA data (replayed):**
- NASA DONKI – Solar particle events
- RadLab ISS radiation dose – DOSTEL and ALTEA
- NASA OSDR RR-1 – Cabin CO₂

**Simulated crew data:**

We conducted 33 queries across 355 NASA OSDR studies. No open dataset was identified that contained all the required crew indicators, including sleep, reaction time (PVT), mood, heart rate, blood pressure, and SpO₂. Therefore, crew indicators were generated using values from NASA HRP Evidence Reports.

## Evidence & Validation

| Evidence status | Values |
|---|---:|
| Verified | 49 |
| Team Design | 21 |
| Open | 6 |
| **Total** | **76** |

## Technology Stack

**Backend:** Python, FastAPI, SQLite

**Data & Machine Learning:** pandas, NumPy, scikit-learn, Isolation Forest

**Frontend:** React, Vite

**Deployment:** Microsoft Azure, nginx, HTTPS

## Try the Live Demo

Visit **https://orvitalis.us**

The mission replay is currently parked at Day 66.

To explore the explainability feature:
1. Open the astronaut view.
2. Locate the red alert.
3. Click **Why?**
4. Explore the NASA source and page supporting the alert.

## Run Locally

```bash
git clone https://github.com/Fatima-Angawi/Astronaut-health-monitoring-software.git

cd Astronaut-health-monitoring-software

pip install -r requirements.txt

cp deploy/env.example deploy/env
# Add your NASA_API_KEY

python run_all.py

uvicorn api.main:app --reload
```

To launch the frontend:

```bash
cd ui
npm install
npm run dev
```

## AI-Assisted Development

Claude (Anthropic) was used as an AI assistant for code and documentation. All generated output was reviewed and tested by the team.

## Team ORVITALIS

- Fatima Angawi
- Ahmed Kamel
- Layan Alqurashi
- Talal Alomayri
- Afnan Alsharif

---

*Developed for NASA Space Apps Challenge 2026 · Challenge 05*

*Supporting safer human exploration through data, evidence, and intelligent decision support.*

---
title: MeOx GAT AI Predictor
emoji: 🧬
colorFrom: indigo
colorTo: blue
sdk: docker
app_port: 7860
license: cc-by-nc-sa-4.0
pinned: false
---

# 🧬 MeOx: AI Nanotoxicity Prediction Platform 

![Project Status](https://img.shields.io/badge/Status-n%20Ready-success?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.13%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.95%2B-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-GAT%20Core-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)

> **A high-performance MLOps platform for *in-silico* nanotoxicity screening, powered by Graph Attention Networks (GAT).**

---

## Academic Background & Origin

This project was originally designed, developed, and implemented as the core component of my **Master's Thesis** in **Computo Aplicado CUCEI**.

The primary objective was to bridge the gap between **Computational Chemistry** and **Production-Grade Software Engineering**. MeOx demonstrates that complex graph-based deep learning models can be deployed in secure, scalable, and user-friendly industrial environments, democratizing access to AI tools for researchers without coding expertise.

---

## Key Features

### Artificial Intelligence Core (GAT)
- Utilizes **Graph Attention Networks (GAT)** to learn complex relationships between exposure dose, time, and material properties.
- Trained and validated on **15 distinct metal oxides**, including:
  > Al₂O₃, CeO₂, CoO, CuO, Fe₂O₃, Gd₂O₃, HfO₂, In₂O₃, La₂O₃, Mn₂O₃, NiO, Sb₂O₃, SiO₂, TiO₂, and ZnO.
- **Balanced Accuracy:** >97.2% on test datasets.

### High-Performance Batch Processing
- **Asynchronous Pipeline:** Capable of processing massive datasets (10,000+ rows) without blocking the server or freezing the UI.
- **Smart Cancellation:** Features a secure interrupt system. Users can instantly cancel heavy batch jobs without corrupting server memory or leaving zombie processes.
- **Reactive Interface:** Dashboard built with optimized Vanilla JS and TailwindCSS (Dark Mode), designed for instant loading and zero-latency feedback.

### Enterprise-Grade Security
- **Strict Validation:** Implements Pydantic schemas to prevent logical errors (e.g., negative doses, invalid timeframes).
- **Anti-DoS Protection:** Enforces file size limits (10MB) and extension verification to prevent "compression bomb" attacks or malicious file injections.
- **Containerization:** Fully isolated execution environment via Docker.

### MLOps & Lifecycle
- **Live Retraining:** Integrated module to ingest new data and update GAT model weights directly from the dashboard.
- **Real-Time Metrics:** Dynamic visualization of system status and model accuracy.

---

## Tech Stack

* **Backend:** Python 3.13.5, FastAPI, Uvicorn (Asynchronous Server).
* **Machine Learning:** PyTorch, DGL (Deep Graph Library), Scikit-learn, Pandas.
* **Frontend:** HTML5, JavaScript (ES6+), TailwindCSS.
* **Infrastructure:** Docker, Docker Compose.
* **Version Control:** Git, DVC (Data Version Control).

---

## 📸 Screenshots

| Main Dashboard | Batch Analysis Results |
|:---:|:---:|
| ![Dashboard](screenshots/Dashbpard.png) | ![Batch Analysis](screenshots/Batch_Prediction.png) |
> *Interface optimized for high-performance scientific visualization.*

---

## Project Structure

```text
MeOx_GAT_AI_Predictor/
├── Dockerfile
├── LICENSE
├── MeOx/                           # Installable package
│   ├── cloud/                      # Amazon S3 connector
│   ├── components/                 # Ingestion, validation, transformation, training
│   ├── config/
│   ├── constant/training_pipeline/ # Centralized pipeline constants
│   ├── entity/                     # Config and Artifact (dataclasses)
│   ├── exception/                  # Custom exception handling
│   ├── logging/                    # Logging configuration
│   ├── pipeline/                   # Training, prediction, and batch prediction
│   └── utils/                      # General utilities and metrics
├── README.md
├── app.py                          # FastAPI application (serving layer)
├── artifacts/
│   └── <timestamp>/                # Versioned artifacts per run
│       ├── data_ingestion/
│       ├── data_validation/        # includes drift report
│       ├── data_transformation/    # graph (.pt) and preprocessor (.pkl)
│       └── model_trainer/          # trained model (model.pth)
├── data_schema/
│   └── schema.yaml                 # Data validation schema
├── main.py
├── metrics.json
├── requirements.txt
├── research/                       # Exploration notebooks and datasets
├── setup.py
├── template.py
└── templates/                      # Web interface (Jinja2)
```
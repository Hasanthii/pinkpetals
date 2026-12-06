# 🌸 Pink Petals — AI-Powered E-Commerce Platform for Skincare Products

Pink Petals is a full-stack e-commerce platform built for small and medium skincare retailers. It embeds two machine learning pipelines directly into the shopping workflow: a **7-day sales forecasting** model for store administrators and a **personalized product recommendation** model for customers.

> Developed for **IT2021 – Artificial Intelligence and Machine Learning** (Year 2, Semester 2, 2026) at the Sri Lanka Institute of Information Technology (SLIIT), Malabe Campus.
> **Group ID:** WD.DS.0201.G10 · **Specialization:** Data Science

---

## Table of Contents

- [Problem and Motivation](#problem-and-motivation)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Machine Learning Components](#machine-learning-components)
- [Getting Started](#getting-started)
- [API Overview](#api-overview)
- [Testing and Results](#testing-and-results)
- [Future Work](#future-work)
- [Team](#team)

---

## Problem and Motivation

Skincare SMEs often make stocking decisions on intuition, leading to **overstocking** (capital tied up in slow-moving items) or **stockouts** (lost sales on high-demand items). At the same time, customers struggle to judge whether a product suits their skin, which causes decision fatigue and higher return rates.

Pink Petals addresses both problems in one platform:

- **For administrators:** a data-driven 7-day revenue forecast, segmented by brand and category, replaces guesswork.
- **For customers:** a skin-profile-based compatibility score and plain-language insight appear on every product card.

## Key Features

### Storefront (Customer)
- Browse, search and filter the product catalog by category, brand and price
- **Skin Profile** (skin type, skin tone, eye color, hair color) used for personalized recommendations
- **Match badges** on product cards: green for compatible, amber for caution, with a confidence score and short insight
- Cart, checkout, discount codes and order history
- Star ratings and text reviews (only after a delivered order)

### Admin Dashboard
- **Sales Forecasting:** interactive 7-day revenue curve with brand and category filters and a trend interpretation panel (upward, flat or declining)
- Full CRUD management for users, products, orders, reviews, promotions and suppliers
- Procurement orders linked to suppliers, with stock updated on delivery
- Review moderation (approve, reject, hide)

### Platform
- JWT authentication (24-hour validity) with BCrypt password hashing
- Role-based access control for **Admin**, **Customer** and **Supplier**
- Graceful fallback when the ML server is unavailable, so the store keeps working

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, TailwindCSS, Axios, Recharts |
| Backend | Java Spring Boot, Spring Security (JWT), Hibernate / JPA |
| Database | MySQL (`skincare_db`) |
| ML Service | Python, Flask, scikit-learn, pandas, XGBoost, imbalanced-learn (SMOTE) |

## System Architecture

Pink Petals uses a microservices-inspired, four-layer architecture. Each layer is independently deployable and communicates over REST.

| Layer | Component | Port |
|---|---|---|
| Presentation | React + Vite SPA | 5173 |
| Application | Spring Boot backend | 8080 |
| Persistence | MySQL | 3306 |
| Intelligence | Flask ML microservice | 5000 |

```
Browser ──► React (5173) ──Axios/JWT──► Spring Boot (8080) ──JPA──► MySQL (3306)
                 │                            │
                 │                            └──REST──► Flask ML (5000)
                 └──(optional direct batch)──────────────────┘
```

The Spring Boot `ProductRecommendationService` proxies inference requests to Flask and handles failures gracefully. Keeping inference in a separate service means heavy predictions never slow down the core application, and the models can be retrained and updated independently.

## Repository Structure

```
pinkpetals/
├── backend/      # Java Spring Boot REST API (security, business logic, JPA entities)
├── frontend/     # React + Vite + TailwindCSS single page application
└── ml_server/    # Flask microservice serving the forecasting and recommendation models
```

## Machine Learning Components

### 1. Sales Forecasting (Regression, Admin)

Predicts daily revenue for the next 7 days, segmented by brand and product category.

- **Endpoint:** `POST /predict`
- **Engineered features:** 7-day rolling revenue average, lag revenue (1, 3 and 7 days), relative price index (price vs. category median), and temporal features (day, month)
- **Final model:** regularized **XGBoost**, chosen for causal pricing intelligence and stability

| Model | Training R² | Testing R² |
|---|---|---|
| LightGBM (regularized) | 0.823 | 0.820 |
| CatBoost (targeted) | 0.782 | 0.780 |
| Prophet | N/A | 0.919 |
| Random Forest | 0.790 | 0.791 |
| **XGBoost (regularized)** | **0.782** | **0.780** |

Prophet scored highest on raw R² but only models dates and seasonality. XGBoost was selected because it also captures pricing and promotion effects through the relative price index, and its train/test gap is virtually zero. Unconstrained LightGBM and CatBoost reached R² above 0.97 on training data, which indicated overfitting.

### 2. Product Recommendation (Classification, Storefront)

Evaluates a customer's skin profile against product attributes (brand, category, price, average review sentiment) and returns a recommendation.

- **Endpoint:** `POST /recommend`
- **Response:** `isRecommended`, `confidenceScore` and a personalized text insight
- **Final model:** **XGBoost + SMOTE** with threshold tuning and `RandomizedSearchCV`
- **Training data:** Sephora Products and Skincare Reviews dataset (Kaggle)
- **Class imbalance:** the dataset is roughly 80/20 positive to negative. SMOTE raised recall on non-recommended products from about **42% to 67%**

| Model | Test Accuracy | ROC-AUC |
|---|---|---|
| CatBoost | 78.52% | not reported |
| **XGBoost (final)** | **77.05%** | **0.809** |
| LightGBM | 76.63% | 0.808 |
| Random Forest | 76.31% | not reported |

The frontend sends up to 20 recommendation requests in parallel with `Promise.all()` so product listing pages stay fast.

## Getting Started

### Prerequisites

- Node.js 18+ and npm
- Java 17+ (JDK) and Maven
- Python 3.9+ and pip
- MySQL 8.x

### 1. Clone the repository

```bash
git clone https://github.com/Hasanthii/pinkpetals.git
cd pinkpetals
```

### 2. Set up the database

```sql
CREATE DATABASE skincare_db;
```

Update the MySQL username and password in the backend's `application.properties`. Hibernate creates and updates the tables automatically (`ddl-auto=update`).

### 3. Start the ML server (port 5000)

```bash
cd ml_server
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

### 4. Start the backend (port 8080)

```bash
cd backend
./mvnw spring-boot:run          # or: mvn spring-boot:run
```

### 5. Start the frontend (port 5173)

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173** in your browser.

> Adjust file names and commands above (for example `app.py` or the Maven wrapper) if they differ in your local setup.

## API Overview

| Service | Endpoint | Purpose |
|---|---|---|
| Spring Boot | `POST /api/auth/login` | Authenticate and receive a JWT |
| Spring Boot | `GET /api/users/profile` | Fetch the logged-in user's profile |
| Spring Boot | `GET /api/products` | List and filter products |
| Spring Boot | `POST /api/orders` | Place an order (validates stock, applies discounts) |
| Spring Boot | `POST /api/reviews` | Submit a review (delivered orders only) |
| Spring Boot | `GET /api/promotions/validate?code=...` | Validate a discount code |
| Spring Boot | `POST /api/procurements` | Create a supplier procurement order |
| Spring Boot | `POST /api/recommend` | Proxy to the ML recommendation endpoint |
| Flask | `POST /recommend` | Product recommendation inference |
| Flask | `POST /predict` | 7-day sales forecast |
| Flask | `GET /health` | ML server status check |

## Testing and Results

- **Functional testing:** 15 system-level test cases covering registration, login, role-based route guards, product and stock management, order placement (valid and insufficient stock), discount validation, reviews, ML recommendations (including ML server down), sales forecast generation and supplier registration. **All 15 passed.**
- **Performance:** a batch of 20 concurrent recommendations averaged about **0.8 s**, and forecasting requests about **1.2 s**, both within the 1.5 s target.
- **Resilience:** when the ML server was stopped, the backend returned a safe status response and the UI showed a fallback message without crashing.

## Future Work

- Automated model retraining pipelines using new transaction and review data
- React Native mobile app to expand the Skin Profile feature
- Supplier order automation driven directly by forecast outputs
- Image-based analysis of product packaging to enrich personalization

## Team

| Name | IT Number | Module Ownership |
|---|---|---|
| Chamoda P.K.H | IT24103498 | Order & Transaction |
| Dilhani W.P.K.A | IT24100263 | Supplier & Procurement |
| Galappaththi D.N | IT24102877 | User Management |
| Thishani R | IT24102426 | Promotion & Procurement |
| Nimsara V.K.V | IT24103528 | Product Management |
| Wijesinghe Y.A.H.D | IT24101174 | Feedback & Reviews |

## Acknowledgements

Thanks to SLIIT's Faculty of Computing, our lecturers and supervisors, and our peers for their guidance and support throughout the project.

---

*This project was developed for academic purposes as part of the IT2021 AIML module at SLIIT.*

# GigProtect 🛡️
### India's First AI-Native Parametric Income Protection for Q-Commerce Delivery Partners

 *"GigProtect doesn't ask workers to file a claim. It doesn't ask them to remember a policy number. It just watches — and when the disruption hits — it pays."*



## 1. The Problem

India's Q-commerce sector (Zepto, Blinkit, Swiggy Instamart) runs on 5M+ delivery partners operating under zero-hour contracts with zero income protection. One disrupted day wipes out ₹700–₹1,200 with no recourse.

Existing insurance fails them on three counts — **annual** products for workers who think week-to-week, **health-centric** coverage for workers whose real loss is income, and **manual claims** for workers who have no buffer to wait.

**GigProtect's answer:** If a measurable external disruption crosses a defined threshold in your zone — you get paid. Automatically. Before you've even opened the app.



## 2. Who We're Building For

**Primary — The Q-Commerce Full-Timer**

**Platforms:** Zepto, Blinkit, Swiggy Instamart, BigBasket Now

**Work pattern:** 10–12 hrs/day, 6–7 days/week — peak hours 8–11 AM and 6–10 PM

**Income:** ₹700–₹1,200/day with ±30% volatility; ₹4,200–₹8,400/week

**Device:** Android (₹8,000–₹15,000); 4G; limited storage — app must be under 3 MB

**Financial reality:** Week-to-week; two-wheeler EMI ₹2,000–₹4,000/month; zero savings buffer — a bad Monday cascades through the entire week

**Trust threshold:** High scepticism toward financial products; trust is earned through the speed of the first payout, not branding

**The psychological insight that drives every design decision:** This worker does not think about insurance annually. A product that says *"₹45 this week — if the zone floods, ₹900 hits your UPI automatically"* is understood immediately, on the first read.

**Secondary — The Side-Income Worker:** 4–6 hours supplemental delivery income. Served by GigProtect's Lite tier (₹25/week).



## 3. Real Scenarios

**Scenario 1 — Monsoon Shutdown:** Rajan (Blinkit, Koramangala) loses ₹900 to a flooded zone. GigProtect detects > 35mm/hr rainfall at 9:15 AM → ₹900 credited by 9:17 AM. He didn't open the app. He didn't file anything. The system watched for him.

**Scenario 2 — AQI Lockdown:** Priya (Zepto, Dwarka Delhi). AQI hits 347 — GRAP Stage IV. GigProtect detects breach at 7 AM → ₹578 (75% daily) hits her account before her shift starts. She plans around reality, not hope.

**Scenario 3 — Zone Curfew:** Arjun (Hyderabad). Section 144 declared. GPS confirmed inside affected pin-code → proportional payout for affected hours. The system knew before Arjun did.

**Scenario 4 — Platform Outage:** Meena (Swiggy Instamart, Chennai). App crashes — 3 hours. Zero orders possible. Platform health monitor confirms outage → proportional compensation credited. No claim. No call. No wait.



## 4. The Unique Edge — Pin-Code Level Risk Intelligence

 **"Risk is not city-level. Risk is pin-code level."**

A Blinkit partner in Mumbai's Kurla (flood-prone, near Mithi River) faces **3× more rain-disruption days** than a partner in Bandra, 4 km away. A flat premium ignoring this is actuarially broken — Bandra workers opt out (overpriced), Kurla workers over-claim (underpriced). The pool collapses.

Every GigProtect pricing decision, trigger validation, and fraud baseline is computed at **geo-hash resolution (~500m)** — not city, not state. This is the foundational architectural decision that makes GigProtect viable at scale.



## 5. Weekly Premium Model

**Three non-negotiable constraints:** Under 2% of weekly income. Fair by zone. Understood in 30 seconds.

 Tier            Weekly Premium         Coverage        Max Weekly Payout 
 Lite               ₹25/week        40% daily income        ₹1,680 
 Standard           ₹45/week        70% daily income        ₹2,940 
 Max                ₹60/week        100% daily income       ₹4,200 

**Dynamic formula:**

Final Premium = Base Tier × Zone Risk Multiplier × Season Factor − Loyalty Discount


- **Zone Risk Multiplier (0.85–1.40):** XGBoost model on geo-hash disruption history (IMD 2015–2024)
- **Season Factor:** 1.0 dry / 1.20 monsoon (Jun–Sep) / 1.15 AQI season (Oct–Jan North India)
- **Loyalty Discount:** −₹5 per claim-free week, max −₹15

**Example:** Rajan — Standard, Koramangala, July, 3 clean weeks = ₹45 × 1.25 × 1.20 − ₹15 = **₹52.50/week** = 1.25% of his weekly income. Less than a chai and vada pav. Intentional.

**Income validation:** `Payout = min(declared income, 1.5 × zone median) × coverage %` — structural guardrail disclosed at onboarding, not an accusation.



## 6. Parametric Triggers

Every trigger is measurable, third-party verifiable, and requires zero worker action.

 ID     Trigger                      Source                             Threshold                       Payout 

 T1  Heavy Rainfall              OpenWeatherMap                  > 35mm/hr for 45+ min                  100% daily 
 T2  Flood Warning               IMD / NDMA                      Red alert in worker's district         100% daily 
 T3  Severe AQI                  AQICN / IQAir                   AQI > 300 by 8 AM                      75% daily 
 T4  Extreme Heat                OpenWeatherMap                  > 43°C by 10 AM                        50% daily 
 T5  Curfew / Section 144        Govt API + news NLP             Declared in worker's pin-code          100% affected hours 
 T6  Platform Outage             Mock platform API               > 2 hrs confirmed downtime             Proportional to lost hours 

**Three-layer validation before every payout:** Data validity check → GPS geo-validation → Order activity drop vs 4-week baseline. All three must pass for auto-payout.



## 7. AI/ML Integration

Three purpose-built models. Each solves a fundamentally distinct problem.

**Model 1 — XGBoost Risk Scorer**
Generates a 0–100 risk score per worker at onboarding, refreshed weekly. Chosen over neural networks because the feature set is tabular, training data is limited, and SHAP values produce human-readable premium explanations. Inference < 10ms. Features: geo-hash disruption history, zone type, tenure, season, prior claims.

**Model 2 — Facebook Prophet Disruption Forecaster**
Predicts disruption probability per geo-hash for the next 24h/48h/72h. Prophet chosen because it handles Indian monsoon seasonality and festival-driven patterns natively. Score > 0.70 → proactive worker alert. Score > 0.85 → Max tier upgrade suggestion. LSTM replaces it in Phase 3 for intraday prediction.

**Model 3 — Isolation Forest Fraud Detector**
Detects anomalous claims at payout time. Chosen over supervised classifiers because fraud patterns are rare and novel — fraudsters adapt, labelled data lags. Effective from day one without historical fraud examples. Signals: GPS trajectory coherence, order activity drop, claim frequency, peer cluster analysis, income validation.

**Decision Orchestrator — 4 Sequential Gates:**

Gate 1: API data validity          → raw anomaly check on trigger signal
Gate 2: Risk profile consistency   → policy active, tier valid, zone match
Gate 3: Fraud score < 0.50         → Isolation Forest composite score
Gate 4: Disruption probability     → Prophet corroborates live trigger
                    ↓ ALL PASS
         UPI credit in < 30 seconds




## 8. Adversarial Defense & Anti-Spoofing Strategy

 **The Market Crash:** 500 delivery partners. Fake GPS. Real payouts. A coordinated fraud ring just drained a liquidity pool — and yours is next.

**The attack surface:** Fraudsters exploit three vectors — GPS spoofing into a disruption zone, faking zero order activity, and coordinating mass simultaneous claims. GigProtect breaks all three with five independent layers.

**Layer 1 — GPS Trajectory Coherence:** Background GPS ping every 5 minutes (user-consented). Four sub-checks on the 90-minute trajectory before trigger: speed coherence ( 80km/h on a two-wheeler = physically impossible), zone entry/exit pattern (fraudsters appear in zones with zero prior history), static signal detection (±3m for > 20 min = spoofed), cell tower cross-check (GPS vs tower city mismatch). Any 2 of 4 failing → fraud score elevated to 0.65+.

**Layer 2 — Order Activity Baseline:** Activity Drop Score = (4-week avg orders/hr − actual orders/hr during trigger) ÷ baseline. Genuinely disrupted worker: 0.70–1.00. Fraudster operating normally elsewhere: near 0.

**Layer 3 — Three-Sigma Ring Detector *(the kill shot)***

Individual GPS spoofing is hard to catch with certainty. A coordinated ring is statistically unmistakable.

The detector computes the expected claim rate (geo-hash historical rate × active policyholders) and its 95% confidence interval. Actual claims exceeding the upper bound → **ring alert raised, entire batch frozen**. Social graph analysis then checks: shared device fingerprints, common UPI routing, referral chain explosions (1 recruiter → 20+ accounts), and claim timing precision (scripted automation files within seconds of each other). Ring members: flagged and suspended. Legitimate workers in the batch: paid after a 4-hour review window.

**Layer 4 — Income Inflation Guard:** Payout capped at 1.5× zone median — disclosed at onboarding, no punitive consequence.

**Layer 5 — Velocity Limits:** Max 4 payouts per rolling 28-day window. Two rejected claims in 90 days → video KYC re-verification required.

**The honest worker guarantee:** Every auto-rejection sends an immediate SMS naming the specific check that failed. Appeals reviewed within 4 hours. Successful appeals receive a ₹50 inconvenience credit. Three successful appeals in 90 days resets the fraud baseline — it is a model recalibration signal, not a fraud signal.



## 9. System Architecture

**Event-driven microservices, lightweight monorepo.**

**Client Layer:** React PWA (worker app) + Admin dashboard + FCM/SMS/WhatsApp notifications. All traffic over HTTPS only.

**API Gateway:** Single FastAPI entry point handling JWT auth, rate limiting, CORS, and SSL termination before any request reaches a service.

**Service Layer — four independent services:**
- **Policy Engine** — onboarding, geo-hash zone mapping, risk profiling, plan lifecycle
- **Trigger Monitor** — APScheduler background job, 15-min polling loop, fully decoupled from user sessions. The worker never needs to open the app for a payout to fire.
- **ML Engine** — isolated microservice exposing all three models via internal API. Retrain and hot-swap without touching payout logic.
- **Payout Engine** — Razorpay/UPI disbursement, notification dispatch, policy ledger update

**Data Layer:** PostgreSQL 15 (ACID — all financial records) + Redis 7 (trigger deduplication TTL-keyed per event window, fraud flags, session state)

**Key decision — mock-first integrations:** Every external API has a mock/real toggle via a single environment variable. Full stack runs offline — demo-ready without live API keys.



## 10. Tech Stack

### Frontend
- **React 18 + Vite (PWA)** — Installable on Android without App Store; single codebase for worker app + admin dashboard; < 3 MB footprint
- **Tailwind CSS** — Consistent design system; minimal overhead on low-end devices

### Backend
- **Python 3.11 + FastAPI** — Same language as ML stack; async by default; auto-generated OpenAPI docs
- **APScheduler** — In-process background scheduler for trigger monitor; no separate Celery infra needed

### Machine Learning
- **XGBoost** — Risk scoring; SHAP interpretability; < 10ms inference
- **Isolation Forest (scikit-learn)** — Fraud detection; unsupervised; no labelled fraud data required
- **Facebook Prophet** — Disruption forecasting; monsoon seasonality native
- **MLflow** — Model versioning and experiment tracking

### Data & Integrations
- **PostgreSQL 15** — ACID-compliant primary DB; Alembic migrations
- **Redis 7** — Trigger deduplication, fraud flag cache, session state
- **OpenWeatherMap + AQICN** — Free tier; real Indian city coverage
- **Razorpay Test Mode** — Full UPI simulation with webhooks; zero-cost sandbox
- **Docker + Docker Compose** — One command brings up the full stack



## 11. Development Plan

**Phase 1 (Weeks 1–2) — Ideation & Foundation  Current**
- [x] Persona research, scenario definition, premium model design
- [x] Parametric trigger specification (6 triggers with thresholds)
- [x] AI/ML architecture with algorithm justification
- [x] Adversarial defense — 5-layer anti-spoofing strategy (Market Crash response)
- [x] Pin-code level geo-hash risk architecture
- [ ] Project scaffolding (React PWA + FastAPI + Docker Compose)
- [ ] Database schema design

**Phase 2 (Weeks 3–4) — Automation & Protection**
- [ ] Worker onboarding (KYC-lite, geo-hash zone mapping, XGBoost risk profiling)
- [ ] Dynamic premium calculation engine
- [ ] Trigger Monitor (6 triggers wired to mock APIs)
- [ ] Zero-touch claim initiation pipeline + Razorpay UPI disbursement
- [ ] Worker dashboard — active policy, earnings protected this week

**Phase 3 (Weeks 5–6) — Scale & Optimise**
- [ ] Isolation Forest fraud model + Three-Sigma Ring Detector + GPS trajectory checks
- [ ] Prophet disruption forecasting + proactive worker alerts
- [ ] Insurer admin dashboard — loss ratios, fraud heatmap, predictive claims view
- [ ] Full end-to-end demo: synthetic disruption → auto-trigger → ring detection → payout
- [ ] Final pitch deck (PDF) + 5-minute demo video



## 12. Coverage Scope

**Covered — income loss due to:** Extreme weather (rain, heat, flood), severe AQI restrictions, government-declared curfews, platform outages. Proportional payouts for partial-day disruptions.

**Strictly excluded:** Health, life, accidents, vehicle repairs, or any loss not triggered by a measurable third-party-verifiable external event.

 GigProtect covers what is outside the worker's control. Everything inside the worker's control is outside our scope.



## 13. Team

 -> Githendra
 -> Mukunth
 -> Harshini Sree
 -> Prahalya
 -> Santhiya



## Demo Video Link 

https://drive.google.com/file/d/1NgwEjxQb--u1I_kbLDsPs5hxjqz2xUNA/view?usp=drive_link
 

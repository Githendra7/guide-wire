# GigProtect
### AI-Powered Parametric Income Protection for India's Q-Commerce Delivery Partners

## Table of Contents

1. Problem Context
2. Persona & Scenarios
3. Solution Overview
4. Weekly Premium Model
5. Parametric Triggers
6. AI/ML Integration Plan
7. System Architecture
8. Tech Stack
9. Team
10. Demo Video


## 1. Problem Context

India's Q-commerce sector (Zepto, Blinkit, Swiggy Instamart) depends on hundreds of thousands of delivery partners who operate on zero-hour contracts with no income safety net. A single disrupted day — a sudden cloudbursts, a declared curfew, a severe AQI spike — can wipe out **₹500–₹1,200** from a worker's weekly earnings with no recourse.

**The gap:** Existing insurance products in India are annual, health-centric, and require manual claim filing — all three are incompatible with how gig workers think and earn. Workers need income protection that is:

- **Weekly** — matching their payout cycle
- **Automatic** — zero paperwork, zero manual claims
- **Transparent** — a clear rule: *if X happens, you get paid Y*

GigProtect is a parametric income insurance platform purpose-built for Q-commerce delivery partners. When a measurable external disruption crosses a defined threshold, the worker is paid automatically — no claim needed.


## 2. Persona & Scenarios

### Target Persona: The Q-Commerce Delivery Partner

Q-commerce delivery partners are not a homogeneous group. They split into two behaviorally distinct segments that GigProtect must serve differently.

**Segment A — The Full-Timer**
This worker treats delivery as their primary livelihood. They log 10–12 hours/day, 6–7 days/week, optimise their zone for peak-hour surge windows, and depend entirely on weekly platform payouts to cover rent, EMIs, and household expenses. A single disrupted day is not an inconvenience — it is a financial emergency. They are the highest-value GigProtect customer and the most motivated to pay a weekly premium because the risk is viscerally real to them.

**Segment B — The Side-Income Worker**
This worker holds another job or runs a small business, using delivery platforms for 4–6 hours of supplemental income. They are more price-sensitive but less exposed to disruption risk. GigProtect's Lite tier is designed for this segment.

GigProtect's primary design target is **Segment A**. Every UX, pricing, and payout decision is optimised for someone who cannot afford a bad week.



**Detailed Profile — Segment A (Primary)**

**Platforms:** Zepto, Blinkit, Swiggy Instamart, BigBasket Now

**Work pattern:** 10–12 hours/day, 6–7 days/week — peak hours 8–11 AM and 6–10 PM

**Income:** ₹700–₹1,200/day (base orders + surge + tips); ₹4,200–₹8,400/week with ±30% volatility depending on weather, zone activity, and platform promotions

**Device:** Android (₹8,000–₹15,000 range); 4G connectivity; limited storage — the app must be lightweight and offline-tolerant

**Digital literacy:** Comfortable with UPI, WhatsApp, and platform apps; low tolerance for complex UI — every screen must have one action, not five

**Payment preference:** UPI AutoPay via GPay or PhonePe; strongly prefers push-to-account (money arriving) over pull-from-account (money leaving)

**Financial behaviour:** No savings buffer; lives week-to-week; often servicing a two-wheeler loan EMI of ₹2,000–₹4,000/month — a single disrupted week is not an inconvenience, it is a cash-flow crisis

**Trust threshold:** High skepticism toward financial products; trust is earned through the speed of the first payout, not through marketing or branding

**Key vulnerabilities:** Monsoon season (Jun–Sep), severe AQI spikes (Oct–Jan in North India), local political events and strikes, delivery platform app outages

**The psychological insight that drives GigProtect's design:** This worker does not think about insurance annually. They think about this week. A product that asks them to commit to a year is psychologically incompatible with their world. A product that says *"₹45 this week, and if it rains hard enough, you get ₹700 back automatically"* — that they understand immediately.



### Persona-Based Scenarios

**Scenario 1 — The Monsoon Shutdown (Environmental)**

> *Rajan, a Blinkit partner in Bengaluru's Koramangala zone, wakes up to an IMD red alert — 65 mm of rainfall forecast for the day. By 9 AM, roads are waterlogged and Blinkit suspends deliveries in his zone. He loses a full day's ₹900 income. Without GigProtect, he has no recourse. With GigProtect, his Trigger Monitor detects rainfall > 35 mm/hr via the OpenWeatherMap API at 9:15 AM. By 9:17 AM, ₹900 is credited to his UPI ID — automatically.*

**Scenario 2 — The AQI Lockdown (Environmental)**

> *Priya delivers for Zepto in Delhi's Dwarka sector. In November, AQI crosses 350 — "Severe" category. The Delhi government issues a GRAP Stage IV advisory restricting outdoor activity. Priya's deliveries drop by 80% as customers avoid ordering and Zepto reduces delivery slots. GigProtect's AQI monitor detects the threshold breach by 7 AM, triggers a 75% daily income payout, and Priya receives ₹630 before she even starts her shift.*

**Scenario 3 — The Zone Curfew (Social)**

> *Arjun operates in a mixed residential-commercial zone in Hyderabad. A sudden local political demonstration leads to a 6-hour Section 144 order. He cannot reach three pick-up locations. GigProtect's social disruption monitor (cross-referencing government notification APIs and news feeds) detects the declared order, validates his GPS as inside the affected pin-code, and processes a proportional payout for the affected hours.*

**Scenario 4 — The Platform Outage (Operational)**

> *Meena is mid-shift on a Swiggy Instamart delivery when the app crashes for 3 hours across Chennai — a server outage. She has zero ability to accept orders. GigProtect's platform health monitor detects the outage via a mock API status check, cross-validates with multiple Meena's account showing zero order activity during that window, and compensates her for lost hours proportionally.*



### Application Workflow


Worker Onboarding
       │
       ▼
Profile & Zone Assessment ──► AI Risk Score Generated
       │
       ▼
Weekly Policy Selection (Lite / Standard / Max)
       │
       ├──── Premium Deducted Weekly via UPI AutoPay
       │
       ▼
Background Trigger Monitor (runs every 15 mins)
       │
       ├── Weather API ──► Rainfall threshold breached?
       ├── AQI API     ──► Pollution threshold breached?
       ├── Govt API    ──► Curfew / Section 144 declared?
       └── Platform API ► App downtime > 2 hrs?
       │
       ▼
If trigger fires ──► Fraud Engine validates ──► Payout approved
       │
       ▼
UPI credit in < 30 seconds + Push / WhatsApp notification
       │
       ▼
Worker Dashboard updates: earnings protected this week




## 3. Solution Overview

GigProtect is a **web-first Progressive Web App (PWA)** with a FastAPI backend, designed to be installed on Android phones like a native app while being maintainable as a standard web application.

**Why PWA over native mobile?**

- Q-commerce workers already use multiple platform apps — they resist installing yet another native app
- PWA allows push notifications and home-screen installation with zero App Store friction
- A single codebase serves both the worker-facing app and the insurer admin dashboard
- Faster iteration during the hackathon without native build overhead

**Core modules:**

        Module                                    Purpose 
 **Onboarding Engine**      Worker registration, KYC-lite, zone mapping, risk profiling 
 **Policy Engine**          Weekly plan selection, premium calculation, policy lifecycle management 
 **Trigger Monitor**        Background scheduler polling external APIs every 15 minutes 
 **ML Engine**              Risk scoring, fraud detection, disruption prediction 
 **Claims Processor**       Zero-touch parametric claim initiation and validation 
 **Payout Engine**          UPI/Razorpay integration for instant disbursement 
 **Dashboard**              Worker earnings view + Insurer analytics and loss ratios 



## 4. Weekly Premium Model

### Design Principles

The premium model must satisfy three constraints simultaneously:
1. **Affordable** — must be less than 2% of a worker's weekly income
2. **Fair** — workers in higher-risk zones or seasons pay proportionally more
3. **Simple** — a worker must be able to understand their premium in under 30 seconds

### Premium Tiers

    Tier             Weekly                           Premium                            Payout

**Lite**            ₹25/week                    40% of declared daily income              ₹1,680
**Standard**        ₹45/week                    70% of declared daily income              ₹2,940
**Max**             ₹60/week                    100% of declared daily income             ₹4,200

*Based on a reference daily income of ₹600. Actual payout scales to the worker's declared earnings, validated against platform API data.*



### Dynamic Premium Formula

Final Weekly Premium = Base Tier Premium × Zone Risk Multiplier × Season Factor × Loyalty Discount

Factor Range Source

**Base Tier Premium** ₹25 / ₹45 / ₹60 Worker-selected tier
**Zone Risk Multiplier** 0.85 – 1.40 ML model on historical disruption data per pin-code
**Season Factor** 1.0 (dry) / 1.20 (monsoon Jun–Sep) Calendar-based with real IMD data
**Loyalty Discount** −₹5 per clean week (max −₹15) Claims-free streak tracker

**Worked Example:**
Rajan (Standard tier, Koramangala zone, July, no prior claims in 3 weeks)
= ₹45 × 1.25 (flood-prone zone) × 1.20 (monsoon) − ₹15 (loyalty)
= **₹52.50/week**

This keeps GigProtect within 1.3% of Rajan's ₹4,200 weekly income — a psychologically easy purchase decision.


### Income Validation Mechanism

To prevent inflated declared incomes, the onboarding flow cross-references:
- Last 4 weeks of earnings from the delivery platform (via simulated platform API)
- Average orders per day in the worker's zone
- A declared income cap of 1.5× the zone's median delivery income



## 5. Parametric Triggers

> GigProtect insures **income lost**, not physical damage. Every trigger is a measurable, third-party-verifiable event. Workers never file a claim — the system does.

### Trigger Definitions

# Trigger Data Source Threshold Payout Level

**T1** Heavy Rainfall OpenWeatherMap API 35 mm/hr sustained for > 45 min 100% daily
**T2** Severe Flood Warning IMD / NDMA alert feed Red alert issued for worker's district 100% daily
**T3** Air Quality (AQI) AQICN / IQAir API AQI > 300 (Severe category) by 8AM 75% daily
**T4** Extreme Heat OpenWeatherMap API 43°C by 10 AM in worker's city 50% daily
**T5** Declared Curfew Govt notification API + news NLP Declared in worker's pin-code zone 100% of affected hours
**T6** Platform App Outage Mock platform status API 2 hours confirmed downtime Proportional to lost hours

### Trigger Validation Stack

Each trigger passes through three validation layers before a payout is initiated:

1. **Data validation** — Is the API response genuine and within expected bounds? (anomaly check on the weather value itself)
2. **Geo-validation** — Is the worker's last known GPS location inside the affected zone at trigger time?
3. **Activity validation** — Does the worker's order history show a significant drop from their 4-week average during the trigger window?

All three must pass for an automatic payout. If layers 2 or 3 fail, the claim is flagged for a 2-hour manual review window before expiry.



## 6. AI/ML Integration Plan

The three models in GigProtect solve three fundamentally different problems. They are not interchangeable — each is chosen because it is the right tool for its specific task.



### Model 1 — Risk Scoring Model (Weekly Premium Calculation)

**The problem it solves:** Two workers in the same city can have wildly different disruption exposure. A Blinkit partner in Mumbai's Kurla — a flood-prone, low-lying zone — faces 3× more rain-disruption days per year than a partner operating in Bandra. A flat premium that ignores this is unfair and actuarially broken. The risk model makes the premium reflect reality.

**Algorithm:** XGBoost (Gradient Boosted Trees)

XGBoost is chosen over a neural network here because the feature set is tabular, the training data is limited (synthetic + IMD historical records), and interpretability matters — when a worker asks "why is my premium higher?", the model must produce a human-readable explanation. XGBoost's SHAP values provide exactly this.

**Input features:**

- Worker's pin-code → mapped to historical disruption frequency (floods, heat events, AQI breaches) from IMD open data (2015–2024)
- Zone type: residential / commercial / mixed / near-water-body
- Average daily active hours declared at onboarding
- Platform tenure in months (proxy for income stability)
- Season at time of policy creation
- Prior claim history (from week 5 onward)

**Output:** Risk score 0–100 → maps to zone multiplier (0.85 to 1.40 on base premium)

**Retraining cadence:** Weekly, using the past 4 weeks of trigger events and claim outcomes. This means the model learns from real disruption patterns as the product scales.



### Model 2 — Disruption Prediction Model (Proactive Alerts + Dynamic Coverage)

**The problem it solves:** A purely reactive system pays after disruption. A predictive system warns workers before it happens — giving them time to plan, and giving GigProtect a 72-hour window to adjust coverage dynamically.

**Algorithm:** Facebook Prophet (primary) + LSTM (future enhancement)

Prophet is chosen for Phase 2 because it handles seasonality and holiday effects natively — critical in India, where monsoon patterns are strongly seasonal and festival-driven. LSTM will replace it in Phase 3 for higher-frequency intraday prediction.

**Input features:**

- 7-day rolling weather time-series per city (rainfall mm, temperature °C, humidity %)
- 7-day rolling AQI trend per zone
- Historical disruption event labels (did a payout trigger on this date? yes/no)
- IMD seasonal forecast signals (monsoon onset date, red/orange/yellow alert history)
- Calendar features: day of week, month, national/state holiday proximity

**Output:** Disruption probability score (0–1) per zone for the next 24h / 48h / 72h

**Downstream use:**
- Score > 0.70 for next day → push alert to worker: *"High flood risk tomorrow in your zone. You're covered."*
- Score > 0.85 for next day → system proactively suggests Max tier upgrade for that week
- Score feeds into the admin dashboard's predictive claims liability view



### Model 3 — Fraud Detection Model (Pre-Payout Validation)

**The problem it solves:** Parametric insurance is inherently fraud-attractive — if workers know "heavy rain = automatic payout," they will find ways to fake the conditions. GPS spoofing, coordinated claim rings, and income inflation are real attack vectors. The fraud model must stop these without creating false positives that punish honest workers.

**Algorithm:** Isolation Forest (unsupervised anomaly detection) + deterministic rule layer

Isolation Forest is chosen because fraud patterns are rare and novel by design — fraudsters adapt. A supervised classifier trained on known fraud labels will always lag behind. Isolation Forest detects statistical outliers in claim behaviour without requiring labelled fraud examples, making it effective from day one.

**Signals monitored per claim event:**

- GPS trajectory coherence: does the worker's location history for the past 2 hours follow physically possible movement patterns? (speed between pings > 80 km/h on a two-wheeler = anomaly)
- Location-to-zone match: is the worker's GPS at trigger time actually inside the declared disruption zone? (± 500m tolerance)
- Order activity drop: did the worker's order acceptance rate drop significantly during the trigger window, relative to their 4-week average at the same hour?
- Claim frequency: how many payouts has this worker received in the past 28 days? More than 4 triggers a tiered review.
- Peer comparison: how many workers in this micro-zone (500m radius) are claiming simultaneously? A coordinated ring produces a statistically improbable cluster.
- Income validation: does the declared daily income match the implied income from platform API order counts × average order value?

**Output:** Fraud score 0–1
- Score < 0.50 → auto-approve payout
- Score 0.50–0.75 → flag for 2-hour human review window; payout held
- Score > 0.75 → auto-reject; worker notified with reason; appeal window opened

**The honest worker protection principle:** Every auto-reject triggers an immediate appeal SMS. The burden of proof is on GigProtect to demonstrate fraud, not on the worker to prove innocence. Appeals are reviewed within 4 hours. This is non-negotiable — a false positive that denies a genuine worker their payout destroys trust permanently.



### Decision Orchestrator

All three model outputs converge in a single Decision Orchestrator before any money moves. This is not a voting ensemble — it is a sequential gate:


Trigger Event Detected
        │
        ▼
Gate 1: Is the trigger data itself valid?
        (API response within expected bounds, not a data anomaly)
        │ PASS
        ▼
Gate 2: Risk Score check — is this worker's profile consistent
        with the declared coverage level?
        │ PASS
        ▼
Gate 3: Fraud Score check — does this claim pass anomaly detection?
        │ PASS
        ▼
Gate 4: Disruption Probability — does the ML forecast corroborate
        the live trigger? (secondary validation, not a hard block)
        │
        ▼
APPROVE → Payout Engine → UPI credit in < 30 seconds


A claim only reaches the payout engine if it clears all four gates. This layered architecture means that even if one model degrades in accuracy, the others catch what it misses.



## 7. System Architecture

GigShield follows an **event-driven microservices architecture** deployed as a 
lightweight monorepo. This provides clean separation of concerns while remaining 
fast to build and demo in a hackathon setting.

### Layers at a Glance

**Client Layer**
The worker-facing React PWA, the insurer admin dashboard, and the notification 
service (WhatsApp / SMS / Push) all live here. Every client communicates exclusively 
over HTTPS — no direct database access, no internal service calls.

**API Gateway + Auth**
All traffic — from workers, admins, and background jobs — passes through a single 
FastAPI gateway. JWT authentication, rate limiting, CORS enforcement, and SSL 
termination happen here before any request reaches a service.

**Service Layer**
Four independent services handle all business logic:

- The **Policy Engine** manages worker onboarding, risk profiling, plan selection, 
  and the full policy lifecycle.
- The **Trigger Monitor** runs as a background APScheduler job every 15 minutes, 
  polling weather, AQI, government, and platform APIs independently of any user 
  session. This is the heart of the parametric promise — no human initiates a claim.
- The **ML Engine** runs as a standalone microservice exposing the three models 
  (risk scoring, fraud detection, disruption prediction) via internal API endpoints. 
  Keeping it separate means models can be retrained and redeployed without touching 
  the policy or payout logic.
- The **Payout Engine** handles claim validation, Razorpay integration, UPI 
  disbursement, and post-payout notification dispatch.

**Data Layer**
- **PostgreSQL** stores all transactional records — workers, policies, claims, 
  and payouts — with full ACID compliance.
- **Redis** manages trigger event deduplication (TTL-keyed per event window), 
  session state, and real-time fraud flags.
- **External APIs** (OpenWeatherMap, AQICN, mock platform APIs) are abstracted 
  behind a single integration layer with a mock/real toggle via environment 
  variables — making the demo fully runnable offline.


### Key Architectural Decisions

**Trigger Monitor is a scheduler, not a user action.**
The monitor runs every 15 minutes as a background job, completely decoupled from 
user sessions. A worker does not need to open the app for a payout to fire. This 
is what makes GigShield genuinely parametric — the system watches, not the worker.

**Redis for trigger state deduplication.**
When a trigger fires, its state is written to Redis with a TTL matching the event 
window (typically 6–12 hours). Any subsequent poll that detects the same event 
within that window is silently dropped, preventing duplicate payouts for the same 
disruption.

**ML Engine as an isolated service.**
Separating the ML layer means the three models can be retrained on new data, 
versioned in MLflow, and swapped without any downtime to the policy or payout 
services. In production, this also allows the ML service to scale independently 
based on inference load.

**Mock-first external integrations.**
Every external API — weather, AQI, platform order data, payment gateway — is 
implemented with a mock/real toggle controlled by a single environment variable. 
The entire stack runs offline for demo purposes without changing a line of code.



## 8. Tech Stack

### Frontend
- **React 18 + Vite (PWA)** — Mobile-first, installable on Android without App Store overhead; single codebase for worker app and admin dashboard
- **Tailwind CSS** — Rapid UI development with a consistent design system; low CSS overhead on mobile

### Backend
- **Python 3.11 + FastAPI** — Same language as the ML stack eliminates serialisation overhead; async by default; auto-generated OpenAPI docs for integration testing
- **APScheduler (in-process)** — Lightweight background job runner for the trigger monitor polling loop; no separate Celery/Redis worker infra needed in Phase 2

### Machine Learning
- **XGBoost** — Risk scoring model; interpretable via SHAP values; fast inference (< 10ms per prediction)
- **Isolation Forest (scikit-learn)** — Fraud and anomaly detection; unsupervised so it catches novel fraud patterns without needing labelled data
- **Facebook Prophet** — Time-series disruption forecasting; handles Indian monsoon seasonality and festival-driven patterns natively
- **MLflow (local)** — Model versioning, parameter logging, and metric tracking; makes model iteration auditable for judges

### Data & State
- **PostgreSQL 15** — ACID-compliant primary database for all financial records (workers, policies, claims, payouts); Alembic for schema migrations
- **Redis 7** — Trigger deduplication (TTL-keyed per event window), session management, real-time fraud flag caching

### External Integrations
- **OpenWeatherMap (free tier)** — Real-time rainfall, temperature data; 1M calls/month free; reliable Indian city coverage
- **AQICN (free tier)** — Live AQI data for 300+ Indian cities; webhook support for threshold alerts
- **Razorpay Test Mode** — Full UPI payout simulation with webhooks; zero-cost sandbox
- **Firebase FCM** — Push notifications for the PWA worker app
- **Twilio (mock/trial)** — SMS fallback for low-connectivity scenarios; WhatsApp Business API in Phase 3

### Infrastructure
- **Docker + Docker Compose** — Single `docker-compose up` brings up the entire stack locally; fully reproducible demo environment
- **Railway / Render (free tier)** — Zero-cost cloud deployment with persistent Postgres addon; public URL for judge access



## 9. Adversarial Defense & Anti-Spoofing Strategy

> **The Market Crash scenario:** 500 delivery partners. Fake GPS. Real payouts. A coordinated fraud ring just drained a platform's liquidity pool. How does GigProtect tell the faker from the genuinely stranded worker — and how does it catch a ring, not just an individual?

This section describes GigProtect's layered adversarial defense architecture. It is designed on a single principle: **fraud rings are statistically visible even when individual actors look innocent.**



### The Attack Surface

A parametric insurance product has exactly one exploitable property: the payout is deterministic and automatic. If a fraudster knows the rule — *"rainfall > 35mm triggers a payout"* — they will try to fake three things:

1. **Their location** — place themselves inside the declared disruption zone via GPS spoofing
2. **Their activity** — suppress or fake order history to look like they were working but disrupted
3. **Their coordination** — recruit other workers (or fake accounts) to file simultaneously, draining the liquidity pool faster than detection can respond

GigProtect's defense is built to break all three attack vectors.



### Layer 1 — GPS Trajectory Coherence Analysis

**What it detects:** A spoofed GPS signal is static or jumps unnaturally. A real delivery worker in a disrupted zone has a messy, organic location history — they tried to leave, they circled back, they sheltered somewhere.

**How it works:**

Every 5 minutes during active policy hours, the worker app records a background GPS ping (with user consent, disclosed at onboarding). When a trigger event fires, the system reconstructs the worker's trajectory for the 90 minutes before and during the event window.

Four checks run on this trajectory:

- **Speed coherence:** Was any ping-to-ping movement faster than 80 km/h? A two-wheeler physically cannot do this; a spoofed location jumping across the zone will.
- **Zone entry/exit pattern:** Did the worker enter the disrupted zone before the trigger fired, or exactly at trigger time? Fraudsters who spoof their location to claim a payout they missed often appear in the zone with zero prior location history there.
- **Static signal detection:** Is the GPS signal suspiciously static — same coordinates ± 3 metres for more than 20 minutes during a claimed "working" period? Real workers in traffic or taking shelter show natural GPS drift. A spoofed signal from a mock location app does not.
- **Network triangulation cross-check:** The worker's mobile network cell tower ID is logged alongside GPS. If the GPS says Koramangala but the cell tower resolves to a different part of the city, the claim is flagged automatically.

**Threshold:** Any two of the four checks failing → fraud score elevated to 0.65+, triggering human review.



### Layer 2 — Order Activity Behavioural Baseline

**What it detects:** A fraudster who is not actually in the disruption zone cannot fake zero order activity — their platform data will show normal order acceptance, which contradicts the claimed disruption.

**How it works:**

GigProtect pulls order activity data from the mock platform API for each worker. For every trigger event, it computes:


Activity Drop Score = (Worker's avg orders/hr in this time slot, 4-week baseline)
                    - (Actual orders/hr during trigger window)
                    ÷ (Baseline)


A genuinely disrupted worker in a flooded zone will have an Activity Drop Score of 0.7–1.0 (70–100% drop from their baseline). A fraudster operating normally elsewhere will have a score near 0.

**Edge case handling:** Workers who had already finished their shift before the trigger fired are excluded from this check. Shift end time is cross-referenced with the last platform activity ping before the trigger window.



### Layer 3 — Coordinated Ring Detection (The Most Important Layer)

**What it detects:** Individual GPS spoofing is hard to catch with certainty. A coordinated fraud ring is statistically unmistakable.

**The core insight:** When 500 workers in the same micro-zone all file valid-looking individual claims simultaneously, the joint probability of that being genuine is near zero — even if each individual claim passes the GPS and activity checks. Real disruptions affect workers, but not every worker claims; behavioural and economic factors create natural variation. A ring produces an unnaturally tight cluster.

**How it works — the Three-Sigma Ring Detector:**

For every trigger event, the system computes the expected claim rate for that zone based on:
- The zone's historical claim rate for disruptions of this type and severity
- The number of active policyholders in the zone at trigger time
- A 95% confidence interval around the expected claim count

If the actual claim count exceeds the upper bound of this interval, a **ring alert** is raised. The entire batch of claims from that zone is held — no payouts release — for a 4-hour coordinated review window.

During this window, the system runs a social graph analysis: are any of the claimants connected? Connections are inferred from:
- Registration device fingerprints (same device used to register multiple accounts = immediate flag)
- UPI account routing (payouts going to a shared VPA or bank account)
- Referral chain (did one worker refer 20+ others in the past 30 days?)
- Claim timing precision (claims filed within seconds of each other suggest scripted automation, not organic behaviour)

Workers who are not part of the ring pattern receive their payouts after the review window. Identified ring members are escalated to the insurer's fraud investigation team and their policies are suspended pending review.



### Layer 4 — Income Inflation Guard

**What it detects:** Workers who inflate their declared daily income at onboarding to receive larger payouts.

**How it works:**

At onboarding, the worker declares their average daily income. GigProtect cross-references this against:
- The zone's median delivery income for that platform (derived from aggregated, anonymised platform data)
- The implied income from the worker's order count × average order value from the platform API

If declared income exceeds 1.5× the zone median, the system caps the payout at 1.5× median — not at the declared amount. The worker is notified of this cap at onboarding, with no punitive consequence — it is a structural guardrail, not an accusation.

Payout = min(declared daily income, 1.5 × zone median daily income) × coverage percentage



### Layer 5 — Velocity Limits & Cooling-Off Windows

**What it detects:** Workers gaming the system by repeatedly claiming across consecutive weeks.

**Rules (non-ML, deterministic):**

- Maximum 4 payouts per rolling 28-day window per worker
- After 3 payouts in any 28-day window, the 4th claim requires a 2-hour human review regardless of fraud score
- After any fraud flag, a 7-day cooling-off period applies during which new claims trigger automatic review
- Two rejected fraud claims in 90 days → policy suspended; worker must re-verify via a video KYC step



### The Honest Worker Protection Guarantee

Every layer above is calibrated to minimise false positives. The following commitments are hardcoded into GigProtect's policy terms:

- **Every auto-rejection sends an immediate SMS** explaining the specific check that failed (e.g., "GPS location could not be verified in the disrupted zone")
- **Appeals are reviewed within 4 hours** by a human agent with full access to the worker's trajectory, activity, and fraud score breakdown
- **Successful appeals are paid with a ₹50 inconvenience credit** added to the payout
- **Three successful appeals in 90 days resets the worker's fraud score baseline** — a pattern of successful appeals is evidence the model needs recalibration for that worker's zone, not evidence of fraud

The system is designed to be wrong occasionally and recover gracefully — not to be so conservative that honest workers stop trusting it.



### Defense Architecture Summary


Claim Event Received
        │
        ▼
Layer 1: GPS Trajectory Coherence (4 sub-checks)
        │ PASS / FLAG
        ▼
Layer 2: Order Activity Baseline Comparison
        │ PASS / FLAG
        ▼
Layer 3: Coordinated Ring Detection (zone-level statistical test)
        │ PASS / RING ALERT (batch hold)
        ▼
Layer 4: Income Inflation Guard (structural cap)
        │ APPLIED
        ▼
Layer 5: Velocity Limit Check
        │ PASS / HOLD FOR REVIEW
        ▼
Isolation Forest Composite Fraud Score
        │
        ├── Score < 0.50  → AUTO-APPROVE → Payout in < 30s
        ├── Score 0.50–0.75 → HUMAN REVIEW (2hr window)
        └── Score > 0.75  → AUTO-REJECT → SMS + Appeal opened


## 10. Team

 -> Githendra
 -> Mukunth
 -> Harshini Shree
 -> Prahalya
 -> Snathiya

## 11. Demo Video


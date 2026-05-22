# CivicSnap — Development & Architecture Document
## Technical Blueprint for Production Build

> **Purpose:** Everything an engineering team (or Claude Code) needs to build CivicSnap to production quality.
> **Audience:** Engineers, architects, DevOps, security reviewers.
> **For the business case, see** `idea.md`.
> **Version:** 1.0 — May 2026

---

## ⚠️ Reality Check Before You Start

The user asked for a "Meta-grade" production system buildable with Claude Code in **1–2 weeks**. As the technical critic you asked me to be, I must be brutally honest:

### What 1–2 weeks actually buys you

| Tier | Timeline | What You Get |
|---|---|---|
| **Functional MVP** | 1–2 weeks (you) | One agent flow, WhatsApp bot, one ward, manual workarounds for KYC/UPI |
| **Pilot-ready beta** | 6–8 weeks | All agents, real KYC, real UPI rewards, basic admin dashboard, 1 city load |
| **Production v1** | 4–6 months | Multi-tenant, security audited, DPDP compliant, hardened, on-call ready |
| **Meta-grade quality** | 18–24 months + team of 15+ | Massive scale, SRE, multi-region, formal QA, audit trails, fraud teams |

**Do not promise a city a Meta-grade system in 2 weeks. You will burn the relationship.**

What you *can* promise: A working pilot for **one ward, one issue type** that demonstrates the consensus + dispatch + rewards loop end-to-end. That alone is impressive and unprecedented for civic tech in India.

This document is structured so you can build the MVP first, then expand each section toward production over months. Every section flags what is "MVP scope" vs. "production scope."

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Tech Stack with Rationale](#2-tech-stack-with-rationale)
3. [Agent System (Google ADK)](#3-agent-system-google-adk)
4. [MCP Tool Integrations](#4-mcp-tool-integrations)
5. [WhatsApp Business API Layer](#5-whatsapp-business-api-layer)
6. [Data Privacy & DPDP Compliance](#6-data-privacy--dpdp-compliance)
7. [Security Architecture](#7-security-architecture)
8. [Database Schema](#8-database-schema)
9. [API Design](#9-api-design)
10. [Mobile App Architecture](#10-mobile-app-architecture)
11. [Government & Regulatory Compliance](#11-government--regulatory-compliance)
12. [Deployment & DevOps](#12-deployment--devops)
13. [Observability & Monitoring](#13-observability--monitoring)
14. [Two-Week MVP Sprint Plan](#14-two-week-mvp-sprint-plan)
15. [Production Hardening Checklist](#15-production-hardening-checklist)
16. [Cost Estimates](#16-cost-estimates)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│  USER LAYER                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────────┐  │
│  │ Citizen  │  │ Verifier │  │  Worker  │  │ Admin Web  │  │
│  │ WhatsApp │  │ WhatsApp │  │ WhatsApp │  │ Dashboard  │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬──────┘  │
└───────┼─────────────┼─────────────┼──────────────┼─────────┘
        │             │             │              │
        └─────────────┴─────────────┘              │
                      │                            │
        ┌─────────────▼──────────────┐             │
        │  WhatsApp Business API     │             │
        │  Cloud (Meta) Webhook      │             │
        └─────────────┬──────────────┘             │
                      │                            │
┌─────────────────────▼────────────────────────────▼─────────┐
│  API GATEWAY (FastAPI + Cloud Run)                         │
│  ▸ JWT auth ▸ Rate limits ▸ Request validation             │
└─────────────────────┬──────────────────────────────────────┘
                      │
┌─────────────────────▼──────────────────────────────────────┐
│  AGENT ORCHESTRATION LAYER (Google ADK)                    │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Coordinator Agent                                  │  │
│  │  ├── IntakeAgent          ├── ResolutionAgent       │  │
│  │  ├── ValidationAgent      ├── RewardsAgent          │  │
│  │  ├── GeoRouterAgent       ├── AnalyticsAgent        │  │
│  │  ├── VerifierAgent        └── EscalationAgent       │  │
│  │  └── DispatchAgent                                  │  │
│  └─────────────────────────────────────────────────────┘  │
└─────────────────────┬──────────────────────────────────────┘
                      │
┌─────────────────────▼──────────────────────────────────────┐
│  TOOL LAYER (MCP Servers)                                  │
│  ┌────────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐ │
│  │ WhatsApp   │ │  Google  │ │  Vision  │ │  Razorpay   │ │
│  │   MCP      │ │  Maps    │ │   API    │ │  UPI MCP    │ │
│  └────────────┘ └──────────┘ └──────────┘ └─────────────┘ │
│  ┌────────────┐ ┌──────────┐ ┌──────────┐                  │
│  │  PostGIS   │ │  Redis   │ │  S3/GCS  │                  │
│  │   MCP      │ │   MCP    │ │   MCP    │                  │
│  └────────────┘ └──────────┘ └──────────┘                  │
└─────────────────────┬──────────────────────────────────────┘
                      │
┌─────────────────────▼──────────────────────────────────────┐
│  DATA LAYER                                                │
│  ┌────────────────┐ ┌────────────┐ ┌──────────────────┐   │
│  │  PostgreSQL    │ │   Redis    │ │  Object Storage  │   │
│  │  + PostGIS     │ │  (queue +  │ │  (GCS/S3 in      │   │
│  │  (primary DB)  │ │   cache)   │ │   Mumbai region) │   │
│  └────────────────┘ └────────────┘ └──────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

**Critical insight:** WhatsApp is the *interaction* layer. Agents are the *orchestration* layer. MCP tools are the *integration* layer. The mobile native app exists only for: (a) live camera enforcement, (b) Aadhaar KYC at sign-up, (c) reward redemption.

---

## 2. Tech Stack with Rationale

| Layer | Choice | Why This and Not Alternatives |
|---|---|---|
| **Agent framework** | Google ADK + Gemini 2.5 Flash | Mature, free-tier generous, native MCP support, India data residency on Vertex AI. Alternative: Claude via Anthropic API (better reasoning, higher cost — pick if quality > cost for verification decisions) |
| **Backend** | Python 3.12 + FastAPI | Async-native, fits ADK ecosystem, fast for I/O-heavy agent workflows |
| **Primary DB** | PostgreSQL 16 + PostGIS | Geo-queries are core to dispatch. PostGIS is unmatched for radius/distance work |
| **Cache + queue** | Redis 7 | Voting sessions, rate limits, SLA timer broker for Celery |
| **Background jobs** | Celery 5 + Redis | SLA monitoring, batch reputation updates, analytics jobs |
| **Object storage** | Google Cloud Storage (Mumbai region) | DPDP requires India residency. GCS is fastest for GCP-deployed agents |
| **Mobile app** | React Native 0.74 + Expo | Single codebase, KYC + camera + redemption only. Don't build the WhatsApp flow here |
| **Admin web** | Next.js 14 + Tailwind + shadcn/ui | Standard, fast iteration, great for dashboards |
| **WhatsApp** | WhatsApp Business Cloud API (Meta) | Official, supports India business verification, programmatic templates |
| **KYC** | Digio / Karza / Signzy (pick one) | Pre-built Aadhaar/DigiLocker/PAN flows; saves 3 months of compliance work |
| **Payments** | Razorpay (RazorpayX for payouts) | Best India UPI payout reliability, RBI compliant |
| **Auth** | JWT + Aadhaar phone-binding | One Aadhaar → one account |
| **Maps** | Google Maps Platform | Best India coverage for routing, geocoding, places |
| **Vision AI** | Google Cloud Vision API + Gemini multimodal | For AI-gen detection + category validation |
| **Deploy** | Google Cloud Run + Vertex AI Agent Engine | Auto-scaling, region-locked to Mumbai, lower ops burden than k8s |
| **CI/CD** | GitHub Actions + Cloud Build | Standard, free tier sufficient |
| **Observability** | Google Cloud Logging + Sentry + Grafana Cloud | Logs, errors, metrics. Add Prometheus when scaling |
| **Secret management** | Google Secret Manager | Don't roll your own |

### Anti-patterns we are explicitly avoiding

- **Building our own WhatsApp wrapper** — use Meta's official Cloud API
- **Self-hosted Aadhaar KYC** — use a licensed AUA partner; saves 90+ days of UIDAI paperwork
- **Self-built UPI payout** — use Razorpay; PCI-DSS compliance is a year of work
- **Multi-region from day 1** — Mumbai only until 100K+ DAU
- **Kubernetes from day 1** — Cloud Run is enough until ~1M requests/day

---

## 3. Agent System (Google ADK)

### Installation
```bash
pip install google-adk
```

### Agent Hierarchy

```python
# Top-level orchestrator
coordinator = LlmAgent(
    name="civicsnap_coordinator",
    model="gemini-2.5-flash",
    instruction="""You coordinate civic issue reports from WhatsApp through
    validation, verifier consensus, worker dispatch, and resolution.
    Route each request to the correct specialist agent.
    Never make domain decisions yourself — always delegate.""",
    sub_agents=[
        intake_agent,
        validation_agent,
        geo_router_agent,
        verifier_dispatch_agent,
        consensus_agent,
        worker_dispatch_agent,
        sla_monitor_agent,
        resolution_agent,
        rewards_agent,
        analytics_agent,
        escalation_agent,
    ],
)
```

### Agent Specs (Each Detailed)

#### 3.1 IntakeAgent
- **Trigger:** WhatsApp inbound message containing photo + location
- **Tools:** `whatsapp_mcp.receive`, `exif_parser`, `s3_upload`, `postgres_insert`
- **Output:** `report_id` passed to ValidationAgent
- **Anti-pattern guard:** Refuses messages without GPS — prompts user to share location

#### 3.2 ValidationAgent
- **Trigger:** New `report_id`
- **Tools:** `vision_api.detect_ai_generated`, `vision_api.classify_content`, `postgis_query.find_duplicates`
- **Decisions:**
  - If AI-generated → reject + flag account
  - If duplicate within 100m → merge with existing report
  - If category mismatch → request clarification
  - Else → pass to GeoRouterAgent

#### 3.3 GeoRouterAgent
- **Trigger:** Validated report
- **Tools:** `postgis_query.nearby_verifiers`, `google_maps.travel_time`
- **Output:** List of 5–7 eligible verifier IDs
- **Selection rules:** Within 2km radius, randomly selected, no recent same-zone duty, active in last 7 days

#### 3.4 VerifierDispatchAgent
- **Trigger:** Verifier list received
- **Tools:** `whatsapp_mcp.send_template`, `redis.create_voting_session`
- **Behaviour:** Sends each verifier a blind voting WhatsApp message with photo + zone (NOT exact address). 10-minute window, then skip to next verifier.

#### 3.5 ConsensusAgent
- **Trigger:** Vote received OR voting window closes
- **Tools:** `postgres.tally_votes`
- **Logic:** Weighted majority at 60% threshold. If reached → DispatchAgent. If failed → DismissAgent.

#### 3.6 WorkerDispatchAgent
- **Trigger:** Consensus reached "genuine"
- **Tools:** `postgis_query.nearest_worker`, `whatsapp_mcp.send`, `celery.schedule_sla_check`
- **Output:** Worker notified with maps link + SLA deadline

#### 3.7 SLAMonitorAgent
- **Trigger:** Celery scheduled task at SLA deadline minus 30 min
- **Tools:** `postgres.check_status`, `whatsapp_mcp.send`, `escalation_chain`
- **Escalation:** Worker → Supervisor → Municipal Admin → Auto-flag

#### 3.8 ResolutionAgent
- **Trigger:** Worker uploads after-photo
- **Tools:** `exif_parser`, `postgis.compare_coords`, `whatsapp_mcp.send`
- **Validation:** After-photo GPS must be within 50m of original. Else reject.
- **Output:** Notify citizen, open 24h dispute window.

#### 3.9 RewardsAgent
- **Trigger:** Resolution confirmed
- **Tools:** `postgres.update_points`, `razorpay.payout`, `voucher_partner_api`, `whatsapp_mcp.send`
- **Logic:** Calculate points across all involved parties (reporter, verifiers, worker), credit ledger, trigger payout if threshold met.

#### 3.10 AnalyticsAgent
- **Trigger:** Monthly Celery cron
- **Tools:** `postgres.aggregate`, `compute_green_score`, `s3.publish_report`
- **Output:** Ward Green Score posted to public dashboard.

#### 3.11 EscalationAgent
- **Trigger:** SLA breach OR dispute filed
- **Tools:** `whatsapp_mcp.send`, `postgres.flag_for_review`, `email.notify_admin`
- **Behaviour:** Walks the escalation chain with timeouts at each level.

### Why ADK and not LangGraph / CrewAI / AutoGen?

- **ADK has native MCP support** — others bolt it on
- **A2A protocol** — agents can be deployed independently as microservices, talk over standard protocol
- **Vertex AI Agent Engine** — managed deployment with autoscaling, no infra work
- **Code-first, not YAML** — testable, version-controlled, debuggable
- **Apache 2.0 licensed** — no vendor lock-in even though Google built it

**Honest caveat:** If your verification quality matters more than cost, swap Gemini 2.5 Flash for Claude Sonnet 4.6 via the Anthropic API + Claude Agent SDK. ADK supports Claude through LiteLLM. Test both on real civic photos before committing.

---

## 4. MCP Tool Integrations

Each MCP server is an independent process that ADK agents can call as a tool. Here's the inventory:

| MCP Server | Purpose | Build vs Buy | Notes |
|---|---|---|---|
| **whatsapp-business-mcp** | Send/receive WhatsApp messages | Wrap Meta Cloud API yourself | Community versions exist but verify quality |
| **google-maps-mcp** | Geocoding, routing, places | Use existing community MCP | Mature, well-maintained |
| **postgis-mcp** | Geo-spatial DB queries | Build (thin wrapper) | Custom — needs your schema |
| **redis-mcp** | Cache + voting sessions | Use community MCP | Standard |
| **vision-api-mcp** | AI-gen detection, classification | Build (thin wrapper) | Wrap Google Cloud Vision |
| **razorpay-mcp** | UPI payouts, voucher purchase | Build | Wrap Razorpay REST API |
| **gcs-mcp** | Object storage for photos | Use community MCP | Standard |
| **kyc-mcp (Digio/Karza)** | Aadhaar/DigiLocker verification | Build (thin wrapper) | Provider-specific |
| **celery-mcp** | Schedule SLA timers | Build (thin wrapper) | Custom — needs your worker setup |

### MCP Server Anti-Patterns
- Don't put business logic in MCP servers — they're thin tool wrappers
- Each MCP server should have a single responsibility
- All MCP calls must have idempotency keys for retry safety
- All MCP servers must emit OpenTelemetry traces

---

## 5. WhatsApp Business API Layer

### Setup Requirements (read this before estimating time)

1. **Meta Business Account** — 1–3 days to set up
2. **WhatsApp Business API verification** — 5–15 business days (don't underestimate this)
3. **Display name approval** — 1–3 days per template
4. **Message template pre-approval** — 24–48 hours per template (every notification format must be pre-approved)
5. **Business phone number** — Indian number, dedicated for the platform

**This is the #1 thing that will delay your MVP. Start this paperwork before you write any code.**

### Message Templates (Pre-Approval Required)

You'll need at minimum these templates pre-approved by Meta:

```
1. report_received      — "We got your report. We'll update you within 30 min."
2. verifier_assignment  — "Please verify this report. Tap to view: {link}"
3. report_genuine       — "Your report is verified. Worker is on the way."
4. worker_assignment    — "New task: {location} | {category} | SLA: {time}"
5. worker_acknowledged  — "Task acknowledged. Navigate: {maps_link}"
6. resolution_done      — "Your report is resolved. Confirm: ✅ / Dispute: ❌"
7. reward_credited      — "₹{amount} credited to your wallet. View: {link}"
8. sla_breach_warning   — "Task overdue. Escalating to supervisor."
9. monthly_report       — "Your ward's Green Score: {score}/100 this month."
```

### Cost Model

WhatsApp Business API has **per-message pricing**:

| Conversation Type | Approximate Cost (India, 2025–2026) |
|---|---|
| Service conversation (user-initiated) | ₹0.30 |
| Utility template (transactional) | ₹0.115 |
| Authentication template | ₹0.125 |
| Marketing template | ₹0.78 |

**Cost projection per resolved report (back-of-envelope):**
- 1 receipt to citizen + 5 verifier notifications + 1 worker assignment + 1 acknowledgement + 1 resolution + 1 reward = **9 messages**
- 9 × ₹0.12 (utility) = **~₹1.10 per resolution**
- At 5,000 reports/month = **~₹5,500/month** in WhatsApp costs per pilot city
- This is recoverable from the SaaS subscription with margin

### Webhook Architecture

```python
@app.post("/webhooks/whatsapp")
async def whatsapp_webhook(request: Request):
    # 1. Verify signature with X-Hub-Signature-256 HMAC-SHA256
    # 2. Parse message type (text/image/location/interactive)
    # 3. Route to IntakeAgent (new report) or
    #    ConsensusAgent (verifier vote) or
    #    ResolutionAgent (worker after-photo)
    # 4. Acknowledge within 5 seconds (or Meta retries)
```

Webhook must be **idempotent** — Meta retries on timeout, you'll get duplicates.

---

## 6. Data Privacy & DPDP Compliance

### India's DPDP Act 2023 — What Actually Applies

The **Digital Personal Data Protection Act 2023** is the law. Key requirements for CivicSnap:

| Requirement | Our Implementation |
|---|---|
| **Lawful purpose** | Civic issue resolution — clear public interest |
| **Notice to user** | Onboarding flow shows full purpose, data shared, retention period |
| **Consent** | Explicit opt-in checkbox before KYC, separate consent for rewards (UPI) |
| **Data minimisation** | Collect only: phone, Aadhaar hash, GPS, photo. No name in user-facing layer |
| **Purpose limitation** | Photos used only for verification + resolution proof |
| **Storage limitation** | Reports archived after 12 months; rewards ledger kept for 7 years (tax law) |
| **Accuracy** | User can correct profile via WhatsApp self-service flow |
| **Security safeguards** | At-rest encryption (AES-256), in-transit TLS 1.3, hashed identifiers |
| **Breach notification** | 72-hour notice to Data Protection Board + affected users |
| **Data Principal rights** | Erasure, portability, grievance redressal — all flows must exist |
| **Children** | Anyone under 18 is a Child under DPDP — explicit verifiable parental consent required. **Our system blocks under-18 sign-up entirely** to avoid this. |
| **Significant Data Fiduciary** | If we cross the threshold (TBD by govt), we need a DPO. Plan for this at 1M+ users. |

### Anonymisation Architecture — Layer by Layer

```
┌────────────────────────────────────────────────┐
│ Public Layer (other users see)                 │
│ • Reporter ID: "A7F3K" (hashed)                │
│ • Approximate zone (not exact address)         │
│ • Issue category                               │
│ • Fuzzy time ("around 9 AM")                   │
└────────────────────────────────────────────────┘
                    ▲ ▲ ▲
                    │ │ │ data flowing UP only
┌────────────────────────────────────────────────┐
│ System Layer (DB, encrypted)                   │
│ • Hash mapping table (anonymous_id → user_id)  │
│ • Real phone (encrypted)                       │
│ • Aadhaar hash (SHA-256, never plain)          │
│ • Full GPS (PostGIS)                           │
│ • Full timestamp                               │
│ • All flows audit-logged                       │
└────────────────────────────────────────────────┘
                    ▲ ▲ ▲
┌────────────────────────────────────────────────┐
│ Audit Layer (separate DB, immutable, access    │
│ logged + alerted on any read)                  │
│ • Real identity unmasking events               │
│ • Only on legal/court request                  │
│ • Two-person rule: admin + DPO together        │
└────────────────────────────────────────────────┘
```

### Critical Privacy Rules (Non-Negotiable)

- **No photo containing recognisable faces of bystanders** — Vision API blurs faces before storage
- **No personal data in LLM prompts** — agents receive only anonymous IDs and category data
- **No data sent outside India** — Vertex AI + GCS Mumbai region only
- **All third parties signed under DPDP-compliant DPAs** — Meta WhatsApp, Razorpay, Digio, Google Cloud
- **User can delete their account** — within 30 days, all PII purged; only aggregated anonymous stats retained

---

## 7. Security Architecture

### Threat Model

| Threat | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Fake account farms | High | High | Aadhaar KYC + phone OTP + device fingerprinting + behavioural analysis |
| WhatsApp webhook spoofing | Medium | High | HMAC-SHA256 signature verification (Meta default), strict origin check |
| Stolen JWT | Low | High | Short-lived tokens (15 min), refresh rotation, device binding |
| SQL injection | Low | High | Parameterised queries via SQLAlchemy ORM only |
| Photo upload abuse (malware, illegal content) | Medium | Medium | Vision API content scan, virus scan, file type whitelist |
| Insider data access | Low | Critical | Two-person rule on PII unmask, full audit log, read alerts |
| DDoS on webhook | Medium | High | Cloud Armor + Cloud Run autoscaling + rate limits per IP |
| Prompt injection attacks on agents | High | Medium | All user content passed to agents goes through sanitisation + agent role isolation |
| UPI payout fraud | High | Critical | Daily cap, anomaly detection, manual review threshold, OTP confirm large payouts |

### Authentication Flow

```
1. User opens app → enters phone number
2. OTP sent via SMS (Truecaller SDK or MSG91)
3. After OTP verify → Aadhaar KYC via DigiLocker/Karza
4. Aadhaar number hashed (SHA-256 + salt) before storage
5. JWT issued (15 min access, 7-day refresh)
6. JWT bound to device fingerprint (cannot reuse on another device)
7. Phone re-verification required every 90 days
```

### Encryption

- **At rest:** AES-256 for DB columns containing PII; column-level encryption via pgcrypto
- **In transit:** TLS 1.3 enforced everywhere; HSTS headers
- **Photo URLs:** Signed URLs, 1-hour expiry, never publicly listed
- **Backups:** Encrypted with customer-managed keys (CMEK) in Google KMS

### Secrets Management
- Never in code, never in env files in production
- Google Secret Manager only
- Rotation policy: 90 days for service accounts, 30 days for API keys
- Cloud Build pulls secrets at deploy time, never bakes into containers

---

## 8. Database Schema

PostgreSQL 16 + PostGIS extension. Schema highlights:

```sql
-- Extensions
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Users (PII encrypted)
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    anonymous_id VARCHAR(10) UNIQUE NOT NULL,           -- public-facing
    phone_encrypted BYTEA NOT NULL,                     -- pgp_sym_encrypt
    phone_hash VARCHAR(64) UNIQUE NOT NULL,             -- for lookup
    aadhaar_hash VARCHAR(64) UNIQUE NOT NULL,           -- SHA-256 + salt
    role VARCHAR(20) NOT NULL CHECK (role IN
        ('citizen','verifier','worker','supervisor','admin','platform_admin')),
    home_zone_id UUID REFERENCES zones(id),
    reputation_score DECIMAL(3,2) DEFAULT 1.0 CHECK (reputation_score BETWEEN 0.0 AND 2.0),
    civic_points INT DEFAULT 0,
    reward_preference VARCHAR(30),                       -- upi/grocery/tax/etc
    kyc_status VARCHAR(20) DEFAULT 'pending',           -- pending/verified/failed
    device_fingerprint VARCHAR(128),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at TIMESTAMPTZ                              -- soft delete
);

CREATE INDEX idx_users_phone_hash ON users(phone_hash);
CREATE INDEX idx_users_anonymous_id ON users(anonymous_id);
CREATE INDEX idx_users_role_active ON users(role, is_active) WHERE deleted_at IS NULL;

-- Zones (wards / geographic regions)
CREATE TABLE zones (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    city_id UUID NOT NULL,
    ward_code VARCHAR(20),
    boundary GEOGRAPHY(POLYGON, 4326) NOT NULL,         -- ward boundary
    centroid GEOGRAPHY(POINT, 4326),
    population INT,
    municipality_id UUID REFERENCES municipalities(id)
);

CREATE INDEX idx_zones_boundary ON zones USING GIST(boundary);

-- Reports
CREATE TABLE reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reporter_anonymous_id VARCHAR(10) NOT NULL,
    reporter_user_id UUID NOT NULL REFERENCES users(id),
    category VARCHAR(30) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
        -- pending → validating → voting → dispatched → resolved → confirmed/disputed
    photo_url TEXT NOT NULL,                             -- signed URL
    after_photo_url TEXT,
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    location_accuracy_meters INT,
    zone_id UUID REFERENCES zones(id),
    exif_timestamp TIMESTAMPTZ,
    uploaded_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    sla_deadline TIMESTAMPTZ,
    voting_window_ends_at TIMESTAMPTZ,
    resolved_at TIMESTAMPTZ,
    confirmed_at TIMESTAMPTZ,
    worker_id UUID REFERENCES users(id),
    cluster_parent_id UUID REFERENCES reports(id),       -- for duplicates
    ai_generated_score DECIMAL(3,2),                     -- 0–1
    category_confidence DECIMAL(3,2),                    -- 0–1
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_reports_status ON reports(status);
CREATE INDEX idx_reports_location ON reports USING GIST(location);
CREATE INDEX idx_reports_zone_status ON reports(zone_id, status);
CREATE INDEX idx_reports_sla ON reports(sla_deadline) WHERE status = 'dispatched';

-- Votes
CREATE TABLE votes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    report_id UUID NOT NULL REFERENCES reports(id),
    verifier_id UUID NOT NULL REFERENCES users(id),
    vote VARCHAR(10) NOT NULL CHECK (vote IN ('genuine','fake','unsure')),
    weight DECIMAL(3,2) NOT NULL,                        -- snapshot of verifier reputation
    time_on_screen_seconds INT,                          -- anti-rubber-stamp
    voted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (report_id, verifier_id)
);

-- Points Ledger (append-only, immutable)
CREATE TABLE points_ledger (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    report_id UUID REFERENCES reports(id),
    action VARCHAR(50) NOT NULL,
    points_delta INT NOT NULL,
    balance_after INT NOT NULL,
    expires_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_points_user ON points_ledger(user_id, created_at DESC);

-- Rewards / Payouts
CREATE TABLE reward_redemptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    reward_type VARCHAR(30) NOT NULL,                    -- upi/voucher/tax_rebate
    points_spent INT NOT NULL,
    monetary_value DECIMAL(10,2),
    razorpay_payout_id VARCHAR(100),
    voucher_code TEXT,
    status VARCHAR(20) DEFAULT 'pending',                -- pending/issued/used/failed
    requested_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ
);

-- Audit log (immutable, separate DB ideally)
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    actor_id UUID,
    actor_role VARCHAR(20),
    action VARCHAR(50) NOT NULL,
    target_table VARCHAR(50),
    target_id UUID,
    ip_address INET,
    user_agent TEXT,
    metadata JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_actor ON audit_log(actor_id, created_at DESC);
CREATE INDEX idx_audit_action ON audit_log(action, created_at DESC);
```

### Why this schema works
- **Soft deletes** on users — DPDP allows 30-day grace period before hard delete
- **Immutable ledger** for points/rewards — no double-spend, audit safe
- **GIST indices** on geography — sub-millisecond radius queries
- **Status field as state machine** — enforced via app logic (consider pg_state_machine extension at scale)

### What's missing for production
- Partitioning of `reports` and `votes` tables (by month) at 1M+ rows
- Read replicas for analytics queries
- Connection pooling via PgBouncer
- Daily logical backups + PITR enabled

---

## 9. API Design

REST + JSON. OpenAPI 3.1 spec auto-generated from FastAPI. All routes under `/api/v1/`.

### Authentication
- Bearer JWT for all routes except `/auth/*` and `/webhooks/*`
- WhatsApp webhooks authenticated via HMAC signature
- Admin routes require `role=municipality_admin` or higher

### Endpoint Inventory

```
# Auth
POST   /auth/phone/request-otp
POST   /auth/phone/verify-otp
POST   /auth/kyc/aadhaar/initiate
POST   /auth/kyc/aadhaar/verify
POST   /auth/refresh
POST   /auth/logout
POST   /auth/account/delete

# Reports
POST   /reports                              # mostly via WhatsApp webhook
GET    /reports/:id
GET    /reports/me                           # my reports
PATCH  /reports/:id/confirm
PATCH  /reports/:id/dispute

# Verifier
GET    /verifier/queue
POST   /verifier/vote
GET    /verifier/history

# Worker
GET    /worker/assigned
POST   /worker/acknowledge
POST   /worker/resolve                       # uploads after-photo
GET    /worker/performance

# Rewards
GET    /rewards/balance
GET    /rewards/catalog
POST   /rewards/redeem
GET    /rewards/history

# Public
GET    /public/wards/:id/score
GET    /public/cities/:id/leaderboard
GET    /public/stats/national                # for press use

# Admin (municipality)
GET    /admin/reports                        # filter + paginate
GET    /admin/workers
GET    /admin/analytics/hotspots
POST   /admin/sla/config                     # configure SLA per category
GET    /admin/billing

# Platform admin
GET    /platform/tenants
POST   /platform/tenants
GET    /platform/audit-log

# Webhooks
POST   /webhooks/whatsapp
POST   /webhooks/razorpay
POST   /webhooks/digio-kyc
```

### Rate Limits

| Endpoint Class | Limit |
|---|---|
| Auth endpoints | 5/min per IP, 20/hour per phone |
| Report submission | 5/hour per user, 20/day per user |
| Verifier vote | 1 per report (enforced by unique constraint) |
| Public endpoints | 100/min per IP |
| Admin endpoints | 1000/min per token |

---

## 10. Mobile App Architecture

The mobile app is **deliberately minimal**. WhatsApp does the heavy lifting. The native app handles only what WhatsApp cannot:

### What's in the native app
- Onboarding: Phone OTP → Aadhaar KYC → Reward preference setup
- **Live camera capture** for reports (cannot use gallery — anti-fraud)
- Reward redemption: scratch cards, voucher view, redemption history
- Profile settings + privacy controls
- Push notifications (FCM)

### What's NOT in the native app
- Submitting a report after onboarding — that's WhatsApp
- Voting as a verifier — WhatsApp
- Worker task management — WhatsApp
- Browsing the leaderboard — WhatsApp interactive message

### Stack
- **React Native 0.74** with **Expo SDK 51**
- **expo-camera** — live capture only
- **expo-location** — GPS + accuracy
- **expo-secure-store** — JWT storage (Keychain on iOS, Keystore on Android)
- **react-native-mmkv** — fast local cache
- **react-native-reanimated 3** — scratch card animations
- **Sentry SDK** — crash reporting

### App Size Target
- < 30 MB install size — critical for low-end Android users
- Cold start < 2 seconds
- Works on Android 8+ (covers 95%+ of India)

### Offline Behaviour
- KYC: must be online
- Reward redemption: must be online
- Camera capture queue: photo + GPS captured offline, syncs when online

---

## 11. Government & Regulatory Compliance

### Required Approvals & Licences

| Requirement | Authority | Timeline | Cost |
|---|---|---|---|
| **Company incorporation** (Pvt Ltd) | MCA | 7–15 days | ₹10K–25K |
| **GST registration** | GST Council | 7 days | Free |
| **WhatsApp Business API verification** | Meta | 5–15 days | Free |
| **AUA/Sub-AUA for Aadhaar** | UIDAI (via partner like Digio/Karza) | Already done by partner | ₹5–25 per verification |
| **Payment Aggregator partnership** | Razorpay (RBI-licensed) | 1–2 weeks | Standard fees |
| **CERT-In empanelment** (recommended) | MeitY | 60–90 days | ₹50K–2L |
| **DPDP compliance audit** | Third-party auditor | 30–60 days | ₹2–5L |
| **ISO 27001** (optional, helps with govt deals) | Certifying body | 4–6 months | ₹3–8L |
| **STQC certification** (for some govt sales) | STQC India | 60–90 days | ₹2–5L |
| **Municipal procurement registration** | Each municipality | Varies | Free |

### Government Procurement Realities

To sell to municipalities you'll need:

- **GeM (Government e-Marketplace) listing** — mandatory for govt purchases
- **L1 pricing dynamics** — government usually picks lowest bidder; structure pricing tiers carefully
- **PSU empanelment** for state-level deals
- **Local presence** — some states require local office
- **Past performance criteria** — many tenders require 3+ years of existence (workaround: partner with established system integrator)

### Data Residency
- **Mandatory:** All personal data on Indian soil
- **GCS / AWS / Azure** all have Mumbai regions — use those exclusively
- **No transfers abroad** without explicit consent + DPDP-compliant SCC

---

## 12. Deployment & DevOps

### Production Architecture

```
                    ┌──────────────────┐
                    │   Cloudflare     │ (DDoS + WAF + CDN)
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  Cloud Load      │
                    │  Balancer (GCP)  │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ┌─────▼────┐   ┌─────▼────┐   ┌─────▼────┐
        │  Cloud   │   │  Cloud   │   │  Cloud   │
        │  Run     │   │  Run     │   │  Run     │
        │ (API x3) │   │ (Agents) │   │(Webhook) │
        └─────┬────┘   └─────┬────┘   └─────┬────┘
              │              │              │
              └──────────────┼──────────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ┌─────▼────┐   ┌─────▼────┐   ┌─────▼────┐
        │   Cloud  │   │ Memory-  │   │   GCS    │
        │   SQL    │   │  store   │   │  Bucket  │
        │(Postgres)│   │ (Redis)  │   │ (Photos) │
        └──────────┘   └──────────┘   └──────────┘
```

### Environments
- **dev** — every developer's local + shared dev cluster
- **staging** — full replica, sanitised data, internal QA
- **prod** — Mumbai region, isolated

### CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml (high level)
on:
  push:
    branches: [main, staging]

jobs:
  test:
    - lint (ruff)
    - typecheck (mypy)
    - unit tests (pytest)
    - integration tests
    - security scan (bandit + safety)
    - secret scan (gitleaks)

  build:
    - docker build
    - push to Artifact Registry
    - generate SBOM

  deploy_staging:
    if: branch == staging
    - cloud run deploy
    - run smoke tests
    - notify Slack

  deploy_prod:
    if: branch == main
    - require manual approval
    - cloud run deploy (10% canary)
    - monitor errors for 15 min
    - full rollout or auto-rollback
```

### Disaster Recovery
- **RPO (Recovery Point Objective):** 5 minutes
- **RTO (Recovery Time Objective):** 30 minutes
- Daily logical backups + PITR (point-in-time recovery) up to 7 days
- Quarterly DR drills
- Runbook in `/runbooks/` for each failure mode

---

## 13. Observability & Monitoring

### The Four Golden Signals (per service)
- **Latency** — p50, p95, p99
- **Traffic** — RPS, message volume
- **Errors** — 5xx rate, agent failure rate
- **Saturation** — CPU, memory, DB connections

### Stack
- **Logs** — Google Cloud Logging (structured JSON only)
- **Metrics** — Cloud Monitoring + Prometheus exporters
- **Traces** — OpenTelemetry → Cloud Trace
- **Errors** — Sentry (both backend + mobile)
- **Dashboards** — Grafana Cloud
- **Alerts** — PagerDuty for sev1/sev2, Slack for sev3

### Critical Alerts (page on-call)
- SLA breach rate > 5% in any city
- Webhook 5xx > 1% for 5 min
- Agent failure rate > 2% for 10 min
- Payout failure rate > 0.5% over 1 hour
- DB connection saturation > 80%
- Vision API error rate > 5%

### Civic-Specific Dashboards
- Reports per hour, per ward, per category
- Resolution funnel (submitted → verified → dispatched → resolved → confirmed)
- Verifier participation rate
- Worker SLA compliance heatmap
- Reward distribution by income segment (for fairness audits)

---

## 14. Two-Week MVP Sprint Plan

### Reality Check (Again)

A "2-week MVP" means: prove the end-to-end loop with one ward, one issue type, manual workarounds for KYC and UPI. This is **not** production. This is **not** Meta-grade. This is a working proof.

What you actually ship in 2 weeks:

### Day 0 (before coding starts — DO THIS FIRST)
- [ ] Register company OR use existing entity
- [ ] **Apply for WhatsApp Business API** (this is the long pole — start day 0)
- [ ] Sign up: Google Cloud + Razorpay test mode + Digio sandbox
- [ ] Get an Indian mobile number for the business
- [ ] Pick **one ward in one city** for pilot — informal MoU with that municipality
- [ ] Get sample verifiers + workers (10–20 people in WhatsApp group)

### Week 1 — Core Loop

**Day 1–2: Foundation**
- Project scaffold: FastAPI + ADK + Postgres + Redis
- Schema migrations for users, reports, votes, points_ledger
- Cloud Run + Cloud SQL provisioned in Mumbai region
- Repo + CI basics
- Stub WhatsApp webhook endpoint

**Day 3–4: Intake + Validation**
- WhatsApp webhook receiving photos
- IntakeAgent (ADK) extracts EXIF GPS + saves report
- ValidationAgent calls Vision API for AI-gen check
- Stores in DB, sends confirmation back on WhatsApp

**Day 5: Consensus Voting (manual fallback)**
- GeoRouterAgent selects 5 verifiers from manually pre-loaded list
- VerifierDispatchAgent sends WhatsApp template message with vote buttons (interactive list)
- Vote tally with simple 3-of-5 logic (no reputation weighting yet)

**Day 6–7: Dispatch**
- WorkerDispatchAgent finds worker via PostGIS nearest neighbour
- Sends task to worker on WhatsApp
- SLA timer in Celery (simple cron at deadline)
- Worker uploads after-photo via WhatsApp
- ResolutionAgent verifies GPS match
- Notifies citizen

### Week 2 — Rewards & Polish

**Day 8–9: Rewards (manual UPI)**
- Points ledger logic
- WhatsApp message with points balance
- Manual UPI payout button in admin panel (no Razorpay live yet — just record intent)
- Scratch card UI as WhatsApp interactive message

**Day 10–11: Admin dashboard (Next.js)**
- Login (admin-only)
- Live report list with status
- Manual override actions
- Basic stats: total reports, SLA compliance, top reporters

**Day 12: KYC stub**
- For MVP: pre-load citizen/verifier/worker phone numbers manually
- No real Aadhaar — just phone OTP via MSG91
- Document this as "MVP limitation"

**Day 13: Testing + bug fixes**
- End-to-end test with 5 real reports in pilot ward
- Fix every issue found
- Write runbooks for the 5 things most likely to break

**Day 14: Pilot launch**
- WhatsApp onboarding for 20–50 citizens in one ward
- Live monitoring dashboard
- On-call rota set up

### What MVP Explicitly Excludes
- Real Aadhaar KYC (use phone OTP only)
- Live UPI payouts (manual via admin)
- Reputation weighting on verifiers (uniform weight 1.0)
- Multi-tenancy (single city hardcoded)
- AI-gen detection (just log Vision API score, don't reject)
- Ward Green Score (calculate manually for now)
- Native mobile app (everything on WhatsApp + admin web)
- Voucher partners (only "points credited" message — no actual voucher)

### Day 15+ — Pilot Operations & Iteration
- Watch every report manually for first 100 resolutions
- Fix breakages in real time
- Collect verifier + worker feedback
- Iterate before adding more features

---

## 15. Production Hardening Checklist

For when you go from MVP to real production (months 2–6):

### Security
- [ ] Penetration test by CERT-In empanelled auditor
- [ ] All secrets in Secret Manager, none in env
- [ ] WAF rules tuned for civic-tech threat profile
- [ ] Bug bounty program live (HackerOne or local)
- [ ] PII access two-person rule enforced
- [ ] Encrypted backups tested with quarterly restore drills

### Compliance
- [ ] Full DPDP compliance audit completed
- [ ] Privacy policy + Terms of Service legally vetted
- [ ] DPA signed with every third party (Meta, Razorpay, Google, Digio)
- [ ] Data Principal rights portal live (access, correction, erasure)
- [ ] DPO appointed (if SDF threshold reached)
- [ ] Grievance officer published

### Reliability
- [ ] 99.9% uptime SLA in customer contracts
- [ ] Multi-AZ deployment within Mumbai region
- [ ] Read replicas for analytics
- [ ] Auto-scaling tested under 10x load
- [ ] Chaos engineering exercise done

### Operations
- [ ] On-call rota with PagerDuty
- [ ] Runbooks for top 20 incidents
- [ ] Quarterly DR drill
- [ ] Monthly security review
- [ ] Quarterly customer audit reports

### Quality
- [ ] >80% test coverage on backend
- [ ] >70% test coverage on frontend
- [ ] Lighthouse score >90 for admin dashboard
- [ ] Mobile app crash-free rate >99.5%
- [ ] p95 API latency < 500ms

### Fraud & Abuse
- [ ] Anomaly detection on reward payouts
- [ ] Behavioural fingerprinting on fake accounts
- [ ] Manual review queue for high-value redemptions
- [ ] Verifier collusion detection (graph analysis on co-voting patterns)

### Scale
- [ ] Database partitioning by month for reports/votes
- [ ] Redis cluster mode
- [ ] CDN caching of public read endpoints
- [ ] Message queue (Pub/Sub) for high-throughput event streams

---

## 16. Cost Estimates

### MVP Phase (1 city, 1 ward, ~500 reports/month)

| Item | Monthly Cost |
|---|---|
| Google Cloud (Cloud Run + Cloud SQL + GCS, Mumbai) | ₹8,000–15,000 |
| WhatsApp Business API (500 reports × 9 messages × ₹0.12) | ₹540 |
| Razorpay payouts (₹5,000 in rewards) | ₹50 (1% MDR) |
| Vision API (500 photos × 2 calls) | ₹500 |
| Sentry, Grafana Cloud, etc. | ₹2,000 |
| Domain + SSL | ₹100 |
| **Total MVP infra** | **~₹15,000–20,000/month** |

### Pilot Phase (1 city, 5–10 wards, ~5,000 reports/month)

| Item | Monthly Cost |
|---|---|
| Google Cloud | ₹40,000–80,000 |
| WhatsApp Business API | ₹5,500 |
| Razorpay payouts (₹50,000 in rewards) | ₹500 |
| Vision API | ₹5,000 |
| KYC (Digio, 200 new users) | ₹3,000 |
| Observability | ₹8,000 |
| **Total pilot infra** | **~₹60,000–1,00,000/month** |

### Production Phase (10 cities, 50,000 reports/month)

| Item | Monthly Cost |
|---|---|
| Google Cloud | ₹4–6 lakh |
| WhatsApp | ₹55,000 |
| Razorpay payouts (₹5L rewards) | ₹5,000 |
| Vision API | ₹50,000 |
| KYC | ₹30,000 |
| Observability + security tooling | ₹50,000 |
| **Total production infra** | **~₹6–8 lakh/month** |

Revenue at this stage (10 cities × ~₹1.5L/month) = **₹15L/month**, so platform is sustainably positive.

---

## Final Honest Critique — Read This Before You Start

As your critic, here's what I think you most need to hear:

**1. The 2-week timeline is for the proof-of-concept, not the pilot.**
Tell the municipality you'll show them a working demo in 2 weeks, ask for a 60-day pilot window to harden it for real use.

**2. WhatsApp Business API approval is your critical path.**
Start that paperwork on day 0. Everything else can be parallelised. This one cannot.

**3. Don't try to be Meta on day 1. Try to be reliable on day 1.**
Meta-grade is a 5-year journey. What earns trust on day 1 is: zero downtime in the pilot ward, every report resolved within SLA, every reward paid out as promised. Do those three things flawlessly and you'll get the second municipality without selling.

**4. The biggest technical risk is prompt injection on agents.**
Citizens can write anything in WhatsApp messages. An attacker could craft messages designed to manipulate the IntakeAgent. Sanitise all user input before it enters any LLM context. Use Gemini's safety filters. Don't let agents auto-execute payouts or sensitive actions without hard validation gates.

**5. The biggest non-technical risk is municipal politics.**
The moment your platform exposes a poorly-performing ward councillor, expect pushback. Your data must be unimpeachable. Every claim must be auditable. The Ward Green Score formula must be public and reproducible.

**6. Pick ONE city for pilot. Not three. Not five. ONE.**
The depth of learning in one city for 90 days will teach you 10x more than skin-deep deployment in five cities. The first 1,000 resolved issues teach you the entire product. Don't dilute that learning by going wide too early.

**7. Hire a security engineer before you hit 1,000 users.**
This is non-negotiable. You're handling Aadhaar hashes, geolocation, photos of public spaces, and UPI payouts. You cannot patch security on after the fact — it has to be in the foundation. Either hire someone or get a fractional CISO from day 30.

**8. Your reputation is your only moat.**
Anyone can build the technology. What no one else has is the trust of one municipality + 50,000 citizens who used your system and got paid. Guard that with everything.

---

*Ready to build. Open this with Claude Code and start with Day 1 of the sprint plan. Reach back here every time you make an architectural choice — most of them are already answered above.*

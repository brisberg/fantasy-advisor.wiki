# High-Level Architecture Design

## System Architecture Overview

The Fantasy Sports AI Agent operates on **three concentric rings**, each running on different cadences:

1. **Data Ring** — Continuous ingestion, normalization, and storage
2. **Intelligence Ring** — Periodic reasoning and decision-making
3. **Action Ring** — Near-real-time UI interactions and lineup changes

---

## Technology Stack

### Frontend
Frontend Webapp for viewing current league status, reports and evaulations, performing manual actions, and human review steps.

See **[Frontend.md](Frontend.md)** for frontend technology and design decisions.

### Backend & Orchestration
**Firebase** with selective use:
- **Firestore**: Real-time operational data (rosters, matchups, player status)
- **Cloud Functions**: Lightweight scheduled triggers and webhook receivers
- **Secret Manager**: OAuth token storage (encrypted)

**Python service on Cloud Run** for heavy computation:
- Projection aggregation across multiple sources
- LLM-based reasoning and decision-making
- Stateless architecture (scales to zero)
- Rich data science ecosystem (pandas, scikit-learn)

See **[Backend.md](Backend.md)** for detailed design decisions.

### Data Layer - Two-Tier Storage Model

**Firestore (Operational, Real-Time)**

**BigQuery (Analytical, Historical)**

Firestore handles real-time UI updates. BigQuery is purpose-built for retrospective analysis (trade evaluation, waiver ROI, positional strength).

See **[Data-Storage.md](Data-Storage.md)** for detailed schema.

---

## Intelligence Layer - The Core Pattern

The system uses an **agentic loop with human review gate**:

```
[Scheduled Trigger (Cloud Function)]
         ↓
[Ingest Current State] ← Yahoo/Sleeper API
         ↓
[Aggregate Projections] ← Fantasydata + other sources
         ↓
[Reasoning Engine (LLM via Claude API)]
         ↓
[Proposed Actions] → Firestore queue (status: "pending_review")
         ↓
    [DECISION POINT]
         ↙         ↘
[Manual Review]   [Auto-Execute]
   (UI Gate)      (if confident)
         ↓             ↓
    [Execute via Fantasy API]
```

See **[Intelligence-Layer.md](Intelligence-Layer.md)** for detailed design and schema schema.

---

## Project Structure

```
/fantasy-agent
  /packages
    /web           ← SvelteKit frontend + reporting dashboard
    /core          ← Shared types, schemas (TypeScript)
    /functions     ← Firebase Cloud Functions (scheduled jobs)
    /agent         ← Python service on Cloud Run (reasoning, projections)
  /infra           ← Terraform or Firebase config
  /wiki            ← Design and architecture documentation
```

Use a monorepo (Turborepo or pnpm workspaces) for shared types across frontend and backend.

---

## Data Flow Summary

**Ingestion Path:**
```
Yahoo/Sleeper API → Cloud Function → Normalize → Firestore + BigQuery
```

**Reasoning Path:**
```
Firestore snapshot → Cloud Run (Python) → LLM (Claude API) → Proposed actions → Firestore queue
```

**Action Path:**
```
Firestore queue → (Human review or confidence gate) → Cloud Function → Fantasy API
```

**Analysis Path:**
```
BigQuery → Analytical queries → SvelteKit dashboard
```
# Backend Architecture & Orchestration

The backend is split into two distinct layers: **orchestration and ingestion** (Firebase), and **heavy computation** (Python on Cloud Run).

---

## Firebase: Orchestration & Real-Time State

Firebase serves as the operational backbone, handling scheduled ingestion, real-time data storage, and lightweight business logic.

### Firestore - Operational Database

Stores real-time league state and pending actions. Schema organized by league:

```
/leagues/{leagueId}/
  ├── metadata/
  │   ├── name
  │   ├── platform (yahoo|sleeper)
  │   ├── season
  │   └── lastSyncedAt
  ├── rosters/{teamId}/
  │   ├── owner
  │   ├── players[]
  │   └── lineupLockedAt
  ├── matchups/{weekNumber}/
  │   ├── matchupId
  │   ├── team1Id
  │   ├── team2Id
  │   ├── projectedScore1
  │   ├── projectedScore2
  │   └── actualScore (null until complete)
  ├── players/{playerId}/
  │   ├── name
  │   ├── position
  │   ├── team
  │   ├── status (active|injured|suspended|bye)
  │   ├── byeWeek
  │   └── lastUpdatedAt
  └── recommendations/{recommendationId}/
      ├── status (pending_review|approved|rejected|executed)
      ├── proposedAction
      ├── reasoning
      ├── confidence
      ├── createdAt
      ├── executedAt
      └── result
```

### Cloud Functions - Scheduled Triggers

Lightweight Node.js functions handle orchestration and lightweight tasks:

**Ingestion Trigger** (runs hourly)
- Polls Yahoo/Sleeper APIs for roster/matchup changes
- Triggers projection pipeline via Cloud Tasks
- Updates real-time player status

**Recommendation Executor** (runs during valid lineup windows)
- Picks up approved recommendations from Firestore queue
- Executes via Fantasy API
- Records execution result and status

**Data Sync** (runs daily post-games)
- Pulls final game results and player stats
- Updates BigQuery snapshots
- Computes historical accuracy metrics

### Secret Manager

Stores encrypted credentials:
- Yahoo OAuth tokens (with refresh token rotation)
- Sleeper API keys (if needed)
- External API credentials (Fantasydata, FantasyPros)

**Token Lifecycle:**
- OAuth tokens stored encrypted with TTL
- Refresh tokens auto-rotated before expiry
- Failed refresh triggers alert and manual intervention

---

## Cloud Run: Heavy Computation

A stateless Python service for multi-second operations that don't fit Firebase's constraints.

### Why Python + Cloud Run?

| Factor | Cloud Functions | Cloud Run |
|--------|-----------------|-----------|
| **Timeout** | 9 minutes | 60 minutes (configurable) |
| **Cold start** | ~100ms | ~1-2s |
| **Libraries** | Node.js only | Python + full data ecosystem |
| **Cost** | Per-invocation | Per-second (scales to $0) |

For projection aggregation + LLM reasoning, Cloud Run is worth the extra complexity.

### Service Architecture

```
POST /analyze-roster
  ├── Input: current roster, projections, matchup
  ├── Step 1: Aggregate projections from cache + API
  ├── Step 2: Call Claude API with structured context
  ├── Step 3: Generate recommendations with reasoning
  └── Output: recommendation objects → Firestore queue

POST /backfill-projections
  ├── Input: week, player list
  ├── Step 1: Poll Fantasydata, FantasyPros, Sleeper in parallel
  ├── Step 2: Normalize to common schema
  ├── Step 3: Store snapshots in BigQuery
  └── Output: success/failure status

GET /health
  └── Liveness check for Cloud Run health probes
```

### Dependencies

- `google-cloud-firestore` — Read rosters, write recommendations
- `google-cloud-bigquery` — Store projection snapshots
- `pandas` — Data normalization and aggregation
- `anthropic` — Claude API client for reasoning
- `requests` — HTTP calls to projection APIs

### Environment Variables

```
FIRESTORE_PROJECT_ID=fantasy-advisor
BIGQUERY_DATASET=projections
CLAUDE_API_KEY=sk-...
FANTASYDATA_API_KEY=...
DEPLOYMENT_ENV=production
LOG_LEVEL=INFO
```

---

## API Integration Points

### Yahoo Fantasy Sports API

**Authentication:** OAuth 2.0 with 3-legged flow
- User authorizes via Yahoo login
- Token stored encrypted in Secret Manager
- Auto-refresh 15 minutes before expiry

**Key Endpoints:**
- `GET /users/{user_id}/leagues` — List leagues
- `GET /leagues/{league_id}/teams` — Team rosters
- `GET /leagues/{league_id}/scoreboard` — Matchups
- `PUT /teams/{team_id}/coverage_type` — Change lineup (requires valid window)

**Rate Limit:** 400 requests/hour per app

### Sleeper API

**Authentication:** None (public reads) or API key (private leagues)

**Key Endpoints:**
- `GET /league/{league_id}` — League metadata
- `GET /league/{league_id}/rosters` — All rosters
- `GET /league/{league_id}/matchups/{week}` — Matchups
- `POST /leagues/{league_id}/transactions` — Execute trades/waiver moves

**Rate Limit:** Burst limit with backoff

### Projection Sources

**Fantasydata.com**
- API key auth
- Endpoint: `/nfl/v3/json/PlayerProjectionsByWeek/{week}`
- Updates: Daily around 5pm ET

**FantasyPros**
- API key auth
- Endpoint: `/consensus-rankings/` (via RSS/JSON)
- Updates: Multiple times daily

**Sleeper Native**
- No auth needed
- Embedded in league metadata responses
- Updates: Nightly

---

## Error Handling & Resilience

### Retry Strategy

- **Transient errors** (timeout, 5xx): exponential backoff, max 5 retries
- **Auth errors** (401, 403): attempt token refresh once, then alert
- **Rate limit** (429): queue task for exponential backoff
- **Data errors** (400, invalid schema): log and skip, don't retry

### Failure Modes

- **Fantasy API down:** Serve cached data from Firestore, alert user
- **Projection service timeout:** Use last known snapshot, flag confidence as low
- **LLM API rate limit:** Queue recommendation for retry, notify user
- **Ingestion failure:** Continue with stale data, increment error counter, alert after 3 consecutive failures

---

## Monitoring & Logging

Key metrics to track:
- API call latency (by endpoint and source)
- Error rates (by error type)
- Recommendation quality (accuracy, user approval rate)
- Cloud Run cold start frequency and duration
- BigQuery query costs

Logs sent to Cloud Logging, queryable and alertable.

---

## Security Considerations

- All external API calls use TLS 1.2+
- OAuth tokens stored encrypted at rest
- Secret Manager used exclusively for credentials
- Cloud Run service configured with minimal IAM permissions
- Firestore security rules restrict to authenticated users only
- BigQuery datasets not readable from frontend (analysis via Cloud Functions)
- All external data validated before Firestore write

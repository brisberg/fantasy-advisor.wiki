# Backend Architecture & Orchestration

The backend is split into two independent rings: **data harvesting** (read-only, scheduled) and **execution** (write operations, event-driven). Both are orchestrated via Firebase with heavy computation delegated to Cloud Run.

---

## Data Harvesting Ring

Scheduled, read-only operations that pull league state and projections, then store them for analysis.

### 1. Yahoo/Sleeper API Reads

**Ingestion Trigger** (Cloud Function, runs hourly)

Polls league-specific state and updates Firestore operational database.

| Endpoint | Purpose | Frequency | Storage |
|----------|---------|-----------|---------|
| Yahoo: `GET /users/{user_id}/leagues` | List accessible leagues | Hourly | Firestore `metadata/` |
| Yahoo: `GET /leagues/{league_id}/teams` | Rosters and current lineups | Hourly | Firestore `rosters/` |
| Yahoo: `GET /leagues/{league_id}/scoreboard` | Live matchup state | Hourly | Firestore `matchups/` |
| Sleeper: `GET /league/{league_id}` | League metadata | Hourly | Firestore `metadata/` |
| Sleeper: `GET /league/{league_id}/rosters` | All team rosters | Hourly | Firestore `rosters/` |
| Sleeper: `GET /league/{league_id}/matchups/{week}` | Matchup details | Hourly | Firestore `matchups/` |

**Constraints:**
- Yahoo: 400 requests/hour per app (shared across all users)
- Sleeper: Burst limit with exponential backoff
- Player status (injuries, bye weeks) updated on each poll

**Result:** Firestore contains fresh operational state for the frontend to display and for recommendations to analyze.

**Data Sync** (Cloud Function, runs daily post-game window)

Pulls final results after games complete and snapshots them for historical analysis.

| Endpoint | Purpose | Storage |
|----------|---------|---------|
| Yahoo/Sleeper roster + scores | Final player performance | BigQuery `player_stats` |
| Yahoo/Sleeper league results | Final matchup outcomes | BigQuery `matchup_results` |

**Result:** BigQuery contains immutable historical records; used to compute recommendation accuracy over time.

---

### 2. Projection Data Source Reads

**Projection Backfill** (Cloud Run, runs nightly ~6pm ET)

Aggregates consensus projections from multiple sources and normalizes to common schema.

| Source | Auth | Endpoint | Frequency | Format |
|--------|------|----------|-----------|--------|
| Fantasydata | API key | `GET /nfl/v3/json/PlayerProjectionsByWeek/{week}` | Nightly ~5pm ET | JSON (individual projections) |
| FantasyPros | API key | `GET /consensus-rankings/` | 2-3x daily | RSS/JSON (consensus) |
| Sleeper | None | Embedded in `GET /league/{league_id}` | Hourly (via ingestion trigger) | JSON (league-specific) |

**Processing** (Cloud Run service):
1. Poll all three sources in parallel
2. Normalize columns: player ID, week, position, projected points
3. Compute aggregate confidence (multi-source agreement)
4. Store timestamped snapshot in BigQuery `projection_snapshots`

**Storage:**
- **BigQuery `projection_snapshots`**: One row per player-week-source combination with timestamp
  - Used for: Recommendation context, historical accuracy analysis
  - Retention: Full season + 1 year archive

**Result:** Cloud Run returns aggregated projections to Firestore cache for fast access during recommendation analysis; BigQuery stores full history for validation.

---

## Execution Ring

Event-driven operations that write changes back to Yahoo/Sleeper and query Claude for recommendation reasoning.

### 1. Writes to Yahoo/Sleeper

**Recommendation Executor** (Cloud Function, triggered by user approval)

Executes approved trades, waiver claims, and lineup changes during valid windows.

| Action | Endpoint | Window | Error Handling |
|--------|----------|--------|----------------|
| Lineup change | Yahoo: `PUT /teams/{team_id}/coverage_type` | Tue–Thu before 1pm ET | Validate window; fail if locked |
| Lineup change | Sleeper: `POST /leagues/{league_id}/transactions` | Custom per league | Validate window; fail if locked |
| Trade/waiver | Yahoo: `POST /transactions/` | Off-season rules | Validate eligibility; queue if invalid |
| Trade/waiver | Sleeper: `POST /leagues/{league_id}/transactions` | Off-season rules | Validate eligibility; queue if invalid |

**Execution Flow:**
1. User approves recommendation from Firestore queue (`recommendations/{recommendationId}`)
2. Validate lineup window and eligibility
3. Execute API call with retry logic (transient errors: 5 retries, exponential backoff)
4. Record result in Firestore: `executedAt`, `status`, `result`
5. Notify user of success/failure

**Storage:** Firestore `recommendations/` tracks execution state:
- `status`: pending_review → approved → executed (or rejected)
- `executedAt`: timestamp when change took effect
- `result`: API response or error message

---

### 2. Claude API Queries

**Recommendation Generator** (Cloud Run, triggered by scheduler or on-demand)

Analyzes roster state + projections and generates recommendations via Claude.

**Endpoint:** `POST /analyze-roster`

**Input:**
- Current roster (from Firestore `rosters/`)
- Projections (aggregated from BigQuery, cached in Firestore)
- Matchup context (from Firestore `matchups/`)
- Historical accuracy (optional, from BigQuery)

**API Call:**
```
POST https://api.anthropic.com/v1/messages
  {
    "model": "claude-opus-5",
    "messages": [{
      "role": "user",
      "content": "Analyze roster and recommend lineup/trades:\n{roster}\n{projections}\n{matchup}"
    }]
  }
```

**Processing:**
1. Call Claude with structured context (roster + projections + matchup)
2. Parse response for recommended actions and reasoning
3. Store reasoning + recommendation in Firestore queue for user review
4. Fail gracefully: if Claude times out or rate-limits, use last known recommendation

**Storage:** Firestore `recommendations/`:
- `proposedAction`: What to change (e.g., "Bench Player A, start Player B")
- `reasoning`: Claude's full explanation
- `confidence`: 0–100 based on projection agreement
- `createdAt`: When recommendation generated

**Rate Limiting:**
- Claude API: Queued if hitting rate limit; retry after backoff
- Backfill: ~30 recommendations per night (one per league per schedule)

---

## Data Storage Tiers

### Firestore (Operational, Real-Time)

Hot data for current league state and recommendations. Full schema:

```
/leagues/{leagueId}/
  ├── metadata/
  │   ├── name, platform (yahoo|sleeper), season, lastSyncedAt
  ├── rosters/{teamId}/
  │   ├── owner, players[], lineupLockedAt
  ├── matchups/{weekNumber}/
  │   ├── matchupId, team1Id, team2Id, projectedScore1, projectedScore2, actualScore
  ├── players/{playerId}/
  │   ├── name, position, team, status (active|injured|bye), byeWeek, lastUpdatedAt
  └── recommendations/{recommendationId}/
      ├── status (pending_review|approved|rejected|executed)
      ├── proposedAction, reasoning, confidence, createdAt, executedAt, result
```

**Retention:** Current season + 4 weeks into next season

### BigQuery (Historical, Immutable)

Archive for projections and results. Used for accuracy analysis and model evaluation.

| Table | Rows | Updated | Used For |
|-------|------|---------|----------|
| `projection_snapshots` | 1000s per week | Nightly | Recommendation context, accuracy validation |
| `player_stats` | 1000s per week | Daily post-game | Historical performance, model calibration |
| `matchup_results` | 100s per week | Daily post-game | Win prediction accuracy, recommendation quality |
| `recommendation_log` | 100s per season | Per execution | User approval rate, recommendation ROI |

**Retention:** Full season + 3 years for model training

### Secret Manager

Encrypted credentials with automatic rotation.

| Credential | Rotation | Stored |
|------------|----------|--------|
| Yahoo OAuth tokens | 15 min before expiry | Secret Manager |
| Sleeper API keys | Manual (if used) | Secret Manager |
| Fantasydata API key | Manual | Secret Manager |
| FantasyPros API key | Manual | Secret Manager |
| Claude API key | Manual | Secret Manager |

---

## Service Deployment

### Cloud Functions (Node.js)

Lightweight orchestration and scheduled triggers. Auto-scales.

**Ingestion Trigger** (hourly schedule)
- Polls Yahoo/Sleeper APIs
- Queries projections from BigQuery cache
- Updates Firestore operational state
- Timeout: 540s (9 minutes)

**Recommendation Executor** (event-driven on Firestore write)
- Picks up approved recommendations
- Calls Fantasy API
- Records result
- Timeout: 300s (5 minutes)

**Data Sync** (daily post-game schedule)
- Pulls results from Fantasy API
- Archives to BigQuery
- Timeout: 540s (9 minutes)

### Cloud Run (Python)

Stateless service for heavy computation. Scales to zero when idle.

**Endpoints:**

- `POST /analyze-roster` — Generate recommendations
  - Aggregates projections from BigQuery
  - Calls Claude API
  - Writes recommendations to Firestore
  - Timeout: 300s

- `POST /backfill-projections` — Aggregate projection sources
  - Polls Fantasydata, FantasyPros, Sleeper in parallel
  - Normalizes and deduplicates
  - Stores snapshots in BigQuery
  - Timeout: 300s

- `GET /health` — Liveness probe for Cloud Run

**Dependencies:**

```
google-cloud-firestore    # Read rosters, write recommendations
google-cloud-bigquery     # Query/write projection snapshots
anthropic                 # Claude API client
pandas                    # Data normalization
requests                  # HTTP to projection APIs
```

**Environment:**
```
FIRESTORE_PROJECT_ID=fantasy-advisor
BIGQUERY_DATASET=projections
CLAUDE_API_KEY=sk-...
FANTASYDATA_API_KEY=...
FANTASYPROAPI_KEY=...
DEPLOYMENT_ENV=production
LOG_LEVEL=INFO
```

---

## Error Handling & Resilience

### Data Harvesting Ring

| Failure | Strategy |
|---------|----------|
| Fantasy API unavailable | Serve cached data from Firestore; alert on 3 consecutive failures |
| Projection API timeout | Use last known BigQuery snapshot; flag confidence as "low" |
| Auth token expired | Auto-refresh via Secret Manager; alert if refresh fails |
| Rate limit (429) | Queue task for exponential backoff; resume after window |
| Invalid data (400) | Log and skip; do not retry (likely permanent schema error) |

### Execution Ring

| Failure | Strategy |
|---------|----------|
| Lineup window closed | Reject recommendation; notify user of next valid window |
| Trade validation fails | Queue for manual review; alert user |
| Claude API rate limit | Queue recommendation for retry; notify user of delay |
| Execution (write) fails | Transient: 5 retries with exponential backoff; Permanent: alert user |

---

## Monitoring & Logging

### Key Metrics

**Harvesting:**
- Ingestion latency (per API endpoint)
- Ingestion error rate (by error type)
- Projection source agreement (variance between Fantasydata, FantasyPros, Sleeper)

**Execution:**
- Recommendation approval rate (user acceptance % of generated recs)
- Recommendation ROI (winnings impact vs. no recommendation)
- Execution latency (approval → change applied)

**Infrastructure:**
- Cloud Run cold start frequency and duration
- BigQuery query cost per week
- Firestore read/write throughput

All logs go to Cloud Logging, searchable and alertable.

---

## Security Considerations

- All external API calls use TLS 1.2+
- OAuth tokens stored encrypted at rest in Secret Manager
- Cloud Run service configured with minimal IAM permissions
- Firestore security rules restrict all access to authenticated users only
- BigQuery datasets not readable from frontend (queries only via Cloud Functions)
- Recommendation data in Firestore is user-scoped (users see only their leagues)
- All incoming data validated and sanitized before Firestore write
- BigQuery audit logs track all data access

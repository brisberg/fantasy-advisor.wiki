# Intelligence Layer & Reasoning

The intelligence layer combines projection aggregation, LLM-based reasoning, and human oversight to generate and execute roster recommendations.

---

## Agentic Loop Pattern

The system operates as an autonomous agent with a human review gate:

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

**Execution Frequency:**
- Check for recommendations during valid lineup window (varies by sport/league)
- Retry failed executions with exponential backoff
- Archive completed recommendations daily

---

## LLM as Reasoning Engine

### Why Claude API?

Roster optimization decisions involve fuzzy, multi-factor tradeoffs:
- Injury risk vs. upside potential
- Schedule strength vs. recent performance
- Bye week conflicts vs. depth
- Bench depth vs. upside plays

Claude handles this nuance better than rule-based systems. It also:
- Processes complex structured context naturally
- Generates human-readable reasoning
- Provides confidence scores suitable for auto-execution gates
- Learns from feedback via fine-tuning (future enhancement)

### Input Context

The LLM receives structured data before generating recommendations:

```typescript
interface RosterAnalysisInput {
  league: {
    id: string;
    name: string;
    platform: 'yahoo' | 'sleeper';
    season: number;
    week: number;
    scoringFormat: 'ppr' | 'half-ppr' | 'standard';
  };
  
  currentRoster: {
    teamId: string;
    owner: string;
    startingLineup: Player[];
    bench: Player[];
    injuries: InjuryUpdate[];
    lineupLockedAt?: Date;
  };
  
  projections: PlayerProjection[];  // latest snapshot from all sources
  
  matchup: {
    opponent: string;
    projectedScore: number;
    historicalH2H: number;  // head-to-head record
  };
  
  standings: {
    position: number;
    wins: number;
    losses: number;
    pointsFor: number;
    pointsAgainst: number;
  };
  
  playerHistory?: {
    recentGames: GameLog[];
    projectionAccuracy: SourceAccuracy[];
  };
}

interface Player {
  id: string;
  name: string;
  position: string;
  nflTeam: string;
  status: 'active' | 'injured' | 'suspended' | 'bye';
  byeWeek: number;
}
```

### Output Recommendations

```typescript
interface RecommendationSet {
  recommendations: Recommendation[];
  overallConfidence: number;  // 0-1 scale
  reasoning: string;  // high-level summary for user
  generatedAt: Timestamp;
}

interface Recommendation {
  action: 'start' | 'bench' | 'swap' | 'pickup' | 'trade';
  players: {
    add?: Player;
    remove?: Player;
  };
  reasoning: string;  // why this change helps
  expectedPointGain: number;  // delta vs current lineup
  confidence: number;  // 0-1, suitability for auto-exec
  risks: string[];  // "player injured this week", "lineup locked", etc.
}
```

### Prompt Strategy

Keep the LLM prompt **minimal and data-driven** rather than elaborate:
- Provide structured context (projections, standings, matchup)
- Ask for ranked recommendations with confidence
- Include a few constraints (lineup lock windows, bye weeks)
- Request reasoning for explainability

Example:
```
You are a fantasy sports analyst. Analyze the current roster and projections.
Generate 2-3 lineup changes that maximize expected points for this matchup.

Current Lineup: [JSON]
Projections: [JSON]
Matchup: [JSON]
Standings: [JSON]

For each recommendation, explain why it's optimal and rate your confidence (0-1).
```

---

## Projection Aggregation

### Multi-Source Strategy

Pull from multiple sources and store historical snapshots. This enables:
- Robust consensus (no single source dominance)
- Accuracy tracking and weighting over time
- Fallback if a source is down

**Supported sources:**
- **Fantasydata.com** — Programmatic API, daily updates
- **Sleeper projections** — Native API if using Sleeper
- **FantasyPros consensus** — Aggregates expert consensus
- **ESPN / NFL.com** — Free fallback (scraping or RSS)

### Projection Schema

```typescript
interface PlayerProjection {
  playerId: string;
  externalIds: Map<string, string>;  // {source -> external_id}
  week: number;
  projectedPoints: number;
  confidence: number;  // stddev across sources, or source weight
  source: string;     // fantasydata, sleeper, fantasypros, espn
  capturedAt: Timestamp;
  metadata?: {
    weather?: string;
    gameTime?: string;
    injuryStatus?: string;
  };
}
```

### Aggregation Logic

**Step 1: Fetch & Normalize**
- Poll each source in parallel
- Map external player IDs to canonical league player IDs
- Handle missing data gracefully (use stale snapshot if fetch fails)

**Step 2: Deduplicate**
- Identify same player from multiple sources
- Keep separate projections (don't average yet)

**Step 3: Store Snapshot**
- Write all projections to BigQuery with `capturedAt` timestamp
- Update Firestore cache with latest weighted projection

**Step 4: Weighting**
- Weight each source by historical accuracy (from BigQuery analysis)
- Compute weighted average: `sum(projection * weight) / sum(weights)`
- Track confidence (stddev if projections diverge, higher if consensus)

### Projection Pipeline

```
Trigger (hourly during season) → Fetch all sources in parallel
    ↓
Normalize & deduplicate
    ↓
Query BigQuery for source accuracy weights
    ↓
Compute weighted projections
    ↓
Write to Firestore (cache) & BigQuery (archive)
    ↓
Notify Cloud Run if LLM reasoning needed
```

---

## Guardrails & Safety

### Auto-Execution Eligibility

Even if confidence is high, recommendations are only auto-executed if:

1. **Lineup is not locked** — Check game-time lock status via Fantasy API
2. **Change is low-risk** — No recommendations involving injured/bye players
3. **Confidence threshold met** — User-configurable (default: 0.75)
4. **Change is material** — Projected point gain > threshold (default: 1 point)
5. **Time window valid** — Changes only happen during valid add/drop windows

### Rejection & Feedback

When a user rejects a recommendation:
1. Log the rejection with reasoning (if provided)
2. Iterate: next LLM call includes recent rejections in context
3. Retrain on user feedback (future phase)

### Audit Log

All recommendations and executions logged to Firestore:
- Recommendation generated
- User approved/rejected
- Executed (success/failure)
- Actual outcome (if game completed)
- Accuracy computed retrospectively

---

## Fallback & Degradation

**If projection API fails:**
- Use cached snapshot from last successful fetch
- Flag confidence as lower
- Notify user of data freshness

**If LLM API fails:**
- Return cached recommendation from recent execution
- Or suggest "no change" with low confidence
- Alert user to manual review

**If Fantasy API fails:**
- Queue recommendation for retry (exponential backoff)
- Keep pending in Firestore
- Notify user of execution failure

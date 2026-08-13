# Implementation Plan & Roadmap

Development is broken into five phases, each with defined scope, success criteria, and dependencies.

---

## Implementation Phases

### Phase 1: Read the World
- Yahoo/Sleeper API integration (stable authentication, handling expiry)
- Normalize data into Firestore schema
- Build basic SvelteKit dashboard (league overview, roster view)
- **No automation yet**

### Phase 2: Projection Pipeline
- Ingest from Fantasydata + one additional source
- Build projection normalizer
- Store historical snapshots in BigQuery
- Begin retrospective accuracy analysis queries

### Phase 3: Recommendations
- Deploy LLM reasoning layer on Cloud Run
- Build recommendation queue in Firestore
- Implement manual review UI
- All changes require human approval initially

### Phase 4: Autonomous Actions
- Add confidence-based auto-execution
- Implement guardrails (lineup lock windows, confidence thresholds)
- Build audit log for all actions

### Phase 5: Reporting
- Trade evaluator queries (BigQuery)
- Waiver pickup ROI analysis
- Positional strength trends
- Surface through SvelteKit dashboard

---

## Phase Dependencies

```
Phase 1: Read the World
    ↓
Phase 2: Projection Pipeline ←─────┐
    ↓                              |
Phase 3: Recommendations ──────────┤
    ↓                              |
Phase 4: Autonomous Actions        ├─ BigQuery schema
    ↓                              |
Phase 5: Reporting ────────────────┘
```

**Key dependencies:**
- Phase 2 and 3 can run in parallel after Phase 1 completes
- Phase 5 (reporting) requires Phase 2 (historical data) and Phase 4 (executed actions to analyze)
- Phase 4 requires Phase 3 (recommendations to auto-execute)

---

## Timeline Estimates

| Phase | Estimated Duration | Notes |
|-------|-------------------|-------|
| Phase 1 | 2-3 weeks | API integration and UI scaffolding |
| Phase 2 | 2-3 weeks | Parallel with Phase 3 after Phase 1 |
| Phase 3 | 2-3 weeks | LLM integration and review UI |
| Phase 4 | 1-2 weeks | Guardrails and auto-execution logic |
| Phase 5 | 2-3 weeks | Analytics queries and dashboard |
| **Total** | **~12 weeks** | Solo developer, full-time |

---

## Risk Mitigation

### Technical Risks

**Risk:** Yahoo OAuth complexity causes delays
- **Mitigation:** Start with Sleeper API (no auth required), add Yahoo later
- **Signal:** Can't fetch Sleeper roster after week 1

**Risk:** Projection API inconsistency (schema changes, downtime)
- **Mitigation:** Write normalizer tests against snapshot data, cache aggressively
- **Signal:** Test normalizer against 3+ live API calls

**Risk:** LLM calls are slow, timing out Cloud Run
- **Mitigation:** Add request batching, implement streaming response handling
- **Signal:** Benchmark Claude API latency on full context in Phase 3

**Risk:** Firestore data growth causes unexpected costs
- **Mitigation:** Implement TTL policies, archive old data to BigQuery early
- **Signal:** Monitor Firestore billing from Phase 1

### Product Risks

**Risk:** Recommendations are inaccurate, user ignores system
- **Mitigation:** Start with manual approval only (Phase 3), collect user feedback, iterate on prompts
- **Signal:** Track approval rate; aim for >70% before auto-execution

**Risk:** Auto-execution causes bad lineup decisions
- **Mitigation:** Conservative confidence threshold (0.75+), audit log all changes, easy rollback
- **Signal:** Track recommendation accuracy in Phase 4, maintain <10% regret rate

---

## Critical Implementation Details

### Authentication & Token Management
- **Yahoo OAuth**: Implement robust token refresh flow. Store tokens encrypted in Secret Manager.
- **Sleeper**: REST API with no auth required for reads (easier to start with).

### Lineup Lock Windows
Critical safety check before any action execution:
- Individual players can be locked mid-week (especially in NFL)
- Team-level locks occur at game time
- Build "is this player/lineup locked?" check into every action

### Rate Limiting & Backoff
- Both Yahoo and Fantasydata have rate limits
- Implement ingestion queue with exponential backoff
- Avoid naive polling

### Why Not Firebase Cloud Functions for Reasoning
- 9-minute timeout is too tight for LLM calls + multi-source projection aggregation
- Node.js ecosystem weaker for data science operations
- Cloud Run is worth the extra setup for this workload

---

## Success Criteria for Each Phase

- **Phase 1**: Dashboard displays accurate roster/matchup state with <5 second refresh; Firestore queries have <100ms latency
- **Phase 2**: Projection pipeline runs on schedule; retrospective accuracy analysis shows source reliability ordering; BigQuery queries complete in <5 seconds
- **Phase 3**: LLM generates contextual recommendations (reasonable output format); review UI is intuitive; user approval rate >50%
- **Phase 4**: Auto-executed actions have >80% accuracy; audit log shows no unintended changes; zero incorrectly locked lineup executions
- **Phase 5**: Trade/waiver analysis matches manual investigation; reporting dashboard loads in <2 seconds; at least 3 distinct analytical views functional

---

## Testing Strategy

### Unit & Integration Tests
- API normalization (test against snapshot responses)
- Projection aggregation logic
- Firestore schema validators
- LLM response parsing

### Manual Testing
- Phase 1: Verify roster/matchup data against source (Yahoo/Sleeper web UI)
- Phase 2: Spot-check projections against source websites
- Phase 3: Generate recommendations, evaluate quality manually
- Phase 4: Test in sandbox (non-executed recommendations) before enabling auto-execution
- Phase 5: Validate analytics queries match source data

### QA Checklist
- Credentials rotate without breaking system
- Recommendations generate within 30 seconds
- UI handles loading/error states gracefully
- BigQuery queries don't explode in cost
- Recommendation audit log captures all details needed for retrospective analysis

---

## Future Extensions (Out of Scope)

These are identified improvements for post-Phase 5:
- Mobile app (React Native + shared API)
- Slack notifications for pending recommendations
- User-configurable alert thresholds (e.g., "notify if injury to starter")
- Multi-user support (leagues with multiple users)
- Fine-tuning Claude on user feedback
- Support for other sports (NBA, MLB, college)

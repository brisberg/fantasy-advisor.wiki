# Frontend Architecture & Design

## Technology Choice: SvelteKit

**SvelteKit** is the recommended frontend framework over Angular for this project.

### Why SvelteKit?

- **Lightweight bundle** — Built for personal/small-team tools, not enterprise applications
- **Built-in SSR & file-based routing** — Minimal ceremony compared to Angular
- **Reactive dashboards** — Natural fit for real-time roster views, matchup comparisons, and live recommendation updates
- **Excellent developer experience** — Fast iteration and clear component model

### Key Capabilities

SvelteKit provides:
- Server-side rendering (faster initial loads)
- File-based routing (automatic API route handling)
- Stores for state management (simpler than Redux)
- Built-in TypeScript support
- Seamless integration with Firestore listeners for real-time updates

---

## Dashboard Layout & Views

### Core Views

**League Overview**
- Current standings
- Upcoming matchups
- League-wide stats

**Roster Management**
- Current lineup display
- Bench/available players
- Player injury/bye status
- Real-time projection updates

**Recommendations Hub**
- Pending recommendations queue
- AI reasoning explanations
- Manual approval/rejection interface
- Execution history and audit log

**Analytics & Reporting**
- Trade evaluations (BigQuery-powered)
- Waiver pickup ROI
- Positional strength trends
- Player performance vs. projections

---

## Real-Time Data Integration

SvelteKit connects to Firestore via:

```typescript
// Listen to roster updates in real-time
const unsubscribe = onSnapshot(
  doc(db, `leagues/${leagueId}/rosters/team`),
  (snapshot) => {
    roster.set(snapshot.data());
  }
);

// Listen to pending recommendations queue
const recListener = onSnapshot(
  query(
    collection(db, `leagues/${leagueId}/recommendations`),
    where('status', '==', 'pending_review')
  ),
  (snapshot) => {
    recommendations.set(snapshot.docs.map(doc => doc.data()));
  }
);
```

---

## State Management Strategy

Use SvelteKit's built-in stores for:
- Current league/team state
- Pending recommendations queue
- UI state (expanded cards, sort order, filters)
- Cached projection data

Persist non-ephemeral state to browser localStorage for offline resilience.

---

## Authentication & Authorization

Handle Firebase authentication:
- Yahoo/Sleeper OAuth tokens stored server-side (Secret Manager)
- Frontend uses Firebase Auth for UI session management
- API routes on Cloud Run backend validate requests

---

## Performance Considerations

**Critical metrics:**
- Dashboard first load: < 3 seconds
- Real-time updates: < 500ms latency
- Recommendation UI response: < 100ms

**Optimization strategies:**
- Lazy load analytics views
- Paginate large player lists
- Cache projection snapshots client-side
- Use Firestore pagination for roster queries

---

## UI/UX Patterns

### Recommendation Approval Flow

```
1. Recommendation appears in queue with:
   - Proposed change (e.g., "Bench X, Start Y")
   - LLM reasoning
   - Confidence score
   - Risk indicators (lineup locks, bye weeks)

2. User can:
   - Approve → executes immediately
   - Reject → archived with reason
   - Modify → adjust recommendation before approving
   - Explain → expand LLM reasoning

3. Execution shows:
   - Status (pending, success, error)
   - Timestamp
   - API response details
```

### Historical Context Display

For each player card:
- Current projection (from latest source)
- Historical accuracy (show how close this source was)
- Confidence indicators (stddev across sources)
- Recent game logs (if applicable)

---

## Accessibility & Theming

- Support light/dark mode (user preference)
- WCAG 2.1 AA compliance for dashboards
- Keyboard navigation for all controls
- Clear loading states and error messages

---

## Future Extensions

- Mobile app (React Native + same backend APIs)
- Slack integration for notifications
- Custom alerts (projection threshold, trade opportunities)
- Advanced filtering & search across player history

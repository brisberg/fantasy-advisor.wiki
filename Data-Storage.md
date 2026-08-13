# Data Layer - Two Tier Storage

**Firestore (Operational, Real-Time)**
```
/leagues/{leagueId}/
  ├── rosters
  ├── matchups
  └── players/{playerId}/status
```

**BigQuery (Analytical, Historical)**
```
player_game_logs
projection_snapshots
trade_history
waiver_pickups
```

Firestore handles real-time UI updates. BigQuery is purpose-built for retrospective analysis (trade evaluation, waiver ROI, positional strength).
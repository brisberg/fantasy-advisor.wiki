# Fantasy Sports AI Agent — Design Wiki

Central documentation for the Fantasy Sports AI Agent project. Start here to understand the system architecture, design decisions, and implementation roadmap.

## Core Documents

- **[Overview.md](Overview.md)** — System architecture overview, three-ring model, project structure, and data flow patterns

## Architecture & Design

- **[Frontend.md](Frontend.md)** — SvelteKit technology choice, dashboard views, real-time data integration, and UI/UX patterns
- **[Backend.md](Backend.md)** — Firebase, Cloud Functions, Cloud Run, and orchestration architecture
- **[Data-Storage.md](Data-Storage.md)** — Two-tier storage model (Firestore + BigQuery), schema design, and data organization
- **[Intelligence-Layer.md](Intelligence-Layer.md)** — LLM-based reasoning, agentic loop pattern, and decision-making architecture

## Implementation & Roadmap

- **[Implementation-Plan.md](Implementation-Plan.md)** — Phase-by-phase breakdown, success criteria, and development roadmap

## Quick Reference

### Technology Stack
- **Frontend**: SvelteKit
- **Backend**: Firebase (Firestore, Cloud Functions) + Python on Cloud Run
- **Data**: Firestore (operational) + BigQuery (analytical)
- **Reasoning**: Claude API (LLM-based decision making)

### Key Architectural Patterns
- Three-ring system (Data, Intelligence, Action)
- Agentic loop with human review gate
- Multi-source projection aggregation
- Two-tier storage model

---

*Last updated: 2026-08-12*

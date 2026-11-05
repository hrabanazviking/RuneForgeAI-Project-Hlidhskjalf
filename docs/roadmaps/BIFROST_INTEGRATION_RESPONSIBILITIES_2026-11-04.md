# Hliðskjálf: Resource and Knowledge Observatory Client

**Repository:** hrabanazviking/RuneForgeAI-Project-Hlidhskjalf  
**Date:** 2026-11-04  
**State:** Planned, not implemented.

## Shared roadmap and operating boundaries

- Canonical full roadmap: https://github.com/hrabanazviking/bifrost-viewer/blob/main/docs/roadmaps/BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md
- Local copy: [BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md](BIFROST_SECOND_BRAIN_MASTER_EXPANSION_ROADMAP_2026-11-04.md)
- This document is a **proposal**, not a report of implemented features.
- Keep this application independent. All Second Brain access must be optional, versioned, permission-scoped and disabled by default.
- Never store private documents, account identities, OAuth configuration, access tokens, API keys, secrets, live logs, or database contents in public GitHub.
- Bifröst Viewer is the knowledge-service coordinator; Skein and Skry expose their own stable public functions. Consumers must not query private PostgreSQL directly.

## Objective

Allow the Raspberry Pi/Hailo co-processor and dashboard to display authorized Second Brain telemetry and knowledge summaries without taking ownership of processing jobs.

## Implementation responsibilities

1. Design a lightweight dashboard subscriber for Bifröst telemetry/events, health, graph progress, scheduled operations and quiet state.
2. Keep raw documents and secrets off the Pi by default; request individual authorized summaries only on demand.
3. Use bounded polling or event replay cursors with event ID deduplication; avoid burning battery/CPU or disturbing quiet time.
4. Show resource metrics only when measured, with explicit stale/offline labels.
5. Read source watchtower status, graph generation changes and backup completion reports when authorized.
6. Never issue Pause/Resume, rebuild or restore calls unless the owner grants an additional explicit operator scope.
7. Preserve standalone Hliðskjálf telemetry and its Hailo-10 features.

## Acceptance tests

- [ ] Dashboard still works offline or with Bifröst disconnected.
- [ ] No secret or unapproved source content is cached.
- [ ] Signals and statuses are grounded in actual Bifröst events.

## Suggested implementation process

1. Audit installed source and actual local changes first, particularly unpublished agent work.
2. Map the existing public extension points, resource budgets and security boundary.
3. Add a small, independently testable optional adapter and sanitized fixtures.
4. Exercise permission denial, network loss, stale output, retry/idempotence and recovery.
5. Document new stable contracts and record the limitation before deployment.
6. Confirm the core application's tests and offline operation remain intact.

The canonical Bifröst roadmap sets the shared protocol vision; this repository retains ownership of its own integration implementation.

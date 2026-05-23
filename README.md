# otdp-server — Reference Server for the Open Timetable Data Protocol

> Reference implementation of an OTDP publisher and subscriber. Open-source, production-grade.

**Status:** Pre-development. Implementation begins 2026 Q3.
**License:** MIT
**Spec:** [otdp-spec](https://github.com/Timeble-org/otdp-spec)
**Maintainer:** [Timeble-org](https://github.com/Timeble-org)

---

## What this is

A reference server implementing the [Open Timetable Data Protocol](https://github.com/Timeble-org/otdp-spec). Any organiser, club, festival or collective can self-host this server to publish their event timetables in a vendor-neutral, machine-readable format.

This is the canonical implementation. It exists to:

1. Prove the specification is implementable.
2. Provide a turn-key option for organisers who do not want to build their own.
3. Serve as the conformance baseline for the test suite.

## Stack

- **Runtime:** Node.js
- **Database:** Supabase (Postgres + RLS)
- **Transport:** HTTP + Server-Sent Events for real-time deltas
- **Signing:** Ed25519 per organiser key
- **Deployment:** Dockerised, self-hostable; managed hosting optional

## Features (planned)

- Publish OTDP feeds (public, semi-public, private with key-based access).
- Real-time delta updates over SSE (low-bandwidth, festival-4G-friendly).
- Signed updates per organiser key (Ed25519).
- Multi-stage, multi-day, multi-timezone event support.
- Extension namespace for harm-reduction overlays, accessibility metadata.
- REST + WebSocket API for SDK clients.
- Admin dashboard for organisers (separate from Timeble's commercial dashboard).

## Roadmap

| Milestone | Target |
|---|---|
| Schema + REST API alpha | 2026 Q3 |
| SSE delta sync | 2026 Q3 |
| Signing layer + external security review | 2026 Q4 |
| Conformance test suite passing | 2026 Q4 |
| v1.0 release | 2027 Q1 |

## Funding

Development is supported by an application to the [NGI Zero Commons Fund](https://nlnet.nl/commonsfund/) (NLnet, European Commission NGI programme).

## Relationship to Timeble

[Timeble](https://timeble.app) is a commercial real-time DJ timetable platform and the first reference *consumer* of OTDP. Timeble's own infrastructure (user accounts, ticketing integration, vinyl marketplace, recommendation engine) is closed-source and not part of this project. This server is fully independent and can be self-hosted by anyone, including Timeble's competitors.

The split is intentional and follows the pattern of Mozilla / Firefox, WordPress / Automattic, and OpenStreetMap / Mapbox: **open protocol, commercially competitive products on top.**

## Contact

hello@timeble.app

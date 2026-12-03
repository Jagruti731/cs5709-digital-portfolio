# 0004. Firebase for shared data, Express API kept as optional

**Status:** Accepted (CR-31; rate limits and moderation in CR-58)

## Context

The feed, likes, comments and lounge must be shared between visitors, but GitHub Pages cannot run a
server. Phase 1 had an Express API that only works when run locally.

## Decision

Use Firebase: anonymous sign-in gives each visitor an ID, Cloud Firestore stores posts, comments and
lounge messages, and live listeners update every open page. Security rules decide who may write what
(own name only, server time, size and rate limits, admin moderation). The Express API stays in the
repository as the documented local back end. Without Firebase settings the site falls back to the
browser's own storage.

## Consequences

- Shared, live data with no server to run or pay for.
- Security depends on the rules, so the rules have their own 41 tests in the emulator (NFR N05).
- Two back ends (Firestore and Express) must keep the same behaviour; the API has its own 21 tests.
- Vendor lock-in to Firebase for the shared parts; the service layer (`services/postsApi.ts`) keeps
  this behind one interface.

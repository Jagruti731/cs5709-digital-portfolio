# 0003. Content in JSON files, checked on load and kept in one Redux slice

**Status:** Accepted (CR-12)

## Context

In Phase 1 the text of the site was written inside components, so a content change meant a code
change. The brief also asked for dynamic data and state management.

## Decision

All content lives in `public/data/*.json`. `services/contentApi.ts` loads a file and checks it against
a shape rule; the `content` slice in Redux Toolkit keeps each file with a status (`idle`, `loading`,
`ready`, `error`). Pages read it through the `useContent` hook.

## Consequences

- Content can change without touching components; a unit test checks every real file against its rule
  (NFR N12).
- Each file is fetched once per visit and shared by every page.
- A bad file shows a clear message and a Try again button instead of a blank page (NFR N04).
- The shape rules duplicate part of the TypeScript types; both must change together.

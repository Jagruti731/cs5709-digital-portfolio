# 0001. React 18 with strict TypeScript, built by Vite

**Status:** Accepted (Phase 1; strict TypeScript in every build from CR-06)

## Context

The starter portfolio was a small React site. The site had to grow over several phases, by one
developer, with many content types (projects, blog, gallery, videos, feed). Untyped JavaScript let
shape mistakes in the JSON data reach the browser in the starter, where 79 strict TypeScript errors were never reported (technical-debt register, TD-07).

## Decision

Keep React 18, move all code to TypeScript with `strict: true`, and build with Vite. Every content
file has a matching interface in `src/types/content.ts`.

## Consequences

- The compiler finds wrong field names and missing cases before the tests run (`tsc --noEmit` is a
  pipeline step).
- New developers can read the data model from one file.
- Slightly more code (types) and a build step are needed; Vite keeps the build under a minute.

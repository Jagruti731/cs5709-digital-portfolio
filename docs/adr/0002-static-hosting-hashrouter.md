# 0002. Static hosting on GitHub Pages with hash routes and relative paths

**Status:** Accepted (Phase 1: routing in CR-02, relative base path in CR-08)

## Context

The site must be free to host, deploy from the pipeline, and open from a project sub-folder
(`/cs5709-digital-portfolio/`). GitHub Pages serves static files only and returns 404 for any deep
link it does not know, such as `/blog/3`.

## Decision

Use `HashRouter` (addresses like `#/blog/3`) and `base: './'` in `vite.config.ts`, so every asset
path is relative.

## Consequences

- Deep links and reloads work on any static host and in any folder (NFR N10) with no server rules.
- Addresses contain `#`, which looks less clean and is not ideal for search engines. Acceptable for a
  portfolio that is shared by link.
- A move to a host with rewrite rules would allow `BrowserRouter`; that would be a new record.

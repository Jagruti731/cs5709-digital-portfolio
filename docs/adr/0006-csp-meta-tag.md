# 0006. Content Security Policy as a meta tag written at build time

**Status:** Accepted (CR-58)

## Context

The site accepts text from visitors (posts, comments, lounge). A Content Security Policy limits the
damage if a script ever gets in. GitHub Pages does not let a site set its own HTTP headers.

## Decision

`src/config/csp.ts` builds the policy (scripts only from the site itself, no `eval`, no plugins,
connections only to Firebase and the GitHub API) and Vite writes it into `index.html` as a
`<meta http-equiv="Content-Security-Policy">` tag.

## Consequences

- Protection works on GitHub Pages with no server (NFR N06).
- A meta tag cannot set `frame-ancestors` or reporting; a host with real headers would allow both.
- Every new outside service must be added to the policy; a unit test and a browser test check that the
  policy is set and that nothing the site needs is blocked.

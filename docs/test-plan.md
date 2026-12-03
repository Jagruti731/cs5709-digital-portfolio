# Test plan and test completion report

Written in CR-59 using the document structure of ISO/IEC/IEEE 29119-3:2021 (test plan, test design and
cases, test completion report), trimmed to the size of a one-person project. Before CR-59 the same
information was spread over the README (section 8), the pipeline file and the test files. Each part
below says where the details live in the repository.

## 1. Test plan

### 1.1 Context and scope

| Item | Value |
| --- | --- |
| Test item | Digital portfolio v2.x (React 18 + TypeScript site, Firebase rules, optional Express API) |
| In scope | All 34 features (F01–F34) and 13 non-functional requirements (N01–N13) in `public/data/requirements.json` |
| Out of scope | Firebase and GitHub services themselves; browsers other than Chromium (manual spot checks only) |
| Basis | User stories US1–US11, features, NFRs, the security rules, the Phase 1 and Phase 2 review findings |

### 1.2 Risks that shape the testing

| Risk | Likelihood / impact | Answer in the tests |
| --- | --- | --- |
| A visitor writes as someone else, or floods the feed | Medium / high | 41 rules checks in the Firestore emulator; 21 API checks |
| A content file has a wrong shape and a page goes blank | Medium / medium | Every real JSON file checked against its shape rule |
| A change breaks a page that was not edited (regression) | High / medium | Full browser walkthrough of every route on every push |
| Accessibility gets worse with a new feature | Medium / high | axe-core WCAG 2.2 AA on 9 pages, light and dark |
| Architecture drifts from the design | Medium / medium | Reflexion model and quality gates (ADR 0005) |
| Visitor text runs as script | Low / high | Content Security Policy unit and browser checks |

### 1.3 Strategy: levels, techniques and tools

| Level | Tool | Main techniques | Where |
| --- | --- | --- | --- |
| Unit | Vitest | Equivalence classes and boundaries (limits, sizes, typos), data-driven checks over real files | `src/**/*.test.ts` |
| Component | Vitest + Testing Library | Behaviour through roles and labels, fake services | `src/**/*.test.tsx` |
| API | bash + curl | Scenario and negative tests: wrong owner, expired session, oversize body, corrupt file, 429 | `tools/api-test.sh` |
| Security rules | Firestore emulator | Allowed and denied writes for each collection and role | `tools/rules-test.mjs` |
| System (browser) | Playwright + axe-core | Persona walkthroughs, mobile width, offline, accessibility, CSP | `tools/browser-test.mjs` |
| Static | ESLint, Prettier, `tsc`, reflexion model | Rules, format, types, architecture | pipeline `quality` job |
| Manual | Screen reader, live site | Exploratory walkthrough by persona P3; structure review | README section 13, CR-58 |

### 1.4 Entry and exit criteria

- **Entry:** the change builds, lint and type check pass.
- **Exit (release):** every automated check passes in the pipeline; line coverage ≥ 60% (Vitest
  threshold); every quality gate passes (ADR 0005); every feature marked done has at least one check
  in its *Verified by* list; no open defect of severity high.

### 1.5 Environment

GitHub Actions `ubuntu-latest`, Node 22, Chromium from Playwright, the Firestore emulator with a demo
project, and the API on a temporary data folder. Locally the same commands run with `npm run ci`,
`npm run test:api`, `npm run test:e2e` and `npm run test:rules`.

### 1.6 Roles and schedule

One developer writes and runs the tests. Tests are written with the change they check (the same commit);
the peer reviewer checks the plan at each phase review. The pipeline runs on every push and pull
request.

## 2. Test design and test cases

Traceability runs requirement → check: the *Verified by* column on the Readme page (Requirements tab)
lists, for every feature and NFR, the checks that prove it. A unit test fails if a done feature has no
check or an NFR has no ISO/IEC 25010 characteristic. Sample test cases:

| ID | Requirement | Steps | Expected result | Level |
| --- | --- | --- | --- | --- |
| TC-01 | F08, US7 | Publish a post, like it, add a comment | Post at top, like count 1, comment shown with author | Browser |
| TC-02 | F21, N05 | Create more posts than the rate limit allows in one minute | Extra write denied (rules) / 429 (API) | Rules, API |
| TC-03 | F21 | A non-admin deletes another visitor's comment | Denied | Rules |
| TC-04 | F10 | Search for "recat" (typo) | React results first, word highlighted | Unit, Browser |
| TC-05 | F05 | Filter the gallery, open a picture, press Escape | Filtered grid; lightbox opens and closes, focus returns | Browser |
| TC-06 | N02 | Run axe on 9 pages in light and dark mode | 0 serious or critical issues | Browser |
| TC-07 | N03, F13 | Open every page at 390 px | No sideways scroll; menu button opens the menu | Browser |
| TC-08 | N04, F30 | Load once, go offline, reload | Page loads; offline notice shown | Browser |
| TC-09 | N13 | Corrupt the posts file, call the API | 500 with a message; file unchanged | API |
| TC-10 | N06, F34 | Load the built site | CSP meta present; no blocked requests | Unit, Browser |
| TC-11 | N12, F33 | Load every JSON file | Each passes its shape rule; every story points to real features | Unit |
| TC-12 | N07 | Run the quality report | 0 divergences, else the pipeline fails | Static |

## 3. Defect reporting

Defects found by inspection, review or tests are logged with an ID, file, checklist category, the
defect and the fix, and closed by a change request with a regression test where possible. Phase 2
log: D1–D9 and A1–A2 (README section 8.1), all fixed in CR-25. Review findings and their fixes are in
README section 13.

## 4. Test completion report (v2.x, CR-59)

| Level | Checks | Passed |
| --- | --- | --- |
| Unit and component (Vitest) | 116 | 116 |
| API | 21 | 21 |
| Security rules | 41 | 41 (pipeline) |
| Browser | 17 | 17 |
| **Total** | **195** | **195** |

Line coverage stays above the 60% threshold; all four quality gates pass. Residual risk: browsers
other than Chromium are only spot-checked, and the screen-reader review was structural, not a full
user test (F25 stays *partly done*).

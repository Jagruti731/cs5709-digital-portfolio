# Architecture decision records

Short records of the important design decisions, in the format of Nygard (2011): context, decision,
status and consequences. Decisions 0001–0006 were made in Phase 1 and Phase 2 but were only written in
code comments, commit messages and the README. They were recovered and recorded here in CR-59, after
the literature review for the technical report showed that unrecorded decisions are one of the main
ways architecture knowledge is lost as software evolves (Jansen & Bosch, 2005).

A new record is added for every change that alters a module rule in the reflexion model, the data
model, the hosting or a security boundary. Records are never edited after acceptance; a later record
supersedes an earlier one.

| No. | Decision | Status | Change |
| --- | --- | --- | --- |
| [0001](0001-react-typescript-vite.md) | React 18 with strict TypeScript, built by Vite | Accepted | CR-06 |
| [0002](0002-static-hosting-hashrouter.md) | Static hosting on GitHub Pages with hash routes and relative paths | Accepted | CR-02, CR-08 |
| [0003](0003-json-content-redux.md) | Content in JSON files, checked on load and kept in one Redux slice | Accepted | CR-12 |
| [0004](0004-firebase-for-shared-data.md) | Firebase (anonymous sign-in, Firestore, security rules) for shared data, Express API kept as optional | Accepted | CR-31, CR-58 |
| [0005](0005-reflexion-check-in-ci.md) | Architecture conformance checked in the pipeline with a reflexion model | Accepted | CR-24, CR-59 |
| [0006](0006-csp-meta-tag.md) | Content Security Policy as a meta tag written at build time | Accepted | CR-58 |

## References

Jansen, A., & Bosch, J. (2005). Software architecture as a set of architectural design decisions. In *Proceedings of the 5th Working IEEE/IFIP Conference on Software Architecture* (pp. 109–120). IEEE. https://doi.org/10.1109/WICSA.2005.61

Murphy, G. C., Notkin, D., & Sullivan, K. (1995). Software reflexion models: Bridging the gap between source and high-level models. In *Proceedings of the 3rd ACM SIGSOFT Symposium on the Foundations of Software Engineering* (pp. 18–28). ACM. https://doi.org/10.1145/222124.222136

Nygard, M. (2011, November 15). *Documenting architecture decisions*. Cognitect. https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

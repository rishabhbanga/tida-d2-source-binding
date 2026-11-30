# TIDA D2 Source Binding

WG1 Deliverable 2 contribution proposing testable appraisal cases for
**measured**, **asserted**, and **not evaluated** source binding in agent
context.

The paired cases keep source-binding evidence state separate from the
appraisal verdict. Case A covers an application-supplied identifier without
independent source-binding Evidence. Case B defines the Evidence required from
an isolated Attesting Environment: binding the exact content presented to the
agent, the source resolved at retrieval, and the retrieval/runtime event.

This is a proposed new-work-item contribution, not an adopted WG1 work item,
interoperable implementation, or claim of remote attestation by RBX Labs.

## Build and preview

```bash
python3 -m pip install -r requirements.txt
sphinx-build -b html src/doc target/html
open target/html/index.html
```

The document entry point is `src/doc/index.rst`. Generated HTML and PDF are
build outputs and should not be committed.

## Submission metadata

| Field | Value |
| --- | --- |
| Title | D2 input: Appraising source binding for agent context |
| Target | WG1 — Continuous and Dynamic Remote Attestation for Agentic AI (CDRA) |
| Author | Rishabh Banga, RBX Labs |
| Technical input acknowledged | Wei Wu (@wwumit) |
| Entry document | `src/doc/index.rst` |
| DataTracker record | FG-TIDA-WG1-009 |
| Submitted source commit | `0079ab4c14e0597f0a96633877b2406f41870ac4` |
| Status | Submitted new-work-item contribution |

Wei Wu (@wwumit) provided substantive technical input on the evidence-state
distinction, separate appraisal verdict, and validation-failure semantics.
The formal author of this contribution remains Rishabh Banga; the
acknowledgment does not assert co-authorship.

## References

- [FG-TIDA contribution guide](https://fg-tida.github.io/.github/#new)
- [FG-TIDA specification template](https://github.com/FG-TIDA/spec-template)
- [RFC 9334 — The RATS Architecture](https://www.rfc-editor.org/rfc/rfc9334)
- [draft-ietf-rats-ar4si-11](https://datatracker.ietf.org/doc/html/draft-ietf-rats-ar4si-11)

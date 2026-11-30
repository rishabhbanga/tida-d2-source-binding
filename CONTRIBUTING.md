# Contributing to this proposed TIDA work item

This repository contains RST source for the proposed FG-TIDA WG1 Deliverable
2 contribution **D2 input: Appraising source binding for agent context**.

## Build locally

```bash
python3 -m pip install -r requirements.txt
sphinx-build -b html src/doc target/html
open target/html/index.html
```

The entry document is `src/doc/index.rst`. Generated output belongs in
`target/` and is ignored by Git.

## Content boundaries

- Keep the evidence states **measured**, **asserted**, and **not evaluated**
  separate from the appraisal verdict.
- Keep a missing referenced Evidence item as a validation failure.
- Do not claim that the local application receipts provide remote attestation.
- Keep the measured Case B dependent on a suitable isolated Attesting
  Environment and collaborator.

## Review and submission

This is a new-work-item contribution, not an adopted WG1 work item. Review
changes locally, commit the exact source snapshot, and use the full commit SHA
when submitting through the TIDA DataTracker. The declared target is WG1 CDRA;
WG1 and the plenary determine dispatch and adoption.

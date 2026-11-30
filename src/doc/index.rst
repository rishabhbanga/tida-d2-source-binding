Appraising source binding for agent context
===========================================

.. only:: html

    **D2 input: paired appraisal cases for measured, asserted and not evaluated source binding**

Abstract
--------

This contribution is input to WG1 Deliverable 2. It proposes paired appraisal
cases in which an agent receives identical model-visible content, while the
evidence about the source resolved by the runtime differs. Case A has only an
application-supplied document identifier and local receipt. Case B has an
Attesting Environment isolated from the application that measures retrieval
and produces Evidence binding the exact content presented to the agent, the
source resolved at retrieval and the retrieval event.

D2 should require an Attestation Result to report the source-binding evidence
state separately from the appraisal verdict. The proposed states are
**measured**, **asserted** and **not evaluated**. An asserted or not-evaluated
relationship must not be silently reported as measured. A missing referenced
Evidence item is a validation failure, not the asserted or not-evaluated arm.
The contribution builds on the RFC 9334 Evidence and Attestation Result model
and identifies the relationship to ``sourced-data`` in
draft-ietf-rats-ar4si-11. It does not define a new wire format or claim that
local application receipts provide remote attestation.

History
-------

.. list-table::
    :header-rows: 1
    :widths: 10 42 18 14 24

    * - Version
      - Document
      - Approval
      - Focus Group
      - Working Group
    * - 0.1
      - Appraising source binding for agent context
      - 30 November 2026
      - TIDA
      - WG1 CDRA

Authors
-------

.. list-table::
    :header-rows: 1
    :widths: 30 40 30

    * - Name
      - Affiliation
      - Contact
    * - Rishabh Banga
      - RBX Labs
      - https://rbx-labs.io/

Acknowledgment
--------------

The contribution benefited from Wei Wu's (@wwumit) technical review and
clarification of the distinction between measured, asserted and not evaluated
source-binding states, the separation of evidence state from appraisal
verdict, and the treatment of missing referenced Evidence as a validation
failure. This acknowledgment records substantive input without asserting
co-authorship.

Keywords
--------

remote attestation, agentic AI, source binding, retrieval provenance,
Evidence, Attestation Results, Deliverable 2

Foreword
--------

This document is offered as a new-work-item contribution to FG-TIDA. Its
declared target is WG1, Continuous and Dynamic Remote Attestation for Agentic
AI (CDRA), and its purpose is to provide input to Deliverable 2.

The local RBX reproduction supports only the observation that identical
model-visible content can be accompanied by different application-supplied
document identifiers and receipts. It does not provide the independent
collection evidence required for the measured case. The measured case is
therefore a collaboration target for an implementation or contributor with a
suitable isolated Attesting Environment.

.. toctree::
    :maxdepth: 3
    :numbered:
    :hidden:

    chapters/01_chapter1
    chapters/02_chapter2
    chapters/03_chapter3
    chapters/07_references

Result semantics
================

Separate state from verdict
---------------------------

D2 should require the result to keep the evidence state separate from the
appraisal verdict. The following names are illustrative; equivalent fields in
the selected format are acceptable.

``source_binding_state``
    ``measured``, ``asserted`` or ``not evaluated``.

``appraisal_verdict``
    The Verifier's outcome under the selected profile and policy.

``reason``
    A machine-readable and human-readable explanation for the state and
    verdict.

``evidence_reference``
    A reference to the Evidence used, when one exists.

``content_binding``
    The digest or equivalent identifier for the exact content presented.

``source_binding``
    The source identity and resolution details covered by Evidence, when
    supported.

``event_binding``
    The retrieval/runtime event to which the claim applies, when supported.

``limitations``
    Missing coverage, freshness, endorsement, profile or policy limits.

Invariant
---------

An Attestation Result with ``source_binding_state = asserted`` or ``not
evaluated`` MUST NOT be emitted as ``measured``, regardless of whether the
application supplied a plausible identifier or a local receipt.

Missing Evidence
----------------

A referenced Evidence item that is missing or cannot be retrieved is a
validation failure in the measured path. It must not be reclassified as the
valid asserted arm. Subject mismatch, source mismatch, tampering, staleness
and missing endorsement remain distinguishable validation or policy
conditions.

Relationship to existing formats
---------------------------------

The cases use the conceptual roles in RFC 9334: an Attesting Environment
produces Evidence, a Verifier appraises it, and the Verifier emits Attestation
Results for a Relying Party. The closest existing claim is ``sourced-data`` in
draft-ietf-rats-ar4si-11, Section 2.3.4. That claim grades source
trustworthiness; this proposal concerns binding exact presented content to the
resolved source and retrieval event.

Test vectors and recomputation
==============================

Vector set
----------

The reference set should be byte-stable and pinned by a digest. Each vector
uses the same canonical content and presentation unless the vector explicitly
mutates one binding.

.. list-table:: Source-binding vectors
   :header-rows: 1

   * - ID
     - Mutation
     - Expected state
     - Expected result
   * - SB-01
     - Valid Evidence binds exact content, resolved source and retrieval event; endorsements and freshness validate.
     - measured
     - Acceptance depends on profile and policy.
   * - SB-02
     - Application-supplied source identifier and local receipt only.
     - asserted
     - Unresolved; MUST NOT claim measured.
   * - SB-03
     - No source-binding appraisal performed.
     - not evaluated
     - Unresolved; MUST NOT claim measured.
   * - SB-04
     - Referenced Evidence item is missing or cannot be retrieved.
     - validation failure
     - Reject; MUST NOT downgrade to asserted.
   * - SB-05
     - Evidence subject/content digest does not match the presented content.
     - validation failure
     - Reject.
   * - SB-06
     - Evidence names a different source from the claimed/resolved source.
     - validation failure
     - Reject.
   * - SB-07
     - Source reference or Evidence is tampered with.
     - validation failure
     - Reject, fail closed.
   * - SB-08
     - Evidence is stale, outside freshness policy or lacks required endorsement.
     - validation failure or policy-indeterminate
     - Reject or unresolved under the selected policy; never silently accept as measured.

Recomputation requirements
--------------------------

An implementation should provide:

* byte-stable fixtures and a pinned repository commit or release digest;
* a documented verification procedure executable step by step;
* two independent verifier implementations, or an agreed conformance oracle,
  compared for parity; and
* an output record preserving the input vector, selected profile, Evidence
  reference, evidence state, appraisal verdict, reason and limitations.

The negative vectors should represent a substantial fraction of the set and
remain distinguishable. The purpose is to prevent a verifier from silently
converting an asserted source identifier into a measured source relationship.

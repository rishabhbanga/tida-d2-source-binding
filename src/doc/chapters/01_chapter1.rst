Scope and paired cases
======================

Problem
-------

An agent can receive the same content in two runs while the application
reports different knowledge-base document identifiers. A local receipt can
prove that the application recorded different identifiers, but cannot by
itself prove that either identifier names the source from which the runtime
actually retrieved the content.

The appraisal question is whether Evidence supports a binding among:

* the exact content presented to the agent;
* the source resolved by the retrieval operation; and
* the relevant retrieval/runtime event.

Case A — application-supplied identifier only
----------------------------------------------

The application supplies ``S_claim`` and a local receipt containing the
content digest and application event metadata. No independent Attesting
Environment measures retrieval or provides Evidence binding the content,
``S_claim`` and the retrieval event.

* Evidence state: **asserted**.
* Appraisal verdict: **unresolved** for source binding.
* The result must not report the source relationship as measured.

Case B — independently measured retrieval
------------------------------------------

An Attesting Environment isolated from the application measures retrieval and
produces Evidence covering the exact content bytes presented to the agent, the
source resolved at retrieval, the retrieval event and the relevant runtime or
event binding.

* Evidence state: **measured** if the Evidence validates.
* Appraisal verdict: policy-dependent; acceptance depends on the selected
  profile and appraisal policy.
* Measured describes the Evidence state. It does not by itself authorize use
  or establish that the source content is correct.

Claim boundary
--------------

The local RBX evidence supports Case A only. It is not source authentication,
remote attestation or independent validation of Case B.

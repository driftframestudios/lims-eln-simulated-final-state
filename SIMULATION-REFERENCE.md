# Simulation contract and coordination reference

## Shared contract boundary

The simulator reads the contract-v1 golden specimen journey from its bound package
resource and uses the command sequence to drive the existing accession-through-
release slice. Each run emits `scenario-execution.json` with source command, actor,
time, payload digest, and projected legacy state, plus `observation-envelope.json`
with the shared `ObservationEnvelope` shape and canonical contract digest.

The repository stays runnable without fetching its sibling package. It packages
byte-identical scenario and schema snapshots with their raw and canonical digests.
The accepted Program 0.3.1 package is also available to authenticated readers through
one full-commit Git requirement, pinned at
`4d06eeb7f96910311fbcb7f51547c978b6a07290`. A focused conformance command compares
the snapshots and emitted values with the authoritative Pydantic models whenever the
installed package or a sibling source checkout is available:

```bash
python3 tools/check_contract_conformance.py \
  --contract-source ../lims-eln-program-specification/src
```

In an authenticated Python 3.12+ environment, the optional `contract-conformance`
extra installs that exact source commit. The snapshot remains the standalone forecast
path on the repository's current Python 3.11+ runtime; a later reviewed full commit
can replace the pin without changing the shared projection identity.

## Coordination Horizon

[`COORDINATION-HORIZON.json`](COORDINATION-HORIZON.json) describes the current focus,
receiving work, retained possibilities, and re-entry path without
binding the collaboration to a particular planning vocabulary.

[`machine-node.json`](machine-node.json) and [`first-receipt.json`](first-receipt.json)
provide an orientation-only re-entry surface with contract digests, evidence posture,
source permissions, invalidation conditions, and the independent observed-comparison
path.

The Machine Node and Coordination Horizon validate directly against the accepted
Governance 2.2.0 release. The First Receipt retains repository-owned
selected-future extensions beside the shared orientation schema; focused checks
keep their simulated meaning and exact extension boundary explicit.

[`receipts/promotion-receipt.json`](receipts/promotion-receipt.json) records the
observed signed release event, accepted source objects, reproducible archive,
hosted checks, and local verification while preserving simulated forecast authority.
`python3 tools/verify_release_coordinate.py` verifies the annotated tag, accepted
history, source tree, archive bytes, receipt carrier, and repository-trusted signer.

[`constellation.lock.json`](constellation.lock.json) records the signed Simulation
baseline alongside the accepted Enterprise `v0.3.2` and Comparative
`comparison-v0.3.2` releases. It keeps each release separate from the later commit
that records its observation. For Comparative Evidence, it also records the `docs`
revision and manifest digest that publish the 0.3.2 report at
`https://cometspectrum.io/`.
The lock's `constellation_version` therefore advances to `0.3.2`; the Simulation
repository remains `0.3.1`, and its signed forecast remains
`forecast-2028-FR-v1`.
`python tools/check_living_constellation.py` checks these accepted sibling
coordinates and the current receiving work; the aggregate repository validator
also runs this check.

The [current accepted coordinate](#current-accepted-coordinate) summarizes the
report and accountable scientific mapping receiver. The
lock owns the exact accepted identities; the Coordination Horizon and First
Receipt own the living action and return signal. A mapping decision can retain
the measurements as distinct, define a supported transformation, assign a
source correction, or form a successor selected-future release.

Evidence-led extensions remain available when a documented material benefit earns
their qualification cost.
[`ledgers/assumptions.json`](ledgers/assumptions.json) resolves every assumption
identifier cited by the selected-future closure and names its recalculation trigger.

[Return to the repository README](README.md).

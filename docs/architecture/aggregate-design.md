# PlatformAI — Aggregate Design

**Version:** 0.1  
**Status:** Proposed — Under Evaluation  
**Scope:** Product installation, lifecycle and capacity reservation  
**Related:** [Domain Architecture v0.2](./domain-architecture.md) · [Context Map v0.1](./context-map.md)

## 1. Purpose

Define candidate aggregate boundaries, domain invariants and consistency requirements for installation-related operations. This document does not prescribe deployment topology, storage technology or integration transport.

## 2. Candidate model and ownership

| Context | Candidate aggregate root | Responsibility |
| --- | --- | --- |
| Product Lifecycle | ProductInstallation | Product Instance identity and lifecycle transitions |
| Environment | EnvironmentCapacity | Reservable capacity and allocation accounting |
| Service Fulfillment | Workflow state (aggregate boundary TBD) | Request coordination, correlation and recovery |

ProductInstallation is a working model name for the Product Instance described in Domain Architecture v0.2; the distinction, if any, remains to be validated. Context ownership follows the candidate Context Map. Orchestration does not transfer ownership of domain rules.

```mermaid
flowchart TD
    SF[Service Fulfillment]
    subgraph PL[Product Lifecycle]
        PI[ProductInstallation]
    end
    subgraph ENV[Environment]
        EC[EnvironmentCapacity]
        CR[CapacityReservation - candidate internal entity]
        EC --- CR
    end
    SF -->|Lifecycle commands| PI
    SF -->|Reservation commands| EC
    SF --> EX[Deployment execution boundary]
    EC -.->|Scoped authority and revocation| EX
    EX --> INF[Execution systems]
    INF -.->|Observed evidence| REC[Reconciliation capability]
    REC -.->|Recovery commands| EC
    REC -.->|Lifecycle evidence| PI
```

Arrows represent conceptual interactions, not prescribed synchronous calls or deployment units.

## 3. ProductInstallation

Candidate identity: installationId, referencing product and environment identifiers. Candidate value objects include ProductVersion and InstallationConfig, subject to immutability and equality semantics. Transition history and deployment evidence are candidate associated concepts; their retention and storage boundaries remain open.

Candidate behaviors: requestUpgrade, beginDeployment, recordDeploymentResult, applyReadinessAssessment.

Candidate invariants:

- Identity is immutable.
- Lifecycle transitions follow permitted state transitions; incompatible lifecycle operations cannot be active simultaneously.
- A deployment result or readiness assessment must correlate to the applicable installation and operation generation.
- A positive readiness transition requires an applicable assessment satisfying mandatory criteria and freshness requirements.

Lifecycle status and operational readiness are separate candidate dimensions. INSTALLED does not imply READY. Deployment success, applied version and last known good version require distinct semantics; whether upgrade completion requires readiness remains open.

Readiness evidence is supplied by an evaluation capability; Product Lifecycle controls state transitions. The aggregate cannot guarantee continuous external database or workload health. Represent readiness as an assessment with observation time, generation and validity information; expired or unknown evidence must not be represented as current verified health. Criteria ownership remains open (Context Map OD-04/05).

## 4. EnvironmentCapacity

Assume a strict reservable CPU budget per capacity pool for this design. This is a logical allocation budget, not a claim about actual Kubernetes CPU consumption.

Candidate invariant: total capacity charged to active or not-yet-safely-released reservations must not exceed the reservable budget. A budget reduction must also preserve this invariant or follow an explicitly modeled exception process.

CapacityReservation candidate fields: reservationId, operationId, installationId, capacityPoolId, requestedCPU, status, expiresAt and authority generation.

Candidate lifecycle:

```mermaid
stateDiagram-v2
    [*] --> RESERVED
    RESERVED --> ALLOCATED: Confirm allocation
    RESERVED --> EXPIRED: Lease expires
    RESERVED --> RELEASING: Cancel
    EXPIRED --> RELEASING: Recover
    ALLOCATED --> RELEASING: Decommission
    RELEASING --> RELEASED: Safe release confirmed
    RELEASED --> [*]
```

EXPIRED and RELEASING remain charged until safe release. ALLOCATED represents committed allocation; it must not be reclaimed merely because a pre-deployment lease expired or a workload is NOT_READY.

CapacityReservation may be an internal entity or a separately modeled aggregate. In either case the authoritative accounting operation must preserve the capacity invariant atomically. Avoid independently mutable counters and reservations without an explicit consistency protocol.

## 5. Local transactional consistency

For a pool of 100 CPU with 80 already charged, two concurrent requests for 15 CPU cannot both succeed.

Capacity validation, reservation creation and idempotency recording must form one atomic business effect. Candidate mechanisms include optimistic concurrency with expected versions, pessimistic locking or atomic conditional updates. On a conflict, reload and reevaluate the business rule before retrying.

Keep aggregate boundaries small enough to avoid unnecessary contention, while preserving the invariants requiring immediate consistency. Independent ProductInstallation aggregates do not eliminate the need to coordinate shared capacity.

## 6. Idempotency and distributed failure

Service Fulfillment may fail after Environment commits a reservation but before confirmation is persisted. A retry must not create another allocation for the same logical reservation operation.

- Persist a stable operation identifier before dispatch and reuse it across retries.
- Scope uniqueness to the owning operation and capacity authority; bind the identifier to the original request parameters.
- Atomically persist the reservation effect and deduplication record. Concurrent duplicate requests return the existing outcome or current reservation state; mismatched parameters are rejected.
- An expired or released reservation is not revived by replay. A new authorized reservation attempt requires a distinct operation identity and fresh capacity evaluation.
- Retain deduplication information for the supported replay horizon; define handling of older requests.

Acknowledgments, retries, message retention and dead-letter queues do not establish exactly-once business effects. The same requirement applies to synchronous API retries. Workflow state must support durable correlation and recovery.

## 7. Lease, recovery and reconciliation

Lease expiry indicates that an authority is no longer eligible for new use; it is not proof that external effects have stopped.

A reconciliation capability compares authoritative reservations, workflow state and observed infrastructure state. It submits commands to domain owners rather than modifying aggregate state directly.

| Observation | Candidate recovery |
| --- | --- |
| Confirmation lost, reservation still valid | Recover existing reservation outcome |
| Expired reservation, no workloads and no possible outstanding effects | Revoke authority and complete safe release |
| Workloads or pending execution remain | Retain accounting; reconcile or compensate |
| Evidence unavailable or inconclusive | Retain accounting; retry or escalate |

A dead-lettered request alone is not grounds for releasing capacity. Recovery commands must be idempotent and tolerate concurrent workflow activity.

## 8. Stale authority and execution enforcement

A suspended workflow can resume after its reservation has expired and capacity has been reassigned. A prior validity check is insufficient because state can change between check and use (TOCTOU).

Candidate solution: scoped fencing tokens or equivalent revocable execution authority. Bind authority to the reservation, installation, permitted action and relevant generation. Reject obsolete or revoked authority at the effective side-effect boundary. A global latest-token check across unrelated reservations would incorrectly invalidate independent allocations.

Environment owns reservation authority; Product Lifecycle owns lifecycle transitions; the execution boundary enforces authority for external effects.

Required safety property: capacity must not be reassigned while an old authority can still produce incompatible effects. Coordinate revocation with admission of new operations and completion, cancellation or compensation of in-flight operations. Account for delayed GitOps reconciliation, retries and alternative write paths. A token or remote preflight check alone does not establish this property.

Deployment controllers, admission controls and serialized execution gates are implementation candidates, not selected solutions. Fail closed for new protected effects when authority cannot be established; define recovery and availability trade-offs.

## 9. Validation scenarios

| Scenario | Required outcome |
| --- | --- |
| Concurrent reservations exceed remaining capacity | At most the feasible allocation commits |
| Commit succeeds but confirmation is lost | Replay does not double-charge capacity |
| Concurrent retries with same operation identity | One logical reservation effect |
| Same identity with different parameters | Reject conflicting request |
| Readiness result from prior generation | No invalid readiness transition |
| Expired lease with uncertain infrastructure state | Capacity remains charged |
| Old worker resumes after reassignment | Obsolete execution authority rejected |
| Revocation races with in-flight or delayed GitOps work | No unsafe reassignment; outstanding effects resolved |
| Independent valid reservations coexist | Unrelated authority remains valid |

These are acceptance criteria for future design validation, not executed test results.

## 10. Open architectural decisions

| ID | Decision |
| --- | --- |
| AG-01 | Final Product Instance / ProductInstallation terminology and aggregate boundaries |
| AG-02 | Lifecycle, readiness, applied version and upgrade completion semantics |
| AG-03 | Capacity pool granularity, resource dimensions and reservation entity versus aggregate |
| AG-04 | Persistence, concurrency and deduplication implementation |
| AG-05 | Lease duration, renewal, expiry, compensation and recovery ownership |
| AG-06 | Execution authority scope, revocation protocol and enforcement across GitOps and other paths |
| AG-07 | Workflow persistence, integration contracts and synchronous/asynchronous consistency |
| AG-08 | Reconciliation evidence, freshness, escalation and audit requirements |

## 11. Review and evolution

Validate the candidate model with domain stakeholders and failure-oriented architecture reviews. Record accepted decisions separately and reconcile them with the Context Map and Domain Architecture v0.3. This document does not finalize the architecture or close the consolidation work.

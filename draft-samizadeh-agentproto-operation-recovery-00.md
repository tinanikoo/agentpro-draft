---
title: Dialog Continuity and Operation Recovery Across Agent Protocol Boundaries
abbrev: Cross-Protocol Dialog Recovery
docname: draft-samizadeh-agentproto-operation-recovery-00
cat: info
wg: Agent Communication Protocols
ipr: trust200902
submissiontype: IETF
kw: [agent communication, dialog continuity, mediator recovery, interoperability]
stand_alone: yes
pi: [toc, sortrefs, symrefs]
author:
  - ins: T. Samizadeh
    name: Tina Samizadeh
    org: fortiss GmbH
    street: Guerickestr. 25
    city: Munich
    code: '80805'
    country: Germany
    email: samizadeh@fortiss.org
normative:
  RFC2119:
  RFC8174:
informative:
  RFC9110:
  RFC9111:
  RFC7662:
  RFC9000:
  RFC8693:
  RFC9700:
  I-D.ietf-agentproto-usecases-requirements:
  I-D.manyfolks-agentproto-arch:
  I-D.elekula-agentproto-linked-dialog:
  I-D.schrock-agent-operation-continuity:
  I-D.ding-agentproto-verif-exec-contr-reqs:
  I-D.mpsb-agntcy-slim:
  A2A:
    title: Agent2Agent Protocol Specification, Version 1.0
    target: https://a2a-protocol.org/v1.0.0/specification/
  MCP:
    title: Model Context Protocol, Revision 2026-07-28, Changelog
    target: https://modelcontextprotocol.io/specification/2026-07-28/changelog
    date: 2026-07-28
  MCP-Transport:
    title: Model Context Protocol, Revision 2025-11-25, Transport Resumability and Redelivery
    target: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports#resumability-and-redelivery
    date: 2025-11-25
  Garg-2026:
    title: "Re: Revised architecture draft: draft-manyfolks-agentproto-arch-01"
    author:
      - ins: A. Garg
        name: Arjun Garg
    date: 2026-12-19
    target: https://mailarchive.ietf.org/arch/msg/agentproto/MTArCTcnFKzRiNwbhQjkQmbBsEQ/
  Bu-2026:
    title: "Re: Revised architecture draft: draft-manyfolks-agentproto-arch-01"
    author:
      - ins: S. Bu
        name: Songbo Bu
    date: 2026-12-24
    target: https://mailarchive.ietf.org/arch/msg/agentproto/moTp3ndILMKsKbvkvefwV7adOOU/
  Akhtanin-2026:
    title: "Re: Revised architecture draft: draft-manyfolks-agentproto-arch-01"
    author:
      - ins: A. Akhtanin
        name: Andrii Akhtanin
    date: 2026-12-28
    target: https://mailarchive.ietf.org/arch/msg/agentproto/SBKTz7rSspqxRr-WjI_pTimIAZg/
  Elekula-2026:
    title: AGENTPROTO mailing list discussion of independent agents and conflicting commitments
    author:
      - ins: Elekula
    date: 2026-12-27
    target: https://mailarchive.ietf.org/arch/msg/agentproto/jbw_Pkge6ZwVZBNhYYrDnLcQC2c/
  Idempotency-Key:
    title: The Idempotency-Key HTTP Header Field
    target: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
    rc: Work in Progress, Internet-Draft
--- abstract

An agentic dialog may cross several protocol and administrative boundaries through a mediator. Following a mediator failure, the upstream dialog can be recovered while the original downstream dialog cannot be recovered or verified. The distinction between continuing the original downstream dialog and establishing a related successor dialog is important for communicating the extent of recovery. This document examines that distinction using A2A, the Model Context Protocol (MCP), and Secure Low-Latency Interactive Messaging (SLIM). It presents an industrial maintenance use case, identifies the information needed to characterize continuity across a protocol translation boundary, and separates dialog continuity from authorization to access previous messages and evidence of an external operation outcome. This document is intended as informational input to the Agent Communication Protocols architecture. It defines no new protocol or application-level execution guarantee.

--- middle

# Introduction

Agentic systems increasingly combine agents, tools, and external services through different communication protocols. A mediator may translate communication contexts and identifiers between these protocols, and each side may maintain its own lifecycle state. If the mediator becomes unavailable, a replacement may recover the upstream context but have limited information about the associated downstream context.

The AGENTPROTO working group's use-case and requirements document (version -01 of {{?I-D.ietf-agentproto-usecases-requirements}}) addresses mediation between protocols. In particular, B5-2 concerns continuation through a replacement mediator, while B5-3 concerns correlation across a translation boundary. The candidate architecture (version -01 of {{?I-D.manyfolks-agentproto-arch}}) separately discusses identifiers, relationships between dialogs, resumption, and recovery.

This memo examines the interaction of those requirements. A replacement mediator may recover the original downstream dialog, establish a new related dialog, or be unable to determine the relationship. Recovering upstream communication alone does not distinguish these situations. For a state-changing operation, each can also be associated with an unresolved external result.

The contribution of this document is a cross-protocol analysis of what a mediator can reliably report about downstream dialog continuity, with illustrative examples of the information available at each protocol layer. It does not propose a new dialog relationship vocabulary.

# Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all capitals, as shown here.

This document is Informational; it does not define new normative protocol requirements.

# Problem Statement and Alignment with AGENTPROTO Goals

The problem addressed in this document is how to characterize recovery across a protocol translation boundary when a mediator becomes unavailable. Re-establishing the upstream exchange alone does not establish whether the same downstream dialog is available, a related successor has been established, or there is insufficient evidence to determine the relationship. This matters for use cases requiring continuity after mediator replacement (B5-2) and correlation across mediated protocol boundaries (B5-3), as described in {{I-D.ietf-agentproto-usecases-requirements}}.

The analysis is intended to inform the candidate architecture {{I-D.manyfolks-agentproto-arch}} by distinguishing protocol-level continuity, authorized access to earlier dialog data, and evidence of the outcome of an external operation. It is not a proposed working-group decision or a specification of application execution semantics.

## Abbreviations

* ACP: Agent Communications Protocol (as used in the candidate IETF architecture)
* ADID: Agentic Dialog Identifier
* A2A: Agent2Agent Protocol
* MCP: Model Context Protocol
* SLIM: Secure Low-Latency Interactive Messaging
* HTTP: Hypertext Transfer Protocol
* WG: Working Group

## Terminology

The terms in this section are used for analysis, not as new normative protocol fields or requirements.

- **Agentic dialog:** an interaction and associated dialog context as described in the candidate AGENTPROTO architecture, independent of any particular transport connection.
- **ADID:** an Agentic Dialog Identifier in that architecture. A native protocol identifier (such as an A2A context ID) is not automatically an ADID.
- **Mediator:** a component that translates or correlates communication across two protocol boundaries. An agent acting as a mediator may also delegate work.
- **Replacement mediator:** an instance that takes over mediation after failure or handoff. Instance replacement is distinct from replacement of a dialog participant or of a dialog itself.
- **Original downstream dialog:** the downstream dialog associated with the upstream dialog before interruption.
- **Successor dialog:** a distinct dialog established to continue or replace the work of another dialog, where that relationship can be established. It is not necessarily a resumed original dialog and does not imply that the original dialog has terminated.
- **Task:** a unit of work exposed by an application or agent protocol. A task may belong to a larger context.
- **Operation:** a specific externally executed action, for example creation of a work order.
- **Verified operation outcome:** an outcome established using authorized evidence from an appropriate source. Message delivery, task status, and prior response validity have their own semantics and do not necessarily establish this outcome.
- **Unresolved:** available evidence is insufficient to establish the relevant assertion. This differs from evidence that the asserted relationship or outcome is false.

A protocol-level message, context, task, session, and operation can have different identifiers, issuers, scopes, and lifetimes. They are treated separately throughout this document.

## Scope and Non-Goals

In scope are dialog correlation and recovery across a protocol translation boundary, the meaning of reported continuation after a mediator is replaced, and limits on what can be inferred from native protocol identifiers and signals. Authorization and operation-result availability are considered insofar as they constrain those reports.

This memo does not specify a new credential system, a universal identifier, a receipt or audit format, storage and reconciliation procedures, exactly-once execution, application retry or compensation policy, or how independently authorized agents coordinate concurrent operations. In particular, application state lookup and benchmarking are not proposed as new AGENTPROTO requirements.

# Motivating Use Case: Industrial Maintenance
{: #use-case}

An industrial monitoring agent detects a condition requiring maintenance. It delegates creation of a maintenance work order to another agent or mediator, which invokes a tool provided by a maintenance management service. The service may create a durable work order before a response is delivered.

An illustrative deployment has an A2A upstream hop and an MCP downstream tool invocation. Diagram references U and D denote logical dialog contexts maintained by the deployment, not identifiers defined by A2A or MCP.

~~~~~~~~~~
  Monitoring agent
        |
        | A2A: context C, task T
        | upstream dialog U
        v
  Mediator M
        |
        | MCP: tools/call
        | downstream context D (if tracked)
        v
  Tool / maintenance service --- durable work order W
~~~~~~~~~~
{: #maintenance-architecture title="Illustrative mediated maintenance architecture"}

Suppose M becomes unavailable after forwarding the request. The replacement M' can re-associate with U. Several downstream situations are possible:

1. M' recovers D and verifies its association with U. The same downstream dialog is available.
2. D cannot be resumed, and M' establishes D2. Evidence establishes that D2 continues or replaces the work associated with D. The new downstream dialog is a successor, not D itself.
3. M' can communicate with the tool, but cannot recover the earlier association or establish whether a current context is related to D. Downstream continuity is unresolved.
4. Evidence establishes that the current context is unrelated to D. Upstream recovery has not continued the original downstream dialog in this case.

In an additional variation, M' may receive an authorized progress summary but may no longer be allowed to read the original input. The summary can be useful without granting access to the prior messages. Conversely, establishing that M' can read prior messages does not prove that W was created.

A further variation concerns cancellation. After mediator replacement, the maintenance service may confirm that it has stopped the remaining work, without establishing whether it had already recorded W. This illustrates the distinction raised in the December 28 discussion of Section 6.1.7 ({{Akhtanin-2026}}): a confirmation about future activity is not evidence that no earlier external effect occurred. The outcome remains unresolved in the absence of sufficient authorized evidence, independently of the downstream dialog relationship.

These cases motivate describing recovery at a specific boundary rather than treating a re-established connection or task as evidence of end-to-end continuity.

# Analysis of Recovery Semantics
{: #recovery}

## Independent questions

Three questions arise after mediator replacement:

1. **Dialog relationship:** Has the original downstream dialog been recovered, has a distinct successor been established, is the current dialog demonstrably unrelated, or is the relationship unresolved?
2. **Access:** Is the replacement currently authorized to resolve or receive the particular correlation information or earlier input/output it needs?
3. **Operation outcome:** Is there sufficient authorized evidence to establish whether the external operation took effect?

The answers are independent. For instance, an original dialog can resume even though an application operation outcome remains unknown; a successor dialog may have access to a previously confirmed outcome without possessing the original input.

An unresolved verification result differs from a negative verification result. A missing record or unavailable verifier does not establish that the earlier dialog did not exist, that an operation failed, or that it is safe to repeat that operation.

## Reporting the scope of continuity

The following table illustrates analytical outcomes for a recovered upstream dialog. The labels are explanatory, not proposed wire-level enumerations.

| Downstream observation | Evidence necessary to characterize it | Interpretation |
|---|---|---|
| Original recovered | The earlier and current scoped references identify the same downstream dialog, and the recovered association with U can be established. | Original dialog continuity at this boundary. |
| Related successor | A distinct downstream reference and an established continuation or replacement relationship to the earlier context. | Linked continuation of work; not resumption of the same dialog. |
| Unrelated | Evidence establishes that the new downstream context does not continue the earlier one. | No downstream continuation through that context. |
| Unresolved | The prior reference, association, or permitted evidence is missing, ambiguous or cannot be verified. | No justified claim of same or successor. |

The distinction is local to the specified boundary. In a chain with further mediators, an assertion about one boundary does not automatically establish continuity beyond it.

## Information needed for an interpretable report

Where a deployment supports such a report, the following information helps a receiver interpret it:

- The scope of the upstream context and the downstream context being discussed, including the protocol layer and reference authority.
- A reference to the original downstream context and, where a successor exists, the current context, or a suitable scoped representation of those references.
- Whether the relationship was established, rejected on evidence, or could not be established; the report should not imply more continuity than its evidence supports.
- The provenance and applicability of the supporting evidence, within the recipient's authorized view.

These items describe the information needed to interpret a report. They do not prescribe its representation, new identifier types, or how a mediator persists mappings. A receiving participant need not receive the original tool arguments or a globally visible identifier solely to learn that a relationship was established. If the necessary correlation is not supported or its evidence cannot be disclosed, an unresolved report may be the only appropriate externally visible result.

# Protocol Comparison

The comparison uses A2A 1.0 ({{A2A}}), MCP revision 2026-07-28 ({{MCP}}), and SLIM [draft -03](https://datatracker.ietf.org/doc/html/draft-mpsb-agntcy-slim-03) ({{?I-D.mpsb-agntcy-slim}}). These technologies have different roles; SLIM is a messaging substrate, not an alternative to an agent task or tool invocation API. Each row concerns evidence at that layer and not a claim of native AGENTPROTO interoperability.

| Layer and protocol | Native context or result evidence | Limitation for mediator recovery |
|---|---|---|
| A2A (agent task) | A known context can group related interactions; task retrieval and subscription can expose an accessible task's state. Message IDs may be used for duplicate-message detection. | A known context or task at one server does not establish an association with another protocol's downstream context, or whether the underlying operation took effect. |
| MCP (tool invocation) | A tools/call result, explicit application/server-issued handles if provided, or a negotiated Tasks extension can convey invocation or task state. | The core protocol has no universal cross-call dialog identifier or guarantee of recovering an arbitrary tool effect. Losing the first response may also lose a server-issued reference. |
| SLIM (messaging substrate) | Session and configured delivery mechanisms can carry interaction traffic and delivery-related evidence. | A resumed session or delivered message is not proof of continuity of the application dialog carried over it, authorization to retrieve earlier payloads, or an external result. |

MCP revision 2026-07-28 removed protocol-level Streamable HTTP sessions and introduced explicit state handles where an application needs cross-call state; its redesigned Tasks facility moved to an extension. Older deployments using MCP 2025-11-25 ({{MCP-Transport}}) have different transport replay behavior. Therefore a comparison should pin the revision and negotiated extension or binding rather than assume that all MCP deployments expose equivalent state.

If MCP has no appropriate downstream dialog abstraction in a particular deployment, D represents context tracked by the mediation layer, if available. The analysis does not manufacture a native MCP dialog or assert that an MCP invocation ID is an ADID. Similarly, an A2A context ID, a task ID and a SLIM session ID refer to their respective protocol constructs, not interchangeable identifiers.

For each mapping, the relevant questions are: who issued the reference, which context it denotes, what lifetime and access constraints apply, whether the mapping survives mediator replacement, and what the native protocol actually confirms.

# Relationship to AGENTPROTO Work and Existing Proposals

## Working group requirements and architecture

The WG use-cases and requirements document [version -01](https://datatracker.ietf.org/doc/html/draft-ietf-agentproto-usecases-requirements-01) ({{?I-D.ietf-agentproto-usecases-requirements}}) includes the example of uncertain hotel-booking execution in Section 4.2.3 and resumption requirements B1-6 to B1-8 in Section 4.2.4. It addresses mediator replacement and correlation in B5-2 and B5-3 (Section 4.5.4). This memo uses the latter requirements as its main architectural context, rather than proposing outcome lookup or a general retry mechanism.

The candidate architecture [version -01](https://datatracker.ietf.org/doc/html/draft-manyfolks-agentproto-arch-01) ({{?I-D.manyfolks-agentproto-arch}}) provides a persistent ADID abstraction in Section 6.1.1 and illustrative typed relationships in Section 6.1.2. It also addresses lifecycle management (6.1.3), recovery (6.1.5), and delegation (6.2). Typed relationships represent correlation, not authority to resolve another dialog. The architecture is an individual Internet-Draft, not an adopted WG architecture at the time of this analysis.

The December 19 discussion by Arjun Garg ({{Garg-2026}}) already identifies the case of replacement-mediator recovery on one side without continuation on the other. The December 24 patch proposed by Songbo Bu ({{Bu-2026}}) addresses authorization to disclose earlier input/output to a new client instance in Section 6.1.5; its local example allows continued work and receipt of a summary without access to the original input. These are contributor proposals and not adopted text. This memo builds on these ideas by examining what native protocol evidence can support a same-versus-successor distinction at a translation boundary, including the unresolved case.

## Related individual Internet-Drafts

{{?I-D.elekula-agentproto-linked-dialog}} ([version -02](https://datatracker.ietf.org/doc/html/draft-elekula-agentproto-linked-dialog-02)) considers privacy-preserving verification of relationships between dialogs across trust boundaries. It is closely related to correlation evidence. This memo does not define a competing verification mechanism.

{{?I-D.schrock-agent-operation-continuity}} ([version -00](https://datatracker.ietf.org/doc/html/draft-schrock-agent-operation-continuity-00)) considers stable operation occurrence identity and unresolved provider outcomes when an executor is replaced. Its synthetic recovery cases distinguish failure before provider entry from failure after entry and before acknowledgement. Provider entry is not itself proof of a committed effect. This work addresses application-operation continuity; the present memo focuses on dialog correlation across a mediation boundary instead.

{{?I-D.ding-agentproto-verif-exec-contr-reqs}} ([version -00](https://datatracker.ietf.org/doc/html/draft-ding-agentproto-verif-exec-contr-reqs-00)) considers attenuation of delegated capabilities, evidence about tool responses, and failure and termination semantics. That work provides related context for interpreting operation evidence, rather than motivation to introduce another application-result contract here.

Other individual proposals explore mailbox receipts, MCP transport bindings and coordinated reservations. In particular, the December 27 discussion of independently authorized reservation agents ({{Elekula-2026}}) highlights that a per-operation deduplication guarantee cannot ensure one commitment per user intent across different requests. This is a separate coordination problem and remains outside the scope of this memo.

## Candidate architectural clarification

The following text is offered for consideration in the recovery discussion (Section 6.1.5 of the candidate architecture), in conjunction with B5-2 and B5-3:

> When a mediator is replaced, successful resumption of the upstream dialog does not establish downstream continuity. Where downstream continuity can be established, the reported recovery scope distinguishes resumption of the original downstream dialog from establishment of a related successor dialog. When the relationship cannot be established from authorized evidence, downstream continuity remains unresolved.

This is proposed explanatory text, not an assertion that the WG has accepted it. The proposal does not add a relationship type or require disclosure of previous messages. It leaves the representation of authorized evidence and the mapping to native protocol contexts for further architectural and protocol-design discussion.

# Applicability of Existing IETF Work

- {{?RFC9000}} describes the QUIC transport, including connection migration. Transport continuity is not proof of agentic dialog continuity.
- {{?RFC9110}}, Sections 9.2.2 and 15.3.3, provides the HTTP framework for idempotent methods and accepted-but-not-completed requests. These semantics do not establish the external effect of an arbitrary tool invocation or make retries safe.
- {{?RFC8693}} and {{?RFC9700}} provide relevant OAuth token exchange and security considerations when access is scoped or delegated. Current authorization to retrieve information and evidence of a past operation are different questions.
- {{?RFC9111}} and {{?RFC7662}} provide relevant precedents for HTTP cache validity and checking token activity. They do not make a previously valid response current or automatically authorize its reuse across principals.

The HTTP Idempotency-Key header work ({{Idempotency-Key}}) is an Internet-Draft, not an RFC, and is relevant to the separate problem of application-operation deduplication.

# Illustrative Validation Scenarios (Informative)

The scenarios in {{use-case}} provide examples against which the architectural distinction can be reviewed. A separate experimental study could exercise an A2A-to-MCP mediator with a controlled work-order service. It would compare the original context being available, a linked successor being established, and the earlier mapping being missing or inaccessible, while independently varying the availability of operation-outcome evidence.

A controlled service record could distinguish an action that committed from one that did not, without assuming that absence from a status lookup is proof of non-execution. A direct MCP reference path and a stable-operation-key idempotent retry control would help isolate mediation and application effects. Such an experiment could measure duplicate committed work orders, time to verification, and cases that remain unresolved by a defined deadline. These are research measurements, not AGENTPROTO protocol requirements. No experimental results are reported by this Internet-Draft.

# Open Questions

- Which permitted information is sufficient for a replacement mediator to establish the original versus successor distinction?
- Can a native protocol mapping be re-established after mediator failure without exposing the upstream ADID to every downstream participant?
- When a native protocol has no equivalent dialog abstraction, how should the mediator express the boundary of what was actually recovered?
- How can a receiver distinguish incomplete verification from a failed relationship check without leaking information it is not entitled to access?

# IANA Considerations

This document has no IANA actions.

# Security Considerations

Recovery can cross instance and administrative boundaries. Authentication of an instance as belonging to an agent or service does not by itself establish the instance's authorization for a specific dialog or for access to previous messages. The scope and provenance of references and relationships need consideration when reported across domains. A recipient unable to verify an association cannot treat it as established.

A stale or forged continuity assertion could mislead an orchestrator about the state of delegated work. An established relationship alone confers neither authority to resolve its associated context nor permission to issue another action. Consider replay, stale evidence, revocation, cross-domain identifier collision and unauthorized linkage. Disambiguation of contexts must not be used to circumvent current authorization.

An application may separately protect against repeated external effects. Recovery status and operation status must not be interpreted as implicit authorization to retry. Guarantees about external execution remain outside the scope of this document.

# Privacy Considerations

Persistent references and relationship metadata enable correlation across interactions and may reveal sensitive associations. Information exposed during recovery should be limited to what is needed and permitted for the specific purpose. In particular, permission to receive a status summary does not necessarily permit disclosure of earlier input, output or upstream identifiers. A mediator should avoid revealing the existence of restricted contexts to unauthorized parties; an externally visible unresolved status may be more appropriate than a detailed explanation.

--- back

# Acknowledgements
{:unnumbered}

The author thanks the participants in the AGENTPROTO discussions for their contributions on mediator recovery, dialog relationships, and authorization. The proposals cited here remain their respective contributors' work.

# Change Log

Since the initial working copy (unsubmitted -00):

* Established the problem statement and scope for mediated dialog recovery.
* Organized terminology, abbreviations, related IETF work, and illustrative validation scenarios.
* Aligned the document structure with the author's prior CNI Internet-Draft.

This change log is intended to be removed before publication as an RFC.

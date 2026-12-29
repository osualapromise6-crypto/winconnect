# WinConnect Protocol Requirements

**Document status:** Phase 1.3.1 — Protocol Requirements and Design Foundations  
**Scope:** Logical communication requirements; not a wire protocol, message schema, or implementation specification.  
**Authority:** The approved [Product Requirements](../architecture/PRODUCT_REQUIREMENTS.md) and Phase 1.2 architecture documents remain authoritative. This document derives protocol requirements from them and does not supersede them.

## Decision status

Every protocol statement is classified as one of the following:

- **Confirmed architectural constraint:** An approved technology or boundary that protocol design must preserve.
- **Proposed protocol requirement:** A behavior or requirement proposed by the approved product and architecture documents. It guides later design but does not select an implementation.
- **Unresolved decision:** A question that a later protocol, security, product, or deployment phase must settle.

An item described as proposed is not thereby a confirmed product feature. In particular, the V1 feature baseline remains proposed, and file transfer remains conditional on a separate scope decision.

## A. Purpose and scope

### Purpose

**Proposed protocol requirement:** WinConnect needs a shared communication contract so its Android application and Windows agent interpret supported operations, outcomes, authorization failures, and compatibility consistently. Without a common contract, independently implemented clients could disagree about operation meaning or report different results for the same interaction.

**Confirmed architectural constraint:** The contract is implemented by two platform applications: the Kotlin and Jetpack Compose Android application and the Go Windows agent. Each is a modular monolith; the shared protocol is a boundary between these applications, not a separately deployed service.

**Proposed protocol requirement:** The Android client owns user intent, interaction presentation, device and connection status presentation, and client-side request/response handling. The Windows agent owns paired-device authority, validates and authorizes protected requests, and performs only approved Windows operations. **Confirmed V1 requirement:** Windows-side approval is required for every new Android device and must be associated with the specific device being paired. Neither endpoint may independently add capabilities outside the agreed contract.

**Proposed protocol requirement:** A stable, explicit contract should let two developers implement the Android client and Windows agent independently. It should define operation categories, expected request and outcome behavior, validation expectations, error semantics, and compatibility requirements before implementation-specific schemas are selected. Shared examples or conformance tests may be designed later; they are not established by this document.

### Scope boundary

**Proposed protocol requirement:** This document establishes logical requirements for discovery-to-connection boundaries, pairing, authenticated sessions, supported product operations, errors, lifecycle, and compatibility. It does not define exact message names, JSON or binary schemas, ports, TLS parameters, credential formats, or cryptographic mechanisms.

**Confirmed architectural constraint:** mDNS discovery is distinct from authenticated application communication. Discovery identifies candidates only and does not establish identity, pairing, authentication, or authorization.

**Confirmed architectural constraint:** HTTPS over TLS is reserved for file transfer only if file transfer is separately approved for a later scope. A detailed transfer protocol is outside this document.

## B. Protocol design principles

| Principle | Classification | Requirement |
| --- | --- | --- |
| Explicit and predictable communication | Proposed protocol requirement | Supported operations, expected outcomes, rejection behavior, and state changes must be unambiguous to both endpoints. |
| Local-network-first operation | Confirmed architectural constraint | Core V1 workflows must not require Internet access, an account, or a cloud service. Wi-Fi is the primary transport. |
| Secure communication | Confirmed architectural constraint | Real-time application communication uses WebSocket over TLS. Peer authentication and identity verification are required before protected operations; mechanisms remain unresolved. |
| Explicit authentication and authorization | Proposed protocol requirement | Authentication establishes the peer/session context; authorization is evaluated for each protected operation. Network presence or transport connectivity alone grants neither. |
| Clear request and response behavior | Proposed protocol requirement | Outcomes must be attributable to the relevant operation and accurately distinguish completion, rejection, and an unknown or pending result. Exact correlation and outcome representations remain unresolved. |
| Consistent error handling | Proposed protocol requirement | Both implementations must distinguish invalid, unauthorized, unsupported, expired, unavailable, and transport-failure conditions sufficiently to present safe and accurate outcomes. The final error taxonomy is unresolved. |
| Version compatibility | Proposed protocol requirement | Endpoints must identify and check protocol compatibility before relying on protected operations; incompatible peers must fail safely rather than guess or silently downgrade. |
| Extensibility without unnecessary complexity | Proposed protocol requirement | Later capabilities may be added through explicit compatibility rules. Unknown or unapproved operations must not be interpreted as existing capabilities or trigger execution. |
| Reliable connection-state handling | Proposed protocol requirement | Connection, authentication, session, and authorization state must be distinguishable. Interruption or reconnection must not make the client report a protected session as active without validation. |
| Bounded operations | Confirmed architectural constraint | The Windows agent exposes only approved product operations. Arbitrary remote shell, terminal, script, or code execution is prohibited. |
| Minimal disclosure | Proposed protocol requirement | Discovery, protocol outcomes, and monitoring expose only information needed for an approved workflow; sensitive data must not be included unnecessarily. |

## C. Communication transports

| Communication purpose | Direction and role | Classification | Boundary |
| --- | --- | --- | --- |
| Primary connectivity | Android and Windows agent communicate over Wi-Fi for V1. | Confirmed architectural constraint | Local network reachability is not proof of identity or authorization. |
| Local discovery | Windows agent advertises availability and Android browses candidates using mDNS. | Confirmed architectural constraint | Discovery is a presence mechanism. Advertisements are untrusted and must not carry credentials or sensitive PC status. mDNS does not authenticate peers or authorize operations. |
| Real-time application communication | Android and Windows agent use WebSocket over TLS for supported interactive operations and monitoring. | Confirmed architectural constraint | Authentication, peer verification, session validity, and per-operation authorization are required before protected operations. Protocol and security details are unresolved. |
| Conditional file transfer | If separately approved for V1 or a later scope, file bytes use HTTPS over TLS. | Confirmed architectural constraint | Transfer authorization, request/response behavior, storage, and lifecycle require separate design. File transfer is not a baseline V1 protocol feature. |
| BLE | Possible future secondary connectivity. | Confirmed architectural constraint | BLE is not required for the first usable release. It must not be presented as fallback until separate feasibility and security assessments validate it. |

**Proposed protocol requirement:** The protocol must not confuse discovery with application communication. A discovered address or advertised name is only a candidate input; protected communication must independently verify the intended peer and establish an authorized session.

**Unresolved decision:** Listener ports, service records, address selection, connection parameters, TLS configuration, and network/firewall details are reserved for later protocol, security, and deployment design.

## D. Protocol participants and responsibilities

| Participant or boundary | Logical responsibility | Classification |
| --- | --- | --- |
| Android application | Initiates user-directed discovery, pairing, connection, and feature requests; presents paired-device and connection state; presents authoritative outcomes; owns local forget and remote revocation requests and pending/unconfirmed presentation. It must not treat discovery as trust or report an unconfirmed operation as successful. | Proposed protocol requirement, consistent with approved component ownership |
| Windows agent | Advertises availability; handles pairing requests and explicit Windows-side approval; owns Windows-side paired-device authority; authenticates peers, validates sessions, authorizes each operation, and dispatches only approved product operations. | Confirmed V1 requirement for approval; other responsibilities are proposed protocol requirements consistent with approved component ownership |
| Discovery mechanism | Supplies untrusted candidate agent information to Android. | Confirmed architectural constraint: mDNS |
| Pairing and identity boundary | Requires explicit Windows-PC-user approval for every new Android device before pairing completes, associated with the specific device being paired. Identity checks must bind approval to the intended peer before a trusted relationship is established. | Confirmed V1 requirement; exact approval ceremony and identity mechanisms are unresolved |
| Session management | Represents connection and authenticated session state, expiry, rejection, and reauthentication outcomes. | Proposed protocol requirement; session policy and mechanism are unresolved |
| Request validation and authorization boundary | Validates the request and peer/session context, operation permission, freshness, and duplicate/replay status as applicable before protected processing or state change. | Proposed protocol requirement; implementation and ordering details are unresolved |

**Proposed protocol requirement:** The Windows agent is authoritative for whether a remote peer may invoke Windows capabilities. The Android client may prevent inappropriate requests and present state, but client-side checks do not replace Windows-side authentication or authorization.

**Proposed protocol requirement:** Android device-management actions must preserve the distinction between local forget and remote revocation. The client may show a remote revocation as pending or unconfirmed until the Windows agent confirms that authorization has been invalidated.

**Confirmed V1 requirement:** A previously paired Android device may reconnect without repeating initial pairing approval only if the Windows agent verifies its identity and confirms its authorization remains valid. A revoked or forgotten device must not regain access merely by reconnecting. Local forget remains distinct from remote revocation; stale discovery or device metadata cannot restore a trusted session, and a forgotten client must complete the applicable pairing and authorization checks before protected access.

**Unresolved decision:** The exact identity information available to each endpoint, Windows approval UI, pairing exchange, and source of authority for each local or remote management action require later design.

## E. Message categories

The categories below describe logical capabilities, not message names, fields, schemas, or a commitment that every operation is included in V1. Unless noted otherwise, these are **proposed protocol requirements** derived from the approved product and architecture documents.

| Category | Purpose and operations the eventual contract must support | Scope/status |
| --- | --- | --- |
| 1. Connection lifecycle | Represent connection establishment outcomes, active/disconnected state, orderly closure, interruption, and the need to re-establish a session. Keep transport connectivity distinct from authentication and authorization. | Proposed; detailed lifecycle and retry policy unresolved. |
| 2. Pairing and device identity | Support initiating a pairing request, exchanging the information needed to identify both peers, presenting every new Android device for explicit Windows-side approval or rejection, associating approval with that specific device, and reporting success or failure only after identity and pairing checks. Previously paired devices may reconnect without repeating initial approval only when identity verification succeeds and authorization remains valid. | Confirmed V1 approval requirement; ceremony, identity format, and mechanism unresolved. |
| 3. Authentication and session management | Support peer authentication, session establishment, session-validity outcomes, expiry, operation rejection for an expired session, reauthentication, and failure outcomes. Reconnection alone must not restore authorization. | Proposed session requirements; the reconnection authorization condition is confirmed. Credentials, session representation, and expiry policy are unresolved. |
| 4. Touchpad and mouse input | Support only bounded, approved pointer operations initiated by the Android touchpad/mouse UI, plus an outcome or rejection. | Proposed V1 baseline; input semantics and event handling unresolved. |
| 5. Keyboard and supported shortcuts | Support approved keyboard input and a specifically defined shortcut set; reject unsupported or unauthorized input. Keyboard data must never be interpreted as shell, script, or arbitrary code. | Proposed V1 baseline; exact input policy and shortcut allowlist unresolved. |
| 6. Media controls | Support the bounded media playback controls approved for V1 and report outcomes or unavailable/unsupported conditions. | Proposed V1 baseline; exact controls and platform behavior unresolved. |
| 7. PC monitoring requests and responses | Support a request for approved basic PC status and a corresponding status, error, or stale/unavailable outcome. If a continuing stream is later selected, define its authorization and update-freshness requirements separately from command validation. | Proposed V1 request/response baseline; monitoring fields, cadence, and stream decision unresolved. |
| 8. Device management and revocation | Support remote revocation of an intended paired-device identity, reporting confirmed, already-revoked, rejected, pending, or unconfirmed status as appropriate. Local forget remains a client-local action and is not a remote revocation message. | Proposed; duplicate/idempotency behavior and offline reconciliation unresolved. |
| 9. Error and rejection responses | Communicate invalid, unauthorized, expired, unsupported, unavailable, rejected, and processing/transport outcomes without implying success. Do not disclose sensitive information unnecessarily. | Proposed; taxonomy and representation unresolved. |
| 10. Protocol version negotiation and compatibility | Identify/check protocol compatibility and communicate whether the endpoints can safely use the required capabilities. Unsupported or incompatible peers must not proceed with protected operations. | Proposed; version representation and compatibility policy unresolved. |

**Confirmed architectural constraint:** File transfer is conditional and separate from the proposed first-usable-release baseline. Its eventual HTTPS-over-TLS transfer contract is not defined by these message categories.

**Confirmed architectural constraint:** No category may provide arbitrary shell, terminal, script, or code execution.

## F. Request and response requirements

The requirements in this section apply to operations that use the shared application protocol. They do not prescribe a wire encoding or message schema.

| Condition | Proposed protocol behavior |
| --- | --- |
| Request initiation | A request represents an explicit user action or an approved lifecycle action. The sender uses the active connection/session context appropriate to that operation. The request must be distinguishable from unrelated outcomes at the logical contract level; the correlation mechanism is unresolved. |
| Successful response | Report only an outcome supported by the agent's authoritative result. Distinguish an accepted request from a completed operation when those are not the same. Do not imply success when the result is unknown, pending, or unconfirmed. |
| Rejected request | Return an outcome indicating rejection at an appropriate level of detail. A rejected request must not invoke the protected operation or apply its requested state change. |
| Invalid request | Reject malformed, incomplete, inconsistent, stale, or otherwise invalid input before protected processing. Do not attempt to guess the sender's intent. Exact validity rules depend on later contract design. |
| Unsupported operation | Reject explicitly and do not reinterpret it as another operation, capability, shell command, or extension. |
| Duplicate request | Detect duplicate/replayed command requests before repeating protected effects. Repeated delivery must not restore revoked access or repeat unsafe state changes. Exact recognition, idempotency, and returned outcome are unresolved. |
| Expired session | Reject protected operations; keep them from executing; require the approved reauthentication flow. An expired session is not made valid by transport reconnection. |
| Timeout | Do not infer that a remote operation failed merely because its response was not received, and do not report it as successful. The caller presents an unknown, pending, or unconfirmed outcome where appropriate. Numeric timeout values and per-operation policy are unresolved. |
| Connection interruption | Mark the active connection/session state appropriately and prevent protected operations from being treated as authorized until the required connection, identity, and session checks succeed again. |
| Late response | Do not apply an outcome to a newer session, superseding user action, or no-longer-relevant view as though it were current. It may update state only when the response context remains valid and relevant; exact correlation and cancellation semantics are unresolved. |
| Reauthentication failure | Clear or invalidate active session state, keep protected features unavailable, and report a disconnected or unauthenticated outcome. |
| Remote revocation without confirmation | Keep the request pending/unconfirmed; do not report remote authorization as revoked until the agent confirms invalidation. Local forget does not imply remote revocation. |

**Proposed protocol requirement:** For state-changing operations, the protocol design must account for the case where an operation may have completed but its response was lost. Retry behavior must not blindly repeat effects; later design must define safe retry, duplicate recognition, and reconciliation per operation.

## G. Security requirements

These are protocol requirements, not cryptographic implementation choices.

| Requirement | Classification | Expected behavior |
| --- | --- | --- |
| Peer identity verification | Proposed protocol requirement | Verify the expected peer during connection establishment; do not use mDNS names, IP addresses, or LAN presence as identity proof. |
| Explicit Windows-side pairing approval | Confirmed V1 requirement | Every new Android device must receive explicit Windows-PC-user approval before pairing completes. Approval is associated with the specific device being paired. Discovery through mDNS is not approval, authentication, or authorization. The exact ceremony and identity-verification method remain unresolved. |
| Authentication before protected operations | Proposed protocol requirement; reconnection condition is confirmed V1 behavior | Establish and validate the peer/session context before protected controls, monitoring requests, or remote revocation. Previously paired devices may reconnect without repeating initial pairing approval only if identity verification succeeds and authorization remains valid. Revoked or forgotten devices cannot regain access merely by reconnecting. Discovery and transport establishment alone are insufficient. |
| Per-operation authorization | Proposed protocol requirement | The Windows agent checks authorization for the requested capability and intended target before execution or state change. |
| Session expiration and reauthentication | Proposed protocol requirement | Expired sessions cannot continue protected operations. Reauthentication repeats required peer, pairing, and policy checks. Reconnection does not silently restore authorization. |
| Freshness and replay/duplicate protection | Proposed protocol requirement | Validate command freshness and duplicate/replay status before executing touchpad, keyboard/shortcut, media, monitoring-request, or remote-revocation operations. If telemetry streaming is later added, validate updates against an active authorized context and its freshness policy; do not model each update as a user command. |
| Safe device revocation | Proposed protocol requirement | Remote revocation requires an authenticated valid session, authority for the intended paired-device target, and applicable freshness/duplicate checks. A repeated request must not restore access. Offline or unconfirmed revocation remains pending/unconfirmed. |
| Secure failure behavior | Proposed protocol requirement | Identity, authentication, authorization, validation, compatibility, or transport failure must leave protected capabilities unavailable. No fallback to unauthenticated communication or weaker authorization is allowed. |
| Protection against unauthorized command execution | Confirmed architectural constraint | The agent accepts only explicit product operations. Arbitrary shell, terminal, script, and code execution are prohibited. |
| Local data protection | Proposed protocol requirement | Pairing material and device identity state must be stored and removed according to approved platform security and lifecycle policy. Specific secure-storage mechanisms are unresolved. |
| Minimal disclosure | Proposed protocol requirement | Do not expose secrets or unnecessary status in discovery, errors, logs, or protocol outcomes. Monitoring returns only approved fields. |

**Unresolved decision:** The threat model and security architecture must select identity establishment and verification, TLS trust/provisioning, pairing material handling, authentication and session mechanisms, freshness/replay defenses, and secure-storage mechanisms. This document selects no cryptographic algorithm, key-exchange method, token format, or credential-storage mechanism.

## H. Reliability and connection lifecycle

| Lifecycle stage | Requirement status | Expected behavior |
| --- | --- | --- |
| Initial connection | Confirmed approval requirement; other behavior is proposed | Android selects a candidate/paired agent and initiates the approved Wi-Fi connection. Discovery remains untrusted input. A new Android device must complete the confirmed Windows-user approval flow before pairing is complete. |
| Authentication | Proposed protocol requirement | Before protected operations, both endpoints verify the expected peer and establish a valid session under the later security design. Failed checks prevent feature use. |
| Connected state | Proposed protocol requirement | Report transport connectivity separately from authenticated session validity and per-operation authorization. The UI must not infer authorization from a reachable socket. |
| Disconnection | Proposed protocol requirement | Close or invalidate active session state. Disconnection does not by itself remove the durable paired-device relationship or prove remote cleanup. |
| Network interruption | Proposed protocol requirement | Reflect interrupted/disconnected state. Prevent protected actions from being reported as completed without an authoritative result. Retry timing and limits remain unresolved. |
| Reconnection | Confirmed reconnection requirement; other behavior is proposed | A previously paired Android device may reconnect without repeating initial pairing approval only if the Windows agent verifies its identity and confirms its authorization remains valid. Revoked or forgotten devices must not regain access merely by reconnecting; discovery or stale metadata does not restore authorization. No BLE or unprotected fallback is assumed. |
| Session expiration | Proposed protocol requirement | Reject requests using the expired session, require reauthentication, and keep protected operations unavailable until success. |
| Authentication failure | Proposed protocol requirement | Close or invalidate the relevant session and report failure; do not downgrade security or continue protected operations. |
| Device revocation | Proposed protocol requirement | Invalidate the device's authorization and applicable active sessions at the Windows agent. Android local metadata may be stale until reconciliation; pending/unconfirmed remote revocation must remain visibly distinct from completion. |

**Confirmed architectural constraint:** Wi-Fi is primary. BLE is not a required V1 transport or a promised fallback.

**Unresolved decision:** Retry/backoff policy, liveness detection, session-expiry triggers, expiration timing, user prompts, and the precise behavior during app/process lifecycle changes require later product, protocol, and security decisions.

## I. Protocol versioning and compatibility

**Proposed protocol requirements:**

1. Each endpoint must identify the protocol contract/version it implements in a way that supports a compatibility decision before protected operations.
2. The Android app and Windows agent must determine whether their versions can safely interoperate. Compatibility must not be inferred solely from successful transport establishment.
3. If versions are incompatible or a required capability is unsupported, the endpoints must fail safely, explain that the feature/connection is unavailable, and avoid protected operation execution.
4. Feature capability differences must be explicit. A capability is available only when both endpoints support it and the operation is authorized; an unknown capability is not implicitly enabled.
5. Future evolution must preserve clear behavior for older supported peers and must not silently weaken authentication, authorization, or validation.
6. Version negotiation is not authentication. Version or capability information must not grant identity or authorization.

**Unresolved decisions:** Version-numbering scheme, compatibility range, negotiation ordering and representation, optional-capability discovery, deprecation policy, and behavior for partially compatible peers.

## J. Performance and resource requirements

Performance acceptance categories are defined in the approved PRD's acceptance criteria. The protocol and implementation must be measured under agreed benchmark conditions; this document sets no numeric guarantee.

| Characteristic to measure | Required evaluation |
| --- | --- |
| Touchpad responsiveness | Measure time from Android gesture/input to the corresponding Windows-side effect under agreed local-network conditions. |
| Keyboard responsiveness | Measure time from Android keyboard/shortcut action to the corresponding Windows-side effect; include rejection paths for unsupported actions. |
| Media-control responsiveness | Measure time from user action to Windows-side operation outcome. |
| Monitoring update latency | Measure request-to-response latency and, only if a stream is later approved, update delivery/freshness behavior. |
| Connection recovery | Measure state reporting and recovery after network interruption, including verification that authentication is not bypassed. |
| Resource consumption | Measure Windows-agent CPU and memory during idle, discovery, and representative interactive use; assess Android resource use as product benchmarking defines. |

**Unresolved decision:** Benchmark environments, representative workloads, measurement method, and numerical pass/fail thresholds require future benchmarking and an explicit product decision. See the PRD performance expectations and acceptance criteria.

## K. Decision register and unresolved design decisions

### Confirmed architectural constraints

The following are **confirmed architectural constraints** inherited from the approved requirements and architecture documents:

- Windows agent is implemented in Go.
- Android application is implemented in Kotlin with Jetpack Compose.
- Each platform application uses a modular-monolith organization; no microservices are introduced.
- Operation is local-first; no cloud backend, account, or Internet connection is mandatory.
- Wi-Fi is the primary V1 transport.
- mDNS is used for local discovery, and discovery does not grant authorization.
- WebSocket over TLS is the real-time communication transport.
- HTTPS over TLS is reserved for file transfer only if that feature is separately approved.
- SQLite is the local persistence technology where persistence is required.
- BLE is secondary and is not a dependency for the first usable release; no fallback is promised before feasibility and security validation.
- Arbitrary remote shell, terminal, script, and code execution are prohibited.

### Confirmed V1 pairing requirement

The following is a **confirmed V1 product requirement**, not an architectural technology choice:

- Every new Android device must receive explicit approval from the Windows PC user before pairing is completed. Approval is associated with the specific device being paired.
- A previously paired Android device may reconnect without repeating initial pairing approval only if the Windows agent verifies its identity and confirms its authorization remains valid.
- Revoked or forgotten devices must not regain access merely by reconnecting. Discovery, stale metadata, or transport reachability cannot restore a trusted or authorized session.
- Local forget remains distinct from remote revocation. A forgotten client must complete the applicable pairing and authorization checks before protected access; local forget alone does not remotely revoke the Windows authorization record.
- Discovery through mDNS is not approval, authentication, or authorization.

The exact approval ceremony, identity format, and verification mechanism remain unresolved; no cryptographic mechanism is selected here.

### Proposed V1 feature scope (not confirmed)

The following is the **proposed V1 feature baseline**, not a confirmed product or architectural decision:

- Android-to-Windows discovery and secure pairing.
- Wi-Fi connectivity, touchpad/mouse control, keyboard and supported shortcuts, media controls, basic PC monitoring, connection status, and device management.
- File transfer remains conditional on separate security, transfer, and storage requirements.
- Custom control layouts and plugin extensibility remain future expansion possibilities, not mandatory V1 features.

### Proposed protocol behavior

The following are **proposed protocol requirements**, not implementation commitments:

- Protected operations require authenticated, valid sessions and per-operation authorization.
- Commands are subject to freshness and duplicate/replay validation before execution or state changes.
- Session expiry requires reauthentication.
- PC monitoring is documented as a request/response baseline; a continuing telemetry stream remains unresolved.
- A remote revocation is not reported complete before the agent confirms authorization invalidation; local forget is distinct.
- Incompatible/unsupported protocol behavior fails safely and never creates an implicit capability or security downgrade.

### Phase 1.3.2 shared-contract decisions (unresolved)

The following decisions are explicitly reserved for Phase 1.3.2. They remain **unresolved** and must not be inferred or independently selected by either endpoint:

1. Request correlation and identifier rules.
2. Standard request/response envelope.
3. Error categories and response semantics.
4. Duplicate detection and idempotency behavior.
5. Retry and timeout policy.
6. Protocol version compatibility rules.

Phase 1.3.2 must establish these as a shared contract for Android and Windows implementation.

### Other unresolved implementation and policy choices

These **unresolved decisions** must be addressed in later protocol, security, product, or deployment work:

1. Pairing bootstrap/transport details and the exact device-identification information shown to the Windows user.
2. Device identity representation and establishment/verification, TLS identity provisioning/trust/rotation, and pairing-material protection.
3. Message encoding, field definitions, operation identifiers, payload limits, and schema validation rules.
4. Authentication mechanism, session representation, expiry triggers and policy, renewal versus new-session behavior, and reauthentication prompts.
5. Authorization capability model, operation-specific consent, and authority checks for revocation targets.
6. Freshness and replay-protection mechanisms.
7. Error detail exposure, cancellation behavior, and outcome handling when a result is unknown.
8. Protocol capability negotiation, evolution/deprecation policy, and behavior for partially compatible peers.
9. PC monitoring fields, collection cadence, response freshness policy, and whether/how a continuing telemetry stream is supported.
10. Offline revocation persistence, pending-state lifetime, stale-metadata reconciliation, and synchronization authority.
11. Supported Windows/Android versions, Windows execution/session boundaries, network configuration, listener ports, and mDNS service details.
12. Performance benchmark conditions and numerical acceptance thresholds.
13. Whether file transfer is approved for V1 or a later release; if approved, its separate HTTPS contract, authorization, destination, integrity, interruption, and storage/cleanup behavior.
14. Whether BLE is justified after separate technical feasibility and security assessments; any role must not be assumed as V1 fallback.

No unresolved item above is implicitly decided by this requirements document. Later design decisions must preserve the confirmed constraints or explicitly obtain approval to change them.

# WinConnect Component Design

**Document status:** Phase 1.2 — System Architecture Design  
**Scope:** Logical component responsibilities and boundaries; not implementation interfaces or code.  
**Authority:** The approved [Product Requirements](./PRODUCT_REQUIREMENTS.md) is authoritative.

## 1. Component boundaries

WinConnect consists of two platform applications. Each is a modular monolith with internally separated responsibilities. The Android app and Windows agent are separate deployables because they run on different platforms; this is not a microservice architecture.

All component communications below are logical dependencies. They do not prescribe types, APIs, message schemas, packages, or cryptographic mechanisms. Shared protocol details belong to a later phase.

## 2. Windows agent components

| Component | Responsibility | Owns | Communicates with | Must not do |
| --- | --- | --- | --- | --- |
| Application lifecycle | Start, coordinate, and stop agent modules; handle OS lifecycle and orderly shutdown. | Process state and module startup/shutdown order. | Configuration, discovery, transport, storage, logging, Windows host. | Bypass authorization; silently restart with weaker security; assume service/elevation execution. |
| Configuration | Load and validate local agent settings and operational defaults. | Validated configuration state. | Lifecycle, discovery, transport, storage, logging. | Store undocumented secrets in plaintext; accept remote configuration as trusted without authorization. |
| Transport | Accept and maintain WebSocket-over-TLS real-time connections; optionally host HTTPS transfer only if V1 transfer is approved. | Network listener and connection I/O state. | Discovery, protocol, authentication, session management, logging; optional transfer handling. | Decide product authorization by itself; invoke Windows APIs; expose an unauthenticated protected-operation path. |
| Discovery | Advertise agent availability through mDNS on allowed interfaces. | Discovery registration and advertisement lifecycle. | Configuration, lifecycle, transport/listener state. | Treat discovery as pairing, authentication, or authorization; advertise secrets or sensitive status. |
| Protocol | Interpret and validate messages against the future shared contract; return structured outcomes defined by that contract. | Per-message validation and protocol compatibility state. | Transport, authentication, sessions, authorization, command routing. | Invent or bypass contract rules; invoke platform APIs directly; define cryptographic details in this phase. |
| Device management and pairing approval | Own the Windows-side approval workflow: handle incoming pairing requests, display the requesting Android device's available identity information, obtain explicit Windows-user approval or rejection, and manage paired-device records, revocation, and device removal. | Pending approval requests, the approval decision bound to the intended peer identity, and Windows-side paired-device registry lifecycle. | Windows host/presentation surface (UI technology TBD), authentication and identity validation, protocol, session management, storage. | Treat discovery or displayed identity information as verified identity; approve without explicit user action; bind approval to a different peer; choose cryptographic methods. |
| Authentication | Establish whether a connecting peer corresponds to an authorized device identity. | Authentication decision for a connection. | Protocol, pairing, device identity/pairing storage, session management. | Treat LAN location, mDNS name, or IP address as identity; authorize operations by itself. |
| Session management | Track active session lifecycle and enforce approved expiration and reauthentication policy once decided. | Session state and expiration handling. | Transport, authentication, authorization, lifecycle, logging. | Define session secrets or timeout values in this document; preserve sessions after revocation. |
| Authorization and permissions | Decide whether an authenticated device/session may perform a named product capability. | Device-to-capability grants and policy decisions. | Pairing state, session management, command routing, feature modules. | Grant broad shell access; infer permission from transport connectivity; silently elevate privileges. |
| Command routing | Dispatch only validated, authenticated, authorized, fresh, non-duplicate product operations to the appropriate feature module. | Mapping from approved operation categories to feature components. | Protocol and the logical validation responsibilities, input, keyboard, media, monitoring. | Execute arbitrary command strings or scripts; implement platform behavior; route an operation before all validation checks pass. |
| Input module | Provide bounded touchpad and mouse behavior through a Windows platform adapter. | Input feature state and validation rules. | Command routing, Windows input adapter, logging. | Expose arbitrary OS commands; act before authorization; cross unsupported desktop/session boundaries without an approved design. |
| Keyboard module | Provide remote keyboard input and the approved shortcut allowlist. | Supported key/action policy. | Command routing, Windows input adapter, logging. | Accept unbounded key sequences or shell/script content; expand the shortcut allowlist implicitly. |
| Media module | Execute approved media playback controls. | Media capability mapping and outcome state. | Command routing, Windows media adapter, logging. | Expose general application automation or arbitrary process control. |
| Monitoring module | Collect and expose only approved basic PC status. | Monitoring selection, freshness, and local collection state. | Command routing, Windows status adapters, protocol, logging. | Collect unrelated personal data or expose unapproved telemetry; assume fields not selected by product. |
| Storage | Persist required local configuration, pairing/device metadata, and other approved local state using SQLite where appropriate. | Database lifecycle and persisted records. | Pairing, authentication, configuration, session lifecycle, application lifecycle. | Persist unnecessary secrets or data without an approved protection/retention policy; treat local records as remotely trusted input. |
| Logging | Record operational and security-relevant events with sensitive data minimized. | Local log lifecycle and filtering policy. | All agent components, local storage/filesystem as later specified. | Record file contents, credentials, pairing secrets, or raw sensitive input; silently swallow failures. |

### Windows request boundary

Protected requests pass through transport, protocol validation, peer authentication, session checks, per-operation authorization, command freshness and duplicate/replay checks, and command routing before reaching a feature module. These are logical validation responsibilities, not a new component or interface. Each stage may reject a request; rejection must not call a platform adapter. The enforcement mechanism and detailed ordering remain protocol/security-phase decisions.

## 3. Android application components

| Component | Responsibility | Owns | Communicates with | Must not do |
| --- | --- | --- | --- | --- |
| Application and navigation | Start the app, present navigation, and connect user actions to feature state. | Navigation state and UI lifecycle. | Feature presentation, device state, settings, Android lifecycle. | Implement transport or authentication policy in UI code; claim success without an authoritative result. |
| Device discovery | Find candidate Windows agents on the local network using mDNS and present results. | Discovery state and candidate list. | Android network/platform APIs, pairing flow, device presentation. | Treat an advertisement or address as trusted identity; authorize a device. |
| Device pairing | Initiate pairing with a discovered candidate and present pairing progress and outcome, including the Windows-side approval result. | In-flight pairing state only. | Discovery, connection management, protocol/security logic, paired-device management, Windows approval flow. | Own the paired-device registry or revocation state; treat discovery as identity; approve on behalf of the Windows user; invent cryptography. |
| Connection management | Establish and close connections to paired agents and expose live connection/session state. | Active connection lifecycle and session state. | Transport, protocol, authentication/session logic, paired-device management, app lifecycle. | Own the paired-device list or revocation state; reconnect around failed authentication; treat network reachability as authorization; decide an unapproved retry policy. |
| Paired-device management | Present the paired-device list and device/connection status summary; initiate local forget and remote revocation; show pending or unconfirmed outcomes; reconcile stale local metadata when the agent is reachable. | Android-side device-list presentation state, local forget actions, and pending/unconfirmed revocation status. | Device pairing, connection management, protocol/security logic, local persistence, application/navigation. | Treat local forget as remote revocation; report an unconfirmed request as successful; bypass authentication; invent a synchronization protocol. |
| Protocol handling | Encode/decode and validate data against the future shared contract. | Client-side protocol and compatibility state. | Connection management, feature controllers, authentication/session policy. | Define message schemas here; contain UI behavior; bypass security checks. |
| Touchpad feature | Present touchpad/mouse interactions and map user gestures to bounded feature actions. | Touchpad UI and transient gesture state. | Application/navigation, protocol handling, connection status. | Open network connections directly; invent unsupported input semantics or claim remote success optimistically. |
| Keyboard feature | Present remote keyboard and approved shortcut controls. | Keyboard UI state and selected shortcut affordances. | Application/navigation, protocol handling, connection status. | Send arbitrary shell or script content; decide the Windows allowlist. |
| Media feature | Present approved media playback controls. | Media control presentation and pending action state. | Application/navigation, protocol handling, connection status. | Implement Windows media APIs or general application automation. |
| Monitoring dashboard | Present the approved basic PC status received from the agent. | Dashboard presentation and display freshness state. | Protocol handling, connection management, application/navigation. | Collect status directly from Windows; infer unavailable data; present stale data as current. |
| Local persistence | Store paired-device metadata, settings, and other approved local state using SQLite where appropriate. | Android-side persistence mechanism and data lifecycle. | Pairing, paired-device management, settings, application lifecycle. | Decide device-management policy; store secrets in an unapproved location; silently retain data after forget/revocation beyond approved policy. |
| Security | Apply client-side peer identity, pairing-material, session, and authorization handling as specified by later security design. | Client security state and user-facing security outcomes. | Pairing, connection management, protocol handling, secure platform storage. | Choose cryptographic implementation in this phase; substitute UI confirmation for peer verification. |
| Settings | Present user choices for approved connection, privacy, and app behavior. | User preferences and settings presentation. | Local persistence, application/navigation, connection management. | Offer unsupported BLE fallback, cloud, or privilege options as though approved. |

### Android feature boundary

UI components issue user intent through feature and connection state. They do not open raw sockets, interpret security credentials, or make authorization decisions. The communication/security boundary owns the session result. Paired-device management owns the paired-device list, its displayed connection/device status summary, local forget, remote revocation requests, and their pending/unconfirmed presentation. Connection management owns the underlying live connection/session state; local persistence owns the storage mechanism, not the device-management policy. Connection and feature screens display authoritative outcomes, including rejection, disconnection, or stale status.

## 4. Cross-application contract ownership

The Android protocol handler and Windows protocol component are two implementations of one shared contract. Later protocol work must define supported operation categories, shared versioning, validation, result/error semantics, and freshness behavior. Product feature owners define the supported shortcut set, monitoring fields, and consent requirements. Neither application may add a capability unilaterally.

## 5. Unresolved component decisions

- Exact device identity and pairing ceremony, storage protection, and Windows user-approval surface.
- Windows approval/device-management UI technology and the exact identity information shown to the Windows user.
- Reconciliation policy for Windows-initiated revocation and stale Android-side device metadata.
- Authentication, session expiry/reauthentication, authorization grants, and replay/duplicate-command protection.
- Shared protocol structure, version compatibility, operation names, and error model.
- Windows interactive-process vs. service model and boundaries imposed by Windows sessions/desktop state.
- Monitoring fields, sources, collection cadence, and privacy limits.
- Android background connection and permission behavior.
- Whether HTTPS file transfer enters V1 and, if so, its storage and lifecycle components.
- BLE feasibility and any future component boundary for it.


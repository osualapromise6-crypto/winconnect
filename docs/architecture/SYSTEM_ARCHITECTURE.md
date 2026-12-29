# WinConnect System Architecture

**Document status:** Phase 1.2 — System Architecture Design  
**Authority:** The approved [Product Requirements](./PRODUCT_REQUIREMENTS.md) is authoritative. This document translates it into a logical design; it does not define a wire protocol or implementation.

## 1. System overview

WinConnect is a local-first companion system consisting of an Android application and a Windows agent. The Android app discovers Windows agents on the reachable local network, pairs with a user-authorized computer, and uses bounded product features such as touchpad/mouse input, keyboard shortcuts, media controls, and basic PC monitoring.

The primary V1 data path is Wi-Fi. mDNS supports local discovery. An authenticated WebSocket over TLS carries real-time sessions and supported interactions. HTTPS over TLS is reserved for file transfer if that feature is approved for V1 after its security, transfer, and storage requirements are defined. BLE is a secondary technology, not a dependency for the first usable release; no BLE fallback is promised.

The platform is local-first and has no mandatory cloud backend or account service. The Android client and Windows agent are separate platform applications, each organized as a modular monolith internally. They are not a set of network microservices. Both use SQLite for local persistence where persistence is needed.

## 2. Architectural principles

1. **Local-first:** Core approved V1 workflows operate on the local network without an account, Internet connection, or cloud service.
2. **Modular monolith:** Keep each platform application as one deployable application with cohesive internal modules. Do not introduce microservices.
3. **Explicit trust:** Discovery provides candidate device information only. It never grants authorization.
4. **Least privilege and bounded actions:** The agent supports an explicit allowlist of product operations and never exposes arbitrary shell or code execution.
5. **Secure communication:** Use WebSocket over TLS for real-time communication. Use HTTPS over TLS only if V1 file transfer is approved. Authentication and peer identity verification are required; cryptographic mechanisms remain for the security architecture phase.
6. **Platform separation:** Isolate Windows-specific input, media, monitoring, lifecycle, and operating-system integration from product-level command handling. Keep Android UI separate from networking and protocol handling.
7. **Shared contract:** Both clients implement one versioned communication contract. Its message schemas and compatibility policy are not defined in this phase.
8. **Minimal data:** Persist only information required for pairing, settings, and operation. Define retention, protection, and deletion before release.
9. **Visible user control:** Pairing, connection, device revocation, and any approved file transfer are user-visible and controllable.
10. **No security downgrade:** Network errors, failed authentication, unsupported hardware, or unavailable features must not silently weaken authentication or authorization.

## 3. High-level architecture

### 3.1 System context

```mermaid
flowchart LR
    User[User]
    subgraph LAN[Reachable local Wi-Fi network]
        Android[Android application<br/>Kotlin + Jetpack Compose]
        Discovery[mDNS discovery]
        Agent[Windows agent<br/>Go modular monolith]
        Windows[Windows input, media,<br/>and monitoring capabilities]
    end

    User --> Android
    Android -->|Browse; no authorization implied| Discovery
    Agent -->|Advertise availability| Discovery
    Discovery -->|Candidate advertisements| Android
    Android <-->|Authenticated real-time session<br/>WebSocket over TLS| Agent
    Android -.->|HTTPS over TLS<br/>only if V1 file transfer is approved| Agent
    Agent -->|Allowlisted operations and<br/>approved status access| Windows
```

The diagram shows logical relationships, not a protocol sequence or a promise about mDNS record contents. Discovery traffic is distinct from authenticated application traffic. The Android client initiates discovery and user-driven sessions; the Windows agent advertises availability and accepts authorized connections. A per-user interactive process is the recommended deployment proposal, but the agent execution model and Windows session behavior remain unresolved.

### 3.2 Logical layers

Both platform applications follow the same logical separation:

1. **Presentation / platform entry:** Android screens and navigation; Windows process lifecycle and any user-facing pairing/status surface.
2. **Product capabilities:** Device management, pairing state, sessions, control features, and monitoring workflows.
3. **Communication boundary:** Discovery integration, TLS transport, and shared protocol handling.
4. **Platform adapters:** Android operating-system capabilities and Windows input/media/monitoring APIs.
5. **Local persistence and diagnostics:** SQLite-backed state where required, plus privacy-conscious local logging.

The layers are conceptual boundaries, not a prescribed package layout or an implementation-specific interface design.

## 4. Android application architecture

The Android application is a Kotlin and Jetpack Compose modular monolith. UI/navigation owns presentation and user intent; feature state and device workflows are kept separate from transport and protocol concerns. Discovery, pairing, connection/session management, and feature controllers use a common communication boundary. Platform adapters provide Android permissions, lifecycle, and local storage.

The proposed feature surface comprises discovery/pairing, touchpad, keyboard/shortcuts, media, basic monitoring, connection status, and paired-device management. The app must display connection and authorization state accurately and must not report unconfirmed operations as successful. BLE is not required for initial usability. File transfer remains conditional and is not part of the baseline until separately approved.

## 5. Windows agent architecture

The Go Windows agent is one deployable process organized as a modular monolith. Lifecycle/configuration, discovery, transport/protocol, identity and session management, authorization, command routing, feature modules, platform adapters, SQLite storage, and logging have distinct responsibilities.

Requests cross a single security boundary: transport establishes the protected peer session, authentication identifies the peer, session management tracks its state, authorization checks the specific requested capability, and only then may command routing call an approved feature module. Feature modules use narrow Windows-specific adapters; the transport layer does not call operating-system APIs directly.

The agent runs with the least privileges appropriate to the approved features. Whether it runs as an interactive user process or Windows service is unresolved; the deployment document records a recommendation and the trade-offs.

## 6. Communication architecture

### 6.1 Discovery

- mDNS is the confirmed local discovery technology.
- Discovery is a presence mechanism only. It may expose only the minimum non-sensitive data needed to identify a candidate agent.
- Discovery output is untrusted input and must not be treated as an identity credential.
- Service type, record fields, interface selection, and behavior on segmented or multicast-restricted networks remain unresolved.

### 6.2 Real-time session

- WebSocket over TLS is the confirmed real-time communication transport.
- It carries supported interactive controls and basic PC monitoring as allowed by the eventual shared protocol contract.
- Connections require peer authentication and identity verification before protected operations.
- Authentication, authorization, command freshness/replay handling, session expiry, reconnect policy, protocol versioning, and message schemas require later security/protocol design.

### 6.3 Conditional file transfer

- HTTPS over TLS is the confirmed file-transfer transport if transfer is approved.
- File transfer is not a dependency of the proposed first usable V1 baseline.
- No transfer endpoint, request/response shape, storage policy, limits, or resume protocol is specified here.

### 6.4 BLE

BLE is secondary and not required for initial release usability. A separate technical feasibility assessment must evaluate whether it can safely support discovery assistance, pairing assistance, or limited control. Do not describe it as fallback until both feasibility and security are validated.

## 7. Trust boundaries

| Boundary | Data crossing it | Required treatment |
| --- | --- | --- |
| Android app to local network | mDNS queries and received advertisements | Treat discovery and advertised fields as untrusted; discovery grants no access. |
| Android app to Windows agent | WebSocket-over-TLS session and feature requests | Authenticate and verify peer identity, authorize each operation, and reject invalid or stale operations. Mechanisms are unresolved. |
| Optional file-transfer path | HTTPS-over-TLS file content and transfer metadata | Exists only if V1 transfer is approved; require explicit user selection and later-defined validation/storage controls. |
| Windows agent to Windows OS | Input, keyboard, media, and monitoring actions/data | Use explicit product allowlists, least privilege, and platform-specific validation. Do not expose general command execution. |
| Each application to local storage | Pairing metadata, settings, and state | Minimize and protect persisted data; define lifecycle and secure storage choices in later design. |
| BLE boundary, if added later | Discovery, pairing, or limited-control traffic | Not enabled by this architecture; assess separately and apply authentication and authorization. |

The home/local Wi-Fi network is not itself a trust boundary that establishes a trusted user or device. Other LAN participants may be hostile.

## 8. External dependencies

### Confirmed platform and protocol dependencies

- Android operating system and its networking, lifecycle, input, and local-storage facilities.
- Windows operating system and the approved user-session input, media, and monitoring capabilities.
- Local Wi-Fi network for the primary data path.
- mDNS-capable local network for discovery.
- TLS support for WebSocket and, conditionally, HTTPS.
- SQLite for required local persistence.

### Not required

- Cloud backend, cloud relay, account provider, or remote database.
- Microservice platform or service mesh.
- BLE for the first usable release.

### Unresolved dependencies

Supported OS versions, exact Windows APIs, mDNS implementation, Android permission model, TLS identity provisioning, and packaging/signing mechanisms are not selected in this phase.

## 9. Technology responsibilities

| Technology | Responsibility | Status / boundary |
| --- | --- | --- |
| Go | Windows agent implementation | Confirmed; platform integration remains isolated from product logic. |
| Kotlin | Android application implementation | Confirmed. |
| Jetpack Compose | Android UI | Confirmed; must not own networking/protocol policy. |
| Modular monolith | Internal organization of each platform application | Confirmed; no separately deployed services. |
| Wi-Fi | Primary V1 connectivity | Confirmed. |
| mDNS | Local discovery | Confirmed; discovery is not authentication. |
| WebSocket over TLS | Real-time connection and supported operations | Confirmed; contract and authentication design remain unresolved. |
| HTTPS over TLS | File transfer | Confirmed transport if feature is approved for V1. |
| SQLite | Local persistence | Confirmed; data models and retention remain unresolved. |
| BLE | Potential secondary connectivity | Confirmed as secondary technology; not a first-release dependency; feasibility assessment required. |

## 10. Major architectural trade-offs

- **LAN-only initial operation vs. Internet reachability:** A local-first design avoids mandatory cloud infrastructure and reduces remote exposure, but users on isolated networks or away from the home LAN cannot connect. Remote access is excluded absent a separate decision and threat review.
- **Discovery convenience vs. identity:** mDNS simplifies finding nearby agents but is unauthenticated presence. Pairing and connection-time peer verification must remain separate.
- **Interactive input vs. privilege:** Input control requires Windows integration that may be constrained by user session, desktop, or OS security boundaries. Running with elevated or service privileges is not assumed.
- **Single application per platform vs. modularity:** A modular monolith keeps deployment and operations simpler while requiring disciplined internal boundaries to avoid coupling.
- **Real-time WebSocket vs. separate transfer protocol:** A real-time channel is suited to interactive operations; HTTPS is reserved for file bytes. The two paths require consistent authorization and identity policy if transfer is enabled.
- **Local SQLite vs. cross-device recovery:** Local storage avoids a backend, but revocation and recovery across devices are not centrally synchronized. The product must define the local authority and deletion behavior.
- **BLE optionality vs. feature parity:** Deferring BLE avoids making first-release usability depend on uncertain hardware and security behavior, but may limit connectivity options.

## 11. Architectural limitations

- The architecture targets nearby/local-network use; it does not provide guaranteed remote access.
- mDNS may not work across VLANs, guest isolation, VPN routing, or networks that block multicast.
- Windows input and monitoring behavior may vary by OS version, user session, lock state, privilege, and foreground application.
- Android background networking and permissions are constrained by the Android platform and must be validated against supported versions.
- Numeric performance, availability, maximum transfer, and resource targets have not been set.
- File transfer is conditional; this design does not establish its detailed security/storage policy.
- BLE feasibility and behavior are unknown.
- No cryptographic algorithms, key exchange, certificate strategy, pairing protocol, or message schema is defined here.
- Pairing ceremony, session expiration, reauthentication, protocol compatibility, and agent servicing remain open.

## 12. Decisions for later phases

The threat model and security architecture must select identity establishment/verification, pairing material protection, session policy, and replay/duplicate-command defenses without assuming mechanisms from this document. A protocol phase must define shared message schemas, versioning, error semantics, and command freshness. Product and platform decisions must settle supported controls and status fields, Windows execution model, Android background behavior, mDNS details, BLE feasibility, file-transfer approval and policy, and measurable benchmarks.


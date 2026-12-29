# WinConnect Deployment Architecture

**Document status:** Phase 1.2 — System Architecture Design  
**Authority:** The approved [Product Requirements](./PRODUCT_REQUIREMENTS.md) is authoritative. This document distinguishes confirmed constraints from deployment proposals and unresolved decisions.

## 1. Deployment overview

WinConnect is deployed as two platform applications: one Android app and a Go Windows agent. The applications communicate directly over the local Wi-Fi network; the system has no mandatory cloud backend, account service, or relay. Each application is a modular monolith internally, not a collection of microservices.

Wi-Fi is the primary transport. The Windows agent advertises availability through mDNS; the Android app initiates user-driven discovery and protected sessions. Real-time operations use WebSocket over TLS. HTTPS over TLS is used for file transfer only if that feature is approved for V1. BLE is not required for the first usable release and is not an assumed fallback.

## 2. Windows agent execution model

### 2.1 Options

| Option | Benefits | Risks / constraints |
| --- | --- | --- |
| Per-user interactive process | Naturally associated with the signed-in user; aligns with visible pairing and user-session input/media interaction; avoids making elevated service privileges the default. | Agent availability may depend on user sign-in and process lifetime; behavior across lock, logoff, multiple users, and desktop transitions needs validation. |
| Windows service | Can start independently of user launch and may offer consistent lifecycle management. | A service runs in a different security/session context; interactive input and user-visible approval may not work as expected; service isolation and privilege risks require careful design. |
| Hybrid service plus interactive process | Could separate background coordination from desktop interaction. | Adds deployment, IPC, privilege, update, and trust boundaries; conflicts with the preference for the simplest modular monolith and is not justified yet. |

**Recommendation (proposal):** Evaluate a single per-user interactive agent as the initial V1 model, with least privilege and no elevation by default. This aligns best with local user approval and interactive controls. Validate Windows session, lock/logoff, startup, and input behavior before committing.

**Unresolved:** The product owner must approve the execution model, supported Windows versions, user/session behavior, installation and update mechanism, and whether any control requires privileges beyond a standard user.

## 3. Android application execution model

The Android application is installed as a normal user-facing app and runs under Android's application sandbox. The UI and navigation use Kotlin and Jetpack Compose; networking, session/security, persistence, and feature state remain separated from UI responsibilities.

**Proposal:** V1 discovery and connection are user-initiated while the app is foregrounded. Any persistent/background connection behavior requires a separate product decision and Android-version/permission validation. Do not assume unrestricted background execution or request permissions unrelated to an approved feature.

## 4. Local network topology

### 4.1 Proposed topology

```mermaid
flowchart LR
    subgraph LAN[User-reachable local Wi-Fi LAN]
        Phone[Android device<br/>WinConnect app]
        Mdns[mDNS multicast discovery]
        PC[Windows PC<br/>WinConnect agent]
        Phone -->|Browse; no authorization| Mdns
        PC -->|Advertise agent availability| Mdns
        Mdns -->|Candidate advertisements| Phone
        Phone <-->|WebSocket over TLS<br/>real-time approved features| PC
        Phone -.->|HTTPS over TLS<br/>conditional file transfer only| PC
    end
    Internet[Internet / cloud services]
    LAN -.->|Not required for core V1| Internet
```

The Android device and PC need IP reachability to each other for the primary feature path. mDNS discovery may be blocked even where direct connectivity is possible. Conversely, an mDNS result does not prove that a direct protected connection is trustworthy. The exact listener, ports, service type, address selection, and firewall rules remain unresolved.

### 4.2 Network conditions

Design and test against the agreed support matrix, including:

- Same reachable local Wi-Fi segment with multicast permitted.
- Guest/client isolation that prevents peer-to-peer traffic.
- Networks or VLANs that block or route multicast differently.
- VPNs, multiple active interfaces, address changes, and Wi-Fi roaming.
- Firewall rules or endpoint security products that block inbound listeners.

Only local-network scenarios are in the proposed V1 scope. Cross-network and Internet access are excluded absent a separate architecture and security decision.

## 5. Discovery and connectivity

- The Windows agent advertises its presence using mDNS on permitted interfaces; the Android app browses and displays candidate agents.
- Discovery is not a pairing or authorization mechanism. Do not include credentials, secrets, or sensitive PC status in advertisements.
- The user selects a candidate and completes the approved pairing flow before protected operations.
- The Android app initiates WebSocket-over-TLS sessions to the selected paired agent. Authentication, peer identity verification, authorization, and session policy must be completed before protected feature requests.
- BLE may be assessed separately for discovery assistance, pairing assistance, or limited control, but is not required for initial usability. No fallback promise is made before feasibility and security validation.
- If file transfer is approved for V1, it uses HTTPS over TLS and a separately defined authorization/storage policy.

## 6. Firewall and host security considerations

The Windows agent may need a local inbound listener for the Android-initiated connection. Its port and firewall behavior are not decided. Deployment should:

- Request or document the narrowest practical network access, limited to the local-network use case and required transports.
- Avoid opening broad public-network access by default.
- Make firewall denial understandable and recoverable without disabling authentication.
- Keep advertised discovery data minimal.
- Require identity verification and per-operation authorization even on a trusted home/office network.
- Run with least privilege; do not install a privileged service solely for convenience.
- Ensure shutdown closes listeners and ends active sessions.

The exact installer prompts, firewall rule scope, port selection, certificate/trust setup, and behavior under endpoint-security controls require later design and testing.

## 7. Startup and shutdown

### Windows agent

**Proposal:** Start the agent only in the approved user context and make agent availability visible. On startup, load and validate local configuration, initialize storage and security state, then start discovery and the network listener only after required initialization succeeds. If a required security or storage check fails, fail closed and expose a diagnosable error.

On orderly shutdown, stop advertising, reject new sessions, close active sessions, stop listeners, flush required state, and close local storage. Abrupt process termination must not leave authorization in a weakened state.

Startup mode (manual, user-login startup, or another approved option), failure notification, and update/restart behavior remain unresolved.

### Android app

**Proposal:** Start discovery and connect in response to user navigation/action. On app pause, process recreation, or shutdown, follow Android lifecycle constraints and the later session policy. Do not report a session as connected after its state is lost. Persistent background behavior is not assumed.

## 8. Installation and update considerations

### Windows

The agent needs a user-understandable installation, upgrade, and uninstall path. Validate publisher identity and package integrity using a release signing approach selected in a later phase. Installer should explain network access, startup behavior, and local data removal choices. Uninstall and device revocation semantics must be explicit; uninstall must not imply that another endpoint's pairing record was remotely revoked if it was unreachable.

Installer technology, signing, auto-update policy, rollback, per-user vs. per-machine installation, and data-retention choices are unresolved.

### Android

Distribute as an Android application using a release process approved for the project. The app should request only permissions required for enabled features and explain their purpose. App data is sandboxed; backup, restore, and uninstall behavior for pairing information must be explicitly decided.

Store/distribution channel, signing, supported Android versions, update policy, and local-data backup behavior are unresolved.

## 9. Logging and local data storage

- SQLite is the confirmed local persistence technology where persistence is required.
- Android storage should remain within platform app-private storage unless an approved feature requires otherwise.
- Windows database and log locations must be user-scoped where appropriate and protected with platform-appropriate controls; exact paths and protection mechanisms are unresolved.
- Persist only necessary settings, device metadata, and pairing/session state defined by later security design.
- Logs should be local and minimized. Do not log credentials, pairing secrets, raw sensitive keyboard input, file contents, or unnecessary PC status.
- Define log retention, diagnostic export, database migration, backup/restore, deletion, uninstall, and revocation behavior before release.
- No telemetry service, cloud storage, or remote diagnostics backend is required or assumed.

Whether pairing secrets belong in SQLite or a platform secure-storage facility is a security architecture decision; SQLite being confirmed for local persistence does not mean secrets should be stored there unprotected.

## 10. Environments

| Environment | Purpose | Constraints / proposal |
| --- | --- | --- |
| Development | Build and run the Android app and Windows agent on developer-controlled devices. | Use local test networks and test identities. Do not rely on cloud services. Test data must be non-sensitive. |
| Integration testing | Verify discovery, pairing, sessions, controls, interruption, and revocation across supported Android/Windows combinations. | Use isolated local test networks; exercise multicast restrictions, firewall behavior, and failure paths. |
| Performance/security validation | Measure discovery, pairing/authentication, input responsiveness, reconnection, PC resource usage, and authorization behavior. | Benchmark conditions and numeric thresholds require future product approval. Security testing must cover unauthorized peers and replay/duplicate behavior after protocol design. |
| Release | Produce and distribute signed platform applications through approved channels. | Signing, artifact provenance, update, rollback, and store/release mechanisms remain unresolved. No production cloud environment is part of V1. |

## 11. Deployment decisions remaining

1. Windows process model, startup mode, privilege level, user-session and lock-screen behavior.
2. Windows and Android version support matrices and device/hardware requirements.
3. Listener ports, mDNS service definition, interface selection, and firewall rule scope.
4. TLS identity provisioning, trust, renewal, and revocation, as determined by security architecture.
5. Android background behavior and required permissions.
6. Windows/Android installer and distribution channels, signing, update, rollback, and uninstall.
7. Exact local database/log paths, secure storage choices, retention, backup, and deletion.
8. File-transfer approval and, if approved, destination, temporary-file, cleanup, and interruption handling.
9. BLE feasibility assessment and any deployment impact of a future BLE feature.
10. Benchmark conditions and numerical performance/resource thresholds.


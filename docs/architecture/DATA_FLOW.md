# WinConnect Data Flow

**Document status:** Phase 1.2 — System Architecture Design  
**Scope:** Logical lifecycle and trust checks; no cryptographic protocol or message schema.  
**Authority:** The approved [Product Requirements](./PRODUCT_REQUIREMENTS.md) is authoritative.

## 1. Participants and conventions

- **Android app:** User-facing client; initiates discovery and user-requested pairing, connection, and feature operations.
- **mDNS/local network:** Candidate discovery only; not a trusted identity or authorization source.
- **Windows agent:** Advertises availability, obtains explicit Windows-side user approval for the proposed V1 pairing behavior, authenticates paired peers, authorizes operations, and invokes only approved Windows capabilities.
- **Windows user:** Identifies the Android device requesting pairing and explicitly approves or rejects that request. The exact approval ceremony is unresolved.

All diagrams are logical sequences. They omit wire-level message names and cryptographic details intentionally. Protected application traffic uses WebSocket over TLS. HTTPS over TLS applies only if file transfer is approved for V1. Peer authentication and identity verification occur before protected operations; authorization occurs separately for every operation.

For command-like requests, **command validation** is a logical gate across protocol validation, authenticated-session checks, operation authorization, and command freshness/duplicate-replay checks. It is not a new component, interface, or message schema. This gate applies to monitoring requests and remote revocation requests as well as interactive controls. Telemetry updates, if a continuing stream is later selected, require validation as updates from an active authorized session and freshness checks; they are not separate user commands.

## 2. Device discovery

**Initiator:** Android app.  
**Authentication/authorization:** None during discovery. No protected capability is available.  
**Error handling:** Show no results or a discovery error distinctly; allow retry. Treat advertisements as untrusted and avoid exposing sensitive fields.

```mermaid
sequenceDiagram
    actor User
    participant A as Android app
    participant N as Local Wi-Fi / mDNS
    participant W as Windows agent
    User->>A: Open device discovery
    A->>N: Browse for compatible agents
    W->>N: Advertise agent availability
    N-->>A: Return candidate advertisement(s)
    A->>A: Validate/display candidates as untrusted
    A-->>User: Show candidates or no-results/error state
    Note over A,W: Discovery alone does not pair, authenticate, or authorize.
```

The mDNS service type, record contents, timing, and interface-selection policy are unresolved.

## 3. Pairing

**Initiator:** Android user selects a discovered candidate and starts pairing.  
**Approval:** Explicit Windows-side user approval is part of the proposed V1 pairing behavior. The exact approval ceremony and displayed identity information are unresolved.  
**Authentication/authorization:** Both endpoints exchange the information needed for peer identification. The Windows user must be able to identify the Android device requesting pairing and approve or reject that request. Approval is bound to the intended peer identity. Identity verification and pairing checks must complete before either endpoint establishes a trusted relationship. No identity format or cryptographic mechanism is selected.  
**Error handling:** Cancel or reject without presenting a usable relationship; report timeout, rejection, or failure. If either endpoint has persisted partial pairing state, clean it up or surface an explicit recovery/revocation outcome.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android app
    participant WU as Windows user/agent UI
    participant W as Windows agent
    participant S as Local storage
    U->>A: Select candidate and request pairing
    A->>W: Begin pairing flow (bootstrap transport TBD)
    A->>W: Provide Android device-identification information
    W-->>A: Provide Windows-agent identification information
    W->>WU: Display the requesting Android device and pairing context
    WU-->>W: Explicitly approve or reject this identified request
    alt Approved
        W->>W: Bind approval to the intended Android peer identity
        A->>A: Verify Windows identity against the intended pairing target
        W->>W: Verify Android peer identity and pairing conditions
        alt Identity and pairing checks succeed
            W->>S: Persist authorized-device relationship
            W-->>A: Pairing outcome
            A->>S: Persist local paired-device metadata securely
            A-->>U: Show paired device
        else Identity or pairing checks fail
            W-->>A: Pairing failure outcome
            A-->>U: Show failure; do not mark paired
        end
    else Rejected, cancelled, or timed out
        W-->>A: Pairing rejection or failure outcome
        A-->>U: Show outcome; do not mark paired
    end
    Note over A,WU: Identity formats, verification methods, and the approval ceremony remain unresolved.
```

Pairing transport details are deliberately abstract. The bootstrap flow must not assume a pre-existing authorized session. Discovery does not supply trusted identity. The exact identity information shown to the Windows user, how approval is cryptographically or otherwise securely bound to that identity, and how both endpoints verify the intended peer are decisions for the threat-model and security-architecture phases.

## 4. Authenticated connection establishment

**Initiator:** Android app, for a user-selected paired device.  
**Authentication:** Both sides establish the protected WebSocket-over-TLS connection and verify the expected peer identity using the future security design.  
**Authorization:** The agent checks that the identified device remains paired and that the session is valid before accepting protected operations.  
**Error handling:** Authentication, identity, authorization, TLS, or transport failure prevents feature use; show a connection error and do not downgrade to an unauthenticated channel.

```mermaid
sequenceDiagram
    participant A as Android app
    participant W as Windows agent
    participant P as Pairing/authentication state
    participant S as Session manager
    A->>W: Initiate WebSocket-over-TLS connection
    W-->>A: Protected connection negotiation
    A->>P: Verify expected Windows-agent identity
    W->>P: Verify Android-device identity and pairing status
    alt Both identities valid and device authorized
        A->>S: Establish client session state
        W->>S: Establish agent session state
        S-->>A: Session established
        S-->>W: Session established
    else Identity, TLS, or authorization check fails
        W-->>A: Reject/close connection
        A-->>A: Show failure; keep protected features unavailable
    end
    Note over A,W: Identity mechanism, handshake details, and session policy are unresolved.
```

The diagram is a conceptual sequence, not a TLS handshake specification. Session expiry and reauthentication behavior must be selected before release.

## 5. Touchpad and mouse input

**Initiator:** User gesture in Android touchpad UI.  
**Authentication:** Existing active, identity-verified session is required.  
**Authorization:** Windows agent checks the paired device/session and input capability for each operation.  
**Execution:** Only validated touchpad/mouse actions reach the Windows input module.  
**Error handling:** Reject unauthorized/invalid operations; report unavailable connection or input failure without claiming success.

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Android touchpad
    participant A as Android protocol/client
    participant W as Windows agent
    participant V as Command validation
    participant I as Windows input module
    U->>UI: Touch or gesture
    UI->>A: Request bounded pointer operation
    A->>W: Send over authenticated WebSocket session
    W->>V: Validate session, input authorization, freshness, and duplicate/replay status
    alt All checks pass
        V-->>W: Accept operation
        W->>I: Perform approved input action
        I-->>W: Outcome
        W-->>A: Operation result
        A-->>UI: Display/reflect outcome
    else Any check fails or operation is unavailable
        V-->>W: Reject operation
        W-->>A: Error outcome
        A-->>UI: Show rejection/failure; do not claim success
    end
```

Command freshness and duplicate/replay checks are logical requirements; their mechanisms are unresolved. Pointer event granularity, rate limiting, coalescing, and acknowledgment semantics are protocol/product decisions for later work.

## 6. Keyboard and supported shortcuts

**Initiator:** User types or selects an approved shortcut in Android.  
**Authentication/authorization:** Same active session checks as touchpad input, with the keyboard/shortcut capability checked by the agent.  
**Error handling:** Reject unsupported shortcuts and unapproved input forms. Never interpret keyboard data as a shell, script, or arbitrary command.

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Android keyboard feature
    participant A as Android protocol/client
    participant W as Windows agent
    participant V as Command validation
    participant K as Keyboard module
    U->>UI: Enter key input or select shortcut
    UI->>A: Request approved keyboard operation
    A->>W: Send over authenticated WebSocket session
    W->>V: Validate session, keyboard/shortcut authorization, freshness, and duplicate/replay status
    alt All checks pass and operation is in allowlist
        V-->>W: Accept operation
        W->>K: Perform validated keyboard action
        K-->>W: Outcome
        W-->>A: Operation result
        A-->>UI: Reflect result
    else Any check fails or operation is unsupported
        V-->>W: Reject operation
        W-->>A: Error outcome
        A-->>UI: Show rejection
    end
```

The exact shortcut allowlist, text-entry policy, and consent requirements remain unresolved.

## 7. Media control

**Initiator:** User selects a media control in Android.  
**Authentication/authorization:** Active authenticated session and per-operation media authorization are required.  
**Execution:** Windows agent maps only approved media operations to its Windows media adapter.  
**Error handling:** Report unsupported, unavailable, or denied operations accurately; do not expose general process automation.

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Android media feature
    participant A as Android protocol/client
    participant W as Windows agent
    participant V as Command validation
    participant M as Windows media module
    U->>UI: Select approved playback control
    UI->>A: Request bounded media operation
    A->>W: Send over authenticated WebSocket session
    W->>V: Validate session, media authorization, freshness, and duplicate/replay status
    alt All checks pass
        V-->>W: Accept operation
        W->>M: Perform approved media operation
        M-->>W: Outcome
        W-->>A: Operation result
        A-->>UI: Show result
    else Any check fails or operation is unavailable
        V-->>W: Reject operation
        W-->>A: Error outcome
        A-->>UI: Show failure
    end
```

## 8. PC monitoring

**Documented baseline:** An authenticated Android request followed by a Windows-agent response. The PRD requires basic PC monitoring but does not choose between request/response updates and a continuing telemetry stream; this flow documents request/response only.

**Request validation:** Before collecting status, the Windows agent applies the global command-validation gate: valid authenticated session, authorization for the requested monitoring information, and freshness/duplicate-replay checks on the request.

**Response validation:** Return only approved status fields over the still-valid authorized session. The receiving side validates that the update belongs to the active authorized monitoring context and is not stale. If a continuous stream is selected later, validate the subscription request through the command gate, then validate each telemetry update against the active authorized stream and its freshness policy. Do not treat each update as a separate user command or apply command replay checks to telemetry as though it were a command.

**Error handling:** Reject invalid or unauthorized requests; indicate unavailable or stale status; do not present stale information as current or collect unapproved fields. Stream behavior and its validation policy remain unresolved.

```mermaid
sequenceDiagram
    actor U as User
    participant UI as Android monitoring dashboard
    participant A as Android protocol/client
    participant W as Windows agent
    participant V as Command validation
    participant R as Monitoring module
    U->>UI: Open or refresh PC status
    UI->>A: Request approved status
    A->>W: Send over authenticated WebSocket session
    W->>V: Validate session, monitoring authorization, request freshness, and duplicate/replay status
    alt Request validation succeeds
        V-->>W: Accept monitoring request
        W->>R: Collect approved status fields
        R-->>W: Approved status or collection error
        W-->>A: Return result/error over the active session
        A->>A: Validate authenticated session, authorized monitoring context, and (for status) telemetry freshness
        alt Status belongs to active authorized context and is current
            A-->>UI: Display with freshness state
        else Agent reports a collection error
            A-->>UI: Show collection error
        else Response is stale or context is invalid
            A-->>UI: Show unavailable or stale status
        end
    else Request validation fails or session is disconnected
        V-->>W: Reject request
        W-->>A: Error outcome
        A-->>UI: Show unavailable state
    end
```

Monitoring fields, collection cadence, push-versus-request behavior, and any stream authorization/freshness policy require later product and protocol decisions.

## 9. Disconnect

**Initiator:** User disconnects, or either endpoint closes the session due to shutdown or failure.  
**Authentication/authorization:** No new feature operation is allowed after session closure. Disconnecting does not necessarily revoke the durable paired-device relationship.  
**Error handling:** If the peer is unreachable, clear local active-session state and show the device as disconnected; do not imply remote cleanup or revocation succeeded.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android app
    participant W as Windows agent
    participant S as Session manager
    U->>A: Disconnect
    A->>W: Close active WebSocket session
    A->>S: Clear local active-session state
    W->>S: Close agent session state
    W-->>A: Close outcome if reachable
    A-->>U: Show disconnected; paired-device status remains separate
```

## 10. Device revocation

**Initiator:** User chooses local forget or remote revocation in Android, or revokes the Android device from the Windows-side device-management surface.  
**Remote request validation:** Before changing the registry, the Windows agent requires a valid authenticated session, authorization to revoke the intended paired-device identity, and command freshness/duplicate-replay validation through the global command-validation gate. A Windows-local user action uses the local device-management authorization path; remote command freshness checks apply to the Android request.  
**Repeated/already-revoked requests:** A duplicate or replayed request must not re-enable access or repeat unsafe side effects; it is not treated as a new confirmation. A fresh request for an already-revoked target returns an explicit already-revoked/current-state outcome without restoring authorization. Whether that outcome is treated as successful idempotence or a distinct result, and how duplicates are recognized, remain unresolved.  
**Error handling:** Confirm remote revocation only after the agent confirms authorization is invalidated. If the Android app is offline or a response is not received, show pending/unconfirmed status rather than success. A Windows-initiated revocation can leave stale paired-device metadata on Android until the endpoints communicate again.

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android app
    participant WU as Windows user/management surface
    participant W as Windows agent
    participant V as Command validation
    participant Z as Authorization/device registry
    participant S as Local storage
    alt Android local forget only
        U->>A: Forget device locally
        A->>S: Remove local device data per retention policy
        A-->>U: Confirm local forget only; remote authorization is unchanged/unconfirmed
    else Android requests remote revocation while connected
        U->>A: Request remote revocation
        A->>W: Request revocation over authenticated session
        W->>V: Validate session, revocation authority/target, freshness, and duplicate/replay status
        alt Valid fresh request
            V-->>W: Accept revocation request
            W->>Z: Check target state; revoke authorization and invalidate active sessions if paired
            alt Target was paired and is now revoked
                Z-->>W: Authorization revoked
                W-->>A: Confirm remote revocation
                A->>S: Remove/update local pairing data per policy
                A-->>U: Show remote revocation confirmed
            else Target was already revoked
                Z-->>W: No active authorization
                W-->>A: Already-revoked/current-state outcome
                A->>S: Reconcile local metadata per policy
                A-->>U: Show current revoked state
            end
        else Duplicate/replayed request
            V-->>W: Do not repeat state-changing effects
            W-->>A: Duplicate/already-processed outcome; do not treat as a new confirmation
            A-->>U: Show known or unconfirmed status without claiming new success
        else Session, authority, target, or freshness validation fails
            V-->>W: Reject request
            W-->>A: Revocation rejected/failed
            A-->>U: Show failure; remote authorization may remain active
        else No response or confirmation is received
            A->>A: Mark request outcome pending/unconfirmed
            A->>S: Mark remote revocation pending/unconfirmed per policy
            A-->>U: Show pending/unconfirmed; do not report success
        end
    else Android requests remote revocation while offline
        U->>A: Request remote revocation
        A->>S: Record pending state only as allowed by policy (TBD)
        A-->>U: Show pending/unconfirmed; agent authorization may remain active
    else Windows user revokes locally
        U->>WU: Request revoke paired Android device
        WU->>W: Submit local revocation action
        W->>Z: Revoke device authorization and invalidate active sessions
        Z-->>WU: Return Windows-side outcome
        WU-->>U: Show revocation result
        Note over A,W: Android may retain stale metadata until a later authenticated contact or user action.
    end
```

Local forget removes only Android-side metadata and does not revoke the Windows agent's authorization record. A remote revocation request is pending/unconfirmed until the Windows agent reports that authorization is invalidated; an offline request cannot be represented as completed. If Windows revokes locally, a stale Android record must not restore access: the agent rejects a later session, and the clients reconcile the stale status when they communicate again. The exact status exchange, retained pending state, retries, and synchronization protocol remain unresolved.

## 11. Network interruption and reconnection

**Initiator:** Network stack detects interruption; Android connection management may initiate retry according to a future policy.  
**Authentication/authorization:** Every restored session must repeat the approved connection, peer identity, authentication, and session checks. Previous authorization does not make a new transport session implicitly trusted.  
**Error handling:** Show disconnected/reconnecting state; bound retries per later policy; surface terminal failures. Never downgrade to BLE or an unprotected transport.

```mermaid
sequenceDiagram
    participant A as Android app
    participant N as Wi-Fi network
    participant W as Windows agent
    participant S as Session/security state
    A->>N: Active WebSocket-over-TLS session traffic
    N--xA: Network interruption
    A->>S: Mark session interrupted/closed
    A-->>A: Show disconnected or reconnecting
    Note over A,W: Retry timing and limits are unresolved.
    A->>W: Reconnect over Wi-Fi when policy permits
    A->>S: Re-verify Windows-agent identity
    W->>S: Re-verify Android identity, pairing, and session policy
    alt Checks succeed
        S-->>A: New authenticated session established
        A-->>A: Show connected
    else Checks fail
        W-->>A: Reject/close
        A-->>A: Show failure; protected operations remain unavailable
    end
```

## 12. Session expiry and reauthentication

**Initiator:** The session manager expires a session according to a policy that remains unresolved; the Android app or Windows agent may also detect that the session is no longer valid.  
**Authentication/authorization:** Operations using an expired session are rejected. Reauthentication must verify the paired device and peer identity again. A transport reconnect does not automatically restore authorization.  
**Error handling:** On reauthentication failure, both endpoints return to a disconnected or unauthenticated state, keep protected operations unavailable, and report the failure.

```mermaid
sequenceDiagram
    participant A as Android app
    participant W as Windows agent
    participant S as Session manager
    participant V as Command validation
    A->>W: Request operation using current session
    S->>S: Session expires (policy TBD)
    S->>V: Mark session invalid
    W->>V: Validate operation session
    V-->>W: Reject expired-session operation
    W-->>A: Operation rejected; reauthentication required
    A-->>A: Show disconnected/authentication-required state
    A->>W: Request reauthentication for paired device
    W->>S: Recheck peer identity, pairing, and session policy
    alt Reauthentication succeeds
        S-->>W: Session renewed or newly established
        W-->>A: Authenticated session outcome
        A-->>A: Show connected
    else Reauthentication fails
        W-->>A: Reject/close reauthentication
        S->>S: Clear agent-side active session/authorization state
        A->>A: Clear client-side active session state
        A-->>A: Show disconnected/unauthenticated; keep features unavailable
    end
    Note over A,W: Renewal versus new-session behavior and expiry policy remain unresolved.
```

The session manager must reject requests from an expired session before command execution. Reauthentication repeats the approved peer-identity and pairing checks; it does not rely on transport reconnection alone. Expiry conditions, grace periods, user prompts, and whether to renew or establish a new session are unresolved.

## 13. Conditional file transfer

File transfer is not part of the proposed first usable V1 baseline. If approved later, the user initiates a file selection, and the Android client and Windows agent establish an authenticated HTTPS-over-TLS transfer flow with per-device authorization. The transfer must enforce approved source/destination rules, report progress and outcomes, and apply defined storage/cleanup policy. Transfer direction, size limits, integrity handling, interruption/resume behavior, and detailed authorization/error semantics are unresolved; no sequence or message schema is prescribed here.


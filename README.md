# HASHI Sidecar

**Bridge Windows System Service (Session 0) isolation to authorized user and administrator contexts — safely, explicitly, and without exporting credentials.**

`Hashi-Sidecar` is part of the **[HASHI Suite](#hashi-suite)**. It is a standalone native Windows CLI backed by on-demand Windows Task Scheduler workers that lets an authorized service account (such as [HASHI](https://github.com/Bazza1982/HASHI) running as `SYSTEM` in Session 0) coordinate tasks across `SYSTEM`, selected logged-on user accounts, and selected elevated administrator accounts.

> [!CAUTION]
> **High-privilege tool — use with explicit authorization and caution.**
> The purpose of `Hashi-Sidecar` is to give an authorized service principal controlled access to user and administrator execution contexts on Windows. A task grant with `allowAnyCode=true` deliberately permits broad program and script execution under the selected Windows identity. Scope every grant to a single approved task, enforce tight expiry, and revoke the grant immediately upon completion.

## Why HASHI Sidecar Exists

When **HASHI** (or another local automation service) runs as a **Windows System Service (`SYSTEM` in Session 0)**, Windows strictly isolates Session 0 from interactive user sessions:

- A Session 0 service cannot directly access a signed-in user's interactive desktop or GUI processes.
- It does not inherit a user's `HKCU` registry hive, per-user application settings, or existing signed-in application sessions.
- Safely restarting managed services/tasks or coordinating cross-session repairs requires explicit identity routing, PID-reuse guards, and durable request/result tracking that survives caller restarts.

**`Hashi-Sidecar` bridges this boundary without weakening Windows identity separation:**

- Routes every call by **explicit Windows SID** through a protected, integrity-checked installation registry.
- Dispatches work to **on-demand, windowless Windows Task Scheduler workers** running under the actual target token (`SYSTEM`, Limited user, or elevated local administrator) — no resident daemon and no network listener.
- Preserves **durable grants, encrypted intents, and at-most-once request results** across caller restarts (`task.restart` with verified process guards, `process.stop` with PID-reuse protection, `acl.plan`/`acl.apply`/`acl.restore`, and optional GitHub API operations).
- **Never copies or exports target credentials** out of Windows, and **never silently substitutes** `SYSTEM` when a requested user profile or logged-on session is unavailable.

Sidecar bundles the portable Node runtime supplied at installation and does not require HASHI, Hub, an AI model, or a resident Sidecar daemon. Other authorized automation clients can invoke the same native CLI.

## Architecture

```mermaid
flowchart LR
    Caller["Authorized Caller<br/>(e.g., HASHI Service in Session 0<br/>SYSTEM / Configured Publisher SID)"]
    CLI["hashi-sidecar.exe<br/>(Native CLI · No Network Listener)<br/>Validates Grant + Target SID Registry"]
    Store[("Protected Per-Target Store<br/>DPAPI-Protected Grants,<br/>Immutable Intents & Durable Results")]

    subgraph TS["On-Demand Windows Task Scheduler Workers (Windowless · Kill-on-Close Job Objects)"]
        W1["system Profile<br/>SYSTEM (Session 0)<br/>Services, ACLs, Offline Maintenance"]
        W2["user Profile<br/>Selected User (Limited Token)<br/>HKCU, User Files, App Settings"]
        W3["user-admin Profile<br/>Selected Local Admin (Elevated Token)<br/>Elevated Per-User Admin Tasks"]
    end

    Caller -->|"grant-create / call / submit / result"| CLI
    CLI <--> Store
    CLI -->|"Dispatch by Explicit Target SID"| W1
    CLI -->|"Requires Logged-On Session"| W2
    CLI -->|"Requires Local Admin + Logged-On Session"| W3
    W1 --> Store
    W2 --> Store
    W3 --> Store
```

For full design details, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [ADR 0010](docs/decisions/0010-standalone-account-broker.md).

## HASHI Suite

`Hashi-Sidecar` is maintained as part of the **HASHI Suite** — an ecosystem of independently maintained repositories for human–AI collaboration:

| Project | Role | License |
| --- | --- | --- |
| [HASHI](https://github.com/Bazza1982/HASHI) | Local-first Agent runtime, engine integration, and event-driven orchestration | MIT |
| [HASHI Workbench](https://github.com/Bazza1982/hashi-workbench) | Desktop and web workspace for interacting with and managing HASHI Agents | AGPL-3.0-only with optional commercial licensing |
| [HASHI Whiteboard](https://github.com/Bazza1982/Hashi_whiteboard) | Shared task ownership, coordination, and handoffs for people and AI agents | MIT |
| [HASHI Agent Presence](https://github.com/Bazza1982/hashi-agent-presence) | Optional local Windows desktop companion and character-based experience | MIT for software; separate character-pack terms |
| **[HASHI Sidecar](https://github.com/Bazza1982/Hashi-Sidecar)** *(this repo)* | Standalone Windows System Service (Session 0) bridge for authorized user-account and admin-task coordination | UNLICENSED (public source) |

Each project has its own installation instructions, release status, license, and third-party notices. Separately distributed closed-source services (such as Hub, SOK, and Compute) are not part of this open-source suite and are not required to install or run `Hashi-Sidecar`.

## Execution Profiles & Capabilities

| Profile | Runs as | Typical use | Requirements |
| --- | --- | --- | --- |
| `system` | `SYSTEM` in Session 0 | Machine settings, Windows services, ACL repair, offline-account maintenance | Configured authorized publisher |
| `user` | Selected user with a Limited token | User files, `HKCU`, per-user application settings | Existing profile and logged-on session |
| `user-admin` | Same selected user with an elevated token | Work requiring that administrator's identity | Local administrator and logged-on session |

### What it can do

- **Processes & Scripts**: Run programs with literal `argv` (`process.run`) and SHA-256-pinned PowerShell or Node scripts (`script.run`), bounded by kill-on-close Windows Job Objects.
- **System & Maintenance Operations**: Inspect and maintain files (`file.probe`), ACLs (`acl.inspect` / `plan` / `apply` / `restore`), processes (`process.inspect` / guarded `process.stop`), Windows services, registry values, and scheduled tasks (`task.restart` with optional PID-reuse process guards).
- **Reusable Task Grants**: Keep one time-bounded grant per approved task, with explicit revocation, timeout, and cancellation.
- **Durable & Idempotent Requests**: Persist requests and results across caller restarts (`submit` / `events` / `result` / `reconcile`) and reject conflicting request IDs so uncertain effects are never blindly replayed.
- **Multi-Account SID Isolation**: Route multiple local accounts by explicit Windows SID, each with separate protected grant/result stores and isolated temp/cache directories.
- **Optional GitHub Adapter**: Optionally call GitHub REST/GraphQL (`github.request` / `graphql`) using an explicitly enrolled Windows Git credential helper (`system` lane) or the target user's existing GitHub CLI login (`user` lane).

A standard user has no elevated-self profile (`user-admin` is unavailable). Use an explicitly authorized `system` operation or a selected local administrator for machine-wide work. Missing profiles or logged-on sessions return `unavailable`; Sidecar does not silently substitute another identity. `SYSTEM` Session 0 does not provide a user's interactive desktop, and existing application authentication remains owned by the actual user.

## Security & Authorization Model

- **External owner authorization**: The calling person or agent platform obtains the owner's authorization. A configured, actually elevated Windows principal issues a task grant that Sidecar enforces on later calls. Sidecar does not display a human approval dialog or infer consent from an agent or task label.
- **Strict binding**: Grants bind the machine, installation, Windows publisher SID, target profiles, capabilities, and expiry.
- **Shared-principal reality**: Multiple agents sharing `SYSTEM` are the same OS principal; this release does not authenticate those agents independently. Integrating platforms (such as HASHI) must enforce their own managed task/tool authority.
- **Broad code execution warning**: A grant with `allowAnyCode=true` deliberately permits broad administrator/user code execution. Typed operations (`file`, `acl`, `service`, `registry`, `task`) are structured conveniences, not a sandbox around arbitrary code. Use one grant per approved task and revoke it afterward.
- **At-most-once admission**: An uncertain external result (e.g., after timeout or interruption) must be reconciled by inspecting target state; never submit a new request ID to blindly retry a side-effecting operation.

## Requirements

- 64-bit Windows with Windows PowerShell 5.1, `ScheduledTasks`, and `LocalAccounts` modules.
- `SYSTEM` or an elevated local administrator for installation.
- The .NET Framework C# compiler (`csc.exe`) available to build the native helpers during installation.
- A portable Node.js 22 or 24 directory containing `node.exe` and its `LICENSE`.
- Explicit local Windows user SIDs; a target user must be logged on for `user` and `user-admin` execution.

The source has **zero npm dependencies**, so `npm install` is unnecessary. The optional GitHub provider determines whether Git or GitHub CLI (`gh`) is required. Domain/nested-group policy and specific third-party GUI workflows require separate qualification.

## Quick Start

Run setup through your elevated administrator or managed service execution channel. The default permitted issuer/publisher is `SYSTEM`. To use a human administrator terminal or another administrator service identity, explicitly add that verified Windows SID to `publisherSids` and `issuerSids`.

1. **Discover local account identities:**

   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\list-windows-accounts.ps1
   ```

2. **Prepare local account configuration:**
   Copy [examples/accounts.example.json](examples/accounts.example.json) to `config/local.json`, replace the target SID placeholder, and include every account you want to enroll. Keep the real configuration untracked.

3. **Install and build native helpers into a dedicated root:**

   ```powershell
   powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File .\scripts\install-sidecar.ps1 `
     -Mode Install `
     -InstallRoot '<AbsoluteInstallRoot>' `
     -AccountsFile '.\config\local.json' `
     -RuntimeRoot '<PortableNodeRoot>'

   $sidecar = '<AbsoluteInstallRoot>\bin\hashi-sidecar.exe'
   $targetSid = '<EnrolledTargetSid>'
   & $sidecar version
   & $sidecar targets
   & $sidecar --target-sid $targetSid capabilities
   ```

4. **Issue a scoped grant, execute a read-only identity check, and revoke:**
   Copy [examples/task.example.json](examples/task.example.json) to a private task scope file. Describe the actual approved task, select available profiles/capabilities, and use the actual permitted caller SID. From that configured caller:

   ```powershell
   $grant = & $sidecar --target-sid $targetSid grant-create --input-file '<AbsoluteScopeJson>' | ConvertFrom-Json
   $requestId = [guid]::NewGuid().ToString()
   & $sidecar --target-sid $targetSid call --grant $grant.grant.id --profile user --operation identity --request-id $requestId
   & $sidecar --target-sid $targetSid result --request-id $requestId
   & $sidecar --target-sid $targetSid grant-revoke --grant $grant.grant.id
   ```

The `identity` example makes no target configuration change. To run a program, use `process.run` with an absolute executable, a literal `args` array, `cwd`, and optional `stdin`/`timeoutMs`. For scripts, use `script.run` with `interpreter`, `script`, its lowercase SHA-256, `args`, and `cwd`. See [docs/STANDALONE_OPERATIONS.md](docs/STANDALONE_OPERATIONS.md) for operation details and examples.

Each enrolled account has its own grants, requests, and results. Every account-specific call requires `--target-sid`, including `result` lookup, even when only one account is enrolled.

## Development and Validation

```powershell
npm.cmd run check
npm.cmd run check:public
```

- `npm.cmd run check`: Runs syntax, JSON, PowerShell parser, documentation link, source-boundary, and unit/native Windows tests.
- `npm.cmd run check:public`: Inspects the working tree and every reachable Git-history blob for local identity, network/path, and generated-state leaks. A separate maintained Gitleaks scan covers credential signatures in both the working tree and Git history; see [docs/PUBLICATION.md](docs/PUBLICATION.md).

Source tests run on Windows and Linux; Windows-only token, ACL, session, and job checks require Windows. Real installed acceptance uses explicitly selected disposable roots and accounts and is separate from default CI. See [docs/VERIFICATION.md](docs/VERIFICATION.md).

## Further Reading

- [Architecture](docs/ARCHITECTURE.md)
- [Installation, repair, and operations](docs/STANDALONE_OPERATIONS.md)
- [Maintenance operations (ACLs, guarded process stop, task restart)](docs/MAINTENANCE_OPERATIONS.md)
- [Account-broker design (ADR 0010)](docs/decisions/0010-standalone-account-broker.md)
- [Optional GitHub compatibility](docs/GITHUB_SIDECAR_OPERATIONS.md)
- [Public-source publication checks](docs/PUBLICATION.md)
- [Verification and its limits](docs/VERIFICATION.md)

## License

License metadata is `UNLICENSED`; no open-source license grant is currently included. The `package.json` `"private": true` flag prevents accidental npm publication and does not determine GitHub repository visibility.

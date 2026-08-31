# Codebase & Security Audit Report for 1Code (21st Agents)

## Executive Summary
This audit provides a comprehensive evaluation of the **1Code / 21st Agents** codebase (Electron 33, React 19, TypeScript, tRPC, Drizzle ORM/SQLite, Anthropic Claude Code SDK). Overall, the application exhibits high-quality TypeScript architecture, clean tRPC type-safety between main and renderer processes, proper OS keychain usage via `safeStorage`, and context isolation in Electron.

However, several security risks, architectural edge-cases, and operational issues were identified during this audit. Below is a detailed breakdown of findings categorized by severity.

---

## 1. High Severity Findings

### H-01: Insecure Unencrypted Fallback in `AuthStore`
- **Location:** `src/main/auth-store.ts` (lines 48–56)
- **Description:** When `safeStorage.isEncryptionAvailable()` returns `false` (e.g. headless environments, unsupported Linux Secret Service setups, or CI environments), `AuthStore` falls back to writing sensitive user session tokens in plaintext to `auth.dat.json` on disk.
- **Impact:** Any process with local user privileges can read full authentication and refresh tokens.
- **Recommendation:** Avoid silent plaintext fallback for authentication credentials. Warn the user or fail gracefully with an explicit error when hardware/OS token protection is unavailable.

### H-02: Missing Origin / Sender Authorization in Streaming IPC Handler
- **Location:** `src/main/windows/main.ts` (lines 351–407)
- **Description:** While `api:signed-fetch` validates `validateSender(event)`, `api:stream-fetch` also validates the sender, but chunk events sent back (`stream:${streamId}:chunk`) do not restrict target frame or validate stream ownership. Furthermore, `window:unlock-devtools` IPC handler accepts requests from any frame without origin or sender verification.
- **Impact:** Compromised renderer views or malformed web frames could invoke internal developer APIs or intercept background IPC streams.
- **Recommendation:** Enforce strict `validateSender(event)` checks on all IPC invocation endpoints (`window:unlock-devtools`, zoom/badge handlers, etc.) and restrict stream events to validated sender windows.

---

## 2. Medium Severity Findings

### M-01: Deep Link Scheme Registration Conflict & Validation Gaps
- **Location:** `src/main/index.ts` (lines 165–187)
- **Description:** Deep links (`twentyfirst-agents://auth?code=...` or `twentyfirst-agents-dev://`) extract search parameters without verifying state nonces or state parameter matching. Additionally, OS-level custom URL protocol handlers can be hijacked by other local application installations.
- **Impact:** Authorization codes delivered via protocol handlers could potentially be intercepted or injected.
- **Recommendation:** Implement a cryptographically random `state` parameter generated during `startAuthFlow` and validate it upon receiving deep links.

### M-02: Local HTTP Auth Callback Server Listening on Fixed Port
- **Location:** `src/main/index.ts` (lines 201–357)
- **Description:** The embedded local HTTP server listens on fixed `AUTH_SERVER_PORT`. If another process on the machine binds or listens on this port, auth callbacks could fail or be proxied. Additionally, the server lacks CORS headers and rate-limiting.
- **Impact:** Denial of Service for authentication flow or local port contention.
- **Recommendation:** Use dynamic ephemeral ports for local OAuth redirect listeners or strictly validate Host headers and request paths.

### M-03: `Electron.WebPreferences` Disabled Electron Sandbox
- **Location:** `src/main/windows/main.ts` (line 457)
- **Description:** `sandbox: false` is explicitly set in `webPreferences` with the comment `Required for electron-trpc`.
- **Impact:** Disabling renderer sandboxing increases the attack surface if an attacker achieves Remote Code Execution (RCE) inside the renderer process.
- **Recommendation:** Isolate native Node.js APIs strictly to the main process via tRPC IPC IPC adapters without relying on unsandboxed renderer configurations where feasible.

---

## 3. Low Severity & Advisory Findings

### L-01: Command Injection Hardening for Tool Mentions
- **Location:** `src/main/lib/trpc/routers/claude.ts` (lines 75–83)
- **Description:** Tool mention parsing sanitizes tool names using `/^[a-zA-Z0-9_-]+$/`. This is a good security control; however, user prompts with unparsed `@[file:...]` parameters are formatted into prompt text directly without prompt sanitization.
- **Impact:** Low risk of prompt injection if untrusted third-party inputs are included in file paths.
- **Recommendation:** Continue sanitizing all mention tokens before merging into Claude prompt contexts.

### L-02: `node-pty` Build Dependency Issues on Certain Platforms
- **Location:** `package.json` / native dependencies
- **Description:** `node-pty` native compilation depends on system Python `distutils` which is deprecated/removed in Python 3.12+.
- **Impact:** Dev build failures on modern Linux distributions when running `bun install` without legacy setuptools/distutils.
- **Recommendation:** Upgrade `node-pty` to a version compatible with Node 22 / Python 3.12 or use prebuilt binaries.

### L-03: Stale Database / Session References on Process Crashes
- **Location:** `src/main/lib/trpc/routers/claude.ts` (lines 1040–1050)
- **Description:** If the main Electron process is forcibly killed during an active stream, `subChats.streamId` remains populated until the next app launch or stream interaction.
- **Impact:** Temporary stale UI indicators showing an active stream after a crash.
- **Recommendation:** Add a startup cleanup routine in `initDatabase()` or `app.whenReady()` to reset orphaned `streamId` entries in SQLite.

---

## Architecture & Code Quality Summary
- **Type Safety:** Excellent use of tRPC and Drizzle ORM ensuring end-to-end type safety between frontend UI and main process database operations.
- **State Isolation:** Sub-chat tabs and git worktree isolation (`worktreePath`) provide clean isolation between parallel development tasks.
- **Key Storage:** `AnthropicAccounts` and `ClaudeCodeCredentials` use Electron's `safeStorage` OS Keychain wrapper.

---
*End of Audit Report.*

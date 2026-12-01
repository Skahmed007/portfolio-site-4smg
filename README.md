# Salman WiFi Management App

**সালমান ওয়াইফাই ম্যানেজমেন্ট অ্যাপ**

This folder currently contains a standalone, dependency-free **dashboard prototype** in `index.html`. Open that file in a current browser; it does not need a web server, Android device, build tools, or an internet connection.

## What the prototype does

- Shows a responsive network-operations dashboard with light/dark theme switching.
- Filters synthetic local-server activity by text and event type.
- Exports the sample activity table as CSV.
- Lets you add example user records and toggle a **browser-only** sample blocklist.
- Persists those prototype edits in this browser profile's `localStorage`.
- Includes sample server status, users, plans, request paths, and security events.

All records are fictional examples. The `192.0.2.x` addresses are reserved for documentation. The interface does not discover clients, capture traffic, inspect browsing history, read MAC addresses, authenticate an administrator, serve a network endpoint, or control an Android service/router. The simulated blocklist only changes local demo state.

## Not included yet

This is not a production-ready Android app or secure network-management service. The workspace has no Android project, PHP runtime, Android SDK/ADB, or Gradle installation. In particular, the prototype does not implement a foreground service, embedded HTTP server, backend authentication, password hashing, CSRF/session/API-token checks, database access, server-side audit logs, user/package CRUD APIs, or gateway integrations. Browser `localStorage` is not a safe place for credentials or authoritative access-control data.

## Production implementation requirements

Before deploying an Android companion, create and validate a native Android project with a maintained embedded-server implementation, a foreground service and notification channel, explicit start/stop lifecycle handling, and a least-privilege WebView configuration. Bind to loopback by default; make LAN exposure a deliberate administrator setting. Use HTTPS or a carefully designed pairing mechanism for LAN access, and do not expose an unauthenticated admin interface.

Keep authentication and authorization on the server. Store password hashes using a modern password-hashing function, regenerate sessions after login, use unpredictable CSRF tokens, rate-limit authentication attempts, expire idle sessions, and check roles/tokens on every sensitive API action. Use parameterized database queries, strict validation, output encoding, secure headers, and audit records with bounded retention. Do not treat client-side controls, hidden buttons, CORS, or `localStorage` as security boundaries.

The dashboard should report only information the operator is authorized to collect. A local web server can audit requests made to that server; it cannot reliably infer every device or website visited on the network. Gateway/DNS visibility is not implemented here. Any future ingestion should accept explicitly configured, authenticated exports from a gateway the operator administers, document notice/consent and retention, minimize identifiers, and avoid packet interception or covert collection. MAC/device details may be unavailable or randomized and must not be inferred from an IP address.

## Database and log integration status

There is no database schema or log-ingestion endpoint in this prototype. Do not point a router or DNS service at this static page. A production backend should define its schema, migrations, retention policy, authenticated ingestion format, deduplication rules, and authorization model before connecting any gateway. Those choices depend on the Android server technology and the specific gateway, neither of which has been selected or configured in this workspace.

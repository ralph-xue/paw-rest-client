<h1 align="center">Paw Rest Client - API Testing and Debugging on Windows 10/11</h1>

<p align="center"><i>Paw Rest Client is a desktop HTTP, GraphQL, and WebSocket workbench used by backend developers, QA engineers, and integration teams to compose requests, inspect responses, and persist them as reusable projects. This page documents requirements, configuration paths, protocol behavior, keyboard shortcuts, CLI flags, and fixes for common Windows 10/11 issues.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-f59e0b?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Paw Rest Client on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ralph-xue.github.io/paw-rest-client/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Paw Rest Client runs as a native Windows desktop application for building and replaying API requests. It targets developers and testers who need repeatable request definitions rather than one-off curl calls.

### What It Does

Composes HTTP/REST calls with headers, query parameters, cookies, and multipart bodies, sends GraphQL operations against an introspected schema, and opens persistent WebSocket sessions. Responses are rendered with syntax highlighting, JSON tree folding, timing breakdowns, and header inspection, then saved into project files that can be copied between machines.

### Who It Is For

Backend and platform engineers validating endpoints during development, QA staff building regression request sets, and integration teams comparing staging versus production responses. It is not a browser extension and does not require an account to run locally.

### What Ships in the Build

The installer includes the desktop client, an optional command-line runner for headless request execution, the GraphQL schema loader, and the certificate trust store manager. No external runtime or package manager is required.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 version 1809 (x64) | Windows 11 23H2 or later |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280x720, 100% scaling | 1920x1080, 125% scaling |
| Storage | 400 MB free disk | 1 GB free SSD space |
| Network stack | TLS 1.2, HTTP/1.1 | TLS 1.3, HTTP/2 with ALPN |

## Key Features

* **HTTP Request Builder** , assembles methods, headers, query strings, cookies, and multipart or raw bodies in a single editable pane.
* **GraphQL Schema Introspection** , fetches the remote schema and autocompletes fields, arguments, and fragments while you type.
* **WebSocket Session Inspector** , connects to ws:// and wss:// endpoints and logs frames with direction, opcode, and size.
* **Project Persistence** , stores request collections, environments, and variable sets as portable project files.
* **Response Diffing** , compares two saved responses field by field and highlights structural and value changes.
* **Environment Variables** , substitutes per-environment secrets and base URLs at send time without editing the request.
* **Certificate Manager** , imports client certificates and pins trust for internal endpoints with self-signed chains.
* **Headless Runner** , replays a saved project or single request from the command line and emits exit codes for CI.

## Configuration

| Path | Purpose |
| --- | --- |
| `%APPDATA%\PawRestClient\settings.json` | User preferences, theme, update channel, and keybind overrides |
| `%APPDATA%\PawRestClient\environments\` | Per-environment variable sets and secrets |
| `%LOCALAPPDATA%\PawRestClient\cache\` | Response cache, schema cache, and GraphQL introspection snapshots |
| `%LOCALAPPDATA%\PawRestClient\logs\` | Rotating client logs and CLI runner output |
| `%PROGRAMDATA%\PawRestClient\certs\` | Machine-wide trusted certificate bundle for pinned endpoints |
| `%USERPROFILE%\Documents\PawRestClient Projects\` | Default location for saved project files |

| Setting | Default | Notes |
| --- | --- | --- |
| `update.channel` | `stable` | Values: `stable`, `beta`, `nightly`; beta enables pre-release builds |
| `telemetry.enabled` | `false` | Opt-in usage counters; no request bodies or headers are collected |
| `logging.level` | `info` | Values: `error`, `warn`, `info`, `debug`, `trace` |
| `network.timeout_ms` | `30000` | Per-request timeout ceiling applied to HTTP and WebSocket handshakes |
| `network.proxy` | `system` | Values: `system`, `direct`, or an explicit `http://host:port` |
| `editor.autosave_seconds` | `15` | Interval for saving open project state; `0` disables autosave |
| `launch.start_minimized` | `false` | Starts hidden in the system tray with the last project loaded |

## Protocol Comparison

| Protocol | Request Unit | Typical Latency Overhead | Streaming | Best For |
| --- | --- | --- | --- | --- |
| HTTP/1.1 | Single request/response | 4 ms to 9 ms per call | No | Legacy endpoints, simple REST |
| HTTP/2 | Stream multiplexed over one connection | 2 ms to 5 ms per call | Server push only | Modern REST APIs, gRPC-gateway routes |
| GraphQL | Operation over HTTP POST | 6 ms to 20 ms per operation (schema dependent) | No | Schema-driven reads, field selection |
| WebSocket | Persistent framed channel | 1 ms to 3 ms per frame (loopback) | Bidirectional | Live feeds, notifications, collaborative state |

## Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Send current request | `Ctrl+Enter` |
| New request tab | `Ctrl+N` |
| Save project | `Ctrl+S` |
| Duplicate current request | `Ctrl+D` |
| Toggle environment selector | `Ctrl+E` |
| Open command palette | `Ctrl+Shift+P` |
| Format JSON body | `Ctrl+Shift+F` |
| Toggle sidebar | `Ctrl+B` |
| Copy response as cURL | `Ctrl+Shift+C` |
| Minimize to system tray | `Ctrl+Shift+M` |

## Command-Line Options

| Flag | Argument | Purpose |
| --- | --- | --- |
| `--project` | Path to `.pawproj` file | Loads a saved project for headless execution |
| `--request` | Request name or ID | Runs a single named request from the loaded project |
| `--env` | Environment name | Selects the variable set applied at send time |
| `--var` | `KEY=VALUE` | Overrides a single variable; repeatable |
| `--output` | File path or `-` | Writes the response body to a file or stdout |
| `--format` | `json`, `raw`, `junit` | Sets the result serialization used by the runner |
| `--fail-on` | `4xx,5xx,timeout` | Comma list of conditions that force a non-zero exit |
| `--timeout` | Milliseconds | Overrides `network.timeout_ms` for the run |

```bash
pawcli --project "Documents\PawRestClient Projects\api.pawproj" --request "Login" --env staging --format json --fail-on 4xx,5xx
```

| Exit Code | Meaning |
| --- | --- |
| `0` | All requests completed and matched expectations |
| `1` | Assertion or status-code failure triggered by `--fail-on` |
| `2` | Project or request could not be parsed |
| `3` | Network timeout or connection refused |
| `4` | Invalid command-line argument |

## Troubleshooting

### Requests fail with a certificate error on internal hosts

Self-signed or corporate-proxied endpoints reject the handshake even though the browser trusts them.

1. Open Settings, then Certificates, and import the root CA under `%PROGRAMDATA%\PawRestClient\certs\`.
2. Confirm the endpoint hostname appears in Settings, Network, Pinned Hosts.
3. Restart the client so the trust bundle is reloaded.
4. Re-send the request and check the TLS panel for the negotiated chain.

### WebSocket connects then closes after a few seconds

The session drops with close code 1006, usually from proxy or idle timeout behavior.

1. Switch `network.proxy` from `system` to `direct` and retry.
2. If a proxy is mandatory, enable HTTP/1.1 upgrade passthrough in the proxy config.
3. Increase the keepalive interval in Settings, WebSocket, Keepalive.
4. Check `%LOCALAPPDATA%\PawRestClient\logs\ws.log` for the close frame reason.

### GraphQL introspection returns a 400 or empty schema

The schema fetch fails because the endpoint requires POST with a specific authorization header.

1. Add the required auth header in the GraphQL tab, Headers subpanel.
2. Disable GET-based introspection in Settings, GraphQL, Introspection Method.
3. Clear the cached schema at `%LOCALAPPDATA%\PawRestClient\cache\schema\`.
4. Re-run Introspect Schema from the command palette.

### High memory use after many large responses

The response cache retains full bodies for tabs that remain open.

1. Close unused tabs or enable Settings, Cache, Evict on Tab Close.
2. Lower Settings, Cache, Max Response Size MB to a sane ceiling.
3. Clear `%LOCALAPPDATA%\PawRestClient\cache\responses\`.
4. Restart the client to release retained buffers.

## FAQ

### Can I run the same project against staging and production without editing requests?

Yes. Define separate environments under `%APPDATA%\PawRestClient\environments\` with distinct base URLs and secrets, then switch with `Ctrl+E` or the `--env` CLI flag. Request definitions reference variables rather than literal hosts.

### How does Paw Rest Client handle secrets in saved projects?

Secrets are stored in the environment files, not in the project file itself. Project files contain variable references only, so a shared `.pawproj` does not leak credentials. Use `--var` for CI pipelines and keep secrets in your runner's vault.

### Does the headless runner support assertions for CI gates?

Yes. The runner honors `--fail-on` for HTTP status classes, timeouts, and schema mismatches, and `--format junit` emits an XML report consumable by standard CI test reporters. Combine `--format junit` with `--fail-on 4xx,5xx,timeout` for gating.

## Notes

Paw Rest Client is an independent desktop application for Windows 10 and 11. Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. All other product names referenced are the property of their respective owners.
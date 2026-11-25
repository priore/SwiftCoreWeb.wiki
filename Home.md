# SwiftCoreWeb docs

[← project README](https://github.com/priore/SwiftCoreWeb/blob/master/README.md)

Full guide to SwiftCoreWeb, organized so a beginner can find "how do I do X" without reading the
whole library reference first. If you just want the fastest possible taste of the library, the
[project README](https://github.com/priore/SwiftCoreWeb/blob/master/README.md) has a one-screen Hello World — come here once you're ready to build
something real.

This index mirrors the folder structure: **Foundation** (shared by every app), then two parallel
sections — **Web** (serving pages/UI) and **API** (serving JSON/REST) — then **Reference**. Both
sections follow the same shape (Getting Started → Basic Examples → Advanced Examples → Auth &
Security), so once you know one you already know how to navigate the other.

## Foundation

Read these first, regardless of whether you're building a web app, an API, or both on the same server.

- [Getting started](Getting-Started) — install, Hello World, project layout, running the Showcase app.
- [Routing and middleware](Routing-and-Middleware) — Minimal API vs `@Controller`, route templates, parameter binding, the middleware pipeline.
- [Secrets and certificates](Secrets-and-Certificates) — generating JWT signing secrets and TLS certificates (self-signed and CA-issued), storing them in the Keychain.
- [Peer-to-peer access](Peer-to-Peer-Access) — reach the app from a paired device with no open port and no server in between (`SwiftCoreWebP2P`): pairing by QR, SSH tunnel, per-device identity.
- [Peer-to-peer from another network: set-up guide](Peer-to-Peer-Remote-Setup) — step by step, on a free Google Cloud server: the relay (coturn) and the rendezvous that let a phone on 4G/5G reach the app.
- [Testing guide](Testing-Guide) — testing routes, auth, and middleware with `TestHost`.
- [FAQ and troubleshooting](FAQ-and-Troubleshooting) — the obvious questions, the "is X even possible on iOS" questions, and common gotchas.

## Web — serving pages and UI

- [Getting started](Web-Getting-Started) — your first served page: static files, SPA hosting, server-rendered templates.
- [Basic examples](Web-Basic-Examples) — a static page, a form post, a server-rendered page with a model.
- [Advanced examples](Web-Advanced-Examples) — a linked multi-page site, zero-build Vue, the full Vite workflow, WebSocket and SSE pages.
- [Auth and security](Web-Auth-and-Security) — protecting pages, cookies/sessions, CORS, security headers.
- [On-device dashboard guide](Web-Dashboard-Guide) — the on-device dashboard course (`SwiftCoreWebDashboard`): a live console on the device's own screen for the server running on it.
- [Live Pages guide](Web-Live-Pages-Guide) — Vue components wired to Swift event handlers, Livewire-style: click in the browser, run Swift on the server, page updates; includes file upload and download.
- [Blob downloads in WKWebView](Web-Blob-Downloads) — make `URL.createObjectURL` + `<a download>` and attachment links work unchanged inside a `WKWebView` (`useBlobDownloads`, the shim, the optional `SwiftCoreWebKit` helper).

## API — serving JSON and REST

- [Getting started](API-Getting-Started) — your first JSON route, `Results`, `ProblemDetails`.
- [Basic examples](API-Basic-Examples) — a single GET/POST route, parameter binding from query/route/body, file upload/download, per-route body limits.
- [Advanced examples](API-Advanced-Examples) — a full CRUD API: routes, `@ApiModel`, DI, rate limiting, OpenAPI docs, tested end to end.
- [Auth and security](API-Auth-and-Security) — JWT, a custom API-key scheme, authorization policies, TLS on APIs.

## Reference

- [.NET naming table](Dotnet-Naming-Table) — ASP.NET Core Minimal API → SwiftCoreWeb naming table, for developers coming from .NET.

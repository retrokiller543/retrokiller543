# Hi, I'm Emil 👋

I'm a developer from Sweden who mostly writes Rust. I like building the layer underneath the application: frameworks, typed APIs and macros that turn runtime surprises into compile errors.

> Boilerplate should be generated. Ownership should remain explicit.

## 🌊 Upwell

**[Upwell](https://github.com/upwell-rs/upwell)** is my main project: an application framework for Rust, in the spirit of what Spring is for Java. You write typed components, and the framework wires them together and runs their lifecycle.

> [!WARNING]
> The published crates aren't updated for the move to the [upwell-rs](https://github.com/upwell-rs) organization yet. A new release is coming soon. Until then, treat the GitHub repositories as the source of truth.

- **Compile-time dependency injection**: a missing provider fails `cargo check`, not production
- **Scopes and lifecycle**: from app-wide singletons down to a single request
- **Protocol-agnostic**: HTTP (on axum) and RPC sit on top of the same core
- **Typed clients for free**: generated from your service definitions, including a WASM/TypeScript browser client
- **You keep `main`**: the framework never takes over your entrypoint or runtime

### Where it's heading: [1.0](https://github.com/upwell-rs/upwell/issues/515)

1.0 ships the framework core only, meaning what a plugin can't provide. Everything else builds on top of it:

- **A small core**: dependency injection, scopes, lifecycle and extension points
- **Protocols in their own repositories**: HTTP with swappable backends, and RPC
- **Config as a plugin**, built on aquifer
- **Contract-first APIs**: define a [spec](https://github.com/upwell-rs/upwell/issues/217) once as a Rust trait, shared by server and client
- **Several protocols in one app**, composed as a tuple like `(Http, Rpc)`

[Read the docs →](https://upwell-docs-production.up.railway.app/)

### The ecosystem around it

Libraries under [upwell-rs](https://github.com/upwell-rs), each usable on its own:

| Project | What it does |
| --- | --- |
| [**rupa**](https://github.com/upwell-rs/rupa) | Explicit, database-agnostic repository layer for SQL. Nothing is inferred from names, and a query means the same thing on every backend. |
| [**aquifer**](https://github.com/upwell-rs/aquifer) | Layered, format-agnostic configuration with placeholders and all-or-nothing reload. |
| [**vetter**](https://github.com/upwell-rs/vetter) | Typed, declarative validation with static dispatch and no allocation on success. |
| [**upwell-security**](https://github.com/upwell-rs/upwell-security) | Composable security contracts for Rust applications. Early days. |

## 🔧 Also building

| Project | What it does |
| --- | --- |
| [**helm-rs**](https://github.com/retrokiller543/helm-rs) | A typed Rust API for Helm 4, with swappable backends. |
| [**uikit**](https://github.com/retrokiller543/uikit) | A headless UI kit shared by Svelte, Astro and GPUI apps. |
| [**gpui-fetch**](https://github.com/retrokiller543/gpui-fetch) | Cached, deduplicated async queries for GPUI. |
| [**release-flow**](https://github.com/retrokiller543/release-flow) | GitHub Actions for releasing Rust crates, with pre-releases on branches. |
| [**claude-statusline**](https://github.com/retrokiller543/claude-statusline) | My fork of a fast Claude Code statusline written in Zig. |

Some older crates people still use: [sqlx_utils](https://github.com/retrokiller543/sqlx_utils) and [api-forge](https://github.com/retrokiller543/api-forge).

## 🏠 Off the clock

I run a mixed amd64/arm64 k3s homelab, managed with GitOps and self-hosting my own Git, CI, secrets and monitoring.

## 🧰 Toolbox

**Languages:** Rust · TypeScript · Go · Java · C# · C++  
**Web:** axum · Svelte · Astro · WebAssembly  
**Infra:** Kubernetes · Helm · Argo CD · Docker · PostgreSQL · Linux

## 📫 Find me

[LinkedIn](https://linkedin.com/in/emilschutt) · [YouTube](https://www.youtube.com/@tosic.killer) · [Discord](https://discord.gg/kPcN5KhwVt) · [Email](mailto:emil.schutt@gmail.com) · [Buy me a coffee](https://www.buymeacoffee.com/tosic.killer)

<sub>418: I'm a teapot 🫖</sub>

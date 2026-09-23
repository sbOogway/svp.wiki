Decisions taken on 2026-09-19, before any product code; the frontend and the
parts of transport and deployment that depended on it were revised on
2026-09-23. Each section states the
decision, the alternatives considered, and why. Update this page when a decision
changes; it is the source of truth, not the chat that produced it. How the code
implements a decision is documented in the code, not here.

## Goal

Ingest trades from as many crypto venues as possible, aggregate them locally into
candles enriched with volumetric fields, and stream them to a native chart app.
Volumetric analysis (buy/sell volume, delta, CVD, later volume profile and
footprint) is the core feature; order execution is out of scope for now.

## Backend: pure Rust on NautilusTrader

- `nautilus-live` (`LiveNode`), `nautilus-model`, `nautilus-common` and the venue
  adapter crates, **pinned to an exact version** (the Rust API changes between
  the ~biweekly releases; 0.64.0 requires Rust 1.98.1, see `rust-toolchain.toml`).
- One `LiveNode` holds one data client per venue and market (spot, futures),
  since several adapters need a separate client per product type. Every crypto
  adapter in the Rust tree ships a `DataClientFactory` and implements `subscribe_trades`; public trade
  streams need no API keys.
- One trade subscription per instrument per venue. All timeframes are built
  **locally** by Nautilus' `DataEngine` from that stream (`BarType`
  `…-LAST-INTERNAL`, `TimeBarAggregator` etc.). No kline subscriptions for live
  data; exchange klines are only used for historical backfill (M5).
- `SvpActor` implements `DataActor`: subscribes in `on_start`, keeps a per-open-bar
  accumulator per timeframe fed by `on_trade` (aggressor side → buy/sell volume,
  trade count, VWAP) and reconciles it with the OHLCV bar delivered by `on_bar`.
- Volumes are normalized to base-asset quantity using instrument metadata
  (linear vs inverse contracts differ across venues).
- **Logging**: the Nautilus kernel registers the global `log` logger and refuses
  to start if another one is present, so the binary installs its `tracing`
  subscriber *without* the `log` bridge (`set_global_default`, not
  `fmt().init()`). Code that runs inside the node (actors) uses `log`; the web
  server uses `tracing`. Filters: `NAUTILUS_LOG` and `RUST_LOG` respectively.
- **Trade streams are venue-specific**: Binance futures deliver `aggTrade`
  (fills of one taker order at one price merged), so `n_trades` counts
  aggregated trades there, not individual fills. Recorded per venue as each
  adapter lands (M1 #8).
- **Threading**: the Nautilus node is single-threaded (`Rc<RefCell>`, `!Send`).
  The actor does no I/O; it pushes `BarEvent`s into a `tokio::sync::broadcast`
  channel. The web server consumes that channel on the multi-threaded runtime.
  Alternative considered: one node per venue for fault isolation — deferred,
  the venue list is config-driven so this is a deployment change later.

## Transport: REST for history, WebSocket for live

- `axum` + `tower-http`. `GET /api/instruments`, `GET /api/bars`, `GET /healthz`;
  `/ws` for streaming.
- Protocol: a single serde tagged enum pair (`ClientMsg`/`ServerMsg`) in
  `svp-protocol`, a crate both the server and the app depend on, so there is
  no code generation. It stays free of tokio and Nautilus so the app never
  compiles them. JSON encoding for now; since both ends are serde, a binary
  format (postcard, MessagePack) changes the codec, not the types.
- `StreamId` = `venue:symbol:timeframe`. Config defines *canonical asset groups*
  (e.g. `btc-perp` → all venue ids) for the UI.
- On subscribe the server sends a snapshot from a per-stream ring buffer, then
  updates. Open-bar updates are coalesced (~200 ms); closed bars are sent
  immediately. `broadcast::Lagged` → resend snapshot; the node thread is never
  blocked by a slow client.
- Security regardless of deployment: per-connection stream cap, frame-size and
  idle limits. Cloudflare Access JWT verification is a feature flag, off for
  local use. No `Origin` allowlist or CORS: they only matter for browser
  clients, and the client is a native app.

## Frontend: native Iced app

- A desktop app (`svp-app`) built on [Iced](https://iced.rs), a client of the
  `svp` server over WebSocket. Native only for now; Iced can also build for the
  web if that is ever needed.
- Footprint charts (bid/ask volume per price level per candle) are the core
  view, and no charting library draws them, so the chart is our own: an Iced
  `canvas` split into layers (history, live candle, crosshair overlay), each
  with its own `canvas::Cache`. A new trade clears only the live layer; pan and
  zoom clear the history layer; the mouse clears only the overlay. If the
  footprint cells get too heavy for the canvas, they move to a `shader` widget
  (wgpu, all cells and digit glyphs in a couple of instanced draw calls).
- Iced redraws only when a message arrives, and keeps cached drawing between
  frames. That is what ruled out the alternatives below.
- Rejected:
  - Vite + React + TypeScript + KLineChart (the original decision): the
    footprint would be a custom `draw` indicator anyway, and it costs a second
    language, a second toolchain and `ts-rs` code generation. Its scaffold is
    removed in [#55](https://github.com/sbOogway/svp/issues/55).
  - A Rust → WASM browser UI (Leptos, with the chart on WebGL2 or canvas 2D):
    workable, but every draw call crosses the WASM↔JS boundary, WebGL has no
    text, and nothing requires the browser.
  - egui / eframe, Dear ImGui: immediate mode, every repaint rebuilds every
    shape on the CPU.
  - SDL: a C library built around a redraw-every-frame game loop, no UI
    toolkit, text through SDL_ttf/FreeType, and emscripten (incompatible with
    `wasm-bindgen`) for the web.
  - Slint: redraws only what changed, but its licensing is awkward for an MIT
    project.
  - winit + wgpu directly: full control, but menus, text and layout by hand.
- Indicators that need trades (volume, buy/sell, delta, VWAP, profile,
  footprint) are computed on the server and shipped on the bar. Indicators
  derived from candles (EMA, RSI…) are computed in the app.

## Deployment

- `cargo run` of the `svp` binary is the backend; `svp-app` connects to it,
  locally or remotely.
- Remote deployment: backend on own infrastructure behind **Cloudflare Tunnel**
  (no open ports) with **Cloudflare Access** in front (identity-based auth;
  the backend verifies `Cf-Access-Jwt-Assertion`). The app authenticates to
  Access with a service token (`CF-Access-Client-Id` / `CF-Access-Client-Secret`
  headers on the WebSocket handshake).
- Replaced: frontend on GitHub Pages published from the `post-merge` hook,
  and the binary serving `frontend/dist`. Both existed only for the browser
  frontend.

## Workflow

- GitHub: issues, milestones, PRs into a protected `main`, Conventional Commits.
  Rebase-merge is the only merge method: every commit lands on `main` as-is,
  history stays linear.
- **No GitHub Actions.** All checks run locally as git hooks, managed by
  [prek](https://prek.j178.dev) (`prek.toml`): fast checks on touched areas
  at commit, Conventional Commits on the message, the full `make ci` before a
  push, and after a pull of `main` (main only moves by merging PRs): pruning
  merged branches. `make ci-clean` builds from scratch before a release.
  Alternative replaced: hand-written scripts under `.githooks/` enabled by
  `core.hooksPath` — flaky, because each script re-implemented file selection
  and push-range parsing, which prek does itself.
- Known trade-offs, accepted for a solo project: hooks can be bypassed with
  `--no-verify` and GitHub cannot require them; nothing runs unattended
  (scheduled audits, clean-machine builds). Revisit if a second contributor joins.

## Milestones

M0 Foundations · M1 Multi-venue trade-driven aggregation · M2 Streaming core ·
M3 Chart MVP · M4 Assets, bar types, remaining venues · M5 Hardening & deploy.
Details and acceptance criteria live on the GitHub milestones (M2 and M3 are
being updated for the native frontend in [#55](https://github.com/sbOogway/svp/issues/55)).

# Qwik + Deno — Production Build Issues

Minimal Qwik City app scaffolded with `deno run -A npm:create-qwik@latest empty` and adapter added via `deno task qwik add deno`. Demonstrates three issues preventing production builds under Deno.

## Prerequisites

- Deno >= 2.6

## Setup

```bash
deno install
```

## Issue 1: `qwik build` fails under Deno

```bash
deno task build
# ❌ TypeError: (0 , import_node_events11.addAbortListener) is not a function
```

`qwik build` uses `execa` which calls `node:events.addAbortListener` — not yet implemented in Deno.

## Issue 2: Manual build workaround — SSG stub

Since `qwik build` doesn't work, try building manually:

```bash
deno task build.client   # ✅ OK
deno task build.server   # ⚠️ Server files are built, but exits with code 1
```

The vite server build succeeds, but the SSG step that runs afterwards calls `@builder.io/qwik-city/static/deno` which is a stub that prints "Deno not implemented" and calls `Deno.exit(1)`. The Node implementation (`static/node`) works fine under Deno's Node compat layer.

## Issue 3: Client manifest not passed to server build

The server files from Issue 2 exist, but contain `const manifest = null` for `@qwik-client-manifest`:

```bash
deno task serve
# ❌ "Missing client manifest"
# ❌ "serializeQRL: Cannot resolve symbol _hW"
# ❌ QWIK ERROR Code(31)
```

The optimizer writes the client manifest to a temp file during the client build, then the server build reads it. This mechanism is gated on `sys.env === "node" || sys.env === "bun"`, excluding Deno entirely.

## Root causes

See the linked issue for source-level details and suggested fixes.

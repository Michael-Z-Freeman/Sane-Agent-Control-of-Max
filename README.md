# Sane Agent Control of Max

![Sane Agent Control of Max](max%20patch%20screenshot.png)

## Why This Exists

Supposedly, Cycling '74 Max is incredibly difficult to control with an AI agent.

After working with **Blender** via direct programmatic access in Python—where Blender also has a deeply visual, node-based workflow, especially when debugging and fixing shader graph nodes—it became clear that controlling visual environments isn't actually such a huge problem. Watching an agent perform at a high level to diagnose issues, fix node graphs, and build visuals directly through code changed how I looked at Max.

The friction seems to come from **the way MCPs are written**. MCPs may be the right approach in certain circumstances, but forcing a rich, live patching environment through narrow, pre-baked tool wrappers often cripples what modern AI agents do best: writing, inspecting, and executing direct code.

After setting up a 30-line JavaScript HTTP bridge inside Max 9's `v8.codebox` for the very first time, **Antigravity Neon** generated, laid out, and wired up the *Simple Random Blip Synth* patch (shown above) in just a few seconds—with clean alignment and accurate patch cord connections.

This project is a proof of concept for something bigger: **direct programmatic agent control could seriously liberate Max and bring it into the superintelligence age.**

---

## How It Works

Open [`Sane Agent Control of Max.maxpat`](Sane%20Agent%20Control%20of%20Max.maxpat) in **Max 9**.

Inside the patch, a single `v8.codebox` runs a localhost HTTP server on `http://127.0.0.1:8080` protected by a per-session secret token:

- On startup, the bridge generates a fresh random 256-bit token and writes it to `~/.max-bridge-token` (outside this repository).
- Every `POST` request must include that token in the `X-Max-Token` header (`401 Unauthorized` otherwise).
- Requests carrying a browser `Origin` header are rejected outright (`403 Forbidden`), and non-`POST` methods (including CORS preflights) are rejected (`405 Method Not Allowed`).

Any AI agent (or local script) can inspect, create, wire, style, and control objects live inside Max by reading `~/.max-bridge-token` and POSTing JavaScript with direct access to `patcher`, `max`, and the `bridge` helper:

```bash
# Inspect the bridge patcher
curl -sS -X POST http://127.0.0.1:8080 \
  -H "X-Max-Token: $(cat ~/.max-bridge-token)" \
  -d 'return { name: patcher.name, count: patcher.count };'

# List all open Max patches (even when Max is in the background)
curl -sS -X POST http://127.0.0.1:8080 \
  -H "X-Max-Token: $(cat ~/.max-bridge-token)" \
  -d 'return bridge.listPatchers();'

# Target another open patch by name
curl -sS -X POST http://127.0.0.1:8080 \
  -H "X-Max-Token: $(cat ~/.max-bridge-token)" \
  -d 'const p = bridge.findPatcher("My Patch"); return p ? { name: p.name, count: p.count } : null;'
```

### Security Model

Because the bridge executes posted JavaScript directly inside Max's V8 runtime, binding to `127.0.0.1` alone isn't enough—a webpage open in your browser could otherwise send a cross-origin `POST` request to `localhost:8080`. Requiring a runtime-generated secret in the `X-Max-Token` header and rejecting `Origin` headers prevents browser-based CSRF and DNS-rebinding attacks while keeping zero secrets in Git. Use this strictly for local development.

---

## Git Diff Setup (`maxdiff`)

This repository includes a [`.gitattributes`](.gitattributes) configured for [`maxdevtools` / `maxdiff`](https://github.com/Ableton/maxdevtools/tree/main/maxdiff) so `.maxpat` diffs render as clean, readable patch summaries instead of raw JSON noise.

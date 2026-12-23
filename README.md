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

Inside the patch, a single `v8.codebox` runs a minimal localhost HTTP server on `http://127.0.0.1:8080`:

```js
const http = require("http");

const PORT = 8080;

const server = http.createServer((req, res) => {
  if (req.method !== "POST") {
    res.writeHead(405);
    res.end("POST JavaScript code to execute");
    return;
  }

  let body = "";
  req.on("data", chunk => { body += chunk; });
  req.on("end", () => {
    try {
      // Runs with direct access to `this.patcher` and `max`
      const fn = new Function("patcher", "max", body);
      const result = fn(this.patcher, max);
      res.writeHead(200, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ ok: true, result: result ?? null }));
    } catch (err) {
      res.writeHead(500, { "Content-Type": "application/json" });
      res.end(JSON.stringify({ ok: false, error: err.message }));
    }
  });
});

server.listen(PORT, "127.0.0.1", () => {
  post(`Max v8 bridge listening on http://127.0.0.1:${PORT}\n`);
});
```

Any AI agent (or script) can now inspect, create, wire, style, and control objects live inside Max by POSTing JavaScript with direct access to `patcher` and `max`:

```bash
curl -sS -X POST http://127.0.0.1:8080 \
  -d 'return { name: patcher.name, count: patcher.count };'
```

> **Note:** The bridge binds strictly to `127.0.0.1` (localhost only) and executes posted JavaScript directly in Max's V8 runtime. Use it strictly for local development.

---

## Git Diff Setup (`maxdiff`)

This repository includes a [`.gitattributes`](.gitattributes) configured for [`maxdevtools` / `maxdiff`](https://github.com/Ableton/maxdevtools/tree/main/maxdiff) so `.maxpat` diffs render as clean, readable patch summaries instead of raw JSON noise.

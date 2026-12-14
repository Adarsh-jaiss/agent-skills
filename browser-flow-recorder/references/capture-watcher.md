# Read-only capture watcher

A small Node script that runs beside the live walk and saves each new page.
It only reads: no clicks, typing, navigation or dialog handling.

## Loop

```js
#!/usr/bin/env node
// Read-only browser-layer watcher.
import { execFile } from "node:child_process";
import { promisify } from "node:util";
import { appendFile, writeFile, rename, mkdir } from "node:fs/promises";
import { createHash } from "node:crypto";

const exec = promisify(execFile);
const BL = process.env.BROWSER_LAYER || "browser-layer";
const ATTACH = process.env.BROWSER_ATTACH || "ws://127.0.0.1:9222/devtools/browser";
const seen = new Set();
const privateValues = new Set(); // memory only: scrub repeats on later summary pages
let pending = null;              // a page must look the same on two polls before capture
let counter = 0;

const evalPage = async (code) => {
  const { stdout } = await exec(BL, ["--attach", ATTACH, "eval", code], { timeout: 12000, maxBuffer: 50_000_000 });
  return JSON.parse(stdout.trim().split("\n")[0]);
};

const STATE = `({
  url: location.origin + location.pathname + location.search,
  timeOrigin: performance.timeOrigin,
  ready: document.readyState,
  structure: [...document.querySelectorAll("*")].map(e => e.tagName + "#" + e.id + "." + (e.getAttribute("name") || "")).join("|"),
  values: [...document.querySelectorAll("input,textarea")]
    .filter(e => !["hidden","radio","checkbox","button","submit","reset","image","password"].includes(e.type))
    .map(e => e.value).filter(v => v && v.length >= 3)
})`;

async function tick() {
  const page = await evalPage(STATE);
  page.values.forEach((v) => privateValues.add(v));
  const key = createHash("sha256").update(page.url + "\n" + page.timeOrigin).digest("hex");
  const shape = createHash("sha256").update(page.structure).digest("hex");
  if (page.ready !== "complete" || seen.has(key)) return;
  if (!pending || pending.key !== key || pending.shape !== shape) { pending = { key, shape }; return; }
  seen.add(key);
  await capture(page, ++counter);
}

const status = async (s) => { await writeFile("watcher-status.json.tmp", JSON.stringify(s, null, 2)); await rename("watcher-status.json.tmp", "watcher-status.json"); };
setInterval(() => tick().catch((e) => status({ state: "error", error: String(e.message) })), 4000);
```

## capture(page, n)

1. `eval` a script that clones `document.documentElement`, then in the clone:
   - clears `value`, `checked`, `selected` and hidden input values, marking each with `data-capture-redacted`;
   - replaces any text equal to a value in `privateValues` with `[redacted]`;
   - sets every form's `action="#"`, keeping the original in `data-capture-original-action`;
   - rewrites links to `#`, keeping `data-capture-original-href`;
   - sets `type="text/plain"` on scripts (inert), keeping `data-capture-original-type`;
   - returns `outerHTML`, a `fields` list (selector, id, name, tag, type, label, options, maxlength, visible) and an `elements` list (index, tag, selector, sanitized attributes, direct text, visible).
2. Download stylesheets, images and fonts the page references into `assets/`, rewrite their URLs, and record URL, status and SHA-256 per asset.
3. Write `NN_<slug>/page.html`, `fields.json`, `elements.json`, `inline-event-handlers.json`, `manifest.json`, `README.md`.
4. Append `{at, n, url, title, dir, elements, fields, assets, asset_failures}` to `capture-ledger.jsonl`.

`<slug>` comes from the last path segment (for example `Contact.action` → `contact`). Never put query strings or personal data in folder names, logs or the ledger.

## Limits to record in the manifest

Iframe documents are not included; closed shadow roots are not visible;
server-side validation and conditional pages are not simulated; assets that
failed to download are listed; captured scripts are archived but do not run.

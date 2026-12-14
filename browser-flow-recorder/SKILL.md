---
name: browser-flow-recorder
description: Turn a fixed, repeated multi-page web task (a government or portal form, back-office data entry, a static checkout or onboarding flow) into reliable browser automation. Walk the real flow once in the user's own Chrome through the browser-layer CLI, save every page locally as a sanitized simulation, record element selectors and browser events into a step file with placeholders, then build and test a recipe runner against the local simulation before touching the live site. Use when asked to record a browser flow, simulate pages locally, capture selectors/events, replay a form, or build automation for a static web task.
---

# Browser flow recorder

Four artifacts, built in order:

1. **Live walk**: the real flow, done once in the user's own browser.
2. **Page captures**: each page saved locally, sanitized, with its fields and elements listed.
3. **Step file**: every action recorded as selector + event evidence + operation, with data as `{{placeholders}}`.
4. **Runner**: replays the step file from data, verified against the local simulation first.

The flow must be static: the same pages and fields in the same order for every run, with only the data changing. If branches exist, record each branch as its own steps with a condition, not a guess.

## Tools

`browser-layer` CLI (`browser-layer --help` is the reference). Attach to the user's Chrome so their real session and sign-in are used:

```bash
# The user starts Chrome with remote debugging, or runs: browser-layer attach
browser-layer --attach ws://127.0.0.1:9222/devtools/browser tabs
browser-layer --attach <ws> map            # fields, actions, refs for the current page
browser-layer --attach <ws> eval '<js>'    # read DOM state (read-only expressions only in the watcher)
```

Numeric refs from `map` are ephemeral. Never store them; store stable selectors (see the step schema).

## Ground rules (non-negotiable)

- The user signs in themselves (`browser-layer login <url>` or in their own Chrome). Never type passwords, never solve CAPTCHAs.
- Ask before each `Next`/`Continue` unless the user approved the run's navigation. Signing, submitting, paying or sending always needs explicit approval for that action.
- After an uncertain click, read the URL, heading and error text before any retry. Never click Next twice blindly.
- Fill only confirmed data. If a value is missing or ambiguous, stop and ask; never fill a blank or a guess.
- Personal data (names, IDs, dates of birth, bank details, contact info, re-entry or access numbers) never goes into step files, captures, logs, ledgers or commit history. Use placeholders and redact captured values.
- Do not export cookies or storage from the user's browser into captures.

## 1. Live walk

Drive the flow with browser-layer operations (`type`, `pick`, `check`, `click`, `press`), not synthetic event dispatch. After each action read the answer browser-layer gives (what changed); it is the new state. Keep a human-readable log (`steps.md`) of each step as it happens: page, heading, field, label, value source (as a placeholder), result.

## 2. Capture every page (read-only watcher)

Run a separate read-only watcher alongside the walk. It never clicks, types, navigates or dismisses dialogs. See [references/capture-watcher.md](references/capture-watcher.md).

- Poll every ~4s with `browser-layer --attach <ws> eval` for `location` (origin + path + search), `performance.timeOrigin`, `document.readyState` and a structure hash of the DOM.
- A new page = a new URL or `timeOrigin` whose structure is stable across two polls. Capture it once.
- Each capture goes in `NN_<page-name>/`:
  - `page.html`: sanitized DOM. All entered values, selections and hidden values removed (mark with `data-capture-redacted`). Scripts kept but inert. Forms get `action="#"` with `data-capture-original-action`; links get `data-capture-original-href`; input types preserved in `data-capture-original-type` where changed.
  - `assets/`: stylesheets, images and fonts, downloaded with checksums.
  - `fields.json`: every control: selector, id, name, tag, type, label, options, limits, visible at capture.
  - `elements.json`: every element: index, tag, selector, sanitized attributes, direct text, visibility.
  - `inline-event-handlers.json`: inline `on*` handlers found.
  - `manifest.json`: source URL, timeOrigin, title, captured-at, viewport, asset results, redaction policy, limitations (iframes, shadow roots, failed assets).
  - `README.md`: what the capture is and is not (no server behavior, not submittable).
- Append one line per capture to `capture-ledger.jsonl`; write the watcher state to `watcher-status.json` atomically (temp file + rename).
- Private values the watcher sees are held only in memory to scrub them from later summary pages, never written anywhere.

## 3. Build the local simulation

- Copy the captures into `pages-simulation/` as `NN_<name>.html`, in flow order, plus an `index.html` listing them.
- Add a `#sim-next` button on each page linking to the next file, so the runner can walk the flow offline.
- Serve it with any static server (`npx serve pages-simulation` or `python3 -m http.server`).
- Check every recorded selector resolves in the saved pages (parse the HTML; do not regex-guess bracketed ids like `[id="a[0].b"]`). List misses and why (label/role strategies, pages not captured).

## 4. Record the step file

`step.json` (machine) and `steps.md` (human mirror) describe the same steps. Schema in [references/step-schema.md](references/step-schema.md). Essentials:

- Each step: `step_id`, `step_name`, `page_url`, `status`, `actions[]`, `evidence[]`, `result`.
- Each action: `field`, `element_selector` (`{strategy: css|label|role_and_name, value}`), `browser_event` (`{evidence: recorded, profile}` | `not_recorded` | `no_mutation`), `execute` (`{operation, value}`), optional `note`.
- `value` is always a `{{placeholder}}` or a literal option label, never real personal data.
- `event_profiles`: the observed event sequences (for example text entry = focus, focusin, input, change, blur, focusout; radio = pointerdown … click, input, change). They describe what happened, not the minimum the site requires.
- `execution_rules`: the ground rules above, written down for the runner and future agents.
- `optional_workflows`: things like save-and-exit that are manual only and excluded from normal replay.

## 5. Build the runner

Recipe JSON per page group (`url_match`, `heading_match`, steps). The runner:

1. Validates the recipe schema.
2. Loads all data for the run in one query, resolves every placeholder up front, and fails the whole run if any is missing.
3. Per step: check a pause flag; verify URL and heading; locate the element by its stored strategy; verify its label or a `match` regex; act; read the value back; screenshot; append a log row.
4. Stops on the first mismatch with the page, the expected label and what it found.
5. Records run status, current step and logs in a table so a run can pause and resume.

Run it end to end against `pages-simulation/` first. Go live only with the user's explicit approval, and keep per-step approval for anything irreversible.

## Finish

Report: pages captured, steps recorded, selectors that resolve, placeholders the data must supply, branches or pages not yet covered, and anything the simulation cannot reproduce (server validation, conditional pages, timeouts).

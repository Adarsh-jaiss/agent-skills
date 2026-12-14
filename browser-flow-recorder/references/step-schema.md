# Step file schema

`step.json` is the machine record; `steps.md` mirrors it for people. Never put
real personal data in either: values are `{{placeholders}}` resolved at run time.

## Top level

```json
{
  "schema_version": "1.0",
  "title": "<flow> replay steps",
  "run": {
    "started_on": "YYYY-MM-DD",
    "source_document": "{{run.source_document}}",
    "scope": "What this recording covers and excludes"
  },
  "browser": {
    "tool": "browser-layer",
    "attach": "ws://127.0.0.1:9222/devtools/browser",
    "session": "default",
    "numeric_refs": "Ephemeral: resolve from the current page using the stable selector or label before each action.",
    "command_prefix": "browser-layer --attach ws://127.0.0.1:9222/devtools/browser"
  },
  "execution_rules": {
    "fill_only_confirmed_answers": true,
    "explicit_approval_required_for_each_next": true,
    "signature_or_final_submission_requires_explicit_authorization": true,
    "stop_before_unapproved_navigation": true,
    "after_uncertain_click": "Inspect URL, heading, errors and event evidence before any retry; never click Next twice blindly.",
    "event_semantics": "Observed events describe past execution, not the minimum the site requires; use browser-layer operations rather than dispatching recorded events.",
    "placeholders": "Resolve values from the run's data at run time; keep raw personal data out of this file."
  },
  "event_profiles": { "...": "see below" },
  "steps": [ "..." ],
  "optional_workflows": { "...": "manual-only flows excluded from replay" },
  "updated_at": "ISO-8601"
}
```

## A step

```json
{
  "step_id": "R12",
  "step_name": "Enter applicant contact details",
  "page_url": "https://portal.example/Contact.action",
  "status": "completed",
  "actions": [
    {
      "field": "Phone number",
      "element_selector": { "strategy": "css", "value": "#phoneNumber" },
      "browser_event": { "evidence": "recorded", "profile": "text_entry" },
      "execute": { "operation": "type", "value": "{{applicant.phone}}" }
    },
    {
      "field": "Preferred language",
      "element_selector": { "strategy": "label", "value": "English" },
      "browser_event": { "evidence": "no_mutation" },
      "execute": { "operation": "verify_checked" },
      "note": "Already selected; do not toggle."
    },
    {
      "field": null,
      "element_selector": { "strategy": "role_and_name", "value": "button|Next" },
      "browser_event": { "evidence": "recorded", "profile": "next_click" },
      "execute": { "operation": "click" }
    }
  ],
  "evidence": [{ "file": "steps.md", "section": "R12" }],
  "result": { "page_url": "https://portal.example/Next.action", "heading": "…" }
}
```

### Selector strategies (most to least stable)

| strategy | value | use when |
| --- | --- | --- |
| `css` | `#id` or `[id="a[0].b"]` | the element has a stable id or name |
| `label` | visible label text | radios/checkboxes/options without stable ids |
| `role_and_name` | `role\|accessible name` | buttons and links |

Never store browser-layer numeric refs; they change every page load.

### browser_event.evidence

- `recorded`: events were observed; `profile` names the sequence in `event_profiles`.
- `not_recorded`: the action and its result are known, but no event sequence is asserted.
- `no_mutation`: the value or default was inspected and left as it was.

### execute.operation

`tab` (open URL), `type`, `pick` (select option), `check`, `uncheck`, `click`,
`press`, `verify_checked`, `verify_value`, `wait` (text). Map each to the
browser-layer command of the same name, or to the Playwright equivalent in the runner.

## Event profiles

```json
"event_profiles": {
  "text_entry":    { "sequence": ["focus", "focusin", "input", "change", "blur", "focusout"], "is_trusted": true },
  "select_change": { "sequence": ["input", "change"], "is_trusted": false },
  "radio_check":   { "sequence": ["pointerdown", "mousedown", "focus", "focusin", "pointerup", "mouseup", "click", "input", "change", "blur", "focusout"], "is_trusted": true },
  "next_click":    { "sequence": ["pointerdown", "mousedown", "focus", "focusin", "pointerup", "mouseup", "click"], "is_trusted": true }
}
```

Record them by adding capture-phase listeners in the page (through `eval`) for
the event types above, storing `type`, `target` selector, `isTrusted` and a
timestamp, and reading the buffer back after each action. Store only event
metadata, never input values.

## Recipe (runner input)

```json
{
  "recipe": "portal_application",
  "version": "0.1",
  "pages": [
    {
      "page_id": "05_contact",
      "url_match": "Contact\\.action",
      "heading_match": "(?i)contact",
      "steps": [
        { "field": "Phone number", "selector": { "strategy": "css", "value": "#phoneNumber" },
          "label_match": "(?i)phone", "op": "type", "value": "{{applicant.phone}}", "read_back": true }
      ]
    }
  ]
}
```

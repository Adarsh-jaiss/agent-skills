---
name: focused-landing-page
description: Build or redesign a single-screen, conversion-focused landing page (plus matching login and dashboard) where the product's live demo stays pinned in one place and scrolling only swaps one or two plain sentences beside it. Use when asked for a landing page, homepage, or redesign that should be minimal, to the point, keep attention in one place, or improve sign-ups/leads — especially for APIs, developer tools and SaaS products that can be tried in the browser.
---

# Focused landing page

One screen. One thing to look at: the product working. Everything else is
either one sentence of copy or one button.

The page converts because a visitor tries the real product before they sign
up, and sign-up is asked for only at the moment they want the result.

## Read the product first

Before writing anything, find out what the product actually does: its API
reference, README, pricing code, plan limits. Every sentence on the page must
be true of the product today. If a claim (speed, rendering, refunds, limits)
is not in the docs or code, leave it out.

Write down, in the user's words, not the product's:
- what goes in and what comes out (for example: a website link in, clean text or JSON out);
- the 3–5 things a user can do, each tied to something the demo can show;
- the free offer and the one paid step (for example: 50 free requests, Pro is $5 for 1,000).

## Layout: the pinned stage

Desktop (wide and at least ~640px tall):
- Sticky top bar, 64px: brand left; right side `Pricing` (opens a dialog), `Docs`, `Log in`, one primary button (`Start free`).
- Below it a sticky stage, `height: 100vh - nav`, two columns: copy (about 5fr) and the live demo (about 7fr).
- The story section is taller than the screen: `100vh - nav + (n - 1) * 60vh` for `n` beats. Scrolling through it changes which beat is shown; nothing else moves.
- Beat index: `floor(progress * n)`, where `progress = scrollY / (story.offsetTop + story.offsetHeight - innerHeight)`.
- Small progress bars bottom-left, one per beat, clickable to jump to it.
- The demo is sized to its content (`align-self: center; max-height: 100%`); long output scrolls inside the demo, never the page. No empty black boxes stretched to fill height.

Mobile / short screens: drop the pinning. Stack beat 1, the demo, then the remaining beats as plain paragraphs (`display: contents` on the copy column plus `order`). Use the same media query in CSS and in JS (`matchMedia`).

See [references/pinned-story.md](references/pinned-story.md) for the HTML, CSS and JS skeleton.

## Copy: beats, not sections

- 5–7 beats. Each beat is one or two short sentences. No headings, no eyebrows, no kickers, no bullet lists.
- Plain words a non-developer understands. Say what happens, not what it is: "Map lists every link on a website in seconds", not "Powerful URL discovery".
- Beat 1 says what the product does, input to output, in one breath.
- Middle beats: one capability each, named once (in the accent color), with its everyday benefit.
- Last beat: the free offer and that it can be tried right here.
- Highlight 1–3 words per beat in the accent color. Never a whole sentence.
- Text size around `clamp(22px, 2.5vw, 34px)`, weight 500, tight letter-spacing, `text-wrap: pretty`. Keep one visually-hidden `<h1>` for SEO.
- Each beat may carry `data-show="<demo state>"`: when the beat becomes active, switch the demo to that state (for example the Map tab). Never switch while a run is in progress.

## The demo is the hero

- A real, working demo of the product (a playground, editor, configurator), not a screenshot or fake animation.
- Top: one input with a sensible default already filled in, and one run button whose label says what happens: `Sign in & scrape ↗` when signed out, `Scrape ↗` when signed in.
- Tabs for the 2–4 core modes; options for the current mode only; advanced options hidden until relevant.
- Show what will be sent (for example the exact curl) and the live response, both in a dark code pane.
- One status line: signed-out hint ("Sign in with Google to run this: 50 free requests, no card"), or account usage and key when signed in. Clear stale warnings as soon as the user edits.

## Conversion flow

1. Visitor edits the demo signed out and presses run.
2. Save the pending run (mode, input, options) in `sessionStorage`, then send them to sign-in with a flag that returns to the landing page, not the dashboard.
3. On return: store the session, remove it from the URL, restore the pending run and run it automatically.
4. If they have no API key yet, create one and show it once with a copy button.
5. Replace `Log in / Start free` in the nav with an avatar, name and `Dashboard`.
6. Demo calls count exactly like API calls; the status line shows usage after each run.

## Pricing

- Never a page section. `Pricing` in the nav opens a `<dialog>` (showModal, backdrop click and Esc close, `#pricing` deep link opens it).
- Two plans side by side, the paid one outlined in the accent color. One short line on what counts as usage and what is free or refunded.
- Pull the live price from the backend when it exists; disable the buy button with the reason if checkout is unavailable.

## Visual system

- Three colors: white background, near-black ink (`#0a0a0a`), one accent (for example green `#16a34a`, darker `#12813c` for text on white, `#4ade80` on black). Muted gray `#646a66`, hairline `#e5e8e6`, soft panel `#f7f9f8`.
- The accent is only for: primary run button, highlighted words, active tab or beat, success states.
- Inter for text, JetBrains Mono for code and URLs. Radius 10px controls, 16px cards. One soft shadow under the demo; no gradients, blobs, emoji icons or illustrations.
- Login and dashboard use the same top bar, palette and buttons. Dashboard: welcome line, one usage card with a progress bar, key card, plan card, link back to the demo.

## Do not add

Announcement bars, feature-card grids, logo walls, testimonial carousels, FAQ sections, a second hero, multiple competing CTAs, fake product windows when a real demo exists, long footers. If information matters, it is one beat or one line in the pricing dialog.

## Accessibility and motion

- Inactive beats get `inert` (and clear it when unpinned). Progress bars are buttons with labels and `aria-current="step"`.
- Tabs use `role=tab`, arrow-key switching, `aria-selected`, `aria-controls`.
- Respect `prefers-reduced-motion`: no fades, no smooth scroll.
- Visible focus rings in the accent color. Contrast: accent text uses the darker shade.

## Verify before shipping

Screenshot with headless Chrome over CDP (`--remote-debugging-port`, `Emulation.setDeviceMetricsOverride`, `Page.captureScreenshot`):
- every beat at 1440×900 and 1280×760 (click each progress bar, wait ~900ms);
- a tall 1440×1200 screen, with empty and with long demo output;
- 500px wide full-page (mobile stacking);
- the pricing dialog open.
For signed-in pages (dashboard, signed-in demo), mock the API with CDP `Fetch.enable` + `Fetch.fulfillRequest` (include CORS allow-origin/headers/methods for preflight) instead of using a real account.
Check: headings never wrap into an orphan word, nothing overflows, the demo never leaves the screen, copy matches the product docs. After deploy, confirm the live HTML contains the new copy.

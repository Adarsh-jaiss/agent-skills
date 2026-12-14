# Pinned story skeleton

A minimal, dependency-free version of the layout. Replace the demo contents
with the product's real playground.

## HTML

```html
<header class="site-header"><nav class="nav">
  <a class="brand" href="/">product<span>.</span></a>
  <div class="nav-actions" id="nav-actions">
    <button type="button" class="nav-link" data-open-pricing>Pricing</button>
    <a class="nav-link" href="/docs">Docs</a>
    <a class="nav-link" href="/login">Log in</a>
    <button type="button" class="button dark" data-plan="free">Start free</button>
  </div>
</nav></header>

<main class="story" id="story">
  <h1 class="visually-hidden">Product: what it does in one line</h1>
  <div class="stage">
    <div class="copy">
      <p class="chapter" data-show="a">Give us X. We send back <em>Y</em> your app can use.</p>
      <p class="chapter" data-show="a"><em>Feature A</em> does the everyday thing, without the hassle.</p>
      <p class="chapter" data-show="b"><em>Feature B</em> does the next thing in seconds.</p>
      <p class="chapter" data-show="">Try it right here. Your first <em>50 are free</em>, no card needed.</p>
      <nav class="progress" aria-label="Sections"></nav>
    </div>
    <div class="playground" id="playground"><!-- input + run button, tabs, options, status line, request pane, response pane --></div>
  </div>
</main>

<dialog class="pricing" id="pricing"><div class="pricing-inner"><!-- two plans --></div></dialog>
```

## CSS (core only)

```css
:root { --ink:#0a0a0a; --muted:#646a66; --line:#e5e8e6; --soft:#f7f9f8;
        --accent:#16a34a; --accent-text:#12813c; --nav:64px; }
.site-header { position: sticky; top: 0; z-index: 10; height: var(--nav); background: #ffffffd9; backdrop-filter: blur(12px); border-bottom: 1px solid var(--line); }

/* Mobile first: everything in the flow. */
.stage { max-width: 1320px; margin: 0 auto; padding: 28px 20px 40px; display: flex; flex-direction: column; gap: 32px; }
.copy { display: contents; }
.chapter { order: 2; margin: 0; max-width: 500px; font-size: clamp(22px, 2.5vw, 34px); line-height: 1.3; font-weight: 500; letter-spacing: -.03em; text-wrap: pretty; }
.chapter:first-of-type { order: 0; }
.chapter em { font-style: normal; color: var(--accent-text); }
.playground { order: 1; display: flex; flex-direction: column; overflow: hidden; border: 1px solid var(--line); border-radius: 16px; }
.progress { display: none; }

@media (min-width: 960px) and (min-height: 640px) {
  .story { height: calc(100vh - var(--nav) + (var(--n, 5) - 1) * 60vh); }
  .stage { position: sticky; top: var(--nav); height: calc(100vh - var(--nav)); display: grid; grid-template-columns: minmax(320px, 5fr) 7fr; gap: 64px; padding: 28px 40px; }
  .copy { display: block; position: relative; }
  .chapter { position: absolute; left: 0; right: 0; top: 46%; opacity: 0; transform: translateY(calc(-50% + 18px)); transition: opacity .45s, transform .45s; pointer-events: none; }
  .chapter.active { opacity: 1; transform: translateY(-50%); pointer-events: auto; }
  .progress { display: flex; gap: 6px; position: absolute; left: 0; bottom: 8px; }
  .progress button { width: 22px; height: 18px; padding: 0; border: 0; background: none; position: relative; }
  .progress button::after { content: ""; position: absolute; inset: 8px 0 auto; height: 3px; border-radius: 3px; background: var(--line); }
  .progress button[aria-current="step"] { width: 40px; }
  .progress button[aria-current="step"]::after { background: var(--accent); }
  /* Content-sized demo; long output scrolls inside it. */
  .playground { align-self: center; max-height: 100%; min-height: 0; }
  .playground > * { flex-shrink: 0; }
  .playground .response { flex: 0 1 auto; min-height: 0; display: flex; flex-direction: column; }
  .playground .response pre { min-height: 120px; overflow: auto; }
}
@media (prefers-reduced-motion: reduce) { .chapter { transition: none; } }
```

## JS

```js
const story = document.getElementById("story");
const chapters = [...document.querySelectorAll(".chapter")];
const pinned = matchMedia("(min-width: 960px) and (min-height: 640px)");
const pinRange = () => story.offsetTop + story.offsetHeight - innerHeight;
const steps = chapters.map((_, index) => {
  const step = document.createElement("button");
  step.type = "button";
  step.setAttribute("aria-label", `Part ${index + 1}`);
  step.addEventListener("click", () => scrollTo({ top: index && ((index + 0.5) / chapters.length) * pinRange() }));
  return step;
});
document.querySelector(".progress").append(...steps);
story.style.setProperty("--n", chapters.length);

let shown = -1;
function onScroll() {
  if (!pinned.matches) return;
  const progress = Math.min(1, Math.max(0, scrollY / pinRange()));
  const index = Math.min(chapters.length - 1, Math.floor(progress * chapters.length));
  if (index === shown) return;
  shown = index;
  chapters.forEach((c, i) => { c.classList.toggle("active", i === index); c.inert = i !== index; });
  steps.forEach((s, i) => (i === index ? s.setAttribute("aria-current", "step") : s.removeAttribute("aria-current")));
  const mode = chapters[index].dataset.show;
  if (mode && !running) selectMode(mode); // the demo's own tab switcher
}
addEventListener("scroll", () => requestAnimationFrame(onScroll), { passive: true });
pinned.addEventListener("change", () => { shown = -1; chapters.forEach((c) => { c.inert = false; }); onScroll(); });
onScroll();

// Pricing in place.
const pricing = document.getElementById("pricing");
document.querySelectorAll("[data-open-pricing]").forEach((b) => b.addEventListener("click", () => pricing.showModal()));
pricing.addEventListener("click", (e) => { if (e.target === pricing) pricing.close(); });
if (location.hash === "#pricing") pricing.showModal();
```

## Sign-in at the moment of value

```js
const PENDING = "product-pending-run";
async function run() {
  if (!session) {
    sessionStorage.setItem(PENDING, JSON.stringify({ mode, input: urlInput.value, options: readOptions() }));
    location.assign(`${API}/login/google?next=landing`); // the backend returns to "/" with #session=...
    return;
  }
  // ...ensure an API key exists (create and show once), call the API with the session, render the response
}
// On load: read #session, store it, strip it from the URL; if a pending run exists, restore it and run().
```

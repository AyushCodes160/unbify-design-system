# Unbify Design System

One CSS file that gives every Unbify product the same brand — warm cream surfaces,
coral accent, **Rubik** headings + **Inter** body, soft warm shadows, and ready-made
components (buttons, cards, inputs, badges, skeletons).

**Edit this file once → every product that links it updates automatically.**

---

## Use it in any product (one line)

Add this to your HTML `<head>` (or import in your root layout):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/AyushCodes160/unbify-design-system@main/unbify-design-system.css">
```

React / Next.js — import once in the root layout instead:

```js
// app/layout.tsx (or _app.tsx)
import "https://cdn.jsdelivr.net/gh/AyushCodes160/unbify-design-system@main/unbify-design-system.css";
// (or copy the file locally and: import "@/styles/unbify-design-system.css")
```

That's it. Fonts auto-load, `<body>` gets Inter, headings get Rubik.

---

## Components

```html
<button class="btn btn-primary">Publish</button>
<button class="btn btn-outline btn-lg">Browse</button>

<div class="card card-interactive"> … </div>

<label class="label">Name</label>
<input class="input" placeholder="Receipt Scanner">

<span class="badge badge-published">Published</span>
<span class="chip">Automation</span>
<span class="pill pill-active">All</span>

<div class="skel" style="height:1rem;width:60%"></div>
```

Button variants: `btn-primary · btn-secondary · btn-outline · btn-ghost · btn-destructive · btn-link`
Button sizes: `btn-sm · (default) · btn-lg · btn-icon`

Everything is driven by CSS variables (`var(--primary)`, `var(--shadow-md)`, …) so you can
also style your own elements with the same tokens.

---

## Preview

Open `preview.html` in a browser to see every component rendered.

---

## Updating (one source of truth)

1. Edit `unbify-design-system.css` in this repo and push to `main`.
2. All products pick up the change on their next load.
3. jsDelivr caches for a bit — to make an update instant, hit the purge URL once:
   `https://purge.jsdelivr.net/gh/AyushCodes160/unbify-design-system@main/unbify-design-system.css`

---

## Brand basics

| Token | Value |
|---|---|
| Background (cream) | `#F6F1E5` |
| Card (warm white) | `#FCFAF3` |
| Primary (coral) | `#BD613C` |
| Ink (text) | `#241F1B` |
| Sand (secondary) | `#ECE6D8` |
| Teal (accent) | `#136759` |
| Headings | Rubik |
| Body / UI | Inter |

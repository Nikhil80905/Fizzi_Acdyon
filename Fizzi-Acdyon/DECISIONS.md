# DECISIONS.md

## 1. Why Prismic Slice Machine over a flat CMS or hardcoded content?

The obvious alternative was just hardcoding the content — flavors, headings, pricing copy — directly into components. It's faster to ship and there's zero CMS setup overhead. I almost went that route.

But the problem is that "hardcoded for now" has a way of becoming "hardcoded forever." Once the client or team starts asking to swap flavors, tweak the price line, or add a new section, you're back in the code instead of a dashboard. Prismic's Slice Machine solves exactly that: each visual block (Hero, SkyDive, Carousel) becomes an independently managed content slice with auto-generated TypeScript types. That means the content shape is enforced at compile time, not discovered at runtime. I also didn't want to wire up a traditional REST API or GraphQL layer just to serve a landing page — Prismic's CDN-cached API with `force-cache` in production handles that for free.

The tradeoff is real though: you're locked into Prismic's data model, and local development requires running `start-slicemachine` alongside Next.js. Small cost for what you get long term.

---

## 2. The trade-off I made under the time limit

The single biggest shortcut was keeping the flavor list hardcoded in the Carousel component (`FLAVORS` array in `index.tsx`) rather than pulling it from Prismic. Right now if you want to add a new flavor or change a color, you have to touch the source code.

I knew this was wrong the moment I wrote it. The correct version lives in Prismic as repeatable fields on the Carousel slice — flavor name, hex color, and the enum key that maps to the 3D model variant. With a real week, I'd model that in Slice Machine, generate the types, and let `slice.items` drive the flavor list entirely. The GSAP animation loop wouldn't change at all — it's already index-driven — so the refactor is mostly a data migration, not a logic rewrite.

I also would have written more defensive handling around the WebGL context. Right now if the canvas fails to initialize (low-end device, browser permissions), the section just renders blank. That should fall back to a static image of the can.

---

## 3. Where I used AI tools, and what I actually checked myself

I used AI assistance to scaffold the initial GSAP timeline structure in the Carousel — specifically the chained `.to()` calls for the spin animation, background color crossfade, and text fade. The core idea (spin direction based on `index > currentFlavorIndex`) came from me, but I asked for help wiring up the `gsap.timeline()` syntax correctly and making sure the position offsets (`0`, `0.5`, `0.7`) were sequenced in a way that felt natural.

What I verified myself:

- **The modular index math**: `(index + FLAVORS.length) % FLAVORS.length`. The AI's first pass had an off-by-one bug when going left from index 0 — it produced `-1` instead of wrapping to the last item. I caught it and fixed the formula.
- **The CSS selector targeting** `.wavy-circles-outer` and `.-wavy-circles-inner` — the AI generated these confidently but got the inner class name wrong (missing the dash prefix). I cross-checked against the actual component file.
- **The Prismic client config** — specifically the `fetchOptions` branch switching between `force-cache` in production and `revalidate: 5` in dev. The AI suggested using `no-store` in dev, which would have broken preview mode. I looked at the Prismic Next.js docs and corrected it.
- **The `prismicNext.enableAutoPreviews` call**. AI omitted it initially. That's a silent failure — previews just don't work without it. Easy to miss, annoying to debug.

The 3D scene setup (React Three Fiber, `<View>`, `<Environment>`, `<Center>`) I wrote largely from scratch using the R3F and Drei docs directly. AI is unreliable on Drei's `<View>` specifically because the API changed between versions and training data is stale on it.

# P12 — The purple redesign

**Date:** 29 Dec 2026 · **Status:** step 1 approved and built; steps 2 and 3 to do · **Colour:** 🟡 (looks and words change; the
booking route, the launch switch and the medical wording do not)

## 1. Goal

Give every page the look approved on 29 Dec 2026: Roshni greets the visitor, everything is in light purple, the
prices are easy to find, and a phone has a menu. Approved mockup: `.claude/previews/homepage.html`; picture:
`docs/reviews/shots/2026-12-29-purple-homepage-approved.png`.

Why now: the review of the same day found white-on-pink buttons at 3.0:1 (2.4:1 in dark mode, 4.5:1 is the
minimum), no menu on phones, no person on the homepage, and one template repeated for every section.

## 2. Scope

**Must have**
- One light theme in purple on every page; no pink, no sky blue.
- A menu on phones.
- The homepage as approved.
- No Hindi text. `languages` in `site.ts` stays: it is what the studio speaks.
- Every text and button at 4.5:1 or better.

**Not doing**
- New treatments, prices, facts or medical wording.
- The booking route (`src/pages/api/contact.ts`), `launched`, or the address of the site.
- New pictures, or the clips of the walkthrough on `/studio`; that page only changes colour.
- The brow-mapping lines from look 1. They can come later on the Microblading page.

## 3. Rules that must hold

- Rule 1: names, city, hours and address keep coming from `site.ts`; the mockup's typed copies are not carried over.
- Rules 2 and 3: treatment, FAQ and screening text is moved, not rewritten.
- Rule 4: family colours change in `src/data/categories.ts` only.
- Rule 5: `scrub-engine.js` is not edited; the order and ids of the legs stay.
- Rule 6: "signature treatments" keeps coming from `featured`; nothing says what clients ask for most.

## 4. Decisions

- **Look 2, purple only** (owner, 29 Dec 2026) instead of pink, purple and blue together: pink and sky blue were
  tried in the mockup and removed one by one.
- **English only** (owner, 29 Dec 2026) instead of the Hindi lines of P9. Row 6 of `docs/05-NEXT-STEPS.md` and "Please
  check the Hindi" in `docs/04-FOR-ROSHNI.md` go.
- **No dark mode** *(proposed)* instead of a dark purple twin: the clinic pictures are white, and one theme is one
  thing to check.
- **Four purples for the four families** *(proposed)*, instead of rose, green, ochre and mauve, which would break an
  all-purple site: plum `#8A2A7B`, violet `#5F2FA6`, orchid `#86358F` and indigo `#3F3D9E`, or near them. The family's
  name is always written beside its colour, because the shades are close.
- **Roshni speaks as "I" on the homepage and her own page only** *(proposed, she must agree)*, instead of on every
  page: treatment and safety pages stay "we", which suits medical text.

## 5. Tokens (from the approved mockup)

| Use | Value |
|---|---|
| Text and headings | `#2F1A5C` |
| Quiet text | `#4F446C` |
| Buttons, links, accents | `#5F2FA6`, hover `#492285` |
| Opening and closing sections | `#DCCCF6` |
| Price list ground | `#E8DDFB` |
| Page ground | `#F6F1FE` |
| Cards | `#FFFFFF` |

Headings: Tiro Devanagari Hindi (its Latin letters; the name is only the font's). Text: Mukta. Sentence case; no
small capital labels above headings; no arrows after links.

## 6. The three steps

Each is one branch and one pull request, in this order. Verify for all: `npm run check && npm run build && npm test`,
then pictures at 375, 768 and 1280 px.

### P12.1 — A visitor meets Roshni on a purple homepage, and phones get a menu
- **Owns:** `src/styles/global.css`, `src/layouts/Layout.astro`, `src/data/categories.ts` (colours only),
  `src/components/SectionHeading.astro`, `src/components/PriceList.astro`, `src/pages/index.astro`,
  `public/favicon.svg`, `public/favicon.ico`, `test/ci.test.js`
- **Build:** the tokens replace the old values under the existing variable names, so the other pages turn purple at
  once and stay usable. The theme button, its script and the dark values go. The menu is a `<details>` that works
  without a script. The homepage follows the mockup, reading every fact and price from where it lives now.
- **Done when:** the homepage matches the approved picture; the menu opens on a phone and with a keyboard; no page has
  a theme button; a new test fails if Devanagari text or `data-theme` comes back.

### P12.2 — A visitor reads a treatment and its price in the new look
- **Owns:** `src/pages/treatments/index.astro`, `src/pages/treatments/[id].astro`, `src/pages/prices.astro`,
  `src/components/TreatmentCard.astro`, `src/components/TreatmentArt.astro`
- **Done when:** all twelve treatments show price, visits and who it is not for without searching; the four medical
  ones still show their screening notice; no wording under rule 2 or 3 has changed.

### P12.3 — The rest of the site follows
- **Owns:** `src/pages/first-visit.astro`, `artist.astro`, `about.astro`, `contact.astro`, `reviews.astro`, `404.astro`,
  `studio.astro`, `src/components/ScrollWorld.astro` (accents only), `public/world/stills/*.jpg`,
  `public/images/social-card.png` (under a new name: `/images/*` is cached for a year) and where it is named,
  `AGENTS.md`, `docs/02`, `docs/04`, `docs/05`, `docs/IMAGE-SOURCES.md`
- **Done when:** no old pink is left anywhere in `src/`; the contact form still sends, and still says so plainly when it
  cannot; the documents describe the new look.

## 7. Assumptions

- The unsaved work on the four treatment pictures and the new package name is saved first, on its own branch, so the
  redesign starts from a clean `main`.
- The site is checked on this computer. A Vercel preview needs the GitHub or Vercel question settled first: the repo is
  private in an organization, which Vercel's Hobby plan does not deploy.
- In the canvas, one stray move (the text of step 2 into step 3) could not be applied and is treated as a slip.

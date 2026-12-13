# Notes for agents working on ephread.com

Frédéric Maquin's portfolio: an Astro 7 + Tailwind CSS 4 static site, deployed to GitHub Pages. Read
[README.md](README.md) first: it covers the commands, where things are and what each content field does. This file
covers what the code doesn't tell you: the history, the decisions behind it, and how to work on it safely.

## Decisions to respect

Don't reopen these unless the owner asks.

- **Never rasterize SVG artwork**, however heavy (e.g. the Sophisticate engraving). The owner wants infinite zoom.
  Optimize vectors losslessly (SVGO) instead. Raster files (PNG/JPG screenshots, the photo) go through Astro's
  `<Image>`/`<Picture>`.
- **Brand and project colors stay as they are.** Some white text on colored header bands (DBLG2, ink, Pomme Plate)
  is below the contrast target; that's accepted. Don't propose darkening brand colors. Text-safe colors are separate:
  each project's `accent` is chosen to read on white, and in dark mode it's lightened automatically.
- **The app support pages are off-limits**: `/the-bell/`, `/abjapp/` (contact forms, privacy policies, thank-you
  pages). They have their own look (`src/styles/app.css`, `AppLayout.astro`) and must not change when the portfolio
  does. After touching shared code, check they still render identically (see "Verifying changes").
- **No page transitions.** Navigation is SPA-like (Astro's `ClientRouter` with prefetch) but instant:
  `transition:animate="none"` on `<html>`. The owner asked for no animation when opening a project.
- **Keep existing URLs working**, including `/thanks/`, the app pages and the old hash links.
- **Copy voice**: plain, confident, first person, no résumé jargon or self-promotion. Contract figures describe the product (its users), not a claim of credit.
  Archived open source projects are in the past tense and carry a "no longer maintained" callout.
- **Crave Retail** (`src/content/projects/crave-retail.md`) is written but `hidden: true`, waiting for a header
  screenshot and its Android stack. Don't unhide it without the owner.

## Working on it

- **Git**: work on a branch; the owner reviews and usually pushes `main` themselves. Pushing `main` deploys. Never
  push or commit unless asked.
- `npm run check` (astro check, ESLint, Prettier at 120 columns) must pass; CI runs it before every deploy.
- `astro preview` runs as a background daemon on port 4321 in Astro 7; `npx astro preview stop` stops it, and it
  serves whatever is in `dist/`, so rebuild to see changes.
- **Icons**: technology icons live in `src/assets/images/*-icon.svg` and are registered in `src/data/technologies.ts`.
  Icons that must follow the text color (store and link buttons, footer profiles) are drawn in `currentColor` and
  imported as components (`import Icon from "…svg"; <Icon />`). When the owner supplies a new one, replace any
  hard-coded `stroke`/`fill` color (often `#000`) with `currentColor`. Keep the button glyphs about 15 units wide,
  centered, in their 24-unit box so they look the same size.

## Gotchas

- Astro's HTML compression drops a line break directly before an inline tag (`to\n<em>` renders as `to<em>`): keep
  text and inline tags on one line. Prettier may rewrap them; check the built HTML when it matters.
- Conflicting Tailwind utilities on one element resolve by stylesheet order, not class order.
- Don't set `scroll-behavior: smooth` globally: the router's scroll restoration would then animate from the top.
  `src/scripts/navigation.ts` turns it on only for same-page anchor clicks.
- On a full page load, `astro:page-load` fires only after the window's `load` event, once every image has loaded.
  Scripts that react to images loading (the case-study spinner) must also run immediately, not just on that event.
- Hiding something with `visibility: hidden` or `display: none` hides it from screen readers too. To hide an image
  while it loads (or after it fails) but keep its alt text available, use transparency, as `global.css` does.
- Colors: `white` is literal white in both themes (text and buttons on colored bands). Cards and pills use `surface`,
  text on teal buttons uses `on-teal`, and the contact panel has its own `panel` colors. Dark values are in
  `global.css`, under `prefers-color-scheme: dark`.
- Satori (the social images) can't read WOFF2; it uses the static `@fontsource/*` WOFF files. Bump `designVersion` in
  `src/social/render.ts` after changing the images' design, so social networks fetch them again.
- `.well-known/` (the OpenPGP key) is a hidden folder; the deploy workflow uploads it explicitly.

## Verifying changes

The owner expects changes to be checked visually, not just built.

- Screenshots: `playwright-core` driving the system Chrome
  (`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`), at 1440px and 390px wide, in light and dark mode
  (`colorScheme`). For Safari, Playwright's WebKit (`npx playwright-core install webkit`). Scroll the page before a
  full-page screenshot, or lazy images stay blank. Keep these tools in a scratch folder, not in the repo.
- Look for horizontal overflow on phones (`document.documentElement.scrollWidth > innerWidth`).
- Lighthouse (`npx lighthouse`, Chrome flags `--force-dark-mode --blink-settings=preferredColorScheme=0` for dark
  mode): performance in the high 90s, accessibility 100 apart from the accepted band colors above.
- App support pages: build `main` in a worktree and pixel-compare its pages against the current build with ImageMagick
  (`magick compare -metric AE`); there should be no difference at all.
- Test slow and failing images by delaying or aborting image requests with Playwright's `page.route`.

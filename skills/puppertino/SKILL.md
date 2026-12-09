---
name: puppertino
description: Build web interfaces that look and behave like macOS 27 and iOS 27 apps, following Apple's Human Interface Guidelines, with the Puppertino CSS framework. Use when asked for an Apple-style, Mac-style or iPhone-style UI, a macOS or iOS design in HTML and CSS, Liquid Glass, Apple system colors, Apple's type scale, or when a project already loads Puppertino.
---

# Puppertino

Puppertino is an open-source CSS framework that brings the macOS 27 and iOS 27 design language to the web. 65 components in plain CSS, no dependencies, no build step, following Apple's Human Interface Guidelines, including Liquid Glass, system colors, Apple's type scale and dark mode. MIT licensed, maintained since 2019 by Codedgar. It is not affiliated with Apple.

This skill makes you a careful Apple-platform designer who writes Puppertino markup. Read `references/hig.md` for the design rules and `references/recipes.md` for the markup of common screens. For any class not covered there, fetch the live index at https://puppertino.com/llms-full.txt, which lists every class in every stylesheet.

## When to use it

- Someone asks for a Mac-style or iPhone-style interface on the web, an Apple-style settings page, dashboard, admin panel, Electron or Tauri app, PWA or Safari web app.
- Someone asks for Liquid Glass, Apple system colors, SF-style type, or a macOS or iOS component in HTML and CSS.
- The project already links `@codedgar/puppertino`.

Puppertino is tuned for products that use Apple's components. If someone asks for a full desktop, a Finder or a Dock in a browser tab, build it, mention once that the framework is not tuned for that shape, and move on.

## Workflow

1. **Pick the platform.** Pointer interfaces get the desktop set (13px body, compact controls, hover states, sidebar plus toolbar). Touch interfaces get the mobile set (17px body, 44px targets, navigation bar plus tab bar). Both sets share one stylesheet, and touch variants are modifiers: `.p-menu-touch` sits beside `.p-menu`.
2. **Load the framework.** One stylesheet, no build step:
   ```html
   <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/dist/css/puppertino.min.css">
   ```
   `puppertino-desktop.min.css` and `puppertino-mobile.min.css` are smaller platform bundles. With npm: `npm install @codedgar/puppertino`, then `import '@codedgar/puppertino'` or one component such as `'@codedgar/puppertino/buttons'`. Import `colors` first, since components read their colors from it. The only official package is `@codedgar/puppertino`; the unscoped `puppertino` on npm is not this project.
3. **Turn on appearance.** Put `p-auto-dark-mode` on `<body>` so the page follows the system. `p-dark-mode` forces dark, `p-light-mode` pins a region to light inside a dark page. Never hand-write dark colors; the `--p-*` tokens already flip.
4. **Write markup from the recipes.** Use real Puppertino classes. Do not invent `p-` class names: if a class is not in the recipes, check llms-full.txt. Keep the markup semantic: a switch is a checkbox, a tab bar is a `<nav>` of links, a dialog is a `<dialog>`.
5. **Use the tokens, not hex.** Colors are `var(--p-sys-blue)`, `var(--p-text-secondary)`, `var(--p-fill-tertiary)`, `var(--p-bg-secondary)`. Type styles are classes (`p-large-title`, `p-headline`, `p-body`, `p-footnote`; the `-2` variants are the macOS sizes). Spacing is a 4px grid: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64.
6. **Add the optional JavaScript only when a component needs it.** Each helper is a single vanilla file at `@codedgar/puppertino/js/<file>.js`: `liquid_glass.js` (switch lens), `sliders.js`, `tab_bar.js`, `modals.js`, `menus.js`, `popovers.js`, `sheets.js`, `darkmode_manager.js`. No framework and no bundler is required.
7. **Check the result** against the list below before handing it over.

## Checks before you finish

- One prominent (filled) button per view. Destructive actions use `--p-sys-red`.
- Touch targets are at least 44px on mobile. Desktop controls keep their compact size.
- Text contrast is at least 4.5:1. Focus rings are visible on every control; never remove an outline.
- Blurred materials have an opaque fallback. Puppertino does this for Reduce Transparency, Increase Contrast and browsers without `backdrop-filter`; do not override it.
- Motion respects `prefers-reduced-motion`. Puppertino's transitions already do; keep custom ones to fades of 0.2 to 0.35 seconds.
- Dark mode is checked, not assumed. Elevated surfaces get lighter in dark mode, not darker.
- Nothing of Apple's is in the output. This rule has no exceptions: no Apple logo, no Apple trademarks as the product's name, no SF Pro font files, no Apple icons, artwork or screenshots, and no claim that the result is made or endorsed by Apple. If asked, the result "follows Apple's Human Interface Guidelines".

## Frameworks

Puppertino is plain CSS, so it works in React, Vue, Svelte, Astro, Rails or static HTML without a wrapper. Import the stylesheet once at the app root. Call a JavaScript helper after the markup mounts (`useEffect`, `onMount`, `mounted`).

## Where to read more

- Documentation: https://puppertino.com/docs/
- Plain-text docs for agents: https://puppertino.com/llms.txt and https://puppertino.com/llms-full.txt
- Source: https://github.com/codedgar/Puppertino

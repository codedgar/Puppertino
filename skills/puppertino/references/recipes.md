# Puppertino recipes

Real markup for the screens people ask for most. Every class here exists in Puppertino 2.0. Icons use Phosphor (`<i class="ph-bold ph-house"></i>`); any icon font works.

## Page setup

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/dist/css/puppertino.min.css">
</head>
<body class="p-auto-dark-mode p-type">
  …
</body>
</html>
```

`p-auto-dark-mode` follows the system. `p-type` sets the base text style on everything inside.

## macOS: window with sidebar and toolbar

```html
<div class="p-window">
  <div class="p-window-titlebar p-window-titlebar-unified">
    <div class="p-window-titlebar-row">
      <div class="p-traffic-lights">
        <button class="p-traffic-light p-traffic-light-close" aria-label="Close"></button>
        <button class="p-traffic-light p-traffic-light-min" aria-label="Minimize"></button>
        <button class="p-traffic-light p-traffic-light-zoom" aria-label="Zoom"></button>
      </div>
      <div class="p-toolbar-group" role="toolbar" aria-label="Navigation">
        <button class="p-toolbar-btn" aria-label="Back"><i class="ph-bold ph-caret-left"></i></button>
        <button class="p-toolbar-btn" aria-label="Forward"><i class="ph-bold ph-caret-right"></i></button>
      </div>
      <div class="p-window-titles">
        <span class="p-window-title">Documents</span>
        <span class="p-window-subtitle">12 items</span>
      </div>
    </div>
  </div>
  <div style="display: flex; min-height: 420px;">
    <nav class="p-sidebar" aria-label="Sections">
      <div class="p-sidebar-header">Library</div>
      <div class="p-sidebar-row p-selected"><span class="p-sidebar-icon" style="display: flex; align-items: center; justify-content: center;"><i class="ph-bold ph-house"></i></span> General</div>
      <div class="p-sidebar-row"><span class="p-sidebar-icon" style="display: flex; align-items: center; justify-content: center;"><i class="ph-bold ph-bell"></i></span> Notifications</div>
      <div class="p-sidebar-row"><span class="p-sidebar-icon" style="display: flex; align-items: center; justify-content: center;"><i class="ph-bold ph-lock"></i></span> Privacy</div>
    </nav>
    <main style="flex: 1; padding: 20px;">…</main>
  </div>
</div>
```

Only use the window chrome when the page is the app. A settings page inside an existing app skips `p-window` and starts at the sidebar.

## macOS: settings form

```html
<form class="p-form" style="max-width: 560px;">
  <label class="p-form-row">
    <span class="p-form-label">Name</span>
    <input class="p-field" type="text" value="Rex">
  </label>
  <label class="p-form-row">
    <span class="p-form-label">Breed</span>
    <div class="p-select">
      <select aria-label="Breed">
        <option>Dachshund</option>
        <option>Saluki</option>
      </select>
    </div>
  </label>
  <div class="p-form-row">
    <span class="p-form-label">Sync</span>
    <label class="p-switch" aria-label="Sync"><input type="checkbox" checked><span></span></label>
  </div>
  <div class="p-form-row">
    <span class="p-form-label">View</span>
    <div class="p-segmented" role="group" aria-label="View">
      <label class="p-segment"><input type="radio" name="view" checked><span>List</span></label>
      <label class="p-segment"><input type="radio" name="view"><span>Grid</span></label>
    </div>
  </div>
  <div style="display: flex; gap: 12px; justify-content: flex-end;">
    <button class="p-button" type="button">Cancel</button>
    <button class="p-button p-button-primary" type="submit">Save</button>
  </div>
</form>
```

Desktop buttons: `p-button` is the neutral default, `p-button p-button-primary` the one prominent action that also answers the Return key, `p-button p-button-colored` a filled accent that is not the default action, `p-button p-button-secondary` a tinted variant, `p-button p-button-destructive` for delete. Sizes: `p-button-mini`, `p-button-small`, `p-button-large`, `p-button-xlarge`. A segmented control is `p-segmented` holding `p-segment` radio labels; no JavaScript. Text fields are `p-field`; a select is a `<select>` inside a `p-select` div; checkboxes `p-form-checkbox`; radios `p-form-radio`.

## macOS: list and table

```html
<ul class="p-list">
  <li class="p-list-group-title">Favorites</li>
  <li class="p-list-row p-selected"><span class="p-list-chevron">›</span> Downloads</li>
  <li class="p-list-row"><span class="p-list-chevron">›</span> Desktop</li>
</ul>

<table class="p-table">
  <thead><tr><th aria-sort="ascending">Name</th><th>Kind</th><th class="p-table-num">Size</th></tr></thead>
  <tbody><tr><td>Walks.numbers</td><td>Spreadsheet</td><td class="p-table-num">24 KB</td></tr></tbody>
</table>
```

## macOS: alert

```html
<button class="p-button" data-p-open-modal="#delete-alert">Delete…</button>

<div class="p-modal p-desktop-modal p-desktop-modal--split" id="delete-alert" role="alertdialog" aria-labelledby="delete-title">
  <div class="p-desktop-modal__surface">
    <div class="p-desktop-modal__body">
      <h2 class="p-desktop-modal__title" id="delete-title">Delete “Walks.numbers”?</h2>
      <p class="p-desktop-modal__description">This can’t be undone.</p>
    </div>
    <div class="p-desktop-modal__actions">
      <button class="p-desktop-modal__action p-desktop-modal__action--secondary" type="button" data-p-cancel>Cancel</button>
      <button class="p-desktop-modal__action p-desktop-modal__action--destructive" type="button">Delete</button>
    </div>
  </div>
</div>
<script type="module" src="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/src/js/modals.js"></script>
```

`p-desktop-modal--stacked` stacks the actions vertically for three or more. Write the action on the button ("Delete", not "OK"). Mobile alerts and sheets are on the Modals page of the mobile docs.

## iOS: screen with navigation bar, list and tab bar

```html
<header class="p-nav-bar">
  <div class="p-nav-bar__row">
    <button class="p-nav-bar__button p-nav-bar__back" type="button" aria-label="Back"><i class="ph-bold ph-caret-left"></i></button>
    <button class="p-nav-bar__button" type="button">Edit</button>
  </div>
  <h1 class="p-nav-bar__large">Settings</h1>
</header>

<main style="padding: 16px;">
  <ul class="p-list p-list-touch p-list-inset">
    <li class="p-list-row">
      <span class="p-list-label"><span class="p-list-title">Airplane Mode</span></span>
      <label class="p-switch p-switch-touch" style="margin-left: auto;"><input type="checkbox"><span></span></label>
    </li>
    <li class="p-list-row">
      <span class="p-list-label"><span class="p-list-title">Wi-Fi</span></span>
      <span class="p-list-detail">Home</span>
      <i class="p-list-chevron ph-bold ph-caret-right"></i>
    </li>
  </ul>
</main>

<nav class="p-tab-bar p-tab-bar-fixed" aria-label="Sections">
  <a class="p-tab-bar__tab" href="/" aria-current="page"><i class="ph-bold ph-house"></i><span>Home</span></a>
  <a class="p-tab-bar__tab" href="/search/"><i class="ph-bold ph-magnifying-glass"></i><span>Search</span></a>
  <a class="p-tab-bar__tab" href="/library/"><i class="ph-bold ph-books"></i><span>Library</span></a>
</nav>
<script type="module" src="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/src/js/tab_bar.js"></script>
```

The tab bar is a `<nav>` of links; `aria-current="page"` marks the selected one. Five tabs at most.

## iOS: buttons and form

```html
<button class="p-button p-button-touch p-button-primary" type="button">Save</button>
<button class="p-button p-button-touch p-button-secondary" type="button">Share</button>
<button class="p-button p-button-touch p-button-default" type="button">Cancel</button>

<div class="p-field-group-touch">
  <input class="p-field p-field-touch" type="text" placeholder="First name" aria-label="First name" autocomplete="given-name">
  <input class="p-field p-field-touch" type="email" placeholder="Email" aria-label="Email" autocomplete="email">
</div>
```

Sizes: `p-button-touch-small`, `p-button-touch`, `p-button-touch-large`.

## Liquid Glass switch and slider

```html
<label class="p-switch p-switch-touch" aria-label="Wi-Fi"><input type="checkbox" checked><span></span></label>
<input type="range" class="p-slider p-slider-touch" min="0" max="100" value="65" aria-label="Volume">
<script type="module" src="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/src/js/liquid_glass.js"></script>
<script type="module" src="https://cdn.jsdelivr.net/npm/@codedgar/puppertino@2.0.0/src/js/sliders.js"></script>
```

Pressing lifts the knob into a glass lens. Add `data-p-lens="clear"` for the flatter macOS 27 look. Glass surfaces for bars and buttons that refract page content need Glassworks (`@codedgar/glassworks`); without it they keep their CSS material.

## Materials

```html
<nav class="p-material-thin">Tab bar content</nav>
<aside class="p-material-medium">Sidebar content</aside>
<div class="p-material-thick">Sheet content</div>
```

## Dark mode, scoped

```html
<body class="p-auto-dark-mode">
  <section class="p-light-mode">Always light.</section>
  <section class="p-dark-mode">Always dark.</section>
</body>
```

For a manual toggle, load `darkmode_manager.js` and call `puppertinoThemeMan.toggle()`; it stores the choice and syncs across tabs.

## Everything else

Menus, popovers, tooltips, sheets, notifications, empty states, color wells, image wells, date pickers, steppers, progress, scrollbars, the menu bar and the Dock each have a page at https://puppertino.com/docs/ and a section in https://puppertino.com/llms-full.txt. Read the section before using a class from it.

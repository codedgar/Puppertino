# Apple's Human Interface Guidelines, the parts a web designer needs

Target values for macOS 27 and iOS 27. Puppertino's tokens carry them; this file is for the decisions the tokens cannot make for you.

## Philosophy

Restraint. Components feel physical: buttons carry a subtle top light, glass refracts what sits behind it, motion follows a spring. Nothing is decorative for its own sake. Every shadow, blur and transition communicates depth, hierarchy or state.

Dark mode is not inversion. Backgrounds darken, but elevated surfaces (cards, sheets, popovers) get lighter in dark mode to show depth. Shadows fade; lighter surfaces take over the job of hierarchy.

Liquid Glass is skeuomorphism of physics, not of objects. Surfaces do not pretend to be leather or paper. They behave like glass over content.

## Platform differences

| | iOS | macOS |
|---|---|---|
| Base font size | 17px | 13px |
| Minimum target | 44 x 44px | about 20px, 44px preferred on the web |
| Navigation | Navigation bar and back button | Sidebar and toolbar |
| Tabs | Tab bar at the bottom, five at most | Sidebar or top tabs |
| Hover | None | Required on every interactive element |
| Context menu | Long press | Right click |
| Popovers | Full screen on phone, floating on tablet | Floating with an arrow |

## Typography

System font stack: `-apple-system, BlinkMacSystemFont, "SF Pro Text", system-ui, sans-serif`. SF Pro is not licensed for the web; Puppertino falls back to Inter and the system font.

iOS text styles (Large content size):

| Style | Size | Weight | Line height |
|---|---|---|---|
| Large Title | 34 | Regular | 41 |
| Title 1 | 28 | Regular | 34 |
| Title 2 | 22 | Regular | 28 |
| Title 3 | 20 | Regular | 25 |
| Headline | 17 | Semibold | 22 |
| Body | 17 | Regular | 22 |
| Callout | 16 | Regular | 21 |
| Subheadline | 15 | Regular | 20 |
| Footnote | 13 | Regular | 18 |
| Caption 1 | 12 | Regular | 16 |
| Caption 2 | 11 | Regular | 13 |

macOS text styles: Large Title 26 Regular, Title 1 22 Regular, Title 2 17 Bold, Title 3 15 Semibold, Headline 13 Bold, Body 13 Regular, Callout 12, Subheadline 11, Footnote 10.

Tracking tightens as size grows. Below 14px add positive tracking; above 17px use negative tracking (about -0.01em to -0.04em); 15 to 16px is zero.

Puppertino classes: `p-large-title`, `p-title-1`, `p-title-2`, `p-title-3`, `p-headline`, `p-body`, `p-callout`, `p-subhead`, `p-footnote`, `p-caption-1`, `p-caption-2`, with `p-emphasized` for the bold cut and `p-italic` for italic. The `-2` variants (`p-large-title-2`, `p-headline-2`, `p-footnote-2`, `p-callout-2`) are the macOS sizes. Wrap a block in `p-type` to set the base.

## Color

System accents as Puppertino ships them for macOS 27, light and dark: Red #FF383C / #FF4245, Orange #FF8D28 / #FF9230, Yellow #FFCC00 / #FFD600, Green #34C759 / #30D158, Mint #00C8B3 / #00DAC3, Teal #00C3D0 / #00D2E0, Cyan #00C0E8 / #3CD3FE, Blue #0088FF / #0091FF, Indigo #6155F5 / #6D7CFF, Purple #CB30E0 / #DB34F2, Pink #FF2D55 / #FF375F, Brown #AC7F5E / #B78A66, Gray #8E8E93 / #98989F. Dark values are a little more saturated on purpose. The full table is at https://puppertino.com/docs/colors/.

Tokens: `--p-sys-blue` and friends; text `--p-text-primary` through `--p-text-quinary`; fills `--p-fill-primary` through `--p-fill-quinary`; backgrounds `--p-bg-primary`, `--p-bg-secondary`, `--p-bg-tertiary`, plus `--p-bg-grouped-*` and `--p-bg-elevated-*`. Each one flips with the appearance class.

Rules: color is never the only signal of state; pair it with a label or icon. Use red only for destructive actions. Tinted buttons use the accent at about 15 percent; filled buttons use the solid accent with white text.

## Spacing and radius

4px grid. Content margins 16px on phones, 20px on tablets and desktop. Readable width about 672px.

| Element | Radius |
|---|---|
| macOS regular buttons | 5px |
| Small buttons, text fields, macOS menus | 6px |
| Medium buttons, segmented controls | 8px |
| Cards, sheets, search bars, windows, grouped sections | 10px |
| Large buttons | 12px |
| Alerts, action sheets, context menus | 14px |
| Widgets | 22px |
| Capsules (toggles, tags, touch buttons) | half the height |

Apple uses a continuous (squircle) curve. CSS `border-radius` is close; `corner-shape: superellipse` where supported is closer.

## Materials and depth

Five thicknesses, each `blur(20px) saturate(180%)` over a white or near-black tint: ultra thin, thin, regular, thick, chrome. Classes `p-material-ultrathin`, `p-material-thin`, `p-material-medium`, `p-material-thick`, `p-material-ultrathick`, `p-material-chrome` (`p-material-chrome-touch` on phones). `p-material` alone gives the blur without a tint. Bars use thin or chrome; sheets use thick.

Shadows: low `0 1px 3px rgba(0,0,0,0.12)` (cards), medium `0 4px 12px rgba(0,0,0,0.15)` (popovers), high `0 8px 30px rgba(0,0,0,0.20)` (sheets, modals), highest `0 16px 48px rgba(0,0,0,0.25)` (context menus). Halve the opacity in dark mode.

Liquid Glass: faux glass (switch and slider lenses) needs no library and works everywhere. Real-time refraction over arbitrary content comes from Glassworks, an optional add-on. With Reduce Transparency or Increase Contrast, glass turns solid automatically.

## Motion

Button press 0.10s, fades 0.20s, tab switch and expand 0.25s, sheet and navigation 0.35s, large moves 0.50s. Easing is spring-like: `cubic-bezier(0.25, 0.1, 0.25, 1)` by default, `cubic-bezier(0.34, 1.56, 0.64, 1)` for a bounce. With `prefers-reduced-motion`, everything becomes a 0.25s fade.

## Accessibility

Contrast 4.5:1 minimum, 7:1 for AAA. Targets 44 x 44px on touch. Focus ring 3px blue, never removed. Text in relative units so it scales. Honor `prefers-reduced-motion`, `prefers-reduced-transparency` and `prefers-contrast: more`; Puppertino already does, so do not fight it with overrides.

## Components at a glance

Buttons (iOS): mini 28px, small 32px, medium 34px, large 50px. Styles: plain, gray, tinted, filled, capsule. One filled button per view.

Text fields: iOS 44px tall, 6 to 10px radius, tertiary fill. macOS 22px tall, 5px radius, hairline border.

Toggle: 51 x 31px capsule, green when on, gray fill when off, 27px knob with a three-layer shadow.

Alerts (iOS): 270px wide, 14px radius, thick material. Sheets: 10px top radius, 36 x 5px grabber. Action sheets: 14px radius, 57px rows.

Navigation bar (iOS): 44px, 96px with a large title, translucent. Tab bar: 49px, chrome material, 22px icons, five tabs at most. macOS sidebar: 240px default, 180px minimum, translucent, 13px rows, 6px radius on the selected row, 11px bold uppercase section headers.

Lists (iOS): 44px rows, 16px leading margin, hairline separators, 10px radius on inset groups.

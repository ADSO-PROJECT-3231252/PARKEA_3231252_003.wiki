# Design system

The visual rules of the PARKEA interface: colors, type, spacing, icons, shared components and accessibility. The screens were designed first in [Figma](https://www.figma.com/design/SD51rDFRFIsGMBIgsyi4Pc/mockups?m=auto&t=9VyC7gVJMe21xsWs-6).

Every value on this page is defined as a design token in `frontend/src/index.css`, inside the `@theme` block of Tailwind CSS 4. Tailwind turns each token into classes: the color `parkea-600`, for example, gives `bg-parkea-600`, `text-parkea-600` and `border-parkea-600`.

## Rules

- Use only the tokens. A color that is not in the palette is added as a new token in `@theme`, never written as a loose value in a component.
- The text of the interface is in Spanish; code and code comments are in English.
- Secondary text uses `neutral-600`. `neutral-500` reaches only 4.42:1 on the page background (`neutral-50`), below the 4.5:1 that WCAG 2.1 AA asks for normal text, so it is kept for decorative icons. Some screens still use it for text; the Sprint 2 card #193 moves that text to `neutral-600`.
- A state is never shown by color alone: it always has text or an icon too.

## Colors

### Primary green

| Token | Hex | Use |
|---|---|---|
| `parkea-50` | `#ECF7F1` | Soft backgrounds and hover of light buttons |
| `parkea-100` | `#D0EADD` | Soft backgrounds |
| `parkea-200` | `#A5D6BF` | Borders of green badges |
| `parkea-300` | `#6FBD9B` | Hover borders |
| `parkea-400` | `#3F9E75` | Not used yet |
| `parkea-500` | `#2A8560` | Not used yet |
| `parkea-600` | `#1F6B4D` | **Main color**: primary buttons, links, brand text and focus rings |
| `parkea-700` | `#17503A` | Hover of primary buttons, and green text on light backgrounds |
| `parkea-800` | `#103728` | Hover of dark green elements (rarely used) |
| `parkea-900` | `#0A2318` | Not used yet |

### Semantic colors

Each one has a solid tone for text and icons, and a soft tone for backgrounds.

| Token | Hex | Use |
|---|---|---|
| `warning` | `#8A5A0E` | Warnings |
| `warning-soft` | `#FDF3E2` | Warning background |
| `danger` | `#B3261E` | Errors and destructive actions |
| `danger-soft` | `#FBEBEA` | Error background |
| `info` | `#1B5FA8` | Information |
| `info-soft` | `#EAF1FA` | Information background |

Success messages use the primary green.

### Neutrals

| Token | Hex | Use |
|---|---|---|
| `neutral-50` | `#F6F8F7` | **Page background** and hover of rows |
| `neutral-100` | `#EDEFEE` | Secondary backgrounds and borders |
| `neutral-200` | `#DCE0DE` | **Borders of inputs and cards** |
| `neutral-300` | `#BFC5C2` | Dividers and stronger borders |
| `neutral-400` | `#949B98` | Placeholders |
| `neutral-500` | `#6E7572` | Decorative icons (see the rules) |
| `neutral-600` | `#545B58` | Secondary text and labels |
| `neutral-700` | `#3D4441` | Body text |
| `neutral-800` | `#272C2A` | Rarely used |
| `neutral-900` | `#161A18` | **Main text and headings**. The default text color of the page |

### Other colors

| Token | Hex | Use |
|---|---|---|
| `gold-500` | `#F5C518` | Star of the default vehicle |
| `flag-yellow` | `#FCD116` | Stripe of the Colombian license plate |
| `flag-blue` | `#003893` | Stripe of the Colombian license plate |
| `flag-red` | `#CE1126` | Stripe of the Colombian license plate |

### Contrast of the main pairs

Measured with the WCAG 2.1 formula. The minimum for normal text is 4.5:1.

| Text | Background | Ratio |
|---|---|---|
| `neutral-900` | `neutral-50` (page) | 16.47:1 |
| `neutral-600` | white | 6.97:1 |
| `neutral-600` | `neutral-50` (page) | 6.53:1 |
| white | `parkea-600` (primary button) | 6.42:1 |
| `danger` | white | 6.54:1 |
| `danger` | `danger-soft` | 5.66:1 |
| `warning` | `warning-soft` | 5.38:1 |
| `info` | `info-soft` | 5.68:1 |
| `parkea-700` | `parkea-50` | 8.53:1 |
| `neutral-500` | `neutral-50` (page) | 4.42:1, not used for text |

## Typography

The fonts are loaded from Google Fonts in `frontend/index.html`.

| Token | Family | Use |
|---|---|---|
| `font-display` | Barlow Condensed | Headings |
| `font-sans` | Barlow | Body text (the default of the page) |
| `font-mono` | IBM Plex Mono | Ids, plates, amounts and code |

| Token | Size | Line height | Weight | Use |
|---|---|---|---|---|
| `text-hero` | 64px | 1.1 | 900 | Large titles of the home page |
| `text-hero-sm` | 52px | 1.1 | 900 | Large titles of the home page, on narrower layouts |
| `text-display` | 34px | 1.15 | 600 | Page titles |
| `text-title` | 24px | 1.2 | 600 | Section titles |
| `text-subtitle` | 18px | 1.3 | 600 | Subtitles |
| `text-subtitle-sm` | 16px | 1.3 | 600 | Small subtitles |
| `text-body` | 15px | 1.6 | 400 | Body text (the default of the page) |
| `text-label` | 13.5px | 1.4 | 500 | Labels and buttons |
| `text-caption` | 12.5px | 1.4 | 400 | Help text, hints and field errors |

## Shape and spacing

| Token | Value |
|---|---|
| `rounded-sm` | 6px |
| `rounded-md` | 10px |
| `rounded-lg` | 12px |

Spacing uses the Tailwind scale, in multiples of 4px.

## Icons

- Icons come from `lucide-react`.
- Their size and color are set with Tailwind classes, for example `<ShieldCheck className="h-4 w-4 text-white" />`. The `size` and `color` props of lucide are not used.
- A decorative icon, one next to a text that already says the same, gets `aria-hidden="true"`.

## Status badges

Reservation statuses (`frontend/src/utils/reservationStatus.js`), shared by the booking history and the confirmation screen:

| Status | Label | Icon | Colors |
|---|---|---|---|
| `Pending` | Pendiente de pago | Clock | `warning` on `warning-soft` |
| `Active` | Activa | CircleCheck | `parkea-700` on `parkea-50` |
| `Finished` | Finalizada | Flag | `neutral-700` on `neutral-100` |
| `Cancelled` | Cancelada | CircleX | `danger` on `danger-soft` |
| `Expired` | Expirada | Hourglass | `neutral-700` on `neutral-100` |

Zone availability (`frontend/src/utils/zones.js`): "Disponible", "Casi llena" when 20% or fewer of the spots are free, and "Llena" when none is free. Zone status (`ZoneStatusBadge`): "Activa" in green or "Inactiva" in red, always written out.

## Shared components

They are in `frontend/src/components/`. Reuse them instead of copying their code.

| Component | What it is |
|---|---|
| `Layout` | Page frame with the `Header`, used by every screen except sign-in, sign-up and password recovery |
| `Header` | Top bar: logo, navigation, and the "Iniciar sesión" and "Crear cuenta" buttons or the profile menu, depending on the role |
| `ConfirmDialog` | Accessible confirmation dialog: focus stays inside, Escape closes it and focus returns to the button that opened it. Used to delete a vehicle, change the role or status of an account, and activate or deactivate a zone |
| `FieldRow` | One row of the vehicle forms: an icon on the left and the field on the right |
| `ZoneFormFields` | Fields of the zone form, shared by create and edit |
| `LocationPicker` | Map to choose where a zone is (OpenStreetMap) |
| `ZoneMap` | Map of the active zones, with one pin per zone colored by availability |
| `ZoneStatusBadge` | "Activa" or "Inactiva" badge of a zone |
| `MetricCard` | Summary tile of the administrative dashboard |
| `LogDetailsModal` | Dialog with the details of one change of the user management log |

Shared helpers are in `frontend/src/utils/`: `format.js` (dates, times and money in Colombian format), `validators.js` (form rules), `errorMessages.js` (`translateError`), `reservationStatus.js`, `zones.js`, `zoneForm.js`, `vehicleTypes.js`, `vehicleFieldLimits.js` and `adminUsersHelpers.js` (labels, page sizes and change log texts of user management).

## Accessibility

The goal is WCAG 2.1 level AA, and every user story asks for it:

- Every action works with the keyboard, and the focus is always visible.
- Errors appear next to their field, and every message is announced to screen readers (`role="alert"` or `role="status"`).
- Dialogs keep the focus inside and close with Escape.
- Charts of the dashboard have a text alternative.
- The map is an extra view: the list shows the same zones with the same information.
- Animations are turned off when the system asks for reduced motion (`prefers-reduced-motion`).
- Every screen is checked from 320px to 1920px wide.

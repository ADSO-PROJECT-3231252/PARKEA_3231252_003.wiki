# Design system

The visual rules of the PARKEA interface: colors, type, spacing, icons, shared components and accessibility. The screens were designed first in [Figma](https://www.figma.com/design/SD51rDFRFIsGMBIgsyi4Pc/mockups?m=auto&t=9VyC7gVJMe21xsWs-6).

Every value on this page is defined as a design token in `frontend/src/index.css`, inside the `@theme` block of Tailwind CSS 4. Tailwind turns each token into classes: the color `parkea-600`, for example, gives `bg-parkea-600`, `text-parkea-600` and `border-parkea-600`.

## Rules

- Use only the tokens. A color that is not in the palette is added as a new token in `@theme`, never written as a loose value in a component.
- The text of the interface is in Spanish; code and code comments are in English.
- Secondary text uses `neutral-600`. `neutral-500` reaches only 4.42:1 on the page background (`neutral-50`), below the 4.5:1 that WCAG 2.1 AA asks for normal text, so it is kept for decorative icons. Since Sprint 2 (card #193) no text of the interface uses it.
- A state is never shown by color alone: it always has text or an icon too.
- Money is always written with `formatCurrency` from `utils/format.js`, which puts a non-breaking space between `$` and the number, so `$` never ends a line apart from the amount (card #261). Short phrases that must not break use `keepTogether` from the same file.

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
| `gold-500` | `#F5C518` | Star of the default vehicle, and the fill of a full star of the reviews (#491) |
| `flag-yellow` | `#FCD116` | Stripe of the Colombian license plate |
| `flag-blue` | `#003893` | Stripe of the Colombian license plate |
| `flag-red` | `#CE1126` | Stripe of the Colombian license plate |
| `illustration` | `#F1F8F1` | Background of the 404 page, and the halo that keeps its text readable over the illustration (#197) |

The stars of the reviews (#491): a full star is `gold-500` with a border of `warning` (`#8A5A0E`, 5.92:1 on white and 3.63:1 on the gold), and an empty one is only its border of `neutral-500` (`#6E7572`, 4.72:1 on white). Both borders pass the 3:1 of WCAG for a graphic, which the gold alone (1.63:1) does not. The average of a zone uses one full star, never five, so a decimal is never cut.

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

Every size is multiplied by `--a11y-text-scale` (1 by default), which the text size of the accessibility panel changes to 1.15, 1.3 or 1.5 (#431). Only the text grows: the spacing, the widths and the breakpoints stay the same, so the layout does not change.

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

Statuses of a parking request (`frontend/src/utils/zoneRequest.js`, HU-33), in "Mi solicitud":

| Status | Label | Icon | Colors |
|---|---|---|---|
| `Pending` | Pendiente | Hourglass | `warning` on `warning-soft` |
| `Approved` | Aprobada | CircleCheck | `parkea-700` on `parkea-50` |
| `Rejected` | Rechazada | CircleX | `danger` on `danger-soft` |

Statuses of a request to join a zone (`frontend/src/components/JoinZoneRequests.jsx`, HU-38), in the "Unirse a una zona" tab of "Solicitudes". These badges have no icon:

| Status | Label | Colors |
|---|---|---|
| `Accepted` | Por aprobar | `warning` on `warning-soft` |
| `Approved` | Aprobada | `parkea-700` on `parkea-50` |
| `Rejected` | Rechazada | `danger` on `danger-soft` |

Zone availability (`frontend/src/utils/zones.js`): "Disponible", "Casi llena" when 20% or fewer of the spots are free, and "Llena" when none is free. Zone status (`ZoneStatusBadge`): "Activa" in green or "Inactiva" in red, always written out.

## Shared components

They are in `frontend/src/components/`. Reuse them instead of copying their code.

| Component | What it is |
|---|---|
| `Layout` | Page frame: the `Header`, the `main` region with the screen, and the `Footer`. Used by every screen except sign-in, sign-up, password recovery and the 404 page. It starts with a "Saltar al contenido" link, shown only with the keyboard, that jumps to the main region (#311). For a signed-in account it shows `TermsGate` in place of the screen while the account has not accepted the terms, and `TermsCheck` while a session saved before the terms asks the API (#376) |
| `Header` | Top bar: logo, navigation, and the "Iniciar sesión" and "Crear cuenta" buttons or the profile menu, depending on the role |
| `Footer` | Bottom bar of every page with the `Header` (card #201): "PARKEA ©" with the release of the site on the same line, for example "PARKEA © 2026 · v0.5" (a screen reader hears "PARKEA © 2026 versión v0.5"), taken from `frontend/package.json` (#508), the name of the system, "Colombia" and the link "Términos y política de datos" to `/terminos` (#376), plus "Acceso exclusivo para administradores" for administrators. On phones its items are stacked |
| `AuthCard` | The card of the email confirmation screens (HU-30): "Revisa tu correo", "Confirmar correo" and the request of a new link. It has the logo, the title and the divider with an icon, with the same look as the other sign-in screens |
| `TermsText` | The text of the terms and the personal data policy (#376), shared by the page `/terminos` and by `TermsGate`, so both always say the same. Its version, its date and the contact email are in `frontend/src/constants/terms.js`. Version 2.0 (#488) adds who sees each kind of data and the section "Si administras un parqueadero", and #565 the invitations to administer a parking lot: what is saved, the invitation email, who sees it and how long it stays |
| `TermsConsent` | The checkboxes of the terms (#376), in the sign-up and in `TermsGate`: "Leí y acepto los términos y la política de tratamiento de datos, y declaro que soy mayor de edad", or, with `TI`, the same without the age and a second one for the authorization of the legal representative. Each one shows its error under it, linked with `aria-describedby`. In the sign-up it also has the link to `/terminos`, outside the labels, which opens in another tab |
| `TermsGate` | "Antes de seguir": the text of the terms, its checkboxes, "Aceptar" and "Cerrar sesión" (#376). `Layout` shows it in place of the screen while the account has not accepted the current version. It reads the document type with `GET /users/me`, and the focus goes to its heading. Since #488 it also reads there the version accepted before: an account that had accepted another one also reads "Los actualizamos desde la última vez que los aceptaste: lo nuevo está al final, en «Cambios en estos términos»." |
| `TermsCheck` | For a session saved before the terms (#376): shows "Cargando…" while it asks `GET /users/me` whether the account accepted them, then the screen or `TermsGate`. If the API does not answer, the screen opens |
| `ResendEmailButton` | "Reenviar correo" for an email the screen already knows: after signing up, and when the sign-in answers `EMAIL_NOT_VERIFIED` (HU-30). Its message never says whether the account exists, like the API |
| `AccessibilityPanel` | The button "Accesibilidad", with the figure of a person (lucide `PersonStanding`, #465), at the bottom left of every page and the panel it opens (#431), mounted in `App.jsx`, so the sign-in screens and the 404 have it too: text size (100, 115, 130 and 150 %), high contrast, underlined links, text spacing, stop the animations, a stronger keyboard focus and "Restablecer". It is a modal dialog like `ConfirmDialog`. The choices are saved in the browser (`localStorage`, key `parkea-a11y`), every open tab follows them, and they are put as classes on `<html>` (`a11y-text-150`, `a11y-contrast`…) by `public/a11y-init.js` before the page is drawn; the rules are at the end of `index.css`, outside every cascade layer so they win over the utilities of Tailwind |
| `ConfirmDialog` | Accessible confirmation dialog: focus stays inside, Escape closes it and focus returns to the button that opened it. Used to delete a vehicle, change the role or status of an account, activate or deactivate a zone, and by the three reservation dialogs below. While it is open the page behind does not scroll (`useBodyScrollLock`, #311) |
| `CancelReservationDialog` | Confirms the cancellation of a reservation, from the confirmation and from the history (HU-16) |
| `FinishStayDialog` | Finishes an open stay: shows the time used, the hours charged and the balance, and confirms it (HU-27) |
| `ExtendStayDialog` | Extends a stay: the new exit times grouped by day, or leaving it open, with what each one costs (HU-28) |
| `FieldRow` | One row of the vehicle forms: an icon on the left and the field on the right |
| `BrandCombobox` | The brand of "Agregar vehículo" (#429): a combobox of ARIA 1.2 with a listbox, not a `<datalist>`, with the list of brands of the chosen type. Typing filters it, ignoring capitals and accents, by the start of the name, of any of its words or of an alias ("benz" finds Mercedes-Benz). Down and Up open it and move through it, Enter chooses, Escape closes it, and the focus stays in the field (`aria-activedescendant`). A message only for screen readers says how many brands there are; with none, it suggests the closest names ("¿Quisiste decir Suzuki?"). Without a type it is disabled, and if the list does not arrive it shows "Reintentar". "Editar vehículo" does not use it: the type and the brand are shown as data, like the plate |
| `ZoneFormFields` | Fields of the zone form, shared by create and edit. A form with `contactPhone` (a parking request, HU-33, the form of a zone administrator, HU-34, and "Crear zona" and "Editar zona" of the super admin, #531) also shows the optional "Teléfono del parqueadero" after the address; a form without it neither shows nor sends it. `nameLabel` changes the label of the name ("Nombre del parqueadero" in a request). With `forZoneAdmin` (#487), the name, the address and the location show in gray boxes that cannot be changed, with a note that only the PARKEA administrator changes them, and the map shows the pin without moving it |
| `ZoneField` | One field of the zone form: its label, its hint or its error under it, and the `aria-describedby` and `aria-invalid` of its input (HU-31). An `optional` field says "(opcional)" instead of the asterisk (HU-33) |
| `VehicleTypeFields` | The "Tipos de vehículo" section of the zone form (HU-31): a checkbox for each type and, for the checked ones, their spots and their hourly rate, with the total of spots under the list. On edit, the last checked type cannot be unchecked |
| `ZoneScheduleFields` | The "Horario de atención" section of the zone form, shared by create and edit (HU-29): two choices, "Abierta 24 horas" or "Horario personalizado", and none is chosen at first. The custom schedule has one row per day, Monday to Sunday, with "Abierto" or "Cerrado" and its opening and closing times. "Aplicar a todos" copies the hours of a day to every day, and screen readers hear what it did. On a wide screen each day is one line under the titles of the columns |
| `VehicleTypeIcon` | The icon of a vehicle type (car, motorcycle, bicycle, motocarro or heavy vehicle), hidden from screen readers because the name of the type is always next to it (HU-31, #428). My reservations and the reservation detail show the icon of the type of the vehicle |
| `MotocarroIcon` | The icon of a motocarro (#428): lucide has no three-wheeler, so it is drawn in the same style (24 x 24, `stroke="currentColor"`, `strokeWidth` 2, round ends, `aria-hidden`) |
| `PlateText` | What goes where the plate of a vehicle goes (#428): the plate in the font of the plates, or "Sin placa" in normal text for a bicycle. Used by the payment and My reservations |
| `ZoneTypeSpots` | The vehicle types of a zone, each with its free spots now and its hourly rate, in columns ("Moto · 5 libres · $ 1.500/h"). Used by the zone list, the map and the home (HU-31). Where the columns do not fit (below 17.5rem, and 20rem in the list of "Zonas", whose text is bigger, measured with the longest rate the form takes), the rate goes under the name; with a bigger text, below 32rem, and below 15rem each datum goes on its own line (#431, #465). The list of types of "Gestión de zonas" uses the same columns (#465) |
| `LocationPicker` | Map to choose where a zone is (OpenStreetMap). With `readOnly` (#487) it only shows where the zone is: the pin is not dragged and a click places nothing |
| `PhotoThumbnail` | A small photo that opens large (#489, HU-35): a button named by the text of its image, "Foto de `<zona>`", that says it opens a dialog. A photo that cannot be loaded is taken out and `fallback` shows instead, so the screen looks as it does without a photo. The large one is an address (`largeSrc`) or, for a private photo, a function that reads it when it is opened (`loadLarge`); opened again before it loads, a failure counts only for the latest reading and never hides a photo shown |
| `PhotoViewer` | The photo large over a dark background (#489), in a portal at the end of the page, so the window of the map cannot hold it. The X, Escape and a click outside the photo close it, Tab and Shift+Tab stay on the X, the page behind does not scroll, and the focus goes back to the small photo. Escape does not reach the parents, so it closes the photo and not the window of the map |
| `ZonePhoto` | The small version of the photo of a zone, which opens the photo (#489). Its addresses carry `photoVersion`, so a new photo has a new address. Used by the cards of the zone list, the window of the map, "Reservar cupo" (in place of the icon of the zone), "Mi parqueadero" and "Editar zona". Without a photo it shows `fallback` or nothing |
| `PhotoPicker` | The button that chooses a photo (#489): the file field itself, hidden, with its label drawn as a button, described by "Que no se vean personas ni placas" (AC-02). The browser makes the photo and its small version (`utils/photoResize.js`). While it does, the button says "Preparando la foto…", a second file is ignored and `onPreparing` tells the screen. Its error is joined to the field |
| `ZonePhotoPanel` | "Foto del parqueadero" in "Mi parqueadero" (#489, AC-01): the photo of the zone, or a box that says it has none; the photo chosen is seen first, with the focus on "Guardar foto" (`aria-disabled` while it is saved), or cancelled; "Cambiar foto" and "Quitar foto", which asks first and is `aria-disabled` while a new photo is prepared. After saving, cancelling or removing, the focus goes to the field. "Mi parqueadero" keeps the photo shown when a list of zones asked before it changed arrives late. On a phone it goes after "Reservas de hoy", and on a wide screen under "Cupos por tipo" |
| `AdminZonePhoto` | "Foto de la zona" in the "Editar zona" of the super admin (#489): the photo, who uploads it, and "Quitar foto", which asks first and goes to the change log. After removing, the message takes the focus. Without a photo it shows nothing |
| `RequestPhoto` | The small version of the photo of a Pending parking request (#489), read with the token (`getMyRequestPhoto` in "Mi solicitud", `getZoneRequestPhoto` in "Solicitudes") and shown as a `data:` address, with `loading` while it is read and `fallback` when it cannot be. The large one is read only when it is opened |
| `RequestPhotoField` | The optional photo of a parking request (#489): "Foto del parqueadero (opcional)", the photo chosen, "Elegir foto" or "Cambiar foto", "Quitar foto" (the focus goes to the field; `aria-disabled` while a new photo is prepared) and the error of the API about the photo |
| `TodayReservations` | "Reservas de hoy" of a zone in "Mi parqueadero" (#487, HU-34): the reservations of today, each with its state ("En curso" or "Por llegar"), its hours, the vehicle with its spot, and the client with a link to call them. The search by plate or serial is asked to the API when the person stops typing, and the answer of an older search never replaces the new one |
| `ZoneRequestDetail` | The detail of a parking request in "Solicitudes" (#485, HU-33), opened inside its card: the description, the NIT and the phone of the parking lot (each only when the request has it), the hours of `groupedWeekHours` or "Abierta 24 horas", the vehicle types with their spots and their rate (a table from 640 px, one block per type on a phone), who sent it, the coordinates over the read-only `LocationPicker` (loaded only when the detail opens), "Ver en Google Maps" in a new tab, the reason of a rejected request, and the buttons the screen gives it ("Aprobar" and "Rechazar" for a Pending one). Two columns from 1024 px. Since #489 a Pending request with a photo shows it first, in "Foto", with what to check and that it will be the photo of the zone |
| `ZoneMap` | Map of the active zones, with one pin per zone colored by availability. The summary of a pin has the hours of today (HU-29). With the filter of a vehicle type, the pin and its summary are about that type (HU-31). The summary starts with the small version of the photo of the zone, when it has one (#489) |
| `MyParkingAdmins` | "Administradores" of a zone in "Mi parqueadero" (#494, HU-38): the co-administrators by their short name, the accepted invitations under "Esperando aprobación", and "Invitar a otra persona", whose email is checked before it is sent (at most 100 characters). Every invitation gives the same message, "Si ese correo es de una cuenta que puede administrar esta zona, le enviamos la invitación. Tiene 7 días para aceptarla.", so the screen never tells whether an email has an account (AC-01) |
| `ZoneAdminsDialog` | "Administradores de `<zona>`" in "Gestión de zonas" of the super admin (#494, HU-38), opened by the "Administradores" button of each zone: a dialog that keeps the focus inside, with the full names and emails, the open invitations, the invite field and "Quitar" on each administrator. "Quitar" asks inside the dialog first, with the focus on its question; it cannot be closed while a request is running |
| `JoinZoneRequests` | The "Unirse a una zona" tab of "Solicitudes" (#494, HU-38): the filters by status, a card for each accepted invitation of a zone administrator with who invited and who was invited, "Aprobar" and "Rechazar" with their confirmation, and the pages. The "Registrar parqueadero" tab keeps the parking requests of HU-33, and each tab says how many wait, for example "Unirse a una zona (2)" |
| `ZoneStatusBadge` | "Activa" or "Inactiva" badge of a zone |
| `MetricCard` | Summary tile of the administrative dashboard |
| `Reveal` | Makes a card of the home rise and appear the first time it scrolls into view (#330). Each card watches itself, so on a phone the cards below appear when the person scrolls to them. Without `IntersectionObserver` the card is shown at once, and a printed page always shows it |
| `SlowServerNotice` | Notice at the bottom of every page while a request of the API has waited 10 seconds or more: "El servidor se está despertando. Puede tardar hasta un minuto." (#385). It is in `App.jsx`, so the sign-in screens have it too. Screen readers read it (`role="status"`), it stays above the dialogs (`z-60`), it does not take the clicks of what it covers, and its icon stops turning when the system asks for reduced motion |
| `LogDetailsModal` | Dialog with the details of one change of the user management log. It also locks the scroll of the page behind (#311). Since #485 its "Tipo de acción" names the eight actions of the log, and a line that points to a zone shows the row "Zona". #494 adds the four actions of the invitations (HU-38) |
| `StarRating` | The stars of one review (#491, HU-36): one picture for a screen reader, "Calificación: 4 de 5 estrellas", with five stars hidden inside it. Full and empty stars as in "Other colors" |
| `ZoneRating` | The average of a zone (#491): one star, "4,3" and "(7 reseñas)", read as one text by a screen reader, or "Sin reseñas todavía". In the cards of "Zonas", under the address of "Reservar cupo" and beside the title of the sections "Reseñas" when the zone has reviews |
| `ReviewItem` | One review (#491): its stars, the short name of its author ("Laura M.", AC-04), its date in Colombia time and its comment with its line breaks, and the reply of the administrator under it, indented only from 640 px. Long words wrap at 320 px |
| `ZoneReviews` | The section "Reseñas" of "Reservar cupo", "Mi parqueadero" and "Editar zona" (#491): five reviews at a time with "Ver más reseñas" (the focus goes to the first new one), loading, no reviews, and a failed load with "Reintentar" (the focus goes to the title). Each screen adds its own buttons to each review |
| `ReviewNotice` | The message of success of the sections "Reseñas" ("Publicamos tu respuesta.", "Ocultamos la reseña…"), which takes the focus because the button that was pressed is gone (#491) |
| `RateReservationForm` | "Calificar" in "Mis reservas" (#491, AC-01): five radios drawn as stars, so the arrows choose them, an optional comment with its counter, and "Revisar reseña". The draft lives in `useRateReservation`, so the row of the table and the card show the same one. `PublishReviewDialog` is the only dialog "¿Publicar tu reseña?", outside the table and the cards, built on `ConfirmDialog` |
| `ReplyForm` | The only reply of the administrator of a zone in "Mi parqueadero" (#491, AC-06): "Tu respuesta", its counter, its error and its buttons, indented only from 640 px |
| `MyParkingReviews` | "Reseñas" of a zone in "Mi parqueadero" (#491): "Responder" for each review without a reply, the dialog "¿Publicar tu respuesta?", and the average calculated from the visible reviews |
| `AdminZoneReviews` | "Reseñas" in the "Editar zona" of the super admin (#491, AC-08): "Ocultar reseña de `<autor>`", whose name starts with its visible text, and a `danger` dialog that says the review stops showing and counting and goes to the change log |

Shared helpers are in `frontend/src/utils/`: `format.js` (dates, times and money in Colombian format, and a phone of 10 digits as it is read, "300 123 4567", with its link to call it, `tel:+573001234567`, HU-33), `openStay.js` and `extendStay.js` (the charges of HU-27 and HU-28 as the screens show them; the API always has the last word), `session.js` (reads the saved session and throws it away if it is broken, card #197), `validators.js` (form rules), `errorMessages.js` (`translateError`), `reservationStatus.js`, `zones.js`, `zoneForm.js`, `zoneHours.js` (the hours of a zone as the screens show and check them: the hours of today for the list and the map, the week for the reserve screen, and the messages of `OUTSIDE_ZONE_HOURS` and `ZONE_CLOSED_THAT_DAY`, with the same rules as the API, which has the last word, HU-29), `vehicleTypes.js` (the names, plurals, help texts and icons of the vehicle types, the option of the select with its help, "Carro - (Automóvil, campero, camioneta o van)", and the text of a spot with its type, "Cupo 3 · Moto", HU-31 and #428), `vehicleIdentity.js` (what tells a vehicle apart: `plateText` gives the plate or "Sin placa", and `vehicleIdText` "placa ABC123" or, for a bicycle in My vehicles, "referencia WTU123-X" or "sin referencia", #428), `vehicleFieldLimits.js`, `brandRules.js` (the brand compared as the list compares it, the same rules as `backend/src/utils/brandRules.js`, and the closest names, #429), `brandMessages.js` (the texts of the brand field and the check of the brand when a form is sent, #429), `nitRules.js` (the check digit of a NIT or RUT, the same rules as `backend/src/utils/nitRules.js`, HU-33), `zoneRequest.js` (the rules, the body and the errors of a parking request, and its statuses, HU-33), `zoneInvitations.js` (the date an invitation ends in Colombia time, "25 de diciembre de 2026, 8:40 p. m.", the check of the email, the message after inviting and who invited, HU-38), `zonePhoto.js` (the addresses of the photo of a zone and of its small version, with its version, its text for a screen reader and the hint of AC-02, #489), `photoResize.js` (the browser makes a JPEG or WebP photo of at most 1280 px and 400 KB and a small version of at most 480 px and 40 KB before sending them, #489), `adminUsersHelpers.js` (labels, page sizes and change log texts of user management) and `termsEvent.js` (the event that `api.js` sends when the API answers `TERMS_NOT_ACCEPTED`, so the terms appear, #376).

Shared hooks are in `frontend/src/hooks/`: `useAuth`, `useZoneForm` (a screen with more fields after the ones of a zone gives their names in `extraFields`, so the first error on screen gets the focus, HU-33), `useBodyScrollLock`, `useZonePhotoRemoval` (removing the photo of a zone with its confirmation, in "Mi parqueadero" and "Editar zona"; a photo removed meanwhile ends the same way, #489) `useVehicleBrands` (the list of brands of a type, `GET /vehicles/brands?type=`, asked once per type, with a retry when it fails, #429), `useZoneReviews` (the visible reviews of a zone, where only the answer of the last request is kept, with `reload` and `retry`, #491) and `useRateReservation` (the review being written in "Mis reservas" and its dialog, shared by the table and the cards, #491). `useBodyScrollLock` locks the scroll of the page while a dialog is open: it counts the open dialogs and gives back the overflow the page had. The page always keeps the space of the scroll bar (`scrollbar-gutter: stable` in `index.css`), so it does not move when a dialog opens (#311).

Motion (#330): the home uses the tokens `--animate-fade-up`, `--animate-fade-up-2`, `--animate-fade-up-3` and `--animate-hero-illustration` of `index.css`, always with the `motion-safe:` prefix. The texts and the cards rise and appear in 500 ms, one after the other (120 ms apart), and the illustration slides in and floats twice, so it stops before 5 seconds (WCAG 2.2.2). With the mouse, the main button and the cards with an action (user and administrator homes) rise a little; the cards of the visitor home do not, because they are not links.

Motion of the rest of the app (#529). It uses only CSS: the tokens of `index.css`, always with the `motion-safe:` prefix, and no library.

| What | How | Token or class | Time |
|---|---|---|---|
| A screen | Its content rises 0.75rem and appears once, when the screen opens. `Layout` wraps the page in `[data-screen]` with `key` = the address without its query, so another screen plays it again, while a reload of the data, a field, a filter in the query or a message cleared from the history do not. The homes keep their own motion (#330). The screens without the header (sign-in, sign-up, password, email and 404) make their card rise with `animate-fade-up` | `animate-screen-in` | 500 ms |
| A dialog | Its panel appears with a fade and a scale from 96 %, and its dark backdrop with a fade: `ConfirmDialog` (and the dialogs of a reservation built on it), `LogDetailsModal`, the accessibility panel, the payment in progress and "Administradores de `<zona>`". The photo viewer fades in whole | `animate-dialog-in`, `animate-fade-in` | 200 ms |
| A menu | The account menu and the menu of a phone fade in when they open | `animate-fade-in` | 200 ms |
| A message | The messages of success, the errors on top of a form or a screen, the errors when data cannot be loaded and the notices of "Mi parqueadero" fade in when they appear, not when their text changes | `animate-fade-in` | 200 ms |
| A primary button | The green buttons and links of the main action shrink to 97 % while they are pressed, with `scale`, so nothing around them moves. Not when the button is disabled or waits (`aria-disabled`). The main button of the three homes keeps only its own animation of #330: pressing it would stop its `fade-up`, and releasing it would play it again | `press` | 150 ms |

Rules of the motion:

- Every animation plays once and ends in the normal state of the element (`backwards`), so nothing stays hidden, moved or smaller, and a screen reader reads the content at once.
- A screen moves with `top` and not with `translate`: the dialogs have no portal, and a `translate` on the screen would hold a dialog opened during those 500 ms inside the screen instead of the window.
- With the reduced motion of the system, `motion-safe:` leaves every animation out. With "Detener las animaciones" (#431), the rule of `html.a11y-no-motion` ends each one at once, and the press feedback is not applied at all.
- A new modal dialog, primary button that sends a form, or colored message announced with `role="alert"` or `role="status"` must use these classes: `motionDialogs.test.js`, `motionButtons.test.js` and `motionMessages.test.js` read the source and fail otherwise.

Home layout (#497). From `lg` (64rem), the visitor, user and administrator homes reserve a column to the right of the welcome text for the illustration. Below that width the illustration is hidden. The image is absolutely positioned so the text determines the height of the card. Using `top: 50%` and `transform: translateY(-50%)` keeps the image centered while the animations change `translate`.

In "Reservas", the status stays beside the zone name when both fit. Otherwise it moves below, aligned with the name, address and date. The map pin sits in the 18px left padding. A word breaks only if it cannot fit on a line by itself (#497).

## Accessibility

The goal is WCAG 2.1 level AA, and every user story asks for it:

- A button whose `aria-label` identifies a vehicle, reservation or person starts with its visible text so people can activate it by voice (WCAG 2.5.3, #311, #499).
- Every action works with the keyboard, and the focus is always visible.
- Errors appear next to their field, and every message is announced to screen readers (`role="alert"` or `role="status"`).
- Dialogs keep the focus inside and close with Escape.
- Charts of the dashboard have a text alternative.
- The map is an extra view: the list shows the same zones with the same information.
- Animations are turned off when the system asks for reduced motion (`prefers-reduced-motion`): every animation of the home (#330) and of the screens, dialogs, menus, messages and buttons (#529) uses `motion-safe:`, so nothing moves and nothing stays hidden.
- Every page has its own title in the browser tab, for example "Mis reservas | PARKEA"; each screen has one `h1` and its headings follow their order; and the page has `header`, `main` and `footer` regions (card #196).
- Tables that are wider than their card scroll inside it, and the user management table becomes cards on phones and tablets (card #195).
- A "Saltar al contenido" link is the first thing the keyboard reaches on every page with the Header (#311).
- A button that waits for the API, or that has nothing to do (the first or the last page), uses `aria-disabled` and a guard in its handler instead of `disabled`, so it keeps the focus. When a button disappears (the × of a search, a form replaced by a message), the focus goes to the search box or to the message (#311). Since #412 this holds in every form, in "Mi perfil" after saving, in "Confirmar pago" when the time to pay runs out, and in "Marcar como predeterminado": when it works, the focus goes to the badge "Predeterminado" of that vehicle.
- Every target is at least 24 by 24 px: switches, the × of the searches and the page buttons (#311).
- Every screen is checked from 320px to 1920px wide.
- The accessibility panel (#431) lets each person make the text bigger (up to 150 %), raise the contrast, underline the links, add the text spacing of WCAG 1.4.12, stop the animations (also the map and the chart, which move with JavaScript) and make the keyboard focus stronger. With a bigger text or more spacing, the texts that were kept on one line may use two and a long word breaks by syllables with a hyphen, so no screen scrolls sideways at 320px; the header grows instead of covering the page. The brand, the model and the other data of a vehicle are never split with a hyphen (`data-whole-words`, #465): they go whole to the next line, and the data of the cards of "Mis vehículos" and "Mis reservas" take wider columns. The tag on the top border of a vehicle card ("Predeterminado" or "Marcar como predeterminado") goes in the flow, so in two or three lines it pushes the data down instead of covering them (#465). No third-party accessibility widget is used.

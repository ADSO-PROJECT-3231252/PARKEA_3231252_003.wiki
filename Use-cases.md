# Use cases

The 14 use cases of PARKEA group the user stories by what each actor wants to do. CU-01 to CU-09 come from the [test plan](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing), where every test case is derived from one of them, and CU-10 to CU-14 cover the stories of Sprint 5 (HU-32 to HU-38), which came after version 1.1 of the plan.

![Use case diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/10-use-cases.svg)

## Actors

| Actor | Description |
|---|---|
| Visitor | A person without a session. Can see the public home page and the list and map of zones, sign up and sign in |
| User | A citizen with an account (role `user`). Manages their profile and vehicles, reserves, pays, cancels and checks their history, rates the zones, sends PQRS, asks to register their parking lot and answers the invitations to administer one |
| Zone administrator | The owner of a parking lot, or a person they invited (role `zone_admin`, HU-32). It is also a user: with the user login it does everything a user does, and with the administrator login it manages only its own zones in "Mi parqueadero" |
| Administrator | The super admin (role `admin`). Manages every zone and the user accounts, answers the parking requests and the PQRS, hides reviews, approves who joins a zone and follows the administrative dashboard |
| System (scheduled jobs) | Background jobs of the API: they expire the reservations not paid within 15 minutes and finish the ones whose time has ended |

## Summary

| Use case | Actor | User stories |
|---|---|---|
| [CU-01 Register](#cu-01-register) | Visitor | HU-01, HU-30 |
| [CU-02 Sign in and sign out](#cu-02-sign-in-and-sign-out) | User, zone administrator, administrator | HU-05, HU-06, HU-07, HU-24, HU-30, HU-32 |
| [CU-03 Explore zones (list and map)](#cu-03-explore-zones-list-and-map) | Visitor, user | HU-02, HU-03, HU-09, HU-25, HU-29, HU-31, HU-35, HU-36 |
| [CU-04 Manage the profile](#cu-04-manage-the-profile) | User | HU-08 |
| [CU-05 Manage vehicles](#cu-05-manage-vehicles) | User | HU-10, HU-11, HU-12, HU-13, HU-31 |
| [CU-06 Reserve a spot and view the history](#cu-06-reserve-a-spot-and-view-the-history) | User, system | HU-14, HU-15, HU-18, HU-26, HU-27, HU-28, HU-29, HU-31 |
| [CU-07 Pay or cancel a reservation](#cu-07-pay-or-cancel-a-reservation) | User, system | HU-16, HU-17, HU-26 |
| [CU-08 Manage zones](#cu-08-manage-zones) | Administrator | HU-04, HU-19, HU-20, HU-21, HU-29, HU-31, HU-35 |
| [CU-09 Manage users and view the dashboard](#cu-09-manage-users-and-view-the-dashboard) | Administrator | HU-22, HU-23, HU-31, HU-32 |
| [CU-10 Request to publish a parking lot](#cu-10-request-to-publish-a-parking-lot) | User, administrator | HU-33 |
| [CU-11 Administer my zones ("Mi parqueadero")](#cu-11-administer-my-zones-mi-parqueadero) | Zone administrator | HU-32, HU-34, HU-35 |
| [CU-12 Review a zone](#cu-12-review-a-zone) | User, zone administrator, administrator | HU-36 |
| [CU-13 Send and answer PQRS](#cu-13-send-and-answer-pqrs) | User, administrator | HU-37 |
| [CU-14 Invite zone administrators](#cu-14-invite-zone-administrators) | Zone administrator, administrator, user | HU-38 |

The status of each story is on the [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories) page. Every step below is in `v0.5`, published on December 20, 2026: the stories of Sprints 2 to 4, and HU-32 to HU-38 with the terms 2.0 (#488) of Sprint 5. The [use case diagram](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams#10-use-cases) shows them with their actors.

## CU-01 Register

| | |
|---|---|
| **Actor** | Visitor |
| **User stories** | HU-01, HU-30 |
| **Goal** | Create a user account and confirm the email, to be able to reserve |
| **Precondition** | The visitor has no session, and their email and document are not taken by another account |
| **Main flow** | 1. Opens "Crear cuenta".<br>2. Fills in the document type and number, name, email, password, password confirmation and phone, and checks the box of the terms and the personal data policy, which also declares being of age; with `TI`, the box does not declare the age and a second one declares the authorization of the legal representative (#376).<br>3. Selects "Crear cuenta".<br>4. The system validates the data, hashes the password and creates the account with the user role, not verified yet, with the version and the date of the terms it accepted.<br>5. The system emails a link to confirm it, valid for 24 hours, and shows "Revisa tu correo".<br>6. The visitor opens the link: the system confirms the email ("Correo confirmado") and the account can sign in. |
| **Alternative flow** | A field is empty or has a wrong format, or a box of the terms is not checked: the system marks it with its message and does not send the form. The link of the sign-up opens the terms in another tab, so the form keeps what was typed (#376).<br>The email does not arrive or the link expired (HU-30): selects "Reenviar correo", or "Pedir un nuevo enlace" and types the email; the system sends a new link and the previous ones stop working. A recovery link also confirms the email |
| **Exception flow** | The email or the document belongs to a verified account, or to one that is waiting for its confirmation with a valid link: the system rejects the sign-up (409) and shows the error next to the field, with "Pide un nuevo enlace" for an email that is not confirmed yet. The terms changed while the form was open: the system rejects the sign-up (409) and asks to reload the page to read the new version (#376). The link was already used, was replaced or expired: the system says so and offers a new one |
| **Expected result** | The account exists, its email is confirmed and the user can sign in |

## CU-02 Sign in and sign out

| | |
|---|---|
| **Actor** | User, zone administrator, administrator |
| **User stories** | HU-05, HU-06, HU-07, HU-24, HU-30, HU-32 |
| **Goal** | Enter the system according to the role, recover the password and leave safely |
| **Precondition** | The account exists, is active and has confirmed its email |
| **Main flow** | 1. Opens "Iniciar sesión" (the user login), or the administrator login at `/admin/login`.<br>2. Enters email and password.<br>3. The system validates the credentials and issues a JWT valid for 1 hour, for a user session or an administrator session, according to the login (#481). A user or a zone administrator opens a user session in the user login; the super admin or a zone administrator opens an administrator session in the administrator login.<br>4. If the account has not accepted the current version of the terms and the personal data policy, for example an account created before them, the system shows them with "Aceptar" and "Cerrar sesión" before anything else; the actor checks the box (with `TI`, both) and selects "Aceptar" (#376).<br>5. The system shows the home page of the session: the user home, the administrative home for the super admin, or "Mi parqueadero" for a zone administrator (HU-34).<br>6. Selecting "Cerrar sesión" returns to the public home page. |
| **Alternative flow** | Forgot the password: asks for the link, receives it by email and sets a new password.<br>A zone administrator in a user session selects "Mi parqueadero" in the user menu: it goes to the administrator login with its email written, and signs in there (HU-32) |
| **Exception flow** | Wrong credentials (401, with the same message for any account), deactivated account (403), an account that has not confirmed its email (403, HU-30: the system offers "Reenviar correo"), the super admin on the user login ("Esta cuenta es de administrador. Inicia sesión como administrador.") or a user on the administrator login ("Esta cuenta es de usuario. Inicia sesión en el login de usuarios."), both 403 and with a link to the other login (HU-32), a screen of the other kind of session (the system opens its login, #481), or too many failed attempts or recovery requests (429, see the attempt limits in the [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#attempt-limits)). Until the account accepts the terms, the API answers 403 to everything except reading the profile and accepting them (#376) |
| **Expected result** | Each account only reaches the options of its role and of the session it opened, and after signing out no protected route is reachable |

## CU-03 Explore zones (list and map)

| | |
|---|---|
| **Actor** | Visitor, user |
| **User stories** | HU-02, HU-03, HU-09, HU-25, HU-29, HU-31, HU-35, HU-36 |
| **Goal** | Learn about the service and check the available zones before reserving |
| **Precondition** | There are registered zones |
| **Main flow** | 1. Opens the PARKEA home page.<br>2. Selects "Ver zonas disponibles".<br>3. The system shows the active zones with their address, their hours of today ("Abierta 24 horas", "Hoy: 6:00 a. m. – 8:00 p. m." or "Cerrada hoy · Abre mañana a las 6:00 a. m.") and, for each vehicle type they accept, the free spots and the hourly rate. A zone with a photo shows its small version (HU-35), and a zone with reviews shows its average and the number of reviews (HU-36).<br>4. The actor can filter the zones by vehicle type (Todos, Carro, Moto, Bicicleta, Motocarro, Vehículo pesado) and switch to the map view, which keeps the filter. |
| **Alternative flow** | A signed-in user sees their own home page, with shortcuts to reservations, zones and history.<br>Selects the small photo of a zone: it opens large over a dark background, and Escape, a click outside or the X close it (HU-35). The window of a zone on the map also shows its photo |
| **Exception flow** | There are no active zones or the list fails to load: the system shows a message and a retry option. No zone accepts the type of the filter: the system says so and offers to see every type |
| **Expected result** | The visitor finds a zone with free spots for their vehicle without needing an account |

## CU-04 Manage the profile

| | |
|---|---|
| **Actor** | User |
| **User stories** | HU-08 |
| **Goal** | Update the personal data and the password |
| **Precondition** | The user has a session |
| **Main flow** | 1. Opens "Mi perfil".<br>2. Changes the name or the phone.<br>3. Selects "Guardar cambios".<br>4. The system saves and confirms. |
| **Alternative flow** | Changes the password by entering the current one and the new one twice |
| **Exception flow** | The current password is wrong, or the new one is the same as the current one: the system rejects the change and saves nothing |
| **Expected result** | The data is updated; the email and the document cannot be edited |

## CU-05 Manage vehicles

| | |
|---|---|
| **Actor** | User |
| **User stories** | HU-10, HU-11, HU-12, HU-13, HU-31 (#428: bicycles and motocarros; #429: the list of brands) |
| **Goal** | Register, view, edit and delete the vehicles used to reserve |
| **Precondition** | The user has a session |
| **Main flow** | 1. Opens "Mis vehículos" and selects "Agregar vehículo".<br>2. Chooses the type (Carro, Moto, Bicicleta, Motocarro or Vehículo pesado), enters the plate, chooses the brand from the list of that type (#429), and enters model and color. A bicycle has no plate: it may have the serial number of its frame, and its visual description is required.<br>3. The system checks the plate format and the brand for the type and saves the vehicle.<br>4. The vehicle appears in the list, where it can be deleted, or edited: its model, color and description, and the serial of a bicycle. The plate, the type and the brand stay as they were registered (#429). A bicycle shows its frame reference, or "Sin referencia", where the plate goes. |
| **Alternative flow** | Marks another vehicle as the default one for reservations |
| **Exception flow** | The plate has a wrong format or belongs to another vehicle that is not deleted, the serial of the frame of a bicycle belongs to another vehicle that is not deleted (#428), or the brand is not one of the list of the type: the field suggests the closest names (#429); or the user deletes a vehicle with a pending or active reservation. If the type or the brand are wrong, the user deletes the vehicle and registers it again (#429) |
| **Expected result** | The user has their vehicles ready to reserve |

## CU-06 Reserve a spot and view the history

| | |
|---|---|
| **Actor** | User; system (scheduled jobs) |
| **User stories** | HU-14, HU-15, HU-18, HU-26, HU-27, HU-28, HU-29, HU-31 |
| **Goal** | Secure a spot in a zone for a time range and follow the reservations |
| **Precondition** | The user has a session, at least one registered vehicle of a type the zone accepts, and there is an active zone with free spots of that type |
| **Main flow** | 1. Selects a zone and "Reservar".<br>2. Chooses the vehicle (the ones of a type the zone does not accept are shown disabled, with the reason), the date and the entry and exit time, inside the hours of the zone that day, which the screen shows for the whole week. The rate and the free spots follow the type of the vehicle. The screen also shows the photo of the zone (HU-35), its phone with a link to call it when it has one (HU-33), and its reviews (HU-36).<br>3. The system checks the rules, assigns a free physical spot of the type of the vehicle, at the rate of that type, and creates the reservation as Pending.<br>4. The system shows the confirmation with the spot and its type ("Cupo 3 · Moto"), the total and a 15-minute countdown.<br>5. The reservation appears in "Mis reservas". |
| **Alternative flow** | Checks the history, filtering by status and moving through the pages.<br>Open stay (HU-27): marks "Tiempo indefinido" instead of an exit time, pays only the first hour, and selects "Terminar estadía" when leaving; the system charges every started hour, subtracts what was paid and, if something is still owed, shows the balance to pay with "Pagar saldo". A stay that is not finished closes by itself after 24 hours, or at the closing time of the zone (HU-29).<br>Extend (HU-28): before the exit time passes, selects "Ampliar estadía" and chooses a later exit time, paid at that moment and at the latest at the closing time of the zone, or leaves the stay open |
| **Exception flow** | The time is in the past, more than 48 hours ahead, the stay is shorter than 30 minutes or longer than 24 hours, the vehicle already has a reservation at that time, the zone is inactive or has no free spot of the type of the vehicle, or the user still owes the balance of an open stay. The stay does not fit the hours of the zone that day, or the zone does not open that day: the system shows the hours of that day (HU-29). None of the vehicles of the user is of a type the zone accepts: the system offers the zones for their types or registering another vehicle. The zone stops accepting the type while the user is reserving: the system says so, reads the zone again and offers the vehicles that fit (HU-31). If the reservation is not paid within 15 minutes, the scheduled job expires it and frees the spot |
| **Expected result** | The user gets a spot and sees it in the history |

## CU-07 Pay or cancel a reservation

| | |
|---|---|
| **Actor** | User; system (scheduled jobs) |
| **User stories** | HU-16, HU-17, HU-26 |
| **Goal** | Confirm the reservation with the simulated payment, or free it when it is no longer needed |
| **Precondition** | The reservation belongs to the user and is Pending (to pay) or Pending or Active (to cancel) |
| **Main flow** | 1. Opens the reservation and selects "Ir al pago".<br>2. Chooses card (last 4 digits) or PSE.<br>3. The system records the simulated payment and the reservation becomes Active. |
| **Alternative flow** | Selects "Cancelar" and confirms in the dialog: the reservation becomes Cancelled and, if it was paid, the payment becomes Refunded |
| **Exception flow** | The 15 minutes to pay have passed (it can no longer be paid or cancelled, #347), the test card is declined, a paid reservation has already started (it cannot be cancelled), or it belongs to another user |
| **Expected result** | The reservation is Active or Cancelled, and the spot is taken or freed |

## CU-08 Manage zones

| | |
|---|---|
| **Actor** | Administrator |
| **User stories** | HU-04, HU-19, HU-20, HU-21, HU-29, HU-31, HU-35 |
| **Goal** | Create, edit, activate and deactivate the parking zones |
| **Precondition** | The administrator has a session |
| **Main flow** | 1. From the administrator home page, opens "Gestión de zonas".<br>2. Selects "Crear zona" and fills in name, address and coordinates, chooses the hours ("Abierta 24 horas", or a custom schedule with the days the zone opens and the opening and closing time of each one), and marks the vehicle types the zone accepts (Carro, Moto, Bicicleta, Motocarro, Vehículo pesado), with the spots and the hourly rate of each one, and optionally the phone of the parking lot (#531).<br>3. The system creates the active zone and the numbered physical spots of each type. A zone created this way has no zone administrator: it belongs to the platform (HU-32).<br>4. The administrator can edit, activate or deactivate it from the list, which shows the types of each zone. |
| **Alternative flow** | When deactivating a zone with pending or active reservations, the system warns that those reservations stay valid.<br>Turning off a vehicle type of a zone (HU-31): the system says how many reservations of that type are still open; they stay valid, but the type takes no new reservations. The last type of a zone cannot be turned off: the zone is deactivated instead.<br>Changing the hours of a zone (HU-29): the new hours apply to new reservations and extensions; the reservations already made keep their times.<br>Removing the photo of a zone (HU-35): in "Editar zona", selects "Quitar foto" and confirms; the change log saves it.<br>The administrators of a zone and the reviews of a zone are in CU-14 and CU-12 |
| **Exception flow** | A repeated name, no choice of hours or no open day, a day that opens less than 30 minutes, no vehicle type, an invalid number of spots of a type (or more than 500 in all), invalid coordinates or a location outside Colombia, an hourly rate that is not greater than 0 or has more than 2 decimals, or fewer spots of a type than the ones in use |
| **Expected result** | The zones show their real spots and rates for each vehicle type, and only the active ones are offered to the public |

## CU-09 Manage users and view the dashboard

| | |
|---|---|
| **Actor** | Administrator |
| **User stories** | HU-22, HU-23, HU-31, HU-32 |
| **Goal** | Monitor the use of the system and manage the roles and status of the accounts |
| **Precondition** | The administrator has a session |
| **Main flow** | 1. Opens the dashboard and checks the metrics, occupancy by zone and by vehicle type, payments and alerts (one for each vehicle type of a zone with no spot free).<br>2. Opens "Usuarios", searches and filters by the three roles (Administrador, Administrador de zona and Usuario).<br>3. Changes the role or the status of an account and confirms in the dialog. "Cambiar rol" turns a user into an administrator and back, and a zone administrator only into a user, who leaves all its zones (HU-32).<br>4. The system applies the change and records it in the log. |
| **Alternative flow** | Opens the details of a change in "Cambios recientes", which also lists the parking requests answered, the administrators added to or removed from a zone, the photos removed, the reviews hidden and the steps of the invitations (HU-32 to HU-38) |
| **Exception flow** | Trying to change their own account, changing the primary administrator, leaving the system without an administrator, or changing the role of an account or deactivating it while it has a pending or active reservation or a balance to pay (#348). Turning a zone administrator back into a user is not blocked by its reservations, because it keeps everything it has as a user (HU-32) |
| **Expected result** | Permissions change at once and every change is recorded |

## CU-10 Request to publish a parking lot

| | |
|---|---|
| **Actor** | User; administrator |
| **User stories** | HU-33 |
| **Goal** | Publish the user's own parking lot on PARKEA, after the administrator checks it, and manage it as a zone administrator |
| **Precondition** | The user has a user session and no request waiting for an answer |
| **Main flow** | 1. In the user menu, selects "Registrar mi parqueadero".<br>2. Fills in the name, the address, the location on the map, the vehicle types with their spots and hourly rate (rules of HU-31), the opening hours (rules of HU-29) and a description of at most 500 characters. The parking phone starts with the phone of the account and can be kept, changed or deleted; the NIT or RUT and a photo (HU-35) are optional.<br>3. Selects "Enviar solicitud". The system saves the request as Pendiente, and "Mi solicitud" shows it.<br>4. The administrator opens "Solicitudes" ("Registrar parqueadero"), filters by Pendientes, Aprobadas, Rechazadas or Todas, and opens the request: every field, the location on a map, the photo and "Ver en Google Maps".<br>5. Selects "Aprobar" and confirms with "Aprobar solicitud". In one step the system creates the zone with its hours, types, spots and phone, makes the account an administrator of the zone (a user becomes a zone administrator), saves it in the change log and emails the person a link to the administrator login.<br>6. "Mi solicitud" shows Aprobada, with "Ir a Mi parqueadero" for a zone administrator. |
| **Alternative flow** | The administrator selects "Rechazar", writes a reason of 20 to 500 characters and confirms with "Rechazar solicitud": the request is Rechazada, the reason goes by email and to "Mi solicitud", and the change log saves it. The user can then send a new request.<br>A zone administrator can send a request for one more zone from its user session: approving it gives it one more zone |
| **Exception flow** | A field is empty or wrong, the NIT or RUT has a wrong check digit, the name or the description has a word that is not allowed (#281), or the name is the one of another zone: the system marks the field and saves nothing. A second request while one is Pendiente is rejected (409). Too many requests in an hour (429). When approving: another administrator already answered it (409), the account was deactivated or became an administrator (409), or a zone took that name meanwhile (409 `ZONE_NAME_TAKEN`): nothing is created, and the dialog says to reject it and ask for a new one with another name |
| **Expected result** | The parking lot is a zone of PARKEA with its own administrator, or the user knows why it was rejected. The vehicles, reservations and user session of the person stay as they were |

## CU-11 Administer my zones ("Mi parqueadero")

| | |
|---|---|
| **Actor** | Zone administrator |
| **User stories** | HU-32, HU-34, HU-35 |
| **Goal** | Receive the people who arrive and keep the zones the actor administers up to date |
| **Precondition** | The zone administrator has an administrator session (CU-02) and administers at least one zone |
| **Main flow** | 1. Opens "Mi parqueadero": the zones it administers, each with its status and its free spots now by vehicle type.<br>2. Selects "Ver la zona": the spots taken now by type, "Reservas de hoy" and "Ingresos de hoy", from simulated payments. "Today" is the day in Colombia time.<br>3. In "Reservas de hoy" sees the paid reservations in progress or later today, with the time, the plate (or "Bicicleta" and its serial), the spot with its type ("Cupo 3 · Moto"), the client as "Laura M." and their phone, or "Sin teléfono registrado".<br>4. Types a plate or the serial of a bicycle in "Buscar por placa o serial" to find the person who arrived, with or without spaces or dashes. |
| **Alternative flow** | Selects "Editar zona" and changes the opening hours, the vehicle types with their spots and rates, or the parking phone, with the rules of HU-29 and HU-31; the name, the address and the location are shown as read-only.<br>Turns the zone off or on with "Desactivar zona" or "Activar zona", with the same dialog and rules as the administrator.<br>Photo (HU-35): selects "Subir foto" (or "Cambiar foto"), sees how it will look and selects "Guardar foto", or removes it with "Quitar foto". The browser makes it smaller before sending it.<br>The reviews of the zone are answered in CU-12, and its administrators are in CU-14 |
| **Exception flow** | The zone stopped being its own (an administrator removed it, or it was turned back into a user): the zone answers as if it did not exist. A rule of the hours or the types is broken, or there are fewer spots of a type than the ones in use: the system says so and saves nothing. The photo is not a JPEG or WebP, or is too large: it is refused. Without zones, "Mi parqueadero" says "No administras ninguna zona en este momento" |
| **Expected result** | The zone administrator knows who arrives today and keeps its zones correct, without seeing the document, the email, unpaid holds or finished reservations of anyone, and without touching zones of others |

## CU-12 Review a zone

| | |
|---|---|
| **Actor** | User; zone administrator; administrator |
| **User stories** | HU-36 |
| **Goal** | Rate a zone after a stay, read the opinions of others, answer them and keep them respectful |
| **Precondition** | To rate: the user has a reservation of the zone that is Finished and has no review yet |
| **Main flow** | 1. In "Mis reservas", selects "Calificar" on a finished reservation.<br>2. Chooses 1 to 5 stars and, optionally, writes a comment of at most 500 characters, and selects "Revisar reseña".<br>3. The dialog "¿Publicar tu reseña?" shows it as it will look and says that it cannot be edited or deleted; selects "Publicar reseña".<br>4. The review shows in "Reservar cupo" of the zone, with the author as "Laura M.", and the average and the number of reviews show in the card of the zone. |
| **Alternative flow** | "Seguir editando" (or Escape) goes back to the form.<br>The zone administrator, in the zone of "Mi parqueadero", selects "Responder" on a review, writes the answer and confirms it in "¿Publicar tu respuesta?"; it can answer each review once.<br>The administrator, in "Editar zona", selects "Ocultar reseña" on an offensive review and confirms it: the review stops showing and counting in the average, and the change log saves it |
| **Exception flow** | The reservation has not finished, already has a review, or is of a zone the user administers (403); the comment or the answer has a word that is not allowed (#281) or only invisible characters; the review already has an answer or is already hidden (409); too many reviews in an hour (429) |
| **Expected result** | Each finished stay can have one public review, with at most one answer of the zone, and an offensive one can be hidden |

## CU-13 Send and answer PQRS

| | |
|---|---|
| **Actor** | User; administrator |
| **User stories** | HU-37 |
| **Goal** | Give users a channel for petitions, complaints, claims and suggestions, and answer every one |
| **Precondition** | The user has a user session (a zone administrator too) |
| **Main flow** | 1. In the user menu, selects "PQRS".<br>2. Chooses the type (Petición, Queja, Reclamo or Sugerencia), writes a subject of at most 100 characters and a message of at most 2000, chooses a related zone or "Ninguna zona", and selects "Enviar PQRS".<br>3. "Mis PQRS" shows it as Nueva.<br>4. The administrator opens "PQRS" ("Gestión de PQRS"), filters by status and selects "Marcar en revisión": it shows as En revisión.<br>5. Selects "Responder", writes the answer and confirms with "Enviar respuesta": the PQRS is Respondida, the answer shows in "Mis PQRS" and an email sends it. |
| **Alternative flow** | The administrator answers a Nueva PQRS directly, without marking it first |
| **Exception flow** | A field is empty, too long or only invisible characters (400); the zone does not exist (404); too many PQRS in an hour (429); the PQRS was already answered (409); the email of the answer could not be sent: nothing is saved, and the administrator can try again |
| **Expected result** | Every PQRS has a status that the user can follow, and an answer that reaches the email of the user. The requests about personal data also have `contacto@parkeaweb.me` (#376) |

## CU-14 Invite zone administrators

| | |
|---|---|
| **Actor** | Zone administrator; administrator; user (the invited person) |
| **User stories** | HU-38 |
| **Goal** | Let a person who works in a parking lot administer it with their own account, without sharing a password |
| **Precondition** | The person invited has a PARKEA account. The zone administrator invites only to the zones it administers |
| **Main flow** | 1. The zone administrator opens its zone in "Mi parqueadero" and, in "Administradores", types the email of the person in "Invitar a otra persona" and selects "Invitar".<br>2. The system answers the same whether or not the email has an account, and emails the invited person.<br>3. The person opens "Mis invitaciones" in the user menu and selects "Aceptar", within 7 days; the invitation shows "Esperando aprobación".<br>4. The administrator opens "Solicitudes", tab "Unirse a una zona", and selects "Aprobar".<br>5. The person becomes an administrator of the zone (and a zone administrator, if it was a user), and the change log saves every step. |
| **Alternative flow** | The administrator invites from "Gestión de zonas" ("Administradores" of a zone): the acceptance of the person is enough, with no approval.<br>The person selects "Rechazar", or the administrator rejects the accepted invitation: nobody joins the zone.<br>The administrator removes an administrator from a zone in "Administradores" of "Gestión de zonas" ("Quitar administrador"); with no zones left, the person keeps the role and "Mi parqueadero" says so |
| **Exception flow** | The email is the one of the account that invites (400); too many invitations in an hour (429); the 7 days passed (409), or the invitation was already answered or reviewed (409); when approving, the account was deactivated or became an administrator (409) |
| **Expected result** | Each person administers the zone with their own account, after the invitation was accepted and, when a zone administrator invited, approved by the administrator |

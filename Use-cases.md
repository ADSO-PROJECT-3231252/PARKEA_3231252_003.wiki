# Use cases

The 9 use cases of PARKEA group the user stories by what each actor wants to do. They come from the [test plan](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing), where every test case is derived from one of them.

![Use case diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/10-use-cases.svg)

## Actors

| Actor | Description |
|---|---|
| Visitor | A person without a session. Can see the public home page and the list and map of zones, sign up and sign in |
| User | A citizen with an account. Manages their profile and vehicles, reserves, pays, cancels and checks their history |
| Administrator | Manages zones and user accounts and follows the administrative dashboard |
| System (scheduled jobs) | Background jobs of the API: they expire the reservations not paid within 15 minutes and finish the ones whose time has ended |

## Summary

| Use case | Actor | User stories |
|---|---|---|
| [CU-01 Register](#cu-01-register) | Visitor | HU-01, HU-30 |
| [CU-02 Sign in and sign out](#cu-02-sign-in-and-sign-out) | User, administrator | HU-05, HU-06, HU-07, HU-24, HU-30 |
| [CU-03 Explore zones (list and map)](#cu-03-explore-zones-list-and-map) | Visitor, user | HU-02, HU-03, HU-09, HU-25, HU-29, HU-31 |
| [CU-04 Manage the profile](#cu-04-manage-the-profile) | User | HU-08 |
| [CU-05 Manage vehicles](#cu-05-manage-vehicles) | User | HU-10, HU-11, HU-12, HU-13, HU-31 |
| [CU-06 Reserve a spot and view the history](#cu-06-reserve-a-spot-and-view-the-history) | User, system | HU-14, HU-15, HU-18, HU-26, HU-27, HU-28, HU-29, HU-31 |
| [CU-07 Pay or cancel a reservation](#cu-07-pay-or-cancel-a-reservation) | User, system | HU-16, HU-17, HU-26 |
| [CU-08 Manage zones](#cu-08-manage-zones) | Administrator | HU-04, HU-19, HU-20, HU-21, HU-29, HU-31 |
| [CU-09 Manage users and view the dashboard](#cu-09-manage-users-and-view-the-dashboard) | Administrator | HU-22, HU-23, HU-31 |

The status of each story is on the [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories) page. HU-16, HU-18, HU-27 and HU-28 were finished in Sprint 2 and HU-29 and HU-30 in Sprint 3, so every step below is already in the application. The steps of HU-31 (vehicle types per zone, pull requests #418 and #420) and of the terms and the personal data policy (#376, pull requests #447 and #448) were merged in Sprint 4 and reach the published site with its deploy.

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
| **Actor** | User, administrator |
| **User stories** | HU-05, HU-06, HU-07, HU-24, HU-30 |
| **Goal** | Enter the system according to the role, recover the password and leave safely |
| **Precondition** | The account exists, is active and has confirmed its email |
| **Main flow** | 1. Opens "Iniciar sesión" (or the administrator sign-in).<br>2. Enters email and password.<br>3. The system validates the credentials and issues a JWT valid for 1 hour.<br>4. If the account has not accepted the current version of the terms and the personal data policy, for example an account created before them, the system shows them with "Aceptar" and "Cerrar sesión" before anything else; the actor checks the box (with `TI`, both) and selects "Aceptar" (#376).<br>5. The system shows the home page of the role.<br>6. Selecting "Cerrar sesión" returns to the public home page. |
| **Alternative flow** | Forgot the password: asks for the link, receives it by email and sets a new password |
| **Exception flow** | Wrong credentials (401), deactivated account (403), an account that has not confirmed its email (403, HU-30: the system offers "Reenviar correo"), an account without the administrator role on the administrator sign-in (403), or too many failed attempts or recovery requests (429, see the attempt limits in the [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#attempt-limits)). Until the account accepts the terms, the API answers 403 to everything except reading the profile and accepting them (#376) |
| **Expected result** | The user only reaches the options of their role, and after signing out no protected route is reachable |

## CU-03 Explore zones (list and map)

| | |
|---|---|
| **Actor** | Visitor, user |
| **User stories** | HU-02, HU-03, HU-09, HU-25, HU-29, HU-31 |
| **Goal** | Learn about the service and check the available zones before reserving |
| **Precondition** | There are registered zones |
| **Main flow** | 1. Opens the PARKEA home page.<br>2. Selects "Ver zonas disponibles".<br>3. The system shows the active zones with their address, their hours of today ("Abierta 24 horas", "Hoy: 6:00 a. m. – 8:00 p. m." or "Cerrada hoy · Abre mañana a las 6:00 a. m.") and, for each vehicle type they accept, the free spots and the hourly rate.<br>4. The actor can filter the zones by vehicle type (Todos, Carro, Moto, Bicicleta, Motocarro, Vehículo pesado) and switch to the map view, which keeps the filter. |
| **Alternative flow** | A signed-in user sees their own home page, with shortcuts to reservations, zones and history |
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
| **Main flow** | 1. Selects a zone and "Reservar".<br>2. Chooses the vehicle (the ones of a type the zone does not accept are shown disabled, with the reason), the date and the entry and exit time, inside the hours of the zone that day, which the screen shows for the whole week. The rate and the free spots follow the type of the vehicle.<br>3. The system checks the rules, assigns a free physical spot of the type of the vehicle, at the rate of that type, and creates the reservation as Pending.<br>4. The system shows the confirmation with the spot and its type ("Cupo 3 · Moto"), the total and a 15-minute countdown.<br>5. The reservation appears in "Mis reservas". |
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
| **User stories** | HU-04, HU-19, HU-20, HU-21, HU-29, HU-31 |
| **Goal** | Create, edit, activate and deactivate the parking zones |
| **Precondition** | The administrator has a session |
| **Main flow** | 1. From the administrator home page, opens "Gestión de zonas".<br>2. Selects "Crear zona" and fills in name, address and coordinates, chooses the hours ("Abierta 24 horas", or a custom schedule with the days the zone opens and the opening and closing time of each one), and marks the vehicle types the zone accepts (Carro, Moto, Bicicleta, Motocarro, Vehículo pesado), with the spots and the hourly rate of each one.<br>3. The system creates the active zone and the numbered physical spots of each type.<br>4. The administrator can edit, activate or deactivate it from the list, which shows the types of each zone. |
| **Alternative flow** | When deactivating a zone with pending or active reservations, the system warns that those reservations stay valid.<br>Turning off a vehicle type of a zone (HU-31): the system says how many reservations of that type are still open; they stay valid, but the type takes no new reservations. The last type of a zone cannot be turned off: the zone is deactivated instead.<br>Changing the hours of a zone (HU-29): the new hours apply to new reservations and extensions; the reservations already made keep their times |
| **Exception flow** | A repeated name, no choice of hours or no open day, a day that opens less than 30 minutes, no vehicle type, an invalid number of spots of a type (or more than 500 in all), invalid coordinates or a location outside Colombia, an hourly rate that is not greater than 0 or has more than 2 decimals, or fewer spots of a type than the ones in use |
| **Expected result** | The zones show their real spots and rates for each vehicle type, and only the active ones are offered to the public |

## CU-09 Manage users and view the dashboard

| | |
|---|---|
| **Actor** | Administrator |
| **User stories** | HU-22, HU-23, HU-31 |
| **Goal** | Monitor the use of the system and manage the roles and status of the accounts |
| **Precondition** | The administrator has a session |
| **Main flow** | 1. Opens the dashboard and checks the metrics, occupancy by zone and by vehicle type, payments and alerts (one for each vehicle type of a zone with no spot free).<br>2. Opens "Usuarios", searches and filters.<br>3. Changes the role or the status of an account and confirms in the dialog.<br>4. The system applies the change and records it in the log. |
| **Alternative flow** | Opens the details of a change in "Cambios recientes" |
| **Exception flow** | Trying to change their own account, changing the primary administrator, leaving the system without an administrator, or changing the role of an account or deactivating it while it has a pending or active reservation or a balance to pay (#348) |
| **Expected result** | Permissions change at once and every change is recorded |

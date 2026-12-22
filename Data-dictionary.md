# Data dictionary

This page describes every table of the PARKEA database: its columns, keys, relationships and the rules the API applies on top of them.

It was checked column by column against a database built from scratch with the 37 migrations (up to HU-31) and the 3 seeders of the branch `isaza_backend_hu31` (pull request #418) on November 24, 2026, reading MySQL's own `information_schema`, so it matches what `npm run db:migrate` creates. The columns and the check of the terms (#376) were checked the same way on December 3, 2026, with the 38 migrations of the branch `backend`, and the columns, checks and types of #428 (bicycles and motocarros, pull request #458) on December 4, 2026, with its 40 migrations. The 41st migration, `20261205100000-write-vehicle-brands-as-the-list` (#429), only writes the brands already saved as the list writes them, so the tables did not change: on December 6, 2026, `SHOW CREATE TABLE` of the 12 tables of a database built with the 41 migrations of `develop` was the same as `database/schema.sql`. The dates of #391 (`created_at`, `cancelled_at` and `finished_at` of `reservations`, `refunded_at` of `payments`, and `created_at` and `updated_at` of `zones`) were checked the same way on December 11, 2026, with a database built with the 42 migrations up to `20261210200000-add-dates-to-reservations-payments-and-zones`, and `SHOW CREATE TABLE` of its 12 tables was the same as `database/schema.sql`. The role, the table and the columns of the zone administrator (HU-32, #480) were checked the same way on December 11, 2026, with the 45 migrations of the branch `backend`, and the three tables of the parking requests and the phone of a zone (HU-33, #483) the same day, with its 47 migrations. The two tables of the photos (HU-35, #489) were checked the same way on December 13, 2026, with the 48 migrations of the branch `isaza_backend_photos`. On December 16, 2026, the columns, keys, indexes and check of `pqrs` (HU-37, #492) were checked with `SHOW CREATE TABLE` on MySQL 8.4.13 after applying all 50 migrations of `julian_backend` through `20261215100000-create-pqrs`. On December 19, 2026, the table `zone_admin_invitations` and the new actions of `admin_action_logs` (HU-38, #494) were checked with `SHOW CREATE TABLE` on MySQL 8.0.46, with the 53 migrations of `julian_backend`, through `20261219100100-add-invitation-actions-to-admin-action-logs`. On December 21, 2026 (#557), every column of this page, with its type, null and default, and its 40 relationships, its indexes and its 34 checks, were compared with `information_schema` of a database built from scratch with the 53 migrations of `main` at `v0.5` (commit `dbfaf0b`) on MySQL 8.0.46, and they are the same. The entity-relationship diagram is on the [Diagrams](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams#5-entity-relationship-model) page.

## General rules

- The database is created and changed only through the Sequelize migrations in `backend/src/migrations`. `database/schema.sql` is a readable copy of the same design; it is not run.
- 22 tables, all InnoDB with the `utf8mb4` character set. Sequelize also creates `SequelizeMeta`, where it records the migrations already applied.
- Neither `config.js` nor the migrations set a collation, so the tables take the default collation of the database. With `npm run db:create` on a MySQL 8 server with its default settings, that is `utf8mb4_0900_ai_ci`. Text comparisons ignore upper and lower case.
- Every primary key is a UUID stored as `CHAR(36) BINARY` (collation `utf8mb4_bin`), and so is every foreign key. The API generates it (Sequelize `UUIDV4`); the database does not.
- Dates are `DATETIME` values written in UTC (the Sequelize default time zone, `+00:00`). The dates with a default (`reservations.created_at` and the two of `zones`, #391, `zone_admins.created_at`, HU-32, the two of `zone_requests`, HU-33, the ones of `zone_photos` and `zone_request_photos`, HU-35, the two of `zone_reviews`, HU-36, the two of `pqrs`, HU-37, and `zone_admin_invitations.created_at`, HU-38) take `UTC_TIMESTAMP()` (with millisecond precision for `pqrs.created_at`) and not `CURRENT_TIMESTAMP`, which is the time of the MySQL session, so a row written by hand from a client in Colombia is not 5 hours off.
- Only `zones` (#391), `zone_requests` (HU-33), `zone_photos` (HU-35), `zone_reviews` (HU-36) and `pqrs` (HU-37) have an `updated_at` column. `created_at` exists only in the tables that need it.
- Nothing is deleted to keep the history: vehicles use a soft delete (`deleted_at`), while zones and user accounts are deactivated (`is_active`). The only rows the API deletes are the ones of `zone_admins` of an account that stops being zone administrator (HU-32), or that the super admin removes from one zone (HU-38), where the change log keeps each zone it left, the photo of a request once it is answered (HU-35), an account that never verified its email when a sign-up takes its document after its links expired (HU-30), with its links and its acceptances of the terms (unless it is in the change log: then it only loses its document), and the acceptances of the terms of an account whose email a sign-up takes (#488). A removed photo of a zone keeps its row, without the photo.
- "API rule" means a rule applied by the API before writing. Several columns are wider in the database, but the API is stricter. Since #372, the columns the API always requires are also `NOT NULL` in the database, and the rules of the rate, the payments and the opening hours are also CHECK constraints (see Checks). Since #376, so is the rule that the version of the terms always has its date.

## Tables and models

| Table | Sequelize model | Holds |
|---|---|---|
| [roles](#roles) | `Rol` | The three roles: administrator, zone administrator and user |
| [users](#users) | `Usuario` | User and administrator accounts |
| [vehicles](#vehicles) | `Vehiculo` | The vehicles of each user |
| [zones](#zones) | `Zona` | Parking zones |
| [zone_schedules](#zone_schedules) | `ZoneSchedule` | The opening hours of each day, for the zones that are not open 24 hours |
| [zone_vehicle_types](#zone_vehicle_types) | `ZoneVehicleType` | The vehicle types each zone accepts, with their spots and rates (HU-31) |
| [parking_spots](#parking_spots) | `ParkingSpot` | The numbered physical spots of each zone, each of one vehicle type |
| [reservations](#reservations) | `Reserva` | Reservations of a spot for a vehicle and a time range |
| [payments](#payments) | `Pago` | The simulated payments of a reservation: the initial one, extensions and the balance of an open stay |
| [password_reset_tokens](#password_reset_tokens) | `PasswordResetToken` | Password recovery links |
| [email_verification_tokens](#email_verification_tokens) | `EmailVerificationToken` | Links of the email that confirms a new account |
| [zone_admins](#zone_admins) | `ZoneAdmin` | The administrators of each zone (HU-32) |
| [admin_action_logs](#admin_action_logs) | `AdminActionLog` | Changes made by administrators: roles, status, requests, administrators of a zone, photos, reviews and invitations |
| [zone_requests](#zone_requests) | `ZoneRequest` | The requests to register a parking lot, and their answer (HU-33) |
| [zone_request_vehicle_types](#zone_request_vehicle_types) | `ZoneRequestVehicleType` | The vehicle types of each request, with their spots and rates (HU-33) |
| [zone_request_schedules](#zone_request_schedules) | `ZoneRequestSchedule` | The opening hours of each request that is not open 24 hours (HU-33) |
| [zone_photos](#zone_photos) | `ZonePhoto` | The photo of each zone, with its small version and its version number (HU-35) |
| [zone_request_photos](#zone_request_photos) | `ZoneRequestPhoto` | The photo a request carries while it is `Pending` (HU-35) |
| [zone_reviews](#zone_reviews) | `ZoneReview` | Reviews of finished reservations, zone administrator replies and moderation information (HU-36) |
| [pqrs](#pqrs) | `Pqrs` | Private petitions, complaints, claims and suggestions and the answer of the super administrator (HU-37, #492) |
| [terms_acceptances](#terms_acceptances) | `TermsAcceptance` | Every version of the terms that each account accepted, as the proof of its authorization (#488) |
| [zone_admin_invitations](#zone_admin_invitations) | `ZoneAdminInvitation` | The invitations to administer a zone, and their answer (HU-38, #494) |

## roles

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Role id |
| `name` | ENUM('admin','user','zone_admin') | No | | Unique | Role name. `zone_admin` (HU-32) is a user who also manages their own zones; the migration `20261211100000-add-zone-admin-role` inserts it |

## users

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Account id |
| `full_name` | VARCHAR(100) | No | | | Full name. API rule: required, at most 70 characters |
| `email` | VARCHAR(150) | No | | Unique | Sign-in email. API rule: valid format, at most 100 characters |
| `password` | VARCHAR(255) | No | | | bcrypt hash of the password (10 salt rounds), never the password itself. API rule: 8 to 20 characters with an uppercase letter, a number and a special character |
| `phone` | VARCHAR(20) | Yes | NULL | | Phone number. API rule: required on sign-up, exactly 10 digits |
| `role_id` | CHAR(36) | No | | FK → `roles.id` | Role of the account |
| `created_at` | DATETIME | No | | | Sign-up date |
| `document_type` | ENUM('CC','TI','CE','PASSPORT') | No | | | Identity document type. API rule: required on sign-up |
| `document_number` | VARCHAR(20) | Yes | NULL | Unique | Identity document number. API rule: required, letters and numbers only, at most 15 characters. NULL only for an account that was never verified, is in the admin log and lost its document to a new sign-up (HU-30) |
| `is_active` | TINYINT(1) | No | 1 | | 0 when an administrator deactivated the account. A deactivated account cannot sign in, and its open session ends on its next request |
| `is_primary_admin` | TINYINT(1) | No | 0 | | 1 only for the administrator created by the seeders. Nobody can change its role or deactivate it |
| `email_verified_at` | DATETIME | Yes | NULL | | NULL until the user opens the link of the verification email, or sets a new password with a recovery link (HU-30). An account that is not verified cannot sign in. The accounts created before HU-30 and the administrator of the seeders are verified |
| `password_version` | INT | No | 0 | | Goes up on every password change; a session token issued with an older version stops working (#199) |
| `terms_version` | VARCHAR(20) | Yes | NULL | | Version of the terms and the personal data policy (Ley 1581 de 2012) that the account accepted, for example `1.0` (#376). NULL until it accepts them: the accounts created before #376 and the administrator of the seeders accept them the next time they use the app. While it is not the current version (`TERMS_VERSION` in `backend/src/constants/terms.js`), every request with a session answers 403 `TERMS_NOT_ACCEPTED`, except reading the profile and accepting the terms. This column keeps the last version accepted; every version stays in [terms_acceptances](#terms_acceptances) (#488) |
| `terms_accepted_at` | DATETIME | Yes | NULL | | When the account accepted that version: at sign-up, or with `POST /users/me/terms`. Accepting the same version again keeps the date of the first time. The check `users_terms_version_with_date` keeps it together with `terms_version`: both NULL or both with a value |
| `guardian_consent_at` | DATETIME | Yes | NULL | | Only for an account with `TI`: when the person declared that their mother, father or legal representative heard them and authorized the processing of their data (Ley 1581, article 7; Decreto 1377 de 2013, article 12), saved with the same date as the terms. NULL for every other account. When the person turns 18 and the team changes the document to `CC` (see [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment#personal-data-requests)), it stays as proof of the authorization given while they were a minor, and so does the acceptance as a minor in [terms_acceptances](#terms_acceptances) (#488) |

Email and document cannot be edited after sign-up; the profile screen only changes the name, the phone and the password.

## vehicles

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Vehicle id |
| `plate` | VARCHAR(20) | Yes | NULL | | License plate, stored without spaces, hyphens or periods and in uppercase. API rule: `ABC123` for cars and trucks, `ABC12D` or `ABC12` (old plates, #427) for motorcycles, `123ABC` for motocarros (#428). It cannot be edited. NULL only for a bicycle, which has no plate, and never NULL for the other types (check `vehicles_plate_unless_bicycle`, #428) |
| `frame_serial` | VARCHAR(30) | Yes | NULL | | Optional serial number of the frame of a bicycle (#428), stored without spaces and in uppercase, with its hyphens. NULL for every other type (check `vehicles_frame_serial_only_bicycle`). API rule: letters, numbers and hyphens, with at least one letter or number |
| `brand` | VARCHAR(50) | No | | | Brand. API rule (#429): one name of the list of its vehicle type (`backend/src/constants/vehicleBrands.js`, `GET /vehicles/brands?type=`), written as the list writes it. It cannot be edited. The database does not check the list, so a vehicle saved before #429 keeps its brand (see below) |
| `model` | VARCHAR(50) | No | | | Model. API rule: required, at most 50 characters |
| `color` | VARCHAR(30) | No | | | Color. API rule: required, at most 30 characters |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Owner |
| `vehicle_type` | ENUM('car','motorcycle','bicycle','tricycle','truck') | No | 'car' | | Vehicle type. `bicycle` and `tricycle` (motocarro) came with #428; `truck` is shown as "Vehículo pesado". It cannot be edited (#429) |
| `visual_description` | VARCHAR(255) | Yes | NULL | | Details that help identify the vehicle. Optional, except for a bicycle, where the API requires it (#428) |
| `is_default` | TINYINT(1) | No | 0 | | 1 for the vehicle preselected when reserving. The API keeps one per user: the first vehicle becomes the default, and deleting the default passes it to the newest remaining vehicle |
| `deleted_at` | DATETIME | Yes | NULL | | Soft delete: the date the user deleted the vehicle. Deleted vehicles disappear from the user's list but keep showing in the reservation history |
| `created_at` | DATETIME | No | | | Registration date |
| `plate_active` | VARCHAR(20) | Yes | | Unique | Generated column (`STORED`): `IF(deleted_at IS NULL, plate, NULL)`. Its unique index makes a plate unique among the vehicles that are not deleted, so the plate of a deleted vehicle can be registered again |
| `frame_serial_active` | VARCHAR(30) | Yes | | Unique | Generated column (`STORED`): `IF(deleted_at IS NULL, frame_serial, NULL)` (#428). Like `plate_active`, its unique index makes the serial of a frame unique among the vehicles that are not deleted, so the serial of a deleted bicycle can be registered again. A repeated one answers 409 `FRAME_SERIAL_ALREADY_REGISTERED` |

The migration `20261203100100-allow-vehicles-without-plate-and-add-frame-serial` (#428) made `plate` nullable and added `frame_serial`, `frame_serial_active` and its two checks. Its `up` counts first the vehicles that would break a check, and its `down` refuses while a vehicle has no plate or has a serial (deleted ones too). Both change nothing when they refuse, and can run again after stopping halfway.

The migration `20261205100000-write-vehicle-brands-as-the-list` (#429) changes data only. A saved brand that is a name of the list of its type written in another way (other capitals, accents, spaces, hyphens or periods) gets the spelling of the list: "MERCEDES BENZ" of a car becomes "Mercedes-Benz". Deleted vehicles are written too, so their history shows the same name. An alias ("VW") or a misspelling stays as it was. Running it again changes nothing, and its `down` changes nothing either, because the old spellings are not kept.

## zones

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Zone id |
| `name` | VARCHAR(100) | No | | Unique | Zone name, without two that differ only in capitals or accents. API rule: required, at most 100 characters. The API checks it on create and edit, and the unique index `zones_name_unique` (#304) stops two admins who save the same name at the same time |
| `address` | VARCHAR(255) | No | | | Address. API rule: required, at most 255 characters |
| `latitude` | DECIMAL(10,7) | No | | | Latitude. API rule: required, from -90 to 90 and inside Colombia, from -4.3 to 13.5 (#232) |
| `longitude` | DECIMAL(10,7) | No | | | Longitude. API rule: required, from -180 to 180 and inside Colombia, from -82 to -66.8 (#232) |
| `contact_phone` | VARCHAR(20) | Yes | NULL | | Public phone of the parking lot (HU-33): copied from its request when it is approved, and set or changed with `POST /zones` (the super admin) and `PUT /zones/:id` (the super admin and the zone admin). NULL without one. Check `zones_contact_phone_format`: 10 digits starting with 3 |
| `is_active` | TINYINT(1) | No | 1 | | 0 when the zone is deactivated: it disappears from the public list and accepts no new reservations, but existing reservations stay valid |
| `open_24h` | TINYINT(1) | No | 1 | | 1 when the zone is open 24 hours every day; 0 when its hours are in `zone_schedules` (HU-29). The zones created before HU-29 are open 24 hours |
| `created_at` | DATETIME | Yes | `UTC_TIMESTAMP()` | | When the zone was created, in UTC (#391). NULL for the zones created before #391, because that date is not known. The API does not send it |
| `updated_at` | DATETIME | Yes | `UTC_TIMESTAMP()` | | When the zone was last changed, in UTC (#391): Sequelize writes it on every change the API makes. NULL for the zones created before #391 until their next change. The API does not send it |

A zone has no capacity or rate of its own since HU-31: they are the ones of its vehicle types, in `zone_vehicle_types`. The migration `20261124100200-remove-zone-total-slots-and-hourly-rate` dropped the columns `total_slots` and `hourly_rate` and the check `zones_hourly_rate_positive`. Its `down` adds them again, with the spots of the types each zone accepts and the rate of its first type (car, motorcycle, truck).

The free spots of a zone are not stored (#373). The migration `20261122100200-remove-zone-available-slots` dropped the column `available_slots`, because a spot is taken only for the hours of its reservations (see the status flow below), so the free spots depend on the hours. The API calculates them from the reservations and still sends `availableSlots`: the spots free for the shortest stay, the next 30 minutes, with the 10 minutes kept between two stays. So a reservation that is in progress, starts in the next 40 minutes or ended less than 10 minutes ago takes its spot (see [API reference](API-reference#zones)). The `down` of that migration adds the column again and fills it from the reservations. It stops with an error, changing nothing, if a spot has more than one `Pending` or `Active` reservation, because the stored counter cannot keep that.

## zone_schedules

The hours of a zone that is not open 24 hours (HU-29): one row for each day the zone opens, in Colombia time. A day without a row is a closed day. New hours apply to new reservations and extensions; the reservations that already exist keep their times.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Row id |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone |
| `day_of_week` | TINYINT | No | | | Day, from 1 (Monday) to 7 (Sunday). Unique together with `zone_id`: one row per day |
| `opens_at` | TIME | No | | | Opening time, from 00:00 and without seconds |
| `closes_at` | TIME | No | | | Closing time, until 23:59, without seconds and at least 30 minutes after `opens_at`. The hours never cross midnight |

The rules of the hours are also checks of the database (see Checks).

## zone_vehicle_types

The vehicle types a zone accepts (HU-31): one row for each type, with its own spots and its own hourly rate. The zone has no spots or rate of its own: the API adds up the types that are turned on.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Row id |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone |
| `vehicle_type` | ENUM('car','motorcycle','bicycle','tricycle','truck') | No | | | Type (`bicycle` and `tricycle` since #428). Unique together with `zone_id`: one row per type |
| `total_slots` | INT | No | | | Spots of the type. From 1 to 500 (check `zone_vehicle_types_total_slots_range`). API rule: the types a zone accepts have at most 500 spots together. A type turned off keeps its spots, and they do not count (AC-02) |
| `hourly_rate` | DECIMAL(10,2) | No | | | Price per hour of the type, in Colombian pesos. Greater than 0 (check `zone_vehicle_types_hourly_rate_positive`). API rule: also at most 2 decimals (#198, #316) |
| `is_accepting` | TINYINT(1) | No | 1 | | 0 when the type is turned off: it takes no new reservations, and keeps its spots, its rate and the reservations it already has. The API never deletes a row: a type left out when a zone is edited is turned off |

The migration `20261124100000-create-zone-vehicle-types` created the table and gave every zone that existed the car type, with its capacity and its rate (AC-15). Its `down` refuses, changing nothing, while a zone has another type.

## parking_spots

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Spot id |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone of the spot |
| `vehicle_type` | ENUM('car','motorcycle','bicycle','tricycle','truck') | No | | FK, with `zone_id`, → `zone_vehicle_types` | Type of the spot (HU-31; `bicycle` and `tricycle` since #428). A reservation gets a spot of the type of its vehicle. The spot belongs to a type of its zone (foreign key `parking_spots_zone_vehicle_type_fk`) |
| `spot_number` | INT | No | | Unique with `zone_id` and `vehicle_type` | Number shown to the user, from 1 up in each type: cars 1 to 30 and motorcycles 1 to 12 are different spots (HU-31). Numbers are never repeated inside a type of a zone |
| `status` | ENUM('Available','Disabled') | No | 'Available' | | Only says whether the spot can be reserved. `Disabled` when the zone capacity was reduced; raising the capacity again enables these spots first. Until #373 it also had `Occupied`: the migration `20261122100100-make-spot-status-only-enabled-or-disabled` set those spots back to `Available`, because whether a spot is taken comes from its reservations |

Creating a zone creates the spots of each of its types, numbered from 1 in each type. The migration `20261124100100-add-vehicle-type-to-parking-spots` made every spot that existed a car spot, with the same number.

The migration `20261203100000-add-bicycle-and-tricycle-vehicle-types` (#428) added `bicycle` and `tricycle` to the three `vehicle_type` columns (`vehicles`, `zone_vehicle_types` and `parking_spots`), in the order of the screens. MySQL does not change a column that is in a foreign key (errors 1832 and 1833), so it drops `parking_spots_zone_vehicle_type_fk`, changes the three columns and adds it back as it was. Every row keeps its type. Its `down` refuses while any row of the three tables uses a new type, deleted vehicles too. `vehicle_type` has no default: MySQL still gives an `ENUM NOT NULL` column its first value (`car`) when an `INSERT` written by hand leaves it out, but the model always requires the type, and the foreign key refuses a car spot in a zone without cars.

## reservations

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Reservation id |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Who reserved |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone |
| `vehicle_id` | CHAR(36) | No | | FK → `vehicles.id` | Vehicle |
| `start_time` | DATETIME | No | | | Start. API rule: in the future and at most 48 hours ahead |
| `end_time` | DATETIME | No | | | End. API rule: the stay lasts from 30 minutes to 24 hours. An open stay keeps a provisional end, `start_time` + 24 hours, until it ends; then it gets the real exit time. Extending a stay (HU-28) moves it later, never more than 24 hours after the start |
| `spot_number` | INT | No | | | Number of the assigned spot, copied from `parking_spots` so the history always shows it. The API sends the type of the spot with it (`spotVehicleType`, HU-31), read from `parking_spots` |
| `status` | ENUM('Pending','Active','Finished','Cancelled','Expired') | No | 'Pending' | | See the status flow below |
| `hold_expires_at` | DATETIME | Yes | NULL | | Payment deadline: 15 minutes after the reservation is created. Set back to NULL when it is paid |
| `applied_hourly_rate` | DECIMAL(10,2) | No | | | Hourly rate of the type of the vehicle in the zone when the reservation was created (HU-31), so a later price change does not affect it. No default: a reservation saved without it fails instead of charging nothing (#372) |
| `parking_spot_id` | CHAR(36) | Yes | NULL | FK → `parking_spots.id` | The physical spot. Nullable because the column was added by a later migration (`20260808163328`), so older reservations have no spot id. The API sets it on every new reservation. A `Pending` or `Active` reservation that has not ended needs it since #373: the migration `20261122100100-make-spot-status-only-enabled-or-disabled` stops with an error if one has none, because the hours of its spot could not be known |
| `open_ended` | TINYINT(1) | No | 0 | | 1 for an open stay, booked without an exit time (HU-27), or a reservation switched to one (HU-28). Because `end_time` of an open stay is provisional, this flag is what tells it apart. Added by `20261103080100-add-open-ended-to-reservations` |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When the reservation was made, in UTC (#391); `createdAt` in the API. The reservations made before #391 got one: `hold_expires_at` minus its 15 minutes for one that was never paid, which is exact; the date of its initial payment for a paid one (paying clears `hold_expires_at`), at most 15 minutes later; and `start_time` for one with neither, which the API never writes |
| `cancelled_at` | DATETIME | Yes | NULL | | When the user cancelled it, in UTC (#391); `cancelledAt` in the API. NULL until then, and for the cancellations made before #391, whose moment is not known |
| `finished_at` | DATETIME | Yes | NULL | | When it became `Finished`, in UTC (#391); `finishedAt` in the API: the moment the user finished an open stay, or the run of the finalization job, at most a minute after the exit time. NULL until then. The reservations that had already finished before #391 got their `end_time` |

Reservation status flow:

| Status | Meaning | Changes to |
|---|---|---|
| `Pending` | Created and not paid yet. It holds its spot for its hours while its 15 minutes to pay last (#373) | `Active` when paid, `Cancelled` when the user cancels it while its 15 minutes to pay last (even after its start time, #316), `Expired` when the 15 minutes pass. From that moment it can no longer be paid or cancelled, even before the job marks it (#347) |
| `Active` | Paid. It holds its spot for its hours | `Finished` when its end time passes or, for an open stay, when the user finishes it or 24 hours pass; `Cancelled` when the user cancels it before its start time (its payments become `Refunded`) |
| `Finished` | Its end time passed, or the open stay ended | Final. An open stay can still have a `Pending` balance to pay |
| `Cancelled` | Cancelled by the user | Final |
| `Expired` | Not paid in 15 minutes | Final |

The changes to `Expired` and `Finished` are made by the two background jobs of the API, which run every 60 seconds, except an open stay finished by the user (`PATCH /api/reservations/:id/finish`). A spot is taken only for the hours of the reservations that hold it, with 10 minutes between two reservations of the same spot; a `Finished` stay keeps the 10 minutes after its exit time too (#373). So a change to a final status only changes the status of the reservation: from then its hours are free, and no spot or counter changes.

## payments

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Payment id |
| `reservation_id` | CHAR(36) | No | | FK → `reservations.id` | Reservation paid. A reservation can have several payments, but only one initial payment (see `initial_reservation_id`) |
| `amount` | DECIMAL(10,2) | No | | | Initial: hours of the reservation × `applied_hourly_rate`, or one hour for an open stay. Extension: every started hour of the added time × the rate. Balance: what an open stay still owed when it ended. Rounded to 2 decimals. Never negative (check `payments_amount_not_negative`, SRS 3.5) |
| `payment_status` | ENUM('Pending','Paid','Cancelled','Refunded') | No | 'Pending' | | Initial and extension payments are created as `Paid`. A balance is created as `Pending` and becomes `Paid` when the user pays it. Cancelling a reservation before its start changes its initial and extension payments to `Refunded` (simulated, no money moves). No code saves `Cancelled`: it stays in the ENUM because the SRS lists it, and the admin panel does not show it (#377) |
| `payment_method` | ENUM('card','pse') | Yes | NULL | | Card or PSE bank transfer |
| `card_last_four` | VARCHAR(4) | Yes | NULL | | Only the last 4 digits of the card. The full card number is never sent to the API |
| `paid_at` | DATETIME | Yes | NULL | | Payment date |
| `refunded_at` | DATETIME | Yes | NULL | | When the cancellation of its reservation refunded it, in UTC: the same moment as `cancelled_at` of the reservation (#391). NULL until then, and for the refunds made before #391. The API does not send it yet |
| `created_at` | DATETIME | No | | | Creation date |
| `type` | ENUM('initial','extension','balance') | No | 'initial' | | `initial`: the payment that confirms the reservation. `extension`: a later exit time paid while the stay was active (HU-28). `balance`: what an open stay owed when it ended (HU-27). Added by `20261103080000-add-type-to-payments`, which made the payments that already existed `initial` |
| `initial_reservation_id` | CHAR(36) | Yes | | Unique | Generated column (`STORED`): `IF(type = 'initial', RTRIM(reservation_id), NULL)`. Its unique index allows one initial payment per reservation and any number of extensions and balances, the same pattern as `plate_active` on vehicles |

Until Sprint 2 a reservation had at most one payment. HU-27 and HU-28 added the extensions and the balance, so the unique index on `reservation_id` was replaced by the one on `initial_reservation_id`, and `reservation_id` keeps a plain index for its foreign key.

## password_reset_tokens

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Token id |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Account that asked for the recovery |
| `token_hash` | VARCHAR(255) | No | | Index | SHA-256 hash of the token sent in the email link. The token itself is never stored. Opening a link looks it up in its index (#372) |
| `expires_at` | DATETIME | No | | | 1 hour after the request |
| `used_at` | DATETIME | Yes | NULL | | Date the token was used. A used token is rejected, so each link works once |
| `created_at` | DATETIME | No | | | Request date |

## email_verification_tokens

The links of the email that confirms a new account (HU-30).

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Token id |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Account to confirm |
| `token_hash` | VARCHAR(64) | No | | Unique | SHA-256 hash of the token sent in the email link. The token itself is never stored; opening a link looks the hash up in its unique index |
| `expires_at` | DATETIME | No | | | 24 hours after the link was sent |
| `used_at` | DATETIME | Yes | NULL | | Date the link was used. A new link marks the previous ones as used, so only the newest one works, and a new password set with a recovery link marks them as used too |
| `created_at` | DATETIME | No | | | Date the link was sent |

## zone_admins

The administrators of each zone (HU-32). A zone can have several, and a zone without rows belongs to the platform: only the super admin manages it. The API reads these rows on every request of a zone administrator. A row comes from an approved request (HU-33) or an accepted invitation (HU-38), and only the super admin removes one, from one zone or from all with "Cambiar rol".

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Row id |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone they manage |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Account of the zone administrator |
| `added_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Super admin who approved the request or the invitation, or whose invitation they accepted (HU-38). NULL for the rows of the seeders, and when that account is deleted |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | | Date they became administrator of the zone, in UTC |

## admin_action_logs

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Log entry id |
| `admin_id` | CHAR(36) | No | | FK → `users.id` | Account that made the change: an administrator, or the invited account that accepted or rejected an invitation (HU-38) |
| `target_user_id` | CHAR(36) | Yes | | FK → `users.id` | Account that was changed. NULL in an action that points only to a zone (HU-32) |
| `target_zone_id` | CHAR(36) | Yes | | FK → `zones.id` | Zone of the change, for the actions of a zone (HU-32), and the zone created by an approved request (HU-33) |
| `action` | ENUM('role_changed','status_changed','request_approved','request_rejected','zone_admin_added','zone_admin_removed','zone_photo_removed','review_hidden','zone_admin_invited','zone_admin_invitation_accepted','zone_admin_invitation_rejected','zone_admin_invitation_approved') | No | | | Kind of change. Six come with HU-32 and HU-33, and the last four with HU-38 (migration `20261219100100-add-invitation-actions-to-admin-action-logs`, which refuses to go down while a row uses them) |
| `details` | VARCHAR(255) | No | | | Description, for example `Role changed from "user" to "admin"` |
| `created_at` | DATETIME | No | | Index | Date of the change. Indexed for the list of latest changes (`GET /api/admin/users/logs` sorts by this column) |

## zone_requests

A request to register a parking lot (HU-33). It has the data of a zone; approving it creates the zone in one transaction, and the request keeps the answer. The API deletes none: a person whose request was rejected sends a new one.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Request id |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Account that sent it, a user or a zone admin |
| `pending_user_id` | CHAR(36) | Yes | | Unique | Generated by MySQL (`VIRTUAL`): `user_id` while the request is `Pending`, NULL after. Its unique index keeps one `Pending` request per account, also when two are sent at the same moment. The API never writes it |
| `name` | VARCHAR(100) | No | | | Name of the parking lot. API rule: the one of `zones.name`, not the name of a zone, and without a word that is not allowed (#281). The name of a zone is checked again when it is approved |
| `address` | VARCHAR(255) | No | | | Address. API rule: the one of `zones.address` |
| `latitude` | DECIMAL(10,7) | No | | | Latitude. API rule: the one of `zones.latitude` |
| `longitude` | DECIMAL(10,7) | No | | | Longitude. API rule: the one of `zones.longitude` |
| `open_24h` | TINYINT(1) | No | | | 1 when it opens 24 hours; 0 when its hours are in `zone_request_schedules` |
| `contact_phone` | VARCHAR(20) | Yes | NULL | | Phone of the parking lot. Check `zone_requests_contact_phone_format`: 10 digits starting with 3 |
| `nit` | VARCHAR(20) | Yes | NULL | | NIT or RUT. API rule: 5 to 15 digits and a right check digit (DIAN), kept as `900123456-8` |
| `description` | VARCHAR(500) | No | | | What the parking lot is like. API rule: required, at most 500 characters without the spaces around, and without a word that is not allowed (#281) |
| `status` | ENUM('Pending','Approved','Rejected') | No | `Pending` | Index | State of the request. Check `zone_requests_status_fields` |
| `rejection_reason` | VARCHAR(500) | Yes | NULL | | Reason of a rejection, sent by email. Check `zone_requests_rejection_reason_length`: 20 to 500 characters |
| `reviewed_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Super admin who answered it. NULL while it waits, and when that account is deleted |
| `reviewed_at` | DATETIME | Yes | NULL | | When it was answered, in UTC |
| `zone_id` | CHAR(36) | Yes | NULL | FK → `zones.id` | Zone created when it was approved |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | Index | When it was sent, in UTC |
| `updated_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When it last changed, in UTC: Sequelize writes it |

## zone_request_vehicle_types

The vehicle types of a request (HU-33), like `zone_vehicle_types`. Approving the request copies them to the zone, with its spots.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Row id |
| `request_id` | CHAR(36) | No | | FK → `zone_requests.id` | Request |
| `vehicle_type` | ENUM('car','motorcycle','bicycle','tricycle','truck') | No | | | Vehicle type, at most once per request |
| `total_slots` | INT | No | | | Spots of the type. Check: 1 to 500. API rule: all the types together, at most 500 |
| `hourly_rate` | DECIMAL(10,2) | No | | | Rate per hour. Check: greater than 0 |

## zone_request_schedules

The opening hours of a request that is not open 24 hours (HU-33), like `zone_schedules`, with the same checks. Approving the request copies them to the zone.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Row id |
| `request_id` | CHAR(36) | No | | FK → `zone_requests.id` | Request |
| `day_of_week` | TINYINT | No | | | Day, from 1 (Monday) to 7 (Sunday), at most once per request |
| `opens_at` | TIME | No | | | Opening time, without seconds |
| `closes_at` | TIME | No | | | Closing time, at least 30 minutes after the opening |

The migrations `20261211200000-create-zone-requests` and `20261211200100-add-contact-phone-to-zones` add only what is missing, so they can run again after stopping halfway. Their `down` refuses while a request exists, or while a zone has a phone, and then changes nothing.

## zone_photos

The photo of a zone (HU-35), in the database and not on the disk of the App Service, which a deploy can empty. One row per zone at most. A removed photo keeps its row with `photo`, `thumbnail` and `content_type` in NULL, so `version` keeps counting: the address of each photo carries its version (`?v=`), and the address of an old photo never comes back.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `zone_id` | CHAR(36) | No | | PK, FK → `zones.id` | Zone of the photo |
| `photo` | MEDIUMBLOB | Yes | NULL | | The photo, JPEG or WebP, of at most 1280 px. Check `zone_photos_photo_size`: 1 byte to 400 KB (409 600 bytes). NULL after a removal |
| `thumbnail` | BLOB | Yes | NULL | | The small version for the lists. Check `zone_photos_thumbnail_size`: 1 byte to 40 KB (40 960 bytes) |
| `content_type` | ENUM('image/jpeg','image/webp') | Yes | NULL | | The type of the two files, found by the API in their first bytes. Check `zone_photos_all_or_nothing`: the three columns have a value, or the three are NULL |
| `version` | INT | No | | | 1 for the first photo, and one more on every upload and every removal. Check `zone_photos_version_positive`: at least 1 |
| `updated_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Account that uploaded or removed it last: the zone admin, the super admin who removed it, or the account of the request that brought it. NULL when that account is deleted |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When the zone got its first photo, in UTC |
| `updated_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When it last changed, in UTC: Sequelize writes it |

## zone_request_photos

The photo a request carries (HU-35), with its small version, with the rules of `zone_photos`. It is kept only while the request is `Pending`: approving moves it to `zone_photos`, as the version 1 of the new zone, and rejecting removes it.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `request_id` | CHAR(36) | No | | PK, FK → `zone_requests.id` | Request |
| `photo` | MEDIUMBLOB | No | | | The photo. Check `zone_request_photos_photo_size`: 1 byte to 400 KB |
| `thumbnail` | BLOB | No | | | The small version. Check `zone_request_photos_thumbnail_size`: 1 byte to 40 KB |
| `content_type` | ENUM('image/jpeg','image/webp') | No | | | The type of the two files |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When the request was sent with it, in UTC |

The migration `20261213200000-create-zone-photos` adds only what is missing, so it can run again after stopping halfway. Its `down` refuses while a row exists in either table, also the row of a removed photo, which keeps its version, and then changes nothing.

## zone_reviews

HU-36 (#490): users can publish one review per finished reservation. A zone administrator can reply once. The super administrator can hide a review, excluding it from public lists and rating statistics while keeping its history.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | Review identifier |
| `reservation_id` | CHAR(36) | No | | FK → `reservations.id`, Unique | Finished reservation. Only one review per reservation |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Author of the review |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Reviewed parking zone |
| `rating` | TINYINT | No | | CHECK | Integer rating from 1 to 5 |
| `comment` | VARCHAR(500) | Yes | NULL | | Optional comment. Empty or invisible-only text is stored as NULL |
| `owner_reply` | VARCHAR(500) | Yes | NULL | | Reply from a zone administrator. Only one reply is allowed |
| `replied_at` | DATETIME | Yes | NULL | | UTC date and time of the administrator reply |
| `is_hidden` | TINYINT(1) | No | 0 | | Whether the review is hidden from public lists and rating statistics |
| `hidden_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Super administrator who hid the review |
| `hidden_at` | DATETIME | Yes | NULL | | UTC date and time of moderation |
| `created_at` | DATETIME | No | UTC_TIMESTAMP() | | Date and time the review was created |
| `updated_at` | DATETIME | No | UTC_TIMESTAMP() | | Date and time of the last update |

API rules:

- Only the owner of a finished reservation can publish a review.
- A zone administrator cannot review a zone they manage.
- Comments and replies accept up to 500 characters after trimming and pass the offensive word filter (#281).
- An empty or invisible-only reply is rejected.
- Hidden reviews still count towards the one-review-per-reservation restriction.
- Hiding a review records a `review_hidden` action in `admin_action_logs` in the same transaction.

## pqrs

HU-37 (#492): the private requests of the users and the answer of the super admin.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | UUID assigned by Sequelize |
| `user_id` | CHAR(36) | No | | FK | Account that submitted the request |
| `type` | ENUM('Petition','Complaint','Claim','Suggestion') | No | | | Kind of request |
| `subject` | VARCHAR(100) | No | | | Subject |
| `message` | VARCHAR(2000) | No | | | Submitted message |
| `zone_id` | CHAR(36) | Yes | NULL | FK | Optional parking zone |
| `status` | ENUM('New','InReview','Answered') | No | New | | Workflow state |
| `answer` | VARCHAR(2000) | Yes | NULL | | Response sent to the user |
| `answered_by` | CHAR(36) | Yes | NULL | FK | Administrator who answered, if their account still exists |
| `answered_at` | DATETIME | Yes | NULL | | Time of the answer in UTC |
| `created_at` | DATETIME(3) | No | `UTC_TIMESTAMP(3)` | | Submission time in UTC, to the millisecond |
| `updated_at` | DATETIME | No | `UTC_TIMESTAMP()` | | Last update by the API |

API rules:

- The subject, message and answer must each contain visible text. Whitespace, invisible formatting characters and the blank braille character do not count as visible content. The API strips control characters except tabs and line breaks, then trims the text.
- The subject allows 100 Unicode code points. The message and answer allow 2,000 each. The limits apply after cleaning the text.
- Each request starts as `New`. The super admin may mark it `InReview` or answer it directly from `New`. Answering from either state sets it to `Answered`. A request can receive only one answer.

## terms_acceptances

#488: every version of the terms and the personal data policy that each account accepted, as the proof of its authorization (Ley 1581 de 2012, article 17 b; Decreto 1377 de 2013, article 8). `users` keeps the last one, which the gate of the terms reads (#376); this table keeps all of them. A row never changes, so the table has no `created_at` or `updated_at`.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | UUID assigned by Sequelize |
| `user_id` | CHAR(36) | No | | FK → `users.id` | Account that accepted |
| `terms_version` | VARCHAR(20) | No | | | Version accepted, for example `2.0` |
| `accepted_at` | DATETIME | No | | | When it was accepted: the same date that `users.terms_accepted_at` got |
| `guardian_consent_at` | DATETIME | Yes | NULL | | Only for an account with `TI`: the declaration of the legal representative, at the same moment as the acceptance (check `terms_acceptances_guardian_with_acceptance`). NULL for every other acceptance |

API rules:

- The sign-up and `POST /users/me/terms` write the row in the same transaction that changes `users`. Accepting locks the account first, so acceptances at the same moment write one row, and accepting a version again writes none.
- If the version in `users` is not in the table yet (saved by the API of `v0.4` while the migration ran), it is copied first, with the date of the declaration only when it is the same moment.
- A sign-up that takes the place of an expired account by its email deletes the acceptances of that account, found first and deleted by their id: they were of another person. An account deleted to free its document (HU-30) takes its rows with it (Cascade).
- The migration `20261218100000-create-terms-acceptances` copied the acceptances that `users` had, one row per account with a version, with the date of the declaration only when it was the same moment as the acceptance: an account that accepted again after turning 18 keeps an older declaration in `users`.

## zone_admin_invitations

HU-38 (#494): the invitations to administer a zone. A zone administrator (for their zones) or the super admin invites a registered account; the account accepts or rejects it within 7 days. The invitation of a zone administrator then waits for the super admin ("Unirse a una zona" in "Solicitudes"). Only invitations to registered accounts are saved: an email without an account leaves no row, and the answer to the inviter is the same either way. The API deletes none: they stay as the history.

| Column | Type | Null | Default | Key | Description |
|---|---|---|---|---|---|
| `id` | CHAR(36) | No | | PK | UUID assigned by Sequelize |
| `zone_id` | CHAR(36) | No | | FK → `zones.id` | Zone of the invitation |
| `invited_user_id` | CHAR(36) | No | | FK → `users.id` | Account invited |
| `open_user_id` | CHAR(36) | Yes | Generated | Unique with `zone_id` | Not written by the API: `invited_user_id` while the invitation is open (`Pending` or `Accepted`), NULL after. With `zone_id`, it keeps one open invitation for each zone and account (VIRTUAL generated column) |
| `invited_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Account that invited. NULL when that account is deleted |
| `requires_approval` | TINYINT(1) | No | | | 1 when a zone administrator invited: the super admin approves it after the acceptance |
| `status` | ENUM('Pending','Accepted','Rejected','Expired','Approved') | No | `Pending` | | See the API rules |
| `expires_at` | DATETIME | No | | | Exactly 7 days after `created_at` (check `zone_admin_invitations_expires_in_7_days`) |
| `responded_at` | DATETIME | Yes | NULL | | When the account accepted or rejected it, in UTC |
| `reviewed_by` | CHAR(36) | Yes | NULL | FK → `users.id` | Super admin who approved or rejected joining the zone. NULL when that account is deleted |
| `reviewed_at` | DATETIME | Yes | NULL | | When the super admin answered, in UTC |
| `created_at` | DATETIME | No | `UTC_TIMESTAMP()` | | When it was sent, in UTC |

API rules:

- `Pending`: sent, waiting for the account. `Accepted`: the account accepted the invitation of a zone administrator and it waits for the super admin; it does not expire. `Approved`: the account administers the zone (it accepted the invitation of the super admin, or the super admin approved it). `Rejected`: the account rejected it, or the super admin did (then with `reviewed_at`). `Expired`: a `Pending` one past `expires_at` that someone tried to answer or replace.
- There is no job for the expiry: a `Pending` invitation past `expires_at` counts as expired when it is read and is left out of the lists. The row says `Expired` only after the transaction that tries to accept or reject it, or that sends a new invitation to the same account.
- The API checks the account (active, role `user` or `zone_admin`, not already an administrator of the zone) before saving, with the two accounts locked in the order of their id (#483, #348). The account can be invited again after its invitation is closed.
- Each invitation, answer and approval goes to `admin_action_logs` (`zone_admin_invited`, `zone_admin_invitation_accepted`, `zone_admin_invitation_rejected`, `zone_admin_invitation_approved`).
- An account that is deleted takes the invitations it received (Cascade); the ones it sent or reviewed stay without that account.

## Relationships

| From | To | Cardinality | On delete | On update |
|---|---|---|---|---|
| `users.role_id` | `roles.id` | Many users, one role | No action | No action |
| `vehicles.user_id` | `users.id` | One user, many vehicles | Cascade | No action |
| `zone_schedules.zone_id` | `zones.id` | One zone, at most one row per day | Cascade | No action |
| `zone_vehicle_types.zone_id` | `zones.id` | One zone, at most one row per type | Cascade | No action |
| `parking_spots.zone_id` | `zones.id` | One zone, many spots | Cascade | No action |
| `parking_spots.zone_id`, `parking_spots.vehicle_type` | `zone_vehicle_types.zone_id`, `zone_vehicle_types.vehicle_type` | One type of a zone, many spots | Cascade | Restrict |
| `reservations.user_id` | `users.id` | One user, many reservations | Restrict | Cascade |
| `reservations.vehicle_id` | `vehicles.id` | One vehicle, many reservations | Restrict | Cascade |
| `reservations.zone_id` | `zones.id` | One zone, many reservations | Restrict | Cascade |
| `reservations.parking_spot_id` | `parking_spots.id` | One spot, many reservations over time | Restrict | No action |
| `payments.reservation_id` | `reservations.id` | One reservation, many payments (at most one initial) | No action | No action |
| `password_reset_tokens.user_id` | `users.id` | One user, many tokens | Cascade | No action |
| `email_verification_tokens.user_id` | `users.id` | One user, many links | Cascade | No action |
| `admin_action_logs.admin_id` | `users.id` | One administrator, many log entries | Restrict | No action |
| `admin_action_logs.target_user_id` | `users.id` | One user, many log entries | Restrict | No action |
| `admin_action_logs.target_zone_id` | `zones.id` | One zone, many log entries | Restrict | No action |
| `zone_admins.zone_id` | `zones.id` | One zone, many administrators | Cascade | No action |
| `zone_admins.user_id` | `users.id` | One account, many zones | Cascade | No action |
| `zone_admins.added_by` | `users.id` | One super admin, many rows | Set null | No action |
| `zone_requests.user_id` | `users.id` | One account, many requests (at most one `Pending`) | Restrict | No action |
| `zone_requests.reviewed_by` | `users.id` | One super admin, many answered requests | Set null | No action |
| `zone_requests.zone_id` | `zones.id` | One zone, at most the request that created it | Restrict | No action |
| `zone_request_vehicle_types.request_id` | `zone_requests.id` | One request, at most one row per type | Cascade | No action |
| `zone_request_schedules.request_id` | `zone_requests.id` | One request, at most one row per day | Cascade | No action |
| `zone_photos.zone_id` | `zones.id` | One zone, at most one photo | Cascade | No action |
| `zone_photos.updated_by` | `users.id` | One account, many photos | Set null | No action |
| `zone_request_photos.request_id` | `zone_requests.id` | One request, at most one photo | Cascade | No action |
| `zone_reviews.reservation_id` | `reservations.id` | One reservation, at most one review | Restrict | No action |
| `zone_reviews.user_id` | `users.id` | One user, many reviews | Restrict | No action |
| `zone_reviews.zone_id` | `zones.id` | One zone, many reviews | Restrict | No action |
| `zone_reviews.hidden_by` | `users.id` | One super administrator, many hidden reviews | Set null | No action |
| `pqrs.user_id` | `users.id` | One user, many requests | Restrict | No action |
| `pqrs.zone_id` | `zones.id` | One optional zone, many requests | Set null | No action |
| `pqrs.answered_by` | `users.id` | One administrator, many answers | Set null | No action |
| `terms_acceptances.user_id` | `users.id` | One account, many acceptances | Cascade | No action |
| `zone_admin_invitations.zone_id` | `zones.id` | One zone, many invitations (at most one open per account) | Cascade | No action |
| `zone_admin_invitations.invited_user_id` | `users.id` | One account, many invitations received | Cascade | No action |
| `zone_admin_invitations.invited_by` | `users.id` | One account, many invitations sent | Set null | No action |
| `zone_admin_invitations.reviewed_by` | `users.id` | One super admin, many reviewed invitations | Set null | No action |

In MySQL, "No action" behaves like "Restrict": a row that is still referenced cannot be deleted. The application deletes only the rows listed in [General rules](#general-rules), so the other cascades only matter if someone deletes data by hand.

The foreign key from a spot to the type of its zone (`parking_spots_zone_vehicle_type_fk`, HU-31) is `ON DELETE CASCADE` since the migration `20261124100150-remove-spots-with-their-zone-type`. Deleting a zone by hand deletes its types and its spots through two cascades, and MySQL does not run them in a fixed order: with `RESTRICT`, MySQL 9.7 refused the `DELETE` of a zone with error 1451. A type whose spots have reservations still cannot be deleted, because `reservations.parking_spot_id` is `RESTRICT`.

## Indexes

| Table | Index | Columns | Unique |
|---|---|---|---|
| roles | `name` | `name` | Yes |
| users | `email` | `email` | Yes |
| users | `users_document_number_unique` | `document_number` | Yes |
| vehicles | `vehicles_plate_active_unique` | `plate_active` | Yes |
| vehicles | `vehicles_frame_serial_active_unique` | `frame_serial_active` | Yes |
| zones | `zones_name_unique` | `name` | Yes |
| zone_schedules | `zone_schedules_zone_day_unique` | `zone_id`, `day_of_week` | Yes |
| zone_vehicle_types | `zone_vehicle_types_zone_type_unique` | `zone_id`, `vehicle_type` | Yes |
| parking_spots | `parking_spots_zone_type_spot_unique` | `zone_id`, `vehicle_type`, `spot_number` | Yes |
| reservations | `reservations_spot_status_times_idx` | `parking_spot_id`, `status`, `start_time`, `end_time` | No |
| reservations | `reservations_status_hold_expires_at_idx` | `status`, `hold_expires_at` | No |
| reservations | `reservations_status_end_time_idx` | `status`, `end_time` | No |
| payments | `payments_reservation_id` | `reservation_id` | No |
| payments | `payments_initial_reservation_unique` | `initial_reservation_id` | Yes |
| password_reset_tokens | `password_reset_tokens_token_hash_idx` | `token_hash` | No |
| email_verification_tokens | `email_verification_tokens_token_hash` | `token_hash` | Yes |
| admin_action_logs | `admin_action_logs_created_at_idx` | `created_at` | No |
| admin_action_logs | `admin_action_logs_target_zone_id` | `target_zone_id` | No |
| zone_admins | `zone_admins_zone_user_unique` | `zone_id`, `user_id` | Yes |
| zone_admins | `zone_admins_user_id` | `user_id` | No |
| zone_requests | `zone_requests_one_pending_per_user` | `pending_user_id` | Yes |
| zone_requests | `zone_requests_user_created` | `user_id`, `created_at` | No |
| zone_requests | `zone_requests_status_created` | `status`, `created_at` | No |
| zone_request_vehicle_types | `zone_request_vehicle_types_request_type_unique` | `request_id`, `vehicle_type` | Yes |
| zone_request_schedules | `zone_request_schedules_request_day_unique` | `request_id`, `day_of_week` | Yes |
| zone_reviews | `zone_reviews_reservation_unique` | `reservation_id` | Yes |
| zone_reviews | `zone_reviews_zone_visible_created` | `zone_id`, `is_hidden`, `created_at` | No |
| pqrs | `pqrs_user_created` | `user_id`, `created_at` | No |
| pqrs | `pqrs_status_created` | `status`, `created_at` | No |
| terms_acceptances | `terms_acceptances_user_accepted` | `user_id`, `accepted_at` | No |
| zone_admin_invitations | `zone_admin_invitations_one_open` | `zone_id`, `open_user_id` | Yes |
| zone_admin_invitations | `zone_admin_invitations_user_status` | `invited_user_id`, `status` | No |
| zone_admin_invitations | `zone_admin_invitations_review` | `requires_approval`, `status`, `responded_at` | No |

Besides these, every primary key and every foreign key column has its own index, except the foreign keys that use an index above that starts with their columns: `parking_spots.zone_id` and the foreign key of the spot to its type use `parking_spots_zone_type_spot_unique` (HU-31), `zone_vehicle_types.zone_id` uses `zone_vehicle_types_zone_type_unique`, `zone_schedules.zone_id` uses `zone_schedules_zone_day_unique`, `zone_admins.zone_id` uses `zone_admins_zone_user_unique` and `zone_admins.user_id` uses `zone_admins_user_id` (HU-32), `zone_requests.user_id` uses `zone_requests_user_created` (the requests of an account, newest first) and the `request_id` of the types and the hours of a request use their unique indexes (HU-33), `terms_acceptances.user_id` uses `terms_acceptances_user_accepted` (the acceptances of an account, oldest first, #488), `zone_admin_invitations.zone_id` uses `zone_admin_invitations_one_open` and `zone_admin_invitations.invited_user_id` uses `zone_admin_invitations_user_status` ("Mis invitaciones", HU-38), and `reservations.parking_spot_id` uses `reservations_spot_status_times_idx` (#373): it starts with that column, so MySQL dropped the separate index when the migration `20261122100000-add-index-reservations-spot-times` added it. That index finds the reservations of a spot by status and time, the question every reservation, extension and list of zones asks.

The two reservation jobs run every minute: one looks for the Pending reservations whose 15 minutes ended (`status`, `hold_expires_at`) and the other for the Active ones whose time ended (`status`, `end_time`). With their indexes (#372), neither reads the whole table.

## Checks

Since #372 the database also refuses these values, even when they are written by SQL without the API. The migration `20261123100000-add-check-constraints` checks the data first and changes nothing if a row breaks a rule.

| Table | Check | Rule |
|---|---|---|
| zone_vehicle_types | `zone_vehicle_types_total_slots_range` | `total_slots` from 1 to 500 (HU-31) |
| zone_vehicle_types | `zone_vehicle_types_hourly_rate_positive` | `hourly_rate > 0` (HU-31). Until HU-31 it was `zones_hourly_rate_positive`, on `zones.hourly_rate` |
| payments | `payments_amount_not_negative` | `amount >= 0` |
| zone_schedules | `zone_schedules_day_of_week_range` | `day_of_week` from 1 (Monday) to 7 (Sunday) |
| zone_schedules | `zone_schedules_open_30_minutes` | `closes_at` at least 30 minutes after `opens_at` |
| zone_schedules | `zone_schedules_times_in_day` | `opens_at` from 00:00 and `closes_at` until 23:59 |
| zone_schedules | `zone_schedules_whole_minutes` | `opens_at` and `closes_at` without seconds |
| users | `users_terms_version_with_date` | `terms_version` and `terms_accepted_at` are both NULL or both have a value (#376) |
| vehicles | `vehicles_plate_unless_bicycle` | `plate` is NULL for a bicycle and not NULL for every other type (#428) |
| vehicles | `vehicles_frame_serial_only_bicycle` | `frame_serial` is NULL unless the vehicle is a bicycle (#428) |
| admin_action_logs | `admin_action_logs_has_target` | `target_user_id` or `target_zone_id` has a value (HU-32) |
| zones | `zones_contact_phone_format` | `contact_phone` is NULL or 10 digits starting with 3 (HU-33) |
| zone_requests | `zone_requests_contact_phone_format` | `contact_phone` is NULL or 10 digits starting with 3 (HU-33) |
| zone_requests | `zone_requests_rejection_reason_length` | `rejection_reason` is NULL or has 20 to 500 characters (HU-33) |
| zone_requests | `zone_requests_status_fields` | `Pending`: no `reviewed_at`, `rejection_reason` or `zone_id`. `Approved`: `reviewed_at` and `zone_id`, no `rejection_reason`. `Rejected`: `reviewed_at` and `rejection_reason`, no `zone_id` (HU-33) |
| zone_request_vehicle_types | `zone_request_vehicle_types_total_slots_range` | `total_slots` from 1 to 500 (HU-33) |
| zone_request_vehicle_types | `zone_request_vehicle_types_hourly_rate_positive` | `hourly_rate > 0` (HU-33) |
| zone_request_schedules | `zone_request_schedules_day_of_week_range` | `day_of_week` from 1 to 7 (HU-33) |
| zone_request_schedules | `zone_request_schedules_open_30_minutes` | `closes_at` at least 30 minutes after `opens_at` (HU-33) |
| zone_request_schedules | `zone_request_schedules_times_in_day` | `opens_at` from 00:00 and `closes_at` until 23:59 (HU-33) |
| zone_request_schedules | `zone_request_schedules_whole_minutes` | `opens_at` and `closes_at` without seconds (HU-33) |
| zone_photos | `zone_photos_all_or_nothing` | `photo`, `thumbnail` and `content_type` all have a value, or all are NULL (HU-35) |
| zone_photos | `zone_photos_photo_size` | `photo` is NULL or has 1 to 409 600 bytes (HU-35) |
| zone_photos | `zone_photos_thumbnail_size` | `thumbnail` is NULL or has 1 to 40 960 bytes (HU-35) |
| zone_photos | `zone_photos_version_positive` | `version >= 1` (HU-35) |
| zone_request_photos | `zone_request_photos_photo_size` | `photo` has 1 to 409 600 bytes (HU-35) |
| zone_request_photos | `zone_request_photos_thumbnail_size` | `thumbnail` has 1 to 40 960 bytes (HU-35) |
| zone_reviews | `zone_reviews_rating_range` | `rating` must be between 1 and 5 (HU-36) |
| zone_reviews | `zone_reviews_reply_fields` | `owner_reply` and `replied_at` must both be NULL or both have a value (HU-36) |
| zone_reviews | `zone_reviews_hidden_fields` | A visible review has no `hidden_at`. A hidden review must have a `hidden_at` value (HU-36) |
| terms_acceptances | `terms_acceptances_guardian_with_acceptance` | `guardian_consent_at` is NULL or the same moment as `accepted_at` (#488) |
| pqrs | `pqrs_status_fields` | New and InReview rows have NULL `answer` and `answered_at`. Answered rows require both. The answering account can later be removed (HU-37) |
| zone_admin_invitations | `zone_admin_invitations_status_fields` | `Pending` and `Expired`: no `responded_at` or `reviewed_at`. `Accepted`: `requires_approval` 1, `responded_at`, no `reviewed_at`. `Approved`: `responded_at`, and `reviewed_at` only when it needed approval. `Rejected`: `responded_at`, and `reviewed_at` only when it needed approval (HU-38) |
| zone_admin_invitations | `zone_admin_invitations_expires_in_7_days` | `expires_at = created_at + INTERVAL 7 DAY` (HU-38) |

The migration `20261202100000-add-terms-acceptance-to-users` (#376) adds the three columns of the terms empty, so its check holds for every account that exists. Its `up` and its `down` look at the table first, so each one can run again after stopping halfway.

## Demo data (seeders)

`npm run db:seed` loads:

| Seeder | Data |
|---|---|
| `20260729041938-demo-roles.js` | The roles `admin` and `user`, and `zone_admin` when its migration did not insert it already (HU-32) |
| `20260804123544-demo-zones.js` | 4 zones in Dosquebradas with their vehicle types and their numbered spots (HU-31, AC-16): Centro (30 car spots at $2,000 per hour and 12 motorcycle spots at $1,000), Parque Olaya (18 car spots at $2,500 and 10 bicycle spots at $500, #428), Av. Simón Bolívar (45 car spots at $1,500 and 6 truck spots at $4,500) and La Popa (24 car spots at $1,800, 8 motorcycle spots at $900, 4 motocarro spots at $1,200 (#428) and 4 truck spots at $5,000) |
| `20260808234824-demo-primary-admin.js` | The primary administrator, with the email and password of `PRIMARY_ADMIN_EMAIL` and `PRIMARY_ADMIN_PASSWORD`. With both empty and `SEED_DEMO_ADMIN=true`, the demo administrator `admin@parkea.com`, only on a database of your computer (see [Getting started](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Getting-started)). It has no terms: it accepts them at its first sign-in (#376) |
| `20261211100000-demo-zone-admin.js` | Only in demo mode (`SEED_DEMO_ADMIN=true`, on a database of your computer): the demo zone administrator `zona@parkea.com`, administrator of the zone Centro, with the same password as the demo administrator. Like it, it accepts the terms at its first sign-in (HU-32). Any other run leaves it out |

Run it only once: a second run fails with `Validation error` because the data already exists.

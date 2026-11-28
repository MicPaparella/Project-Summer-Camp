# Inclusive Summer Camp
### Summer Camp Management System

**Inclusive Summer Camp** is a browser-based management application designed to support the daily organization of a summer camp. It brings participant records, attendance registration, staff coordination and signature collection together in a single web interface.

The application is built with HTML, CSS and native JavaScript modules. It uses Firebase Realtime Database for centralized online data storage when configured, and falls back to browser `localStorage` when Firebase is not configured.

---

## Features

### Dashboard
The dashboard provides an at-a-glance view of the current operational situation, including:
- Total number of registered participants.
- Number of participants marked as present on the current date.
- Number of operators with an entry signature recorded for the current date.
- Current working-day status and the next scheduled working day.

### Participant and attendance management
The attendance section allows authorized users to:
- View the participant list and the operator assigned to each participant.
- Select a date and consult or update attendance for that day.
- Mark a participant as present or absent.
- Record separate entry and exit signatures for participants marked as present.
- Associate an attendance update with the user who performed it and record its timestamp.

### Staff and participant administration
The coordinator's staff-management area supports:
- Creating accounts with a name, surname, username and password.
- Assigning either the `coordinatore` or `operatore` role.
- Viewing the staff list and the number of participants assigned to each operator.
- Adding and removing participants.
- Assigning, changing or clearing the operator associated with a participant.
- Removing operator accounts; participants assigned to a removed operator are left unassigned.

### Operator working-day records
Operators have access to a dedicated section showing the configured working calendar. For each eligible date, they can record separate entry and exit signatures. The interface also displays previously saved signatures and their recorded times.

The implementation allows an operator to complete a signature for a scheduled date that has already passed. The working-time window is presented as an operational guide in the calendar module; it is not a server-enforced security restriction.

### Coordinator signature register
The coordinator can consult a consolidated register of operator signatures for scheduled dates up to the current date. The register distinguishes between:
- Both entry and exit signatures recorded.
- Entry signature recorded but exit signature missing.
- No entry signature recorded.

---

## Digital signature component

The reusable signature pad is implemented in `js/firma.js` with the HTML5 Canvas API and Pointer Events.

It supports:
- Drawing with a mouse or touch-enabled pointer.
- Clearing the canvas.
- Cancelling the operation without saving.
- Confirming the signature.
- Exporting the canvas content as a PNG data URL.

After confirmation, the PNG data URL and a timestamp are saved through the application's data store. The signature image is rendered in the relevant attendance or working-day record when that record is displayed. Existing signatures can be opened again for replacement where the interface allows it.

**Note:** this is an in-app handwritten signature capture feature. It should not be described as a qualified electronic signature or as a legally certified digital-signature service.

---

## Application roles

The application defines two roles:

| Role | Available sections |
|---|---|
| `coordinatore` | Dashboard, attendance, signature register and staff management |
| `operatore` | Dashboard, attendance and personal working-day records |

The role determines the sections displayed and the routes available in the client application.

---

## Technology stack

| Technology | Purpose |
|---|---|
| HTML5 | Application document and interface structure |
| CSS3 | Layout and visual presentation |
| JavaScript ES Modules | Modular client-side application logic |
| Firebase Realtime Database | Online data persistence |
| LocalStorage API | Local fallback persistence |
| SessionStorage API | Current browser-session storage |
| Web Crypto API | SHA-256 password hashing |
| HTML5 Canvas API | Signature drawing and PNG export |
| Pointer Events API | Mouse and touch input |

Firebase's modular JavaScript SDK is loaded from Google's CDN.

---

## Architecture and source organization

The application separates its main responsibilities into JavaScript modules:

| File | Responsibility |
|---|---|
| `js/app.js` | Application startup, login screen, navigation and route access by role |
| `js/auth.js` | Account creation, login, logout, current-user session and default coordinator initialization |
| `js/store.js` | Common asynchronous interface for reading, writing, updating and deleting data |
| `js/firebase-config.js` | Firebase project configuration and detection of an active configuration |
| `js/calendario.js` | Working-day generation, date checks, time-window helper and date formatting |
| `js/firma.js` | Reusable signature-pad interface and PNG data generation |
| `js/pages.js` | Rendering and interactions for the dashboard, attendance, operator records, signature register and staff management |
| `css/style.css` | Application styling |
| `index.html` | Application entry point and module loading |

### Storage abstraction

`js/store.js` exposes the same asynchronous operations regardless of the selected storage backend:

- `leggiTutto(percorso)` — reads data from a path.
- `scrivi(percorso, valore)` — writes data to a path.
- `aggiorna(percorso, valoriParziali)` — updates fields at a path.
- `elimina(percorso)` — removes data at a path.
- `nuovoId(percorso)` — generates a record identifier.

When Firebase is configured, these operations use Firebase Realtime Database. Otherwise, they operate on a JSON structure persisted in browser `localStorage`. This keeps the application pages independent from the underlying storage implementation.

---

## Data organization

The application uses the following main data paths:

```text
utenti/
  {userId}
    username
    passwordHash
    nome
    cognome
    ruolo
    avatar
    creatoIl

ospiti/
  {participantId}
    nome
    cognome
    operatoreAssegnatoId
    creatoIl

presenze/
  {YYYY-MM-DD}/
    {participantId}
      presente
      registratoDa
      orario
      firmaEntrata/
        immagine
        orario
      firmaUscita/
        immagine
        orario

firme/
  {YYYY-MM-DD}/
    {operatorId}
      firmaEntrata/
        immagine
        orario
      firmaUscita/
        immagine
        orario
```

Dates used as data-path keys follow the `YYYY-MM-DD` format. Signature images are stored as PNG data URLs together with their capture timestamps.

---

## Working calendar

The current calendar configuration is defined in `js/calendario.js`:

| Setting | Configured value |
|---|---|
| First date | 31 July 2026 |
| Last date | 31 August 2026 |
| Scheduled weekdays | Monday, Wednesday and Friday |
| Excluded period | 8–16 August 2026, inclusive |
| Reference working-time window | 09:00–12:00 |

The module generates the list of scheduled working dates and provides helpers to identify the current date, check whether a date is scheduled, format dates for display and determine whether the current time falls within the configured time window.

The time-window helper is a client-side convenience, not an authorization or security control.

---

## Setup and configuration

### Requirements
- A modern web browser with JavaScript module support.
- A web server or static hosting environment.
- A Firebase project with Realtime Database, if online shared storage is required.

### Run locally
1. Clone or download this repository.
2. Serve the project directory through a local HTTP server.
3. Open the application through the server URL.

Because the project uses JavaScript ES modules, running it through an HTTP server is recommended rather than opening `index.html` directly using a `file://` URL.

### Configure Firebase
1. Create or select a project in the [Firebase Console](https://console.firebase.google.com/).
2. Register a Web application in the Firebase project.
3. Create a Realtime Database.
4. Open `js/firebase-config.js`.
5. Set the Firebase configuration values for your project.
6. Configure appropriate Realtime Database security rules before using the application with real data.
7. Reload the application.

When a Firebase API key is configured, the data store initializes Firebase Realtime Database. If the configuration is left with its placeholder values, the application uses `localStorage`.

### Local storage mode
Without Firebase configuration, application data is saved in the current browser's `localStorage`. This mode is suitable for local testing and demonstration, but data is not shared between browsers or devices. Clearing browser storage can remove locally stored application data.

---

## Authentication and security considerations

The current implementation provides an application-level login system. Passwords are hashed in the browser with SHA-256 using the Web Crypto API before being written to the selected storage backend. The current session is stored in `sessionStorage`.

On an empty user store, the application creates a default coordinator account and displays its initial credentials on the login screen. Change or replace the default credentials before using the application beyond a controlled demonstration.

The current implementation does **not** use Firebase Authentication, a server-side authentication service or two-factor authentication. Role-based navigation and checks are implemented on the client side; they do not independently protect database records from direct access.

For any deployment involving real users or personal information:
- Configure restrictive Firebase Realtime Database Security Rules.
- Do not rely on client-side role checks as the only access-control mechanism.
- Replace the lightweight authentication approach with a suitable server-backed authentication and authorization solution where required.
- Avoid committing private credentials or operational secrets to the repository.

The Firebase web configuration identifies the project and is not, by itself, a substitute for database security rules.

---

## Current scope

The repository implements the management workflows described above: participant records, attendance, operator accounts and assignments, working-day signatures, a coordinator signature register, and Firebase/local storage selection.

The project should be understood as a browser-based management application. The signature feature captures and displays handwritten signature images; it does not provide a qualified electronic signature, identity verification or a certified document-signing workflow.

---

## Project information

| Attribute | Details |
|---|---|
| Project name | Inclusive Summer Camp |
| Application type | Web-based management application |
| Main domain | Summer camp administration and attendance |
| Architecture | Modular client-side JavaScript |
| Online database | Firebase Realtime Database |
| Local persistence | Browser LocalStorage |
| Interface language | Italian |

---

*Inclusive Summer Camp — Participant attendance, staff coordination and signature record management in one web application.*

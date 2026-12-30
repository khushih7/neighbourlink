# NeighbourLink – Smart Community & Society Management System

A responsive, front-end college project prototype built with HTML5, CSS3 and vanilla JavaScript.

## Run it
1. Download and extract `NeighbourLink.zip`.
2. Open the `neighbourlink` folder.
3. Double-click `index.html` to run in a modern browser.
4. For PWA/service-worker support, run from a local server (recommended):
   - Open the folder in VS Code.
   - Install the **Live Server** extension.
   - Right-click `index.html` → **Open with Live Server**.

## Demo features
- Dashboard cards, activity chart and community snapshot.
- House, resident, complaint, booking, visitor, parcel, maintenance, announcement, volunteer and feedback modules.
- Residents can raise society complaints using a dedicated complaint form (subject, category, flat number, name and required description). New submissions appear in the complaint register with Open status.
- Add records with required-field validation.
- Search and filter table records.
- Update statuses from the row action menu (click the three dots).
- Persistent browser storage using LocalStorage.
- Role-view switcher (Administrator / Resident / Security) for presentation.
- Analytics charts and CSV export.
- Responsive layout and basic PWA manifest/service worker.

## Demo data and limitations
Records are sample data. Dashboard figures are calculated from those records. Usability results come only from test sessions run on this device (Analytics → Start usability test). No login, payments, notifications or cross-device sync. Charts need internet.

## Suggested evaluation study
Ask 5–10 participants to complete:
1. Submit a complaint.
2. Book a facility.
3. Register a visitor.
4. Find an unpaid maintenance record.
Record completion time, success/failure and a 1–5 satisfaction score. Compare against the society's manual process. Label findings as pilot observations and do not present simulated values as measured results.

## Project structure
- `index.html` – application layout
- `styles.css` – theme, components and responsive styling
- `app.js` – data, rendering, forms, LocalStorage, charts and actions
- `manifest.json` / `sw.js` – PWA metadata and basic service worker

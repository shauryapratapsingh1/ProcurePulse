# ProcurePulse

**ProcurePulse** is a student-built, browser-based prototype for viewing agricultural procurement schedules and status updates. It demonstrates a simple information flow between a centre administrator and farmers using fictional sample records.

> **Demo only:** The schedules and centres shown in the app are fictional. ProcurePulse is not connected to procurement centres, government systems, or messaging services. Do not use it to plan a real delivery.

## Features

- Farmer dashboard with a schedule summary and latest update cards
- Search across centre, crop, and update message
- Filters for crop and status
- Centre update form for adding a demo schedule entry
- Browser-local storage for updates created during the demo
- Responsive layout for desktop and mobile screens
- Accessible labels, a skip link, and reduced-motion styling

## Run locally

No build step, package installation, account, API key, or backend is required.

1. Download or clone this repository.
2. Open `index.html` in a current web browser.

For more consistent browser storage behavior, you can serve the folder with Python:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

Select **Centre updates** to add a clearly fictional record. It will appear in the dashboard in the same browser. Storage is local to that browser and origin; it is not shared with other people or devices. Clearing the browser's site data removes saved demo updates.

## Technology

- HTML
- CSS
- Vanilla JavaScript
- Browser `localStorage`

The stylesheet imports DM Sans and Manrope from Google Fonts when online and uses system font fallbacks when those fonts are unavailable.

## Project structure

```text
.
├── index.html
├── styles.css
├── app.js
├── ProcurePulse_BMC.pdf
├── ProcurePulse_Design_Diagrams.pdf
└── docs/
    ├── architecture.svg
    ├── workflow.svg
    ├── BMC_Content.md
    ├── Manual_Demo_Checklist.md
    ├── Milestone2_Form_Answers.md
    ├── Milestone2_Report.md
    └── Video_Script_120s.md
```

The files in `docs/` and the PDFs are supporting project and milestone materials. They include drafts and checklists; review them before reusing any submission-specific content.

## Scope and limitations

- Initial schedules and locations are fictional sample data.
- New entries are stored only in the current browser; there is no server or shared database.
- The confirmation toast is an in-app message. No SMS, WhatsApp, email, or other notification is sent.
- The app does not provide user accounts, location tracking, schedule verification, or a connection to official data.
- No user study, field pilot, partnership, or measured impact is represented by this prototype.

## Background

The project explores the challenge of making procurement schedule information easier to find. It is an educational prototype and is not an official procurement service or an SIH submission.

## License

No license is currently specified. Add a license only when the project owners have agreed on one.


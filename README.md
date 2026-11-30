# CampusConnect — Smart Student Hub

A responsive student productivity dashboard created as a UI/UX design internship capstone. This is a front-end demo built with HTML, CSS, and vanilla JavaScript.

## Features
- Overview dashboard with assignment counts and weekly progress visualization
- Add assignments with subject, due date, and priority
- Mark assignments complete and filter by status
- Calendar-style deadline list
- Study resources and contextual study tips
- Light/dark appearance toggle
- Responsive sidebar navigation for mobile
- LocalStorage persistence (demo data stays in the same browser)

## Run locally
1. Download and unzip the project.
2. Open `index.html` in a current browser, or use VS Code + Live Server.
3. No build tools, package installation, or API keys are required.

## Project structure
- `index.html` — semantic page structure and UI
- `styles.css` — design tokens, responsive layout, components, and themes
- `app.js` — navigation, assignment CRUD interactions, filters, and browser storage
- `docs/PROJECT_REPORT.md` — project overview, design rationale, and testing checklist

## Notes
This is a portfolio-ready prototype. The sample student name, dates, and assignments are demo content. LocalStorage is browser-specific and is not a shared cloud database. For production use, add authentication, a backend database, server-side validation, and real reminder delivery.

## GitHub upload
Create a new GitHub repository, then upload the files in this folder (or push them using Git). Keep `index.html`, `styles.css`, and `app.js` in the repository root so relative links work.

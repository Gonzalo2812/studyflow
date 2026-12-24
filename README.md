# StudyFlow

A lightweight, privacy-friendly study planner built with vanilla HTML, CSS and JavaScript.

## Features
- Create tasks with subject, due date and priority.
- Mark tasks complete, search and filter tasks.
- Track progress with summary cards.
- Use a 25-minute focus timer.
- Export and import JSON backups.
- Switch between light and dark themes.
- Basic installable/offline PWA support.
- Store tasks locally in the browser; no account or backend required.

## Run locally
No build tools or dependencies are required. Open `index.html` in a browser. For service-worker/offline support, serve the folder over localhost or HTTPS, for example `python -m http.server 8000`.

## Privacy
Task data stays in this browser's localStorage and is not uploaded to a server. Clearing browser data may remove tasks; use the export function for backups.

## Contributing
Bug reports, accessibility improvements, translations and focused feature suggestions are welcome. Please test changes before submitting them.

## License
MIT. See `LICENSE`.

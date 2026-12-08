# CampusCare

CampusCare is a web-based **Campus Maintenance Complaint and Tracking System**. Students report maintenance problems on campus and follow each complaint until it is resolved. An administrator reviews complaints and updates their status.

Built with plain HTML, CSS and JavaScript. No installation, server or database is needed.

## Features

- Register a complaint with category, priority, location and description.
- Every complaint gets a unique complaint ID for tracking.
- Students can give a **+1 Same Issue** vote to complaints that are already reported.
- Search, filter and sort complaints.
- Status tracking: Pending, In Progress and Resolved, with an administrator remark.
- 24-hour response window shown on every complaint.
- Passcode-protected administrator console to review and update complaints.

## How to run

Open `index.html` in a web browser.

For the administrator console, open `admin.html` and enter the demo passcode `2468`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `student.html` | Student portal |
| `admin.html` | Administrator console |
| `style.css` | Design |
| `script.js` | Application logic |

## Note

This is a demonstration project. Data is saved in the browser's local storage, so it is not shared between devices, and the administrator passcode is not real security.

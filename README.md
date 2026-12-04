# Daymark

Daymark is a small, responsive to-do list app built with HTML, CSS, and JavaScript. It runs directly in a modern browser and stores tasks in that browser's `localStorage`.

## Run

Open `index.html` in a modern browser. No install, API key, or build step is needed. The first launch seeds a few example tasks; changes stay in that browser profile.

## Features

- Create, edit, complete/reopen, and delete tasks
- Add a due date, priority, and category
- Browse All tasks, Today, Upcoming, and Completed views
- Search by task title and filter by category
- View today's progress and open/completed counts
- Press `N` to open the task form or `/` to focus search outside text fields
- Responsive desktop and mobile layout

## Google AI Studio submission

The generation prompt is in [PROMPT.md](PROMPT.md). Paste it into Google AI Studio to generate or iterate on the app. This implementation is plain HTML/CSS/JavaScript and does not call a generative AI API at runtime.

## Publish to GitHub

Create a new empty repository on GitHub, then run these commands from this folder (replace the URL with your repository URL):

```powershell
git init
git add index.html README.md PROMPT.md screenshots/
git commit -m "Build Daymark task tracker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/daymark-task-tracker.git
git push -u origin main
```

## Screenshots

Desktop and mobile captures of the working app are in [`screenshots/daymark-desktop.png`](screenshots/daymark-desktop.png) and [`screenshots/daymark-mobile.png`](screenshots/daymark-mobile.png).

## Git workflow demonstration

The `feature/keyboard-shortcuts` branch adds the `N` and `/` keyboard shortcuts. It was committed as `Update project`, pushed to GitHub, pulled, and fast-forward merged into `main`.
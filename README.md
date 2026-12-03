# Kinetix

**Train smart. Live strong.**

Kinetix is a lightweight workout planner and personal fitness tracker that runs directly in your browser. Browse guided workouts, build a routine of your own, and follow your weight trend over time—without creating an account.

## Features

- **Workout library:** Explore workouts by muscle group, difficulty, equipment, and duration. Search, sort, and save favorites.
- **Custom workouts:** Create and manage your own workouts in the browser.
- **Rest timer:** Use a workout timer with presets or a custom duration, plus optional sound.
- **Progress tracking:** Log weight entries and view a history chart, current and average weight, change since your previous entry, and a three-entry moving average.
- **Data backups:** Export your saved data as JSON and import it again when needed.
- **Personalized display:** Switch between light and dark themes; the layout adapts to mobile and desktop screens.

## Get started

Kinetix is a static, single-file web app. No installation, build step, or additional dependencies are required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Browse the workout library and log entries in the progress section.

The app also supports deployment as a static site, including through the included GitHub Pages workflow.

## Privacy and saved data

Your workouts, favorites, timer preferences, theme, and weight entries are saved in your browser's local storage. They are not sent to a Kinetix account or server. Data is specific to the browser and device you use; export a backup if you want to move or preserve it. Clearing browser data may remove your saved information.

## Project structure

- `index.html` — the complete application, including its styles and scripts.
- `.github/workflows/static.yml` — GitHub Actions workflow for publishing the static site to GitHub Pages.

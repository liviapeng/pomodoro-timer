# Pomodoro Timer

A beautiful, minimalist Pomodoro timer web application with weather integration and session tracking.

![preview](preview.png)

## Overview

This is a lightweight, single-page Pomodoro timer built with pure HTML, CSS, and JavaScript. No build step, no dependencies, no frameworks—just open and use.

## Features

### Timer Modes
- **Focus Mode**: 25 minutes of concentrated work
- **Short Break**: 5 minutes to recharge
- **Long Break**: 15 minutes for extended rest

### Pomodoro Flow
- Automatic session cycling: Work → Break → Work...
- After every 4 completed focus sessions, a long break is triggered
- Skipping a focus session counts toward the next break calculation

### Controls
| Action | Trigger |
|--------|---------|
| Start/Pause | Click the primary button |
| Reset | Click the reset button (returns to mode's default duration) |
| Skip | Skip current session and move to the next |
| Edit Duration | Double-click the timer display while paused, then edit `MM:SS` and press Enter or click away |

### Statistics
- **Completed Pomodoros**: Total focus sessions completed
- **Total Focus Time**: Cumulative focus minutes (resets on page reload)

### Additional Features
- **Live Date & Time**: Real-time display in the header
- **Weather Widget**: Current conditions for Shanghai, including temperature, weather description, high/low temps, and UV index (powered by wttr.in)
- **Responsive Design**: Works on desktop and mobile devices
- **Progress Visualization**: Animated circular progress indicator
- **Desktop Notifications**: Browser notifications when sessions complete

## Getting Started

### Quick Start
Simply open `index.html` in any modern browser:

```bash
# On macOS
open index.html

# On Windows
start index.html

# On Linux
xdg-open index.html
```

### Running a Local Server (Recommended)

For the weather feature to work properly, serve the files via HTTP (some browsers restrict `fetch` requests from `file://` URLs):

```bash
# Using Python 3
python -m http.server 8080

# Using Node.js (if npx is available)
npx serve .

# Using PHP
php -S localhost:8080
```

Then visit `http://localhost:8080` in your browser.

## Browser Support

Supports all modern browsers including:
- Google Chrome (recommended)
- Microsoft Edge
- Mozilla Firefox
- Apple Safari

Requires support for: `fetch`, CSS `conic-gradient`, `backdrop-filter`, and Notifications API.

## Project Structure

```
tomato/
├── index.html    # Complete application (HTML + CSS + JavaScript)
├── README.md     # This file
└── .git/         # Git repository
```

## Technical Details

### Customization
The timer durations are defined in the `MODES` object within the JavaScript:

```javascript
const MODES = {
    work: { duration: 25 * 60, label: '专注中 · 保持高效', class: 'work' },
    shortBreak: { duration: 5 * 60, label: '休息中 · 放松一下', class: 'break' },
    longBreak: { duration: 15 * 60, label: '长休息 · 放松一下', class: 'break' }
};
```

Modify the `duration` values (in seconds) to change default timer lengths.

### Weather API
Weather data is fetched from [wttr.in](https://github.com/chubin/wttr.in), a free weather service. The city is hardcoded to Shanghai (`Shanghai?format=j1`). To change the location, modify the URL in the `fetchWeather()` function.

## License

This project is open source and available for personal and commercial use.

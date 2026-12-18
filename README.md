# Today — Daily Checklist

A simple checklist for planning each day. Open it in the morning, add your tasks, tick them off.

**Live app:** https://samfeltham601-stack.github.io/daily-checklist/

## Features

- Add tasks with the text box and Enter. The box stays focused so you can add several quickly.
- Tick a task to mark it done. Tick again to undo.
- Edit a task by double-clicking it (or with the pencil button). Delete with the bin button.
- Shows today's date and a progress count, e.g. "3 of 7 done".
- Each day has its own list. A new day starts empty, with a button to carry over yesterday's unfinished tasks if you want them.
- Works offline and can be installed like an app.
- Follows your system light/dark setting. Keyboard accessible.

## Install it

- **iPhone / iPad:** open the live app in Safari, tap Share, then Add to Home Screen.
- **Android:** open it in Chrome, then menu, then Install app.
- **Mac (Safari):** File, then Add to Dock.
- **Mac or Windows (Chrome):** click the install icon in the address bar.

## Your data

Tasks are stored in your own browser (localStorage) on the device you use. Nothing is sent to a server, and there are no accounts. This also means:

- Each device keeps its own separate list. There is no sync.
- Clearing the browser's site data, or deleting the installed app, erases that device's tasks.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript, no dependencies |
| `manifest.webmanifest` | Lets the app be installed (name, icons, colours) |
| `sw.js` | Service worker that caches the app for offline use |
| `icons/` | App icons (192px, 512px, and 180px for iPhone) |

## Changing it

Edit `index.html`, and bump `VERSION` in `sw.js` (for example from `v1` to `v2`) so installed copies pick up the update. GitHub Pages republishes automatically within a minute or two.

To run it locally, serve the folder with any static server (for example `python3 -m http.server`) and open `http://localhost:8000`. Opening `index.html` directly also works, but without offline support.

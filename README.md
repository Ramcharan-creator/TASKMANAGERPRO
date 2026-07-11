# Task Manager Pro

A simple 10-session JavaScript learning project: a Todo/Task Manager app built incrementally to teach core JS concepts (execution context, closures, `this`, event loop, promises/async-await, classes/inheritance, iterators, error handling, debounce/throttle, and ES modules).

## How to run
Because this app uses ES modules (`type="module"`), open it through a local server rather than double-clicking the HTML file:

```bash
# Option 1: Python
python3 -m http.server 8000

# Option 2: Node (npx serve)
npx serve .
```

Then open `http://localhost:8000` in your browser.

## Features
- Add / Edit / Delete tasks
- Mark tasks complete
- Priority (low/medium/high) and due dates
- Search (debounced) and filter (status/priority)
- Local Storage persistence
- JSON import/export
- Dark mode
- Live statistics (total/completed/active)
- Async fetch of sample tasks (`js/data/sample.json`)
- Organized into ES modules and classes

## Folder Structure
See `index.html` and the `js/` folder — matches the structure from the 10-session guide (modules/, classes/, data/).

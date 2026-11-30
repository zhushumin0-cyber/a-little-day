# A Little Day

A standalone interactive story prototype for FasTreat. It takes readers through seven everyday moments and uses their choices to show a reflection on how they navigate the day. The prototype describes the result as a pattern for reflection, not a diagnosis.

## Run locally

Open `index.html` in a modern browser. The page contains its own HTML, CSS, JavaScript, and illustrations. There is no build step or dependency installation. For browser features that require a web origin, serve this directory with `python -m http.server 8000` and visit `http://localhost:8000`.

## Demo behavior

- The supplied configuration leaves the analytics endpoint unset. The page can store an anonymous identifier in browser local storage and queues interaction events in a page-local data layer.
- The privacy and assessment links point to FasTreat. The share controls can use browser sharing, the clipboard, or WhatsApp.
- The bundled illustrations make the single HTML file approximately 31 MB.


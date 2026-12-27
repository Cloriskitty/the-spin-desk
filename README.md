# The Spin Desk

A headline editing game about how omissions can change a reader’s impression. Edit a headline in four steps, undo changes, and compare the result with a fixed source record.

This prototype uses a real case. The edits and illustrated reader responses are simulated. They do not reconstruct a newsroom’s editing history or measure public opinion.

## Run locally

Run `python3 -m http.server 8000 --bind 127.0.0.1 --directory dist` and open http://127.0.0.1:8000/.

The game uses plain HTML, CSS and JavaScript. No build step is required. The Vercel configuration points to `dist/`.

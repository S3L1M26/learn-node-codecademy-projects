# Rock Paper Scissors (Node HTTP Server)

A beginner Node.js web app that serves an HTML page and lets the user play Rock-Paper-Scissors against the server.

This project is from the Codecademy Learn Node.js course and demonstrates building a server without frameworks.

## What This Project Does

- Starts an HTTP server on port `4001`.
- Serves `index.html` on `GET /`.
- Accepts the player move (`rock`, `paper`, or `scissors`) as plain text in `POST /`.
- Randomly chooses the server move, compares outcomes, and responds with a result message.
- Serves `404.html` for unknown routes.

## Files

- `app.js`: Node server logic using the built-in `http` and `fs` modules.
- `index.html`: client UI with buttons and a small script that sends `fetch('/', { method: 'POST', body: option })`.
- `404.html`: fallback page for unsupported routes.

## How To Run

Run commands from the `rock-paper-scissors` folder.

```bash
node app.js
```

Open:

```text
http://localhost:4001/
```

Optional greeting name in query string:

```text
http://localhost:4001/?name=YourName
```

## How Gameplay Works

1. User clicks a button in the browser.
2. Browser sends a POST request with the selected move as the request body.
3. Server reads request chunks, builds the body string, and waits for `end`.
4. Server picks a random move.
5. Server compares moves and returns a plain-text result.
6. Browser displays the returned message on the page.

## What It Teaches (Node.js + Web Basics)

- Creating servers with Node's built-in `http.createServer()`.
- Basic routing with `req.method` and `url.pathname`.
- Parsing URL query params with the `URL` API.
- Streaming HTML files with `fs.createReadStream(...).pipe(res)`.
- Handling POST bodies in raw Node via `data` and `end` events.
- Sending HTTP status codes and content-type headers.
- Frontend-backend communication using the Fetch API.
- Simple game logic and conditional branches.

## Notes

- This implementation trusts incoming POST body values and is intentionally simple for learning.
- The `name` query parameter is used client-side to personalize the heading.
- No external libraries are used; everything is built with core Node.js and browser APIs.

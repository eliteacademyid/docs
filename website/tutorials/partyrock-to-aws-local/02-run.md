# Step 2 — Run

Double-click `index.html` to open it in your browser. Done.

---

## If It Doesn't Work on file://

Some browsers restrict `fetch()` and CORS on the `file://` protocol (the endpoint returns a normal JSON response, not a stream). Use any tiny local server, bound to localhost:

```bash
npx serve .                      # Node
python3 -m http.server 5000 --bind 127.0.0.1   # Python
php -S localhost:5000             # PHP
```

Then open `http://localhost:5000`

---

## Troubleshooting

| Problem | Fix |
|---|---|
| CORS error | API Gateway must answer the OPTIONS preflight and allow your origin (for example `http://localhost:5000`). Ask Kiro: "Add CORS to my REST API for http://localhost:5000" |
| 401/403 Forbidden | Missing or expired sign-in token, or the usage plan quota was hit. Sign in again |
| Network error | Check API URL is correct, backend is deployed |
| Empty response | Open DevTools (F12) → Network tab → read the error |

---

## Making Changes

Edit `index.html` in any text editor → save → refresh browser.

Or ask Kiro: *"Change the theme"* / *"Add a reset button"* / *"Make fonts larger"*

---

## Sharing

| Method | How |
|---|---|
| Send the file | Send the file only if it contains no key or token; recipients must sign in themselves |
| Same WiFi | `npx serve .` → share your IP:port |
| Temporary public | `ngrok http 5000` (anyone with the link can reach your page; keep real authentication on the API) |
| Permanent | The CloudFront URL from the main tutorial |

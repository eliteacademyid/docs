# Step 1 — Generate index.html

You need two values from your deployment:

| Value | Where to find it |
|---|---|
| API URL | GitHub Actions → your deploy run → Print URLs step |
| Auth | Your Cognito sign-in details or authorizer scheme (ask Kiro to add a login form; do not hard-code keys) |

---

## Kiro Prompt

Paste this into Kiro (replace the bracketed parts):

```
Build me a single index.html that calls my deployed API.

APP: [Your App Name]
DESCRIPTION: [What it does]

API ENDPOINTS (API Gateway REST API, ap-southeast-5):
- [Widget 1]: POST [URL_1]
- [Widget 2]: POST [URL_2]
(list each AI widget and its URL from the Print URLs step)

AUTH: [Cognito / authorizer scheme; the page asks the user to sign in and sends the token
 in the Authorization header. Do NOT put API keys or Bearer keys in the file.]

WIDGETS:
- [Input widgets: name, type, placeholder]
- [AI output widgets: name, which inputs they use]

REQUIREMENTS:
1. Single index.html — no build tools, no server needed
2. All CSS and JS inline
3. fetch() with a normal JSON response (the endpoint returns the full answer; no streaming)
4. "Run All" button, loading spinners, error handling
5. Mobile-responsive, dark theme
6. Markdown rendering via marked.js CDN, sanitized with DOMPurify (DOMPurify.sanitize(marked.parse(text)))
7. Copy button on each output
8. Works by double-clicking the file (file:// protocol)

CONSTANT (top of script):
const API_BASE = '[YOUR_API_URL]';
```

Drag your PartyRock screenshots into the same message, then send.

---

## Save the File

Save the generated `index.html` anywhere on your computer (Desktop, Documents, wherever).

That's the only file you need. Do not email or share it if it contains any key or token, and do not commit it to a public repository.

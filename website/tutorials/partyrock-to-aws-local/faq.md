# FAQ

**Do I need Python/Node/anything installed?** No. Just a browser and a text editor.

**Do I need the backend deployed first?** Yes. This tutorial creates a frontend that calls your already-deployed API. Follow the [main tutorial](/tutorials/partyrock-to-aws/tutorial.html) Steps 1–7 first.

**CORS error?** Your API Gateway REST API needs CORS (OPTIONS preflight) for the origin you open the page from. Ask Kiro to add it.

**401/403 Forbidden?** Your sign-in token is missing or expired, or the usage plan quota was reached.

**Can I use this offline?** No — it calls your cloud API. The AI runs on AWS, not your machine.

**How to change the design?** Edit index.html → save → refresh. Or ask Kiro.

**Is it safe to put a key in the HTML?** No. A key in browser code is readable by anyone who gets the file; it is not authentication or cost control. Use real authentication (Cognito or an authorizer), WAF rate limiting (Step 9.3) and an AWS Budget. Never put Bedrock Bearer keys in the file.

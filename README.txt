THATO LIEFO — MODERN PERSONAL PORTFOLIO

Includes responsive HTML pages (Home, About, Services, Contact), local CSS/JavaScript, original image assets, the 2026 CV PDF, and security-header examples for Netlify (_headers) and Apache (.htaccess).

PREVIEW: Extract the ZIP, open the folder in VS Code, then open index.html in a browser (or use VS Code Live Server). Keep the folder structure intact.

SECURITY: This is a static HTML site with no login, database, uploads or server-side form. It does not store contact messages; email uses a mailto link. The site uses a restrictive CSP, no third-party JS, no remote fonts and no inline scripts. Deploy over HTTPS and configure the supplied HTTP security headers at your host. A meta CSP is not a substitute for response headers; HSTS works only as an HTTP header over HTTPS.

If you later add admin accounts, uploads, databases or an API, protect those on the server: Argon2id/bcrypt password hashing, MFA, rate limiting, CSRF protection, input validation, parameterized SQL, secure HttpOnly/SameSite cookies, strict authorization, audit logs, backups and dependency updates. Never put passwords or secrets in HTML/JavaScript.

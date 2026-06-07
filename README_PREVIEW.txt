Lex Polaris static preview build.

Deploy method:
1. Upload this folder/zip directly to Vercel as a static project, or drag it to a static host.
2. Keep vercel.json in the root.

Notes:
- Branding badge/script removed from the static build.
- SPA rewrites added for internal page refreshes.
- Static JSON API fallbacks added so preview pages do not receive HTML from /api routes.
- Backend features such as real admin login, MongoDB, and contact form persistence require the full backend deployment.

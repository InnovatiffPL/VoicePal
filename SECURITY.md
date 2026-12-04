# Security & Testing Notes (V1 Prototype)

*These notes cover security choices and Postman testing for the V1 prototype. They are not a formal security audit or a compliance assessment, and V1 is not meant for real patient or client data.*

## 1. Helmet & Content Security Policy (CSP)

The Express backend serving the Vite/React app uses `helmet` for HTTP security headers.

- **Why CSP is disabled in V1:** Helmet's default Content Security Policy blocked Vite scripts and assets in preview, which produced a blank screen.
- **V1 configuration:**

```js
app.use(helmet({ contentSecurityPolicy: false }));
```

- The other Helmet headers stay enabled. Before production, CSP should be configured with explicit script and asset sources instead of being turned off.

## 2. Rate Limiting

The backend uses `express-rate-limit` and returns `HTTP 429` when a client exceeds the limit.

```js
const limiter = rateLimit({
  windowMs: 10 * 60 * 1000, // 10 minutes
  max: 100, // 100 requests per IP per window
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: "Too many requests, please try again later." },
});
app.use("/api", limiter);
```

- **Scope:** the limiter counts API requests only. Frontend assets were excluded during the December 2026 dependency update, because Vite's development module requests could exceed the allowance during a single page load. The Postman Runner test below was run before this change, with the limiter applied globally.
- **Proxy setting:** the app runs behind Replit's proxy, so it uses `app.set("trust proxy", 1)`. This trusts only the first proxy hop when reading the client IP. An earlier setting (`trust proxy: true` with validation disabled) would have let anyone fake their IP through the `X-Forwarded-For` header and bypass the limit.
- **Postman Runner test (120+ requests):** `429` was returned, but not always exactly after the 100th request.
- **Possible causes (not yet verified):** the default in-memory store counts requests per app instance, so if the hosting runs more than one instance, each keeps its own count; or the client IP is resolved differently across requests.
- **Next check:** log `req.ip` and the `RateLimit-Remaining` header for each request. For production: confirm the proxy hop count on the target hosting and use a shared store (e.g. Redis) when running multiple instances.

## 3. File Upload Validation

- **Size limits:** Multer accepts up to 100 MB (demo and testing value). OpenAI Whisper accepts at most 25 MB per request, so larger files fail with `HTTP 413` in V1.
- **File type:** V1 accepts a file if its declared MIME type is a known audio type or its name ends in .mp3, .wav or .m4a. Both can be spoofed; production should check the real file type (file signature or `ffprobe`).
- **Filename sanitization:** filenames are cleaned on the server before use:

```ts
const sanitize = (filename: string) => filename.replace(/[^a-zA-Z0-9_\.\-]/g, "_");
const safeFileName = sanitize(req.file.originalname);
```

- **Output rendering:** React escapes text by default, so transcripts and model output are not rendered as HTML.
- **Temp files:** the uploaded audio is deleted after processing on both the success and the error path, and the compressed copy, when one is created, is deleted too (checked in code).

## 4. Running ffmpeg Safely

- ffmpeg is called with `execFileSync` and an argument array instead of `execSync` with a command string. Arguments go directly to the program, not through a shell, so a crafted filename cannot inject extra commands.
- This issue and the `trust proxy` issue in section 2 were flagged by the Replit agent's automated code review of its own changes and then fixed.

## 5. CORS (Demo and Testing Only)

- V1 enables `app.use(cors())` for all origins so reviewers, local frontends and Postman can call the API without browser CORS errors.
- **Production:** allow only explicit, trusted frontend origins.

## 6. Access and Stored Data

- **No user authentication in the app:** V1 has no login or API-key check. The published demo is password protected at the hosting level (Replit), and rate limiting (section 2) throttles usage by those who have the password.
- **Removed meeting-retrieval routes (December 2026):** the backend had three API routes the UI never used (`GET /api/meetings`, `GET /api/meetings/:id`, `GET /api/meetings/search/:query`). With no per-user access control, anyone who could reach the app could have listed and searched every stored transcript. I removed them; the only API route left is `POST /api/meetings/process`, and the removed paths now return 404 on the published demo.
- **Retention:** transcripts and results are stored with no automatic deletion, so reviewers are asked not to upload confidential recordings.
- **Production:** user authentication, per-user access control, retention and deletion rules, and a spending cap configured on the AI provider account (see section 8).

## 7. Dependency Scan and Update (December 2026)

- Replit's security scan reported 79 findings across about 30 npm packages (many packages appear several times for separate advisories), most of them in build tooling (Vite, esbuild, Rollup, PostCSS and their dependencies).
- Before updating, I checked that the deployment runs the production build (`npm run build`, then `NODE_ENV=production node dist/index.js`) and that the Vite dev server starts only in development.
- The dependencies were then updated with Replit's AI agent (including Vite 6 and Zod 4, plus targeted overrides for packages pinned by upstream dependencies), and the full flow (upload, transcription, analysis, email draft) was retested on the same 4-minute recording before republishing. A follow-up `npm audit` across all dependencies, including development tooling, reported 0 vulnerabilities.
- Five automated compatibility tests cover the updated packages (database and API schemas, form validation, build tooling, upload limits) and run without calling paid AI APIs.
- The published demo is password protected, and the OpenAI account behind it runs on a small prepaid balance with auto-recharge turned off, so misuse can't generate unbounded costs (at most it can exhaust the balance and pause the demo).

## 8. Required Before Any Production or Healthcare Use

- Real user authentication and role-based access control
- A spending cap on the AI provider account
- Audit logging
- HIPAA/GDPR-ready infrastructure: BAA/DPA with transcription and LLM vendors, encryption in transit and at rest, consent tracking, retention and deletion rules
- Restricted CORS and a configured CSP
- Rate limiting with a shared store, verified behind the production proxy

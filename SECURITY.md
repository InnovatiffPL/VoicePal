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
app.use(limiter);
```

- **Proxy setting:** the app runs behind Replit's proxy, so it uses `app.set("trust proxy", 1)`. This trusts only the first proxy hop when reading the client IP. An earlier setting (`trust proxy: true` with validation disabled) would have let anyone fake their IP through the `X-Forwarded-For` header and bypass the limit.
- **Postman Runner test (120+ requests):** `429` was returned, but not always exactly after the 100th request.
- **Possible causes (not yet verified):** the default in-memory store counts requests per app instance, so if the hosting runs more than one instance, each keeps its own count; or the client IP is resolved differently across requests.
- **Next check:** log `req.ip` and the `RateLimit-Remaining` header for each request. For production: confirm the proxy hop count on the target hosting and use a shared store (e.g. Redis) when running multiple instances.

## 3. File Upload Validation

- **Size limits:** Multer accepts up to 100 MB (demo and testing value). OpenAI Whisper accepts at most 25 MB per request, so larger files fail with `HTTP 413` in V1.
- **File type:** V1 checks the MIME type declared by the client. This can be spoofed; production should check the real file type (file signature or `ffprobe`).
- **Filename sanitization:** filenames are cleaned on the server before use:

```ts
const sanitize = (filename: string) => filename.replace(/[^a-zA-Z0-9_\.\-]/g, "_");
const safeFileName = sanitize(req.file.originalname);
```

- **Output rendering:** React escapes text by default, so transcripts and model output are not rendered as HTML.
- **Temp files:** cleanup after processing should be verified before any production use.

## 4. Running ffmpeg Safely

- ffmpeg is called with `execFileSync` and an argument array instead of `execSync` with a command string. Arguments go directly to the program, not through a shell, so a crafted filename cannot inject extra commands.
- This issue and the `trust proxy` issue in section 2 were flagged by the Replit agent's automated code review of its own changes and then fixed.

## 5. CORS (Demo and Testing Only)

- V1 enables `app.use(cors())` for all origins so reviewers, local frontends and Postman can call the API without browser CORS errors.
- **Production:** allow only explicit, trusted frontend origins.

## 6. API Key Check

- An `x-api-key` header check was tested in Postman: requests without a valid key returned `HTTP 401`. The key is read from environment variables (Replit Secrets), never from source code.
- The public demo is left open so reviewers can try it, so the API key is not a production access control.

```bash
curl -X POST https://your-server.com/api/meetings/process \
  -H "x-api-key: your_api_key_value" \
  -F "audio=@meeting.mp3"
```

## 7. Required Before Any Production or Healthcare Use

- Real user authentication and role-based access control
- Audit logging
- HIPAA/GDPR-ready infrastructure: BAA/DPA with transcription and LLM vendors, encryption in transit and at rest, consent tracking, retention and deletion rules
- Restricted CORS and a configured CSP
- Rate limiting with a shared store, verified behind the production proxy

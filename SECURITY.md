---

# Security & Adversarial Testing Notes (V1 Prototype)

*Note: These notes reflect V1 prototype security testing and Postman experiments - not a formal compliance audit or production healthcare deployment.*

## 1. Helmet & Content Security Policy (CSP)

This app uses `helmet` middleware for HTTP header hardening on an Express backend serving a Vite/React Single Page Application (SPA).

- **Why CSP was disabled in V1:** Helmet's default Content Security Policy blocked Vite/SPA script or asset loading in preview, resulting in a blank screen.
- **Configuration used in V1:**

```js
app.use(helmet({ contentSecurityPolicy: false }));
```

- Other default Helmet protections remain enabled, and CSP should be properly configured with explicit asset/script policies before any production rollout.

## 2. Rate Limiting & Postman Stress Testing

The backend uses express-rate-limit to throttle excessive requests and return HTTP 429.

```js
const limiter = rateLimit({
  windowMs: 10 * 60 * 1000, // 10 minutes
  max: 100, // limit each IP to 100 requests per window
  standardHeaders: true,
  legacyHeaders: false,
  message: { error: "Too many requests, please try again later." },
});
app.use(limiter);
```

- **Postman Runner findings:** During batch testing (120+ iterations), HTTP 429 sometimes took a brief moment or extra requests to trigger consistently due to proxy/header handling on Replit (trust proxy = 1).
- For reliable production enforcement, verify behind the target production reverse proxy and consider a shared/persistent store if scaling across instances.

## 3. File Upload Validation & Filename Sanitization

- **Upload cap & MIME check:** V1 allows uploads up to 100 MB via Multer (for testing/demoing), while OpenAI Whisper enforces a hard 25 MB limit per request.

- **Filename sanitization:** Uploaded filenames are sanitized server-side before use:

```js
const sanitize = (filename: string) => filename.replace(/[^a-zA-Z0-9_\.\-]/g, "_");
const safeFileName = sanitize(req.file.originalname);
```

- Frontend text rendering escapes untrusted strings by default in React, and temp files should always be cleaned up after processing.

## 4. CORS Policy (Testing / Demo Only)

- V1 enables app.use(cors()) broadly so external reviewers, local frontends, and Postman/API calls can test the endpoint without browser CORS errors.
- Production requirement: Restrict CORS to explicit, trusted frontend origins rather than allowing open cross-origin access.

## 5. API Key Authorization Layer

- Protected endpoints can check an x-api-key header and return HTTP 401 if missing or invalid (using environment variables injected by the hosting platform - such as Replit Secrets, rather than committing keys to source control).
- Example curl request:

```js
curl -X POST [https://your-server.com/api/upload](https://your-server.com/api/upload) \
  -H "x-api-key: your_api_key_value" \
  -F "file=@audio.mp3"
```

- For real user accounts or healthcare/enterprise environments, upgrade to full authentication, role-based access control, audit logging, and HIPAA/GDPR-compliant infrastructure.

# VoicePal - AI Meeting Follow-Up Assistant (MVP & V2 Architecture Case Study)

**Author:** Mateusz Gredes  
**Role Focus:** AI Product Builder - Domain Research, Rapid Prototyping, Adversarial Testing & V2 System Spec  
**Live V1 Prototype:** https://voice-pal-ai-coretexcopy.replit.app

---

## 1. Problem Framing & Domain Research
Originally built as a product prototyping case study and later expanded through first-principles product discovery, VoicePal targets small consulting teams (5–12 consultants) advising senior and aged-care facilities (8–15 facilities per firm, 10–15 consultations/week per consultant).

- **Research-backed baseline:** Based on industry studies, questionnaires, and workflow benchmarks for aged-care consulting, post-meeting administration (reviewing notes, extracting decisions, separating consultant vs. client tasks, and drafting follow-up emails) averages **30–35 minutes per consultation** at **$50–$75/hr** billing rates.
- **Modeled business impact (8-person firm, ~380 consultations/month):** ~190 hours/month spent on manual follow-ups (**$9,500–$14,000/month** in administrative overhead), limiting client capacity and delaying geographic expansion.
- **Operational reality:** Consultants split between desktop call systems (e.g., Oracle) and on-site facility visits recorded on mobile phones, causing context-switching, full-audio replays, and reliance on human memory.

---

## 2. V1 Prototype Benchmark & Bottleneck Discovery
To validate the core workflow, I built a working V1 prototype (React/TypeScript, Express, PostgreSQL, OpenAI Whisper, GPT-5) and benchmarked it on a **real 4-minute aged-care consultation recording**:

- **Measured V1 benchmark (4-minute recording):** Automated transcription, task categorization, executive summary, and follow-up email drafting completed in **~90 seconds**, reducing active human review/editing to **~2–3 minutes (~5 minutes total vs. the 30–35 min manual baseline)**.
- **Stress-test discovery (79 MB recording):** Testing a larger recording exposed why the V1 synchronous pipeline breaks on realistic **1–2 hour** consultations, hitting OpenAI Whisper's hard **25 MB** single-request ceiling (`HTTP 413`), synchronous HTTP timeout risks, and temp-file extension handling gaps in `ffmpeg`.

---

## 3. V2 Architecture & Process Map (Target Spec for 1–2 Hour Meetings)
*Note: Section 3 represents an unimplemented engineering handover specification and target design created in Jupyter - not yet benchmarked in production code.*

To support 1–2 hour recordings without payload failures or gateway timeouts, and expand capture modes across virtual calls, in-person mobile recordings, direct in-app recording, and `n8n` file-creation triggers - I designed the V2 architecture below:

![VoicePal Process & Architecture Map](docs/architecture-map.png)

- **Async Job + Progressive UI (Target: `<2s` `jobId` response):** `multer` (up to 100 MB) returns a `jobId` immediately on upload and streams/polls status (`uploading -> transcribing 3/8 -> drafting -> ready`), decoupling upload acknowledgment from background processing.
- **Conditional Fast `ffmpeg` (Target: skip unnecessary re-encoding):** Bypass audio conversion when input is already compact mono `16kHz` (`-ac 1 -ar 16000`) or under threshold; otherwise use fast speech-optimized encoding.
- **Parallel Chunk Worker Pool (Target: zero `413` or unhandled `429` failures):** Split 1–2 hour recordings into 10–15 minute slices (`<25 MB` each) processed concurrently by 3–4 workers with isolated retry and exponential backoff on `429` rate limits.
- **Single-Pass Structured GPT Extraction (Target: single LLM round-trip):** Generate executive summary, key decisions, next steps, prioritized client/consultant task lists, and follow-up email draft in one JSON response rather than chained calls.
- **Production Compliance Boundaries (Required before live healthcare rollout):** Handover checklist specifies HIPAA/GDPR requirements - BAA-covered transcription/LLM endpoints, encrypted storage, recording consent tracking, access controls, and data retention policies.

---

## V1 Prototype Features

- **Audio Upload:** Supports MP3, WAV, and M4A files up to 100 MB via Multer with MIME-type validation and filename sanitization (files `>25 MB` hit Whisper's 25 MB per-request limit in V1).
- **Automated Transcription & Analysis:** Generates meeting transcripts, executive summaries, key decisions, categorized consultant vs. client action items, and follow-up email drafts.
- **Persistent Meeting Records:** Stores meeting metadata, transcripts, and action items in PostgreSQL via Replit's database integration.
- **REST API:** `POST /api/meetings/process` accepts multipart audio uploads and returns structured JSON for frontend or integration clients.

## How V1 Works

1. The user uploads an audio file (MP3, WAV, or M4A) via the web UI or REST API.
2. The backend validates the file type/size, sanitizes the filename, and stores the upload temporarily.
3. OpenAI Whisper transcribes the audio into text, and GPT-5 extracts structured action items, decisions, summary, and an email draft.
4. Results are persisted in PostgreSQL and returned as structured JSON to the UI.

## Using the API (Postman Example)

**Endpoint:**  
`POST /api/meetings/process`

**Request Body:**  
- **Type:** `form-data`
- **Key:** `audio` (`File` - accepts MP3, WAV, M4A up to 100 MB)

**Sample Response:**

```json
{
  "meeting": {
    "id": "string",
    "fileName": "string",
    "fileSize": 1048576,
    "uploadedAt": "2026-01-01T12:00:00.000Z",
    "status": "completed",
    "transcription": "string"
  }
}
```

---

## Security Overview (V1)

- File validation, MIME checks, and filename sanitization are handled on upload.
- Helmet HTTP headers, rate limiting (express-rate-limit), and API-key protection were tested in Postman; open CORS is used during V1 testing/demoing.
![Detailed security notes and Postman test observations live in SECURITY.md](SECURITY.md).

## Known Issues & Limitations (V1)

- **25 MB Whisper Payload Ceiling:** Upload accepts up to 100 MB, while OpenAI Whisper enforces a hard 25 MB limit per request - addressed in the V2 chunking design above.
- **Helmet CSP & Vite SPA Assets:** Default Helmet CSP blocked Vite static assets (causing a blank screen) and was disabled in V1 while keeping other Helmet headers active.
- **Proxy Rate-Limit Behavior:** Under Replit's proxy routing, burst requests in Postman Runner occasionally needed brief warm-up windows before HTTP 429 triggered consistently.

## Infrastructure & Tech Stack (V1 Prototype)

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui

- **Backend:** Node.js, Express, TypeScript, Multer, Helmet, express-rate-limit

- **AI Services:** OpenAI Whisper API (whisper-1), OpenAI GPT-5

- **Database & Hosting:** PostgreSQL (Replit Database integration) hosted at https://voice-pal-ai-coretexcopy.replit.app

---

## Author
### Mateusz Gredes

AI Product Builder · Discovery, Prototyping & Technical Product Specs

Built as a product prototyping and discovery case study. Feedback, questions, and collaboration notes are always welcome.

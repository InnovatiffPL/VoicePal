# VoicePal - AI Meeting Follow-Up Assistant (V1 Prototype & V2 Architecture Case Study)

**Author:** Mateusz Gredes  
**Role Focus:** AI Product Builder - Domain Research, Rapid Prototyping, Edge-Case Testing & V2 System Spec  
**Live V1 Prototype:** https://voice-pal-ai-coretexcopy.replit.app

*Source code is not published. This repository is the case study, test notes and V2 spec; the V1 code was generated with Replit's AI agent, then reviewed, corrected and tested by me.*  
*The demo is password protected; the password is shared with reviewers on request. Please use recordings under 25 MB (V1 limit, see Known Issues) and don't upload confidential recordings: transcripts and results are stored in the demo database. Feedback can be left through the widget in the app.*

## Demo Materials

- **Walkthrough video (Loom):** https://www.loom.com/share/84c4a8001f964c34993fdc2fb205986e
- **Product overview deck (PDF):** [VoicePal-Overview.pdf](docs/VoicePal-Overview.pdf)
- **Main demo input:** a public ~4-minute consultation recording ([source on YouTube](https://www.youtube.com/watch?v=7JaomsjL1EM)). I also tested other audio (see Edge-case tests below).

---

## 1. Problem Framing & Domain Research
Originally built as a product prototyping case study and later expanded through first-principles product discovery, VoicePal targets small consulting teams (5–12 consultants) advising senior and aged-care facilities (8–15 facilities per firm, 10–15 consultations/week per consultant).

- **Research-backed baseline:** Based on published industry studies, business reports, and workflow benchmarks for aged-care consulting (desk research), post-meeting administration (reviewing notes, extracting decisions, separating consultant vs. client tasks, and drafting follow-up emails) averages **30–35 minutes per consultation** at **$50–$75/hr** billing rates. Where sources gave ranges, I averaged them and leaned to the lower bound.
- **Modeled business impact (8-person firm, ~380 consultations/month):** ~190 hours/month spent on manual follow-ups (**~$9,500–$14,250/month** of consultant time at billing rates), limiting client capacity and delaying geographic expansion.
- **Operational reality:** Consultants split between desktop call systems (e.g., Oracle) and on-site facility visits recorded on mobile phones, causing context-switching, full-audio replays, and reliance on human memory.

---

## 2. V1 Prototype Benchmark & Bottleneck Discovery
To validate the core workflow, I built a working V1 prototype with Replit's AI agent (React/TypeScript, Express, PostgreSQL, OpenAI Whisper, GPT-5) and benchmarked it on a **publicly available 4-minute aged-care consultation recording**:

- **Measured V1 benchmark (4-minute recording, repeated runs):** Automated transcription, task categorization, executive summary, and follow-up email drafting completed in **~90 seconds**, with active human review/editing of **~2–3 minutes (~5 minutes total)**. The 30–35 minute baseline refers to full-length consultations, so confirming that review stays this short on full-length meetings is the core hypothesis V2 is built to test.
- **Edge-case tests (non-consultation audio):** I tested V1 with several other recordings, including a song and a business conversation I scripted on an unrelated topic. For the song, the app identified it as music and returned no action items instead of inventing tasks. For the business conversation, it extracted logical action items and drafted a sensible follow-up email. These were a handful of short, mostly self-made recordings, so they show the behavior is not tied to one script but are not a systematic evaluation; a broader set (small talk without decisions, silence, other languages, noisy phone audio) is part of the V2 verification suite. The product is deliberately scoped to senior-care consulting, and the generic behavior is a side effect of the approach, not the goal.
- **Demo-tailored progress feedback:** Whisper doesn't report progress, so I designed the progress bar around the measured demo time: it fills to 90% over ~90 seconds and holds until results arrive.
- **Stress-test discovery (79 MB recording):** Testing a larger recording exposed why the V1 synchronous pipeline breaks on realistic **1–2 hour** consultations: OpenAI Whisper's hard **25 MB** single-request ceiling (`HTTP 413`), synchronous HTTP timeout risks, and temp-file extension handling gaps in `ffmpeg` (uploads were saved without an extension, so the compression step failed). Even with working compression, speech audio at ~32 kbps mono takes ~14 MB per hour, so a 2-hour recording lands around 28 MB, still above the ceiling.

---

## 3. V2 Target Architecture (Spec, Not Implemented)

*This section is an engineering handover spec and target design. It is not implemented or benchmarked yet. The diagram was generated with Python (matplotlib).*

Goal: handle 1–2 hour recordings reliably and quickly, and support more ways of capturing meetings: uploads from call software and phones, direct in-app recording and automatic `n8n` triggers when a new recording file appears.

![VoicePal Process & Architecture Map](docs/architecture-map.png)

- **Async job + progressive UI (target: `jobId` in under 2 s):** an upload, an in-app "Stop" or an `n8n` webhook creates a job immediately; the UI shows live status (`uploading -> transcribing 3/8 -> drafting -> ready`).
- **Conditional ffmpeg:** skip re-encoding when audio is already compact (mono, 16 kHz); otherwise encode fast for speech with an explicit output format.
- **Chunking + parallel workers (target: no `413` and no unhandled `429` errors):** split recordings into 10–15 minute chunks under 25 MB, with a short overlap or silence-based cuts so words are not cut in half; 3–4 workers transcribe in parallel with retries and exponential backoff on `429`. Chunking solves both the size limit for longer recordings and the latency of one long sequential call.
- **One structured GPT call:** summary, key decisions, next steps, prioritized client and consultant tasks and the email draft in a single JSON response instead of chained calls.
- **Compliance boundaries (required before any real healthcare use):** see the handover checklist in [discovery-notes.md](docs/discovery-notes.md).

---

## V1 Prototype Features

- **Upload:** drag and drop or browse for an MP3, WAV or M4A recording (up to 100 MB accepted; recordings over 25 MB fail at transcription in V1, see Known Issues).
- **Transcript:** the full Whisper transcript, copied in one click.
- **Executive summary:** a short summary of the meeting, key decisions and next steps.
- **Action items split by responsibility:** consultant tasks and client tasks in two columns, each with a priority (high, medium, low) and a deadline when one was mentioned.
- **Follow-up email draft:** subject, greeting, meeting recap, action items, next steps and closing, copied in one click to review and send from the user's own mail client. VoicePal does not send email.
- **Meeting records:** each processed meeting (file name, transcript, summary, action items and email draft) is saved in PostgreSQL.
- **Light and dark theme.**

## How V1 Works

1. The user uploads a recording in the browser; the client checks the file type before sending.
2. `POST /api/meetings/process` stores the upload temporarily (Multer) and creates a meeting record.
3. OpenAI Whisper (`whisper-1`) transcribes the audio.
4. A first GPT-5 call (JSON mode) returns consultant and client tasks with priority and deadline, the summary, key decisions and next steps.
5. A second GPT-5 call (JSON mode) drafts the follow-up email from that analysis.
6. Results are saved, the uploaded audio is deleted (also when processing fails), and the full result is returned as JSON.

The UI shows four stages, but the backend runs them in one request: only the transcription bar is time-based (it fills to 90% over about 90 seconds), and the analysis and email stages are shown briefly once the response arrives.

## Using the API (Postman Example)

**Endpoint:**  
`POST /api/meetings/process`

**Request Body:**  
- **Type:** `form-data`
- **Key:** `audio` (`File` - accepts MP3, WAV, M4A up to 100 MB; files above 25 MB fail at transcription in V1)

*The published demo sits behind Replit's password protection, so direct API calls to it (for example from Postman) may be blocked; the example below describes the endpoint itself.*

**Sample Response (trimmed):**

```jsonc
{
  "meeting": {
    "id": "string",
    "fileName": "string",
    "fileSize": 1048576,
    "uploadedAt": "2026-01-01T12:00:00.000Z",
    "status": "completed",
    "transcription": "string"
  },
  "actionItems": [ /* client and consultant tasks with priority and deadline */ ],
  "analysis": { /* summary, key decisions, next steps, tasks */ },
  "emailDraft": {
    "subject": "string",
    "greeting": "string",
    "meetingRecap": "string",
    "actionItemsSection": "string",
    "nextStepsSection": "string",
    "closing": "string",
    "fullEmail": "string"
  }
}
```

---

## Security Overview (V1)

- **Uploads:** a file is accepted if its declared MIME type is a known audio type or its name ends in .mp3, .wav or .m4a; filenames are sanitized on the server.
- **HTTP hardening:** Helmet headers (with CSP disabled, see Known Issues) and rate limiting on API routes; the rate limiter was tested with Postman Runner. CORS is open for demo and testing.
- **Access:** the published demo is password protected at the hosting level; the app itself has no user authentication.
- **Stored data:** unused API routes that would have returned every stored transcript were removed in December 2026; the only API route is the upload endpoint.
- **`ffmpeg`:** runs via `execFileSync` with an argument array (no shell command string), so filenames can't inject commands.
- **Dependencies:** a December 2026 security scan was followed by a dependency update; the follow-up `npm audit` reported 0 vulnerabilities, and five automated compatibility tests cover the updated packages.

Detailed security notes and Postman test observations live in [Security notes](SECURITY.md).

## Known Issues & Limitations (V1)

- **25 MB Whisper Payload Ceiling:** Upload accepts up to 100 MB, while OpenAI Whisper enforces a hard 25 MB limit per request - addressed in the V2 chunking design above. The automatic compression step currently fails because uploads are saved without a file extension.
- **Helmet CSP & Vite SPA Assets:** Default Helmet CSP blocked Vite static assets (causing a blank screen) and was disabled in V1 while keeping other Helmet headers active.
- **Proxy Rate-Limit Behavior:** Under Replit's proxy routing, Postman Runner bursts didn't always hit HTTP 429 exactly at the configured threshold; likely causes and the next check are described in [SECURITY.md](SECURITY.md).
- **No retention or deletion:** transcripts and results stay in the database with no automatic deletion, and users can't delete their own meetings from the UI.
- **Duration not shown:** the Whisper response used in V1 doesn't include the recording length, so the transcript card shows no duration.
- **Prototype Scope:** V1 runs the whole pipeline in one synchronous request and has no healthcare-grade compliance, so it is not meant for real patient or client data.

## Infrastructure & Tech Stack (V1 Prototype)

- **Frontend:** React 18, TypeScript, Vite 6, Tailwind CSS, shadcn/ui (Radix), TanStack Query, wouter
- **Backend:** Node.js 20, Express 4, TypeScript, Multer, Helmet, express-rate-limit, Zod 4
- **AI Services:** OpenAI Whisper API (`whisper-1`), OpenAI GPT-5 (JSON mode, two calls)
- **Database:** PostgreSQL managed by Replit, accessed through Drizzle ORM and the Neon serverless driver
- **Hosting:** Replit Autoscale deployment, password protected: https://voice-pal-ai-coretexcopy.replit.app

---

## Author
### Mateusz Gredes

AI Product Builder · Discovery, Prototyping & Technical Product Specs

Built as a product prototyping and discovery case study. Feedback, questions, and collaboration notes are always welcome.

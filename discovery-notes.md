# VoicePal: Discovery Notes & V2 Handover Spec

**Context:** VoicePal V1 was built with Replit's AI agent (React/TypeScript, Express, Whisper, GPT, PostgreSQL) to validate the workflow quickly. I'm not a production backend developer, so V2 is written as a spec for an engineering team rather than as code. V2 is not implemented.

Testing V1 on a 79 MB recording exposed the limits that shape V2: OpenAI Whisper's 25 MB per-request cap (`HTTP 413`), an ffmpeg compression step that failed because temp files had no extension, and a single synchronous request that is slow on long audio. Even with working compression, 2-hour recordings land around 28 MB, above the cap. The V2 spec below addresses this and adds capture options that remove the manual download-and-upload step, which shortens the time from the end of a meeting to ready output.

---

## 1. Problem Definition & Target Audience

### Problem Statement

Consultants in small firms advising senior and aged-care facilities spend 30–35 minutes after each consultation on follow-up work: replaying recordings, writing summaries, splitting client and consultant tasks and drafting emails, all by hand. For an 8-person firm this adds up to ~190 hours a month. It limits how many clients each consultant can take on, slows down projects, loses detail in notes and pushes leadership toward hiring more consultants, which competes with next quarter's budget priorities, such as expanding to new states.

### Target Audience

- **Primary users:** consultants supporting senior and aged-care facilities across the U.S., working through virtual calls, phone calls and on-site visits.
- **Secondary stakeholders:** practice owners and leadership (margins, avoiding premature hiring, expansion to new states, pricing based on faster and more accurate delivery), and the engineering team that would build, maintain and integrate the app.

---

## 2. Data Basis & Assumptions

The reference firm is a modelled scenario built from published industry data, gathered through desk research (AI-assisted search across industry reports, business surveys and workflow benchmarks for consulting and aged care). Where sources gave ranges, I averaged them and leaned to the lower bound.

| Assumption | Value used |
| --- | --- |
| Team size | 8 consultants (target firms: 5–12) |
| Facilities per firm | 8–15 |
| Consultations per consultant | 10–15 per week; ~11 used in the model |
| Consultations per month (firm) | ~380 |
| Follow-up time per consultation | 30–35 minutes; 30 used in the model |
| Billing rate | $50–75 per hour |
| Meeting length to support | up to 2 hours |

**Resulting estimate:** ~190 hours/month of follow-up work, worth ~$9,500–14,250/month of consultant time at billing rates.

**What V1 measured (real 4-minute aged-care consultation recording, repeated runs):** ~90 seconds of processing; ~2–3 minutes of review in my own runs. These numbers come from a short demo recording and are not yet proof for full-length consultations.

---

## 3. Systemic Boundaries & Constraints

- **Personal and health data:** recordings contain personal data (names, voices, contact details, facility and staff information) and may contain protected health information (PHI) about residents.
  - **HIPAA:** applies if recordings include PHI. A firm handling PHI on behalf of facilities would likely act as their business associate, which requires a BAA and BAA-covered vendors for transcription and LLM processing.
  - **GDPR:** applies if the firm processes data of people in the EU (e.g. EU-based clients, staff or family members). Otherwise U.S. federal and state privacy laws set the rules.
  - **In every case:** recording consent, encryption in transit and at rest, access control, audit logs, retention and deletion rules.
- **Existing tools:** call software with built-in recording saved on managed company PCs, phone recordings during on-site visits, OneNote and optional internal forms for notes, client profiles and project folders.
- **Devices and operations:** a mix of managed PCs and phones; recordings up to 2 hours; long uploads at risk of network or proxy timeouts; the 5-stage project lifecycle (Brief -> Consultancy Work/Meetings -> Monitoring -> Debrief -> Handover) must stay intact.

### Open Questions for Discovery

- Do recordings regularly include resident health information (PHI)?
- What formats and file sizes do the call software and phones actually produce for 1–2 hour meetings?
- Where do recordings land today (local PC, network share, cloud folder, call platform)?
- Are any clients, staff or contacts located in the EU?
- How is recording consent captured and stored today?

---

## 4. First-Principles Process Breakdown & Bottlenecks

### First-Principles Sequence (Meeting & Follow-Up)

1. **Consent & capture:** inform the client about recording and capture the audio (call software or phone).
2. **Context anchoring:** link the conversation to the client profile, project stage and earlier context.
3. **Information extraction:** turn spoken words into structured facts: summary, decisions, client tasks, consultant tasks, next steps.
4. **Artifact creation:** produce the project record and the client follow-up email.
5. **Verification & dispatch:** the consultant checks accuracy against what was said, corrects, sends and logs.
6. **Lifecycle continuity:** outcomes feed monitoring, debrief or handover to another consultant.

### Bottlenecks

- **Throughput & time:** manual notes during and after calls, replaying full recordings after site visits, drafting summaries, tasks and emails separately.
- **Accuracy & recall:** reliance on memory and fragmented OneNote or form entries instead of a word-for-word transcript; commitments get missed.
- **Workflow & integration:** switching between call software, PC storage, phones, OneNote, forms and project folders; weak handovers when notes lack detail.
- **Compliance & governance:** sensitive audio and transcripts moving through third-party APIs, databases, phones or automation tools (e.g. `n8n`) without clear consent tracking, BAA coverage or retention rules.
- **Technical (found while testing V1):** Whisper's 25 MB cap on long recordings, re-encoding time, long synchronous requests and gateway timeouts.

---

## 5. Solution Paths & Business Value Hypotheses

| Approach | How it works | Strengths | Risks / limitations |
| --- | --- | --- | --- |
| **Baseline (manual + V1 app)** | Manual form or OneNote notes, or full replay; V1: upload -> Whisper -> multi-step GPT -> PostgreSQL | Familiar; full human control | V1 fails above 25 MB and is slow on long audio; manual follow-ups stay slow; memory gaps |
| **V2 async pipeline (core)** | Async job (`jobId` < 2 s) + progressive UI; conditional ffmpeg; 10–15 min chunks with overlap; 3–4 parallel workers with `429` backoff; one structured GPT call; PostgreSQL | Handles 1–2 h recordings, cuts latency and timeouts, keeps file uploads flexible | Still needs someone to upload the file unless paired with automatic capture |
| **V2 + direct in-app recording** | Record in the app; "Stop" starts the job | Removes the save/download/upload delay | Mobile network drops, background recording limits on phones, clear recording notice needed |
| **V2 + `n8n` file trigger** | `n8n` watches where recordings land and starts a job when a new file appears | No manual upload; fits current habits | Another integration that must meet HIPAA/GDPR and PC/network access rules |
| **Voice-powered intake form** | Structured form plus voice processing that drafts the summary and email | One place for form and draft | Can feel rigid in free-flowing meetings; hard to fit long recordings if synchronous |

### Business Value Hypotheses

- **Capacity & margin:** if follow-up drops to a few minutes of review grounded in the transcript, consultants can take more clients in the same hours, which reduces pressure to hire now, frees budget for expansion and supports higher rates through faster, more accurate delivery.
- **Quality & handover:** if summaries, decisions and prioritized tasks come from a word-for-word transcript and are stored per client and project, accuracy improves and handovers between consultants lose less information.
- **Speed:** async jobs, chunking with parallel workers and one structured GPT call, combined with in-app recording or an `n8n` trigger, make review possible shortly after the meeting ends, even for 1–2 hour recordings.

**How to validate:** time review and editing on real full-length consultations (V1 only measured a 4-minute recording), track how often consultants send drafts with minor edits vs. rewrite them, and compare follow-up hours per week before and after.

---

## 6. Development Handover Checklist

- [ ] **Compliance & security:** confirm whether PHI is in scope; BAA/DPA coverage for transcription and LLM vendors; encryption in transit and at rest; role-based access; audit logs; consent reminders; retention and deletion rules.
- [ ] **Ingestion & async job API:** accept uploads, in-app recordings and `n8n` triggers; return `jobId` in under 2 s; store job state in PostgreSQL; expose status (`uploading -> transcribing X/Y -> drafting -> ready`). Set the upload cap from real recorder file sizes (100 MB was a V1 demo value; a 2-hour uncompressed WAV can exceed it).
- [ ] **File validation:** check the real file type (file signature or `ffprobe`), not only the client-declared MIME type; sanitize filenames; delete temp files after processing.
- [ ] **Conditional ffmpeg & chunking:** skip re-encoding when audio is already compact (mono 16 kHz, `-ac 1 -ar 16000`); otherwise encode fast for speech with an explicit output format; split into 10–15 minute chunks under 25 MB with ~1–2 s overlap or silence-based cuts.
- [ ] **Concurrent transcription pool:** 3–4 parallel Whisper requests, per-chunk retry with exponential backoff on `429` and transient errors; pass the end of the previous chunk as the transcription prompt for continuity; merge transcripts in order and remove overlap duplicates.
- [ ] **Single structured LLM extraction:** summary, key_decisions, next_steps, prioritized client_tasks and consultant_tasks and email_draft in one JSON response, validated against a schema; IDs generated server-side, never by the model; saved to PostgreSQL.
- [ ] **Review UI & transcript lookup:** edit outputs with the transcript side by side; accept and send the email; link outputs to the client profile and project stage.
- [ ] **Capture modes (in-app recording / `n8n` trigger):** validate against the real call software, managed PCs and phones without creating duplicate jobs.
- [ ] **Verification suite:** run 60–120 minute recordings end to end: `jobId` < 2 s, parallel chunking faster than sequential, no unhandled `429` or timeouts, valid JSON, correct database records. Non-meeting audio (music, silence, off-topic talk) returns an empty task list without invented items; non-consultation business conversations still yield correct tasks and a usable email draft.

---

## 7. Path Tree vs. Original Process

```text
ORIGINAL PROCESS (5-stage lifecycle -> meeting & follow-up)
├── Brief -> Consultancy Work/Meetings -> Monitoring -> Debrief -> Handover
└── Meeting & follow-up today:
    ├── Virtual/call: record -> manual fixed-field form -> project book summary -> client task list -> follow-up email
    └── In person: phone recording -> back at office -> replay full audio -> manual notes, summary, email

RESOLUTION PATHS (mapped against the original sequence)
├── Path A: Keep manual process, improve habits only
│   └── Better templates/OneNote habits -> still memory and replay; small gain
├── Path B: V1 app (upload -> Whisper -> multi-step GPT -> PostgreSQL)
│   └── Works on short recordings -> fails above 25 MB; slow on 1-2 h audio
├── Path C: V2 async + chunked + single JSON call (recommended core)
│   └── Upload/trigger -> jobId (<2 s) -> conditional ffmpeg -> 10-15 min chunks (3-4 workers, 429 retry)
│       -> 1 structured GPT call -> PostgreSQL -> consultant review & send
├── Path D: Path C + direct in-app recording
│   └── "Stop" starts the Path C job immediately; no save/download/upload step
├── Path E: Path C + n8n file trigger
│   └── New recording file in PC/cloud/call storage starts the Path C job automatically
└── Path F: Voice-powered intake form
    └── Structured form + voice processing -> summary & email draft (check fit with 1-2 h async)
```

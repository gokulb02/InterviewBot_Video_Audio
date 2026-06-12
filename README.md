# AI Interview Bot — Real-Time Video + Audio Analysis with Live Alerts & Summary Report

A production-style FastAPI service that runs **four pipelines in parallel**
under one shared `session_id`:

| # | Capability | How |
|---|---|---|
| 1 | 📹 **Live video capture & MJPEG stream** | Webcam → MediaPipe Face Mesh → annotated MJPEG |
| 2 | 🎤 **Live audio → text (STT)** | Browser PCM 16 kHz → Azure Speech → partial + final transcripts over WebSocket |
| 3 | 🚨 **Live alert messages** | Attention + lip-sync + suspicion rules → throttled WebSocket alerts |
| 4 | 📊 **Post-meeting summary report** | Transcript + behaviour metrics + alerts + verdict + GPT narrative |

The same `POST /meeting/start` triggers all of them. `POST /meeting/stop`
returns the complete report.

> The detailed pipeline reference (engines, thresholds, env vars, persistence,
> tests) starts in **§ A. Architecture** further down. The next sections are
> the quickstart you need to integrate this into your AI bot project.

---

## 0. TL;DR

```powershell
# 1. install + configure
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env       # then fill SPEECH_KEY, SPEECH_AOAI_*, AZURE_FACE_*

# 2. run
python -m app.main           # serves on http://localhost:<API_PORT> (default 8000)

# 3. open
start http://localhost:8001/docs
```

If port 8000 is in use, set `API_PORT=8001` in `.env`.

---

## 1. How it works (concurrency model)

```
                                  ┌───────────────────────────┐
        POST /meeting/start ─────►│  shared session_id        │
                                  └─────────────┬─────────────┘
                                                │
        ┌───────────────────────────────────────┼────────────────────────────────────┐
        ▼                                       ▼                                    ▼
   📹 VIDEO PIPELINE                      🎤 AUDIO PIPELINE                    🚨 ALERT PIPELINE
   ─────────────────                      ──────────────────                    ────────────────
   • Webcam capture loop (20 FPS)         • Azure Speech STT                   • Per-frame rules
   • MediaPipe Face Mesh                  • Azure OpenAI follow-ups            • Sliding-window rules
   • Attention engine                     • Azure Speech TTS                   • Cooldown / throttling
   • Lip-sync engine                                                            (LOOK_AWAY, NO_FACE,
   • Frame metrics                                                              LIP_SYNC_FAIL, QUALITY_ISSUE)
        │                                       │                                    │
        ▼                                       ▼                                    ▼
   MJPEG stream                           Live transcript                       Live alerts
   GET /session/{id}/preview/stream       WS /api/speech/ws/{id}                WS /live-alerts/{id}
        │                                       │                                    │
        └──────────────────────┬────────────────┴────────────────────────────────────┘
                               ▼
                  POST /meeting/{id}/stop  ➜  📊 Summary Report
                                              (transcript + behaviour + alerts +
                                              verdict OK | REVIEW | SUSPICIOUS +
                                              GPT-written paragraph)
```

Each pipeline runs on its own thread; the FastAPI event loop only routes
requests. The video loop keeps running while Azure Speech is busy listening,
so alerts continue firing during an answer.

---

## 2. Endpoint cheat-sheet

| Capability | Method | Path |
|---|---|---|
| Health / config | `GET` | `/health`, `/config/safe` |
| Interactive docs (Swagger) | `GET` | `/docs` |
| **Start meeting (video + speech)** | `POST` | `/meeting/start` |
| Next Q (server-mic STT) | `POST` | `/meeting/{id}/answer` |
| **Stop + auto report** | `POST` | `/meeting/{id}/stop` |
| Get / generate report | `GET` \| `POST` | `/meeting/{id}/report` |
| List meetings | `GET` | `/meeting/status` |
| Video session control | `POST` | `/session/start`, `/session/stop` |
| Live annotated MJPEG | `GET` | `/session/{id}/preview/stream` |
| Single annotated frame | `GET` | `/session/{id}/preview/frame` |
| Live metrics (REST) | `GET` | `/session/{id}/metrics/current` |
| **Live alerts WS (throttled)** | `WS` | `/live-alerts/{id}?cooldown=4` |
| Raw 2 Hz metrics WS | `WS` | `/stream/{id}` |
| **Browser-streamed STT + TTS WS** | `WS` | `/api/speech/ws/{id}` |
| One-shot TTS (text → MP3) | `POST` | `/api/speech/tts` |
| Spoken-interview only | `POST` | `/interview/start`, `/interview/{id}/answer`, `/interview/{id}/stop` |
| Interview transcript | `GET` | `/interview/{id}/history` |
| Persisted sessions | `GET` | `/sessions`, `/sessions/{id}` |

Full schemas: <http://localhost:8001/docs>.

---

## 3. Live-alerts protocol

Connect: `ws://localhost:8001/live-alerts/{session_id}?cooldown=4`

Each message:
```json
{
  "type":      "LOOK_AWAY",         // LOOK_AWAY | NO_FACE | LIP_SYNC_FAIL | QUALITY_ISSUE
  "severity":  "MEDIUM",            // LOW | MEDIUM | HIGH
  "timestamp": 1717248000.12,
  "message":   "Candidate looking away frequently",
  "source":    "instant"            // or "sustained"
}
```

Defaults (override with `?cooldown=N` per type):
8 s `LOOK_AWAY`, 6 s `NO_FACE`, 10 s `LIP_SYNC_FAIL`, 15 s `QUALITY_ISSUE`.

---

## 4. Browser-streamed STT + TTS protocol

Connect: `ws://localhost:8001/api/speech/ws/{session_id}`

Client → server (JSON):
```json
{ "type": "start_listening" }
{ "type": "audio_chunk", "data": "<base64 PCM 16kHz/16-bit/mono>" }
{ "type": "stop_listening" }
{ "type": "speak", "text": "Tell me about a recent project." }
{ "type": "ping" }
```

Server → client:
```json
{ "type": "listening_started" }
{ "type": "transcript", "text": "I worked on…", "isFinal": false }
{ "type": "transcript", "text": "I worked on a payments system.", "isFinal": true }
{ "type": "ai_audio",   "data": "<base64 MP3>", "text": "Got it. Why MySQL?" }
{ "type": "listening_stopped" }
{ "type": "pong" }
{ "type": "error",      "message": "…" }
```

A ready-made React client is in `web/voice_interview.tsx`.

---

## 5. Summary report (`MeetingReport`)

Returned by `GET /meeting/{id}/report`, `POST /meeting/{id}/report`, and
embedded inside the `POST /meeting/{id}/stop` response as `{info, report}`.

```jsonc
{
  "session_id":      "09d254f1...",
  "candidate_name":  "Asha",
  "status":          "completed",
  "verdict":         "REVIEW",                       // OK | REVIEW | SUSPICIOUS
  "started_at":      "2026-06-12T18:00:00Z",
  "stopped_at":      "2026-06-12T18:12:00Z",
  "duration_seconds": 720.0,

  "question_count":  2,
  "max_questions":   2,
  "transcript": [
    { "role": "assistant", "content": "Please introduce yourself." },
    { "role": "user",      "content": "I'm a backend engineer..." }
  ],

  "behaviour": {
    "samples":                 1440,
    "avg_attention_score":     0.78,
    "pct_looking_away":        0.32,
    "pct_no_face":             0.05,
    "avg_lip_sync_confidence": 0.71,
    "minute_count":            12
  },

  "alerts": [
    { "event_id": "ev1", "category": "looking_away",
      "severity": "medium", "reason": "Candidate looking away >30% of last 2m",
      "timestamp": "2026-06-12T18:04:00Z" }
  ],
  "alert_counts":    { "looking_away": 1 },
  "severity_counts": { "medium": 1 },

  "summary": {
    "success": true,
    "model":   "gpt-4o-mini",
    "text":    "The candidate answered both questions clearly but looked away frequently in the second half..."
  },

  "log_file": "interview_logs/interview_log_20260612_181200_09d254f1.txt"
}
```

### Verdict rule

| Verdict | Trigger |
|---|---|
| `SUSPICIOUS` | any HIGH-severity alert **or** ≥ 5 total alerts |
| `REVIEW` | any MEDIUM-severity alert, ≥ 2 alerts, > 30 % looking-away, or > 25 % no-face |
| `OK` | otherwise |

### Summary source

- `OPENAI_ENABLED=true` + `OPENAI_API_KEY` set → 2–4 sentence GPT summary
  (`summary.success = true`, model in response).
- Otherwise → deterministic local fallback built from the metrics
  (`summary.success = false`, but `summary.text` is still useful).

---

## 6. Integrating into your AI Interview Bot

**Backend already exposes everything you need — your bot just needs to:**

1. `POST /meeting/start` once when the interview begins.
2. Open three live channels for the UI (video + alerts + STT).
3. `POST /meeting/{id}/stop` when the interview ends; render the returned
   `report`.

### 6.1 Minimal Next.js component (TypeScript)

```tsx
'use client';
import { useEffect, useState } from 'react';

const API = 'http://localhost:8001';
const WS  = 'ws://localhost:8001';

export default function InterviewRoom({ candidateName }: { candidateName: string }) {
  const [sid, setSid]               = useState<string>();
  const [alerts, setAlerts]         = useState<any[]>([]);
  const [captions, setCaptions]     = useState('');
  const [aiSpeaking, setAiSpeaking] = useState(false);
  const [report, setReport]         = useState<any>();

  // 1. START — backend opens webcam + speaks opening question
  async function start() {
    const r = await fetch(`${API}/meeting/start`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ candidate_name: candidateName }),
    }).then(x => x.json());
    setSid(r.session_id);
  }

  // 2-4. Live channels (run in parallel while the interview is going)
  useEffect(() => {
    if (!sid) return;

    // 🚨 LIVE ALERTS
    const alertWs = new WebSocket(`${WS}/live-alerts/${sid}`);
    alertWs.onmessage = (e) => setAlerts(a => [...a, JSON.parse(e.data)]);

    // 🎤 BROWSER-STREAMED STT + TTS
    const sttWs = new WebSocket(`${WS}/api/speech/ws/${sid}`);
    let ctx: AudioContext, proc: ScriptProcessorNode, stream: MediaStream;

    sttWs.onmessage = (e) => {
      const m = JSON.parse(e.data);
      if (m.type === 'transcript') setCaptions(m.text);
      if (m.type === 'ai_audio') {
        setAiSpeaking(true);
        const a = new Audio('data:audio/mp3;base64,' + m.data);
        a.onended = () => setAiSpeaking(false);
        a.play();
      }
    };

    sttWs.onopen = async () => {
      sttWs.send(JSON.stringify({ type: 'start_listening' }));
      ctx    = new AudioContext({ sampleRate: 16000 });
      stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      const src = ctx.createMediaStreamSource(stream);
      proc      = ctx.createScriptProcessor(4096, 1, 1);
      src.connect(proc); proc.connect(ctx.destination);
      proc.onaudioprocess = (e) => {
        const f32 = e.inputBuffer.getChannelData(0);
        const i16 = new Int16Array(f32.length);
        for (let i = 0; i < f32.length; i++)
          i16[i] = Math.max(-1, Math.min(1, f32[i])) * 0x7FFF;
        const b64 = btoa(String.fromCharCode(...new Uint8Array(i16.buffer)));
        sttWs.send(JSON.stringify({ type: 'audio_chunk', data: b64 }));
      };
    };

    return () => {
      alertWs.close(); sttWs.close(); ctx?.close();
      stream?.getTracks().forEach(t => t.stop());
    };
  }, [sid]);

  // 6. STOP + REPORT
  async function stop() {
    const { report } = await fetch(`${API}/meeting/${sid}/stop`,
      { method: 'POST' }).then(x => x.json());
    setReport(report);
  }

  return (
    <div>
      {!sid && <button onClick={start}>Start Interview</button>}

      {sid && !report && (
        <>
          {/* 📹 LIVE VIDEO */}
          <img src={`${API}/session/${sid}/preview/stream`} alt="live" width={640} />

          {/* 📝 LIVE CAPTIONS */}
          <p>{aiSpeaking ? '🤖 AI is speaking…' : `🎤 ${captions}`}</p>

          {/* 🚨 LIVE ALERTS */}
          <ul>
            {alerts.map((a, i) => (
              <li key={i} style={{ color: a.severity === 'HIGH' ? 'red' : 'orange' }}>
                [{a.severity}] {a.type} — {a.message}
              </li>
            ))}
          </ul>

          <button onClick={stop}>End Interview</button>
        </>
      )}

      {/* 📊 SUMMARY REPORT */}
      {report && (
        <div>
          <h2>Verdict: {report.verdict}</h2>
          <p>{report.summary.text}</p>
          <h3>Transcript</h3>
          {report.transcript.map((m: any, i: number) => (
            <p key={i}><b>{m.role}:</b> {m.content}</p>
          ))}
          <h3>Behaviour</h3>
          <pre>{JSON.stringify(report.behaviour, null, 2)}</pre>
          <h3>Alerts</h3>
          <pre>{JSON.stringify(report.alert_counts, null, 2)}</pre>
        </div>
      )}
    </div>
  );
}
```

A more complete React example lives in `web/voice_interview.tsx`.

### 6.2 Backend-only integration (no UI)

If your bot is purely server-side and only needs the report, use the
server-mic flow:

```bash
SID=$(curl -s -X POST http://localhost:8001/meeting/start \
  -H 'Content-Type: application/json' \
  -d '{"candidate_name":"Asha"}' | jq -r .session_id)

# Each /answer listens on the server mic, asks Azure OpenAI, speaks the next Q
curl -X POST http://localhost:8001/meeting/$SID/answer
curl -X POST http://localhost:8001/meeting/$SID/answer

# Final report (transcript + behaviour + alerts + verdict + summary)
curl -X POST http://localhost:8001/meeting/$SID/stop | jq .report
```

### 6.3 Deployment modes

| Scenario | Mic / camera | STT route to use |
|---|---|---|
| **Web interviews** (candidates remote) | Browser | `WS /api/speech/ws/{id}` |
| **Local kiosk / on-site** | Server | `POST /meeting/{id}/answer` |
| **Both** (live captions + server orchestration) | Browser + server | Open the WS *and* call `/answer` |

For browser-based video too (instead of the server's webcam), replace
`VideoCaptureService` with a frame-ingestion endpoint — the orchestrator
already abstracts the frame source (`app/services/video_capture.py`).

---

## 7. Required `.env` keys (minimum)

```ini
# API
API_HOST=0.0.0.0
API_PORT=8001                                     # 8000 often busy on Windows

# Azure Speech (STT + TTS) — needed for /meeting/*, /interview/*, /api/speech/*
SPEECH_ENABLED=true
SPEECH_KEY=<azure-speech-key>
SPEECH_REGION=eastus
SPEECH_VOICE_NAME=en-IN-NeerjaNeural

# Follow-up question LLM (Azure OpenAI)
SPEECH_LLM_PROVIDER=azure
SPEECH_AOAI_ENDPOINT=https://<resource>.openai.azure.com/
SPEECH_AOAI_KEY=<azure-openai-key>
SPEECH_AOAI_DEPLOYMENT=gpt-4.1-mini
SPEECH_AOAI_API_VERSION=2024-12-01-preview

# Optional — nicer post-meeting summary; fallback runs if disabled
# Set OPENAI_PROVIDER=azure to reuse your existing Azure OpenAI deployment.
OPENAI_ENABLED=true
OPENAI_PROVIDER=azure
OPENAI_AOAI_ENDPOINT=https://<resource>.openai.azure.com/
OPENAI_AOAI_KEY=<azure-openai-key>
OPENAI_AOAI_DEPLOYMENT=gpt-4.1-mini
OPENAI_AOAI_API_VERSION=2024-12-01-preview
# Or use the regular OpenAI API:
#   OPENAI_PROVIDER=openai
#   OPENAI_API_KEY=sk-...
#   OPENAI_MODEL=gpt-4o-mini

# Optional — Azure Face validation
AZURE_FACE_ENABLED=false
```

`.env` is `.gitignored`. **Rotate keys in the Azure portal if they leak.**

---

## 8. Tests

```powershell
python -m pytest tests -q
# 33 passed
```

Smoke tests cover `attention_engine`, `lipsync_engine`, `suspicion_engine`,
`session_store`, and `meeting_report` (report shape + 404 / 503 handling).

---

## 9. Project structure

```
Interview_video_Audio/
├── app/
│   ├── main.py                      # FastAPI entry point (create_app + lifespan)
│   ├── config.py                    # All settings (env-driven dataclasses)
│   ├── api/
│   │   ├── routes_session.py        # /session/start /stop /status
│   │   ├── routes_metrics.py        # /session/{id}/metrics/* + summary
│   │   ├── routes_preview.py        # /session/{id}/preview/* (MJPEG + HTML)
│   │   ├── routes_browser.py        # /browser/* (browser-based session)
│   │   ├── routes_interview.py      # /interview/* (server-mic spoken interview)
│   │   ├── routes_meeting.py        # /meeting/* (combined video + speech + REPORT)
│   │   ├── routes_streaming_speech.py  # /api/speech/ws/{id} + /api/speech/tts
│   │   ├── routes_v2_sessions.py    # /sessions persistence API
│   │   └── websocket.py             # /stream/{id} + /live-alerts/{id}
│   ├── services/
│   │   ├── video_capture.py         # webcam loop
│   │   ├── mediapipe_face.py        # Face Mesh
│   │   ├── attention_engine.py      # yaw/pitch + smoothing
│   │   ├── lipsync_engine.py        # mouth-motion ↔ audio RMS correlation
│   │   ├── audio_capture.py         # sounddevice mic capture (for lip-sync)
│   │   ├── azure_face_service.py    # Azure AI Face (sampled validation)
│   │   ├── frame_detector.py        # per-frame fusion
│   │   ├── metrics_aggregator.py    # 1-sec rolling + per-minute aggregates
│   │   ├── suspicion_engine.py      # sliding-window rule alerts
│   │   ├── orchestrator.py          # owns _Session instances
│   │   ├── speech_interview_service.py   # server-mic STT + AOAI follow-ups + TTS
│   │   ├── streaming_speech.py      # browser-streamed STT + TTS (push stream)
│   │   ├── meeting_service.py       # couples video + speech under one id; build_report
│   │   ├── openai_explanation_service.py # natural-language summaries (OpenAI OR Azure OpenAI)
│   │   └── session_store.py         # SQLite persistence
│   ├── models/                      # Pydantic schemas (interview, meeting, alerts...)
│   └── utils/                       # logging, timing, image helpers
├── live_alerts/                     # standalone live-alerts server + HTML demo
├── tests/                           # 33 pytest cases
├── web/voice_interview.tsx          # React demo client for /api/speech/ws/{id}
├── data/                            # SQLite database (auto-created)
├── interview_logs/                  # plain-text transcripts saved on /stop
├── requirements.txt
├── .env / .env.example
├── .gitignore                       # ignores .env, data/, interview_logs/, caches
├── INTEGRATION.md                   # original integration doc
└── README.md                        # this file
```

---

## 10. The two OpenAI integrations (important!)

This codebase calls into OpenAI / Azure OpenAI from **two independent
services**, configured under **separate** prefixes in `.env`:

| Service | `.env` prefix | Job | When inactive |
|---|---|---|---|
| `SpeechInterviewService` | `SPEECH_AOAI_*` (or `SPEECH_OPENAI_*`) | Generates the **next interview question** during a meeting (real-time LLM follow-up) | `/meeting/*`, `/interview/*` return **503** |
| `OpenAIExplanationService` | `OPENAI_*` | Writes the **post-meeting summary paragraph** (and optional alert explanations) | Report still returned, with deterministic local fallback in `summary.text` |

They are decoupled on purpose: you can run interviews without GPT-written
summaries, or generate summaries from a different account. Both services now
accept **either** provider (`openai` or `azure`) via their respective
`*_LLM_PROVIDER` / `OPENAI_PROVIDER` env var, so a single Azure OpenAI
deployment can power both:

```ini
SPEECH_LLM_PROVIDER=azure
SPEECH_AOAI_ENDPOINT=https://<resource>.openai.azure.com/
SPEECH_AOAI_KEY=<azure-openai-key>
SPEECH_AOAI_DEPLOYMENT=gpt-4.1-mini

OPENAI_ENABLED=true
OPENAI_PROVIDER=azure
OPENAI_AOAI_ENDPOINT=https://<resource>.openai.azure.com/   # often same as above
OPENAI_AOAI_KEY=<azure-openai-key>                          # often same as above
OPENAI_AOAI_DEPLOYMENT=gpt-4.1-mini
```

Server logs on startup will confirm:

```
OpenAI explanation layer ready (azure deployment=gpt-4.1-mini).
Speech interview layer ready (voice=en-IN-NeerjaNeural, llm=azure/gpt-4.1-mini).
```

---

## 11. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `[WinError 10048] only one usage of each socket address ... port 8000` | A previous server/debugger still owns the port | `Stop-Process -Id <pid>` (find with `Get-NetTCPConnection -LocalPort 8000`) **or** set `API_PORT=8001` in `.env` |
| `SPEECH_ENABLED=true but Speech/Azure OpenAI credentials are not fully configured` | One of `SPEECH_KEY`, `SPEECH_REGION`, `SPEECH_AOAI_ENDPOINT`, `SPEECH_AOAI_KEY` is empty or a placeholder | Fill them in `.env` and restart |
| `SPEECH_LLM_PROVIDER=openai but SPEECH_OPENAI_API_KEY missing; inactive` | Provider is `openai` but no key set | Set `SPEECH_OPENAI_API_KEY=sk-...` **or** switch `SPEECH_LLM_PROVIDER=azure` and set the `SPEECH_AOAI_*` vars |
| `/meeting/*` returns **503** | Speech layer never went active (see startup logs) | Same as the two rows above |
| Report's `summary.success=false` with `"openai inactive"` | `OPENAI_ENABLED=false`, or `OPENAI_PROVIDER=azure` with missing `OPENAI_AOAI_*` | Either enable + configure OpenAI (any provider) or accept the local fallback text |
| Webcam not opening on Windows | Default camera index isn't 0 (e.g. virtual cameras present) | Set `VIDEO_CAMERA_INDEX=1` (or 2) in `.env` |
| Browser STT WebSocket immediately closes with `error` | Audio chunks not 16 kHz / 16-bit / mono PCM | Use `AudioContext({ sampleRate: 16000 })` and convert Float32 → Int16 LE (see § 6.1) |
| Frontend gets CORS errors | Your frontend origin isn't in `API_CORS_ORIGINS` | Set `API_CORS_ORIGINS=http://localhost:3000,http://localhost:3001` (or `*` for dev) |
| `getaddrinfo failed` / 401 from Azure during `/meeting/{id}/answer` | `SPEECH_AOAI_ENDPOINT` or `_DEPLOYMENT` doesn't match a real resource (startup only validates URL *format*, not reachability) | Re-check the Endpoint + Deployment in the Azure portal → Keys and Endpoint / Model deployments |
| Tests fail with import error for `cv2`, `mediapipe`, or `azure.cognitiveservices.speech` | Missing dependencies in the active venv | Re-run `pip install -r requirements.txt` inside the activated venv |

---

## 12. Security notes

- `.env` is in `.gitignore` — never commit it.
- If keys ever end up in chat, screenshots, tickets, or commits, **rotate them
  immediately** in the Azure portal → resource → *Keys and Endpoint* →
  *Regenerate Key 1*. Then update `.env` and restart.
- For shared deployments, prefer Azure Key Vault or environment variables
  injected by the host (Container Apps, App Service, GitHub Actions secrets)
  instead of a checked-in `.env`.
- Local artefacts that may contain candidate audio/transcripts:
  - `interview_logs/` — plain-text conversation logs
  - `data/interview_ai.db` — SQLite store with sessions, transcripts, events
  Both are `.gitignored`; rotate / delete them on schedule per your data-retention policy.

---

## 13. What was merged

This repo is the consolidation of two earlier projects:

- **Video service** — webcam capture, MediaPipe attention/lip-sync analysis,
  Azure Face validation, live MJPEG, throttled alert WS, REST + WS metrics.
  → Now lives at the project root (`app/`, `live_alerts/`, `tests/`).
- **Audio service** — WebSocket-based browser-streamed STT/TTS pipeline using
  Azure Speech, plus a React demo client.
  → Ported into `app/services/streaming_speech.py` +
  `app/api/routes_streaming_speech.py` and exposed as
  `WS /api/speech/ws/{id}` and `POST /api/speech/tts`.
  The React demo is preserved at `web/voice_interview.tsx`.

What was **dropped** during the merge (unused / broken in the original Audio repo):

- `routers/interview.py`, `routers/speech.py` (depended on a missing
  `interview_conductor` module — superseded by `MeetingService` +
  `SpeechInterviewService`)
- `routers/{resume,meeting,video}.py` (empty placeholder stubs)
- `pymongo`, `langgraph`, `langchain-*` extras (only used by the broken
  conductor)
- Caches and the legacy `.venv` from the Video project

The end result: **one FastAPI app, one `session_id` model, one `.env`, one
`requirements.txt`** — and a single `POST /meeting/start` that triggers video
capture, AI interview, live alerts, and queues up the final summary report.

---

# A. Architecture (detailed reference)


```
            +-------------------+       +--------------------+
   Webcam ->|  VideoCapture     | ----> |  MediaPipe Face    |
            +-------------------+       +--------------------+
                                                  |
                                                  v
                            +---------------------+----------------------+
                            |       Attention Engine   /  Lip-Sync Engine|
                            +---------------------+----------------------+
                                                  |
                                                  v
                                       +----------+----------+
                                       |  MetricsAggregator  |
                                       +----------+----------+
                                                  |
                  +-------------------------------+--------------------------+
                  v                                                          v
        +---------+----------+                                    +----------+----------+
        |  SuspicionEngine   |                                    |    FastAPI  REST /  |
        |  (rules + alerts)  |                                    |    WebSocket layer  |
        +---------+----------+                                    +---------------------+
                  |
                  v (sampled async)
        +---------+-----------+
        |  Azure Face Worker  |   <-- non-blocking background thread
        +---------------------+
```

Key properties:

* **MediaPipe runs every frame** locally (cheap, real-time).
* **Azure Face runs only on sampled frames** in a background worker.
* All thresholds are configurable via environment variables.
* The pipeline is decomposed into independent services for easy substitution
  (e.g. replace `VideoCaptureService` with a meeting-bot stream).

---

## 2. Project structure

```
interview_ai/
  app/
    main.py
    config.py
    api/
      routes_session.py
      routes_metrics.py
      websocket.py
    models/
      common.py session.py metrics.py alerts.py azure_face.py
    services/
      video_capture.py mediapipe_face.py attention_engine.py
      audio_capture.py lipsync_engine.py azure_face_service.py
      metrics_aggregator.py suspicion_engine.py orchestrator.py
    utils/
      logging_setup.py image_utils.py timing.py
  tests/
    test_attention_engine.py test_lipsync_engine.py test_suspicion_engine.py
  .env.example
  requirements.txt
  README.md
```

---

## 2.5 Run locally (quick start)

The fastest way to get the API running on your machine. Works on Windows,
macOS and Linux. Azure Face and OpenAI are **optional** - the core pipeline
runs with just a webcam.

### Step 1 - clone / open the project

```bash
cd interview_ai
```

### Step 2 - create and activate a virtual environment

```powershell
# Windows (PowerShell)
python -m venv .venv
.venv\Scripts\activate
```

```bash
# macOS / Linux
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3 - install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

> If you are on **Python 3.13 / 3.14**, the Azure Face GA SDK is still
> published as a pre-release. Use:
> ```bash
> pip install --pre -r requirements.txt
> ```

### Step 4 - create your `.env`

```powershell
# Windows
copy .env.example .env
```
```bash
# macOS / Linux
cp .env.example .env
```

The defaults are enough to start. Open `.env` only if you want to:

| You want to...                          | Set in `.env`                                |
|-----------------------------------------|----------------------------------------------|
| Use a non-default webcam                | `VIDEO_CAMERA_INDEX=1`                       |
| Use a video file instead of webcam      | `VIDEO_FILE=samples/test.mp4`                |
| Turn on Azure Face validation           | `AZURE_FACE_ENABLED=true` + endpoint/key/region |
| Turn on OpenAI summaries                | `OPENAI_ENABLED=true` + `OPENAI_API_KEY=...` |
| Change the API port                     | `API_PORT=8000`                              |

### Step 5 - start the server

```bash
python -m app.main
```

You should see logs like:

```
... | INFO    | app.main | Starting AI Interview Bot ...
... | INFO    | uvicorn  | Uvicorn running on http://0.0.0.0:8000
```

Open the interactive docs:  **<http://localhost:8000/docs>**
Health check:                **<http://localhost:8000/health>**

### Step 6 - start an analysis session

```bash
curl -X POST http://localhost:8000/session/start ^
     -H "Content-Type: application/json" ^
     -d "{\"candidate_id\":\"cand-001\"}"
```

Copy the `session_id` from the response, then:

```bash
# live frame metrics + rolling windows
curl http://localhost:8000/session/<session_id>/metrics/current

# per-minute aggregates
curl http://localhost:8000/session/<session_id>/metrics/minute

# all alerts raised so far
curl http://localhost:8000/session/<session_id>/alerts

# natural-language summary (OpenAI if enabled, local fallback otherwise)
curl -X POST http://localhost:8000/session/<session_id>/summary ^
     -H "Content-Type: application/json" -d "{}"

# stop the session
curl -X POST "http://localhost:8000/session/stop?session_id=<session_id>"
```

### Step 7 - run the unit tests (optional)

```bash
pytest -q
```

Tests do **not** require a webcam, microphone, Azure key, or OpenAI key.

### Troubleshooting

| Symptom                                              | Fix                                                              |
|------------------------------------------------------|------------------------------------------------------------------|
| `Could not open video source: 0`                     | Webcam in use by another app, or try `VIDEO_CAMERA_INDEX=1`.    |
| `sounddevice not available`                          | Linux: `sudo apt install libportaudio2`. Or set `LIP_AUDIO_ENABLED=false`. |
| `MediaPipe not available`                            | Use Python 3.10-3.12, or install the pre-release wheels with `--pre`. |
| `Azure Face enabled but endpoint/key missing`        | Fill `AZURE_FACE_ENDPOINT` and `AZURE_FACE_KEY` in `.env`, or set `AZURE_FACE_ENABLED=false`. |
| `Address already in use` on port 8000                | Change `API_PORT` in `.env`.                                     |
| OpenAI summary returns `success=false`               | Either `OPENAI_ENABLED=false`, missing API key, or rate-limited. The local fallback text is still returned. |

---

## 3. Setup

### 3.1 Prerequisites

* Python 3.10 - 3.12 (3.13 / 3.14 also work with `pip install --pre`)
* A working webcam (or a video file)
* On Windows: the Microsoft Visual C++ runtime (MediaPipe wheel needs it)
* On Linux: `sudo apt install libportaudio2` for `sounddevice`

### 3.2 Install

```bash
# from project root
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3.3 Provide Azure Face configuration

1. Copy `.env.example` to `.env`.
2. Fill in the three Azure values:

```dotenv
AZURE_FACE_ENABLED=true
AZURE_FACE_ENDPOINT=https://<your-resource>.cognitiveservices.azure.com/
AZURE_FACE_KEY=<your-azure-face-key>
AZURE_FACE_RESOURCE_NAME=face-ai-interview-agent
AZURE_FACE_REGION=<your-region>
```

3. (Optional) Tweak sample cadence:

```dotenv
AZURE_FACE_SAMPLE_INTERVAL_SEC=6.0
```

When `AZURE_FACE_ENABLED=false` (the default) the service runs fully offline
using only MediaPipe.

### 3.4 (Optional) Provide OpenAI configuration

OpenAI is **only** used for non-real-time enhancements:

* Rewriting alerts as one-sentence natural-language explanations.
* Producing a short session summary from already-computed metrics.

It is **never** called in the per-frame loop. Enable it with:

```dotenv
OPENAI_ENABLED=true
OPENAI_API_KEY=<your-openai-api-key>
OPENAI_MODEL=gpt-4o-mini
```

If OpenAI is disabled (or fails for any reason), the `/summary` endpoint
returns a deterministic local fallback summary instead of erroring.

---

## 4. Running

### 4.1 Start the API

```bash
python -m app.main
# or
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Open the auto-generated docs: <http://localhost:8000/docs>

### 4.2 Start an analysis session

```bash
curl -X POST http://localhost:8000/session/start \
     -H "Content-Type: application/json" \
     -d '{"candidate_id":"cand-001","notes":"first round"}'
```

Response:

```json
{
  "session_id": "5f0c...",
  "candidate_id": "cand-001",
  "started_at": "2025-05-28T10:30:00Z",
  "status": "running",
  "azure_enabled": true
}
```

### 4.3 Read live metrics

```bash
curl http://localhost:8000/session/<session_id>/metrics/current
```

### 4.4 Read alerts

```bash
curl http://localhost:8000/session/<session_id>/alerts
```

### 4.5 Per-minute summaries

```bash
curl http://localhost:8000/session/<session_id>/metrics/minute
```

### 4.6 WebSocket live stream

Connect to:

```
ws://localhost:8000/stream/<session_id>
```

You receive JSON ticks every ~0.5s with `current` (frame metrics + rolling
windows) and `new_alerts` (any newly raised suspicious events).

### 4.7 Generate a natural-language session summary (optional)

```bash
curl -X POST http://localhost:8000/session/<session_id>/summary \
     -H "Content-Type: application/json" \
     -d '{"extra_context":"Backend engineer interview"}'
```

If `OPENAI_ENABLED=true` and a valid `OPENAI_API_KEY` is configured, the
summary is generated by the configured `OPENAI_MODEL`. Otherwise a
deterministic local fallback summary is returned.

### 4.8 Stop the session

```bash
curl -X POST "http://localhost:8000/session/stop?session_id=<session_id>"
```

---

## 5. Sample frame-metrics payload

```json
{
  "session_id": "5f0c...",
  "status": "running",
  "frame": {
    "frame_number": 423,
    "timestamp": 1714809601.21,
    "fps": 19.8,
    "face_detected": true,
    "looking_direction": "front",
    "attention": {
      "attention_score": 0.91,
      "is_looking_away": false,
      "looking_direction": "front",
      "face_visible": true,
      "attention_reason": "frontal"
    },
    "lipsync": {
      "mouth_open_ratio": 0.08,
      "mouth_motion_score": 0.02,
      "audio_activity_score": 0.04,
      "lip_sync_confidence": 0.9,
      "lip_sync_mismatch_flag": false,
      "lip_sync_reason": "audio + lip motion aligned"
    },
    "azure_last_check": 1714809596.0,
    "azure_last_face_detected": true
  },
  "rolling_5s": { "window_seconds": 5.0, "avg_attention_score": 0.89, "...": "..." },
  "rolling_2m": { "window_seconds": 120.0, "pct_looking_away": 0.12, "...": "..." }
}
```

---

## 6. Suspicious-behaviour rules

| # | Rule                                                | Default threshold                  |
|---|-----------------------------------------------------|------------------------------------|
| 1 | Looking away >X% of last 2 minutes                  | 30 % over 120 s                    |
| 2 | Lip-sync confidence low for sustained window        | <0.4 average over 10 s             |
| 3 | No face detected for sustained portion of window    | 40 % no-face over 30 s             |
| 4 | Azure flags occlusion / blur / mask                 | strict occlusion, blur score >=0.6 |

All thresholds are overridable via env vars (see `.env.example`).

---

## 7. Tests

```bash
pytest -q
```

The unit tests cover the **attention**, **lip-sync** and **suspicion** scoring
logic and do **not** require a webcam, microphone or Azure key.

---

## 8. Limitations (V1)

* Head-pose is an analytical landmark proxy, not a calibrated PnP solver.
  Good enough to detect clearly looking away; not accurate to the degree.
* Lip-sync uses temporal correlation of mouth-open variance vs audio RMS - it
  does **not** do phoneme alignment. Pre-recorded answers with matching audio
  may still pass.
* Audio capture defaults to the system default input. If that's the meeting
  speaker (loop-back) rather than the candidate microphone, swap
  `AudioCaptureService` for a meeting-bot audio source.
* Single-face only (`MP_MAX_FACES=1`). Multi-person detection is a future step.

## 9. Recommended next improvements

* Replace head-pose proxy with `solvePnP` + 3D model landmarks.
* Add a phoneme-aware lip-sync model (e.g. SyncNet) as an optional validator.
* Persist sessions + metrics to a database; add per-candidate reports.
* Authentication and per-tenant Azure config.
* Replace the latest-frame loop with a queue-based fan-out for multiple
  parallel sessions.

## 10. Responsible-use note

Recording and analysing candidate faces and audio is sensitive. Before
deploying this in production:

* Obtain explicit, informed consent.
* Document data retention and deletion policies.
* Store Azure credentials in a secret manager (not in `.env` on disk).
* Comply with applicable laws (GDPR, biometric data laws, etc.).

This README is implementation-focused - your compliance team owns the policy.

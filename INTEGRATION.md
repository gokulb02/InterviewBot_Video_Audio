# Integration Guide — Real-time Candidate Behaviour Monitoring

This service is **plug-and-play**. Other modules (audio engine, meeting bot,
frontend) only need HTTP + WebSocket. There is no shared database or library
required.

---

## Base URL

```
http://<host>:8000
```

Default `host=0.0.0.0`, `port=8000` (configurable via `API_HOST`, `API_PORT`).

---

## 1. Lifecycle — start / stop a session

### POST `/session/start`
```json
{ "candidate_id": "cand-42", "notes": "round 2", "azure_enabled": true }
```
Response:
```json
{ "session_id": "abc-uuid", "status": "running", "started_at": "..." }
```

### POST `/session/{session_id}/stop`
Returns the final `SessionInfo`.

### GET `/session/{session_id}/status`
Returns lightweight status.

---

## 2. Metrics (poll style — for dashboards, reports)

| Endpoint | Returns |
|---|---|
| `GET /session/{sid}/metrics/current` | Latest frame + rolling 5s / 2m windows |
| `GET /session/{sid}/metrics/minute`  | List of per-minute aggregated metrics |
| `GET /session/{sid}/alerts`          | All sustained-rule suspicious events |
| `POST /session/{sid}/summary`        | Natural-language summary (OpenAI or local fallback) |

Per-minute metric shape:
```json
{
  "minute_index": 3,
  "started_at": 1717248000.0,
  "ended_at":   1717248060.0,
  "samples":    540,
  "avg_attention_score": 0.82,
  "pct_looking_away":    0.22,
  "avg_lip_sync_confidence": 0.76,
  "pct_no_face":         0.03,
  "suspicious_event_count": 1
}
```

---

## 3. Live warnings (push style — for meeting UI / bot)

### Recommended: **WebSocket** `/live-alerts/{session_id}`

Throttled, integration-friendly. Each message:

```json
{
  "type":      "LOOK_AWAY",
  "severity":  "MEDIUM",
  "timestamp": 1717248123.45,
  "message":   "Looking LEFT - please look at the camera",
  "source":    "instant"
}
```

| Field | Values |
|---|---|
| `type` | `LOOK_AWAY` \| `LIP_SYNC_FAIL` \| `NO_FACE` \| `QUALITY_ISSUE` |
| `severity` | `LOW` \| `MEDIUM` \| `HIGH` |
| `source` | `instant` (per-frame breach) \| `sustained` (window rule) |

Cooldown per `type` (default 6-15 s) prevents spam. Override with
`?cooldown=4` query param.

**JS example:**
```js
const ws = new WebSocket(`ws://localhost:8000/live-alerts/${sessionId}`);
ws.onmessage = (e) => {
  const a = JSON.parse(e.data);
  if (a.type === "LOOK_AWAY") showToast("⚠ " + a.message);
};
```

**Python example (for the meeting bot):**
```python
import asyncio, json, websockets
async def listen(sid):
    async with websockets.connect(f"ws://host:8000/live-alerts/{sid}") as ws:
        async for msg in ws:
            alert = json.loads(msg)
            await bot.notify(alert["message"], severity=alert["severity"])
```

### Alternative: **Server-Sent Events** `/session/{sid}/events/stream`

For browser dashboards that prefer plain HTTP. Emits three event types:
`metrics` (every 0.5-1s), `warning` (active/cleared), `alert` (sustained).

### Alternative: **WebSocket** `/stream/{session_id}`

Raw 2 Hz tick with full `current` payload + new alerts. Use this if your
dashboard wants metrics AND alerts on one socket.

---

## 4. Audio input (for lip-sync from another module)

By default we capture audio from the local microphone (sounddevice). If your
team has its own audio module, you have two integration paths:

### Path A — disable local mic, push audio via API (recommended)
Set `LIP_AUDIO_ENABLED=false`. Then post audio RMS levels to:
```
POST /session/{sid}/audio/activity   (TODO - simple endpoint, add when needed)
{ "rms": 0.034, "ts": 1717248000.12 }
```
*Add this endpoint when the audio team is ready — the `LipSyncEngine` already
accepts an external `AudioActivityProvider`.*

### Path B — share the same audio device
Run both modules on the same machine; both read the mic via WASAPI loopback.

---

## 5. Video input

| Source | Config |
|---|---|
| Local webcam (default) | `VIDEO_CAMERA_INDEX=0` |
| Virtual cam (OBS / Teams) | `VIDEO_CAMERA_INDEX=1` (or whatever OBS reports) |
| Video file | `VIDEO_FILE=samples/test.mp4` |
| RTSP/RTMP stream | `VIDEO_FILE=rtsp://host/stream` (OpenCV handles it) |

To add WebRTC/SFU integration later, extend `VideoCaptureService` with a new
source class — the orchestrator pipeline does not need changes.

---

## 6. Live dashboard (built-in)

Open this URL in any browser during a session — no frontend needed:
```
http://localhost:8000/session/{session_id}/preview
```
Shows video, live metrics, instant-warning banner, sustained-alert list,
and plays a beep on each new warning.

---

## 7. Configuration knobs (no code changes)

All in `.env` (see `.env.example` for the full list):

| Knob | Purpose |
|---|---|
| `ATT_YAW_DEG`, `ATT_PITCH_DEG` | When "looking away" fires (per-frame) |
| `INSTANT_ATTENTION_LOW`, `INSTANT_LIPSYNC_LOW` | Instant-warning thresholds |
| `RULE_LOOK_AWAY_WINDOW_SEC`, `RULE_LOOK_AWAY_PCT` | Sustained-rule thresholds |
| `RULE_NO_FACE_WINDOW_SEC`, `RULE_NO_FACE_PCT` | No-face rule window |
| `RULE_LIPSYNC_WINDOW_SEC`, `RULE_LIPSYNC_LOW_THRESH` | Lip-sync rule |
| `AZURE_FACE_*` | Optional Azure validation |
| `OPENAI_*` | Optional GPT summaries |

---

## 8. End-to-end happy path

```
1. POST /session/start                          -> get session_id
2. ws://host:8000/live-alerts/{sid}             -> push to interviewer UI
3. GET  /session/{sid}/metrics/current  (every minute) -> dashboard rows
4. POST /session/{sid}/stop                     -> finalize
5. POST /session/{sid}/summary                  -> natural-language report
```

---

## 9. Failure modes (what your code should handle)

| Situation | Behaviour |
|---|---|
| Webcam unavailable | `/session/start` returns 500 with reason |
| Azure key invalid | Logged warning, monitoring continues locally |
| OpenAI key invalid | `/summary` returns `success:false` with local fallback text |
| Client disconnects WS | Server drops the connection cleanly; metrics keep accruing |
| Session never stopped | Auto-cleanup on orchestrator shutdown |

---

## 10. Health check

```
GET /health
```
For Kubernetes liveness/readiness probes.

---

## 11. Spoken interview (Azure Speech STT/TTS + Azure OpenAI)

An optional conversational layer that **speaks** questions and **listens** to
the candidate using the server's microphone and speaker, generating follow-up
questions with Azure OpenAI. Because it uses local audio hardware, run it on a
**local machine** (not a headless container).

Enable it in `.env`:

```dotenv
SPEECH_ENABLED=true
SPEECH_KEY=<azure-speech-key>
SPEECH_REGION=eastus
SPEECH_AOAI_ENDPOINT=https://<your-resource>.openai.azure.com/
SPEECH_AOAI_KEY=<azure-openai-key>
SPEECH_AOAI_DEPLOYMENT=gpt-4.1-mini
SPEECH_MAX_QUESTIONS=2
```

and install the SDK: `pip install azure-cognitiveservices-speech`.

When disabled / unconfigured, all `/interview` endpoints return **503** and the
rest of the service is unaffected.

| Endpoint | Purpose |
|---|---|
| `POST /interview/start` | Create an interview and speak the opening message. Body: `{ "candidate_name": "Priya" }` |
| `POST /interview/{sid}/answer` | Listen on the mic (STT), then speak the next question (or the closing message after `SPEECH_MAX_QUESTIONS`). Returns the transcript + AI message. |
| `POST /interview/{sid}/stop` | End early and write the transcript log. |
| `GET /interview/status` | List interviews. |
| `GET /interview/{sid}` | Interview info (status, question count, log file). |
| `GET /interview/{sid}/history` | Full conversation transcript. |

`POST /interview/{sid}/answer` returns `422` if no speech was recognised (just
retry). Each completed interview writes a transcript to `SPEECH_LOG_DIR`
(default `interview_logs/`).

Turn shape:
```json
{
  "session_id": "abc...",
  "status": "running",
  "finished": false,
  "question_number": 1,
  "max_questions": 2,
  "ai_message": "What is a closure in Python?",
  "transcript": "I am a backend engineer.",
  "log_file": null
}
```

---

## 12. Meeting (video + spoken interview in one session) — recommended

This is the product "**Start Meeting**" flow. A single call starts the **video
behaviour pipeline** and the **spoken interview** under one shared
`session_id`, so the dashboard can read behaviour metrics/alerts for the same id
while the interview is in progress.

Requires the same `SPEECH_*` config + `azure-cognitiveservices-speech` as
section 11 (and a webcam for the video pipeline). Returns **503** if the speech
layer is not active.

| Endpoint | Purpose |
|---|---|
| `POST /meeting/start` | Start webcam capture + behaviour analysis **and** speak the opening question. Body: `{ "candidate_name": "Priya", "azure_enabled": true }` |
| `POST /meeting/{sid}/answer` | Listen (STT) → speak the next GPT follow-up. Video keeps running. Returns transcript + AI message + `video_status`. |
| `POST /meeting/{sid}/stop` | Stop both video + interview, persist the transcript. |
| `GET /meeting/status` | List meetings. |
| `GET /meeting/{sid}` | Combined info (interview status + `video_status`). |

While a meeting runs, the dashboard uses the **same `session_id`** against the
existing routes:

```
GET  /session/{sid}/metrics/current      # attention / lip-sync, rolling windows
GET  /session/{sid}/alerts               # sustained suspicious events
WS   /live-alerts/{sid}                  # live behaviour warnings
GET  /session/{sid}/preview              # built-in live video dashboard
POST /session/{sid}/summary              # natural-language behaviour summary
```

Suggested front-end flow:
```
1. POST /meeting/start                 -> { session_id, ai_message }   # play TTS already spoken server-side
2. open WS /live-alerts/{sid}          -> show behaviour warnings live
3. loop: POST /meeting/{sid}/answer    -> show transcript + next question
         (repeat until response.finished == true)
4. POST /meeting/{sid}/stop            -> finalize (auto on finish too)
5. POST /session/{sid}/summary         -> behaviour report
```

> Audio I/O (mic + speaker) is **server-side**, so run the backend on the
> machine that hosts the interview. The dashboard site can be remote — it only
> needs HTTP/WebSocket access to the endpoints above.

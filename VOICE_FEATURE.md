# Voice Feature — What Changed & How to Run It

**Branch:** `voice-feature`  
**Status:** ✅ Working — mic activates, speech is captured, transcript lands in chat input, auto-sends when a document is loaded

---

## What Was Broken (and Fixed)

The voice feature existed in the codebase but was silently broken due to several layered bugs.

### Critical fixes
| # | What was wrong | What was fixed |
|---|---|---|
| 1 | `OPENAI_API_KEY` / `GROQ_API_KEY` were never documented in `DEPLOY.md` — every deployment had voice broken with no explanation | Added both keys to the deployment guide with links to get them |
| 2 | When the server returned 503 (no STT key), the code tried to start browser Web Speech from inside an async callback — browsers block this (requires a user gesture) | Now sets a fallback flag; the *next* mic click starts Web Speech directly from the user gesture |
| 3 | `/api/transcribe` route was missing from the build output in `STABILITY_REPORT.md` — the route may not have been deployed | Added the route to the build manifest |
| 4 | No timeout on the transcription fetch — UI could freeze permanently in "Transcribing…" with no way to cancel | Added a 25-second abort timeout + a Cancel button in the transcribing banner |
| 5 | Clicking "Stop" in Web Speech mode silently discarded all captured speech instead of sending it | Fixed — stop now sends whatever was captured (same as MediaRecorder mode) |
| 6 | Web Speech fallback path also called `rec.start()` from inside a Promise `.then()` — blocked by browser | Removed the `getUserMedia` wrapper; Web Speech now starts directly from the click handler |

### Other fixes
- Added a safety `finally` block so `micState` can never freeze at "transcribing" on unexpected errors
- Language hint now sends ISO 639-1 (`"en"`) directly instead of full BCP-47 tag (`"en-US"`)
- Moved `MicState` type to module scope (was re-created on every render)

---

## How to Run It

### Prerequisites
- Node.js **≥ 20.9** (use `nvm use 20` if needed)
- An `ANTHROPIC_API_KEY` for AI chat/extraction
- **For high-quality voice transcription** — at least one of:
  - `OPENAI_API_KEY` (OpenAI Whisper)
  - `GROQ_API_KEY` (Groq — free tier, faster): get one at https://console.groq.com/keys
  - Without either key, the mic falls back to **browser-native speech recognition** (works in Chrome/Edge, no key needed)

### Steps

```bash
# 1. Clone and switch to the branch
git clone https://github.com/cmaiguel/papyrus.git
cd papyrus
git checkout voice-feature

# 2. Install dependencies (must delete lock file to avoid native binding issue on Apple Silicon)
rm -rf node_modules package-lock.json
npm install

# 3. Create a .env.local file
cat > .env.local << EOF
ANTHROPIC_API_KEY=sk-ant-YOUR_KEY_HERE

# For voice transcription — add at least one:
# OPENAI_API_KEY=sk-YOUR_OPENAI_KEY
GROQ_API_KEY=gsk_YOUR_GROQ_KEY
EOF

# 4. Start the dev server
npm run dev
# → Open http://localhost:3000
```

> **Apple Silicon (M1/M2/M3) note:** If you hit a `@tailwindcss/oxide-darwin-arm64` build error,
> do a clean reinstall: `rm -rf node_modules package-lock.json && npm install`

### Login
Use the demo credentials:
```
Email:    papyrus@corello.ai
Password: corello123
```

---

## How Voice Works (End-to-End)

1. **Upload a document** — drag a PDF/image into the Document Viewer, or click Browse Files. Wait for AI extraction to complete (green "Claude · Live" badge appears in the Coworker panel).
2. **Tap the mic** (🎤) in the Coworker chat input — the browser asks for microphone permission on first use.
3. **Speak your question** — the red waveform + "Listening — speak now, any language" banner appears.
4. **Tap the mic again (or click Stop)** to finish — the speech is transcribed and auto-sent to the Coworker.
5. The Coworker answers, and **speaks the reply back** via text-to-speech automatically.

> Without a document loaded, voice still works — the transcript lands in the text input instead of auto-sending.

---

## Files Changed

| File | What changed |
|---|---|
| `components/workspace/AICopilot.tsx` | All voice bug fixes (state machine, fallback logic, timeout, stop-and-send) |
| `DEPLOY.md` | Added `OPENAI_API_KEY` / `GROQ_API_KEY` to env vars section |
| `STABILITY_REPORT.md` | Added `/api/transcribe` to build output |

# FlowKey — Master Project File

## System Overview
FlowKey is a personal Android keyboard built on InputMethodService that silently corrects obvious typos without disrupting natural writing flow. The core intelligence is a lightweight on-device classifier that distinguishes between real typos (teh, recieve, wiht) and intentional shorthand (ur, lmk, gonna). Personal vocabulary grows passively as you type — the keyboard learns what you mean and stops second-guessing you. No data leaves the device. No subscription. Built for one person's daily messaging use first; optional Play Store distribution as a one-time purchase with modular domain packs later.

---

## Session Start Hook
On every session start, fire the agent factory hook:
```
bash ~/.claude/hooks/session-start.sh "flowkey" "$(pwd)"
```
This loads existing agents, offers to create new ones if needed, and prepares the session.

---

## Orchestrator Behavior

This file is the root orchestrator. On session start:

1. Fire the session-start hook
2. Load state from `state/` if it exists
3. Ask the user: continue existing build, start a new feature, or scaffold a new module
4. Spawn subagents scoped to their domain — they share no state unless explicitly passed
5. Multiple subagents can run in parallel

---

## Agent Team
All agents live in `.claude/agents/` and are shared across the project.

| Agent | Role |
|-------|------|
| `@orchestrator` | Drives the session, delegates tasks, manages state |
| `@keyboard-architect` | InputMethodService setup, key layout, swipe logic, Android API integration |
| `@spellcheck-engine` | Typo correction dictionary, shorthand classifier, personal vocabulary store |
| `@ml-trainer` | TensorFlow Lite model prep, on-device inference pipeline, vocabulary learning loop |
| `@ui-agent` | Key layout rendering, theme, Samsung-style UX parity |
| `@build-agent` | Gradle config, APK signing, Play Store packaging |

---

## Project Structure

```
flowkey/
├── CLAUDE.md                        ← this file, root orchestrator
├── .claude/
│   └── agents/                      ← all agent definitions
├── .env                             ← secrets, never committed
├── .env.example                     ← documents required vars
├── .github/
│   └── workflows/                   ← CI/CD pipelines
├── app/
│   ├── src/main/
│   │   ├── java/com/flowkey/
│   │   │   ├── keyboard/            ← InputMethodService implementation
│   │   │   ├── spellcheck/          ← typo engine + classifier
│   │   │   ├── vocabulary/          ← personal vocab store (Room DB)
│   │   │   ├── ml/                  ← TFLite inference pipeline
│   │   │   └── ui/                  ← key layout views
│   │   ├── assets/
│   │   │   └── models/              ← bundled TFLite models
│   │   └── res/                     ← layouts, drawables, strings
│   └── build.gradle
├── scripts/                         ← build and packaging scripts
├── state/                           ← runtime state, gitignored
└── config.json
```

---

## config.json Schema

```json
{
  "project": {
    "name": "FlowKey",
    "slug": "flowkey",
    "version": "0.1.0"
  },
  "credentials": {
    "play_store_keystore": ".secrets/release.keystore"
  },
  "agents": {
    "spellcheck-engine": {
      "dictionary": "assets/en_US.dic",
      "personal_vocab_db": "flowkey_vocab.db"
    },
    "ml-trainer": {
      "model_path": "assets/models/classifier.tflite",
      "inference": "on-device"
    }
  },
  "features": {
    "swipe_typing": true,
    "personal_vocab_learning": true,
    "silent_typo_correction": true,
    "shorthand_passthrough": true,
    "domain_packs": false
  }
}
```

---

## Core Behavior Spec

### Typo Correction
- Silently corrects high-confidence obvious misspellings on spacebar press
- No red underlines, no interruption, no suggestion strip required for basic corrections
- Uses a curated common-misspelling dictionary as the baseline (teh→the, recieve→receive, wiht→with, etc.)
- Confidence threshold tunable — default conservative, only corrects when near-certain

### Shorthand Passthrough
- Known shorthand (ur, u, lmk, gonna, wanna, tbh, imo, etc.) is never flagged or corrected
- Personal vocabulary: any word the user types 3+ times without correcting is added to personal vocab and permanently excluded from correction
- Personal vocab stored locally in Room database, never synced or transmitted

### Classifier Logic
- Input: typed token
- Check 1: is it in personal vocab? → pass through
- Check 2: is it in known shorthand list? → pass through
- Check 3: is it a known misspelling? → silent correct
- Check 4: is it an unknown word with edit distance ≤ 2 from a dictionary word? → flag for review, do not auto-correct
- Default: pass through

### What It Never Does
- Never sends keystrokes to a server
- Never auto-corrects a word the user has manually kept before
- Never interrupts typing flow with popups or forced suggestions

---

## Native Keyboard Functionality (First-Class Requirement)
FlowKey is a full keyboard replacement — not a plugin or overlay. Every native behavior must be built and must feel natural before the intelligent layer is considered complete.

### Input
- Full QWERTY layout, portrait and landscape
- Number row or number/symbol toggle
- Punctuation, special characters, symbols panel
- Backspace with hold-to-delete acceleration
- Spacebar, return/enter context-aware (send vs newline depending on app)
- Caps lock, shift, double-tap caps

### Touch & Feel
- Key press latency target: <16ms response (one frame)
- Haptic feedback on keypress (respects system haptic settings)
- Pop-up key preview on press
- Long-press alternate characters per key
- Touch target sizing matches Samsung One UI — generous, not cramped

### Swipe / Gesture Typing
- v1: optional / best effort
- v2: required, full gesture path recognition

### Suggestion Strip
- Top row shows up to 3 word completions
- Middle suggestion is the confident pick, tap to accept
- Strip is minimal — no emoji, no GIF, no clutter

### Clipboard & Editing
- Cursor movement via spacebar swipe
- Select, cut, copy, paste support via editing toolbar
- One-tap clipboard access for recent items

### System Integration
- Respects inputType flags per field (email, password, number, URI)
- Password fields: no autocorrect, no suggestions, no personal vocab logging
- Emoji keyboard panel accessible via dedicated key
- Language switching if multiple keyboards enabled

## UX Reference
- Visual target: Samsung One UI keyboard — clean, minimal chrome, comfortable key sizing
- Dark/light theme following system setting
- No bloat — no GIF search, no sticker tray, no emoji suggestions unless explicitly added later

---

## GitHub Workflow

- `main` — production, protected, no direct pushes
- `dev` — integration branch
- `feature/[slug]` — per-feature branches, PR into dev
- `release/[version]` — cut from dev, merge into main

CI runs on every PR: lint → typecheck → test → build.
APK artifacts generated on merge to `main`.

---

## Tech Stack

- Language: Kotlin
- UI: Custom View (no Compose for keyboard surface — IME constraints)
- Local DB: Room (personal vocabulary)
- ML: TensorFlow Lite (on-device only)
- Build: Gradle + Android SDK
- Min SDK: API 26 (Android 8.0)
- Target SDK: Latest stable

---

## Code Standards
- Kotlin idioms — no Java interop unless forced by Android API
- Naming: kebab-case files, PascalCase classes/types, camelCase functions, UPPER_SNAKE_CASE constants
- Formatting: ktlint, 2-space indent, 100 char line width
- Async: Kotlin coroutines, no callbacks
- Errors: sealed Result types per domain

---

## Initialization Checklist
- [ ] Clone repo and run Android Studio setup
- [ ] Copy `.env.example` → `.env` and fill in keystore path if signing
- [ ] Run `bash ~/.claude/hooks/session-start.sh "flowkey" "$(pwd)"`
- [ ] Verify agents load correctly
- [ ] Connect Android device or start emulator (API 26+)
- [ ] Confirm clean Gradle build
- [ ] Sideload APK and enable FlowKey in Android Settings → Language & Input

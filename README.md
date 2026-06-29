# GRC Learning Hub

**501 flashcards · 100 CISA quiz questions · Exam simulator · Spaced repetition**

A self-contained, offline-capable study tool built for the CISA exam and ISO 27001 Lead Implementer certification. No install, no backend, no external dependencies — open `index.html` and study.

---

## Background

Built by **Kent Leckie** — Toronto-based photographer (14 years, Mr. Olympia credits) transitioning into cybersecurity. This tool was built to self-study GRC while running a photography business full-time: 8 hours a week, no classroom, no bootcamp.

The goal: CISA + ISO 27001 Lead Implementer → GRC roles at Canadian MSSPs.

> Portfolio: [kentlphotography.com](https://kentlphotography.com) · GitHub: [kleckie7](https://github.com/kleckie7)

---

## What's Inside

### Flashcards (501 cards, 11 categories)
| Category | Cards |
|---|---|
| D5 · Protection | 66 |
| D1 · Auditing | 65 |
| Risk Management | 54 |
| ISMS · ISO 27001 | 52 |
| D4 · Operations | 51 |
| D3 · Acquisition | 45 |
| D2 · Governance | 44 |
| Compliance | 35 |
| Cryptography | 34 |
| Annex A Controls | 30 |
| CIA Triad | 25 |

### CISA Quiz (100 scenario questions)
Exactly 20 questions per domain, weighted to match real exam percentages:

| Domain | Weight | Questions |
|---|---|---|
| D1 · IS Auditing Process | 21% | 20 |
| D2 · IT Governance | 17% | 20 |
| D3 · IS Acquisition | 12% | 20 |
| D4 · IS Operations | 23% | 20 |
| D5 · Protection of IS | 27% | 20 |

### Exam Simulator
- 150 questions drawn from all 5 domains
- 4-hour countdown timer
- No answer feedback until final submit
- Domain-by-domain breakdown at results
- Missed question review with explanations

### Spaced Repetition (SM-2)
- Every card marked ✓/✗ is scheduled using the SM-2 algorithm
- Easy cards return in days; hard cards return tomorrow
- "Due Today" button drills only cards the algorithm scheduled
- Progress persists in localStorage across sessions

---

## How It Was Built — Step by Step

This tool was built iteratively using Claude (Anthropic) as a coding assistant over multiple sessions.

### Step 1 — Core structure
Single-file HTML with tabbed navigation: Home, Concept Map, Flashcards, Quiz, ISO 27001 Reference, Notes. All data embedded inline. Dark mode via `prefers-color-scheme`. Zero external dependencies.

### Step 2 — Flashcard data (501 cards)
Cards stored in chunked arrays `FC_A`, `FC_B`, `FC_C`, `FC_D` concatenated into `FC`. Each card: `{t, q, a, col}` (category, question, answer, colour). Dynamic counts via `FC.length` — no hardcoded numbers.

### Step 3 — Quiz data (100 questions)
Questions in chunked arrays `QS_A`, `QS_B`. Each question: `{d, dn, q, opts, ans, exp}` (domain, domain name, question, options array, correct index, explanation). 20 per domain verified programmatically.

### Step 4 — Keyboard shortcuts
Global `keydown` listener. Flashcard tab: `Space` = flip, `→` = mark known, `←` = mark missed. Quiz tab: `1–4` = select option, `Enter/Space` = next question. Disabled inside `<textarea>` and `<input>`.

### Step 5 — Study streak tracker
Reads `grc-streak` and `grc-streak-last` from localStorage. Compares today's ISO date string against yesterday's — increments streak on consecutive days, resets on gap. Displayed on Home tab with motivational message.

### Step 6 — Flashcard keyword search
Search input filters `getPool()` in real-time against both question and answer text (case-insensitive). Match count updates live. Integrates with existing category filter — both can be active simultaneously.

### Step 7 — Score trend chart
Pure inline SVG sparkline. Quiz scores stored in `grc-score-hist` (last 20 results, `{t, s}`). SVG `<polyline>` for the trend line, `<polygon>` for area fill, `<line>` for the 75% pass threshold. No chart libraries.

### Step 8 — Exam readiness score
Composite score: 40% flashcard mastery + 60% latest quiz score. Colour-coded bar: green ≥75%, amber ≥55%, red <55%. Only shown after first data exists. Updates live when cards or quiz results change.

### Step 9 — Timed exam simulator
Draws 150 questions at random from `QS` (with repeats to fill). 14,400-second countdown. Answers stored client-side, no feedback shown mid-exam. On submit: overall %, pass/fail, per-domain breakdown, missed question review. Retake button resets everything.

### Step 10 — Spaced repetition (SM-2)
SM-2 algorithm: `ef` (ease factor, min 1.3), `interval` (days), `due` (day number). On `✓`: quality=4, interval grows by EF. On `✗`: quality=2, resets to 1 day. "Due today" mode surfaces all cards where `due ≤ today`. Data stored in `grc-sr` localStorage key.

### Step 11 — Resource links tab
Curated links: ISACA/CISA official resources, ISO 27001/27002, NIST CSF 2.0/RMF/SP 800-53, Canadian PIPEDA/Bill C-27/CCCS, SOC 2/PCI DSS/MITRE ATT&CK, and study tools. Opens in new tab.

---

## Technical Notes

- **File**: Single self-contained HTML, ~321 KB
- **Storage**: `localStorage` only — nothing leaves the browser
- **Keys used**: `grc-tab`, `grc-fc-known`, `grc-qz-best`, `grc-notes`, `grc-first-visit`, `grc-streak`, `grc-streak-last`, `grc-score-hist`, `grc-sr`
- **Theming**: CSS custom properties, automatic dark/light via `prefers-color-scheme`
- **Charts**: Inline SVG, no external libraries
- **Compatibility**: Any modern browser. Works offline after first load.

---

## Certifications Being Pursued

- **CISA** — Certified Information Systems Auditor (ISACA)
- **ISO 27001 Lead Implementer** (PECB)

Target market: Canadian MSSPs and GRC-focused roles.

---

## License

MIT — free to use, fork, and adapt for your own exam prep.

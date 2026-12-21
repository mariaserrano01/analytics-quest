# Analytics Quest — test report

**Run date:** 20 December 2026 · **Environment:** macOS (Darwin 27.3.0),
Python 3.10.9 (anaconda), pandas 1.5.3, SQLite 3.x via `sqlite3`,
jsonschema (Draft 2020-12), JavaScriptCore via `osascript -l JavaScript`.
Node.js was not available on this machine; the JS suite runs in
JavaScriptCore — the same engine family Scriptable uses on iOS.

Format per `Acceptance_Tests.md` §7. **A static review is not execution; a
Mac run is not a device check.** Device checks remain pending until the
script runs on the iPhone.

## Run 1 — package validator (`Validate_Deck.py`, bundled demo)

Command: `python3 -I package/Analytics_Quest/Validate_Deck.py` → all PASS.

| Check | Items | Result |
|---|---:|---|
| JSON Schema and cross-field checks | 30 | PASS |
| Authored numerical fixtures | 7 | PASS |
| SQL fixtures executed in SQLite (not PostgreSQL) | 6 | PASS |
| Fixed Python/pandas fixtures executed | 6 | PASS |
| Malformed schema cases rejected | 4 | PASS |
| Empty assessment/access template | 1 | PASS |
| Campaign Lab dataset/calculation checks | 4 | PASS |

## Run 2 — Campaign Lab deck (structure/provenance mode)

Command: `python3 -I package/Analytics_Quest/Validate_Deck.py content/Campaign_Lab_Deck.json`
→ `PASS: JSON Schema and cross-field checks (5)`.

## Run 3 — core logic suite (`tests/run_tests.js`)

Command: `osascript -l JavaScript tests/run_tests.js "$PWD"` →
**48 passed, 0 failed (ALL PASS)**. Evidence: terminal output, this session.

| Acceptance ID | What was checked | Result |
|---|---|---|
| S01 (proxy) | Round selection is pure — repeated selection with identical inputs returns identical rounds and mutates nothing. The widget renders from this pure path | PASS (logic) |
| S02 | Saved day+mode session reused with position; new day creates a new one | PASS (logic) |
| S03–S06 | Box transitions: Good from −1→0 (+1d), Good 0→1 (+3d), Easy −1→1 (+3d), Again→−1 (+1d, lapse); Hard decrement; Easy cap at box 5 (60d) | PASS |
| S07 | Hint/reveal before an objective attempt caps grade at Hard; UI grade set restricted; self-graded open cards keep all four ratings | PASS |
| S08 | Replayed (day, card) completion changes nothing; XP idempotent | PASS |
| S09 | Repeat in another mode same day: no second reward | PASS |
| S11 | Import merge: higher revision replaces content, lower kept, missing cards never deleted, history untouched | PASS |
| S12 | Corrupt/inconsistent decks rejected (dup IDs, missing tolerance, unresolved choice, unknown source, junk JSON) | PASS |
| S13 | Fewer than five eligible → shorter round, no filler | PASS |
| S14 | Calendar-day arithmetic across US DST; repeated day key cannot duplicate rewards | PASS |
| S15 | Practice events: recorded separately, 0 XP, schedule untouched | PASS |
| C01 | Demo deck + Campaign Lab deck pass the on-device structural validator | PASS |
| C06 | Numeric tolerance honored; `,` decimals and `%` accepted | PASS |
| E01 | Canvas quiz + Apple copy = one assessment, linked, status preserved | PASS |
| E02 | "Quiz 1" in two courses stays two assessments | PASS |
| E03 | Stale Apple copy → discrepancy recorded as evidence, registry value kept, needs_review | PASS |
| E04 | Conflict/unresolved → "date needs review", no unqualified countdown | PASS |
| E05 | Basis labeled Due/Starts; days round up; hours/minutes under 24h; no seconds | PASS |
| E06 | Date-only → day-level countdown, "Today — time not provided", no invented time | PASS |
| E07 | Same instant: Bogotá/Chicago differ in winter (CST), agree in summer | PASS |
| E12 | Exam scope: only scoped concepts, exclusions honored | PASS |
| E13 | Assessment without scope → zero cards (gap surfaced, no filler) | PASS |
| E14 | Event missing from window ≠ cancelled | PASS |
| — | Ambiguous multi-candidate link → review, not merge; candidates idempotent; non-exam events ignored; stale-evidence flag; pin override; level thresholds; weekly active days; well-practiced heuristic; concept dedupe; unseen caps (2 normal / 5 first); due cap 3 oldest-first; code-card preference; suspended cards excluded | PASS |

## Not run (honest gaps)

| Check | Why | Owner / next step |
|---|---|---|
| D01–D09 (device/experience) | Requires the iPhone: widget legibility, tap-to-card deep link, offline, VoiceOver/Dynamic Type, persistence after force-quit (S10), failed-write banner (S16), backup restore on device | María Camila installs per `INSTALL.md`; walk through §7 of the guide |
| Scriptable API behavior on the installed release | `UITable.reload`, `DocumentPicker.exportString`, `WebView.evaluateJavaScript` bridge, `Calendar.forEvents` permission flow are implemented per documentation but not yet exercised on-device | First device run |
| E-checks involving real calendars (E08–E11, E15–E18) | Logic is implemented and unit-tested with fixtures; real Canvas/Apple evidence does not exist in this session | After Canvas connection + first on-device calendar read |
| R execution | No R runtime here; R cards remain "reviewed, not executed" | Optional; not blocking |
| C04 (equivalent SQL accepted) | By design: open code answers are self-checked against the worked solution with "equivalent correct answers count" wording; no automated semantic grader in v1 | Working as specified |
| Learning outcomes, reduced scrolling | Not measurable from a build; requires usage data | Post-install, user-supplied |

## Verdict

All checks that can run off-device pass. The build is ready for its first
device walkthrough; nothing is claimed installed, synchronized, or
learning-effective.

---

## Addendum — build 2 (v1.1.0, 21 Dec 2026)

Environment unchanged (macOS, JavaScriptCore via `osascript`, Python 3.10.9).

| Check | Result |
|---|---|
| Core logic suite (`tests/run_tests.js`) after redesign + vault/exams changes | **48 / 48 PASS** |
| Inner WebView script parse (`tests/check_webview_script.js`), incl. highlighter regexes | **PASS** (10,807 chars) |
| `Validate_Deck.py content/Formula_Deck.json` | **PASS** (10 cards) |
| `Validate_Deck.py content/deck_merged.json` (demo + formulas) | **PASS** (40 cards) |
| Review page first paint with embedded init VM, real WebKit (no bridge) | **PASS** — card renders with buttons |
| SQL code card: table + mini-editor + syntax coloring, real WebKit | **PASS** (visual) |
| Formula Vault screen render (kept/learning/new), real WebKit | **PASS** (visual) |
| Exams hub render (countdown, readiness bar, stale/time-not-provided flags), real WebKit | **PASS** (visual) |

**Fix shipped for the device-reported blank screen**: first paint is now
embedded in the page HTML (no handshake needed); host bridge errors raise a
visible alert; sheet dismissal races the event wait so the script ends
cleanly.

**Still not run (needs the iPhone)**: D01–D09 device checks on v1.1.0,
vault drill / exam train taps on device, widget rendering of the Arcade
theme (hearts, LEVEL bar, chrome dots), the blank-screen fix itself on the
reporting device.

## Hi, I'm Vadym — I test software, and I look for the failures that don't announce themselves

The bugs that cost the most are not the ones that crash. They are the ones where a job
logs `executed successfully` every hour and writes nothing, and nobody notices for three
months. Finding those is the work I care about: reproducing them, proving the cause
instead of guessing it, and leaving a test behind so they cannot come back quietly.

Everything below runs in production — on a VPS and a home server — and I am the one who
gets paged when it breaks.

---

### A defect worth reading about

**[An hourly aggregation job that silently wrote nothing for 104 days](https://github.com/simclup-dev/model-work-system/blob/main/examples/bug-report-hourly-aggregation-window.md)**

The raw data table was current to the minute. The derived statistics had not gained a row
since May. The scheduler logged success every hour, there was no exception and no failed
unit, so no monitor could tell it from a healthy job.

Root cause: a timestamp column stored as `TEXT` in UTC, compared against a boundary built
in local time. `WHERE ts >= ?` is a string comparison, so the same instant in two
spellings gave opposite answers — `2026-09-07T09:00:00+03:00` sorts *above*
`2026-09-07T07:00:50+00:00` while being two hours earlier. The window was always empty.

| | |
|---|---|
| Reproduced before fixing | 7 of 12 new tests fail against the pre-fix code |
| Root cause proven | same instant, two spellings: 0 rows vs 130 rows |
| Fixed and verified in production | first row written in 104 days, then one per hour |
| Recovered | derived tables rebuilt 141 → 2,455 rows; 301,683 raw records untouched |
| Second defect found in the same area | the recovery script pointed at a decommissioned host and exited `0` when it found nothing |

The full report is written in the standard form — preconditions, steps, expected/actual,
environment, severity, evidence.

---

### Selected work

| Project | What it demonstrates |
|---|---|
| **[model-work-system](https://github.com/simclup-dev/model-work-system)** | A verification method with a **measured baseline** (37/105 checks, 3 repetitions, 2.8 pp spread — so any "improvement" under ~3 pp is noise). 82 tests, CI on Python 3.11–3.13. The suite was checked against **nine deliberately introduced defects**; all nine were caught — including two of my own tests that turned out to be worthless until I broke the code to check. |
| **[p2p-monitor](https://github.com/simclup-dev/p2p-monitor)** | The defect above, plus the regression tests and CI that closed it. Also a credential guard that fails the build if a token-shaped literal appears anywhere in the tree — added after a hard-coded fallback token turned out to belong to a *different* service, so two processes silently split one bot's traffic. |
| **[wow-ah-tracker](https://github.com/simclup-dev/wow-ah-tracker)** | Reliability measured rather than claimed: 1,773 collection sweeps, **1,761 clean**, 21 failed polls out of 308,525 — read straight out of the run log the collector keeps, with the SQL to reproduce every figure in the README. |
| **[subscription-tracker](https://github.com/simclup-dev/subscription-tracker)** | Knowing what a system *cannot* do and saying so: one of four integrations is genuinely automatic, and the README explains why the other three cannot be, instead of hiding it behind a polling loop. |
| **[storyteller-reader](https://github.com/simclup-dev/storyteller-reader)** | ~9,750 lines of vanilla JS: an offline-first PWA with word-level audio/text synchronisation. Timing bugs here are measured in tens of milliseconds and are only reproducible during playback. |

---

### How I work

- **Acceptance criteria before code.** What would prove this is done, and what would prove it isn't.
- **Evidence over assertion.** "It works" is not a result. A log line, a query, a runtime check is.
- **`unknown` is a valid verdict** and never counted as a pass. A check that wasn't run is not a check that passed.
- **A test that has never failed hasn't been shown to work.** I break the code on purpose to see whether the suite notices.
- **Defects get written down** so the same failure isn't rediscovered a year later.

If you work in QA, the vocabulary maps directly: acceptance criteria, test execution with
evidence, exit criteria, defect knowledge base, test case with an expected result.

---

### Stack

Python · pytest · SQL / SQLite · REST APIs · Linux · Docker · GitHub Actions · Git ·
JavaScript · Flask · Telegram Bot API · n8n

**Honest note:** these are my own production systems, not commercial projects — I have no
paid QA experience yet. What they show is method, and that everything here has had to keep
working after the demo.

# Go Go Gone — Vehicle AI Milestone (2026-12-10)

Live game (production, untouched by this milestone): https://willowy-malasada-2c1613.netlify.app/

## What changed (staging only)
- Traffic personalities identified: blue sedan steady, yellow taxi cut, red coupe rush, orange van brake, purple pickup switchback, green hatchback yield, cop patrol/chase, deer, rival Whale.
- Per-driver merge durations, smooth in-lane swerve with unique amplitude/rate/phase, steady speed wave, taxi warning so lane changes no longer teleport-feel.
- Cop: accel-limited steering, rare settled patrol lane changes with cooldown, smooth accel to cruise, capped chase steering, capped extrapolation.
- Speed ramp: Endless unchanged; tour/practice/online extra ramp capped; ranked unchanged for replay parity.
- Sponsor billboard preserved from live (sponsor-billboard.js restored into staging).

## Verification / caveats
- node --check patched files OK; simulation sync OK; local staging served 200, billboard script 200.
- Netlify staging deploy hung >14 min and was killed. Production untouched.
- Needs Kenn playtest on staging + replay fixture re-record before any production release. One pre-existing test failure (missing esbuild) and one replay fixture invalidated by behavior change.
- Skynet playtest: died 4,767m, findings include no guest play, twitchy keyboard steering, traffic walls — next tasks in council loop.

## Council loop
DeepSeek research -> ChatGPT -> Grok -> Gemini tasks -> Skynet implements/verifies -> next task. Endless mode is the focus; learnings apply to tour/ranked/practice later.

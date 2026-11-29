# ONBOARDING_PLAN — על זה
Slogan: אנחנו כאן לדאוג לך ולהיות על זה
## App profile
Daily health log (pulse, sleep, steps, water, weight, coffee) — single-page web app, Hebrew RTL, free, local-only storage, no permissions.
## Transformation
BEFORE: numbers scattered in notes, forgets to log, apps feel complicated, quits after a week.
AFTER: all metrics on one screen, logging in two taps, daily total/average automatic.
## Blueprint (design page: onboard/index.html)
1 Welcome · 2 Goals (multi-select) · 3 Pains (multi) · 4 Relate swipe · 5 Personalised solution · 6 Comparison vs notes · 7 Preferences (pick ≥3 metrics) · 8 Processing · 9 Demo: log 3 values · 10 Result + copy-to-share · 11 End (design page only)
Skipped: social proof (no real reviews yet), permission priming (app uses none), account gate (local-only), paywall (free app).
## Implementation
- Integrated into app/index.html (opens from the coolbuble intro's "התחל לעקוב"; first launch only, flag `madadim-onb-done`).
- Finish: keeps only the chosen metrics (goal first) → `madadim-setup`; demo logs become today's entries (note "מההיכרות").
- Skip link on the welcome screen → app with sample data.
- Reset: "אפס והתחל את ההיכרות מחדש" link at the bottom of the app.
- Standalone design page still at onboard/index.html.

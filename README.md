# על זה — fitapp

> אנחנו כאן לדאוג לך ולהיות על זה

A daily health log: heart rate, sleep, steps, water, weight and coffee. Hebrew, RTL, mobile-first. Everything lives in a single `index.html` with no dependencies or build step.

## What's inside
- **Opening screen (coolbuble):** a glass bubble you swipe up, then balls float out of it.
- **Onboarding (goodonboarding):** pick a goal, what gets in the way, swipe cards, pick metrics, then a demo where you log 3 real measurements. At the end the app opens with your own metrics and entries.
- **Card carousel (carousel):** at rest the side cards are dust; when you swipe they fold with a rainbow rim.
- **Card design (bubblenev):** smoked glass, an iridescent rim, and a soap bubble with each metric's icon.
- **Bottom bar (applebar):** a glass pill that stretches to full width, search through entries, and the add-measurement button.
- **gwebapp rules:** one primary color, 8px spacing, 44px tap targets, empty states, plain-language errors, Undo.
- **Dark mode only:** the app is always dark, whatever the device setting.

## Running it
Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Branch: `main`, folder `/`).

## Data
Entries are saved in the browser's `localStorage` only. To start over, use the "אפס והתחל את ההיכרות מחדש" link at the bottom of the app.

The onboarding plan is in `ONBOARDING_PLAN.md`.

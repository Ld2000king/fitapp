# על זה — fitapp

<img src="assets/logo.png" alt="על זה" width="160">

> אנחנו כאן לדאוג לך ולהיות על זה

A daily health log: heart rate, sleep, steps, water, weight and coffee. Hebrew, RTL, mobile-first. Everything lives in a single `index.html` with no dependencies or build step.

## What's inside
- **Opening screen (coolbuble):** a glass bubble you swipe up, then balls float out of it.
- **Onboarding (goodonboarding, mandatory):** pick a goal, what gets in the way, swipe cards, pick metrics, then a demo where you log 3 real measurements. At the end the app opens with your own metrics and entries.
- **Card carousel (carousel):** at rest the side cards are dust; when you swipe they fold with a rainbow rim.
- **Card design (bubblenev):** smoked glass, an iridescent rim, and a soap bubble with each metric's icon.
- **Bottom bar (applebar):** a glass pill that stretches to full width, with the logo and the add-measurement button.
- **Weekly challenge:** the "אתגר" button in the bottom bar. Each person sees how many daily goals they met this week (Sunday to Saturday), copies an invite with a challenge code to send a friend, and pastes the code they get back. The table shows who leads the week. There's no server: the comparison is as fresh as the last code each person sent. On GitHub Pages the invite also includes a link that adds the friend automatically.
- **Daily goals:** heart rate and weight, at least one measurement; sleep, 7 hours; steps, 8,000; water, 2 liters; coffee, up to 3 cups.
- **gwebapp rules:** one primary color, 8px spacing, 44px tap targets, empty states, plain-language errors, Undo.
- **Dark mode only:** the app is always dark, whatever the device setting.

## Running it
Open `index.html` in a browser, or turn on GitHub Pages (Settings → Pages → Branch: `main`, folder `/`).

## Data
The app starts empty, with no sample data. Entries are saved in the browser's `localStorage` only. To start over, use the "אפס והתחל את ההיכרות מחדש" link at the bottom of the app.

The onboarding plan is in `ONBOARDING_PLAN.md`.

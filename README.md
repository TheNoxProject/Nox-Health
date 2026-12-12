# Nox Health

A private, fully offline health and preventive self-check tracker for Android. Everything you record stays on your phone. The app has no internet permission, no accounts and no cloud sync.

Built with Vite, React and TypeScript, and packaged into an Android APK with Capacitor and GitHub Actions.

Developed by Priyam Rai.

## Features

- **29 ready-made modules:** self-exams (breast, testicular, skin and mole, oral, full body), cycle tracking (period, ovulation, PMS, PCOS, menopause), screenings (blood panel, cervical, mammogram, prostate, ECG, bone density), vitals (blood pressure, glucose, weight, temperature), symptom logs (headache, mood, digestion, allergy), medicines and doctor notes.
- **Custom modules:** build your own tracker with your own fields and pick from 100 hand-drawn icons.
- **Today tab:** active episodes, medicine "Taken" buttons, due and pinned quick actions, and a feed of what you logged today.
- **Reminders that work with the app closed:** set per module, with a day-before heads-up, a due-day alert and follow-ups (see below).
- **Doctor Brief:** a printable summary of your records.
- **Encrypted backup:** export and restore a passphrase-protected JSON file.
- **Privacy tools:** PIN lock, panic gestures, screenshot shield, app disguise (name and icon), and 8 themes.

## Reminders

Open Settings → Reminders.

| Option | What it does |
| --- | --- |
| Reminders | Master switch. Asks for notification permission the first time. |
| Reminder time | Time of day for every reminder. |
| A day before | Optional heads-up the day before something is due. |
| On the due day | Always on. |
| Remind daily, then stop | Follow-ups for N total days (default 5), then it silences itself. |
| Keep reminding until I ignore it | Daily until you log it or tap Ignore (up to 30 days). |
| Lock screen | Hide details on the lock screen (default), show full text, or always generic ("Nox: A check-in is waiting."). |
| Per module | Turn reminders on or off for each module and see the next reminder date. |

How due dates work: the next reminder is your last entry plus the module's check interval (for example, a breast self-exam logged today is due again in 30 days). Medicines get a daily reminder while a course has doses left.

Every notification has an **Ignore** button, and the Today tab has one too. Logging the check also ends the round.

Android limits how many alarms an app can hold, so Nox schedules the nearest 400 and refreshes them each time you open the app.

## Privacy and permissions

- No `INTERNET`, `ACCESS_NETWORK_STATE` or `ACCESS_WIFI_STATE` permission. The build fails if any of them appears in the APK.
- Content Security Policy blocks all network connections (`connect-src 'none'`).
- `scripts/audit-offline.mjs` scans the source for network calls and runs in CI.
- Reminders add these Android permissions: notifications, exact alarms and a boot receiver (so reminders survive a restart). The biometric lock may add `USE_BIOMETRIC`.
- Android backup is switched off for the app.

## Repository layout

```
.
├── nox-health-source.zip          Source code, unpacked by the workflow
├── .github/workflows/build.yml    Builds and signs the APK
└── README.md
```

Inside the ZIP:

```
src/                  React app (components, lib, services, state, tests)
native/android/       Java plugins and Android resources
scripts/              audit-offline.mjs and prepare-android.mjs
capacitor.config.ts   Capacitor settings
```

## Building the APK on GitHub

1. Keep the repository **private** (see signing below).
2. Put `nox-health-source.zip` and `.github/workflows/build.yml` in the repo. A push to `main` starts the build, or run it from the Actions tab.
3. The workflow unpacks the ZIP, installs with bun, runs the offline audit, type check and tests, builds the web app, generates the Android project, signs the APK and checks its permissions.
4. Download the `Nox-Health-APK` artifact from the finished run and install `Nox-Health.apk` on your phone.

Toolchain: Node 24, bun, Java 21.

### Signing

- If the repo secrets `KEYSTORE_B64` and `KS_PASS` exist, the workflow signs with that key (alias `android`).
- If they don't, it creates a new keystore and publishes a `SECRETS-TO-COPY` artifact plus a run summary containing both values. Save them as repo secrets so every later build uses the same key and the app can update in place.
- Anyone who can read the artifact or the repo can read these values, so keep the repo private and delete the artifact once saved.

## Updating the app

Replace `nox-health-source.zip` at the repo root with the new one, commit, and let the workflow run.

## Local development

```
bun install
bun run dev          # web preview
bun run typecheck
bun run test
bun run audit:offline
bun run build
```

Phone reminders, the biometric lock and the screenshot shield only work in the Android app, not in a browser.

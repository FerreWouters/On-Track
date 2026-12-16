# On Track: rules for every change

These rules apply to all future changes in this repo. They protect saved user data and the way the app is deployed.

## 1. Never break saved data

- Never rename these localStorage keys: `vakkenmeter-v1` (`LOCAL_KEY`), `vakkenmeter-ui` (`UI_KEY`) and `vakkenmeter-lang` (`LANG_KEY`). The old "vakkenmeter" name is intentional: existing data on users' devices is stored under these keys.
- Don't change the backup format. A backup is JSON shaped like
  `{"app": "ontrack", "versie": 1, "gemaakt": "<ISO date>", "docs": {...}}`,
  where `docs` maps paths (`config/app`, `semesters/<id>`, `semesters/<id>/vakken/<id>`) to objects. Existing backup files must keep restoring, and new backups must stay readable by the current import code (`importBackup` in `index.html`).

## 2. Every text in both Dutch and English

- Every user-visible text (labels, buttons, hints, toasts, placeholders, aria-labels, confirm dialogs) needs a Dutch and an English version, written with the `T(nl, en)` helper, for example `T("Back-up gedownload", "Backup downloaded")`.
- Dutch comes first, English second. Never add a text in only one language.

## 3. Single index.html, no build step

- The app lives in a single `index.html` with its HTML, CSS and JavaScript inline. GitHub Pages serves the files exactly as they are in the repo.
- No build step, bundler, framework, npm package or transpiler, and no splitting the app into extra JS or CSS files.
- The existing supporting files (`sw.js`, `manifest.webmanifest`, `favicon.ico`, `icons/`) stay as they are; they are part of the PWA, not app code.

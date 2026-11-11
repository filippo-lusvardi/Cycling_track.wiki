# Development

Needs **Node.js 22**.

```bash
cp .env.example .env.local   # fill in a Firebase project, see Self-Hosting
npm install                  # Ubuntu's npm 9 crashes on this project: use `npx npm@10 install` instead
npm run dev                  # http://localhost:5173
```

| Command | What it does |
|---|---|
| `npm run dev` | Development server with live reload |
| `npm run build` | Type-check and build the production site into `dist/` |
| `npm run preview` | Serve the production build locally (includes offline/PWA behaviour) |
| `npm test` | Unit tests (Vitest) |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |
| `npm run icons` | Regenerate the app icons from `assets/icon-source.png` |

To develop without touching a real project, run `firebase emulators:start` and start the app with `VITE_USE_EMULATORS=1 npm run dev`.

`.npmrc` sets `legacy-peer-deps=true` on purpose: npm's peer resolver crashes on this dependency tree.

## Project layout

```
src/
  routes/        pages (file-based TanStack Router; routeTree.gen.ts is generated)
  components/    UI pieces: tree, garden, forest, nav (the typing line), course, gear, charts, maps…
  hooks/         React hooks
  lib/           logic, mostly pure and tested: intervals.icu client, Firebase (firebase, cloud, account),
                 readiness, tree, segment engine, ask-*.ts (the typing line), plan/, course/, native/ (FIT files)
  test/          test setup and fixtures
public/          icons
firestore.rules  security rules; firestore.indexes.json
```

Most logic in `src/lib` is pure, and has a `.test.ts` beside it. Internal storage keys still start with `cadence_`, from the app's first name: don't rename them, or existing devices lose their data.

## Contributing

Issues and pull requests are welcome. Contributions are accepted under the project's licence: GPL-3.0-or-later, with the additional permission for the Garmin FIT SDK (see `LICENSE` and `LICENSE-FIT-EXCEPTION`).

The UI is in English and Italian: every string goes through `t("English", "Italiano")` from `src/lib/i18n.ts`.

## Licence notes

Cirmolo uses Garmin's FIT SDK (`@garmin/fitsdk`), which isn't open source. Its licence forbids distributing it under terms that would require its source to be published, which plain GPL would do for the built bundle. `LICENSE-FIT-EXCEPTION` grants the additional permission (GPLv3 section 7) that makes the combination fine. If you replace the SDK with an open FIT library, the exception is no longer needed.

Each build lists the licences of its third-party components in `dist/licenses.txt`, linked from the footer.

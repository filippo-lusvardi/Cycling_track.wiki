# Self-Hosting

Cirmolo is a static site plus a free Firebase project for accounts. Both parts below are free.

## Firebase (once)

1. [console.firebase.google.com](https://console.firebase.google.com) → **Add project**.
2. **Authentication → Sign-in method → Email/Password**: enable.
3. **Firestore Database → Create database** (production mode, a European region).
4. **Project settings → Your apps → Web app**: register it, then copy `.env.example` to `.env.local` and fill in `apiKey`, `authDomain`, `projectId` and `appId`:

   ```bash
   VITE_FIREBASE_API_KEY=…
   VITE_FIREBASE_AUTH_DOMAIN=…firebaseapp.com
   VITE_FIREBASE_PROJECT_ID=…
   VITE_FIREBASE_APP_ID=…
   ```

   These values aren't secret (every Firebase web app ships them); the security rules protect the data.
5. Set your project id in `.firebaserc`, then deploy the security rules and indexes:

   ```bash
   npm i -g firebase-tools
   firebase login
   firebase deploy --only firestore
   ```

6. **Authentication → Settings → Authorized domains**: add your site's address (e.g. `cirmolo-xxxx.pages.dev`).
   Speed measurements (custom traces only) appear under **Performance** in the Firebase console by themselves, about a day after the first visits.
7. Put your own name and contact email at the top of `src/routes/privacy.tsx`. The privacy notice names whoever runs the copy as responsible for the account data.

## Cloudflare Pages

1. Fork the repository on GitHub.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git** → pick your fork.
3. Build settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Output directory: `dist`
   - Environment variables: `NODE_VERSION` = `22`, plus the four `VITE_FIREBASE_*` values
4. **Save and Deploy**. You get an address like `https://cirmolo-xxxx.pages.dev`. Every push to `main` redeploys by itself, and installed copies pick up the update.

No redirect rules are needed: Cloudflare Pages serves the app for every path, so links like `/rides/123` work when opened directly. Don't add a `/* /index.html 200` rule: it can make Pages return the page instead of the app's manifest and service worker, and then the app can't be installed.

## Licence

A copy you host, modified or not, is under the GPL. Keep the **Source code** link in the footer pointing to your own source. See [[Development]].

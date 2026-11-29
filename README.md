# VCKAIA

A student-focused public site for the Vidyartha College Artificial Intelligence Association. The frontend is React, TypeScript, and Vite. Firebase Authentication, Firestore, and callable Cloud Functions provide the live member, competition, quiz, and publishing features.

## Run locally

```sh
npm install
Copy-Item .env.example .env.local
npm run dev
```

The public site displays a setup notice until Firebase is configured. No forms report a successful write while their backend is unavailable.

## Pages and hosting

The site has dedicated Home, Events, Competitions, Quick Quiz, AI Stories, Showcase, About, AI Desk, Member Portal (`/profile`), and Admin routes. The member portal includes quiz stats, the member leaderboard, a click-to-play Google AI lesson, a date-selectable AI learning calendar, a sourced AI history timeline, a beginner-to-project learning path with locally saved progress, and free tutorials. Its English/Sinhala language control only changes the portal content; the separate Quick Quiz control only translates the questions and answer choices. GitHub Pages serves the routes under `/VCKAIA/` and publishes an SPA fallback; Vercel serves the same routes from `/` using `vercel.json`.

The Quick Quiz falls back to a six-question beginner practice round if Firebase Functions or published quiz content is unavailable. Practice scores are local only and never enter the leaderboard. Quiz editors can add optional Sinhala question and answer-choice translations to published questions; untranslated questions remain in English. For live questions and scoring, deploy Functions and publish questions from the admin dashboard.

## Configure Firebase

Use Node.js 22 for deploying Cloud Functions.

1. Create or select a Firebase project. In **Project settings → General → Your apps**, create a web app and copy its public web configuration to `.env.local` using the variable names in `.env.example`. The web API key identifies the project; do not put server secrets in `VITE_` variables.
2. Enable **Email/Password** and **Google** providers in Firebase Authentication. Under **Authentication → Settings → Authorized domains**, make sure `vckaia.github.io`, `vckaia.vercel.app`, and `vckaia.firebaseapp.com` are listed. Google sign-in reports the exact current hostname if one is missing. For Firebase's Google provider, use the project's configured web client and authorized redirect URI shown in the Firebase console.
3. Install and deploy the functions and Firestore policies. Cloud Functions require the Firebase project to use the **Blaze** plan:

   ```sh
   npm --prefix functions install
   npm --prefix functions run build
   npx firebase-tools login
   npx firebase-tools use <your-firebase-project-id>
   npx firebase-tools deploy --only firestore:rules,firestore:indexes,functions
   ```

4. Create an account through the public site and sign in once so its `profiles/{uid}` document is created. As the Firebase project owner, open **Firestore Database → profiles → your UID document** and change only your own `role` from `member` to `owner`. This is a one-time bootstrap; never expose owner provisioning as a public endpoint. Open `/VCKAIA/admin`; owners can grant `editor`, `admin`, and `owner` roles from its Members tab. The public site only shows the admin dashboard link to users with an elevated role; the dashboard's **Public website** link switches back to the public site.
5. GitHub Pages deploys automatically from `main` using `.github/workflows/pages.yml`. The Firebase web config is provided through the repository's Actions variables. The public URL is `https://vckaia.github.io/VCKAIA/`. The workflow publishes a `404.html` fallback for direct category routes. For Vercel, add `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, and `VITE_FIREBASE_APP_ID` to the project's **Settings → Environment Variables** for Production, then redeploy; the values are in your local `.env.local`. Add the Vercel production domain (for example, `vckaia.vercel.app`) to **Firebase Console → Authentication → Settings → Authorized domains** before using Google sign-in there. Vercel uses `vercel.json` to serve the SPA on direct route requests. Google sign-in falls back to a same-tab redirect when a browser blocks popups.

Firebase Hosting is also configured for `https://vckaia.web.app` and remains an optional free static-hosting alternative. Hosting and Firestore are deployed. Member authentication and regular member-profile creation use Firebase Auth and Firestore directly; quiz scoring, leaderboards, admin moderation/role management, competition results, and the AI desk require Cloud Functions, which could not be deployed until the Firebase project is upgraded to Blaze.

The Functions use the default `us-central1` region. Firestore rules keep team contact details private, expose only published site content and aggregate quiz standings, and restrict role changes, scoring, moderation, and results to authenticated server-side functions. New accounts always receive the regular `member` role.

## Gemini AI desk (optional)

The API key is used only by the callable Cloud Function:

```sh
npx firebase-tools functions:secrets:set GEMINI_API_KEY
npx firebase-tools deploy --only functions:vckaiaAssistant
```

The assistant requires a signed-in member, uses published VCKAIA content as context, and limits each account to 20 requests per hour. If the secret is unset or Gemini is unavailable, the function returns an error rather than simulating a response. Apply provider quotas and billing controls before public launch.

## Optional Cloudinary images

Set `VITE_CLOUDINARY_CLOUD_NAME` and `VITE_CLOUDINARY_UPLOAD_PRESET` in the frontend environment to enable optional cover-image uploads for member submissions and admin content. Use an unsigned preset with strict file type/size limits and an upload folder in Cloudinary; the website accepts JPEG, PNG, and WebP files up to 5 MB. Without those values, the image controls remain disabled and text publishing still works. The shared `xrmtii84` cloud appears to be a test environment, so configure the intended production cloud explicitly rather than relying on that value.

## Admin portal

`/VCKAIA/admin` provides role-gated management for events, competition series, team registrations, competition results, quiz questions, submissions, content, and member roles. Inter-school teams register without accounts; quiz answers are checked server-side; member submissions are private until approved. Keep owner bootstrap and Firebase project credentials restricted to trusted maintainers.

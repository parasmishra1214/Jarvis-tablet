# J.A.R.V.I.S. Tablet PWA

A tablet-first installable web app starter. No Android Studio or PC required to use it.

## Files
- `index.html`: HUD, chat, microphone, speech output, API configuration
- `manifest.webmanifest`: installable web-app metadata
- `sw.js`: basic offline caching for the app shell
- `icons/jarvis.svg`: app icon

## Publish from your Android tablet using GitHub Pages
1. Sign in to GitHub in your tablet browser.
2. Create a **public** repository named `jarvis-tablet` (GitHub Free Pages sites need a public repo).
3. Open the repository, choose **Add file → Create new file**.
4. Create `index.html`, paste the complete contents of this project's `index.html`, and commit.
5. Repeat for `manifest.webmanifest`, `sw.js`, and `icons/jarvis.svg` (create the `icons` folder as part of the filename).
6. In repository **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, then Save.
7. Wait for the Pages deployment to finish. The site URL will be `https://YOUR-USERNAME.github.io/jarvis-tablet/`.

GitHub Pages publishes static files and does not run server-side code. Never put API keys in repository files. This app asks for a key at runtime and stores it in the browser's local storage for personal testing. That is not secure against someone with access to the browser/device. A browser-only app also exposes the key to its own JavaScript runtime. Use provider limits and never publish/share a configured key. For a safer public app, add a server-side proxy (which requires hosting and careful secret management).

## Install on Android
1. Open the published HTTPS URL in Chrome on the tablet.
2. Open Chrome's menu (three dots).
3. Tap **Install app** or **Add to Home screen**, then confirm.
4. Launch JARVIS from the home screen.

## Use
1. Open CONFIG.
2. Enter an HTTPS OpenAI-compatible chat-completions endpoint, a currently supported model ID, and your provider API key.
3. Save configuration.
4. Type a message or tap MIC. Grant microphone permission when prompted.
5. The app asks the AI to answer in the language used. Speech recognition and voice availability depend on the browser and installed language services.

Default endpoint: `https://openrouter.ai/api/v1/chat/completions`
Default model field: `openrouter/free` (provider availability/limits can change; choose a current model ID in the provider dashboard if it stops working).

## Limitations
- No always-on wake word; Android/browser background microphone restrictions prevent reliable always-listening operation.
- No unrestricted control of other Android apps or system settings.
- Voice recognition uses browser speech APIs, which vary by browser/device.
- The API key is not safely hidden in a client-only app. Do not treat this prototype as production-secure.
- GitHub Pages repositories/sites are public when using the free plan; do not commit personal data or secrets.

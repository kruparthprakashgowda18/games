# Fire round buzzer

The site is static on GitHub Pages. Firebase Realtime Database synchronizes host and player screens; players do not see a sign-in screen. Firebase anonymous authentication runs in the background so the host can control the room and only one buzz can win each round.

## Firebase setup

1. Create a Firebase project and register a Web app.
2. In **Authentication → Sign-in method**, enable **Anonymous**.
3. Create a **Realtime Database** in a region near the host. Firebase does not let you change the database region later.
4. Copy the Web app's `apiKey`, `authDomain`, `databaseURL`, `projectId`, and `appId` into `firebase-config.js`.
5. In **Realtime Database → Rules**, paste the contents of `database.rules.json` and publish them.
6. In **Authentication → Settings → Authorized domains**, add `kruparthprakashgowda18.github.io`.
7. Push the updated files to GitHub Pages.

The Firebase Web app configuration is public client configuration, not a server secret. Keep access controlled by the published database rules.

## Play

- Open `#host` to create a room. Share the generated player link with guests.
- Guests open the link, enter a name, choose a team, and tap **BUZZ**.
- The host sees the first buzzer, updates the scores, and the score updates appear below the player buzzer.
- Open `#laptop` for a single-device game without Firebase.

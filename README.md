# Status Ping

A tiny shared mood log for two people, built on HTTP status codes.

Instead of "how are you?", send a code: `200 OK` (all good), `429 Too Many Requests` (overstimulated, slow down), `503 Service Unavailable` (need space, back at 8pm). Any `5xx` means "it's me, not you", and your partner can reply with a `200 OK ♥` so you know they got it.

## Features

- **Today:** big live badges showing each person's latest code
- **Send a ping:** tap a code, add an optional note, set a Retry-After time for 503
- **Feed:** every ping, with an acknowledge button on 5xx codes
- **Week:** a 7-day grid of both people's codes
- **Stats:** weekly "uptime" (share of 2xx), counts per code class, and pattern notes
- Live sync between phones, Google sign-in, and access limited to two accounts

## Tech

Plain HTML, CSS and JavaScript (no build step), hosted on GitHub Pages. Firebase Authentication handles Google sign-in and Cloud Firestore stores the data, with realtime listeners. Firestore security rules allow only two email addresses.

## Setup

1. **Create a Firebase project** at console.firebase.google.com. Google Analytics isn't needed.
2. **Add a web app:** go to Project settings → Your apps → Web (`</>`). Copy the `firebaseConfig` values into the top of the `<script>` in `index.html`.
3. **Turn on Google sign-in:** go to Build → Authentication → Sign-in method → Google → Enable.
4. **Create the database:** go to Build → Firestore Database → Create database (production mode).
5. **Add the rules:** in Firestore → Rules, paste in `firestore.rules`, replace the two emails with your own, and click Publish.
6. **Publish on GitHub Pages:** in your repo, go to Settings → Pages → Deploy from branch → `main` / root.
7. **Authorize your domain:** go to Authentication → Settings → Authorized domains and add `YOUR-USERNAME.github.io`.
8. Open `https://YOUR-USERNAME.github.io/status-ping/`, sign in, and add it to your home screen.

The Firebase web config is meant to be public. Access is controlled by the security rules, not by keeping the config secret.

## Code meanings

| Class | Meaning |
|---|---|
| 1xx | Heads up: listening, still processing |
| 2xx | All good |
| 3xx | Redirect: moved on, bring it up later |
| 4xx | About us, gently: rephrase, reassure, slow down |
| 5xx | It's me, not you: stress, need space, drained |

## License

MIT. See [LICENSE](LICENSE).

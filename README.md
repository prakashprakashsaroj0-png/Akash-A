# Aakash AI Complete — v2.0

Includes:
- Gemini chat with Google Search grounding for current questions.
- Daily Hindi intelligence report, scheduled at 8:00 AM Asia/Kolkata.
- Daily archive stored in `data/digests.json` (up to 180 reports).
- Web Push notification support for Android/Chrome and other supported browsers.
- PWA manifest and service worker.
- Voice input (browser-dependent) and device text-to-speech.

## Setup
1. Install Node.js 22+ on a computer or deploy on a Node.js cloud host.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Add your Gemini API key in `.env`.
5. Generate browser push keys: `npm run vapid`.
6. Copy the generated public/private keys into `.env`; add an email in `VAPID_SUBJECT`.
7. Run `npm start`.
8. Deploy behind HTTPS. Push notifications require HTTPS (localhost is allowed for local testing).
9. Open the HTTPS site in Chrome on Android, press "नोटिफिकेशन चालू करें", and allow notifications.

## Hosting requirements
- Keep the Node server running 24/7. A sleeping/free host can miss scheduled runs.
- Use a persistent disk or database for `data/`. Ephemeral storage may erase saved reports and subscriptions.
- Configure a valid Gemini API key and review Google AI Studio quotas/pricing.
- The app's scheduled job runs daily near 8:00 AM India time. It may run late if the host is asleep or restarting.

## Security
- Never put API keys in browser code or commit `.env`.
- Use HTTPS and protect the server endpoints with authentication before public deployment.
- This starter is single-user/demo-oriented. Before public use, add user authentication, per-user subscriptions, CSRF/rate limits, secure database storage, retention controls, and backup.
- Do not expose push subscription data publicly.

## Notification channels
Browser push is implemented. WhatsApp and Gmail delivery are not automatically enabled: they require separate provider accounts, credentials, user authorization, and approved messaging/email APIs. Do not paste passwords or OTPs into this project.

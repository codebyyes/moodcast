# MoodCast

**Like a fitness tracker, but for your mood.** MoodCast turns your diary into mood weather, shows what keeps affecting your mood (sleep, exercise, work, people) and helps you see what to change. Write your day. On-device AI reads it, names your mood weather, leaves a caring note and shows a weekly mood light. Your diary never leaves your device; the cloud sees only a digest you approve.

Built for **#BuildHybridAI 2026** with **Firebase AI Logic hybrid inference** (Web, Chrome).

- **Live app:** https://codebyyes.github.io/moodcast/ (test passcode `1234`)
- **Demo video:** https://youtu.be/ZRBQ-FRDW1g

## How MoodCast uses Firebase AI Logic

| Task | Input | Inference mode | Why |
| --- | --- | --- | --- |
| Read a diary entry: weather, day color, triggers, one note, one de-identified digest line | Raw diary text (private) | `ONLY_ON_DEVICE` (Gemini Nano in Chrome) | Diary text never leaves the device, by design. Structured JSON via `responseConstraint`. |
| Weekly mood report | A digest the user reviews and edits; no diary text | `PREFER_IN_CLOUD` (`gemini-3.5-flash-lite` via the Gemini Developer API), falls back to on-device when offline | Finds patterns across the week (what brought the storms, what cleared the sky, what to try next week); still works without a connection. |

- The app shows where each forecast was written ("Written in the cloud" / "Written on this device") from `response.inferenceSource`.
- Firebase App Check protects the Gemini API (debug token for the hackathon build).
- The weekly mood light is computed on the device with simple, visible rules. It describes mood only; MoodCast is not a medical device.

The code lives in [`app.js`](app.js): `getAI`, `GoogleAIBackend`, `getGenerativeModel`, `InferenceMode`, `Schema`, `initializeDeviceModel` and `generateContent` are all called at runtime.

## Architecture

```mermaid
flowchart LR
  D["Diary entry<br/>(private text)"] --> N["Gemini Nano in Chrome<br/>ONLY_ON_DEVICE"]
  N --> R["Weather, day color, note,<br/>triggers, de-identified line"]
  R --> S[("Browser storage<br/>on this device")]
  S --> L["Weekly mood light<br/>(simple rules, on device)"]
  S --> P["Digest preview<br/>user edits or removes every line"]
  P -- "only the approved digest" --> C["Firebase AI Logic + App Check<br/>PREFER_IN_CLOUD (Gemini)"]
  C --> W["Weekly report<br/>badge from inferenceSource"]
```

## Verify the privacy claim yourself

1. Open Chrome DevTools → **Network** tab, then write an entry and press **Read my day**. No request carries the diary text: the reading runs inside Chrome.
2. Or turn off Wi-Fi after the on-device model is prepared, and read an entry again: it still works.
3. Turn the network back on and send the weekly report: the one request to Firebase AI Logic contains only the digest lines you saw in the preview.

## Run it

MoodCast is a static web app with no build step.

1. Use **Chrome 139+ on a desktop computer** (Windows 10/11, macOS 13+, Linux) with at least 22 GB free disk space and 16 GB RAM or a GPU with more than 4 GB VRAM.
2. Open `chrome://flags/#prompt-api-multimodal-input` (named **Prompt API Multimodal Input** in recent Chrome; older versions: `#prompt-api-for-gemini-nano-multimodal-input`), set it to **Enabled**, and restart Chrome.
3. Open the hosted app: **https://codebyyes.github.io/moodcast/**
4. Press **Get started**, accept the promise and confirm you are 18+. **Test passcode: `1234`** (pre-filled in this hackathon test version, so you can come back later). If you change it and forget it, use **Start over** on the lock screen; this deletes the entries on that device.
5. Press **Prepare on-device AI** once (the first download takes a few minutes).
6. Go to **About → Load demo week** to see the calendar, the weekly light and the forecast right away, or write your own entry and press **Read my day**.

To run locally, serve the folder over HTTP (for example `npx serve .`) and open it in Chrome.

### Using your own Firebase project

Edit [`firebase-config.js`](firebase-config.js): replace `firebaseConfig` with your web app config, enable **Firebase AI Logic** with the **Gemini Developer API**, and register your own App Check debug token (or switch to a reCAPTCHA provider).

## Privacy, in one table

| What | Where it is processed |
| --- | --- |
| Diary entry | Only on the device |
| Weather, day color, note, digest line | Created on the device, stored in the browser |
| Weekly mood light | Calculated on the device |
| Weekly forecast | Only the digest the user approves, sent to Gemini |

MoodCast never reports, notifies or contacts anyone. It is a diary, not a monitoring system.

## Known limits (honest notes)

- **De-identification is a first pass, not a guarantee.** The on-device model removes names, places and companies when it writes each digest line, but a small model can miss something. That is why nothing goes to the cloud until the user has seen, edited or removed every line. The preview is the safeguard by design.
- **Entries live only in this browser.** There is no account and no server copy, so clearing site data or changing computers removes them. Encrypted storage and an encrypted backup file are the first items below.
- The on-device model needs desktop Chrome; on phones and tablets, the user picks the weather by hand and the weekly report still works.

## What's next

- Encryption of stored entries and an encrypted backup file the user keeps
- A **recovery code** shown once at setup, so users can regain access after a forgotten passcode without an email address or an account
- An iOS version with Apple Foundation Models through Firebase AI Logic

## License

[MIT](LICENSE)

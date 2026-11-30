# MoodCast: handoff notes for any AI assistant

Read this first. It records what was decided, what is done and what is left, so a new session can continue without the original conversation.

## The person you are helping

- Replies in **Traditional Chinese (Taiwan)**. Keep replies short and concrete.
- **Complete beginner**: does not write code. Give one step at a time (what to tap, what to paste), and ask for a screenshot after each step.
- Works mostly on an **iPad** (Chrome on iPad cannot run on-device AI).
- Has an **M4 Mac mini, 16 GB RAM, 256 GB SSD** at home (used on Nov 30 for on-device testing). Busy preparing for graduate school.
- Prefers honest, careful wording; dislikes overclaiming. Wants the app kept clearly **non-medical**.

## The hackathon

- **#BuildHybridAI 2026** (Google, Devpost): https://firebasehybridaihackathon.devpost.com/
- **Deadline: Nov 30, 2026, 2:00 PM PST = Dec 1, 2026, 6:00 AM Taipei.**
- Required: Firebase AI Logic hybrid inference, App Check (debug token accepted), public repo with an open-source license, runtime calls to Firebase AI Logic, English support, YouTube demo video under 3 minutes (English or English subtitles), a test link free until judging ends, text description.
- Registered on Devpost. Project draft created: name **MoodCast**. Elevator pitch to use (186 chars): "Like a fitness tracker, but for your mood. Write your day: on-device AI names your mood weather, and a weekly light and report show what affects you. Your diary never leaves your device."
- The full English project report (design source of truth) is a Claude Docs artifact titled "MoodCast: A Privacy-First Mood Weather Journal": https://claude.ai/artifact/1VAvXKkpNETTrLu7CkqEpB

## Accounts and IDs (all public client values, no secrets)

- **GitHub**: account `codebyyes`, repo `codebyyes/moodcast` (public, MIT license). Claude pushes through the **Claude GitHub App** (the user added the moodcast repo to the app's access list).
- **Hosting**: **GitHub Pages** → https://codebyyes.github.io/moodcast/ (Settings → Pages → Deploy from branch → main / root). Chosen over Firebase Hosting because the user cannot use a terminal on iPad. Free, no trial period.
- **Firebase**: signed in with the user's own Google account. Project `moodcast-dc0c1`, **Spark (free) plan, no credit card**. Web app nickname "MoodCast Web". Config is in `firebase-config.js`.
- **YouTube**: demo video uploaded from the iPad YouTube app, Public, "not made for kids", **title only, no description** (the user skipped the description to avoid a channel-verification delay for links). Title: "MoodCast – Like a fitness tracker, but for your mood (#BuildHybridAI 2026)". **Link: https://youtu.be/ZRBQ-FRDW1g** (sent Nov 30, 19:46 Taipei).
- **Devpost**: registered for #BuildHybridAI 2026; project draft "MoodCast".

## How Gemini is used (and paid for)

- **No separate Gemini API key and no Google AI Studio account.** Gemini is reached only through **Firebase AI Logic** with the **Gemini Developer API** backend (`GoogleAIBackend`), enabled in the Firebase console on the Spark plan. The `apiKey` in `firebase-config.js` is the ordinary Firebase web key.
- **Cost: free tier**, no credit card. If the free quota runs out, the cloud forecast fails; the on-device part keeps working. The free tier may use content to improve Google products; the user chose not to add a disclosure (only the user-approved digest is ever sent).
- **Cloud model**: `gemini-3.5-flash-lite` (weekly forecast only, `PREFER_IN_CLOUD`, temperature 0.4, JSON schema).
- **On-device model**: Gemini Nano built into desktop Chrome (diary reading, `ONLY_ON_DEVICE`). Needs Chrome 139+, the flag **Prompt API Multimodal Input** (`chrome://flags/#prompt-api-multimodal-input` in Chrome 155), 22 GB free disk, 16 GB RAM or GPU > 4 GB VRAM. Not available on iPad/iPhone.
- **App Check**: enforced for AI Logic, **debug-token mode**; token is in `firebase-config.js`, registered on Nov 25 as "MoodCast hackathon" in Firebase console → App Check → Apps → MoodCast Web → ⋮ → Manage debug tokens. No reCAPTCHA provider.
- Turned **off** for privacy: AI monitoring, Gemini in Firebase, Google Analytics.
- Firebase JS SDK from CDN `https://www.gstatic.com/firebasejs/13.4.0/` (hybrid needs 12.5.0+).

## Positioning (agreed Nov 30)

Lead with what MoodCast **is**: "Like a fitness tracker, but for your mood" — it sorts your mood into weather, finds what keeps affecting it (sleep, exercise, work, people, drinking…) and helps you see what to change. Keep "not medical / not surveillance" in the promise and small print, not as the headline.

## Product decisions (do not change without asking the user)

1. **Diary text never leaves the device.** Entry reading uses `InferenceMode.ONLY_ON_DEVICE`. There is deliberately **no cloud fallback** for diary text. On unsupported devices the user picks the weather by hand.
2. **Weekly forecast**: off by default; user opts in. Sends only a **weekly digest** (per day: weather, triggers, one de-identified line written on the device). The user **previews and can edit or remove every line** before sending. Uses `PREFER_IN_CLOUD` (falls back on-device when offline). Badge from `response.inferenceSource`. The forecast is **structured, plain language** (JSON: oneLine, storms, clearSky, pattern, nextWeek) shown under five fixed headings; weather metaphors only in headings, never in the sentences (user found the free-form presenter style hard to follow).
3. Digest lines: no names, places, companies or quotes; intense content restated calmly without graphic detail (e.g. "mood very low; described hurting themselves"). **The diary itself is never altered.** If the user edits a line back to intense wording, show: "With this wording, the AI provider's safety rules may prevent a reply."
4. **Weather**: sunny, partly_cloudy, rain, thunderstorm, fog. **Day color** (judged by the on-device AI): green / yellow / red.
5. **Day color safety net**: besides the model's `mentionsHurtingSelf`, a local regex (`SELF_HARM` in app.js) on the diary text forces a red day, because the on-device model was not consistent between runs (Nov 30 test: same entry once red, once yellow).
5b. **Weekly mood light** (3 colors, computed on device, **cannot be turned off**): red if 3+ red days or any day mentioning hurting oneself / not wanting to live; yellow if 3+ yellow-or-red days; else green. Every light explains itself in one line; a single-day red names the day gently.
6. **One note per entry, no chat.** Fixed privacy footer under every note (app text, not model text).
12. **Support wording**: never say "reaching out is up to you" or "you don't have to carry it alone". Say that a friend, a counselor or a doctor can help, and give a direction: look up support services where you live; in the US, call or text 988.
7. **Not surveillance, not medical.** MoodCast never reports, notifies or contacts anyone. Avoid medical words (diagnose, screening, depression, checkup-as-medical). Use "mood light", "mood check-in", "wellbeing". Heavy entries: acknowledge pain + one line "call or text 988" (US standard chosen for the hackathon).
8. Age: 18+, phrased as **Google's Gemini API terms require it**, not as MoodCast's own rule.
9. Hackathon scope: passcode lock screen is in (test version pre-fills passcode **1234** with a visible note, and the lock screen has **Start over**, which deletes local data); **a recovery code (no email, no account) is a next step** — the user agreed email recovery conflicts with the no-account design; **encryption of stored entries and an encrypted backup file are "next steps"**, not built.
10. Chrome's on-device model supports English, Spanish, Japanese, German, French (not Chinese) → the hackathon build is **English**.
11. Demo mode loads one sample week (fictional office worker, see `demo-data.js`) into last week, so judges see the light and forecast immediately.

## Files

- `index.html` – all screens (onboarding promise, lock, Today, Calendar, Weekly light, About/demo).
- `app.js` – all logic: Firebase init + App Check, reader model (on-device, JSON via `responseConstraint`), forecast model, calendar, light rules, digest, demo.
- `styles.css`, `demo-data.js`, `firebase-config.js`, `README.md`, `LICENSE` (MIT).

## Remaining steps

- [x] Claude GitHub App has push access to the repo.
- [x] Code pushed; **GitHub Pages is live** at https://codebyyes.github.io/moodcast/
- [x] App Check debug token registered in the Firebase console.
- [x] Cloud forecast tested on iPad on Nov 25: demo week → yellow light → digest preview (names removed) → forecast written, badge "Written in the cloud". App Check debug token works.
- [x] Nov 30: on-device reading works on the Mac mini (Chrome 155; the flag is now named **Prompt API Multimodal Input**, `chrome://flags/#prompt-api-multimodal-input`; ~25 GB freed by removing iMovie). Positive test entry → Sunny, Green day, note, footer, "Read on this device".
- [x] Nov 30: heavy test entry → Red day, 988 line, not blocked; red weekly light names the day; cloud forecast for the heavy week written in plain language. Fixes pushed (manual picker hidden after a read, local red-day safety net, "Save without reading" as a small link).
- [x] Nov 30: demo video made in CapCut (剪映) from screenshots + English TTS narration (~2.5 min); uploaded to YouTube: https://youtu.be/ZRBQ-FRDW1g.
- [ ] Update the report's "Challenges" section with what really happened; move anything not built to "What's next".
- [x] Nov 30, 21:04 Taipei: **Devpost project submitted** (story, built-with tags, try-it links, video, additional info incl. platform Web (Chrome), start date 11-25-26, testing instructions, license URL). Editable until the deadline.
- [ ] Optional before the deadline: thumbnail (3:2 screenshot of the landing page), image gallery, "Describe your contribution".
- Note: commits pushed after the deadline are not evaluated; avoid code changes now.

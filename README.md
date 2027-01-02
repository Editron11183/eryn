# Eryn: private app for one voice agent

Two tabs: **Chat** (type to Eryn) and **Alerts** (every call she takes). One web page on GitHub Pages, no build step, plus one small free Cloudflare Worker that keeps your key and your calls private.

| File | What it is |
|---|---|
| `index.html` | The whole app. Settings are in `CONFIG` at the top. |
| `calls.json` | Made-up sample calls. |
| `sample-recording.mp3` | Sample audio, not a real call. |
| `manifest.webmanifest`, `icon.png` | iPhone Home Screen name and icon. |
| `preview.webmanifest` | The same for the preview, so its Home Screen icon opens the preview. Delete it when the preview becomes the main app. |
| `worker.js` | Private backend. Paste into Cloudflare. It does not need to be on GitHub. |

> **Keep real data out of this repo.** Free GitHub Pages sites are public. Never commit real calls, transcripts, recordings, API keys or your passcode. Real calls reach the app only through the Worker, behind the passcode.

## 1. Put the demo online

1. Create a public GitHub repo named `eryn` and upload every file above except `worker.js`.
2. Settings > Pages > Deploy from a branch > `main`, `/ (root)`.
3. Open `https://editron11183.github.io/eryn/` in Safari on the iPhone.
4. Share > Add to Home Screen.

The app now runs with sample calls and demo replies.

## 2. Go live

**Cloudflare Worker**

1. Create a new Worker (for example `eryn-app`) and replace its code with `worker.js`.
2. Under Settings > Variables and Secrets, add:

| Name | Type | Value | If missing or wrong |
|---|---|---|---|
| `ELEVENLABS_API_KEY` | Secret | An ElevenLabs API key limited to ElevenAgents | Alerts won't load, chat can't connect |
| `APP_PASSCODE` | Secret | A long random passcode, 16+ characters | Missing: the Worker refuses every request. Wrong in the app: "That passcode didn't work" |
| `AGENT_ID` | Text | `agent_7401m8ysygbbean9xrmkx64zhk7p` | The Worker refuses every request |
| `ALLOWED_ORIGIN` | Text | `https://editron11183.github.io` (no path, no final slash) | The browser blocks the app from reading the Worker |

3. Deploy and copy the Worker address.

**`CONFIG` in `index.html`**

| Setting | Live value |
|---|---|
| `chat.mode` | `"live"` |
| `chat.signedUrlEndpoint` | `"https://YOUR-WORKER.workers.dev/signed-url"` |
| `feed.url` | `"https://YOUR-WORKER.workers.dev/calls"` |
| `login.required` | `true` |

**ElevenLabs**

1. In the agent's Security settings, keep the **Text only** and **First message** overrides on. The app uses both.
2. Once chat works, turn **authentication on**. While it is off, anyone who has the agent ID can start conversations that use your minutes, and the ID is visible in this public page.
3. Call Eryn's number once afterward to confirm phone calls still connect.

## Eryn's own brain (preview.html)

`preview.html` is the filmed Eryn: clips in `presence/` for the quiet states, and a live face driven by her voice when she talks. Add `#states` to its address to step through every state. When a job takes a while she moves to her workstation (the `desk-*.mp4` clips) and comes back to talk; this is automatic. Her lips are drawn from 28 real mouths filmed in her speaking clips (`lipset.webp`). She, the chat and her browser pane share one view. The pane shows each search and page while she looks things up, if the brain Worker has a D1 database bound as `DB`; otherwise it shows her sources after a typed answer. The paperclip attaches photos, PDFs and text files; those messages go straight to the brain Worker (v2.2 or later) instead of through ElevenLabs, which carries words only.

`eryn-brain-worker.js` is her brain. ElevenLabs handles her ears and voice and asks this Worker what to say; the Worker asks Claude. Create a Worker named `eryn-brain`, paste the file in, and add three secrets: `ANTHROPIC_API_KEY`, `ELEVENLABS_API_KEY` and `APP_PASSCODE` (the same passcode as the app). Until it answers, the preview uses the phone agent. The header shows which brain is on during a voice chat. An optional fourth secret, `ARCHER_PASSCODE`, opens `POST /archer` for Archer. `GET /check` with either passcode makes one tiny real request and reports whether everything works.

## Feed format

The Alerts tab reads JSON from `feed.url`. The Worker produces it. Order doesn't matter, the app sorts newest first.

Top level: `version` (number), `sample` (boolean, `true` shows the "sample calls" note), `agent_id` (string), `updated_at` (ISO date), `calls` (array).

Each call:

| Field | Type | Required | If missing |
|---|---|---|---|
| `id` | string, unique and stable | yes | Call is skipped |
| `started_at` | ISO 8601 date with time zone | yes | Call is skipped |
| `duration_seconds` | number | expected | Shows 0 seconds |
| `caller.name` | string | no | Phone number is the heading |
| `caller.phone` | string, `+1…` | no | "Number hidden", no Call back or Text |
| `caller.relationship` | string | no | Left out |
| `title` | string | no | Summary is used |
| `summary` | string | no | "No summary for this call" |
| `breakdown` | array of `{label, value}` | no | Left out |
| `outcome` | `message_taken`, `cut_off`, `no_message`, `spam`, `owner_call`, `unknown` | no | `unknown` |
| `urgent` | boolean | no | `false` |
| `needs_attention` | boolean | no | True when urgent or cut off |
| `analytics` | `{sentiment, ended_by, caller_turns, agent_turns, language, credits}` | no | Missing rows are left out |
| `transcript` | array of `{role: "agent" or "caller", text, seconds}` | no | "Nothing was said on this call" |
| `recording_url` | string, full or relative address | no | "No recording for this call" |

`calls.json` has complete examples.

### How the Worker fills it in

- Names come from the `caller_name` and `caller_relationship` values that the caller check already sends to ElevenLabs. Unknown callers show as a number.
- **Cut off** means 15 seconds or less with at most one thing said by the caller. Unnamed toll-free numbers are marked "No message" instead.
- **Needs you** means urgent, cut off, or family.
- The feed holds the latest 30 phone calls. Typed chats are left out.

## Phone push, later

- `checkForNewCalls()` checks the feed. It runs on open, on return, on Refresh and every `feed.pollSeconds` while the app is on screen.
- `onNewCall(newest, all)` runs when new calls land. It also fires an `agent:newcall` event on `window`.

An iPhone can't check the feed while the app is closed. Push therefore needs a service worker, a "Turn on notifications" button, and a scheduled check in the Worker that sends the push. The feed and call IDs stay as they are.

## Copy it for another agent

1. Copy the repo. Change `CONFIG`, including a new `appId`.
2. Change `name`, `short_name` and `description` in `manifest.webmanifest`, and swap `icon.png`.
3. Deploy a separate Worker with that agent's `AGENT_ID` and its own passcode.

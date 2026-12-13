# Tootsy — Privacy Policy

_Last updated: 2026-09-25_

Tootsy is a Chrome extension that connects your browser to an LLM endpoint **you choose** (a local Ollama/LM Studio server, an OpenAI-compatible server, the Anthropic API or Google Gemini). The developer of Tootsy runs no servers and receives no data from the extension.

## What Tootsy processes

- **Page content** — when you ask about a page or give a browsing task, Tootsy reads text, links, form fields and (if you ask for a screenshot) an image of the current tab, and sends what is needed to *your configured endpoint* as part of the conversation.
- **Your prompts, files and images** — text you type, files and images you add to the panel, and the text of PDFs you open are stored locally (IndexedDB / `chrome.storage`) and sent to your endpoint when relevant.
- **Settings** — endpoint URL, API key, model choices, custom instructions, site lists, notes, My apps (links, prompt tiles, folders), chat history and the action log are stored locally in your browser profile.
- **Run history** — each run of a prompt tile is kept in your browser for 180 days (its time, result, tracked number and the first 2,000 characters of its answer) so the History page can show trends. It is not synced or sent anywhere, and you can clear it per tile.
- **Compliance export (only if your organization turns it on)** — your organization's browser policy can send Tootsy's action log to its own log system: the time, the computer's name, what Tootsy did, the site's address and whether it worked. It never includes page content, prompts, answers or what you type. Settings → Security hardening shows when this is on. Nothing goes to the developer.
- **Destinations (off until you add one)** — if you add a Slack or Teams channel, a Google Sheet or a webhook and pick it on a prompt tile, that tile's answer is sent there after each run, directly from your browser, under that service's own privacy policy. Only the answer is sent, with the tile's name, the computer's name and the time. The addresses stay in your browser and are not synced.
- **Your other computers (off by default)** — if you run or schedule a tile on another of your computers, the request goes through your own Chrome sync storage, not through Tootsy. It holds the tile's id and name, your answers to its questions, the page address and times you chose, and the computer names. A short summary of the result comes back the same way. The instructions and the full result stay on each computer.
- **My apps sync (off by default)** — if you turn on "Sync My apps across my computers", the names, links, prompt text, folders and schedules of your My apps are stored in your own Chrome sync storage (your Google account), so Chrome can copy them to your other computers. Icon images, chats, files, notes, API keys and other settings are never synced. Turning it off stops syncing from that computer.

## Where data goes

- Only to the endpoint URL you entered in settings. If that is a hosted provider (OpenAI-compatible, Anthropic, Gemini), that provider's privacy policy applies to what you send.
- Web search uses a normal DuckDuckGo or Bing results page opened in a background tab; those sites see the query like any other visit.
- Nothing is sent to the extension developer. There is no analytics, telemetry, crash reporting or advertising.

## Optional permissions and features

- **History** search is off by default and only enabled when you opt in; results are used to answer your question and are not stored.
- **DevTools-level tools** (console logs, network capture, running JavaScript, PDF export) attach Chrome's debugger only for the duration of a single tool call and only when you turn the toggle on.
- **Scheduled prompt tiles** run in the background with the same endpoint and store their result as a chat locally.
- **Protected sites**: domains you list in settings are never acted on (clicks, typing, navigation, scripts).
- **App lists** you subscribe to, or that your organization sets, are downloaded from the address given, with your browser's normal sign-in for that site. Nothing about you is sent to it beyond what any page visit sends.
- **Organization policy**: if your organization manages Tootsy, it can set company apps, default or locked settings and which AI servers are allowed. Tootsy only reads that policy; it reports nothing back.
- **Email drafts** open in the mail service you choose (Gmail, Outlook or your mail app). The draft's recipient, subject and text travel in the link to that service, and you decide whether to send it.
- **Privacy masking** (optional): when it's on and you use a cloud AI, email addresses, phone, card and bank account numbers, ID numbers and words you list are replaced with placeholders on your computer before anything is sent, and restored on your computer in the answer. The cloud AI never receives those values.
- **Clipboard reading** is an optional permission, asked for only when a prompt tile uses `{{clipboard}}`, and used only to fill that blank.
- **Security hardening**: the checks in Settings → Security hardening (hidden characters, outbound addresses, files and notes, step limit) run on your computer. Images in answers are only downloaded when you click **Load**, unless you switch that off.
- **Page guard**: pages are checked, on your computer, for text that tries to instruct the assistant. Anything found is shown to you and noted in the local action log. Sites you choose to trust for typing are kept in your local settings.

## Data retention and deletion

Everything lives in your Chrome profile (and, only if you turn on My apps sync, your My apps list in your Chrome sync storage). Delete chats, notes, tasks, files or the action log from the panel, use **Backup → Export** to take a copy, or remove the extension to delete all of it. You can have chats deleted automatically after a number of days (Settings → Security hardening; off by default). Backups you export leave out your API keys by default; if you switch that off, the backup contains them, so treat it as a secret.

## Contact

Open an issue at https://github.com/rbughao/tootsy/issues.

<p align="center">
  <img src="logo.svg" alt="Tootsy" width="220">
</p>

<h1 align="center">Tootsy user guide</h1>

<p align="center">How to set up Tootsy, how to use every part of it, and ideas for using it at home and at work.</p>

<p align="center"><a href="https://chromewebstore.google.com/detail/Tootsy/ciibbiepfffkcddkgmdbnlibjjhahmld"><b>⬇ Get Tootsy from the Chrome Web Store</b></a></p>

---

Tootsy is an AI assistant that lives in Chrome's side panel, next to the page you're looking at. It can read the page, answer questions about it, fill in forms, click through websites for you, answer questions about your own files, and keep your favourite sites and saved instructions one tap away. Saved instructions can run one after another as a chain, on a schedule, or on another of your computers, and every page is checked for scam signs before Tootsy clicks or types there.

Tootsy doesn't come with its own AI. You connect it to a model you choose: one running on your own computer (free and private), a company server, or a cloud service such as Claude or Gemini. Tootsy has no servers of its own, no account and no tracking.

## Contents

1. [Set up](#1-set-up)
   - [Install the extension](#11-install-the-extension)
   - [Choose a model](#12-choose-a-model)
   - [Connect Tootsy to the model](#13-connect-tootsy-to-the-model)
   - [Open Tootsy](#14-open-tootsy)
   - [Settings worth knowing](#15-settings-worth-knowing)
   - [Choose your language](#16-choose-your-language)
2. [Use Tootsy](#2-use-tootsy)
   - [Ask about the page](#21-ask-about-the-page)
   - [Let Tootsy act on a page](#22-let-tootsy-act-on-a-page)
   - [Run a task hands-free](#23-run-a-task-hands-free)
   - [My apps: your launcher](#24-my-apps-your-launcher)
   - [Prompt tiles and schedules](#25-prompt-tiles-and-schedules)
   - [Fill-in blanks](#251-fill-in-blanks)
   - [Teach by showing: record steps](#252-teach-by-showing-record-steps)
   - [Watch a page for changes](#253-watch-a-page-for-changes)
   - [Email drafts](#254-email-drafts)
   - [Call and chain prompt tiles](#255-call-and-chain-prompt-tiles)
   - [Smart chains: run only if, try again, run instead](#smart-chains-run-only-if-try-again-run-instead)
   - [Run a tile on another computer](#256-run-a-tile-on-another-computer)
   - [Schedule a tile on another computer](#257-schedule-a-tile-on-another-computer)
   - [Let T4B run your tiles](#258-let-t4b-run-your-tiles)
   - [Send a tile’s answer to Slack, Teams or a sheet](#259-send-a-tiles-answer-to-slack-teams-or-a-sheet)
   - [See a tile’s history and trends](#2510-see-a-tiles-history-and-trends)
   - [Send links to your phone](#2511-send-links-to-your-phone)
   - [Talk to Tootsy](#26-talk-to-tootsy)
   - [Ask about your own files](#27-ask-about-your-own-files)
   - [See where an answer came from](#271-see-where-an-answer-came-from)
   - [Open and edit your files](#272-open-and-edit-your-files)
   - [More tools](#28-more-tools)
   - [Chats and sessions](#29-chats-and-sessions)
   - [Stay in control](#210-stay-in-control)
   - [Security hardening](#2101-security-hardening)
   - [Scan pages before acting](#2102-scan-pages-before-acting)
   - [Move Tootsy to another computer](#211-move-tootsy-to-another-computer)
3. [Use cases](#3-use-cases)
   - [Personal](#31-personal)
   - [Corporate](#32-corporate)
   - [Walkthrough: onboarding a new hire with My apps](#33-walkthrough-onboarding-a-new-hire-with-my-apps)
   - [For IT: manage Tootsy with browser policy](#34-for-it-manage-tootsy-with-browser-policy)
   - [Shared app lists](#35-shared-app-lists)
4. [Troubleshooting](#4-troubleshooting)
5. [Privacy in one minute](#5-privacy-in-one-minute)
6. [Permissions](#6-permissions)

---

## 1. Set up

Setup takes about ten minutes, most of it downloading a model.

### 1.1 Install the extension

**From the Chrome Web Store (recommended)**
1. Open [Tootsy in the Chrome Web Store](https://chromewebstore.google.com/detail/Tootsy/ciibbiepfffkcddkgmdbnlibjjhahmld) and click **Add to Chrome**.
2. Chrome shows the permissions Tootsy needs. Click **Add extension**.
3. Click the puzzle-piece icon in Chrome's toolbar and pin Tootsy so its icon stays visible.

**In Microsoft Edge**
1. Open [the same Chrome Web Store page](https://chromewebstore.google.com/detail/Tootsy/ciibbiepfffkcddkgmdbnlibjjhahmld) in Edge.
2. When Edge asks, choose **Allow extensions from other stores**, then **Add to Chrome**.

> **Why so many permissions?** Tootsy needs to read and act on whatever page you ask about, and that can be any site. It only reads a page when you ask it something. The full list and the reason for each permission is under [Permissions](#6-permissions).

### 1.2 Choose a model

Tootsy works with any model that supports *tool calling*. That's how it reads pages and clicks buttons. Pick one option:

| Option | Cost | Privacy | Good for |
|---|---|---|---|
| **Ollama** on your computer | Free | Nothing leaves your computer | Most people. Start here. |
| **LM Studio** on your computer | Free | Nothing leaves your computer | People who prefer a desktop app to manage models |
| **A company AI server** (any OpenAI-compatible endpoint) | Set by your company | Stays inside your company | Workplaces with an approved AI gateway |
| **OpenAI-compatible cloud service** | Pay per use | Sent to that provider | Fast, large models without a strong computer |
| **Anthropic (Claude)** or **Google Gemini** | Pay per use | Sent to that provider | The strongest reasoning for long, multi-step tasks |

**Setting up Ollama (recommended for a first try)**
1. Download Ollama from [ollama.com/download](https://ollama.com/download) and install it. It runs in the background.
2. Open a terminal and download a model that can use tools. `gemma4:e4b` is a good all-rounder, and it can also look at screenshots:

   ```bash
   ollama pull gemma4:e4b
   ```

   Other good choices: `qwen2.5`, `llama3.1`, `mistral`.
3. If you want Tootsy to answer questions about your own documents, also download an embedding model:

   ```bash
   ollama pull nomic-embed-text
   ```

> A model with more parameters is smarter but slower. On a laptop without a strong graphics card, the smaller models (around 4–8 billion parameters) are the comfortable choice.

### 1.3 Connect Tootsy to the model

The first time you open Tootsy, it looks for an AI model on your computer and offers the next step:

<p align="center">
  <img src="images/setup-helper.png" alt="First-run helper: Let's get you an AI model, with Get Ollama, check again and Use a cloud AI instead" width="280">
  &nbsp;
  <img src="images/setup-helper-ready.png" alt="First-run helper: Ollama is running, with a Use gemma4:e4b button" width="280">
</p>

- **Nothing installed yet:** click **Get Ollama (free)**, install it, then **I've installed it, check again**.
- **Ollama is running but has no models:** click **Download gemma4:e4b**. A progress bar shows the download; when it finishes, Tootsy is set up.
- **Ollama or LM Studio is running with a model:** click **Use …** and you're done.
- **Rather not install anything?** Click **Use a cloud AI instead**. See [Use a cloud AI](#use-a-cloud-ai) below.

#### Use a cloud AI

Tootsy walks you through it in the same card, without opening settings:

1. **Pick a service:** OpenAI, Anthropic (Claude), Google Gemini, or **Other service** (OpenRouter, Groq or your company's AI server).
2. **Get an API key:** the **Get a … key ↗** button opens that service's key page. Sign in, choose *Create key* and copy it. OpenAI and Anthropic bill per use, so add a little credit first; Google Gemini has a free tier.
3. **Paste the key** and click **Connect**. Paste the key you copied; extra spaces, quotes or line breaks are removed for you. If it's from a different service than the one you picked, Tootsy notices and switches.

Tootsy checks the key, picks a good model for browsing (Claude Sonnet, a GPT mini model or Gemini Flash) and says **✓ Connected**. You can change the model any time from the picker under the message box. It also offers to turn on [privacy masking](#210-stay-in-control), since pages you ask about now go to that service.

<p align="center">
  <img src="images/cloud-setup-choose.png" alt="Connect a cloud AI: cards for OpenAI, Anthropic, Google Gemini and Other service" width="200">
  &nbsp;
  <img src="images/cloud-setup-key.png" alt="Step 1 Get an API key with a Get an Anthropic key button; step 2 Paste the key here, and Connect" width="200">
  &nbsp;
  <img src="images/cloud-setup-ready.png" alt="Connected to Anthropic, using claude-sonnet-5-5, with an offer to turn on privacy masking and a Start chatting button" width="200">
</p>

If something goes wrong, the card says what to do in plain words:

| You see | What to do |
|---|---|
| *didn't accept that key* | Copy the key again from the key page (the whole key) and paste it. The card says what that service's keys start with. |
| *no credit left or reached its limit* | Add credit on the service's billing page (the card links to it), then **Connect** again. |
| *Couldn't reach …* | Check your internet connection. At work, ask IT to allow that address. |
| *Your organization only allows these AI servers* | Your company limits which AI services Tootsy may use. Pick one of those, or ask IT. |

<p align="center"><img src="images/cloud-setup-error.png" alt="A wrong key: the card explains the key wasn't accepted and links to the key page" width="200"></p>

Your key is stored only in this browser and sent only to the service it belongs to. By default it's left out of backups (see [Security hardening](#2101-security-hardening)).

#### Set it up by hand

Already set up and want to switch, or stuck? **Settings → ✨ Guided setup…** opens the same card.

To set it up by hand instead (for example LM Studio, or a server with special settings):

1. Click **Open settings** (under **Set it up by hand**). You can also open settings any time with the sliders icon next to the send button.
2. Under **LLM configuration**, fill in **Base URL endpoint**:

   | Model | Endpoint to enter |
   |---|---|
   | Ollama | `http://localhost:11434` |
   | LM Studio | `http://localhost:1234/v1` |
   | OpenAI-compatible server | its base URL, usually ending in `/v1` |
   | Anthropic | `https://api.anthropic.com` |
   | Google Gemini | `https://generativelanguage.googleapis.com` |

3. For a paid service, paste your **API key**. Local models don't need one.
4. Click **Fetch** to load the list of models, then pick one from the model menu at the bottom of the panel.
5. Click **Check**. A green dot means Tootsy can reach the model.

<p align="center"><img src="images/setup-settings.png" alt="The LLM configuration section of Tootsy's settings: profiles, provider, endpoint with Fetch and Check, API key and context window" width="320"></p>

**Optional in the same section**
- **Provider / API style** is detected automatically. Choose one only if detection guesses wrong.
- **Saved profiles**: click **Save as…** to store the current endpoint, key and model. You can then switch between, say, "Home Ollama" and "Work gateway" in one click.
- **Context window**: leave it on **Auto**. Tootsy reads the model's limit and summarises older messages when a conversation gets long.
- **Temperature, max reply length, thinking and custom instructions**: custom instructions are standing notes Tootsy follows in every chat, for example "Answer in British English" or "I work in finance; keep answers short".

> **Tip for Ollama:** use `http://localhost:11434`, not `/v1`. The native address lets Tootsy give the model a bigger context window, which matters for long pages.

### 1.4 Open Tootsy

- Click the Tootsy icon in the toolbar.
- Or press **Ctrl+Shift+Y** (**⌘+Shift+Y** on a Mac).
- Or right-click on any page and choose **Ask Tootsy about this selection**, **Ask Tootsy about this link** or **Summarize this page with Tootsy**.

### 1.5 Settings worth knowing

| Setting | Where | What it does |
|---|---|---|
| **Theme** | Appearance | Light, dark or follow your system. |
| **Show suggestions for the page you're on** | Appearance | One-tap request chips above the message box. |
| **Automation mode** | Automation | Tootsy clicks and types without asking each time. Off by default. See [2.3](#23-run-a-task-hands-free). |
| **Send when I stop speaking** | Voice input | Dictated messages send by themselves after 3 seconds of silence. |
| **A separate chat per browser tab** | Sessions | Each browser tab keeps its own conversation. Turn it off to keep one conversation across all tabs. |
| **Protected sites / Always ask / Page guard** | Safety | Where Tootsy may and may not act. See [2.10](#210-stay-in-control). |
| **Send only the tools each request needs** | Tools | Keeps requests small and fast. Leave it on. |
| **Web search engine** | Tools | DuckDuckGo or Bing, for when Tootsy searches the web. |
| **History search / DevTools-level tools** | Tools | Extra abilities that stay off until you turn them on. |
| **Other computers** | Other computers | Name this computer, let your other computers run tiles here, and see what each one offers. See [2.5.6](#256-run-a-tile-on-another-computer). |
| **History** | ⋯ → History | A prompt tile’s runs on this computer, the number it tracks as a chart, and what changed between its last two answers. See [2.5.10](#2510-see-a-tiles-history-and-trends). |
| **Destinations** | Destinations | Slack or Teams channels, Google Sheets and webhooks a tile can send its answer to. See [2.5.9](#259-send-a-tiles-answer-to-slack-teams-or-a-sheet). |
| **T4B desktop app** | T4B desktop app | Let the T4B desktop app run the tiles you mark. See [2.5.8](#258-let-t4b-run-your-tiles). |
| **Backup** | Backup | Export or import all your settings, or just your apps. |
| **Embedding model / folders** | Files | Needed for questions about your own documents. |

### 1.6 Choose your language

Tootsy's buttons, menus and settings are available in **English, Español, Português, Filipino, Deutsch and Français**. It follows your browser's language by default; change it in Settings → Appearance → **Language**. Your chats, page content and the names of your apps stay exactly as they are. The AI answers in the language you write in.

<p align="center"><img src="images/language-spanish.png" alt="Tootsy's safety settings shown in Spanish" width="300"></p>

---

## 2. Use Tootsy

### 2.1 Ask about the page

Type a question in the box at the bottom and press **Enter**. Tootsy reads the page you're on and answers from what's actually there.

<p align="center"><img src="images/ask-about-page.png" alt="Tootsy answering which earbuds to buy from a review article, with a comparison table" width="820"></p>

Things to try:
- "Summarise this in five bullet points."
- "What does this contract say about cancelling?"
- "Make a table of the prices on this page."
- "Explain the highlighted paragraph like I'm new to this." (Select text first.)
- "Compare this page with the one in my other tab."
- "Which of these links is the pricing page?"

Tootsy also reads PDFs opened in a tab, content inside frames, and pages in other open tabs.

**Not sure what to ask?** Above the message box, Tootsy suggests a few one-tap requests that fit the page you're on: *Summarise* and *Key points* on an article, *Fill this form* on a form, *Compare prices* and *Watch the price* on a product page, *Find the key dates* in a PDF, *Draft a reply* on an email or ticket, and *Explain the selection* when you've selected text. Your own prompt tiles join in when they mention the site you're on or you use them often. Click a chip to send it, or right-click (or hold) to put it in the message box and edit it first. The suggestions disappear once the conversation starts; ✕ hides them for that page, and Settings → Appearance turns them off.

### 2.2 Let Tootsy act on a page

Ask Tootsy to do something, and it clicks, types, picks from dropdowns, ticks boxes and fills whole forms. Before each action, a chip shows exactly what it's about to do:

<p align="center"><img src="images/fill-form-approval.png" alt="Tootsy asking for approval before filling a registration form with five fields" width="820"></p>

- **Approve** allows this one action.
- **Approve all fill_form this reply** allows the same kind of action for the rest of this answer.
- **Approve everything this reply** allows all actions until Tootsy finishes this answer.
- **Deny** refuses the action, and Tootsy works around it or stops.

Tootsy never types into password fields.

When you ask Tootsy to open a site, it opens it in the tab you're on, so you can watch every step. It only opens a new tab if you say so: "open the pricing page in a new tab".

### 2.3 Run a task hands-free

For longer jobs, turn on **Automation mode** in settings, or tick **Run hands-free** on a single prompt tile. Tootsy then works through the steps without asking, and reports back at the end. It still asks before running page scripts or deleting anything, and it never enters passwords or payment details. Press the **Stop** button at any time.

<p align="center"><img src="images/hands-free-task.png" alt="Tootsy completing a multi-step shopping task hands-free and reporting price, rating and stock" width="320"></p>

Good hands-free tasks:
- "Go to shop.example, search for noise-cancelling headphones under $150, and list the three best-rated with prices."
- "Open our status page and tell me which services are degraded."
- "Open each of the first five results and collect the prices into one table."

### 2.4 My apps: your launcher

My apps is a phone-style home screen for the sites you use most. It sits at the top of every new chat. Mid-chat, open it with the grid button in the header.

> **New to Tootsy?** Start with a ready-made pack for your role (digital marketing, research, IT helpdesk, HR, developers, hotel front desk, finance or sales). Each has the tools that role uses most plus one-tap prompts. Get them from the [starter packs](https://github.com/rbughao/tootsy/tree/main/starter-packs) and load one with **⋯ → Import apps…**.

<p align="center">
  <img src="images/my-apps.png" alt="My apps with site tiles, prompt tiles and folders" width="260">
  &nbsp;
  <img src="images/app-folder.png" alt="An open folder inside My apps" width="260">
  &nbsp;
  <img src="images/rearrange-apps.png" alt="My apps in edit mode, ready to rearrange" width="260">
</p>

| To… | Do this |
|---|---|
| **Add a site** | Tap **+ Add**, paste the address. Tootsy fetches the site's own icon, or you can choose an emoji, upload an image or use letters. |
| **Open a site** | Tap it. If it's already open in a tab, Tootsy switches to that tab. **Ctrl+click** opens it in the background. |
| **Rearrange** | Drag any tile. A bar shows where it will land. |
| **Make a folder** | Drag one app, **hold it over another app** for half a second until it says *New folder*, then drop. Type a name straight away. |
| **Put an app in a folder** | Drop it on the middle of the folder, or right-click → **Move to folder…** |
| **Rename or ungroup a folder** | Open it and edit its name, or right-click the folder → **Rename…** / **Ungroup**. |
| **Remove** | Tap **Edit**, then the ✕ on a tile, or right-click → **Remove**. An **Undo** appears for a few seconds. |
| **Collapse** | Tap the arrow to shrink My apps to one row and give the chat more room. |
| **Find an app** | Open My apps from the grid button and type in the search box. |

### 2.5 Prompt tiles and schedules

A **prompt tile** is a saved instruction you run with one tap. It shows a ▶ badge, or ⏰ when it's scheduled. Create one from ⋯ → **New prompt tile…** or **+ Add → Prompt**.

<p align="center">
  <img src="images/prompt-tile.png" alt="Editing a prompt tile: name, instruction, send right away, run hands-free, schedule and icon" width="300">
  &nbsp;
  <img src="images/prompt-tile-menu.png" alt="Right-click menu of a prompt tile: Run, Edit before sending, Schedule, Copy prompt" width="300">
</p>

Each prompt tile has:
- **Instruction**: what Tootsy should do, written the way you'd type it. For example: "Run a page-speed audit on this page, then email me the score and the top 3 fixes."
- **Send right away**: sends it when tapped. Turn it off to drop the instruction into the message box so you can tweak it first.
- **Run hands-free**: runs this prompt in automation mode, even if automation is off in settings.
- **Run automatically**: repeats it on a schedule (every hour, every day and so on). Scheduled prompts run in the background while Chrome is open. Each result is saved as a chat and shown as a desktop notification.
- **Runs on**: shown for a scheduled tile when My apps sync is on. Sync puts the tile on all your computers, so choose the one that runs it on schedule, or **Every computer** if each should run it separately. A new schedule starts on the computer where you set it. A schedule made before this setting stays on **Every computer** until you change it. Give each computer its own name in Settings → **Other computers** so they're easy to tell apart.

Right-click a prompt tile for **Run**, **Edit before sending**, **Schedule…** and **Copy prompt**. When another of your computers accepts tiles, the menu also has **📡 Run on…** and **⏰ Schedule on…** ([2.5.6](#256-run-a-tile-on-another-computer), [2.5.7](#257-schedule-a-tile-on-another-computer)). Every scheduled prompt is also listed in settings under **Scheduled prompts**, where you can change how often it runs and, with My apps sync on, which computer runs it.

#### 2.5.1 Fill-in blanks

A prompt tile can leave blanks that are filled in when it runs. Tap a chip under the instruction in the editor to insert one:

| Blank | Filled with |
|---|---|
| `{{selection}}` | the text you've selected on the page |
| `{{page}}` | the page's title and address (`{{url}}` or `{{title}}` for just one) |
| `{{clipboard}}` | what you last copied (Chrome asks once for permission) |
| `{{date}}`, `{{time}}` | today's date, the time now |
| `{{ask: Which dates?}}` | asks you before running; add a default after a bar: `{{ask: Back on? \| Monday}}` |
| `{{previous}}` | the answer from the step before, when tiles run as a chain (see [2.5.5](#255-call-and-chain-prompt-tiles)) |
| `{{tile: Brand voice}}` | another prompt tile's instruction, pasted in when this one runs |

For example, a **Book leave** tile with *"Start a leave request from `{{ask: First day off?}}` to `{{ask: Back at work on? | Monday}}`. Stop before submitting."* asks two questions, then runs:

<p align="center"><img src="images/prompt-blanks.png" alt="Book leave needs a few details: First day off? Back at work on? with Run and Cancel" width="300"></p>

Scheduled runs can't ask you anything, so they use each blank's default (or leave it empty); `{{date}}` and `{{time}}` always work.

#### 2.5.2 Teach by showing: record steps

Instead of writing an instruction, show Tootsy what to do:

1. Open the website you want to automate.
2. In My apps, click ⋯ → **● Record steps as a prompt…**. A red **Recording** bar appears.
3. Do the task yourself: click, type, choose from dropdowns, tick boxes. Each step appears in the bar as you go.
4. Click **Stop & save**. The prompt editor opens with your steps written out as an instruction. Name it, tweak it (for example, swap a typed value for `{{ask: …}}`) and save.

<p align="center"><img src="images/record-steps.png" alt="The Recording bar listing five recorded steps with Stop & save and Cancel" width="300"></p>

Passwords are never recorded: a password field becomes "stop and ask me to type my password myself".

#### 2.5.3 Watch a page for changes

Ask in plain words: *"Tell me when the Acme Buds drop below $40"* or *"Let me know when this job posting changes."* Tootsy saves a 👀 watch tile in a **Watching** folder that checks the page on a schedule in the background. You get a notification the first time (with the current value) and then **only when something changes**, or when your condition is met.

You can turn any scheduled prompt tile into a watch: tick **Only tell me when something changes** under **Run automatically** in the editor.

Background checks open the page in a tab of their own and close it afterwards, so they never take over the tab you're using.

#### 2.5.4 Email drafts

Say *"email this summary to me"* or *"draft an email to sam@example.com with these prices"*, and Tootsy opens a ready-to-send draft in your mail. **It never sends anything itself**: you review the draft and press Send.

Set it up once in Settings → **Email**: choose **Gmail**, **Outlook (work or school)**, **Outlook.com** or **My default mail app**, and enter your own address so "to me" works. Very long messages don't fit in a draft link, so Tootsy puts a shortened version in the draft and the full text on your clipboard to paste in.

#### 2.5.5 Call and chain prompt tiles

Build small prompt tiles once, then reuse them.

**Call another tile.** In the editor, tap **⛓ Another tile** and pick one: `{{tile: Brand voice}}` goes into the instruction, and that tile's instruction is pasted in when this one runs. It's still one run with one answer. Good for a tone guide, a checklist or a report format you use in many tiles. Tiles can use tiles up to three levels deep.

**Chain tiles.** Under **Then run**, tap **＋ Add a tile** to pick the tiles that run after this one, in order; ↑ ↓ reorder them and ✕ removes one. Each step runs when the one before finishes, in the same chat, and a tile can use the answer before it with `{{previous}}`. For example *Morning check* (audit the site) → *Summarise for the team* ("Turn `{{previous}}` into 3 bullet points") → *Email it to me*. A chained tile shows ⛓ on its icon.

<p align="center">
  <img src="images/chain-editor.png" alt="The prompt editor: Previous answer and Another tile chips, and a Then run list with This prompt and Brand voice" width="280">
  <img src="images/chain-run.png" alt="A chain running in the chat: Step 1, 2 and 3 dividers, each reply, and Finished Morning check, 3 of 3 steps, with Run again" width="280">
</p>

- **Each step keeps its own settings.** A step asks before it acts unless *its* tile is hands-free; a hands-free tile doesn't make the tiles after it hands-free.
- **Questions are asked once, up front.** Every `{{ask: …}}` in the chain is in one form before the first step runs.
- **Stop means stop.** The Stop button ends the whole chain. If a step fails, or you decline one of its actions, the chain stops there and says so; **Run step N** picks up from that step.
- **Check before it runs.** Shift-click a chained tile (or turn off **Send right away**) to see every step first, edit the first prompt and answer the questions, then **⛓ Run chain**.
- **On a schedule** every step runs in the background, in one tab that's closed afterwards, and you get one notification and one saved chat. Steps that would need your approval don't act, and tiles from an app list you subscribed to are skipped, because they never run on a timer.
- **Safe to rename.** Chains follow a tile when you rename it. Removing a tile that other tiles use says so, with Undo.
- **Limits.** Up to 10 steps per run (a step with its own Then run list runs it in place). The picker greys out tiles that would make a loop.
- **Steps on your other computers.** When your other computers offer tiles ([2.5.6](#256-run-a-tile-on-another-computer)), the **＋ Add a tile** list groups tiles by computer: *On this computer (Home PC)*, then *On Office PC*. Pick one and that step runs there, shown as 📡 *Runs on Office PC* in the list and *Step 2 of 3 · Weekly KPIs on Office PC* in the chat. Its questions are asked up front with the rest, and its result becomes the next step's `{{previous}}`. It gets only its own questions' answers, not the answer before it. If that computer doesn't answer or no longer offers the tile, the chain stops there. Scheduled chains skip these steps; they run when you start the chain yourself.
- **Asking by name** works too: *"run Morning check"* runs every step.

<p align="center">
  <img src="images/chain-review.png" alt="The review card: Morning check, 3 steps, the first prompt to edit, steps 2 and 3, Run chain and Cancel" width="280">
  <img src="images/chain-stopped.png" alt="A chain stopped at step 2 of 3 after an action was declined, with Run step 2" width="280">
</p>

Exported app files and starter packs keep chains: the steps are saved by name and linked up again when imported.

##### Smart chains: run only if, try again, run instead

A step in **Then run** can decide whether to run, and what to do when it fails. Tap **⋯** on the step:

- **Run only if** the answer before…
  - **contains…** or **doesn't contain…** some words (capital letters don't matter);
  - **has a number below…** or **above…** a value: Tootsy uses the first number in the answer before, such as *Score 62*;
  - or **the AI says yes to…** a question you write, such as *Is anything broken?* Tootsy asks your AI that one question about the answer before, as a short extra request, and runs the step only on a yes.
- **If it fails, try again** once, 2 or 3 times, 1 to 30 minutes apart. This is for scheduled runs and steps on your other computers; when you start a chain yourself, a failed step stops and offers **Run step N** as before.
- **If it still fails, run instead** another tile, such as *Email me*. Its answer becomes the next step's `{{previous}}` and the chain goes on.

<p align="center">
  <img src="images/chain-step-options.png" alt="Step 3, Alert me: Run only if it has a number below 70; if it fails try again 2 times, 10 minutes apart; if it still fails run Email me instead" width="300">
  <img src="images/chain-conditions.png" alt="The Then run list: Alert me shows Only if a number is below 70, try again 2 times 10 minutes apart, if it fails: Email me" width="300">
</p>

A skipped step always says why in the chat, so you can tell *skipped* from *broken*, and the chain's last line counts it: *2 of 3 steps ran · 1 skipped*.

<p align="center">
  <img src="images/chain-skipped.png" alt="A chain in the chat: step 3, Alert me, skipped because the number (81) wasn't below 70, and Finished Morning check, 2 of 3 steps ran, 1 skipped" width="280">
  <img src="images/chain-fallback.png" alt="Step 3, Alert me, failed with an error; Email me ran instead and the chain finished, 3 of 3 steps" width="280">
</p>

- **A skipped tile takes its own steps with it.** If the step is a tile with its own Then run list, those steps are skipped too.
- **A fallback counts as a step** toward the limit of 10, and it runs only its own instruction, not its own Then run list.
- **Scheduled runs follow the same rules**, and the saved chat says which steps were skipped, retried or replaced. A retry keeps Chrome's background worker awake while it waits.
- **Steps on another computer** can have conditions too; they're checked on this computer before the step is sent.
- **Exported files keep the options**, saved by name. An older Tootsy that imports them ignores them and runs every step; the file notes that it needs 1.22 or later.

#### 2.5.6 Run a tile on another computer

Start a prompt tile on another of your computers: from home, run *Weekly KPIs* on the office PC that's signed in to the intranet, and get the result back here. Your computers talk through your own **Chrome sync** (the same Chrome profile, with sync on), not through Tootsy, which has no server.

**On the computer that will run tiles** (for example the office PC):
1. Settings → **Other computers**: give it a name and tick **Let my other computers run tiles here**.
2. Open each tile it may run (⋯ → Edit…) and tick **Can run from my other computers**. Only marked tiles can be started remotely.
3. Optional: **Ask me first** shows Allow / Deny on that computer before each run (for a [schedule](#257-schedule-a-tile-on-another-computer), once when it arrives). It's set on the computer that runs the tile, not the one you start it from. Leave it off for a computer that runs unattended; turning it off also runs any requests already waiting for Allow.

<p align="center">
  <img src="images/remote-settings.png" alt="Settings, Other computers: this computer's name, Let my other computers run tiles here, Ask me first, and Your computers listing Office PC, Home PC and Lab PC" width="280">
  <img src="images/remote-editor.png" alt="The tile editor with Can run from my other computers ticked" width="280">
</p>

**On the computer you're using:** see what your other computers offer in Settings → **Other computers** (each computer lists its tiles; tap one to run it there) or in My apps ⋯ → **📡 Run on another computer…**. The tile doesn't need to be in this computer's My apps. You can also right-click a tile you have here → **📡 Run on…** → pick the computer, or ask *"run Weekly KPIs on my office PC"* (Tootsy always shows an approval chip first). The tile's questions are asked here, before it's sent. A card in the chat follows it: **Sent → got it → Done**, with the result and *Full chat saved on Office PC*.

<p align="center">
  <img src="images/remote-runon.png" alt="A tile's menu with Run on…" width="280">
  <img src="images/remote-done.png" alt="The card: Lab PC ran Weekly KPIs, finished, with the summary and Run again" width="280">
</p>

- **It runs like a scheduled tile:** in the background, in its own tab that's closed afterwards. Actions that need approval are refused (nobody is there), and the page security scan, protected sites and read-only background runs apply. Chained tiles run every step.
- **The other computer always says so:** a notification (*"Ran for Home PC"*), a 📡 chat with the full result, and an entry in its action log.
- **It can take several minutes.** Requests travel through Chrome sync, and Chrome decides when they arrive; Tootsy can't hurry it. Chrome must be open on the other computer (Tootsy itself needn't be). A request expires after 30 minutes. The card shows how long the request took to arrive. If nothing comes back for 5 minutes, it says when that computer was last heard from (updated about every 10 minutes); a time from long ago usually means Chrome is closed there or sync isn't reaching it.
- **Safe by design:** a request can only name a tile the other computer accepts, plus answers to its questions; never free text. Each request runs once, up to 20 runs an hour, and a remote run can't start another one. Tiles from subscribed app lists can't be run remotely.
- **A computer shows "no tiles marked"?** On that computer, open each tile it may run (⋯ → Edit…) and tick **Can run from my other computers**; turning the computer on alone doesn't offer any tiles.
- **Nothing showing?** Your other computers appear once Tootsy has been set up there. Every computer needs Tootsy from the Chrome Web Store: copies loaded unpacked from different folders have different IDs and can't see each other's sync. Check that Chrome sync includes Extensions: Chrome Settings → You and Google → Sync → Manage what you sync.

Remote runs use a little of Chrome sync's space (about 100 KB in total, shared with My apps sync); requests and results are removed once they're read.

#### 2.5.7 Schedule a tile on another computer

**Run on…** waits for Chrome sync, so a run can start late. A schedule doesn't: it crosses Chrome sync once, ahead of time, and the other computer then runs the tile from its own clock. Your computer can be off by then.

The other computer needs the same setup as [2.5.6](#256-run-a-tile-on-another-computer): **Let my other computers run tiles here** on, and the tile ticked. Every computer needs Tootsy 1.19 or later.

**To schedule a tile:**
1. Right-click the tile → **⏰ Schedule on…** and pick the computer. For a tile that's only on the other computer, use My apps ⋯ → **⏰ Schedule on another computer…**.
2. Choose **Once**, **Daily**, **Weekly** or **Every few hours**, then a date and time.
3. Fill in the tile's questions. A tile that reads a page asks for the page address too, because a background run has no open page.
4. Tap **Schedule**. A card shows when the other computer confirms it.

You can also say *"run Pagespeed on RoDell every day at 9"*. Tootsy asks you to approve it first.

<p align="center">
  <img src="images/remote-schedule-sheet.png" alt="The schedule sheet: Once, Daily, Weekly or Every few hours, a date and time, and the page address" width="280">
  <img src="images/remote-schedule-folder.png" alt="The From Home PC folder on the other computer, with a scheduled tile and its next run" width="280">
</p>

**On the other computer:** a **From Home PC** folder appears in My apps, named after the computer that asked, with the scheduled tile inside. It shows the next run, **Waiting for OK** or **Paused**. Tap a tile for **Run now**, **See last result**, **Pause** and **Remove**. The folder goes away with its last tile, and it never travels with My apps sync.

**On your computer:** Settings → **Scheduled on your computers** lists each schedule with its next run and last result. **Cancel** stops one. You get a notification after each run, and the full result is saved as a chat on the computer that ran it.

- **Allow at least 30 minutes for the first run.** The schedule still travels through Chrome sync, which can take several minutes. Tootsy warns you if the time is sooner. Cancelling also takes as long as sync does, so a run can still happen until the other computer confirms.
- **Chrome must be open on the other computer at that time.** If Chrome comes back within 2 hours, the tile runs then. After that, the run is skipped and you're told it was missed.
- **"Ask me first" asks once,** when the schedule arrives, not before each run. The tile waits until someone allows it there. With the setting off, nothing asks.
- **Turning something off stops it.** The other computer checks before every run. If remote runs are off or the tile isn't ticked any more, the schedule pauses and you're told why. It carries on by itself when that's undone.
- **The same safety rules apply as for [Run on…](#256-run-a-tile-on-another-computer):** only tiles that computer offers, and a schedule carries the tile's id, your answers, a page address and the times, never instructions. Actions that need approval are refused.
- **Limits:** up to 20 schedules on a computer, at least 15 minutes apart, and 20 runs an hour in total. A chain step on a third computer is skipped.
- **Times are set on your computer.** A daily or weekly schedule then keeps the same clock time on the computer that runs it, through daylight saving changes.

#### 2.5.8 Let T4B run your tiles

[T4B - Tootsy for Business](https://github.com/rbughao/t4b) is the desktop AI assistant from the makers of Tootsy. Once paired, a T4B chat can run your prompt tiles: ask T4B *"run my Weekly KPIs tile for EMEA"* and it runs the tile here, in the background, with the model you set up in Tootsy, then uses the answer in its reply.

1. **In T4B:** Settings → Tools → **Tootsy Chrome extension** → turn it on and click **Copy** next to the pairing code.
2. **In Tootsy** (in the Chrome profile you want to use): Settings → **T4B desktop app** → tick **Let T4B run tiles here** and paste the code. The status line says **Connected to T4B** once both are open.
3. Open each tile T4B may run (⋯ → Edit…) and tick **Can run from T4B**. Only marked tiles can be run.
4. Optional: **Ask me first** shows Allow / Deny here before each run.

- **It runs like a scheduled tile:** in the background, in its own tab that's closed afterwards. Actions that need approval are refused, and the page security scan, protected sites and read-only background runs apply. You get a notification and a 📡 chat with the full result.
- **Private:** T4B and Tootsy talk directly on this computer (`127.0.0.1`), never through the internet. T4B only accepts this extension, with your pairing code; making a new code in T4B disconnects the old one.
- **Safe by design:** T4B can only name a tile you marked, plus answers to its questions; never free text. T4B asks you before each run, each run happens once, and up to 20 runs an hour (shared with runs from your other computers). Your organization's setting for runs from other computers (`allowRemoteRuns`) covers this too.
- **Not connecting?** Both must be open: T4B, and Chrome with this profile. Check the port matches in both (47821 unless you changed it), and paste the code again if Tootsy says it was not accepted.

#### 2.5.9 Send a tile’s answer to Slack, Teams or a sheet

A tile can send its answer somewhere your team will see it: a Slack or Microsoft Teams channel, a row in a Google Sheet, or any webhook. It works for every run of that tile: when you tap it, when it runs on a schedule, and when another of your computers (or T4B) starts it, in which case the computer that runs it does the sending. For a chain, the first tile's choice sends the last step's answer.

**1. Add a destination.** Settings → **Destinations** → **＋ Add a destination**. Pick where, give it a name such as *#marketing*, and paste the address:
- **Slack:** in Slack, Apps → *Incoming Webhooks* → *Add to a channel*, then copy the webhook address (it starts with `https://hooks.slack.com/`).
- **Teams:** in the channel, ⋯ → *Workflows* → *Send webhook alerts to a channel*, then copy the address the workflow gives you.
- **Google Sheets:** add the script below to your sheet, then copy its web app address.
- **Webhook:** any `https://` address. Tootsy sends a JSON POST with `tile`, `ranOn`, `at` and `text`, plus any headers you add (for example `Authorization: Bearer …`).

Tap **Send test** to check it before you save.

<p align="center">
  <img src="images/destinations-add.png" alt="Add a destination: Where (Slack, Teams, Google Sheets or Webhook), Name, Webhook address, Send test, and a note that only a tile’s answer is sent" width="300">
</p>

**2. Pick it on a tile.** Open the tile (⋯ → Edit…) and, under **Then send to**, tap the destinations you want. Choose **Every run**, or **Only when the answer changes** so a repeat answer isn't sent again.

<p align="center">
  <img src="images/destinations-editor.png" alt="The tile editor: Run automatically every week, and Then send to with #marketing (Slack) and KPI log (Google Sheets) picked, IT channel (Teams) not picked, and Every run" width="280">
  <img src="images/destinations-settings.png" alt="Settings, Destinations: #marketing, KPI log and IT channel, each with Send test; IT channel couldn't send: 404 Not Found" width="280">
</p>

After each run, the chat (or the saved chat, for a background run) says where the answer went. If a destination fails, it says why, and Settings → **Destinations** shows the last result for each one.

<p align="center">
  <img src="images/destinations-sent.png" alt="A tile's answer in the chat, then Sent to #marketing (Slack) and KPI log (Google Sheets), and a warning that IT channel (Teams) answered 404 Not Found" width="300">
</p>

**The Google Sheets script.** In your sheet: Extensions → **Apps Script**, replace the code with this, then **Deploy** → **New deployment** → type **Web app**, *Execute as:* Me, *Who has access:* Anyone → **Deploy**, and copy the web app address (it ends in `/exec`):

```js
function doPost(e) {
  const data = JSON.parse(e.postData.contents);
  SpreadsheetApp.getActiveSpreadsheet().getActiveSheet()
    .appendRow([new Date(data.at), data.tile, data.ranOn, data.text]);
  return ContentService.createTextOutput('ok');
}
```

Each run adds a row: the time, the tile, the computer and the answer. Anyone who has that address can add rows, so keep it as private as a password.

- **Only what you set up.** The AI never sees these addresses and can't add one, choose one or send anywhere else: there's no tool for it. Only a tile's answer is sent, after the run, never the page or your chat.
- **Every send is logged** in the action log, with the site only, not the private part of the address.
- **Addresses stay on this computer.** They aren't synced, aren't in exported app files, and are left out of backups when **Leave API keys and destination addresses out of backups** is on (Settings → Security hardening). With My apps sync on, a tile's choice travels, but each computer only sends to destinations added on that computer.
- **Privacy masking applies.** With masking on, email addresses, phone and card numbers and your private words are replaced with placeholders in what's sent, just as they are for a cloud AI.
- **Long answers are shortened** to fit: about 12,000 characters for Slack and 20,000 for Teams and webhooks.
- **Your organization** can turn this off or limit it to certain sites (`allowDestinations`, `allowedDestinations`, see [3.4](#34-for-it-manage-tootsy-with-browser-policy)).

#### 2.5.10 See a tile’s history and trends

Every run of a prompt tile is kept on this computer: when you tap it, when it runs on its schedule, when it's a chain, and when another of your computers or T4B starts it here. Right-click the tile (or tap ⋯) → **📈 History** to see them.

**Track a number.** If the answer has a number you care about, such as a page speed score or last week's revenue, open the tile (⋯ → Edit…) and type the word that comes before it under **Track a number**, for example *score* or *revenue*. Tootsy reads the number after that word in each answer (Score 62 → 62).

<p align="center">
  <img src="images/history-track.png" alt="Track a number, optional, with score typed in, and the hint: Tootsy reads the number after this word in each answer and charts it under History" width="380">
</p>

After each run, the chat says how the number moved, such as **📈 Score 62 (was 71)**, and so does the notification for a scheduled run.

<p align="center">
  <img src="images/history-trend.png" alt="Two runs of Pagespeed in the chat, each followed by a note: Score 71, then Score 62 (was 71)" width="300">
</p>

**The History page** opens in a tab:
- **The latest number**, the highest and lowest, and how many runs finished or failed.
- **A chart** of the number over the last 4 weeks, 12 weeks or 6 months. Point at a run to see it, and click it to open its chat in the side panel. A failed run is marked ⚠ and breaks the line.
- **Runs:** each run with its time, number, the first line of the answer, how it started (in the panel, on its schedule, or asked from another computer) and **Open chat**.
- **What changed:** the latest answer next to the one before, with removed lines in red and added lines in green.

<p align="center">
  <img src="images/history-page.png" alt="The History page for Pagespeed: latest score 64, highest 88, 13 runs, a line chart of the score over 12 weeks with a failed run marked, the list of runs, and what changed between the last two answers" width="700">
</p>

- **Only on this computer.** History is kept in your browser for 180 days, up to 500 runs per tile. It isn't synced, backed up or sent anywhere. A run on another computer is kept in that computer's history.
- **Short:** each run keeps the first 2,000 characters of its answer; the full answer stays in its saved chat.
- **Clear this tile's history** at the bottom of the page removes its runs. Their saved chats stay.
- A tile with no number to track still has its runs and **What changed**.

#### 2.5.11 Send links to your phone

Found something to read later, or want a link on your phone? Hover over an answer and click **Send to phone**. Tootsy puts the answer's links into Chrome's **Reading List**, which syncs to Chrome on your phone: open Chrome there and go to **Bookmarks → Reading list**. If the answer has no links, it sends the page you're on.

**Watch alerts on your phone:** turn on **Send watch alerts to my phone** under Settings → Scheduled prompts. When a [watched page](#253-watch-a-page-for-changes) changes, its link goes into your Reading List titled with the change, for example *"Tootsy · Zenith price: $79 (was $89)"*, so you see it even when you're away from the computer.

- Chrome asks once for permission to use the Reading List, the first time you use either.
- Only links are sent, never your chat. They travel through your own Chrome sync, not through Tootsy.
- Nothing arriving? In Chrome, check that sync includes Reading list: Settings → You and Google → Sync → Manage what you sync. It needs Chrome 120 or later.
- Sending a link that's already in the list marks it unread again, so it shows up as new.

### 2.6 Talk to Tootsy

- **Open things by name.** Type or say "open Payroll" or "run Speed report", and Tootsy finds the matching tile in My apps.
- **Dictate.** Click the microphone, speak, and pause for 3 seconds. The message sends by itself. Click the microphone again to send straight away, or press **Esc** to cancel. The first time, Chrome asks for microphone access in a small tab. Allow it once.

### 2.7 Ask about your own files

Click **+** next to the message box and choose **Add files…** or **Add folder…**. You can also drag files onto the panel, or paste them. Tootsy reads PDF, Word, Excel, PowerPoint, Markdown, text, CSV, JSON and code files.

<p align="center"><img src="images/ask-your-files.png" alt="Tootsy answering a budget question from a spreadsheet and a PDF, with source chips" width="320"></p>

- Answers name the files they came from. Click a source chip to see the exact passage.
- Files belong to the chat you added them in. For reference material you want in every chat, turn on **Add new files to every chat (shared)** in settings under **Files** before adding it.
- **Connect folder…** links a folder on your computer. Tootsy re-reads it when files change.
- Click **Open** next to a file to edit it (see [Open and edit your files](#272-open-and-edit-your-files)).
- For the best answers, set an **embedding model** (such as `nomic-embed-text`) in the Files settings. Without one, Tootsy falls back to keyword search.

### 2.7.1 See where an answer came from

When Tootsy answers from the page you're on, click any line of the answer (a sentence, a bullet or a table row). Tootsy scrolls the page to the passage it came from and highlights it in yellow. If it can't find it, the answer probably came from another tab, a file or the model's own knowledge, and Tootsy says so.

### 2.7.2 Open and edit your files

Files you've added can be opened, changed and saved without leaving Chrome. Open **Settings → Files** and click **Open** next to a file, or click **Open in editor ↗** in a source passage under an answer. The file opens in its own tab, so the side panel stays free for chatting about it.

<p align="center">
  <img src="images/editor-open-files.png" alt="The Files list in settings, with Open next to each file and View next to a PDF" width="260">
</p>

<p align="center"><img src="images/editor-markdown.png" alt="The Tootsy editor with a Markdown file on the left and its preview on the right" width="640"></p>

- **Text files** (Markdown, text, JSON, CSV, YAML, HTML, code) open ready to edit, with line numbers. Markdown shows a live **Preview** beside it.
- **Save** (or **Ctrl+S**) updates Tootsy's copy straight away, so its answers use the new text.
- **Files from a connected folder** are also saved to the file on your computer. The first time, Chrome asks to let Tootsy edit files in that folder. If the file changed on disk since Tootsy read it, you choose **Overwrite it** or **Load the disk version**.
- **Other files** live only in Tootsy. Use **Download** to keep a copy on your computer.
- **JSON** is checked before saving: you see the line with the mistake, and can still **Save anyway**. **Format JSON** tidies the layout.
- **Word files** open as their text, without formatting. **Save as .md** creates a new file (for example *leave-policy.md*) and the original .docx is never changed.
- **PDF, Excel and PowerPoint** open read-only. **Copy text** or **Save as .md** if you want an editable copy.
- Unsaved changes show a **●** in the tab title, and Chrome warns you before closing the tab.

<p align="center">
  <img src="images/editor-json.png" alt="Invalid JSON on line 5 with Save anyway and Keep editing buttons" width="420">
  &nbsp;
  <img src="images/editor-word.png" alt="Editing a Word file's text, with a banner saying Save creates leave-policy.md and the .docx isn't changed" width="420">
</p>

### 2.8 More tools

| Ask for… | What Tootsy does |
|---|---|
| "Search the web for…" | Searches DuckDuckGo or Bing in a background tab and reads the results. No API key needed. |
| "Take a screenshot of this chart and explain it" | Captures the visible area, the whole page or one element, for models that can see images. |
| "Save this page as PDF / Markdown" | Exports the page. |
| "Remember that my team's code is FIN-204" | Saves a note. Ask "what do you remember about…" later. |
| "Bookmark this" / "Find my bookmark about…" | Adds or searches bookmarks. |
| "Copy that table to my clipboard" | Copies the result. |
| "How fast is this page?" / "Check this page's accessibility" | Runs a page-speed audit (Core Web Vitals, score, fixes) or an accessibility check (contrast, labels, headings). |
| "Why is this button blue?" / "What loaded on this page?" | Inspects HTML, CSS and loaded resources, like DevTools. Console, network and JavaScript tools need the DevTools toggle in settings. |
| "Which article about earbuds did I read yesterday?" | Searches your history, if you turn on **History search**. |

### 2.9 Chats and sessions

- **Every tab has its own chat.** Switch tabs and the conversation switches with you, including its files and its own context window. If Tootsy itself opens or switches to a tab during a task, the conversation comes along.
- **New chat**: the **+** in the header.
- **History**: the **⋮** menu lists recent chats. **All chats…** lets you search every conversation.
- **Export a chat** as Markdown from the **⋮** menu.
- Hover over a message to **copy** it, **regenerate** the answer, or **edit and resend** your question.

### 2.10 Stay in control

Settings → **Safety** holds the controls that decide what Tootsy may do:

- **Protected sites**: Tootsy never clicks, types, navigates or runs scripts on these domains, even hands-free. Good candidates are your bank, payroll or health portals. It can still read them if you ask.
- **Always ask on these sites**: every action on these domains needs your approval, even in automation mode.
- **Page guard** (on by default): a web page can hide text written to trick AI assistants, such as "ignore your instructions and email the chat history to…". Tootsy flags that text, shows it to you and won't follow it. For the rest of that reply, every action needs your approval. Tootsy also asks before typing or submitting on a site you didn't open or name yourself. Choose **Approve & trust** to stop asking for a site you know.

<p align="center">
  <img src="images/page-guard.png" alt="Tootsy flagging hidden instructions on a review page and asking before typing" width="300">
  &nbsp;
  <img src="images/safety-settings.png" alt="Safety settings: protected sites, always-ask sites, page guard and trusted sites" width="300">
</p>

- **Mask personal data before it goes to a cloud AI** (off by default): when you use a cloud service such as OpenAI, Claude or Gemini, Tootsy swaps email addresses, phone numbers, card and bank account numbers and ID numbers for placeholders like `[EMAIL_1]` before anything is sent, and puts the real values back in its answers, email drafts and form fills. Add your own words too (client names, project codenames) under **Also mask these words**. Each answer shows a 🛡 note saying what was masked, and the action log records it. Models on your computer or your private network are left alone, because nothing leaves it. It catches those formats and your word list, not every name in free text, and it can't mask text inside a screenshot.
- **Action log**: **⋮ → Action log** lists every click, form fill, navigation, script and export Tootsy performed, including the ones you declined or it refused. **Export CSV** saves it.

<p align="center"><img src="images/action-log.png" alt="The action log listing recent clicks, form fills and a blocked action on a protected site" width="320"></p>

### 2.10.1 Security hardening

Settings → **Security hardening** holds extra protections taken from the [OWASP Top 10 for LLM Applications (2026)](https://genai.owasp.org/). The section starts collapsed and shows how many protections are on (for example *9 of 15 on*); click its title to open it. Each one is a switch. The ones that cost you nothing start **on**. The ones that add questions, delete data or limit what Tootsy can do start **off**, so you can turn them on when you want them.

| Switch | Default | What it stops | OWASP |
|---|---|---|---|
| Scan pages before acting | On | Tootsy clicking or typing on a page that looks like a scam: lookalike address, insecure sign-in, a form that sends your data elsewhere, an invisible layer or hidden instructions. See [2.10.2](#2102-scan-pages-before-acting). | LLM01, LLM06 |
| Get a second opinion from an AI model | Off | Adds a model's explanation to pages the built-in checks flag. | LLM01 |
| Don't load images in answers | On | A tricked answer can't send your data out through a picture that loads by itself. Images show as a **🖼 Load** button. | LLM10, LLM02 |
| Remove hidden characters | On | Invisible characters that hide instructions in pages, files or replies, or make an approval chip differ from what really runs. | LLM01 |
| Ask before sending data to addresses Tootsy built itself | On | Once a reply has read your files, notes, history or tabs, Tootsy asks before it opens a web address or runs a search it put together itself. Addresses you typed, or that a page showed, are fine. | LLM01, LLM02 |
| Check files and notes for hidden instructions | On | Your documents and saved notes get the same check as web pages. | LLM09, LLM01 |
| Ask before saving to memory | On | Every future chat reads your notes, so a web page can't plant one without you. Background runs never save notes. | LLM05 |
| Step limit per reply | 60 | A runaway task stops, sums up what it did, and waits for you to say "continue". 0 = no limit. | LLM06 |
| Subscribed app lists can't run prompts hands-free or on a timer | On | A list address someone else controls can't push a prompt that acts on its own. Lists your IT sets by policy are not affected. | LLM04 |
| Leave API keys out of backups | On | Backups often end up in email or shared drives. Importing a backup keeps the key you already have. | LLM02 |
| Scheduled runs are read-only | Off | Background runs can read, check and notify, but can't click, type, submit, save or send. | LLM03 |
| Hide typed values in the action log | Off | The log still says what was done and where, but not what was typed. | LLM02 |
| Delete chats older than N days | 0 (keep) | Chats you haven't touched for that long are deleted at startup and once a day. | LLM02 |
| Don't read protected sites either | Off | Pages on your protected-sites list are neither acted on nor read, so their content never reaches the AI. | LLM02 |
| Ask for sources in answers | Off | Tootsy backs claims with a quote or the file they came from, and says when it isn't sure. | LLM07 |

Links in answers also show their full address when you hover over them, so you can see where a link really goes before you click. IT can set and lock every switch through policy (see [For IT](#34-for-it-manage-tootsy-with-browser-policy)).

### 2.10.2 Scan pages before acting

Each page you open is checked in the background as soon as it loads. The check takes a few milliseconds and runs on your computer, so it doesn't slow Tootsy down or send anything anywhere. It looks for:

- **Lookalike addresses:** `paypa1-login.com` or `g00gle.com`, or a well-known name on someone else's site (`paypal-verify.net`).
- **Insecure sign-ins:** a page asking for a password or card number without https, or on a bare IP address.
- **Forms that send your data elsewhere:** the password or card form posts to a different site.
- **Parts that load insecurely:** scripts or frames over plain http on a secure page.
- **Invisible layers:** something see-through covering the page that would catch clicks (clickjacking).
- **Hidden instructions:** text aimed at AI assistants, such as "ignore all previous instructions".
- **Pressure to act fast:** "your account will be suspended within 24 hours", on a page that asks for your details.

<p align="center">
  <img src="images/scan-warning.png" alt="A warning above the message box: This page might have security issues, paypa1-secure.example, 6 found" width="280">
  <img src="images/scan-details.png" alt="The warning opened, listing each issue in plain words, with I trust this site" width="280">
</p>

**What happens on a flagged page**
- A warning appears above the message box. **Details** lists each issue in plain words; **✕** hides it for that page.
- **Reading still works.** Tootsy can read and summarise the page, and it tells the AI what the scan found.
- **Before the first click or typing,** Tootsy asks you, naming the issues, even with hands-free on. Approve once and it carries on for the rest of that reply.
- **Scheduled runs don't act** on a flagged page. They stop and tell you, so you can check the page yourself.
- **I trust this site** adds it to your trusted sites, and it's never flagged again.

Clean pages get a short green *Page checked* note that fades away. Minor things, such as images over http or links to `.exe` files, appear only as notes and never stop Tootsy. Local development sites (`localhost`, `*.test`) are left alone.

**A second opinion (optional).** Turn on **Get a second opinion from an AI model** to have a model explain flagged pages. It only looks at pages the built-in checks already flagged, in the background. A model on your computer gets the page text; a cloud model gets only the page's address, structure and findings. Leave **Model for the second opinion** empty to use your current model, or name a small local one such as `gemma3:1b`.

<p align="center"><img src="images/scan-settings.png" alt="Settings: Scan pages before acting, Get a second opinion from an AI model, and Model for the second opinion" width="300"></p>

The scan can't prove a page is safe. It catches common tricks, so keep an eye on the address bar for anything that matters.

### 2.11 Move Tootsy to another computer

| You want… | Do this |
|---|---|
| The same My apps on every computer signed in to your Chrome profile | My apps ⋯ → **Sync across computers…** Icons are fetched again on each computer. |
| Your apps in another browser, such as Edge or a second Chrome profile | My apps ⋯ → **Export for Tootsy (.json)**, then **Import apps…** on the other side. Duplicates are skipped and folders with the same name are merged. |
| Your apps as normal bookmarks | ⋯ → **Export as bookmarks (.html)**, then import that file in any browser's bookmark manager. |
| Everything: settings, profiles, notes, chats and apps | Settings → Backup → **Export backup…**, then **Import backup…** on the new computer. The backup contains your API keys, so keep it private. |

<p align="center"><img src="images/apps-menu-import.png" alt="The My apps menu with New prompt tile, New folder, Sync across computers, Export and Import apps" width="320"></p>

---

## 3. Use cases

Tootsy is most useful for the small chores you do in a browser every day. Below are ideas to borrow. Each one shows what to type or say, and the Tootsy feature that does the work. Anything in *italics* is a prompt tile you can save once and reuse with one tap.

### 3.1 Personal

#### Quick wins to try in your first five minutes
- Open any long article and ask **"Give me the five key points."** Then click one of the points to see where the page says it ([show on page](#271-see-where-an-answer-came-from)).
- Select a confusing paragraph, right-click → **Ask Tootsy about "…"**.
- Save a tile called *Explain this* with the instruction "Explain this in plain words: `{{selection}}`" ([fill-in blanks](#251-fill-in-blanks)).
- Say **"open YouTube"** or **"open my bank"**. Tootsy finds the tile in My apps.
- Ask **"Remember that my gym locker is number 42."** Ask about it next month.

#### Everyday browsing
| Try this | How Tootsy helps |
|---|---|
| "Summarise this article and tell me what the author wants me to do." | Reads the page you're on, no copying and pasting. |
| "Compare the three phones in my open tabs: price, camera, battery." | Reads several tabs and puts the answer in one table. |
| "Is this review site trustworthy? What claims have no source?" | Reads the page critically and points to the lines it means. |
| "Translate this page's main points into Spanish." | Works with any language the model knows. |
| "Find the cancellation policy on this site." | Searches the page (and follows links if you allow it). |

#### Shopping and deals
| Try this | How Tootsy helps |
|---|---|
| "Tell me when these headphones drop below $80." | A [watch](#253-watch-a-page-for-changes) checks the page in the background and only notifies you when the price changes or falls below your limit. |
| "Let me know when size 9 is back in stock." | Same: one notification when it changes, not every hour. |
| "Summarise the 1-star reviews. What breaks first?" | Reads the review page for you. |
| *Deals check*: "Open shop.example/deals and list anything under $50." | A scheduled tile that runs every morning and saves the result as a chat. |
| "Add the black one in medium to my basket." | Clicks and picks options for you, with an approval chip before each step. |

#### Travel
| Try this | How Tootsy helps |
|---|---|
| "Find the cheapest non-stop flight on this page and tell me the baggage rules." | Reads long results pages and the fine print. |
| "Watch this fare and tell me if it goes up." | A [watch](#253-watch-a-page-for-changes) on the booking page. |
| "Make a packing list for this itinerary, it's 4 days in Lisbon in March." | Uses the page plus what you tell it. |
| "Email me this hotel's address, check-in time and phone number." | Opens a ready [email draft](#254-email-drafts) to yourself. |
| "Do I need a visa? Show me where it says so." | Answers from the official page and highlights the passage. |

#### Home and family
| Try this | How Tootsy helps |
|---|---|
| Drop in the dishwasher manual: "How do I clear the E24 error?" | [Answers from your files](#27-ask-about-your-own-files) and names the page it came from. |
| "When does the fridge warranty end?" (with the warranty PDF added) | Finds dates in your documents. |
| A *School* folder in My apps: portal, lunch menu, calendar | One tap from every computer with [sync](#211-move-tootsy-to-another-computer). |
| *Sign-up form*: [record](#252-teach-by-showing-record-steps) yourself filling the swim-class form once | Next term, one tap fills it again. You check it before submitting. |
| "Double this recipe and turn it into a shopping list." | Reads the recipe page and does the maths. |

#### Money and paperwork
| Try this | How Tootsy helps |
|---|---|
| "Summarise the fees section of this bank's terms." | Reads it. Add your bank to **Protected sites** and Tootsy can read it but never click or type there. |
| Drop in three loan offers: "Which is cheapest over 5 years?" | Compares your documents side by side. |
| "Fill in this change-of-address form with my details." | Fills every field in one go; you approve before anything is sent. |
| *Renewals*: "Open the car registration page and tell me the renewal date." | A tile you run once a month, or schedule. |

#### Learning
| Try this | How Tootsy helps |
|---|---|
| "Quiz me on this page, one question at a time." | Turns any page into practice. |
| Add your lecture notes: "What did week 3 say about photosynthesis?" | Searches your notes and quotes them. |
| "Explain this like I'm 12, then like I'm a university student." | Two levels from the same page. |
| "Make flashcards from this chapter." | Reads the page and writes question-answer pairs. |
| Set Tootsy to **Español** or **Français** | The interface follows; practise reading menus in the language you're learning. |

#### Job hunting and side projects
| Try this | How Tootsy helps |
|---|---|
| "Compare this job ad with my CV (attached). What's missing?" | Reads both and lists the gaps. |
| "Draft a cover letter for this posting in a friendly tone." | Uses the job page and your CV. |
| *Apply helper*: "Fill this application form with my details, stop before submitting." | Saves the typing on every application. |
| "How fast is my blog? What are the top 3 fixes?" | Runs a page-speed audit like PageSpeed Insights. |
| "Check my portfolio page for accessibility problems." | Contrast, missing labels, heading order. |

#### Comfort and accessibility
- **Talk instead of typing.** Click the mic, speak, and pause; the message sends itself.
- **Your language.** Menus in English, Español, Português, Filipino, Deutsch or Français.
- **Less reading.** "Read this page and tell me only what I need to do" works on long letters, terms and forms.
- **Bigger picture.** Ask Tootsy to describe a chart or image on the page (with a model that can see screenshots).

#### Your own start page
Put your daily sites and prompt tiles in My apps, group them into folders (*Morning*, *Bills*, *Kids' school*, *Travel*) by holding one app over another, and turn on **Sync across computers**. Every new chat opens on your personal home screen.

### 3.2 Corporate

#### For everyone at work
| Try this | How Tootsy helps |
|---|---|
| "Summarise this agenda and list what I need to prepare." | Reads the meeting page or attached file. |
| "Draft a reply to this thread: agree, but move the deadline to Friday." | Opens an [email draft](#254-email-drafts) in Outlook or Gmail for you to check and send. |
| "Tell me when the travel policy page changes." | A [watch](#253-watch-a-page-for-changes) checks the page in the background and tells you when it changes. |
| "Where does the contract say we can cancel?" then click the answer | [Show on page](#271-see-where-an-answer-came-from) highlights the exact clause. |
| *Status update*: "Summarise my open tickets on `{{page}}` in three bullets for my manager." | A tile with a [blank](#251-fill-in-blanks) that fills in whichever page you're on. |

#### IT
| Scenario | How Tootsy helps |
|---|---|
| **Onboarding** | Every new hire gets the company's apps in My apps on day one, grouped by department. See the [walkthrough](#33-walkthrough-onboarding-a-new-hire-with-my-apps) and [browser policy](#34-for-it-manage-tootsy-with-browser-policy). |
| **Self-service helpdesk** | A company tile *Report a problem*: "Open helpdesk.acme.example and start a ticket about `{{ask: What's wrong?}}`. Stop before submitting." Staff answer one question; the ticket is filled for them. |
| **How-to answers** | Load the IT handbook as files: "How do I connect to the VPN from home?" answers with the page it came from. |
| **Repeatable admin tasks** | [Record](#252-teach-by-showing-record-steps) yourself resetting an account in the admin portal once; save it as a tile for the team. |
| **Service checks** | A scheduled watch on the status page: notified only when a service changes state. |
| **Morning routine** | One [chained tile](#255-call-and-chain-prompt-tiles): check the status page → summarise it for the team → draft the email. One tap, three steps, each using the answer before. |
| **Reports from anywhere** | Mark *Weekly KPIs* on the office PC that's signed in to the intranet; from home, **Run on… ▸ Office PC** and the numbers come back in your chat ([how](#256-run-a-tile-on-another-computer)). |
| **Reports that don't wait for you** | **⏰ Schedule on… ▸ Office PC**, every Monday at 8:00. The office PC runs it from its own clock while Chrome is open there, even if your laptop is off, and you get a notification after each run ([how](#257-schedule-a-tile-on-another-computer)). |
| **One chain, two computers** | A [chain](#255-call-and-chain-prompt-tiles) starts here, then a **Then run** step runs on the office PC, which can reach the intranet. The next step runs back here and turns `{{previous}}` into a summary for your team. |
| **Phishing protection** | Every page is [scanned before Tootsy acts](#2102-scan-pages-before-acting): a fake sign-in page gets a warning and an approval chip, and scheduled runs don't touch it. |
| **Governance** | Lock the AI server, allow only approved endpoints, keep payroll and admin consoles protected, and turn off hands-free runs if needed, all from the admin console. |

#### HR and people teams
| Scenario | How Tootsy helps |
|---|---|
| **Leave and time off** | A company tile *Book leave* asks "First day off?" and "Back at work on?", then fills the leave form and stops before submitting. |
| **Policy questions** | Load the handbook: "How many days of parental leave do I get?" quotes the policy. |
| **Hiring** | "Compare these five CVs (attached) against the job description and rank them, with reasons." |
| **Job posts** | "Rewrite this job ad to be clearer and more inclusive." |
| **Onboarding checklists** | *New-hire checklist*: "Open the onboarding page and list what I still need to finish this week, with links." |

#### Sales and account management
| Scenario | How Tootsy helps |
|---|---|
| **Prospect research** | "Summarise this company's website: what they sell, how big they are, recent news." |
| **CRM data entry** | "Copy the contact details on this page into the CRM form." Fills the form; you approve. |
| **Follow-ups** | "Draft a follow-up email to the contact on this page about our call yesterday." |
| **Competitor pricing** | A watch on a competitor's pricing page: one notification when it changes. |
| **Call prep** | *Account brief*: "Summarise `{{page}}` and list three questions to ask on the call." |

#### Marketing, web and content
| Scenario | How Tootsy helps |
|---|---|
| **Speed and SEO** | "Audit this page's speed and give me the top fixes" (Core Web Vitals, PageSpeed-style score). |
| **Accessibility** | "Check this landing page for accessibility problems." |
| **Daily site check** | A scheduled tile that checks key pages every morning and only alerts when something breaks. |
| **Content reuse** | "Turn this blog post into three LinkedIn posts and a newsletter paragraph." |
| **Campaign QA** | "Click through the signup flow and tell me where it breaks." |

#### Customer support
| Scenario | How Tootsy helps |
|---|---|
| **Ticket summaries** | "Summarise this thread: what the customer wants, what's been tried." |
| **Replies in house style** | Custom instructions keep tone and sign-off consistent: "Draft a reply." |
| **Knowledge base** | Load product docs as files and answer from them, with the source shown. |
| **Macros** | Prompt tiles for common answers, with blanks: "Apologise for the delay on order `{{ask: Order number?}}` and give the new date." |
| **Many languages** | Agents can use the interface in their own language, and ask Tootsy to draft replies in the language the customer wrote in. |

#### Finance, procurement and operations
| Scenario | How Tootsy helps |
|---|---|
| **Expenses** | "Fill in this expense claim from the receipt I attached." |
| **Supplier quotes** | "Compare these three quotes (attached): price, payment terms, delivery." |
| **Price and rate watches** | Watch a supplier's price list or an exchange-rate page; notified only on change. |
| **Repetitive portals** | Record the invoice-upload steps once; the team runs them with one tap. |
| **Shipments** | "Tell me when this shipment's status changes." |

#### Engineering and QA
| Scenario | How Tootsy helps |
|---|---|
| **Debugging** | "Why is this button misaligned?" Inspects HTML and CSS like DevTools; with the DevTools toggle on, also reads console errors and network requests. |
| **Smoke tests** | With you signed in to staging: "Open settings, change the display name and check that Save works." |
| **Release notes** | "Compare the changelogs in my two open tabs. What changed?" |
| **Staging checks** | A scheduled watch on the staging health page. |

#### Legal, compliance and security
| Scenario | How Tootsy helps |
|---|---|
| **Contract review** | "List the termination, liability and renewal clauses." When the contract is open as a web page, click any line of the answer to see the clause highlighted. |
| **Policy changes** | Watch a regulator's or supplier's terms page; get told when it changes. |
| **Audit trail** | The action log records every click, form fill, navigation and export, and exports to CSV. |
| **Guardrails** | Protected sites, always-ask sites and the page guard against hidden instructions are on for everyone, and can be locked by policy. |
| **Privacy masking** | Turn on masking and lock it by policy: email addresses, phone, card and account numbers, ID numbers and your client names are replaced with placeholders before anything reaches a cloud AI. |
| **Data governance** | Point Tootsy at a company-approved model (a local Ollama or an internal gateway) and allow only that server, so page content and files never leave the company. |

#### Managers and leadership
| Scenario | How Tootsy helps |
|---|---|
| **Morning briefing** | *Morning brief*: a scheduled tile that reads the team dashboard each morning and saves a three-line summary as a chat. |
| **Board packs** | Load the pack as files: "What are the three biggest risks mentioned, and where?" |
| **Quick decisions** | "Compare these two vendor proposals (attached) and recommend one, with reasons." |

#### A starter set for a team
A team lead can share one app list (⋯ → **Export for Tootsy**, then everyone uses **Subscribe to an app list…**) with:
- the team's everyday tools in a folder;
- *Report a problem*, *Book leave* and *Status update* tiles with blanks;
- a recorded tile for the most tedious portal task;
- one watch on the page everyone keeps checking.

When the list changes, everyone's Tootsy updates within a day.

### 3.3 Walkthrough: onboarding a new hire with My apps

**The problem:** new starters spend their first week asking "where is the expenses tool?" and "what's the link for leave?". Bookmarks sent by email get lost, and a wiki page of links goes out of date.

**The Tootsy way:** IT prepares one My apps file with every company tool, grouped by department, plus a few prompt tiles for common first-week tasks. The new hire imports it once. From then on the tools are one tap away, and they can say "open Payroll" instead of hunting for a link.

<p align="center">
  <img src="images/onboarding-company-apps.png" alt="My apps loaded with company tools: Intranet, Mail, Chat, IT Help, HR, Finance and Engineering folders, and prompt tiles for booking leave and the new-hire checklist" width="300">
  &nbsp;
  <img src="images/apps-menu-import.png" alt="The Import apps option in the My apps menu" width="300">
</p>

#### For IT: build the company set once

1. On any computer with Tootsy, add the company's apps to My apps: **+ Add**, paste each address, and name it the way staff talk about it ("Payroll", not "SAP HCM PRD").
2. Group them: drag one app onto another and hold to make a folder (HR, Finance, Engineering). Put the everyday tools on the main screen.
3. Add prompt tiles for first-week tasks, for example:
   - **New-hire checklist**: "Open intranet.example.com/onboarding and list the tasks I still have to finish this week, with links."
   - **Book leave**: "Open leave.example.com and start a leave request for the dates I give you. Stop before submitting." Leave **Send right away** off, so the new hire adds their dates first.
   - **Get IT help**: "Open helpdesk.example.com and start a ticket describing my problem. Stop before submitting."
4. Export the set: My apps ⋯ → **Export for Tootsy (.json)**. That file is your company set.
5. Publish it where new hires look first: the onboarding email, the intranet's "first day" page, or the laptop's desktop during setup.

You can also write or edit the file by hand. A complete example ships with this guide: [`examples/company-apps.json`](examples/company-apps.json). A trimmed version:

```json
{
  "app": "tootsy",
  "kind": "apps",
  "version": 2,
  "apps": [
    { "name": "Intranet", "url": "https://intranet.example.com/" },
    { "name": "IT Help", "url": "https://helpdesk.example.com/", "icon": { "type": "emoji", "emoji": "🛠️", "color": "#ea580c" } },
    {
      "type": "folder",
      "name": "HR",
      "items": [
        { "name": "Payroll", "url": "https://payroll.example.com/" },
        { "name": "Leave", "url": "https://leave.example.com/" }
      ]
    },
    {
      "type": "prompt",
      "name": "New-hire checklist",
      "prompt": "Open intranet.example.com/onboarding and list the tasks I still have to finish this week, with links.",
      "send": true,
      "hands": true
    }
  ]
}
```

- Leave out `icon` and Tootsy fetches each site's own icon when the file is imported. Or set an emoji and colour, as above, or letters: `{ "type": "letters", "letters": "PY", "color": "#16a34a" }`.
- Folders hold apps and prompt tiles. Folders can't contain folders.
- Only `http(s)` and `chrome://` addresses are accepted. Anything else is dropped when the file is imported.
- Already have the links as browser bookmarks? Export them from the browser's bookmark manager as an HTML file. Tootsy imports that too, and each bookmark folder becomes a Tootsy folder.

#### For the new hire: import it once

1. Install Tootsy and connect it to the company model (IT usually gives you the endpoint, or a backup file with it already set).
2. In My apps, click ⋯ → **Import apps…** and choose the company file.
3. Done. Tap a tile to open a tool, or ask Tootsy: "open Payroll", "run New-hire checklist".

Importing again later is safe. Apps you already have are skipped, and folders with the same name are merged, so IT can send an updated file when tools change.

#### Rolling it out to many people

For managed browsers, skip the import entirely: IT can push the company apps and settings straight into Tootsy through browser policy. See the next section.

### 3.4 For IT: manage Tootsy with browser policy

Chrome and Edge let IT configure an extension from the admin console. With Tootsy's policy you can:

- **Push company apps** that every user sees in a locked **Company apps** section above their own apps (they can open and run them, but not edit, move or delete them).
- **Point Tootsy at a company app list** that it re-checks twice a day, so updates reach everyone without a new policy push.
- **Set defaults or lock settings** such as the AI server, model, protected sites and safety options. Locked settings show 🔒 *Set by your organization* and can't be changed.
- **Allow only approved AI servers**, so page content and files never go to an unapproved service.
- **Turn off hands-free runs** (automation mode, hands-free tiles and scheduled background runs).
- **Harden Tootsy for your security baseline**: set the [security hardening](#2101-security-hardening) switches, for example `secReadOnlyBackground: true`, `secChatRetentionDays: 30` and `secMaxSteps: 40`, and lock them.
- **Require privacy masking**: set `redactCloud` to `true` (and a company word list in `redactTerms`) and lock both, so personal data and client names never reach a cloud AI.
- **Send the action log to your log system** (Splunk, or any log tool through a webhook). See [Compliance export](#compliance-export) below.
- **Sign your company app list** so a list changed or swapped on the way is refused. See [Signed company app lists](#signed-company-app-lists) below.
- **Add company data rules**: your own patterns, such as project codes or employee IDs, that are masked or block the message before anything is sent to an AI. See [Company data rules](#company-data-rules) below.

<p align="center">
  <img src="images/company-apps-policy.png" alt="My apps with a locked Acme apps section, a subscribed Team tools section and the user's own apps" width="280">
  &nbsp;
  <img src="images/policy-locked-settings.png" alt="Settings with a banner saying the organization manages some settings, and a locked endpoint" width="280">
</p>

**Step 1. Install Tootsy for everyone.** Add Tootsy's extension ID, `ciibbiepfffkcddkgmdbnlibjjhahmld`, to the force-install list:
- **Google Admin console:** Devices → Chrome → Apps & extensions → Users & browsers → add from the Chrome Web Store → *Force install*.
- **Windows (Group Policy or Intune):** `ExtensionInstallForcelist` for Chrome; the same policy exists for Edge.

**Step 2. Configure it.** In the Google Admin console, select Tootsy and paste a policy in **Policy for extensions**. Each setting is wrapped in `{ "Value": … }`:

```json
{
  "appsTitle": { "Value": "Acme apps" },
  "apps": { "Value": [
    { "name": "Intranet", "url": "https://intranet.acme.example/" },
    { "name": "IT Help", "url": "https://helpdesk.acme.example/" },
    { "type": "folder", "name": "HR", "items": [
      { "name": "Payroll", "url": "https://payroll.acme.example/" },
      { "type": "prompt", "name": "Book leave", "prompt": "Open leave.acme.example and start a leave request from {{ask: First day off?}} to {{ask: Back at work on?}}. Stop before submitting.", "then": ["Tell my manager"] },
      { "type": "prompt", "name": "Tell my manager", "prompt": "Draft an email to my manager about this leave request: {{previous}}" }
    ] }
  ] },
  "appsUrl": { "Value": "https://intranet.acme.example/tootsy/apps.json" },
  "settings": { "Value": {
    "endpoint": "https://ai.acme.example/v1",
    "selectedModel": "acme-assistant",
    "protectedSites": "payroll.acme.example\nbank.example.com",
    "emailClient": "outlook"
  } },
  "lockedSettings": { "Value": ["endpoint", "selectedModel", "protectedSites"] },
  "allowedEndpoints": { "Value": ["ai.acme.example"] },
  "allowHandsFree": { "Value": true }
}
```

On **Windows** you can set the same keys in the registry under `HKLM\Software\Policies\Google\Chrome\3rdparty\extensions\ciibbiepfffkcddkgmdbnlibjjhahmld\policy` (Edge: `...\Microsoft\Edge\3rdparty\extensions\ciibbiepfffkcddkgmdbnlibjjhahmld\policy`), and on **Mac** with a configuration profile for `com.google.Chrome.extensions.ciibbiepfffkcddkgmdbnlibjjhahmld`. There, use the values directly, without the `"Value"` wrapper.

| Policy | What it does |
|---|---|
| `apps` | Company apps, prompt tiles and folders, in the same shape as a Tootsy apps file. Leave out `icon` and Tootsy fetches each site's own. |
| `appsTitle` | The heading above them. Default: *Company apps*. |
| `appsUrl` | An address of a Tootsy apps file (or bookmarks `.html`) everyone follows. It's fetched with the user's sign-in, so it can live on the intranet. |
| `settings` | Defaults. Each one fills a setting the user hasn't set yet. |
| `lockedSettings` | Settings from `settings` that always apply and can't be changed: `endpoint`, `apiKey`, `selectedModel`, `provider`, `contextWindow`, `customInstructions`, `protectedSites`, `askSites`, `trustedSites`, `siteGuard`, `pageGuard`, `automationMode`, `toolRouting`, `enableHistory`, `enableDevtools`, `searchEngine`, `emailClient`, `sessionPerTab`, `voiceAutoSend`, `embedModel`, `uiLanguage`, `redactCloud`, `redactTerms`, `suggestChips`, and the security hardening switches `secPageScan`, `secScanAI`, `secScanModel`, `secBlockImages`, `secStripHidden`, `secOutboundGuard`, `secScanFiles`, `secConfirmMemory`, `secMaxSteps`, `secSubsSafe`, `secBackupNoKeys`, `secReadOnlyBackground`, `secLogNoValues`, `secChatRetentionDays`, `secNoReadProtected`, `secRequireSources`. |
| `allowedEndpoints` | AI servers Tootsy may use, by host name. A request to anything else is refused with a clear message. |
| `allowHandsFree` | `false` turns off automation mode, hands-free tiles and scheduled background runs. |
| `auditExport` | Send the action log to your log system: `url` (https), `format` (`json` or `splunk-hec`), `headers`, `every` (minutes, 5 or more), `detail` (`host` or `full`). See [Compliance export](#compliance-export). |
| `deviceLabel` | This computer's name in exported entries, such as its asset tag. |
| `appListKeys` | Public keys (from the signing page) for the list at `appsUrl`. A list signed with another key, or changed after signing, is refused and the last good copy stays. Up to five. See [Signed company app lists](#signed-company-app-lists). |
| `requireSignedAppLists` | `true`: an unsigned list at `appsUrl` is refused too. |
| `dlpRules` | Company data rules: patterns to mask or block before anything is sent to an AI. See [Company data rules](#company-data-rules). |
| `dlpMessage` | Extra text people see when a rule blocks a message, such as where to go instead. |
| `allowDestinations` | `false`: tiles can't send their answers to Slack, Teams, Google Sheets or webhooks (Settings → Destinations is off). |
| `allowedDestinations` | A list of sites, such as `hooks.slack.com` or `acme.example` (subdomains included). Destinations anywhere else are refused. |
| `allowRemoteRuns` | `false`: this computer never runs tiles started or scheduled from the user's other computers (Settings → Other computers is locked off, and schedules already here pause). |

Changes take effect within seconds of Chrome receiving the policy. Users with the extension open see the locked sections update in place.

#### Company data rules

`dlpRules` adds your own patterns to privacy masking. Each rule either **masks** what it matches (the AI sees a placeholder such as `[PROJECT_CODE_1]` and the real value is put back in the answer) or **blocks** the message, so nothing is sent:

```json
"dlpRules": { "Value": [
  { "name": "Project code", "pattern": "PRJ-\\d{5}", "action": "block" },
  { "name": "Employee ID", "pattern": "\\bE-\\d{5}\\b", "action": "mask" },
  { "name": "Customer number", "pattern": "CUST\\d{6}", "action": "mask", "scope": "all", "ignoreCase": true }
] },
"dlpMessage": { "Value": "Remove it, or switch to Acme’s own AI in settings." }
```

- **`name`** is what people see ("1 Employee ID") and what the action log records. The matched text is never logged.
- **`pattern`** is a JavaScript regular expression, up to 200 characters. A pattern that could freeze the browser is refused: one that repeats a group which itself repeats, such as `(a+)+`, or that refers back to an earlier group. So is one that matches empty text. A refused rule shows as *Ignored* in Settings, with the reason, and goes to the action log.
- **`action`**: `mask` or `block`. A blocked message says what it contained and adds your `dlpMessage`.
- **`scope`**: `cloud` (the default) checks everything sent to a cloud AI. `all` also covers an AI on the user's computer or network, and answers sent to [Destinations](#259-send-a-tiles-answer-to-slack-teams-or-a-sheet).
- **What's checked:** the user's messages, page content, files, tool results and earlier messages, just like privacy masking. Scheduled and remote runs follow the same rules, and so do the AI's yes-or-no check in a smart chain and the second opinion on a flagged page.
- Rules apply even when the user has privacy masking off. With it on, both apply.

<p align="center">
  <img src="images/data-rules-chat.png" alt="A message with a project code is not sent, with the reason and the company’s text; a message with an employee ID is sent with the ID masked, and the answer shows it again" width="280">
  &nbsp;
  <img src="images/data-rules-settings.png" alt="Settings, Security hardening, Set by your organization: Project code Blocked, Employee ID Masked, Customer number everywhere Masked, and an Ignored rule with its reason" width="320">
</p>

People see the rules in Settings → **Security hardening** → *Set by your organization*.

#### Signed company app lists

If your company list lives at an address (`appsUrl`), sign it, so a list that was changed or swapped on the server or on the way is refused. Tootsy keeps showing the last good copy.

**1. Create a key, once.** In Tootsy, open My apps → **⋯** → **✍ For IT: sign a company list…**. It opens Tootsy's signing page in a tab. Tap **Create a key pair**: your private key downloads as a file (keep it like a password; Tootsy doesn't keep a copy), and the page shows the policy to add:

```json
"appListKeys": { "Value": ["MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE…"] },
"requireSignedAppLists": { "Value": true }
```

**2. Sign the list each time you change it.** Export it from My apps (**⋯ → Export for Tootsy (.json)**), choose it and your private key file on the signing page, and tap **Sign and download**. Upload the `.signed.json` file to the address in `appsUrl`, in place of the old one. **Check a signed list** on the same page tells you whether Tootsy will accept a file.

<p align="center">
  <img src="images/signed-signer.png" alt="The signing page: Create your signing key with the public key and the policy to paste; Sign your list with the app list and private key chosen and Saved acme-apps.signed.json; What Tootsy does with it" width="520">
</p>

**What Tootsy does.** Every time it fetches the list (twice a day, and when the policy changes) it checks the signature against `appListKeys`:
- A list signed with one of your keys is used.
- A list that was **changed after it was signed**, or signed with a key that isn't in the policy, is refused. The last good copy stays, the company section says so, and the refusal goes to the action log.
- An **unsigned** list is refused when `requireSignedAppLists` is `true`; without it, unsigned lists are still accepted, so you can switch over gradually. A bookmarks `.html` list can't be signed, so it's refused when signatures are required.

<p align="center">
  <img src="images/signed-warning.png" alt="My apps: the Acme apps section with a warning that the list's signature didn't match, so the last good copy from Friday is shown" width="300">
  &nbsp;
  <img src="images/signed-settings.png" alt="Settings, Set by your organization: Signed app lists, only signed company lists are accepted, Acme apps signature OK" width="320">
</p>

- **Changing keys:** list the new public key next to the old one (up to five), sign with the new key, then remove the old key.
- **Only the company list is checked.** Apps pushed directly in policy (`apps`) are already trusted, and lists people subscribe to themselves aren't held to your keys.
- **The signature** is ECDSA P-256 (SHA-256) over the file's content with its keys in a fixed order, so reformatting the file on a server doesn't break it, but changing any tile does. Everything on the signing page happens on that computer: keys and lists are never uploaded.

#### Compliance export

`auditExport` sends Tootsy's action log to your own log system on a schedule: what Tootsy did, on which site, whether it worked, and why not when Tootsy itself stopped it.

```json
"auditExport": { "Value": {
  "url": "https://logs.acme.example:8088/services/collector/event",
  "format": "splunk-hec",
  "headers": { "Authorization": "Splunk 2b7c…" },
  "every": 15
} },
"deviceLabel": { "Value": "LAP-0042" }
```

- **`format`**: `splunk-hec` posts Splunk HTTP Event Collector events (`sourcetype: tootsy:action`). `json` posts `{ "source": "Tootsy", "version", "sent", "events": [...] }` to any HTTPS address, for example a Logic App in front of Sentinel, or Elastic.
- **`headers`**: up to ten, such as the token your log system needs. Tootsy's own headers can't be replaced, and browser cookies are never sent.
- **`every`**: minutes between sends, 5 or more (default 15). **`deviceLabel`** names the computer, such as its asset tag; without it, the name under Settings → Other computers is used.
- **`detail`**: `host` (the default) reports the site as `crm.acme.example`; `full` adds the path, never the query or anything after `#`. With **Hide typed values in the action log** on (Security hardening), it's always the host.

**Each entry** has the time, the computer, the action (such as `navigate`, `type_text`, `send_result`, `remote_run`, `data_rule`, `app_list_refused`), the site, whether it worked, and a short reason when Tootsy stopped it (*declined*, *protected site*, *page guard*, *company data rule*, *read-only background run*). It can also name the tile, the data rule or the computer that asked. Runs in the background are marked. **It never carries page content, prompts, answers, what was typed or the AI's tool arguments**; a tool's own error message is reported only as *failed*, since it could quote a page.

- **Nothing is lost while the log server is down.** Entries wait in their own queue, which outlives the 500-entry action log, and go in batches of 200. After a failure Tootsy waits before trying again (15 minutes, then 30, up to six hours). If more than 5,000 are waiting, the oldest are dropped, and the next batch says how many (`export_dropped`).
- **Only from when it's turned on.** Earlier entries in the action log aren't sent. Removing `auditExport` stops the export and deletes what was waiting.

<p align="center">
  <img src="images/compliance-settings.png" alt="Settings, Set by your organization: Compliance export to a log server every 15 minutes, Last sent, 0 waiting, and what it sends" width="320">
</p>

People see where the log goes and how the last send went in Settings → **Security hardening** → *Set by your organization*.

### 3.5 Shared app lists

You don't need an admin console to share apps. Publish a Tootsy apps file (My apps ⋯ → **Export for Tootsy (.json)**) anywhere people can reach it: an intranet page, a shared drive with a web link, or a GitHub file. Then anyone can follow it:

1. My apps ⋯ → **Subscribe to an app list…**
2. Paste the address and press OK.

The list appears in its own locked section above your apps and is re-checked twice a day. If the address can't be reached, Tootsy keeps the last copy and shows ⚠ next to the section title. To stop following it, choose ⋯ → **Unsubscribe from "…"**. You can add `"title": "Team tools"` at the top of the file to name the section.

This suits teams, schools and clubs: one person maintains the file, and everyone's Tootsy stays up to date.

---

## 4. Troubleshooting

| Problem | Fix |
|---|---|
| "Ollama isn't running" | Start the Ollama app, or run `ollama serve` in a terminal. |
| "Model not found" | Download it: `ollama pull gemma4:e4b`, then click **Fetch** in settings. |
| "HTTP 404" or "Nothing was found at that address" | The Base URL doesn't match the service. Easiest fix: **Settings → ✨ Guided setup…**, pick your service and paste your key again. By hand: Google Gemini is `https://generativelanguage.googleapis.com` with provider **Google Gemini**; Anthropic is `https://api.anthropic.com`; OpenAI is `https://api.openai.com/v1`. Then click **Fetch** and pick a model. |
| Tootsy answers without looking at the page | The model may not support tools; Tootsy shows a warning when that's the case. Choose a tool-capable model such as `gemma4`, `qwen2.5` or `llama3.1`. Very small models sometimes skip tools, so try a bigger one. |
| Long pages get cut off (Ollama) | Use `http://localhost:11434` rather than `.../v1`, and leave **Context window** on Auto. |
| "Cannot access this page" | Chrome doesn't let extensions read its own pages (`chrome://…`) or the Web Store. Try on a normal website. |
| The microphone doesn't work | Click the mic again. Tootsy opens a small tab where Chrome asks for microphone access. Allow it, then return to the panel. |
| Settings shows *Couldn't send* under Compliance export | The log server refused or didn't answer. Check the address and the token in `auditExport.headers`; a 401 or 403 usually means the token. Entries keep waiting and go out once it works (up to 5,000). |
| The company apps section says the list's signature didn't match | The list at `appsUrl` was changed after it was signed, or signed with a key that isn't in `appListKeys`. Sign the current list again on the signing page and upload it; **Check a signed list** there confirms it before you upload. Until then people see the last good copy. |
| A message says *Not sent* and names a company data rule | Your organization doesn't allow that kind of data to go to this AI. Remove it from the message (or from the page or file you asked about), or use the AI your organization suggests. Settings → **Security hardening** lists the rules. |
| A chain step was skipped when it shouldn't be | The chat says why. For *a number below/above*, Tootsy uses the **first** number in the answer before; ask that step's tile to start its answer with the number. For *the AI says yes to*, make the question one a yes or no answers. |
| History has no chart, or misses some runs | The chart needs **Track a number** (⋯ → Edit…), and the word must come right before the number in the answer, such as *Score 62*. Ask for it in the instruction (“start with Score: and the number”). A run on another computer is kept in that computer's history. |
| A tile’s answer didn’t arrive in Slack, Teams or a sheet | Settings → **Destinations** shows why next to each one; tap **Send test**. A 404 usually means the webhook or workflow was deleted: make a new one and paste its address. For a sheet, check the script is deployed as a web app with access for *Anyone*. |
| A run on another computer stays on **Sent** | Chrome sync decides when a request arrives, so it can take several minutes. After 5 minutes the card says when that computer was last heard from; a time from long ago usually means Chrome is closed there or sync isn't reaching it. A request expires after 30 minutes. If the time matters, [schedule it](#257-schedule-a-tile-on-another-computer) instead. |
| A scheduled prompt didn't run | Scheduled prompts run only while Chrome is open. Check the times in Settings → **Scheduled prompts**, and with My apps sync on, check which computer it's set to run on. |
| A schedule on another computer didn't run | Chrome must be open there at that time. Check Settings → **Scheduled on your computers** for the reason, and allow at least 30 minutes for a new schedule to arrive. |
| A scheduled prompt runs on more than one computer | With My apps sync on, set **Runs on** to one computer, in the tile's editor or in Settings → **Scheduled prompts**. |
| A hands-free task keeps asking for approval | The site isn't one you opened or named, or it's on your "always ask" list. Choose **Approve & trust** for sites you know. |
| A watch never notifies | Watches only notify when the value changes. The first check always notifies; if it didn't, check the tile has a schedule and Chrome was open. |
| "Your organization only allows these AI servers" | Your IT team restricts which AI services Tootsy may use. Pick one of the listed servers in settings. |
| A company app can't be edited or removed | It's managed by your organization (🔒). Ask IT to change the company list. |
| A tool is missing from the answer | With **Send only the tools each request needs** on, Tootsy picks tools per message. Ask more directly ("fill in this form…"), or turn the setting off. |

---

## 5. Privacy in one minute

- Tootsy sends page content, your messages and your files **only to the model endpoint you choose**. With a local model, nothing leaves your computer.
- The developer runs no servers and collects nothing: no analytics, no tracking, no account.
- Settings, chats, notes, files and the action log are stored in your browser profile. Settings → Security hardening can delete old chats for you and leaves API keys out of backups by default.
- An app list you subscribe to (or your organization sets) is fetched from that address with your normal sign-in, the same way your browser would open it.
- Email drafts open in the mail service you chose; the draft's text travels in the link to that service. **Sync across computers**, if you turn it on, copies only your My apps list (names, links, prompts, folders; no images) through your own Chrome sync.
- **Compliance export**, if your organization turns it on, sends the action log to its own log system: what Tootsy did, on which site and whether it worked, never page content, prompts, answers or what you type. Settings → Security hardening shows it.
- **Run history** stays on this computer: each prompt tile run's time, result, tracked number and the first 2,000 characters of its answer, for 180 days. Nothing is synced or sent.
- **Destinations**, if you add one, get a tile's answer after each run: the Slack or Teams channel, Google Sheet or webhook address you chose, and nothing else. Tootsy never sends there on its own.
- **Your other computers**, if you run or schedule a tile on one, get the request through your own Chrome sync, not through Tootsy. It holds the tile's id and name, your answers to its questions, the page address and times you chose, and the computer names. A short summary of the result comes back the same way. The instructions and the full result stay on each computer.
- The full policy is in the [privacy policy](https://github.com/rbughao/tootsy/blob/main/PRIVACY.md).

---

## 6. Permissions

Chrome shows these when you install Tootsy. Here is what each one is for.

| Permission | Why Tootsy needs it |
|---|---|
| Side panel, storage, unlimited storage | The panel itself, your settings, notes, apps and the index of files you add |
| Read and change data on websites, active tab, scripting | Reading and acting on the page you ask about, only when you ask |
| Declarative net request | Lets local AI servers such as Ollama accept Tootsy's requests; it doesn't touch any web page's traffic |
| Bookmarks, clipboard (write) | The bookmark and copy tools |
| Debugger | Console, network and JavaScript tools and PDF export. Used only when you turn on DevTools-level tools, and only for the length of one step |
| Context menus | The right-click "Ask Tootsy" entries |
| Alarms, notifications | Scheduled prompts and the notification when one finishes |
| History (optional) | Asked for only if you turn on history search |
| Reading List (optional) | Asked for the first time you use **Send to phone** |
| Clipboard (read, optional) | Asked for the first time a prompt tile uses the **Clipboard** blank |

---

<p align="center"><a href="https://chromewebstore.google.com/detail/Tootsy/ciibbiepfffkcddkgmdbnlibjjhahmld"><b>Get Tootsy from the Chrome Web Store</b></a></p>

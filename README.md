<a id="top"></a>

<div align="center">

<!-- HERO HEADER -->
<h1>⚡ FreeRouter OS v2</h1>
<p><strong>Enterprise Serverless Free AI Workspace — 100% Static, Zero Backend, Zero Cost</strong></p>

<!-- LANGUAGE SWITCHER (INSTANT TRANSLATOR NAV) -->
<p>
  <a href="#english-documentation">
    <img src="https://img.shields.io/badge/Language-🇬🇧%20English-2563eb?style=for-the-badge" alt="Read in English" />
  </a>
  <a href="#bangla-documentation">
    <img src="https://img.shields.io/badge/ভাষা-🇧🇩%20বাংলা-f97316?style=for-the-badge" alt="বাংলায় পড়ুন" />
  </a>
  <a href="https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/">
    <img src="https://img.shields.io/badge/🚀%20Live%20Demo-Launch%20App-16a34a?style=for-the-badge" alt="Launch Live Demo" />
  </a>
</p>

<!-- ENTERPRISE STATUS BADGES -->
<p>
  <img src="https://img.shields.io/badge/Architecture-Single--File%20HTML5-0f172a?style=flat-square" alt="Single File" />
  <img src="https://img.shields.io/badge/API-OpenRouter%20v1-6366f1?style=flat-square" alt="OpenRouter API" />
  <img src="https://img.shields.io/badge/Models-100%25%20Free%20Only-16a34a?style=flat-square" alt="Free Models Only" />
  <img src="https://img.shields.io/badge/Security-OAuth%20PKCE%20%2B%20AES--256--GCM-dc2626?style=flat-square" alt="Security" />
  <img src="https://img.shields.io/badge/Storage-Local%20IndexedDB-d97706?style=flat-square" alt="IndexedDB" />
  <img src="https://img.shields.io/badge/Hosting-GitHub%20Pages%20%240-2563eb?style=flat-square" alt="GitHub Pages" />
</p>

<p>
  <a href="#live-demo">Demo</a> •
  <a href="#system-architecture">Architecture</a> •
  <a href="#english-documentation">English Guide</a> •
  <a href="#bangla-documentation">বাংলা গাইড</a>
</p>

</div>

---

<a id="live-demo"></a>

## 🌐 Live Demo / লাইভ ডেমো

| Environment | Access Link | Notes |
| :--- | :--- | :--- |
| **Production (GitHub Pages)** | [`https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`](https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/) | Zero-install live web app / কোনো ইনস্টলেশন ছাড়াই সরাসরি ব্রাউজারে চলে |
| **Local Launch** | Open `index.html` or run `python3 -m http.server 8080` | Use `http://localhost:8080` for OAuth PKCE & Voice Input support |

> **Tip for Repository Owner:** Take screenshots or a short screen recording (`.png` / `.gif`) of your deployed site, upload them to a `/screenshots` folder in this repo, and uncomment the preview table below to display live visuals directly inside this README.

<!--
| Light Hybrid Workspace | Spatial Dark & Live Canvas | Visual Agent Studio | Constellation HUD |
| :---: | :---: | :---: | :---: |
| ![Light](screenshots/light.png) | ![Spatial](screenshots/spatial.png) | ![Studio](screenshots/studio.png) | ![HUD](screenshots/hud.png) |
-->

---

<a id="system-architecture"></a>

## 🧠 System Architecture (Serverless Zero-Trust Flow)

```mermaid
flowchart LR
    U[User Browser] -->|HTTPS Static Load| GHP[GitHub Pages CDN]
    U -->|OAuth PKCE S256 / AES-256-GCM Vault| AUTH[Local Key Manager]
    AUTH -->|Bearer Key in RAM Only| ENG[Strict Free-Only Filter Engine]
    ENG -->|GET /models & POST /chat/completions| OR[OpenRouter API v1]
    OR -->|Live SSE Stream + Reasoning Tokens| UI[Hybrid OS UI: Chat / Arena / Studio / HUD]
    UI <-->|Persistent Local History| IDB[(Browser IndexedDB)]
```

---

<a id="english-documentation"></a>

# 🇬🇧 English Documentation

<p align="right"><a href="#bangla-documentation">🔄 Switch to বাংলা (Bangla)</a> • <a href="#top">⬆ Top</a></p>

### 1. Core Enterprise Capabilities
* **Strict 100% Free-Model Enforcement:** Dynamically fetches live models from `https://openrouter.ai/api/v1/models` and filters strictly for zero-cost pricing (`prompt == 0`, `completion == 0`, `request == 0`, `image == 0`). Paid models are blocked at both UI and request layers.
* **6-Style Hybrid UI + 3 Theme Modes:** Combines Minimalism, Neumorphism, Glassmorphism, Spatial UI, Agent Workflow Canvas, and Developer HUD across **Light Hybrid** (default), **Spatial Dark**, and **Cyber HUD**.
* **4 Dedicated Workspaces:**
  1. **Chat Workspace (`Alt + 1`):** Live streaming, Reasoning/Thinking accordion (`<think>` & `reasoning` tokens), built-in syntax highlighting, split-screen **Live Artifact Canvas** for HTML/SVG preview, drag-and-drop & `Ctrl+V` image/file upload, Web Speech voice input, TTS playback, message edit/resend, and regenerate.
  2. **Multi-Model Arena (`Alt + 2`):** Run two free models in parallel on the exact same prompt and compare real TTFT latency and `tok/s` speed side-by-side.
  3. **Visual Agent Workflow Studio (`Alt + 3`):** Build multi-step AI pipelines on a dotted blueprint canvas connected by animated SVG Bezier wires where each agent passes real API output to the next.
  4. **Developer HUD & Constellation Graph (`Alt + 4`):** Interactive Canvas node map scaled by real context window size, live provider distribution bars, and a real-time telemetry terminal log.
* **429 Auto-Fallback Guard:** Automatically switches to the next verified free model if a provider returns `429`, `502`, or `503`.
* **Command Palette (`Ctrl + K`):** Instantly search models, switch themes, open the vault, or jump between views without touching the mouse.

---

### 2. Deploy Free on GitHub Pages (Step-by-Step)
1. **Fork or Create** a public repository on GitHub.
2. Upload `index.html` (and this `README.md`) to the root of the `main` branch.
3. Go to **Repository Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then click **Save**.
5. Wait 30–60 seconds. Your app will be live globally at `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/`.

---

### 3. Login, Vault Security & Logout Guide

FreeRouter OS never stores your API key in source code or on any third-party server. All keys stay strictly inside your browser.

#### Method A: 1-Click Login with OpenRouter OAuth PKCE (Recommended)
1. Click **Connect Key** in the top-right bar (or the lock icon in the left dock).
2. Click **⚡ Connect Free with OpenRouter**.
3. Sign in to OpenRouter and approve access.
4. You will be redirected back automatically with an active session key held safely in browser RAM. The status pill will turn green (**API সক্রিয়**).

#### Method B: Manual API Key + AES-256-GCM Encrypted Vault
1. Open **Connect Key / Vault & Settings** (`🔒`).
2. Paste your OpenRouter key (`sk-or-v1-...`) into the key input field.
3. **Optional Encryption Password:**
   * **Leave password empty:** Key stays in temporary RAM for the current tab session only (erased on reload).
   * **Enter a password (6+ characters):** Key is encrypted locally using Web Crypto **PBKDF2-SHA256 (300,000 iterations) + AES-256-GCM** and saved in browser storage.
4. Click **সংরক্ষণ / কানেক্ট** (Save / Connect).
5. On future visits, open the Vault, enter your vault password, and click **🔓 সংরক্ষিত ভল্ট আনলক** (Unlock Vault).

#### How to Logout / Wipe Credentials
* **Temporary Logout (Lock Session):** Simply refresh or close the browser tab—the decrypted RAM key is wiped immediately while your encrypted vault stays locked.
* **Permanent Logout (Complete Wipe):** Open the **Vault** modal (`🔒`) and click **Key মুছুন** (Wipe Key). This immediately clears the in-memory key and deletes the encrypted AES vault from `localStorage`.

---

### 4. Step-by-Step Operating Workflow
1. **Select a Free Model:** Browse the left sidebar, filter by provider, click `👁` for Vision models, or click `★` to pin favorites.
2. **Send Prompts & Files:** Type in the bottom composer, click `📎` or drag-and-drop images/code files, paste screenshots directly with `Ctrl + V`, or click `🎙` for voice dictation.
3. **Preview Generated HTML/SVG Live:** Click **▶ Live Canvas** on any HTML/SVG code block to launch the split-screen interactive sandbox, reload it, or download the `.html` file.
4. **Customize Engine Behavior:** Open **Vault & Settings** to edit the **System Prompt**, adjust **Temperature (`0.0–1.5`)**, toggle **429 Auto-Fallback**, or point to a custom OpenRouter-compatible endpoint.

---

### 5. Chat Data & History Management (IndexedDB)

All conversations are stored locally inside your browser's **IndexedDB** (`FreeRouterOS_v2_DB`). No external database can read your chats.

| Action | How to Perform | Result |
| :--- | :--- | :--- |
| **Create New Chat** | Switch sidebar to **হিস্ট্রি (History)** → Click **+ নতুন চ্যাট শুরু করুন** | Starts a fresh persistent session |
| **Resume Past Chat** | Click any saved session in the History tab | Restores full message history & metrics |
| **Edit or Regenerate** | Hover any message → Click `✎ Edit & Resend` or `↻ Regenerate` | Branches/retries from that exact turn |
| **Delete Single Chat** | Click `🗑` next to a session in the History tab | Permanently deletes that session from IndexedDB |
| **Export Single Chat (`.md`)** | Click **⬇ .md** in the top header | Downloads the active conversation as a clean Markdown file |
| **Full Database Backup** | History tab → Click **Backup JSON** | Exports every saved chat session into one `.json` archive |
| **Restore / Migrate Device** | History tab → Click **Restore JSON** and pick your backup file | Imports all sessions into the browser's IndexedDB |

---

### 6. Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + K` / `Cmd + K` | Open Command Palette (search models, switch themes/views) |
| `Alt + 1` / `2` / `3` / `4` | Switch between Chat, Arena, Agent Studio, and Telemetry HUD |
| `Enter` / `Shift + Enter` | Send message / Insert new line |
| `Ctrl + V` | Paste clipboard screenshot directly as a Vision attachment |
| `Esc` | Close active modals or Command Palette |

---

<a id="bangla-documentation"></a>

# 🇧🇩 বাংলা সম্পূর্ণ ডকুমেন্টেশন

<p align="right"><a href="#english-documentation">🔄 Switch to 🇬🇧 English</a> • <a href="#top">⬆ উপরে যান</a></p>

### ১. মূল এন্টারপ্রাইজ ফিচারসমূহ
* **১০০% স্ট্রিক্ট ফ্রি-মডেল ইঞ্জিন:** সরাসরি `https://openrouter.ai/api/v1/models` থেকে লাইভ মডেল লোড করে শুধুমাত্র শূন্য খরচের (`prompt == 0`, `completion == 0`, `request == 0`, `image == 0`) মডেলগুলো ফিল্টার করে। কোনো পেইড মডেল লিস্টে আসবে না বা ভুল করেও কল হবে না।
* **৬-স্টাইল হাইব্রিড ডিজাইন ও ৩টি থিম মোড:** Minimalism, Neumorphism, Glassmorphism, Spatial UI, Agent Workflow Canvas এবং Developer HUD-এর সমন্বয়ে তৈরি। উপরের থিম বাটন দিয়ে **Light Hybrid** (ডিফল্ট), **Spatial Dark** এবং **Cyber HUD**—এই ৩টি মোডে তাৎক্ষণিক সুইচ করা যায়।
* **৪টি পূর্ণাঙ্গ ওয়ার্কস্পেস:**
  1. **Chat Workspace (`Alt + 1`):** লাইভ স্ট্রিমিং, Reasoning/Thinking অ্যাকর্ডিয়ন (DeepSeek R1/QwQ-এর চিন্তার ধাপ দেখার জন্য), সিনট্যাক্স হাইলাইটিং, HTML/SVG-এর জন্য স্প্লিট-স্ক্রিন **Live Artifact Canvas**, ছবি ও কোড ফাইল আপলোড/পেস্ট (`Ctrl+V`), ভয়েস ইনপুট (`🎙`), অডিও প্লেব্যাক (`🔊`), মেসেজ এডিট ও রিজেনারেট।
  2. **Multi-Model Arena (`Alt + 2`):** একই প্রম্পটে পাশাপাশি ২টি ফ্রি মডেল চালিয়ে তাদের আসল উত্তর, TTFT লেটেন্সি এবং `tok/s` স্পিড সরাসরি তুলনা করুন।
  3. **Visual Agent Workflow Studio (`Alt + 3`):** ডটেড গ্রিড ক্যানভাসে অ্যানিমেটেড SVG ওয়্যার দিয়ে যুক্ত মাল্টি-স্টেপ এজেন্ট পাইপলাইন তৈরি ও রান করুন—এক এজেন্টের আসল আউটপুট স্বয়ংক্রিয়ভাবে পরের এজেন্টের ইনপুট হবে।
  4. **Developer HUD & Constellation Graph (`Alt + 4`):** আসল কনটেক্সট সাইজ অনুযায়ী প্রোভাইডার ও ফ্রি মডেলের ইন্টারঅ্যাক্টিভ নোড গ্রাফ, প্রোভাইডার ডিস্ট্রিবিউশন বার এবং রিয়েল-টাইম টার্মিনাল টেলিমেট্রি লগ।
* **429 Auto-Fallback সিস্টেম:** কোনো ফ্রি মডেলে রেট-লিমিট (`429`) বা সার্ভার ব্যস্ততা (`502`/`503`) এলে স্বয়ংক্রিয়ভাবে পরবর্তী ভেরিফাইড ফ্রি মডেলে সুইচ করে উত্তর সম্পন্ন করবে।
* **Command Palette (`Ctrl + K`):** মাউস ছাড়াই মুহূর্তের মধ্যে যেকোনো মডেল খোঁজা, থিম বদলানো বা ভিউ পরিবর্তন করা যায়।

---

### ২. ০ টাকা খরচে GitHub Pages-এ লাইভ করার ধাপ
1. GitHub-এ একটি নতুন **Public Repository** তৈরি করুন (অথবা এই রিপোটি Fork করুন)।
2. রিপোজিটরির `main` ব্রাঞ্চের রুটে `index.html` এবং এই `README.md` ফাইল আপলোড করুন।
3. রিপোজিটরির **Settings → Pages** মেনুতে যান।
4. **Source** হিসেবে `Deploy from a branch`, এবং **Branch** হিসেবে `main` ও `/ (root)` সিলেক্ট করে **Save** চাপুন।
5. ৩০–৬০ সেকেন্ডের মধ্যে `https://<YOUR_USERNAME>.github.io/<YOUR_REPO>/` ঠিকানায় ওয়েবসাইটটি সারা বিশ্বের জন্য লাইভ হয়ে যাবে।

---

### ৩. লগইন, সিকিউরিটি ভল্ট ও লগআউট গাইডলাইন

এই প্ল্যাটফর্মে আপনার API Key কোনো ব্যাকএন্ড সার্ভার বা পাবলিক কোডে যায় না—সম্পূর্ণ সুরক্ষা আপনার নিজের ব্রাউজারেই থাকে।

#### পদ্ধতি ১: ১-ক্লিকে OpenRouter OAuth PKCE লগইন (সবচেয়ে সহজ ও নিরাপদ)
1. উপরের ডানদিকে **Connect Key** বাটনে (অথবা বাম ডকের তালা `🔒` আইকনে) ক্লিক করুন।
2. **⚡ Connect Free with OpenRouter** বাটনে চাপুন।
3. আপনার OpenRouter অ্যাকাউন্টে লগইন করে অনুমতি (Approve) দিন।
4. অটোমেটিক অ্যাপে ফিরে আসবে এবং উপরের ব্যাজটি সবুজ হয়ে **API সক্রিয়** দেখাবে। আপনার Key শুধু ব্রাউজারের RAM মেমোরিতে সুরক্ষিত থাকবে।

#### পদ্ধতি ২: ম্যানুয়াল API Key ও AES-256-GCM এনক্রিপ্টেড ভল্ট
1. **Connect Key / Vault & Settings** (`🔒`) মডালটি খুলুন।
2. আপনার OpenRouter API Key (`sk-or-v1-...`) প্রথম ঘরে পেস্ট করুন।
3. **পাসওয়ার্ড অপশন:**
   * **পাসওয়ার্ড খালি রাখলে:** Key শুধু এই ট্যাবটি খোলা থাকা পর্যন্ত মেমোরিতে থাকবে; পেজ রিফ্রেশ করলেই মুছে যাবে।
   * **৬+ অক্ষরের পাসওয়ার্ড দিলে:** Web Crypto API-এর **PBKDF2-SHA256 (৩,০০,০০০ রাউন্ড) + AES-256-GCM** অ্যালগরিদমে এনক্রিপ্ট হয়ে আপনার ব্রাউজারে ভল্ট হিসেবে সেভ হবে।
4. **সংরক্ষণ / কানেক্ট** বাটনে ক্লিক করুন।
5. পরবর্তীতে ব্রাউজার খুললে ভল্ট মডালে পাসওয়ার্ড দিয়ে **🔓 সংরক্ষিত ভল্ট আনলক** চাপলেই সাথে সাথে লগইন হয়ে যাবে।

#### লগআউট (Logout) ও Key মুছে ফেলার নিয়ম
* **অস্থায়ী লগআউট (ভল্ট লক করা):** শুধু ব্রাউজার ট্যাবটি রিফ্রেশ বা বন্ধ করলেই RAM থেকে আনলকড Key মুছে গিয়ে ভল্ট পুনরায় লক হয়ে যাবে।
* **স্থায়ী লগআউট (সম্পূর্ণ ডিলিট):** **Vault & Settings** (`🔒`) খুলে লাল রঙের **Key মুছুন** বাটনে ক্লিক করুন। এতে মেমোরি এবং ব্রাউজারের `localStorage` থেকে এনক্রিপ্টেড ভল্ট সম্পূর্ণ মুছে যাবে।

---

### ৪. ধাপে ধাপে ব্যবহারের নিয়ম (Step-by-Step Guide)
1. **ফ্রি মডেল নির্বাচন:** বাম সাইডবারে মডেল খুঁজুন, প্রোভাইডার ফিল্টার করুন, ছবি বোঝার মডেলের জন্য `👁` বাটন এবং প্রিয় মডেল উপরে রাখতে `★` (Pin) ব্যবহার করুন।
2. **প্রশ্ন, ছবি ও ফাইল পাঠানো:** নিচের বক্সে প্রশ্ন লিখুন; `📎` বাটনে ক্লিক করে বা ড্র্যাগ-অ্যান্ড-ড্রপ করে ছবি/কোড ফাইল দিন; স্ক্রিনশট সরাসরি `Ctrl + V` করে পেস্ট করুন; অথবা বাংলা/ইংরেজি ভয়েস টাইপিংয়ের জন্য `🎙` চাপুন।
3. **লাইভ HTML/SVG প্রিভিউ:** AI কোনো HTML বা SVG কোড দিলে কোড ব্লকের উপরের **▶ Live Canvas** বাটনে ক্লিক করুন—চ্যাটের ডান পাশে সাথে সাথে লাইভ প্রিভিউ, রিলোড ও `.html` ডাউনলোড প্যানেল খুলে যাবে।
4. **ইঞ্জিন টিউনিং:** **Vault & Settings** থেকে নিজের মতো **System Prompt**, **Temperature (`0.0–1.5`)**, **429 Auto-Fallback** এবং কাস্টম API Endpoint পরিবর্তন করতে পারবেন।

---

### ৫. চ্যাট ডেটা ও হিস্ট্রি ম্যানেজমেন্ট (IndexedDB)

আপনার প্রতিটি কথোপকথন সরাসরি আপনার ব্রাউজারের লোকাল ডেটাবেস **IndexedDB** (`FreeRouterOS_v2_DB`)-তে সংরক্ষিত থাকে—ফলে পেজ রিলোড বা ব্রাউজার বন্ধ করলেও চ্যাট হারায় না এবং কোনো বাইরের সার্ভার আপনার ব্যক্তিগত চ্যাট দেখতে পায় না।

| কাজ | যেভাবে করবেন | ফলাফল |
| :--- | :--- | :--- |
| **নতুন চ্যাট শুরু** | সাইডবারে **হিস্ট্রি** ট্যাবে যান → **+ নতুন চ্যাট শুরু করুন** | নতুন আলাদা চ্যাট সেশন তৈরি হবে |
| **পুরোনো চ্যাট ওপেন** | হিস্ট্রি তালিকা থেকে যেকোনো চ্যাটে ক্লিক করুন | আগের পুরো চ্যাট ও মেট্রিকস লোড হবে |
| **মেসেজ এডিট বা রিট্রাই** | মেসেজের নিচে `✎ Edit & Resend` অথবা `↻ Regenerate` চাপুন | ঠিক সেই জায়গা থেকে নতুন করে উত্তর তৈরি হবে |
| **একটি চ্যাট ডিলিট** | হিস্ট্রি লিস্টে চ্যাটের পাশে থাকা `🗑` আইকনে ক্লিক করুন | ওই চ্যাটটি IndexedDB থেকে স্থায়ীভাবে মুছে যাবে |
| **একটি চ্যাট এক্সপোর্ট (`.md`)** | উপরের বার থেকে **⬇ .md** বাটনে ক্লিক করুন | বর্তমান চ্যাটটি পরিচ্ছন্ন Markdown ফাইল হিসেবে সেভ হবে |
| **সম্পূর্ণ ডেটাবেস ব্যাকআপ** | হিস্ট্রি ট্যাব → **Backup JSON** বাটনে ক্লিক করুন | সব চ্যাট হিস্ট্রি একটি `.json` ফাইলে ডাউনলোড হবে |
| **ব্যাকআপ রিস্টোর / অন্য ডিভাইসে নেওয়া** | হিস্ট্রি ট্যাব → **Restore JSON** → আপনার `.json` ফাইল সিলেক্ট করুন | আগের সব চ্যাট নতুন ব্রাউজার বা ডিভাইসে চলে আসবে |

---

### ৬. দ্রুত কিবোর্ড শর্টকাট

| শর্টকাট | কাজ |
| :--- | :--- |
| `Ctrl + K` / `Cmd + K` | Command Palette খোলা (মডেল সার্চ, থিম ও ভিউ সুইচ) |
| `Alt + 1` / `2` / `3` / `4` | Chat, Arena, Agent Studio এবং HUD-এর মধ্যে সুইচ করা |
| `Enter` / `Shift + Enter` | মেসেজ পাঠানো / নতুন লাইনে যাওয়া |
| `Ctrl + V` | ক্লিপবোর্ড থেকে সরাসরি স্ক্রিনশট/ছবি পেস্ট করা |
| `Esc` | খোলা মডাল বা Command Palette বন্ধ করা |

---

<div align="center">
  <p>Built with pure HTML5, CSS3 & Vanilla JavaScript — Zero Dependencies, Zero Server Cost.</p>
  <p><a href="#top">⬆ Back to Top / উপরে ফিরে যান</a></p>
</div>

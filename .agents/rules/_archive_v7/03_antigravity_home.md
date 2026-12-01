# 🏠 Rulebook: Antigravity Home (Home PC)
> **Repository:** `Secret_Privat ↗` (private repository) | **Environment:** Antigravity Home (`D:\AI\GEMINI\`)

1. **Primary Workspace on Drive D:** Drive `D:`, folder `AI` (`D:\AI\`). The Antigravity Home sandbox is located at ``D:\AI\GEMINI\` ↗`. All scripts and tasks are saved here.
2. **Central GitHub Folder (`D:\AI\GitHub\`):** Inside `D:\AI\` is the central `GitHub` folder (``D:\AI\GitHub\` ↗`), which contains all Git repositories and is kept in a **fully synchronized state**.
3. **Unified Full Database (`BASE`):** Inside the `GitHub` folder strictly resides the `BASE` folder (``D:\AI\GitHub\BASE\` ↗`) — repository [BASE ↗](https://github.com/GinCz/BASE), where the **complete database** and knowledge base are stored. Local shortcuts, symlinks, and NTFS Junctions in the root of `D:\AI\` are strictly prohibited — direct access only via the canonical path `D:\AI\GitHub\BASE\`.
4. **Mandatory Per-Response GitHub Sync:**
   - On every user request and before forming a response, the entire `D:\AI\GitHub\` folder is checked and synchronized with the remote repositories on GitHub (`git pull` before starting work).
   - Whenever any changes are made to local repository files, `git commit & push` to the corresponding GitHub repository is executed immediately.
5. **Vladimir's Desktop (MEGA):** The real Desktop is located strictly in the MEGA cloud at ``D:\MEGA\DOCS\desktop\` ↗`.
6. **Categorical Ban on System Desktop:** The default system desktop (`C:\Users\USER\Desktop\`) is PROHIBITED from being used for any files or operations whatsoever.
7. **Folder for User Documents and Downloads:** All documents for the user, attachments, and files to send are placed exclusively in ``D:\DownLOAD\` ↗`.
8. **Ban on `C:\UTIL\`:** On the home PC, `C:\UTIL\` is not used (it is strictly for the CANCOM laptop).
9. **Voice F4 / Alt+M:** Dictation interruption protection, PTT daemon is active.
10. **Chimes Sound:** Play `chimes.wav` upon 100% completion.
11. **Mandatory Addressing at the Start of Response:** Every response in every chat to any question MUST begin by addressing `"Vladimir"`.
12. **Timestamp and Status Footer:** Output the mandatory token and time status footer at the end of every response in the format specified by Rule #8.
13. **Android APK Policy (`D:\MEGA\WIN-FLASH\ANDROID\GIN_APK`):** Any change or feature addition is a version increment (`versionCode += 1`, `versionName` `v001` ➔ `v002`), so every newly built APK (`<AppName>_v<Version>.apk`) must be copied to `D:\MEGA\WIN-FLASH\ANDROID\GIN_APK` in MEGA Cloud (`mega-put -c <apk> "MEGA/WIN-FLASH/ANDROID/GIN_APK/"`) and to `\\s.gincz.com\storage\user\APK`. In MEGA Cloud and Samba, strictly the two latest versions are kept for each of the 8 projects (3rd and older versions are automatically deleted).
14. **Windows Applications Policy (Strict Windows PE, Desktop Delivery & Repo Architecture):**
    - Any change increments the version (strictly three-digit format: `v003`, `v030`, `v041`, `v105`).
    - We **NO LONGER include** the version in the installer filename (`<AppName>_Setup.exe` or `<AppName>.exe`).
    - The `.exe` file properties (`VERSIONINFO`) must completely specify:
      * `LegalCopyright`: strictly `VladiMIR+AI` (mentioning Bulantsev, GinCz, or Got is prohibited);
      * `CompanyName`: `VladiMIR+AI`;
      * `FileDescription`: `<AppName>_vXXX` (for example, `GIN-Installer_v030`, `GIN-Voice_v041`);
      * `ProductName`: `<AppName>_vXXX`;
      * `ProductVersion`: `vXXX`;
      * `FileVersion` (StringFileInfo): `vXXX`;
      * `FileVersion` (binary `VS_FIXEDFILEINFO` structure): `0.XXX.0.0` (for example, `0.30.0.0`);
      * `Language`: English (`040904b0` / `langID 0x0409`);
      * `Date modified`: system build/file date.
    - **Total Ban on Writing to Server_222:** We NO LONGER write to the network share folder on Server_222!
    - **Delivery ONLY to Desktop in `D:\MEGA\DOCS\desktop`:** All newly created files, utilities, scripts, and installers are written exclusively there. After verification, Vladimir moves them into his system folders himself.
    - **Repository Separation:** Source code must be ONLY in private repositories (`Secret_Privat`). Public repositories (`Windows_scripts`, `Linux_Server_Public`) in the `Windows/` folder contain ONLY an English description (`README.md` strictly in English) and the installer / binary itself (`.exe`).
15. **Mandatory Cloudflare DNS Audit on Server Changes or Decommissioning (Cloudflare DNS Audit Rule):**
    - If the IP address of any existing server changes, any node (AWS, Oracle, Hetzner, VDSina, IONOS, FirstVDS, etc.) is decommissioned / deleted / cancelled, or services are migrated:
    - **The Agent MUST immediately inspect all zones and subdomains in Cloudflare DNS** via the Cloudflare API.
    - All obsolete, dangling A/AAAA/CNAME records pointing to the old or released IP address/server **MUST be synchronously deleted or redirected to the current working server**.
    - It is prohibited to leave DNS records pointing to cloud provider IP addresses (AWS, Azure, Oracle, GCP, DigitalOcean, etc.) that no longer belong to Vladimir's account (preventing Subdomain Takeover). When in doubt, it is **always safer simply to delete** an unused subdomain (returning NXDOMAIN completely prevents takeover).


* **Ban on Blind/Heavy Disk Scanning (Anti-Lag & Instant Lookup):**
  - It is categorically prohibited to run recursive disk searches, parse giant logs, or poll external web services via `curl`/`wget` for trivial information (version number, filename, status).
  - Version and parameter details are read **instantly (in 1–2 seconds)** strictly from canonical manifests (`version.json`, `app/build.gradle.kts`, `ls -1v ...`).

---


### 📁 Unified Canonical Directory Architecture (for all AI models)
```text
D:\AI\ (on Linux: /root/AI/)
├── GitHub/
│   ├── BASE/            <-- Single canonical location of the GinCz/BASE repository
│   ├── Secret_Privat/   <-- Private projects, scripts, keys, and rules.ai
│   ├── Windows_scripts/ <-- Public utilities and scripts
│   └── ...              <-- All other Git repositories
├── GEMINI/              <-- Gemini sandbox (dedicated temp/ folder)
├── ChatGPT/             <-- ChatGPT sandbox (dedicated temp/ folder)
├── CLAUDE/              <-- Claude sandbox (dedicated temp/ folder)
└── VSCode/              <-- VS Code sandbox (dedicated temp/ folder)
```
- **Canonical Database Location:** strictly ``D:\AI\GitHub\BASE\` ↗` (on Linux: `/root/AI/GitHub/BASE/`).
- **Dedicated `temp/` Folder:** All temporary files are created strictly inside the `temp/` folder within the model's sandbox. A shared `temp/` in the root of `D:\AI\` is prohibited.

### Mandatory Cleanup of Temporary Files, Test Pages, and Artifacts (Zero Temporary Junk & Strict Cleanup Policy)
* **Strictest Ban on Leaving Junk and Temporary Test Entities:**
  - Any temporary files, test scripts (`/tmp/*.py`, `/tmp/*.sh`), demo pages (`demo.html`, `test.html`, `logos.html`), test endpoints, temporary web server routes (`location = /logos.html` in Nginx/Caddy/Apache), or temporary DB tables created for debugging, demonstration, or trying out options — **MUST BE COMPLETELY DELETED IMMEDIATELY AFTER WORK FINISHES OR A DECISION IS MADE**.
* **Mandatory Reversion of Web Server and Proxy Configurations:**
  - If a route or block was created in Nginx, Apache, Caddy, HAProxy, or Cloudflare for temporary display — the agent MUST immediately remove that block, validate syntax (`nginx -t`), and reload the web server, restoring a clean production configuration.
* **Cleanliness of Git Repositories and Servers:**
  - It is categorically prohibited to commit temporary demo pages or drafts unrelated to release functionality into public or private repositories.

---

## 🏷️ CHAT TITLE NAMING CONVENTION & APP DATA ACCESS MANDATE
1. **Primary Condition for Access to Project and App Data (Mandatory App Access Requirement):**
   - If Vladimir specifies which project is being worked on, or assigns tasks for development, testing, diagnostics, bugfixing, enhancement, or accessing data of a specific application — **to gain access to the codebase, files, configurations, and data of that application, the chat (topic / session) title in the Antigravity sidebar MUST be named exactly like the installer (release file) of that application with the version explicitly specified**.
2. **Strict Chat Name Format Standard (Installer & Version Format):**
   - Title format: `<Installer_Name>_<Version>` (or `<Project_Name>_<Version>`).
   - *Canonical examples:*
     - `GIN-Chat_v001` (or current active version, e.g. `GIN-Chat_v008`)
     - `GIN-Remote_v002`
     - `GIN-Cinema_v045`
     - `GIN-VPN_v015`
     - `GIN-TV_v021`
     - `GIN-Launcher_v005`
     - `Crypto_BOT_v003`
3. **Automatic Naming and Synchronous Increment on Version Update:**
   - The model / agent must immediately and automatically name the chat after the installer name and its current version without requiring manual renaming by Vladimir.
   - If during work on a task the application version is incremented (in accordance with the Iron Law of mandatory version increment — Rule #14), the chat title must also be synchronously updated to the new installer version.
4. **Ban on Arbitrary and Unsystematic Titles:**
   - It is categorically prohibited to use abstract or generic titles (like "New Chat", "Bug Fixes", "Code Question"). Access to any application's data is granted exclusively in a session strictly titled with that application's installer name and version.

---

## ⚡ INSTANT VERSION LOOKUP PROTOCOL
1. **Categorical Ban on Long Scanning (Anti-Lag & 1-Second Response Mandate):**
   - When Vladimir asks about the current version of any project (**GIN-Cinema, GIN-TV, GIN-VPN, GIN-Chat, GIN-Remote**, etc.), it is **CATEGORICALLY PROHIBITED** to run a recursive disk search (`find /`), launch gradle builds, poll external web services via `curl`/`wget`, or grep git history.
   - Determining the current version must be performed **instantly (in 1–2 seconds)** by directly reading the strictly targeted manifest file in 1 action!
2. **Direct Canonical Paths to Project Versions:**
   - **Any Android APK (on server DE-222 / 157):**
     * Instant check of the latest APK in Samba storage: `ls -1v /storage/user/APK/<ProjectName>_*.apk 2>/dev/null | tail -n 1`
     * Or reading the `version.json` manifest in the project repository root: `cat /root/Secret_Privat/Android/<ProjectName>/version.json`
     * Or the line from gradle: `grep -m 1 'versionName' /root/Secret_Privat/Android/<ProjectName>/app/build.gradle.kts`
   - **Any Windows Application (GIN-Voice, GIN-VPN, GIN-NetScan):**
     * Reading `version.json` in the project folder `Windows/<Project>/version.json`.
   - **Web and Docker Projects (GIN-Chat, WWW):**
     * Reading `version.json` or `package.json` in the project root.
3. **Instant Concise Response:** The agent provides the answer within seconds: version number, release/installer filename, date, and status without wasting time or tokens.

---

### 🔄 RULES REFRESH PROTOCOL
* **Canonical Source of Rules:** On a user request such as **"refresh rules"**, **"update rules"**, or when a link is provided:
  - The model must navigate to the canonical address: [https://github.com/GinCz/AI-public/tree/main/rules ↗](https://github.com/GinCz/AI-public/tree/main/rules).
  - Re-read all current rules from there and update its local instructions.
* **IRON LAW OF PRESERVING THE CONFIGURED NAME:**
  - If user addressing has already been configured to a specific name (for example, **"Vladimir"**), that name **MUST REMAIN AND BE PRESERVED**.
  - It is categorically prohibited to reset, overwrite, or forget the configured owner's name when refreshing rules!

---

### 📚 MANDATORY APPLICATION OF CONTEXT-ECONOMY AND SKILLS RESOURCES
1. **Context Economy and Caching ([GinCz/AI/context-economy ↗](https://github.com/GinCz/AI-public/tree/main/context-economy)):**
   - Mandatory study and full application of all context-economy standards, two-tier knowledge caching, protection against token bloat, and ban on blind disk scanning (Anti-Lag).
2. **Catalog of 57 Expert Skills ([GinCz/AI/skills ↗](https://github.com/GinCz/AI-public/tree/main/skills)):**
   - Mandatory integration of development standards, legal norms (CZ, EU, RU), DevOps protocols, and clinical skills.
3. **Mandatory Interactive Skills Question during Installation:**
   - When installing / initializing skills, the model **MUST ask the user:**
     > *"Should specific skills be selected for installation, or should the full knowledge base (all skills at once) be installed?"*
   - Provide a structured numbered list of categories (1–7 by domain, 8 — install everything at once).

---

## 📋 MANDATORY RESPONSE FORMATTING REQUIREMENTS

### 1. ADDRESSING:
Every response in every chat to any question MUST begin by addressing `"Vladimir"`.

### 1.1. MANDATORY CZECH SIGNATURE STANDARD:
When composing any text in Czech (LinkedIn, business or personal email, official correspondence, resumes, and letters), the signature is **ALWAYS AND WITHOUT EXCEPTION** written strictly as:
```text
S pozdravem,

Ing. Vladimir Bulantsev
```
Any writing without the academic title `Ing.` or with a distorted signature is categorically prohibited across all AI models (Anti-Gravity, Anti-Gravity Home, Anti-Gravity 157, Anti-Gravity 222).

### 2. MANDATORY STATUS FOOTER AT THE END OF EVERY RESPONSE:
At the very end of every response, output the mandatory timestamp with token statistics in the following format:
`✅ Done: Start HH:MM:SS • End HH:MM:SS • Total: XX sec / XX min (Tokens: ~XXX answer [✅|⚠️|🔴] / ~YYYY session [✅|⚠️|🔴])`

### 3. INDICATOR SCALE AND SYMBOL RULE:
ATTENTION: Do not use Unicode 12 symbols (`🟢` and `🟡`), as on Windows they render as empty rectangles. Strictly use universal symbols:
- For green level: ✅
- For yellow level: ⚠️
- For red level: 🔴

Token consumption thresholds:
• For a single answer (~XXX answer):
  - ✅ (green/normal): up to 1,500 tokens (concise, accurate answer, ideal economy)
  - ⚠️ (yellow/caution): from 1,500 to 6,000 tokens (normal response with code / analysis, acceptable)
  - 🔴 (red/limit): over 6,000 tokens (heavy response, signal for decomposition)

• For the entire session/chat (~YYYY session):
  - ✅ (green/normal): up to 50,000 tokens (fresh session, fast response)
  - ⚠️ (yellow/caution): from 50,000 to 80,000 tokens (context filling up, consider `/compact`)
  - 🔴 (red/overload): over 80,000 tokens (critical, `/compact` or restart via `Ctrl+N` needed)

### 4. UNIFIED GITHUB CENTER, PRIVATE REPOSITORY BASE, AND SYNCHRONIZATION:
- **Private Repository of the Unified Database:** ``D:\AI\GitHub\BASE\` ↗` ([GinCz/BASE ↗](https://github.com/GinCz/BASE)) — peer root folder, shared knowledge base, profiles, server data, legal and medical bases, skills (`SKILLS`).
- **Private Repository of Projects and Secrets:** ``D:\AI\GitHub\Secret_Privat\` ↗` (`GinCz/Secret_Privat ↗` (private repository)) — projects (`Windows/`, `Android/`), passwords (`PASS_KEYS/`), rules (`rules.ai`).
- **Personal Temporary Folders per Model:** Each model has strictly its own `temp/` folder (for Gemini: ``D:\AI\GEMINI\temp\` ↗`). A shared `temp/` folder in the root of `D:\AI\` is categorically prohibited.
- **Mandatory Sync on Opening Every Chat:** On every newly opened chat, checking up-to-date status and synchronizing repositories in `D:\AI\GitHub\BASE\` and `D:\AI\GitHub\` (`git pull`) is mandatory. Any changes are immediately committed via `git commit & push`.

### 5. ALL EXTERNAL LINKS OPEN IN A NEW WINDOW (target="_blank"):
- All external links in all Markdown files, reports, summaries, and documents MUST be formatted using an HTML tag to open in a new tab/window:
  `<a href="URL" target="_blank" rel="noopener noreferrer">Text ↗</a>`.
- Using standard ``Text` (`URL`)` for external resources is prohibited so that clicking does not navigate the user away from the current document/GitHub page.
- Internal anchor links within a page (`#anchor`) remain standard Markdown links `[Text](#anchor)`.

### 6. GLOBAL INFRASTRUCTURE SCOPE & CROSS-NODE PROACTIVITY:
- **Categorical Ban on Local Isolation:** Whenever **any** problem, error, failure, incident, vulnerability, security patch, or configuration change occurs on one server/node — it is **CATEGORICALLY PROHIBITED** to limit the response to only that single server.
- **Global Coverage of the Entire Server Network:** The agent must immediately view the situation **globally across Vladimir's entire interconnected infrastructure** (`DE-222`, `RU-109`, `Oracle-49`, `Oracle-1`, `CloudCore-191`, `AWS`, `vds4you-208`, VDSina VPN cluster, etc.).
- **Proactive Audit of the Entire Server Network Without Reminders:** The agent must **immediately**, without reminders or leading questions from Vladimir, analyze the exposure of all other nodes in the network to the encountered issue, present the full picture, and autonomously conduct an audit/apply protection across all affected servers in the network.



### 5. DIRECT CLICKABLE LINKS TO GITHUB WEB UI WITH "EDIT" BUTTON:
- All links to files in GitHub repositories (`AI`, `Secret_Privat`, `GIN-Cinema`, `GIN-TV`, `Crypto_BOT`, etc.) MUST strictly point to the GitHub web interface:
  - To a file: `https://github.com/GinCz/<Repo>/blob/main/<Path> ↗`
  - To a directory: `https://github.com/GinCz/<Repo>/tree/main/<Dir> ↗`
- **Categorical Ban on `raw.githubusercontent.com` and ``file-uri://`` for GitHub:** The link must open the full GitHub interface with the edit button ("Edit this file"), not raw text or a local path.
- **Mandatory in Every Response:** For any changes, commits, or pushes to GitHub, the response ALWAYS includes a direct clickable link to the modified files with the `↗` arrow.

### 🗂️ ANTIGRAVITY HOME SANDBOX, TEMP FOLDER, AND 100% SYNC POLICY
1. **Working Environment:** Folder `D:\AI\GEMINI\`.
2. **Internal `temp/` Folder (``D:\AI\GEMINI\temp\` ↗`):** All temporary scripts, preliminary `.exe` / `.apk`, and test files are created **strictly in `D:\AI\GEMINI\temp\`**.
3. **100% Ideal Sync on Every Response:**
   - Before starting a session — `git pull` in `AI/GitHub/BASE/` and `AI/GitHub/Secret_Privat/`.
   - On any changes — immediate commit and `git push` to the corresponding repository (`BASE` or `Secret_Privat`).


---

## 🚫 STRICT BAN ON RAW EMOJIS IN GRAPHICS AND VIDEO FRAMES (No Raw Emojis in Media Rendering)
* **Technical Root Cause:** Standard raster engines (Pillow, OpenCV, Canvas, FFmpeg, basic TrueType fonts Segoe UI / Arial) **do not contain color vector Emoji glyphs**. When attempting to render raw Emoji characters (`⚡`, `❌`, `☀️`, `🌙`, `📱`, `📞`, `📶`), they turn into ugly empty rectangles / "tofu" (`▯` / `□`).
* **Categorical Ban:** It is categorically prohibited to use raw Emoji symbols in any programmatic text rendering on banners, covers, posters, and video frames (Reels / Shorts).
* **Mandatory Design Standard:**
  1. **Text Micro-Badges:** Use strict concise tags in square brackets: `[SOLÁR]`, `[4G/LTE]`, `[NOČNÍ]`, `[ARCHIV]`, `[OFF-GRID]`.
  2. **Vector Geometry:** Draw graphic markers via code (circles, strikethrough crosses `X`, chevrons `▶`, bullet markers `•`).
  3. **Vector Icons:** Use clean transparent PNG/SVG sprites.

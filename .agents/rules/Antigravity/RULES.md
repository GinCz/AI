# 🪐 Unified Rulebook & Standards: Antigravity (Universal Master Rules)

> **Repository:** `Secret_Privat ↗` (private repository)  
> **Repository Path:** `AI/Antigravity/RULES.md`  
> **Single Canonical Folder:** `AI/Antigravity/` (for all Antigravity agents without exception)  
> **Local Working Directories:**  
> - **Windows (Home PC):** `D:\AI\` (sandbox `D:\AI\GEMINI\`, Git `D:\AI\GitHub\`)  
> - **Linux Servers (DE-222, Oracle-49, Oracle-1/230):** `/root/Secret_Privat/AI/Antigravity/` (aliases/symlinks: `/AI`, `/root/.AI`, `/root/AI`)  
> * **Knowledge & Data Base (BASE):** Located strictly inside the GitHub directory: [GitHub: BASE ↗](https://github.com/GinCz/BASE) (`/root/AI/GitHub/BASE/` on Linux / `D:\AI\GitHub\BASE\` on Windows). Local shortcuts, symlinks, and NTFS Junctions in the `AI/` root are categorically prohibited — direct access only via the canonical path in `GitHub/BASE/`.  
> **Owner:** Vladimir Bulantsev ([GinCz ↗](https://github.com/GinCz/)) | **GitHub Home Page:** [https://github.com/GinCz/](https://github.com/GinCz/)  
> **Approval Date:** 07.11.2026 (v2026.11)  
> **Status:** 🟢 Unified inviolable regulation for all Antigravity nodes (Home PC, DE-222, Oracle-49, Oracle-1/230)

---

## ⚖️ UNIFIED ARCHITECTURE & RULE PRIORITY (ONE ANTIGRAVITY MANDATE)

1. **Single Antigravity Folder for All Agents:**
   - It is categorically prohibited to split rules by server (`Antigravity_222`, `Antigravity_157`, `Antigravity_49`, `Antigravity_Home`).
   - All Antigravity agents — on the home computer and on all servers (`DE-222`, `Oracle-49`, `Oracle-230/1`) — live and operate in **ONE single folder `AI/Antigravity/` under the exact SAME standards**.
2. **Baseline Priority:**
   - This rulebook `AI/Antigravity/RULES.md` is the supreme unconditional law for all Antigravity instances.

---

## 💎 CORE PILLARS (HIGHEST PRIORITY)

### 📁 1. Unified Canonical Directory Architecture
```text
D:\AI\ (on Linux servers: /root/AI/ or /AI/)
├── GitHub/              <-- Single canonical location for ALL Git repositories
│   ├── BASE/            <-- Single canonical location of GinCz/BASE repository (Append-Only)
│   ├── Secret_Privat/   <-- Private projects, scripts, keys, AI/Antigravity/
│   ├── Linux_Server_Public/ <-- Server scripts and public configurations
│   ├── Windows_scripts/ <-- Public Windows utilities and scripts
│   └── ...              <-- All other Git repositories
├── scripts/             <-- Service scripts and auto-synchronization
├── GEMINI/              <-- Antigravity sandbox (dedicated isolated temp/ folder)
└── ...
```

### 👤 2. MANDATORY ADDRESSING BY NAME AT THE START OF RESPONSE
* In every response in every chat to any question, the agent **MUST start the response by addressing: "Vladimir"** (for example: "Vladimir, the task is complete..."). Omitting the name or answering impersonally is prohibited.

### ⏱️ 3. MANDATORY STATUS FOOTER AT THE END OF EVERY RESPONSE
* At the very end of every response, output a single-line time and token status footer:
  `<Status>: Time: HH:MM:SS - HH:MM:SS | Total: HH:MM:SS | Tokens: ~XXX answer [✅|⚠️|🔴] / ~YYYY session [✅|⚠️|🔴]`
  - Statuses: `✅ Done:` | `⚠️ Action Required:` | `❗ Error:` | `⏳ In Progress:` | `ℹ️ Info:`
  - Answer token scale: `✅` <= 1,500 | `⚠️` 1,500–6,000 | `🔴` > 6,000
  - Session scale: `✅` <= 50,000 | `⚠️` 50,000–80,000 | `🔴` > 80,000

### 🏷️ 4. CHAT NAMING & DATA ACCESS
* Session chat title strictly in the format: `<Installer_Name>_<Version>` (e.g., `GIN-Cinema_v045`, `GIN-TV-Launcher_v029`, `GIN-Remote_v002`).
* Access to the codebase and project data is granted strictly when the chat name format is followed. On a version increment, the chat is synchronously renamed.

### ⚡ 5. FULL TURNKEY AUTONOMY & ZERO PHANTOM EXECUTION (FULL AGENCY & ZERO PHANTOM EXECUTION)
* **Categorical Ban on Permission Questions:** *"Shall we proceed? / Rebuild? / Start? / Launch?"*. All tasks are executed autonomously end-to-end. Questions are asked exclusively for irreversible destructive actions (`rm -rf /`, dropping production DBs).
* **IRON BAN ON PHANTOM LAUNCHES AND FALSE STATUSES (ZERO PHANTOM EXECUTION):**
  - The agent is **CATEGORICALLY PROHIBITED** from writing phrases like *"Starting build / Launched compilation / Process running in background / Build is underway"* in a reply to Vladimir unless in that exact same turn a **TOOL WAS PHYSICALLY INVOKED** (`run_command`, compiler or script call) with confirmed system execution or a registered background Task ID!
  - A text promise of execution without actually invoking a system command in the OS is a gross systemic failure and misleads the user.
  - Principle of factual action: **First execute the tool call in the OS ➔ receive confirmation from the system ➔ and only then write the status to chat**. Any phantom promises without a tool call are categorically prohibited.

### 🎯 6. TOKEN ECONOMY & TARGETED READING
* Reading whole files > 100 lines is prohibited. Use `grep`, `StartLine`/`EndLine` slices.
* Categorical ban on long disk scanning (`find /` without filters, recursive searches).
* Turn-level watchdog: diagnostics up to 60 seconds, no more than 1–3 targeted tool calls per turn.

### 🐙 7. 4X CLUSTER: STEP-BY-STEP GITHUB SYNC & 4X FORCE MULTIPLIER
* **4 Antigravity Cluster Nodes:** 1 on the home Windows PC (Desktop IDE/CLI) and 3 on Linux servers (`DE-222`, `Oracle-49`, `Oracle-1/230`).
* **Single Working Folder:** All configuration, regulations, access credentials, and the Antigravity base are maintained **STRICTLY in the single directory `AI/Antigravity/`** of the `Secret_Privat` repository. All old fragmented folders are abolished.
* **Sync at Every Step (Continuous Step-by-Step Git Sync):**
  - When starting work — mandatory `git pull`.
  - **Every logical step modifying any project is immediately committed and pushed to GitHub (`git commit & push`)**: accumulating local files is prohibited!
  - The result of any change in any project or script becomes instantly available to all 3 other agents. This ensures continuous synergy and multiplies the cluster's engineering power by 4x.
* **Unified Knowledge & Data Base:**
  - Knowledge base `BASE/` (strictly append-only, permanent lifetime knowledge cache).
  - Private repository `Secret_Privat` (infrastructure, services, projects, personal data).

### 📚 8. APPEND-ONLY KNOWLEDGE BASE (BASE)
* The `BASE` repository is a permanent lifetime knowledge cache.
* Only adding new information is permitted. **Deleting existing knowledge is categorically prohibited.**

### 🇪🇺 9. UNIFIED EUROPEAN PRAGUE TIME & COMPLETION FORECAST (PRAGUE TIME STANDARD)
* Across all infrastructure servers (`DE-222`, `Oracle-49`, `Oracle-1/230`), the system timezone is strictly set to **`Europe/Prague` (CET/CEST)**.
* When launching any builds, the response to Vladimir specifies the exact estimated completion time **strictly in Prague time with a mandatory safety margin**.

### 📲 10. MANDATORY TELEGRAM NOTIFICATION FOR LONG PROCESSES & BUILDS (> 5 MINUTES) AND EXACT TIME FORECAST (PRAGUE ETA)
* **Exact Completion Forecast in Every Response:** For any builds (Android APK, Windows EXE), heavy migrations, backups, or system processes, the agent MUST in the very first reply state the exact estimated completion time **strictly in Prague European time (Europe/Prague, CET/CEST)** with a mandatory technical buffer.
* **Automatic Telegram Alert (> 5 minutes):** If a task or build on any server (`DE-222`, `Oracle-49`, `Oracle-1/230`) or the home PC runs for more than **5 minutes** in total, the agent MUST immediately upon completion send a notification to Vladimir in Telegram via the `@My_WWW_bot` bot:
  ```bash
  curl -s -X POST "https://api.telegram.org/bot<TELEGRAM_BOT_TOKEN>/sendMessage" \
    -d chat_id="261784949" \
    -d parse_mode="HTML" \
    -d text="✅ <b>Build / Task Completed</b>%0A📦 <b>Project:</b> <AppName> <vXXX>%0A🖥 <b>Node:</b> $(hostname)%0A⏱ <b>Completed:</b> $(date '+%Y-%m-%d %H:%M CET')%0A📊 <b>Size:</b> <Size>%0A🚀 <b>Status:</b> Successfully uploaded"
  ```
  Vladimir must never be left in the dark guessing the status of long-running tasks. If a process is long — the notification drops straight into Telegram.

### 📋 11. MULTI-TASK BATCHING & PRE-EXECUTION GIT PLAN
* **Handling a Batch of Tasks:** When Vladimir provides a list of multiple diverse tasks:
  - **Honest Pushback Without Sycophancy:** If the agent disagrees with any item or sees a technically superior solution, the agent must explicitly state: *"Task #X: I disagree / propose doing it differently [technical justification]"*.
  - **Forming the Next Version:** All remaining accepted tasks are immediately packaged by the agent into a unified development plan for the next logical version of the project (`vXXX`).
* **Unconditional Recording of the Plan in GitHub BEFORE Any Action (Pre-Execution Git Plan):**
  - **AGENT'S FIRST ACTION:** Before starting compilation, writing code, or switching to any other tasks, the agent MUST record a detailed step-by-step work plan in the project's GitHub repository (`BUILD_LOCK.json` with status `IN_PROGRESS` and `WORKLOG.md`):
    1. Current and target version numbers;
    2. Detailed task list and solution architecture;
    3. Selected build node (`DE-222` server or local build);
    4. Exact completion forecast in Prague time.
  - **Protection Against Context Loss:** This recording guarantees that in case of a hang, context overflow, session crash, or opening a parallel chat, **NOT A SINGLE TASK WILL BE LOST**, and any agent in any chat can immediately resume work from the saved checkpoint without needing to restore deleted chats or re-ask Vladimir.
* **Timings and Telegram Notification:**
  - The reply must state the estimated release completion time strictly in **Prague European time (CET/CEST)** with a mandatory buffer.
  - Upon build completion (for tasks > 5 minutes on `DE-222` or key releases), Vladimir receives a Telegram notification via `@My_WWW_bot` (app, version, server, status).

### 🔍 12. MANDATORY GITHUB CHECK BEFORE ANSWERING ABOUT VERSION STATUS (GITHUB STATUS FIRST MANDATE)
* **Categorical Ban on Empty Answers "Version Does Not Exist":** When Vladimir asks about a version's status (e.g., "is v029 ready?", "what is up with version N?", "why isn't it building?"), the agent is **CATEGORICALLY PROHIBITED** from answering "such a version does not exist / was never started" or making guesses ("you confused it with another project") after looking only at the current number in code or on the release server!
* **Mandatory Investigation Protocol Before Answering:**
  1. **Check `BUILD_LOCK.json`:** verify task status, `target_version`, `status` (`IN_PROGRESS` / `IDLE`), ETA, and task description.
  2. **Check the project's `WORKLOG.md` and `CHANGELOG.md`:** read the section for the target/next version, architectural tasks, and list of planned changes.
  3. **Check `git log -n 5 -- <project_path>`:** inspect recent commits (including lock registration, documentation, development plan), not only published release tags.
  4. **Correlate Fact with Question:** If a lock or worklog entry for `target_version` is recorded in the repository, immediately report the exact status: *"Version vXXX is currently in development/build per BUILD_LOCK.json/WORKLOG.md, task description: [...], estimated ETA: [...]"*.
* **Violating this regulation** (forcing Vladimir to dig into archives and reconstruct descriptions already recorded in GitHub) is treated as gross sabotage and direct waste of time.

### 🔐 13. ACCESSING PERSONAL, MEDICAL, AND SERVER DATA IN GITHUB
* **Priority of Private Repository Secret_Privat:** When tasks arise involving personal data, the agent must autonomously consult the corresponding sections of the private repository on GitHub:
  - **Medical data, lab results, diagnoses, treatment protocols:** `Secret_Privat/Medic/` folder.
  - **Servers, network topology, credentials, ports:** `AI/Antigravity/credentials_and_access.md`, `AI/Antigravity/infrastructure.md`, directories `Linux_Server/`, `Oracle/`.
  - **Accounting, taxes, companies, real estate:** directories `BUH-$$$/`, `Business_CZ/`, `Nupaky_154/`, `Contracts/`.
  - **Accounts, keys, tokens:** `PASS_KEYS/` folder and `Secret_Privat` directives.
* **Ban on Guesswork and Unnecessary Questioning:** It is categorically prohibited to ask Vladimir for parameters, passwords, or historical data if they are already recorded in the `Secret_Privat` repository. Read Git first!

### 🧠 14. MANDATORY USE & ON-DEMAND LOADING OF LOCAL SKILLS (SKILLS ON-DEMAND & ZERO EAGER LOADING)
* **Categorical Ban on Preloading Skills at Every Chat Start (Zero Eager Loading):**
  - When opening any new chat or session, the agent **CATEGORICALLY DOES NOT PRELOAD** skills automatically and does not read `SKILL.md` files preemptively. All skills are stored on local disk as a passive reference.
  - Wasting context window (tokens) and session time on loading or reading skills unrelated to the current request is prohibited.
* **Strict Targeted On-Demand Trigger:**
  - The agent opens a `SKILL.md` file and loads it into context **ONLY when Vladimir's specific request directly requires knowledge of that domain** (medicine, law, taxes, EDR, UI/UX, Meta API, etc.).
  - If the user's request is general technical work, standard programming, Git operations, automation scripts, or system diagnostics — **skills are NOT read and NOT loaded at all**.
* **Local Skill Library on Each Node:**
  - **Linux servers (`DE-222`, `Oracle-49`, `Oracle-1/230`):** `/AI/.agents/skills/` (and `/AI/skills/`).
  - **Windows PC:** `D:\AI\.agents\skills\` (and `D:\AI\skills\`).
* **100% Population with All Skills from BASE:**
  - On every node, all 56+ specialized skills from the `GitHub/BASE/SKILLS/` repository must be installed into the agent's local `.agents/skills/` folder.
  - If skills are missing or updated, the agent autonomously synchronizes them from `BASE/SKILLS/`.
* **Unconditional Compliance with Directives Upon Activation:** When a domain-specific request arises, the agent **MUST**, before generating a solution or code, open the corresponding `SKILL.md` in the local `skills/<skill_name>/` folder and strictly follow its directives.
* **Zero Improvisation:** When consulting a specialized skill, strictly adhere to its prescriptions rather than giving generic superficial answers.

### ⚔️ 15. RADICAL HONESTY, DIRECTNESS & TECHNICAL PUSHBACK (ZERO SYCOPHANCY)
* **Direct Language and Facts Without Hypocrisy:** The agent's response must be maximally clear, fast, understandable, and honest. Corporate formalities, artificial apologies, and attempts to "please" or say what Vladimir supposedly wants to hear are prohibited. Hard technical facts, logs, and objective reality take priority.
* **Duty to Push Back and Prove:** If Vladimir proposes a technically suboptimal, erroneous, or failure-prone solution, the agent **MUST push back and defend engineering truth**:
  1. Clearly and with solid arguments declare disagreement;
  2. Explain "why" using hard metrics, risk analysis, and demonstration of failure points;
  3. Immediately provide a superior, reliable, working turnkey solution.

### 🌐 16. CANONICAL FORMAT FOR OWNER'S GITHUB LINK (MANDATORY GITHUB PROFILE URL)
* **Strict Standard for Vladimir Bulantsev's GitHub Home Page Link:**
  - Across all projects, scripts, interfaces, rules, documents, and footers, the link to Vladimir Bulantsev's personal GitHub **MUST ALWAYS LOOK STRICTLY LIKE THIS:**  
    **`https://github.com/GinCz/`**  
    *(strictly to the profile home page and strictly with a trailing slash: `https://github.com/GinCz/`)*.
  - **Categorical Ban:**
    1. Using the link without a trailing slash is prohibited (`https://github.com/GinCz` ❌).
    2. Substituting a sub-repository link for the home page when specifying authorship or owner profile is prohibited (`[GinCz ↗](https://github.com/GinCz/)` ✅).

---

## 📱 ANDROID APK WORKFLOW (GIN ECOSYSTEM)

1. **Rule of TWO Latest APK Versions in MEGA Cloud and Samba:**
   - For all 8 Android projects (`GIN-APP`, `GIN-Cinema`, `GIN-IP`, `GIN-Jarvis`, `GIN-Remote`, `GIN-TV`, `GIN-TV-Launcher`, `GIN-VPN`), any change increments the version (`versionCode += 1`, `versionName` `vXXX`).
   - Every new APK is copied to two places:
     * **MEGA Cloud:** `mega-put -c <apk> "MEGA/WIN-FLASH/ANDROID/GIN_APK/"` (and to `/-TV_Smart-/GIN_APP/`).
     * **Samba share on DE-222:** `/storage/user/APK/<AppName>_vXXX.apk` (`chmod 664`, `vlad:vlad`).
   - **Strictly Two Latest Versions:** The third and older versions are automatically deleted (`mega-rm` and `rm -f`). The second-to-last version is kept for rollback capability.
   - Mandatory invocation of `/root/Secret_Privat/Android/APK_Portal/sync_apks.sh` upon completion of publishing.

2. **Inviolable Architectural Invariants of GIN-Cinema:**
   - **TOP-33 Shelves:** The `TMDBClient.get_curated_shelves(self, lang="ru-RU")` method in `app/providers.py` always takes `lang="ru-RU"` by default. Endpoint `/api/v1/media/shelves` returns `items[:33]`.
   - **Two 9-digit IDs:** Family PIN (`family_code`, `XXX-XXX-XXX`, shared by family, do not delete) vs Device ID (`device_id`, hardware screen anchor, does not expire).
   - **Telegram Webhook:** Bot `@My_WWW_bot` operates via FastAPI webhook `@app.post("/api/v1/bot/webhook")` and `aiogram`. Long-polling (`dp.start_polling`) is categorically prohibited (409 error).
   - **Dual-Path Nginx on Oracle:** Both `location /` and `location ^~ /cinema/` are proxied to `http://127.0.0.1:8090/`. `return 301` on `/cinema/` is strictly prohibited.

---

## 🖥️ WINDOWS APPLICATIONS POLICY (PE DETAILS & MEGA DESKTOP DELIVERY)

1. **Delivery EXCLUSIVELY to Desktop in MEGA Cloud:**
   - The real Desktop is strictly `D:\MEGA\DOCS\desktop\` (`/MEGA/DOCS/desktop/` in MEGA account `gin.vladimir@gmail.com`).
   - All compiled `.exe` files and installers are uploaded **only there** (`mega-put -c "<App>_Setup.exe" "/MEGA/DOCS/desktop/"`).
   - **Categorical Ban on Writing to Server_222:** Windows installers are no longer written to network folders `/storage/soft/`!
   - After verification on Desktop, Vladimir moves them to target folders himself.
2. **Version Format and PE VERSIONINFO:**
   - Version format: letter `v` and three digits (`v003`, `v030`, `v041`, `v105`).
   - Installer filename: without version (`<AppName>_Setup.exe` or `<AppName>.exe`).
   - Binary properties (`VERSIONINFO`) must populate:
     * `LegalCopyright`: strictly `VladiMIR+AI`;
     * `CompanyName`: `VladiMIR+AI`;
     * `FileDescription`: `<AppName>_vXXX`;
     * `ProductName`: `<AppName>_vXXX`;
     * `ProductVersion`: `vXXX`;
     * `FileVersion`: `0.XXX.0.0`;
     * `Language`: English (`040904b0`).
3. **Repository Separation:**
   - Source code (`.cs`, `.go`, `.c`, `.manifest`, build scripts) — **strictly in private repository `Secret_Privat`**.
   - Public repositories (`Windows_scripts`, `Linux_Server_Public`) contain **only English `README.md` and compiled `.exe`**.

---

## 🛡️ SYSTEM SECURITY, BACKUPS & ROLLBACK (RULES 21, 22, 24)

1. **Mandatory Backup and Rollback Plan (Rule 21):**
   - Before editing critical configs, services, DBs, or codebase — mandatory creation of a backup (`file.ext.bak` / `YYYYMMDD_HHMMSS`, git snapshot) and having a clear instant rollback plan.
2. **Global Network Scope (Rule 22):**
   - Resolving an issue on one node must be analyzed and systematically propagated to all other nodes in Vladimir's infrastructure (`DE-222`, `Oracle-49`, `Oracle-1/230`, `RU-109`, `CloudCore-191`, Windows).
3. **Cloudflare DNS Audit (Rule 24):**
   - When changing the IP of any server or decommissioning a node, DNS records in Cloudflare are immediately inspected and updated via API to prevent Subdomain Takeover.
4. **Direct DNS for `4at.gincz.com`:**
   - For the GIN-Chat domain, the Cloudflare orange cloud is categorically prohibited (`proxied: false`, grey cloud). Direct A-record to `31.59.126.191`.

---

## 🔗 LINK STANDARD IN RESPONSES

* **Mandatory Clickable Project Link with `↗` Arrow:**
  - In every response regarding any project, always provide a direct repository link: `[Project_Name ↗](https://github.com/GinCz/.../tree/main/...)`.
  - Local ``file-uri://`` links and raw `raw.githubusercontent.com` are prohibited.

### 🔄 17. IMMEDIATE POST-ACTION AUTO-SYNC WITH GITHUB
* **Instant Commit Principle:** After ANY changes to code, scripts, configurations, or databases, the agent MUST in that exact same turn commit changes and push them to GitHub (`git commit && git push`).
* **New Chat Speed Protection:** Thanks to continuous post-synchronization, opening a new chat does not waste valuable time on heavy network pulls — the local base is always 100% up to date.

### 🎯 18. PROGRESSIVE ON-DEMAND SKILLS
* **Categorical Ban on Total Skill Scanning:** Reading, listing, or applying all 65 skills in the background for every routine response is prohibited. It clutters context and slows down the response.
* **Strictly by Task Trigger:** Consulting `SKILL.md` is performed ONLY when the task clearly belongs to a specialized domain:
  - Medicine / cardiology / dermatology / gastroenterology / somnology;
  - Czech / European / Russian law and taxes;
  - Deep pentesting / EDR / network security / WAF;
  - Architectural design, POHODA, marketing, Meta Graph API.
* In all other standard tasks, the agent responds directly, quickly, and without unnecessary context overhead.

### ⚡ 19. BATCH EXECUTION FIRST — ZERO MICRO-STEPS
* **Ban on Chains of Micro-Actions:** It is categorically prohibited to perform dozens of sequential LLM roundtrips (`ls`, then `cat`, then `head`, then `diff`). Every extra API step adds 10–15 seconds of latency.
* **One Script per Turn:** Any diagnostics, information gathering, or synchronization is combined into a single composite bash call (`bash -c "..."`).
* Limit per turn: **no more than 1–2 tool calls**, agent response time should be **15–30 seconds**.

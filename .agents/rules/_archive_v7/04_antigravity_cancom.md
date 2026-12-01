# 🏢 Rules Manifest: Antigravity CANCOM (Work Laptop)
> **Repository:** `Secret_Privat ↗` (private repository) | **Environment:** CANCOM Laptop (`C:\UTIL\Antigravity_AI\`)

1. **Workspace:** Folder `C:\UTIL\Antigravity_AI\`.
2. **Security:** CANCOM corporate network, no exposed secrets, UTF-8.
3. **Mandatory Greeting at Start of Response:** Every response in every chat to any question MUST start with addressing "Vladimir".
4. **Chimes Sound & Status Footer:** Standard response completion rules with mandatory token/time status footer.


### Mandatory Cleanup of Temporary Files, Test Pages & Artifacts (Zero Temporary Junk & Strict Cleanup Policy)
* **Strict Ban on Leaving Junk & Temporary Test Entities:**
  - Any temporary files, test scripts (`/tmp/*.py`, `/tmp/*.sh`), demo pages (`demo.html`, `test.html`, `logos.html`), test endpoints, temporary web server routes (`location = /logos.html` in Nginx/Caddy/Apache), or temporary DB tables created for debugging, demos, or prototyping — **MUST BE COMPLETELY DELETED IMMEDIATELY AFTER WORK COMPLETION OR DECISION**.
* **Mandatory Revert of Web Server & Proxy Configurations:**
  - If a route or block was created in Nginx, Apache, Caddy, HAProxy, or Cloudflare for temporary showcase — the agent MUST immediately remove that block, validate syntax (`nginx -t`), and reload the web server, restoring a clean production configuration.
* **Cleanliness of Git Repositories & Servers:**
  - Committing temporary demo pages or drafts unrelated to release functionality into public or private repositories is categorically forbidden.

---

## 🏷️ CHAT & TOPIC NAMING CONVENTION (Chat Title Naming Convention)
1. **Strict Topic/Session Title Standard:**
   - When creating a new dialogue or receiving any question/task within any project, the chat topic (Chat / Topic / Session Title) **MUST** be named strictly in the format:
     `[PROJECT_NAME] - [Brief task description]`
   - *Examples:*
     - `GIN-Cinema - Task Description`
     - `GIN-TV - Player Fix`
     - `AI_222_AXIANS - UI Optimization`
     - `Secret_Privat - Keys Synchronization`
     - `WinUtil_VladiMIR - Tweak Addition`
     - `CryptoBot_Pro - Exchange Testing`
2. **Elimination of Manual Renaming:**
   - Any AI model / agent MUST automatically generate and maintain the chat topic strictly with the `[ProjectName] - ` prefix so Vladimir never needs to rename topics manually.

---

## 📋 MANDATORY RESPONSE FORMATTING REQUIREMENTS

### 1. ADDRESSING:
Every response in every chat to any question MUST start with addressing "Vladimir".

### 2. MANDATORY STATUS FOOTER AT THE END OF EVERY RESPONSE:
At the very end of every response, output a mandatory timestamp with token statistics in the following format:
`✅ Done: Start HH:MM:SS • End HH:MM:SS • Total: XX sec / XX min (Tokens: ~XXX answer [✅|⚠️|🔴] / ~YYYY session [✅|⚠️|🔴])`

### 3. INDICATOR SCALE & SYMBOL RULE:
ATTENTION: Do not use Unicode 12 symbols (🟢 and 🟡), as on Windows they render as empty boxes. Use strictly universal symbols:
- For green level: ✅
- For yellow level: ⚠️
- For red level: 🔴

Token consumption thresholds:
• For a single answer (~XXX answer):
  - ✅ (green/normal): up to 1,500 tokens (concise, accurate answer, optimal economy)
  - ⚠️ (yellow/warning): 1,500 to 6,000 tokens (normal answer with code / analysis, acceptable)
  - 🔴 (red/limit): over 6,000 tokens (heavy answer, signal for decomposition)

• For the entire session/chat (~YYYY session):
  - ✅ (green/normal): up to 50,000 tokens (fresh session, fast response)
  - ⚠️ (yellow/warning): 50,000 to 80,000 tokens (context filling up, consider `/compact`)
  - 🔴 (red/overload): over 80,000 tokens (critical, needs `/compact` or restart via `Ctrl+N`)

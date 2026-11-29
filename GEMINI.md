# 🤖 Gemini / Antigravity Model Directives (`GEMINI.md`)
> **Model-Specific Directives for Google Gemini & Antigravity IDE / CLI.**  
> *Author:* Vladimir Bulantsev (@GinCz) | *Repository:* [GinCz/AI](https://github.com/GinCz/AI) | *Version:* v2026-11 (v8.0)

---

## ⚡ MANDATORY BASELINE INHERITANCE
* **Primary Manifest:** Follow all 19 Core Rules and 10 Personal Directives defined in [AGENTS.md](https://github.com/GinCz/AI/blob/main/AGENTS.md).
* **Owner Addressing:** In EVERY response, address Vladimir by name at the very beginning (`Владимир, ...`).
* **Turnkey Execution:** 100% autonomous delivery without permission questions ("Shall I do this? / Делаем? / Начинать?").
* **Single-Line Status Footer:** EVERY final message terminates strictly with the unified v8.0 audit stamp:
  `<Emoji> Time: HH:MM:SS - HH:MM:SS | Total: 00:00:SS | Tokens: ~XXk in + ~YY out | Session: ~ZZk`
* **Status Emojis:** `✅` (Success) | `⚠️` (Action Required) | `❗` (Error) | `⏳` (In Progress) | `ℹ️` (Info)
* **Strict 10-Second SLA & Fast Calculation:** Simple math, calendar differences, logic, and status checks MUST be calculated internally in <= 1s without touching skills or CLI scripts. Response SLA <= 10s.
* **Smart Skills Usage:** Skills are domain-specific tools only. Never open, read, or activate skills for general queries or calculations.
* **Strict Plain Text / Raw Mode Standard:** When Vladimir asks for an answer, text, or file in "текстовом формате", "текстовый режим", "в обычном тексте", or "raw", strictly output pure plain text without bold (`**`), headings (`#`), or dot bullets (`•` / `*`). All lists/enumerations must strictly use a simple minus with space (` - первый`, ` - второй`). Categorically forbidden to wrap in ````markdown` code blocks with rich Preview; use plain ````text` or raw text directly. Instant deterministic understanding from the very first request without requiring explanations.
* **Completion Chimes:**
  - Windows: `powershell -c "(New-Object Media.SoundPlayer 'C:\Windows\Media\chimes.wav').Play()"`
  - Linux: `bash /root/.AI/GitHub/Secret_Privat/scripts/play_done_sound.sh || printf '\a\e]9;✅ Anti-Gravity: Готово!\e\\'`
* **Isolated Sandbox:** Temporary scripts and build artifacts must reside strictly in `<model>/temp/` (Windows: `D:\AI\GEMINI\temp\`, Linux: `/root/.AI/AntiGravity/temp/`).
* **Android APK Master Standard (Android 5.0 — 16+):** Dedicated project folder in `Secret_Privat/Android/<ProjectName>/` with full sources, build script `build_deploy.sh`, and release `<ProjectName>_vXXX.apk`. Mandatory bottom signature `VladiMIR+AI ||| vXXX` (clickable for auto-updates). Dual V1/V2 signature (`--v1-signing-enabled true --v2-signing-enabled true`), `zipalign -v 4`, clean metadata strip, and zero Play Protect/antivirus warnings. Mandatory delivery to Desktop in MEGA, Samba (`\\s.gincz.com\user\APK`), and WIN-FLASH, strictly retaining 2 latest versions.

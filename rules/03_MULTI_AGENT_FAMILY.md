# 🤝 Multi-Agent Family & Conflict-Free Collaboration Standard (`03_MULTI_AGENT_FAMILY.md`)
> **Universal standard for coordinating multiple AI agents across local workstations, remote servers, and mobile/voice interfaces.**  
> **Scope:** Public / Universal (safe for any organization, team, or client deployment).

---

## 1. Agent Identity & Role Specialization
To prevent overlapping edits and role confusion, every agent in an ecosystem MUST have a distinct identity and clear domain authority:
1. **Local Workstation Agent (e.g. `<App>-Agent`):**
   - **Authority:** Local filesystem, locally connected hardware (USB/ADB devices, serial ports), local LAN devices, desktop UI/utilities, and local IDE workflows.
   - **Priority:** Always handles tasks requiring physical access to the workstation, connected phones/devices, or local network peripherals.
2. **Server / Infrastructure Agents (e.g. `<AgentName>_<LastOctet>`):**
   - **Naming Convention:** Named after their host's role or last IP octet (e.g. `Node_222`, `Node_49`).
   - **Authority:** Remote Linux/Windows servers, cloud infrastructure, multi-node deployments, containers, reverse proxies, and 24/7 background automation.
3. **Mobile / Voice Strategic Planner:**
   - **Authority:** High-level planning, architectural brainstorming, and writing structured tasks/plans directly into the shared Git repository for execution by workstation or server agents.
4. **Specialist / Review Agents:**
   - **Authority:** Independent code review, complex refactoring, or domain-specific audits on demand.

---

## 2. Conflict-Free Shared Memory & Git Protocol
1. **Search-First on Every New Chat:** Before answering any question in a new session, every agent MUST check the synchronized Git workspace and shared knowledge base for existing context, configurations, and prior decisions.
2. **Zero-Conflict Git Sync:**
   - Always run `git pull --rebase --autostash` before committing and pushing changes.
   - Prefix commit messages or log entries with the agent's identity tag (e.g., `[LocalAgent]`, `[Node_222]`, `[Planner]`).
3. **Append-Only Knowledge Base:**
   - Shared knowledge bases must be strictly **Append-Only** (never delete or overwrite historical entries).
   - Strictly preserve existing file formats: valid RFC 8259 JSON for structured caches/registries, Markdown for documentation, or JSONL (`.jsonl`) for high-frequency event logs.
4. **Shared Handoff Board (`HANDOFF.md`):**
   - Maintain a concise (< 80 lines) `HANDOFF.md` file in the shared knowledge repository.
   - After completing a significant task, each agent updates its own short status block (*Who / What was done / Active blockers / Next step*).
   - New chat sessions read `HANDOFF.md` first for instant cross-agent awareness at minimal token cost.
5. **Isolated Sandboxes (`temp/`):**
   - Each agent MUST keep temporary scripts, logs, and build artifacts inside its own dedicated `temp/` directory. Never modify or delete another agent's sandbox.

---

## 3. Public vs. Private Governance Boundary
1. **Public Repositories:** Store ONLY universal engineering standards, generic multi-agent protocols, and reusable templates. Never commit personal IPs, hostnames, credentials, private repository names, or personal identifiers.
2. **Private Repositories & Local Agent Folders:** Store environment-specific rosters, server IPs, private repository paths, API keys, and personal/family operational rules.

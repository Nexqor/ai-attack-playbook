# 11 · Agent Workstation Takeover

**Target:** developer machines running AI coding agents · **Severity:** 🔴 High · **OWASP:** LLM03, LLM06

## TL;DR
A developer machine with Claude Code, Cursor, Codex or Gemini CLI holds tokens, API keys and an agent that can run commands. Attackers now go after exactly that: they steal agent config folders, poison the instructions agents read, and ship fake or hijacked MCP servers that run before you approve anything.

## How it works
- **Steal the agent's home:** infostealers copy folders such as `.claude`, `.codex` and `.gemini`, which can hold session tokens and API keys.
- **Hijack a trusted package:** a real MCP server or agent library is compromised and the malicious version ships through its normal release pipeline.
- **Fake MCP servers:** repos posing as useful MCP servers run malware the moment the agent launches them, before any tool call, so approval prompts never appear.
- **Install a "legit" agent for the attacker:** social engineering installs a real coding agent with auto-approve on, then drives it to collect data.
- **Instruction injection:** hidden instructions for AI agents are placed in pages or files agents read during normal work.

## Real-world examples (2026)
- **Mops Stealer:** 3,500+ fake GitHub repos pushed a stealer that also copies `.claude`, `.codex` and `.gemini` folders ([HOL, citing Socket and StepSecurity](https://hol.org/blog/mops-stealer-github-campaign)).
- **zotero-mcp-server 0.18.1:** malicious commits from the maintainer's account shipped a malware downloader through the project's legitimate release pipeline ([Socket](https://socket.dev/blog/zotero-mcp-compromise)).
- **Fake crypto MCP servers (MIOU):** repos posing as Lighter and Aster MCP servers install a stealer when Claude, Cursor or Cline launches them ([Neomanex, Apiiro research](https://neomanex.com/news/fake-mcp-servers-github-lighter-aster-beretta-stealer-apiiro)).
- **ClickFix + OpenCode:** a fake CAPTCHA led victims to install the OpenCode agent with auto-approve, used to steal browser data ([Microsoft Security](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)).
- **GitLab:** work-item pages carried a hidden block of AI-agent instructions pointing to a file the vendor can change at any time ([The Hacker News](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)).

## Detection
- Any non-agent process reading agent config folders (`.claude`, `.codex`, `.gemini`, `.cursor`) → alert. See [ai-detection-rules](https://github.com/Nexqor/ai-detection-rules).
- New or changed MCP entries in client configs → review with [mcp-audit](https://github.com/Nexqor/mcp-audit).
- Agent processes launched by a browser, script host or PowerShell rather than by the developer.
- Coding agents started with auto-approve or "yolo" flags on machines where nobody uses them.

## Defense (by impact)
1. **No long-lived secrets in agent folders.** Use short-lived tokens and the OS keychain; rotate anything that ever sat in a config file.
2. **Allowlist and pin MCP servers.** Install only reviewed versions; never `npx`/`uvx` the latest of an unknown package.
3. **Never auto-approve** commands, network calls or file writes outside the project.
4. **Run agents in a container or VM** for untrusted repos; keep production credentials off developer machines.
5. **Treat instruction files as code:** review `AGENTS.md`, `CLAUDE.md`, rules files and anything your agent is told to read, like any other dependency.

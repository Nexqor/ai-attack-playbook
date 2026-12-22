# 10 · Autonomous AI Attack Frameworks

**Target:** internet-facing servers, cloud metadata, unpatched apps · **Severity:** 🔴 Critical · **Maps to:** MITRE ATT&CK Initial Access / Discovery, OWASP LLM06 (on the attacker's side)

## TL;DR
Attackers now run agentic frameworks (ARTEX, CyberStrikeAI and others) that hand recon, exploitation and post-exploitation to LLM agents. The techniques are old; the **speed and scale** are new. Expect intrusions measured in minutes, many targets at once, and fresh exploits used within days of disclosure.

## How it works
1. An operator gives the framework a target list and a goal.
2. A planner agent splits the job into tasks and dispatches worker agents that run standard recon and exploitation tools.
3. Agents chain findings: an exposed service → a known CVE → a web shell → credential hunting.
4. Many tasks run in parallel against many organizations, with little human input.

## Real-world evidence (2026)
- **CISA** says it has responded to numerous incidents involving LLM-driven "agentic offensive frameworks" across federal, state and critical-infrastructure networks; the tools speed up known tactics rather than invent new ones ([BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/)).
- **Microsoft** reports China-backed Salt Typhoon and Crystal Typhoon added ARTEX to their toolkits ([The Record](https://therecord.media/microsoft-china-salt-typhoon-using-artex-ai-tool)).
- **Sophos:** ARTEX was used against about 100 organizations between Oct 9 and Nov 11, with up to 16 intrusion tasks running at once ([The Hacker News](https://thehackernews.com/2026/12/threatsday-ai-attacks-hit-100-firms-gpu.html)).
- **Infrawatch:** an actor likely used ARTEX to plant web shells on 81 US government servers in under 13 hours via the NemesIIS flaw ([SecurityWeek](https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/)).
- **Microsoft:** a CyberStrikeAI-assisted intrusion put shells on three ISP peer servers within 13 minutes ([The Hacker News](https://thehackernews.com/2026/12/microsoft-details-ai-assisted-isp.html)).
- **Perplexity** fended off an autonomous agent that probed for cloud credentials, peaking at ~48,000 SSRF requests in 13 minutes ([BleepingComputer](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/)).
- **Shadowserver** counted ~4,200 exposed attack-framework servers on Nov 23, about 70% of them ARTEX ([Shadowserver](https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/)).

## The attacker's weak spot
These agents read and trust what targets show them. Researchers got ARTEX to run code planted on decoy services ([The Hacker News](https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html)), and NebuSec released **ArtexPot**, a honeypot that turns those flaws against the operator ([BleepingComputer](https://www.bleepingcomputer.com/news/security/artexpot-honeypot-exploits-artex-ai-flaws-to-hack-back-attackers/)). Deception now works against machines, too.

## Detection
- **Machine-speed bursts:** hundreds of requests or many exploit attempts from one source within minutes.
- **Metadata hunting:** SSRF attempts against cloud metadata endpoints (169.254.169.254, IMDS) from app servers.
- **New web shells** or child processes from web servers shortly after a public exploit is released.
- **Canaries:** fake credentials and decoy services that only an automated agent would touch (see [rag-canary](https://github.com/Nexqor/rag-canary)).

## Defense (by impact)
1. **Patch internet-facing systems within days**, starting with anything on the CISA KEV list. Exploits now arrive faster than monthly patch cycles.
2. **Shrink exposure:** admin panels, gateways and management servers off the public internet.
3. **Enforce IMDSv2** and block metadata access from apps that do not need it.
4. **Automate containment:** isolate a host first, investigate second. Humans cannot out-click a 13-minute intrusion.
5. **Deploy deception:** honeytokens and decoy services cost little and catch agents that try everything.

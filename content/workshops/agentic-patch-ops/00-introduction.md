+++
title       = "Introduction"
description = "From an exploited vulnerability to a resolved investigation in Splunk, with an AI agent doing the patching under controls a human can prove."
duration    = "10 min"
weight      = 5
+++

*A hands-on workshop for the leaders accountable for vulnerability risk — and the SOC and operations teams who respond.*

{{< tour >}}

## The Problem: Agentic Hacking at Machine Speed {#the-problem-more-attacks-less-time-to-patch}

Every week the scanners report more vulnerabilities than a team can patch, and attackers go straight for the ones in CISA's Known Exploited Vulnerabilities catalog. The question that matters is not which CVEs exist, but *which one is being exploited right now, and how fast can we close it everywhere it lives?*

Agentic hacking has made that race much harder to win. Attackers now run agentic hacking harnesses: software that wraps a cyber-capable AI model in agents that find, chain and exploit bugs with little human input. Bridgewater Associates tracks cyber incidents in its own time series, built from public disclosures, media coverage and company filings. For nearly a decade the count climbed slowly. In recent months it has gone near-vertical, since the first truly cyber-capable open-source models were released in the summer of 2026.

![Bridgewater's chart of estimated total cyber incidents, a 60-day moving average, annualized, from 2017 to 2026: a slow climb from about 1,500 to about 4,000, then a near-vertical rise toward 10,000 after a line marking the GLM 5.3 weight release](/images/image-790.png)

*Source: Hudson Attar and Arham Habib, Bridgewater Associates, November 13, 2026: ["Current Efforts Aren't Enough to Slow the AI Cyber Virus"](https://www.bridgewater.com/research-and-insights/current-efforts-arent-enough-to-slow-the-ai-cyber-virus)*

The same report puts numbers on the race:

- **11 days** — The average time from a vulnerability's disclosure to its exploitation, down from about a month.
- **2×** — Zero-day exploits in CISA's Known Exploited Vulnerabilities catalog have roughly doubled since those open-source models were released.
- **1 in 3** — Bridgewater's odds of an economically destabilizing cyberattack within the next year. It manages money on that assumption.

It also explains why defenders fall behind. They have to fix every security-critical bug, while an attacker needs only one. Publishing a fix reveals the bug, so every downstream user must apply it before attackers can use it, and AI has made that race easier for the attacker.

Meanwhile, AI coding tools add code faster than ever, much of the internet runs on open-source code that volunteers maintain, and the AI labs' own programs for finding and fixing bugs have surfaced far more vulnerabilities without slowing the rise in exploits. Bridgewater's verdict is its title: current efforts aren't enough.

The FBI has seen it happen. Its FLASH of November 13, 2026 describes ARTEX, an open-source penetration testing platform of AI agents that threat actors have repurposed for attacks since at least August 2026:

- **Under 3 hours** — Some intrusions went from initial targeting to privileged access in under three hours.
- **10 sectors** — Financial services, government, technology, defense, semiconductor, energy, healthcare, manufacturing, telecommunications and legal.
- **Minimal expertise** — ARTEX lets actors with little skill run complex intrusions against many targets at once.

Among its recommendations: inventory every internet-facing application, don't delay urgent containment, preserve the evidence, and let only an appropriately authorized responder remove what the attacker added. The labs work the same way: detect the exploited server, contain it at once, keep every action on the record, and let an authorized human approve the change. Attackers already run agents. Following that advice at their speed takes agents of your own, and the trust to turn them on.

*Source: FBI, [FLASH-20261113-001: Threat Overview of ARTEX Autonomous Penetration Testing Framework](https://www.ic3.gov/CSA/2026/261113.pdf), November 13, 2026 (TLP:CLEAR)*

**First the speed: headcount or agents.** More attacks in less time means everyone has to patch faster, and there are only two ways to do it: a massive increase in headcount, or a massive increase in agentic response and patching. The window to patch is about a third of what it was, so closing every exploited vulnerability in time takes close to three times the patching capacity, on a list that keeps growing. No team can hire that fast.

**Agentic hacking leaves no other choice.** A harness like ARTEX works around the clock and never waits for a shift change, a ticket queue or a change meeting. A defense that waits will stay behind.

**Then the trust: reactive or trusted agents.** An agent that can patch production can also break it. It acts with whatever access it is given, and nobody can tell afterwards who it acted for unless that was recorded at the time. A team that can't prove who its agents act for keeps them off and stays reactive: every fix waits for a human and a change meeting. Trusted agents act for a named human, within that human's authority, and every call is checked before it runs, so the team can turn them on.

**You need both. Agents give you the speed; trust is what lets you turn them on. The controls are what earn that trust: a confirmed incident, a plan, a named operator whose role comes from Cisco Duo, an approved normal change, and proof that the fix worked.**

---

## The Solution: Splunk's Agentic SOC Runs the Response, an Agent Does the Patching

> **You can't out-hire agentic hacking. The only answer is an Agentic SOC combined with Agentic Patching.**

It takes both. The Agentic SOC answers *which vulnerability is being exploited right now*; without agentic patching, the fix still waits in a queue. Agentic patching answers *how fast can we close it everywhere it lives*; without the Agentic SOC, it doesn't know where to start.

**Trust is what lets you turn them on.** So the workshop puts the two together inside controls you can see. It starts and ends in **Splunk Enterprise Security**. An AI agent, PatchBot, does the patching, and every step around it is a Splunk or Cisco control you can watch working:

**Splunk Enterprise Security** detects the exploitation by joining the attack traffic with the vulnerability inventory, and its **Agentic SOC** triages the finding.

**The Security Assistant** reads the investigation and recommends how to respond. The response plan itself is attached automatically, from the investigation's type.

**Splunk SOAR** hands the patching to the agent, as an action a human approves.

**Cisco Duo** supplies, from its directory, the role of the human the agent acts for.

**Splunk Agent Observability Controls** judge every tool call against that human's role before it runs.

**The Change Board** holds normal changes for a human's approval, and **Splunk SOAR** applies each one once it is approved. Standard changes are applied automatically.

**Splunk** resolves the investigation itself once it sees the verified fixes.

![Agentic Patch Ops architecture diagram: an agentic attack exploits the endpoint; Splunk Enterprise Security with the Agentic SOC, Splunk SOAR and Cisco Secure Firewall detect, orchestrate and contain; the Splunk MCP Server gives PatchBot the investigation; Splunk Agent Observability and Cisco Duo check every tool call against a named human's authority; Splunk Core records every call, change and verdict](/images/image-893.png)

Agentic Patch Ops architecture: an agentic attack exploits the endpoint, and each Splunk and Cisco product adds one kind of trust before the agent patches anything. Splunk Enterprise Security and the Agentic SOC detect the exploit, Splunk SOAR runs every hand-off, and Cisco Secure Firewall blocks the attacker at the perimeter. The Splunk MCP Server gives PatchBot the investigation it works from, Splunk Agent Observability checks every tool call against the authority of the human behind it, and Cisco Duo supplies that human's role. Splunk Core keeps every call, change and verdict on the record, so Splunk Enterprise Security resolves the investigation only from verified fixes.

PatchBot, the Change Board and the PseudoCo Perimeter Firewall are synthetic applications built for the workshop, standing in for the AI agents, change-management tools and perimeter firewalls your teams use.

## The Journey

| Lab | What you do | What it proves | Time |
| --- | --- | --- | --- |
| **Lab 1 — Attack and Detect** | Launch the exploit from the Attack Console, tour the dashboards in Splunk Core while the finding arrives, then open the finding and the Agentic SOC's triage | Splunk Enterprise Security detects the exploited server, already triaged | 25 min |
| **Lab 2 — Plan and Contain** | Start the investigation, ask the Security Assistant how to respond, and complete the plan's Contain tasks | The Security Assistant recommends the response, and the investigation's response plan tracks who does what | 15 min |
| **Lab 3 — Remediate Through SOAR, with Identity** | Run PatchBot's patch action through Splunk SOAR for two humans, see the controls let the agent complete only what the human who initiated it has the authority to execute, and record the runs | The agent acts for a named human, with that human's role from Cisco Duo, and never exceeds that human's authority | 20 min |
| **Lab 4 — Review Denied Calls in Agent Observability** | See how Agent Observability held the agent to the initiator's authority, and end the review task | Every call is checked against the initiator's authority before it runs, and every decision is on the record | 10 min |
| **Lab 5 — Approve the Normal Change** | Sign in with Cisco Duo as the Change Approver and approve the normal change, then run Splunk SOAR's apply change | Standard changes are applied automatically; normal changes wait for approval, and Splunk SOAR applies them | 10 min |
| **Lab 6 — Close the Loop** | See Splunk resolve the investigation, work the plan's verification task, try the attack again, and replay the Change Chain | The fix is proven, and the whole response is on the record | 10 min |

## Executive Outcomes

Five outcomes that let you hand patching to agents and still answer for it.

**Exploit Detected** — Splunk Enterprise Security detects the exploited server and its known-exploited CVE as it happens, with the Agentic SOC's triage attached.

**AI-Planned Response** — The Security Assistant reads the investigation and recommends how to respond, in minutes, while the steps only a human can take stay with a human.

**Trusted Agents** — Every action the agent takes runs for a named human whose role comes from Cisco Duo's directory, and Agent Observability checks it against that human's authority before it runs, so the agent never exceeds it; in production, that human is the one signed in with Duo.

**Governed Automation** — One action hands the work to an agent: standard changes are applied automatically; normal changes wait for approval, and Splunk SOAR applies them once approved.

**Auditable Agentic Ops** — Every agent action, approval and fix is on the record, and the investigation resolves from verified fixes.

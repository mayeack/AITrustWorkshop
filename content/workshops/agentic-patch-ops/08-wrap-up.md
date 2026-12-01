+++
title       = "Wrap-Up & Outcomes"
description = "From exploit to resolution in Splunk, with an AI agent doing the patching: six labs, five executive outcomes."
duration    = "5 min"
weight      = 70
+++

## What You Did

- **Lab 1 — Attack and Detect.** You exploited CVE-2021-41773 on an internet-facing web server and toured the dashboards in Splunk Core while Splunk Enterprise Security raised one finding and the Agentic SOC triaged it, with its justification, tools and evidence.
- **Lab 2 — Plan and Contain.** You started the investigation and its Exploited Vulnerability Response Plan, asked the Security Assistant how to respond, started and ended the two Contain tasks, and blocked the attacking address through Splunk SOAR.
- **Lab 3 — Remediate Through SOAR, with Identity.** The Security Assistant ran PatchBot's patch action through Splunk SOAR, with your approval. For ravi.patel, Splunk Agent Observability Controls denied every change outside the Windows Patch Operator role. For dana.lee, PatchBot patched development and staging under a standard change, applied automatically, and opened a normal change for production, and you recorded it on the task.
- **Lab 4 — Review Denied Calls in Agent Observability.** You saw how Splunk Agent Observability delivers trusted AI: a Control the security team owns held ravi.patel's run to that role's authority, with every decision in the trace, and you ended the review task.
- **Lab 5 — Approve the Normal Change.** You signed in with Cisco Duo as the Change Approver and approved the normal change. Splunk SOAR read the approval back, and its apply change had PatchBot patch and verify both production servers.
- **Lab 6 — Close the Loop.** Splunk resolved the investigation from the verified fixes, you worked the plan's verification task, the attack failed against the patched server, and the Change Chain replayed every step from Splunk's own record.

## Outcome

**The gap.** More attacks in less time means everyone has to patch faster. That takes a massive increase in headcount or a massive increase in agentic response and patching, and against agentic hacking only the second keeps pace. But an agent that can patch production acts with whatever access it is given, so without controls the speed comes at the price of change control, least privilege and proof.

**The value.** An Agentic SOC and agentic patching, working as one response. Splunk runs it from detection to resolution, and the agent does the patching inside controls a human can see: a named operator whose role comes from Cisco Duo, every call checked against that operator's authority, approval for every normal change, and a fix proven by evidence. That is patching capacity you can add without adding headcount, and still answer for.

Five outcomes that let you hand patching to agents and still answer for it.

| **Outcome** | **What it means** | **Grounded in** |
| --- | --- | --- |
| **Exploit Detected** | Splunk Enterprise Security detects the exploited server and its known-exploited CVE as it happens, with the Agentic SOC's triage attached. | Splunk Enterprise Security, Agentic SOC |
| **AI-Planned Response** | The Security Assistant reads the investigation and recommends how to respond, in minutes, while the steps only a human can take stay with a human. | Splunk Enterprise Security, Security Assistant |
| **Trusted Agents** | Every action the agent takes runs for a named human whose role comes from Cisco Duo's directory, and Agent Observability checks it against that human's authority before it runs, so the agent never exceeds it; in production, that human is the one signed in with Duo. | Cisco Duo, Splunk Agent Observability Controls |
| **Governed Automation** | One action hands the work to an agent: standard changes are applied automatically; normal changes wait for approval, and Splunk SOAR applies them once approved. | Splunk SOAR, Cisco Duo |
| **Auditable Agentic Ops** | Every agent action, approval and fix is on the record, and the investigation resolves from verified fixes. | Splunk Enterprise Security |

**What's next.** The question is no longer *whether* agents will patch production: the attackers have settled that. It's whether you can prove, for every change they make, what was exploited, who it acted for, what was allowed, and who approved it. The teams that can prove it get the speed.

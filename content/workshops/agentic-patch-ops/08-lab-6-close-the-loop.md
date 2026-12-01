+++
title       = "Lab 6 — Close the Loop"
description = "See Splunk resolve the investigation from the verified fixes, work the plan's verification task, try the attack again and replay the Change Chain."
duration    = "10 min"
weight      = 60
aliases     = ["/workshops/agentic-patch-ops/07-lab-5-close-the-loop/", "/workshops/agentic-patch-ops/09-lab-7-close-the-loop/"]
+++

{{< tour "lab-6" >}}

**Pillar:** Close<br>
**Tool:** Splunk Enterprise Security, Splunk Core<br>
**Outcome:** Auditable Agentic Ops

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**SOC leaders**, **auditors** and **CISOs**. Primary question: _Can I prove the vulnerability is fixed?_
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
See Splunk resolve the investigation from the verified fixes, work the plan's verification task, try the attack again, and replay the Change Chain.
{{% /notice %}}

## Background

PatchBot never writes to Enterprise Security. A Splunk search watches for verified fixes, and when every affected server has one, Splunk resolves the investigation itself and writes a note naming the changes and the servers.

The plan's Verify task checks that work server by server, and the Attack Console shows the fix from the attacker's side.

## Labs

### Lab 6.1 Confirm Every Server Has a Verified Fix

{{< tour "lab-6.1" >}}

Reload the Enterprise Security tab with your investigation.

#### 6.1.1 Reload the Investigation

![Investigation resolved](/images/image-740.png)

Nobody clicked Resolve: Splunk resolved the investigation from the evidence, shortly after the last fix was verified.

Status and Disposition — Resolved, and judged a true positive. The case closes with a verdict, not just a closed ticket.

PatchBot: verified fix — Splunk's note: the fix verified on every server in scope, the changes that made it, when the last verification ran, and the search that resolved the investigation. The resolution cites its evidence, so an auditor can check it.

{{% notice note %}}
If the investigation isn't resolved yet, wait a minute and reload: the resolve search runs every minute.
{{% /notice %}}

Click on **Confirm every server has a verified fix**.

#### 6.1.2 Verify Every Server

![Verify task](/images/image-741.png)

Click on **Start**.

![Verify task in progress](/images/image-742.png)

The Verify task checks each server, not the investigation's status.

Description — Every server in scope needs a verified fix newer than its last open scanner report. A server reported open again after its verification isn't verified.

Respond — The **Verification per server** search: the last open report and the last verified fix for each server. It is the same test the resolve search applies.

Click on **End**.

### Lab 6.2 Try the Attack Again

{{< tour "lab-6.2" >}}

Go back to the Attack Console tab and reload it.

#### 6.2.1 Launch the Exploit Again

![Attack Console](/images/image-743.png)

Click on **Launch the exploit**.

#### 6.2.2 Read What the Server Answered

![Exploit refused](/images/image-744.png)

The same exploit now fails. The perimeter firewall drops 203.0.113.66, so the attacker retries from a new address, and the patched server answers Forbidden and Bad Request, with no file read and no command run.

Splunk still sees the attempts, and raises no new active-exploitation finding: the detection fires only when an exploit succeeds against a server that is still reported vulnerable.

### Lab 6.3 Replay the Change Chain

{{< tour "lab-6.3" >}}

Go back to the Splunk Core dashboards tab.

#### 6.3.1 Open the Change Chain

![Agent Tool Calls](/images/image-754.png)

Click on **Change Chain** in the left navigation.

![Change Chain](/images/image-755.png)

Replace **none** in **Investigation ID (ES-...)** with your investigation's ID and press Enter.

#### 6.3.2 Read the Change Chain

![Change Chain replay](/images/image-756.png)

The Change Chain replays this remediation end to end, from the scanner report to the closed change, from events Splunk already holds.

Completeness checklist — Which hops of the chain have events, from the scanner report to the finding fixed. A missing hop shows at a glance.

Linked keys — Every finding, change and investigation ID the chain holds. One key finds all the others.

Timeline — Every event of the chain in order, with who acted. The whole story, in Splunk's own record.

## Outcome

Lab 6 closes the loop with evidence: the fix is verified on every server, and the same attack fails.

**Resolved from evidence** — Splunk resolves the investigation only when every affected server has a verified fix.

**The attack fails** — The patched server refuses the same exploit.

**On the record** — The Change Chain replays the whole remediation from events Splunk already holds.

<!-- exec-outcome:start -->

{{% notice style="info" title="Executive outcome" icon="star" %}}
**Executive outcome — Auditable Agentic Ops.** Every agent action, approval and fix is on the record, and the investigation resolves from verified fixes, not from someone's say-so, so the SOC and the auditors can replay every step.
{{% /notice %}}

<!-- exec-outcome:end -->

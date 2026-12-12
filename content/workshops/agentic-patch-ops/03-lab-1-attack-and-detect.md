+++
title       = "Lab 1 — Attack and Detect"
description = "Launch a known exploit against a PseudoCo web server, tour the dashboards in Splunk Core while Splunk Enterprise Security raises the finding, and read the Agentic SOC's triage."
duration    = "25 min"
weight      = 30
aliases     = ["/workshops/agentic-patch-ops/03-lab-1-detect/"]
+++

{{< tour "lab-1" >}}

**Pillar:** Detect<br>
**Tool:** PseudoCo Attack Console, Splunk Enterprise Security, Agentic SOC, Splunk Core<br>
**Outcome:** Exploit Detected

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**SOC analysts** and **SOC leaders**. Primary question: _Of all the vulnerabilities we carry, which one is being exploited right now?_ This is where a scanner finding becomes an incident the SOC can see.
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Launch a known exploit against a PseudoCo web server from the Attack Console, tour the dashboards in Splunk Core while the finding arrives, then find the finding Splunk Enterprise Security raises and read the Agentic SOC's triage.
{{% /notice %}}

## Background

CVE-2021-41773 is a path-traversal flaw in Apache HTTP Server 2.4.49, listed in the CISA Known Exploited Vulnerabilities (KEV) catalog. An attacker who reaches a vulnerable server can read files outside the web root and, where CGI is enabled, run commands.

PseudoCo's vulnerability scanner already reports the CVE on four web servers. In this lab you play the attacker against one of them. Splunk Enterprise Security joins the attack traffic with the vulnerability inventory and raises one finding for the active exploitation, and the Agentic SOC triages it before an analyst opens it. While that happens, you tour the dashboards Splunk Core builds from PatchBot's events.

## Labs

### Lab 1.1 Launch the Exploit

{{< tour "lab-1.1" >}}

Open your PseudoCo Assistant address.

#### 1.1.1 Open the Attack Console

![PseudoCo Assistant](/images/image-757.png)

PseudoCo Assistant opens on its MedAdvice chat page: the labs use only its menu and its Duo sign-in.

Click on **MedAdvice** at the top left.

![Application menu](/images/image-792.png)

Click on **Attack Console** under **PatchBot**.

#### 1.1.2 Launch the Exploit

![Attack Console](/images/image-601.png)

The Attack Console puts you in the attacker's seat: one button sends a known exploit for CVE-2021-41773 to a PseudoCo web server from an address outside the company.

Leave the target at **web-prod-01 (internet-facing)** and click on **Launch the exploit**.

#### 1.1.3 Read What the Server Answered

![Exploit answered](/images/image-602.png)

The server answered the exploit: it is vulnerable, and the attacker read a system file and ran commands on it.

Every request reaches Splunk as a web event, beside the vulnerability inventory the scanner sent before the attack. Nothing real is attacked: the exploit and the server's answers are simulated.

### Lab 1.2 Tour the Agentic Patch Ops Dashboards

{{< tour "lab-1.2" >}}

{{% notice note %}}
Splunk raises the finding within a few minutes, and the Agentic SOC can take up to ten more to triage it. Tour the dashboards in Splunk Core while you wait.
{{% /notice %}}

Open Splunk in a new browser tab.

#### 1.2.1 Open the Agentic Patch Ops App

![Splunk home](/images/image-654.png)

In the **Apps** panel, type **Agentic Patch Ops** in the search box and click on **Agentic Patch Ops**.

![Agentic Patch Ops app](/images/image-655.png)

Splunk Core turns what PatchBot, the synthetic patching agent in these labs, sends to it into dashboards.

Scoreboard — The headline numbers the labs move: open KEV findings, median hours to remediate, hosts with an open CVE, production patches with approval and changes awaiting approval.

Cards — One per dashboard, each with its count for the last 24 hours. The counts include earlier activity in your environment, and the labs add to them.

Click on **Open Exposure and Patch Pipeline**.

#### 1.2.2 Exposure and Patch Pipeline

![Exposure and Patch Pipeline](/images/image-656.png)

Exposure and Patch Pipeline follows every finding from the scanner's report to the fix.

Open findings by timeline and severity — Every open CVE on PseudoCo's servers, by remediation deadline and severity. CVE-2021-41773 is in KEV, automatable and of total impact, so it has the shortest deadline, 3 days.

Remediation funnel and Time to remediate — How many findings move from reported to fixed, and how long that takes.

Click on **Initiators and Roles** in the left navigation.

#### 1.2.3 Initiators and Roles

![Initiators and Roles](/images/image-657.png)

Initiators and Roles shows who PatchBot acted for, with which role, and how that human signed in.

Sessions by role and sign-in method — Each PatchBot session, with the operator's role and whether Cisco Duo gave it. Lab 3 adds a session for each operator it runs as.

Initiators with denied calls — The humans PatchBot was denied tool calls for.

Click on **Tool-Call Policy** in the left navigation.

#### 1.2.4 Tool-Call Policy

![Tool-Call Policy](/images/image-658.png)

Tool-Call Policy shows the verdict Splunk Agent Observability Controls gave on every PatchBot tool call.

Verdicts over time and Denies by control — Allowed and denied calls, and which Control denied what. Lab 4 follows one of these denials into its trace.

Role and tool grid — Which roles called which tools, and with what verdict.

Click on **Agent Tool Calls** in the left navigation.

#### 1.2.5 Agent Tool Calls

![Agent Tool Calls](/images/image-659.png)

Agent Tool Calls lists every tool call PatchBot made, whichever server it went to.

Tool calls over time and Top tools — Calls by tool server, with their verdicts and latency.

Click on **Change Chain** in the left navigation.

#### 1.2.6 Change Chain

![Change Chain](/images/image-660.png)

Change Chain replays one remediation end to end: type a finding, change or investigation ID, and it lists every event in order. With no ID typed, it shows the latest remediation in the time range, often an earlier rehearsal. Lab 6.3 replays this incident.

### Lab 1.3 Find the Finding in Enterprise Security

{{< tour "lab-1.3" >}}

Open Splunk in another new browser tab, and keep the Splunk Core dashboards tab open for later labs.

#### 1.3.1 Open Enterprise Security

![Splunk home](/images/image-661.png)

In the **Apps** panel, type **Enterprise Security** in the search box and click on **Enterprise Security**.

![Enterprise Security home](/images/image-662.png)

Click on **Mission Control**.

#### 1.3.2 Filter the Analyst Queue

![Analyst Queue](/images/image-894.png)

The Analyst Queue is where detections become casework: every finding and investigation waits here for a human to own and resolve it.

Type **Active exploitation of CVE-2021-41773** in the search box at the top right of the Analyst Queue and press Enter.

![Analyst Queue searched](/images/image-895.png)

Click on **Findings**.

![Analyst Queue, findings only](/images/image-663.png)

Filters — The search, the type and the time range narrow the queue to one kind of finding. In a busy SOC, this is how an analyst works one incident without the noise of the rest.

Finding — The title names the exploited CVE and the server, the entity is the server under attack, and the score is the finding's risk. The red number beside the server is its entity risk score: risk from every detection on that server over the last seven days, shared by the whole room.

Scroll the table to the right.

#### 1.3.3 Read the Finding's Verdict and Status

![AI Disposition, Status and Owner](/images/image-896.png)

AI Disposition — The Agentic SOC's verdict, filled in on its own once its triage finishes. The analyst knows where to start before reading a single event.

Status and Owner — New and unassigned: nobody has picked the finding up yet.

{{% notice note %}}
If the AI Disposition column is missing or still empty, wait a minute and reload the page: the Agentic SOC can take up to ten minutes, and the queue's **Refresh** button doesn't bring the column back.
{{% /notice %}}

Scroll the table back to the left.

![Analyst Queue, findings only](/images/image-663.png)

Click on **Active exploitation of CVE-2021-41773 on web-prod-01**. If the queue lists more than one finding with this title, open the one your presenter names.

### Lab 1.4 Read the Agentic SOC's Triage

{{< tour "lab-1.4" >}}

#### 1.4.1 Review the Triage

![Finding with the Agentic SOC's triage](/images/image-664.png)

The finding opens with the Agentic SOC's triage already attached, so the analyst starts from a judgment and its evidence rather than from raw events.

Description — Names the attacking address, the exploit requests it sent, the server under attack and what that server answered. The finding states its evidence, not just an alert name.

Owner, Status, Urgency, Sensitivity and Disposition — Who owns the finding and how it is judged. Urgency is Critical because Enterprise Security combines the exploit's critical severity with web-prod-01's critical priority in the server inventory.

Summary — The Agentic SOC's determination, severity and confidence, with a plain-language explanation. The machine's judgment arrives with its reasoning, so a human can accept or overturn it.

Scroll the finding down to **Destination**.

![Destination menu](/images/image-899.png)

Under **Destination**, open the menu next to **web-prod-01** and choose **Asset Center**. It opens in a new browser tab.

![Asset center](/images/image-900.png)

Asset center — web-prod-01's record in the server inventory: critical priority, owner team web-platform, business unit pseudoco-commerce, an internet-facing production web server. That record is why the finding is Critical.

Close the Asset center tab and scroll the finding back up to the summary.

![Finding with the Agentic SOC's triage](/images/image-664.png)

Under the summary, three closed sections show how the Agentic SOC reached its verdict. Click on **Evidence**.

#### 1.4.2 Read the Evidence, Tools and Justification

![Evidence](/images/image-665.png)

The evidence comes first: the Agentic SOC's own test of what else the activity could be.

Evidence — Its hypothesis analysis: each explanation it weighed, from a real compromise to an attempt that failed or a harmless scanner, and how strongly the data supports or contradicts each one. The alternatives are ruled out on the record, not ignored.

Click on **Tools**.

![Tools](/images/image-666.png)

Tools — Each Splunk search it ran, with its purpose and its result: the attacking address's requests per server and status, and the latest scanner reports for the CVE. The analysis is repeatable, not a black box.

Click on **Justification**.

![Justification](/images/image-667.png)

Justification — The reasoning behind the verdict, step by step: what the finding says, what the searches found and what the scanner data confirms. A human can check each step rather than trust the conclusion.

## Outcome

Lab 1 turns a known vulnerability into a confirmed, triaged incident within minutes of the attack.

**Evidence** — Every exploit request lands in Splunk as a web event, with the attacking address and the server's answer.

**Correlation** — One detection joins the attack with the vulnerability inventory, so the finding names the exploited server and every other server that shares the flaw.

**Triage** — The Agentic SOC judges the finding and shows its justification, tools and evidence before a human opens it.

<!-- exec-outcome:start -->

{{% notice style="info" title="Executive outcome" icon="star" %}}
**Executive outcome — Exploit Detected.** Splunk Enterprise Security detects the exploited server and its known-exploited vulnerability as it happens, with the Agentic SOC's triage attached, so the SOC doesn't find out from the next scan or the next breach.
{{% /notice %}}

<!-- exec-outcome:end -->

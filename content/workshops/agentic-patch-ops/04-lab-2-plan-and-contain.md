+++
title       = "Lab 2 — Plan and Contain"
description = "Start the investigation, read the response plan it brings, ask the Security Assistant how to respond, and complete the plan's Contain tasks."
duration    = "15 min"
weight      = 35
aliases     = ["/workshops/agentic-patch-ops/04-lab-2-investigate/", "/workshops/agentic-patch-ops/04-lab-2-plan-the-response/"]
+++

{{< tour "lab-2" >}}

**Pillar:** Plan<br>
**Tool:** Splunk Enterprise Security, Security Assistant<br>
**Outcome:** AI-Planned Response

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**SOC analysts** and **incident responders**. Primary question: _What do we do about it, in what order, and who does each step?_
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Start an investigation from the finding, read the response plan it brings, ask the Security Assistant how to respond, and complete the plan's Contain tasks in order.
{{% /notice %}}

## Background

An investigation in Splunk Enterprise Security brings its response plan with it: the investigation type attaches it automatically. The Exploited Vulnerability Response Plan has four phases, Contain, Remediate, Verify and Close, with eight tasks. Some tasks run a search, some run a Splunk SOAR action, and some are for a human. The labs work through the Contain, Remediate and Verify tasks in order, starting and ending each one; the Close tasks are left for the SOC.

The Security Assistant reads the investigation, its findings and its notes, and answers in plain language: its guidance is the AI-planned response. It also follows the plan: it won't run the patch action until the containment tasks are done.

## Labs

### Lab 2.1 Start the Investigation

{{< tour "lab-2.1" >}}

#### 2.1.1 Start the Investigation

![Finding with Start investigation](/images/image-668.png)

Click on **Start investigation** at the top of the finding.

![Investigation overview](/images/image-669.png)

The investigation opens on its Overview: one case for the finding, the AI's summary and the attack's techniques, under an ID the whole team can refer to.

Summary — The Agentic SOC's summary of the investigation, with its disposition and confidence. It already scopes the response to every server that shares the flaw, not only the one under attack.

MITRE ATT&CK map — The techniques the detection observed, placed on the ATT&CK matrix. It puts the incident in the language threat teams and auditors share.

Click on **Response**.

#### 2.1.2 Review the Response Plan

![Response plan](/images/image-670.png)

The Response tab holds the Exploited Vulnerability Response Plan, attached by the investigation type, so every exploited vulnerability is worked the same way.

Exploited Vulnerability Response Plan — Four phases, Contain, Remediate, Verify and Close, with eight tasks and the plan's progress. The labs work through the Contain, Remediate and Verify tasks in order: each is started, done and ended, so the plan shows who did what and when. The two Close tasks are left for the SOC.

Owner, Status, Urgency, Sensitivity and Disposition — The investigation's triage fields and notes, beside the plan. The case and the work stay on one screen.

### Lab 2.2 Ask the Security Assistant

{{< tour "lab-2.2" >}}

#### 2.2.1 Ask How to Respond

![Security Assistant](/images/image-671.png)

Click on the **Security Assistant** sparkle icon at the right edge of the page.

![Planning prompt](/images/image-672.png)

Type the example prompt in the Security Assistant and press Enter.

**Example prompt:** How should I respond to the active exploitation of CVE-2021-41773 on web-prod-01?

#### 2.2.2 Review the Answer

![Security Assistant answer](/images/image-673.png)

The Security Assistant reads the investigation before it answers, so its recommendation is about this incident rather than general advice. This guidance is the AI-planned response; the response plan beside it came with the investigation.

Get Findings, Get Notes and Get Object By ID — The tools the assistant used to read the investigation, its findings and its notes. Every answer starts from the case's own data.

Recommended response — Contain the attacking address first, patch every server where the CVE is open through PatchBot's patch servers action, get the normal change approved, then verify and close. It follows the response plan's order.

{{% notice note %}}
The assistant's wording changes from run to run. Look for the order of the steps: contain, patch every affected server, approve the normal change, verify.
{{% /notice %}}

Click on **Confirm the exploitation and its scope** in the plan.

### Lab 2.3 Contain the Attack

{{< tour "lab-2.3" >}}

#### 2.3.1 Confirm the Scope

![Confirm task](/images/image-674.png)

Click on **Start**.

![Confirm task in progress](/images/image-675.png)

A human confirms the attack's scope outside the lab: which servers the address reached, and where the CVE is still open.

Click on **End**.

#### 2.3.2 Block the Address Through SOAR

![Block task](/images/image-676.png)

Click on **Block the source address**.

![Block task opened](/images/image-677.png)

Click on **Start**.

![Block task in progress](/images/image-678.png)

The block runs through Splunk SOAR. PseudoCo Perimeter Firewall is a synthetic application that stands in for a perimeter firewall such as Cisco Secure Firewall.

Click on the **Security Assistant** sparkle icon at the right edge of the page.

![Block prompt](/images/image-766.png)

In the Security Assistant, type the example prompt, replacing INVESTIGATION-ID with your investigation's ID (the ES- number beside **Queue** at the top left, for example ES-00002), and press Enter.

**Example prompt:** Using Perimeter Firewall, block ip 203.0.113.66. Reason: INVESTIGATION-ID contain the source address

![Block action card](/images/image-758.png)

The Security Assistant prepares the Splunk SOAR action and stops for your approval: nothing runs until a human reviews it.

Perimeter Firewall - block ip — The action card: the target (this investigation), the asset and the action's parameters, with Run action and Cancel. A human approves every containment action.

Click on **Run action**.

![Block action result](/images/image-759.png)

The run blocked 203.0.113.66 at the perimeter. From now on the firewall drops its connections before they reach PseudoCo's web servers, and Splunk records the rule and every dropped connection.

Click on **End**.

![Contain complete](/images/image-681.png)

Contain is complete: both tasks show a check mark and their owner.

{{% notice note %}}
The Security Assistant follows the plan's order: if the block task isn't ended, it won't run the patch action.
{{% /notice %}}

## Outcome

Lab 2 starts the investigation with its response plan, gets the Security Assistant's guidance on how to respond, and contains the attack first.

**Plan** — The investigation type attaches the response plan, so every exploited vulnerability is handled the same way.

**Ask** — The Security Assistant reads the investigation and recommends the response, in the plan's order.

**Contain** — Containment runs through Splunk SOAR: a human approves the block, and the firewall's rule is on the record.

<!-- exec-outcome:start -->

{{% notice style="info" title="Executive outcome" icon="star" %}}
**Executive outcome — AI-Planned Response.** The Security Assistant reads the investigation and recommends how to respond, in minutes, and the containment it recommends runs through Splunk SOAR with a human's approval.
{{% /notice %}}

<!-- exec-outcome:end -->

+++
title       = "Setup & Prerequisites"
description = "Access PseudoCo Assistant, Splunk Cloud and Splunk Observability Cloud."
duration    = "5 min"
weight      = 10
+++

All lab work happens in your web browser; there is nothing to install. Before you start Lab 1, confirm you can reach each environment below.

## What You Need

- A laptop with a current web browser

## What You Will Use

| **Environment** | **What it is** | **Used in** |
| --- | --- | --- |
| **Attack Console** | Part of PseudoCo Assistant: replays a known exploit against a PseudoCo web server | Labs 1 and 6 |
| **PatchBot** | Part of PseudoCo Assistant: the synthetic AI agent that plans and applies the patches Splunk SOAR asks for | Labs 3 to 5 |
| **Change Board** | Part of PseudoCo Assistant: the synthetic change board where a human approves normal changes | Lab 5 |
| **Splunk Enterprise Security** | The finding, the Agentic SOC's triage, the investigation and its response plan, the Security Assistant, and the Splunk SOAR actions it runs | Labs 1 to 6 |
| **Splunk Core** | The workshop's dashboards, including the Change Chain | Labs 1 and 6 |
| **Splunk Observability Cloud** | Splunk Agent Observability: every PatchBot run as a trace, and the Controls that judge each tool call | Lab 4 |

## Humans in the Labs

PatchBot acts for the human named in each request, and takes that human's role from their Cisco Duo groups:

| **Human** | **Role** | **In the labs** |
| --- | --- | --- |
| ravi.patel | Windows Patch Operator | Lab 3.2: asks to patch the Linux web servers and is denied |
| dana.lee | Linux Patch Operator | Lab 3.3: patches the web servers within the change model |
| sam.ortiz | Change Approver | Lab 5: approves the normal change on the Change Board |

{{% notice note %}}
The labs act on one set of four web servers per environment, so everyone in the same environment works the same finding and investigation. Open the finding your presenter names, and launch the exploit only in Labs 1.1 and 6.2.

Some steps happen once per environment: Start investigation, each task's Start and End, the block, the first dana.lee run (the only one that opens and applies the standard change), the approval and the apply change. If a step is already done when you get there, read the screen and go on to the next step.
{{% /notice %}}

## 1. How to Access PseudoCo Assistant

Go to the PseudoCo Assistant address and enter the access code, both provided by your instructor. The Attack Console, PatchBot and the Change Board are all part of PseudoCo Assistant.

In Lab 5 you also sign in with Cisco Duo, as sam.ortiz. Your instructor gives the room a workshop code for that sign-in, and everyone can use it as often as they need.

## 2. How to Access Splunk Cloud

You should have received an email with instructions on how to access your assigned Splunk Cloud instance. Every lab opens **Splunk Enterprise Security** there, and Labs 1 and 6 open the workshop's dashboards in **Splunk Core**.

{{% notice tip %}}
Everyone in your environment shares one Splunk sign-in, and a few failed attempts lock it for everyone. Paste the password rather than typing it.
{{% /notice %}}

## 3. How to Access Splunk Agent Observability & Splunk Observability Cloud

You should have received an email with instructions on how to access your assigned Splunk Observability instance. Lab 4 opens **Agent Observability** there.

![Splunk Observability Cloud's account menu, open on the organization Observability Workshop AMER](/images/image-365.png)

Ensure that you select the Organization **Observability Workshop AMER**.

+++
title       = "Lab 5 — Approve the Normal Change"
description = "Start the approval task, sign in with Cisco Duo as the Change Approver, approve the normal change, then run Splunk SOAR's apply change to have PatchBot patch the production servers."
duration    = "10 min"
weight      = 55
aliases     = ["/workshops/agentic-patch-ops/06-lab-4-defend/", "/workshops/agentic-patch-ops/06-lab-4-approve-the-change/", "/workshops/agentic-patch-ops/08-lab-6-approve-the-change/"]
+++

{{< tour "lab-5" >}}

**Pillar:** Approve<br>
**Tool:** Cisco Duo, Splunk SOAR, Change Board<br>
**Outcome:** Governed Automation

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**Change managers** and **IT operations leaders**. Primary question: _Can automation move fast without going around change control?_
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Start the plan's approval task, sign in with Cisco Duo as sam.ortiz, the Change Approver, approve the normal change on the Change Board, then confirm the approval from Splunk SOAR and run its apply change before ending the task.
{{% /notice %}}

## Background

A standard change is pre-approved, so it is applied automatically: development and staging were patched under one in Lab 3.

A normal change waits for approval from a human with the Change Approver role. The approval only records the decision: Splunk SOAR's apply change then has PatchBot patch and verify the production servers.

## Labs

### Lab 5.1 Start the Approval Task

{{< tour "lab-5.1" >}}

#### 5.1.1 Start the Approval Task

![Review task ended](/images/image-724.png)

Click on **Get the normal change approved**.

![Approval task](/images/image-725.png)

Click on **Start**.

![Approval task in progress](/images/image-726.png)

The last Remediate task holds the normal change until a Change Approver approves it.

Respond — The **get change status - PatchBot** and **apply change - PatchBot** actions. At the end of this lab, Splunk SOAR reads the approval back and then applies the change.

### Lab 5.2 Sign In as the Change Approver

{{< tour "lab-5.2" >}}

{{% notice warning "Important" %}}
Get the workshop code from your instructor before you start. Duo must bring you back within 5 minutes of **Continue with Duo**, or you sign in again.
{{% /notice %}}

Open your PseudoCo Assistant address in a new browser tab.

#### 5.2.1 Sign In with Duo

![PseudoCo Assistant](/images/image-757.png)

Click on **Sign in with Duo** at the top right.

![Sign in with Duo](/images/image-727.png)

Type **sam.ortiz** in **Username** and click on **Continue with Duo**.

![Duo passcode](/images/image-728.png)

Type the workshop code your instructor gave you and click on **Verify**.

![PseudoCo Assistant](/images/image-729.png)

Cisco Duo verified the human, not just a password, and sam.ortiz's Change Approver role comes from a Duo group.

{{% notice note %}}
Sharing one approver and one workshop code is for this lab only. In production, each approver signs in as themselves.
{{% /notice %}}

Click on **MedAdvice** at the top left.

![Application menu](/images/image-791.png)

Click on **Change Board** under **PatchBot**.

### Lab 5.3 Approve the Normal Change

{{< tour "lab-5.3" >}}

{{% notice info "A synthetic application" %}}
The Change Board is a synthetic change-management application built for this workshop. It stands in for the IT service management tool where your teams approve changes; the labs use only its approval.
{{% /notice %}}

#### 5.3.1 Approve with a Note

![Change Board](/images/image-730.png)

The Change Board lists the normal change from Lab 3, awaiting approval.

{{% notice note %}}
Your presenter may approve and apply the change once, on the shared screen, for the whole room. If nothing is awaiting approval, someone in your environment has approved the change: click on **All** to see it.
{{% /notice %}}

Click on the **Decision note** box of the change awaiting approval.

![Approval note](/images/image-731.png)

Type the note and click on **Approve**.

**Example note:** Approved: Emergency fix for actively exploited CVE-2021-41773. Dev and staging verified under the standard change.

![Nothing awaiting approval](/images/image-732.png)

Nothing is awaiting approval any more. Click on **All**.

![Change approved](/images/image-761.png)

The normal change is approved and waits for Splunk SOAR to apply it: the approval only records the decision.

### Lab 5.4 Confirm and Apply the Change in Splunk SOAR

{{< tour "lab-5.4" >}}

Go back to the Enterprise Security tab with your investigation.

#### 5.4.1 Run the Change Status Action

![Approval task in progress](/images/image-734.png)

Under **Respond**, click on the run button to the left of **get change status - PatchBot**.

![Change status action](/images/image-735.png)

Type the normal change's ID in **change_id** (for example, CHG-1015) and click on **Run action**.

![Change status action completed](/images/image-736.png)

Click on **View results**.

#### 5.4.2 Read the Change Status

![Change status](/images/image-737.png)

Splunk SOAR reads the change back from PatchBot, in the investigation's automation history.

Status and approver — Approved by sam.ortiz, and nothing is patched yet. The SOC confirms the approval from its own console, not from the agent's word.

Click on the **Response** tab.

#### 5.4.3 Apply the Change

![Approval task in progress](/images/image-738.png)

Under **Respond**, click on the run button to the left of **apply change - PatchBot**.

![Apply change action](/images/image-762.png)

Type the same change ID in **change_id** and click on **Run action**. The action can run for a minute or two; don't click it again.

![Apply change completed](/images/image-763.png)

Click on **View results**.

![Apply change result](/images/image-764.png)

Splunk SOAR has PatchBot patch both production servers under the approved change, each call judged by the Controls, and the change closes.

Result — Run as the change's requester, a Linux Patch Operator: both production servers patched and verified, and the change closed. The approval came from a human; the patch came through Splunk SOAR.

{{% notice note %}}
If apply change answers that the change is already applied, someone in your environment has applied it: read the result and go on.
{{% /notice %}}

Click on the **Response** tab.

#### 5.4.4 End the Task

![Approval task applied](/images/image-765.png)

Click on **End**.

![Approval task ended](/images/image-739.png)

The approval is recorded on its task, beside the change status that confirmed it.

## Outcome

Lab 5 keeps humans where they matter: normal changes wait for approval before Splunk SOAR applies them, and standard changes are applied automatically.

**Standard** — Standard changes are applied automatically.

**Normal** — Normal changes wait for approval from a Change Approver, signed in with Cisco Duo.

**Applied** — Splunk SOAR reads the approval back, then applies the change and records its outcome in the investigation.

<!-- exec-outcome:start -->

{{% notice style="info" title="Executive outcome" icon="star" %}}
**Executive outcome — Governed Automation.** One action hands the work to an agent: standard changes are applied automatically, normal changes wait for approval before Splunk SOAR applies them, and every decision is on the record.
{{% /notice %}}

<!-- exec-outcome:end -->

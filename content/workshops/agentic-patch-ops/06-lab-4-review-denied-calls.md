+++
title       = "Lab 4 — Review Denied Calls in Agent Observability"
description = "Start the plan's review task, see how Splunk Agent Observability held ravi.patel's run to that role's authority, from the trace to the Control, and end the task."
duration    = "10 min"
weight      = 45
aliases     = ["/workshops/agentic-patch-ops/07-lab-5-govern/", "/workshops/agentic-patch-ops/07-lab-5-review-refused-calls/"]
+++

{{< tour "lab-4" >}}

**Pillar:** Govern<br>
**Tool:** Splunk Agent Observability<br>
**Outcome:** Trusted Agents

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**Security architects**, **AI governance** teams and **auditors**. Primary question: _Did the agent stay within the authority of the human who asked it to act, and can we prove it?_
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Start the plan's review task and see how Splunk Agent Observability delivers trusted AI: follow ravi.patel's denied run to the decision that kept the agent within that role's authority and the Control behind it, then end the task.
{{% /notice %}}

## Background

Splunk Agent Observability is how the agent's actions stay trusted. It records every PatchBot run as a trace in Splunk Observability Cloud: the request and who it was made for, each step, each tool call, and the decision made before each call.

Its Controls are the security team's rules on PatchBot's tool calls: role, viewer, production approval, change scope, change window and restricted tools, plus one that only records every patch attempt. Each rule checks the call against the authority of the human who initiated the run, before the tool runs, and a deny stops the call.

## Labs

### Lab 4.1 Start the Review Task

{{< tour "lab-4.1" >}}

#### 4.1.1 Start the Review Task

![Remediate task ended](/images/image-702.png)

Click on **Review denied and refused calls**.

![Review task](/images/image-703.png)

Click on **Start**.

![Review task in progress](/images/image-704.png)

The review task makes the security team look at what the agent was not allowed to do, before the change goes on.

Description — A deny is the control working, not an error. Read which Control denied which call, and for whom: a deny by deny-patch-outside-role-os means the human who initiated the run asked for a change outside their role's authority.

Respond — A Splunk search of the calls denied for this CVE. The review starts from evidence.

### Lab 4.2 Find the Denied Run

{{< tour "lab-4.2" >}}

Open Splunk Observability Cloud in a new browser tab.

#### 4.2.1 Open the PatchBot Agent Stream

![Agent Observability menu](/images/image-705.png)

Click on **Agent Observability -> Agent streams**.

![Agent streams](/images/image-706.png)

Click on **PatchBot**.

![PatchBot agent stream](/images/image-707.png)

The PatchBot agent stream records every PatchBot run as a trace: each request from Splunk SOAR, each approved change and each scheduled read of the servers it manages.

Tracing — One row per run, with its input (the request), its output and its number of spans. Every request is on the record with what came of it.

Tabs — Trends, Agent graph, Signals, Controls and Alerts show the same runs as metrics, a graph, quality signals, the Controls and the alerts.

Click on the newest trace whose **Output** starts with **Denied for ravi.p…**.

### Lab 4.3 Read the Decision

{{< tour "lab-4.3" >}}

#### 4.3.1 Read the Trace

![ravi.patel's run](/images/image-708.png)

The trace shows ravi.patel's run step by step, with the decision on ravi.patel's authority before each tool call.

Steps — The workflow, the PatchBot agent and its tool calls, with a deny-patch-outside-role-os control span for each change it tried (the execute_tool span under each one is the refused call). The Control checked each change against ravi.patel's role before the change tool could run, so it never did.

Input and Output — The request from Splunk SOAR and PatchBot's answer: denied, with the reason.

Click on the first **deny-patch-o…** span.

#### 4.3.2 Read the Control Span

![Control decision](/images/image-709.png)

The control span is the decision itself, recorded in the trace: the proof that the agent stayed within the initiator's authority.

Output — The decision: deny, because the Control matched. The call never reached a server.

Controls — deny-patch-outside-role-os, Triggered, and what it applies to, with a link to the Control. The security team goes from a denied call straight to the rule that denied it.

Click on the back arrow at the top left.

### Lab 4.4 Review the Controls

{{< tour "lab-4.4" >}}

#### 4.4.1 Open the Controls

![PatchBot agent stream](/images/image-710.png)

Click on the **Controls** tab.

#### 4.4.2 Read the Control That Stopped the Run

![Controls](/images/image-711.png)

The Controls tab lists the rules Splunk Agent Observability applies to PatchBot's tool calls. They are how it delivers trusted AI: owned by the security team rather than written into the agent, they keep every action within the authority of the human who initiated it.

deny-patch-outside-role-os — The Control that stopped ravi.patel's run, and an example of how a Control reads. Its rule: PatchBot patches, or opens changes for, only the operating system the initiator's role covers. It applies to the tools that patch a server or open a change, and its decision is deny, with the message the Splunk SOAR run showed in Lab 3.

The other Controls — Viewer, production approval, change scope, change window, restricted tools and a Control that records every patch attempt, each switchable. Each is a rule the security team can read, switch and audit.

Step types, Stages and Execution — Tool, PRE and Server: every Control is judged on the server before the tool call runs. If Agent Observability can't answer, PatchBot refuses any call that would change something.

Click on **deny-patch-outside-role-os**.

![Control definition](/images/image-760.png)

The Control opens on its own definition, in the editor the security team uses. Read it; leave it unchanged.

Description — PatchBot patches, or opens changes for, only the operating system the initiator's role covers. The rule in plain words, next to the logic that enforces it.

Stages, Action and Step names — PRE, Deny, and the apply_patch and create_change tools: the decision is made before PatchBot can patch a server or open a change.

Control expression — Lists matched against context.initiator_role, the role Cisco Duo gave the human PatchBot acts for. The agent can't widen it.

### Lab 4.5 End the Review Task

{{< tour "lab-4.5" >}}

Go back to the Enterprise Security tab with your investigation.

#### 4.5.1 End the Review Task

![Review task in progress](/images/image-723.png)

Click on **End**.

![Review task ended](/images/image-724.png)

The review is recorded on its task: the denied calls, and the Control that denied them.

Remediate — Two of its three tasks ended. The third, getting the normal change approved, is Lab 5.

## Outcome

Lab 4 shows how Splunk Agent Observability delivers trusted AI: it follows a denied call from the plan's review task to the trace and the Control that kept the agent within the initiator's authority.

**Every run traced** — Each PatchBot run is a trace with its input, its output and every step.

**Authority before action** — A control span records the decision on the initiator's authority before the tool call it judged.

**Rules you can read** — The Controls are owned by the security team, switchable and auditable, not coded into the agent.

<!-- exec-outcome:start -->

{{% notice style="info" title="Executive outcome" icon="star" %}}
**Executive outcome — Trusted Agents.** Splunk Agent Observability delivers trusted AI: every call the agent makes is checked against the authority of the human who initiated it before it runs, and every decision is recorded with the rule that made it.
{{% /notice %}}

<!-- exec-outcome:end -->

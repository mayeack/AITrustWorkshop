+++
title       = "Lab 2 — Splunk MCP Server"
description = "Create an MCP token, connect VS Code with the Continue AI assistant to your Splunk Cloud stack, then review PCI compliance logging and cloud spend from plain-language questions."
duration    = "60 min"
weight      = 40
+++

**Pillar:** Connect<br>
**Tool:** Splunk MCP Server, VS Code with Continue<br>
**Outcome:** Governed Access for Any AI Client

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**Platform and engineering teams** who run AI assistants, and the **compliance, risk and finance analysts** who want answers from Splunk in the tools they already use. Primary question: _Can our AI assistants use Splunk data without becoming a back door into it?_ This is where an AI client reaches Splunk with a token, a role and a human approval.
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Create an MCP token in the Splunk MCP Server app, connect the Continue AI assistant in VS Code to your Splunk Cloud stack, and confirm its tools. Then use plain-language questions to review PCI compliance logging and to break down cloud spend, approving each tool call the assistant makes.
{{% /notice %}}

## Background

The Model Context Protocol (MCP) is an open standard that lets AI assistants call tools. The **Splunk MCP Server** app turns Splunk into an MCP server: its tools list indexes and sourcetypes, run searches, read knowledge objects and alerts, and call the Splunk AI Assistant.

An MCP client connects with an **MCP Encrypted Token** that you create in the app. The token is tied to your Splunk user, so every tool call runs with your roles and sees only the data you can see. The token expires, and it can be revoked.

In this lab the client is **Continue**, an AI assistant extension in a browser-based VS Code, using an Anthropic Claude model. Continue asks you before each tool call.

## Labs

### Lab 2.1 Create an MCP Server Token

Sign in to your Splunk Cloud stack as in [Setup & Prerequisites](/workshops/platform-ai/01-setup/#1-how-to-access-splunk-cloud).

#### 2.1.1 Open the Splunk MCP Server App

![The Apps menu with Splunk MCP Server](/images/image-827.png)

Click on **Apps -> Splunk MCP Server**.

![The Splunk MCP Server app page](/images/image-828.png)

The Splunk MCP Server app is where you create the token and copy the address your AI client needs.

Create encrypted token — Creates a time-bound token for your MCP client, and lists the tokens you already have under Manage tokens.

Server Status — Shows that the MCP server is active on this stack.

Endpoint — The address your MCP client connects to.

MCP Configuration — A ready-made JSON configuration for MCP clients such as Claude Desktop. Continue uses its own format, which you add in [Lab 2.2](/workshops/platform-ai/04-lab-2-mcp-server/#lab-22-configure-the-mcp-client).

Rotate encrypted tokens — Invalidates every encrypted token on the stack at once.

{{% notice warning "Important" %}}
Do not click **Refresh Keys / Invalidate Existing Tokens**. It cancels every MCP token on your stack, including other attendees' tokens.
{{% /notice %}}

Click on **Create MCP Encrypted Token**.

#### 2.1.2 Create the Token

![Create MCP Encrypted Token dialog with the default expiration](/images/image-829.png)

The dialog creates a token for your own Splunk user: User is already filled in, and Audience is fixed to mcp.

In **Expiration**, keep **Relative Time** and replace **+180d** with **+30d**.

![The dialog with +30d expiration](/images/image-830.png)

Click on **Create**.

![The new MCP Encrypted Token, pixelated](/images/image-831.png)

Click on **Copy**, paste the token into your text editor, then click on **Close**.

{{% notice warning "Important" %}}
This is the only time the token is shown. If you lose it, create a new one.
{{% /notice %}}

#### 2.1.3 Copy the Endpoint

![The Endpoint and its Copy button](/images/image-832.png)

Next to **Endpoint**, click on **Copy** and paste the address into the same text file.

### Lab 2.2 Configure the MCP Client

A VS Code instance with the Continue extension is provisioned for you. Go to your VS Code IDE address and sign in, as in [Setup & Prerequisites](/workshops/platform-ai/01-setup/#2-how-to-access-vs-code).

#### 2.2.1 Open VS Code

![Welcome to VS Code](/images/image-833.png)

Click on **Continue without Signing In**.

![Make It Yours, the color theme step](/images/image-834.png)

Click on **Skip**.

![Do you trust the authors of the files in this folder?](/images/image-835.png)

Click on **Yes, I trust the authors**.

![VS Code with the Chat panel open on the right](/images/image-836.png)

VS Code opens on your workspace. The Continue icon is in the activity bar on the left; the Chat panel on the right is VS Code's own assistant, which this lab doesn't use.

Close the **Chat** panel with the **X** at its top right.

![VS Code with the Chat panel closed](/images/image-837.png)

Click on the **Continue** icon in the activity bar.

#### 2.2.2 Open Continue's Settings

![Continue with the Models Add-On panel](/images/image-838.png)

If the **Models Add-On** panel opens, close it with its **X**.

![The Continue panel](/images/image-839.png)

Continue is the AI assistant you connect to Splunk, already set up with a model.

Chat box — Where you ask questions, in Agent mode so Continue can use tools.

Model — Claude Haiku 5.5 (Anthropic), the model that answers.

Click on the **gear** icon at the top right of the Continue panel.

![Screen width too small](/images/image-840.png)

If Continue shows **Screen width too small**, drag the right edge of the sidebar to the right until the settings appear.

![Continue's User Settings](/images/image-841.png)

Click on **Tools**.

#### 2.2.3 Add the Splunk MCP Server

![Tools with no MCP servers configured](/images/image-842.png)

Click on the **+** next to **MCP Servers**.

![The new-mcp-server.yaml template](/images/image-843.png)

Continue opens a template for a new MCP server, new-mcp-server.yaml.

Select all the text in the file and replace it with the configuration below. Replace **\<your Endpoint\>** with the endpoint you copied and **\<your MCP Encrypted Token\>** with your token, keeping the quotation marks.

```yaml
name: Splunk MCP Server
version: 0.0.1
schema: v1
mcpServers:
  - name: Splunk MCP Server
    command: npx
    args:
      - -y
      - mcp-remote
      - <your Endpoint>
      - --header
      - "Authorization: Bearer <your MCP Encrypted Token>"
    env: {}
```

![The completed configuration, token pixelated](/images/image-844.png)

VS Code saves the file automatically, and Continue starts the connection.

![Splunk MCP Server connected in Tools](/images/image-845.png)

The connection to your Splunk Cloud stack is live, and Continue can now call Splunk's tools.

Splunk MCP Server — The green dot shows the server is connected.

Tools — The number of Splunk tools Continue can call.

Click on the arrow next to **Tools** to expand the list.

![The Splunk MCP Server tools, expanded](/images/image-846.png)

Each tool has its own policy, so you decide how much the assistant can do without asking.

Tool list — Each tool with a description: getting instance information, listing indexes and sourcetypes, running searches and saved searches, reading knowledge objects, KV Store collections and alerts, and calling the Splunk AI Assistant to find data sources and to generate, explain and optimize SPL.

Ask First — Continue asks you before it calls the tool.

Click on **Back**.

### Lab 2.3 Ask Questions of Your Data Using an LLM and the Splunk MCP Server

Imagine you are a compliance and risk manager trying to understand where your organization stands on PCI compliance. You have reports from the business, and a colleague has told you that the log data in Splunk could help. You don't know how to use Splunk, but your VS Code assistant is connected to it.

{{% notice note %}}
Continue asks you to approve its tool calls throughout these tasks. Your results differ from the screenshots: the data in each environment differs, and the answers are non-deterministic, so the same question can give a different search or summary each time.
{{% /notice %}}

#### 2.3.1 Ask How Log Data Relates to PCI Compliance

![Continue ready for a question](/images/image-847.png)

Your background is risk and compliance rather than logging, so start with a few questions about what might be useful. Type the example prompt in the chat box.

**Example prompt:** What is the relevance of log data to PCI compliance?

![The first PCI prompt typed in the chat box](/images/image-848.png)

Press **Enter** to send it.

![Continue's answer on log data and PCI compliance](/images/image-849.png)

The answer explains why logs matter to PCI DSS before you touch any data: Requirement 10, what has to be logged, why it matters beyond the checklist, and the common gaps.

#### 2.3.2 Ask Which Log Sources Matter

Type the next example prompt in the chat box.

**Example prompt:** What are some example log sources that might be useful to determine PCI compliance?

![The log sources prompt typed in the chat box](/images/image-850.png)

Press **Enter** to send it.

![Continue's list of useful log sources](/images/image-851.png)

The answer gives you a checklist of sources to look for, grouped by authentication and access, network security, applications and databases, and systems and endpoints.

#### 2.3.3 Ask What Log Data Is in Splunk

Now relate this to Splunk. Type the next example prompt in the chat box.

**Example prompt:** What log data is available in Splunk?

![The Splunk data prompt typed in the chat box](/images/image-852.png)

Press **Enter** to send it.

![Continue asking to use two Splunk MCP Server tools](/images/image-853.png)

Before Continue calls a Splunk tool, it shows you which tool it wants to use and waits for you.

Pending actions — Each tool call Continue wants to make, here splunk_get_indexes and splunk_get_sourcetypes.

Reject and Accept — Refuse or allow each call.

Click on **Accept** for each tool call. Accept every tool call in the rest of this lab the same way.

![Continue's inventory of the data in Splunk](/images/image-854.png)

The answer comes from your Splunk stack, not from the model's general knowledge: Continue listed the indexes and sourcetypes through the MCP server and grouped them by what they mean for PCI.

Performed actions — The Splunk tools Continue used, each marked done.

Data table — Each category of data, its sourcetypes, how much there is and why it matters for PCI.

#### 2.3.4 Document the PCI Log Data

Type the next example prompt in the chat box.

**Example prompt:** Can you help me list and document all of the log data in Splunk that is important for PCI compliance?

![The documentation prompt typed in the chat box](/images/image-855.png)

Press **Enter** to send it.

![Continue writing a PCI log source inventory to the workspace](/images/image-856.png)

Continue runs further searches to check the details, then writes the inventory as a document in your workspace, which you can keep and share.

Searches — The tool calls Continue made, with a line on what it learned from each.

Document — The inventory Continue created, for example docs/pci_log_inventory.md, open in the editor on the right.

#### 2.3.5 Plan for the Missing Data

Your assistant has identified gaps in your logging. Type the next example prompt in the chat box.

**Example prompt:** I see there are some missing data sources. Can you outline a plan for getting this data into Splunk and explain where some of the data might come from?

![The plan prompt typed in the chat box](/images/image-857.png)

Press **Enter** to send it.

![Continue's plan for the missing data sources](/images/image-858.png)

Continue checks its earlier findings against the live data before it plans, so the plan starts from what is actually there.

What's actually there — The sources that are present, missing or only partly collected.

Plan — How to bring each missing source into Splunk, and where its data comes from.

#### 2.3.6 Look for Compliance Issues

Type the next example prompt in the chat box.

**Example prompt:** Based on the log data in Splunk, are there any logs that indicate an issue with PCI compliance?

![The compliance issues prompt typed in the chat box](/images/image-859.png)

Press **Enter** to send it.

![Continue's findings on possible compliance issues](/images/image-860.png)

Continue runs targeted searches and reports what it found, with the evidence and the PCI requirement each finding relates to.

Findings — Possible issues in the data, such as sign-ins that use a single factor or a host whose clock failed to synchronize.

Suggested next steps — What to investigate to confirm each finding.

#### 2.3.7 Share the Searches

Type the next example prompt in the chat box.

**Example prompt:** Can you outline the searches you used just now so I can share them with my Splunk platform team?

![The searches prompt typed in the chat box](/images/image-861.png)

Press **Enter** to send it.

![The searches Continue used, with their SPL](/images/image-862.png)

Every finding can be traced back to the SPL that produced it, ready for your Splunk platform team to review and reuse.

#### 2.3.8 Write the Report

You have good insights now, but writing them up for your report takes time. Type the next example prompt in the chat box.

**Example prompt:** Can you write a 500 word paragraph in a report format explaining the findings about PCI compliance in Splunk?

![The report prompt typed in the chat box](/images/image-863.png)

Press **Enter** to send it.

![Continue's PCI DSS findings report](/images/image-864.png)

The report is a first draft for your compliance file: scope, log source coverage, the findings and what to do next.

Are there any other steps you could take, based on your conversation with the assistant? Look at what Continue recommended along the way.

### Lab 2.4 Use the Splunk MCP Server to Support the Business

Imagine you are a financial analyst working for the CFO, and you have been asked to understand the current state of cloud spend across the business. This lab uses the cloud billing data in Splunk.

#### 2.4.1 Orient Yourself

![The end of the PCI chat, with New Session at the top](/images/image-865.png)

Click on the **+** (New Session) at the top of the Continue panel.

Type the example prompt in the chat box.

**Example prompt:** Do you know what data is available in Splunk?

![The data prompt typed in a new session](/images/image-866.png)

Press **Enter** to send it, and accept each tool call.

![Continue's summary of the data in Splunk](/images/image-867.png)

The answer lists the data in Splunk by category, including the cloud billing data you need.

Type the next example prompt in the chat box.

**Example prompt:** Is any of this data relevant to my task of understanding cloud spend?

![The relevance prompt typed in the chat box](/images/image-868.png)

Press **Enter** to send it.

![Continue's answer on the billing data](/images/image-869.png)

Continue narrows the data down to the billing feeds for each cloud provider and the fields that hold cost.

Type the next example prompt in the chat box.

**Example prompt:** Do you know which cloud providers we are using?

![The providers prompt typed in the chat box](/images/image-870.png)

Press **Enter** to send it.

![Continue's answer on the cloud providers](/images/image-871.png)

The answer confirms the three providers in the billing data: AWS, Azure and Google Cloud.

Type the next example prompt in the chat box.

**Example prompt:** Can you determine the total cloud spend across all providers for me?

![The total spend prompt typed in the chat box](/images/image-872.png)

Press **Enter** to send it.

![Continue's total cloud spend by provider](/images/image-873.png)

Continue queries each provider's billing data and sums its own cost field, then says what it couldn't confirm.

Provider table — The cost field used for each provider, the number of records and the sum.

Caveats — What to check before using the number, such as units and credits.

#### 2.4.2 Break Down the Spend

Your CFO would like a more detailed breakdown by account and by service. Type the next example prompt in the chat box.

**Example prompt:** Can you break down the spend on a day-by-day basis for each of GCP, AWS and Azure, also detailing the accounts for each provider?

![The daily breakdown prompt typed in the chat box](/images/image-874.png)

Press **Enter** to send it.

![Continue's daily spend by provider](/images/image-875.png)

The breakdown shows how spend moves day by day for each provider, and which accounts it comes from.

Daily spend — One row per day, one column per provider.

Accounts — The accounts or projects behind each provider's spend.

Type the next example prompt in the chat box.

**Example prompt:** Which accounts generated the highest spend?

![The top accounts prompt typed in the chat box](/images/image-876.png)

Press **Enter** to send it.

![Continue's ranking of the highest-spend accounts](/images/image-877.png)

The ranking shows where spend is concentrated, which is where a cost review starts.

Type the next example prompt in the chat box.

**Example prompt:** Can you break down the spend on a day-by-day basis for each type of service and each cloud provider?

![The service breakdown prompt typed in the chat box](/images/image-878.png)

Press **Enter** to send it.

![Continue's daily spend by service and provider](/images/image-879.png)

The service view shows which kinds of service drive the cost for each provider, day by day.

#### 2.4.3 Share the Searches and Write the Report

From this chat, two things will help you and your CFO in the future. Type the next example prompt in the chat box.

**Example prompt:** Can you show me the Splunk searches used to generate the results in this chat?

![The searches prompt typed in the chat box](/images/image-880.png)

Press **Enter** to send it.

![The Splunk searches behind the results](/images/image-881.png)

Each number in the chat comes with the SPL that produced it, so the analysis can be repeated and checked.

Type the next example prompt in the chat box.

**Example prompt:** Can you write a 500 word report based on these findings for my CFO?

![The CFO report prompt typed in the chat box](/images/image-882.png)

Press **Enter** to send it.

![Continue's cloud spend report for the CFO](/images/image-883.png)

The report turns the chat into a briefing: the purpose, the headline figures, the breakdowns and the caveats a CFO needs to know.

#### 2.4.4 Stretch Goals

A few more questions that might really impress your CFO. Type the next example prompt in the chat box.

**Example prompt:** How do you think we could automate some of this reporting?

![The automation prompt typed in the chat box](/images/image-884.png)

Press **Enter** to send it.

![Continue's plan for automating the reporting](/images/image-885.png)

The answer lays out how to automate the report in Splunk, from one common schema for the three billing feeds to scheduled searches.

Type the next example prompt in the chat box.

**Example prompt:** What about visualization of results?

![The visualization prompt typed in the chat box](/images/image-886.png)

Press **Enter** to send it.

![Continue's suggestions for visualizing the results](/images/image-887.png)

The answer suggests dashboard panels for the questions you have been asking, built in Splunk Dashboard Studio.

Type the next example prompt in the chat box.

**Example prompt:** Exporting data to other tools would be helpful as well. How might you approach this?

![The export prompt typed in the chat box](/images/image-888.png)

Press **Enter** to send it.

![Continue's options for exporting the data](/images/image-889.png)

The answer lists ways to get the data to other tools, from scheduled CSV or PDF delivery to lookups and APIs.

Type the next example prompt in the chat box.

**Example prompt:** Were there any suggestions you made as we worked through this that I had not thought about?

![The suggestions prompt typed in the chat box](/images/image-890.png)

Press **Enter** to send it.

![Continue's recap of its suggestions](/images/image-891.png)

The recap collects the points Continue raised along the way, including the caveats it found in the data.

## Summary

In this lab, you:

- **Created** an MCP Encrypted Token for your own Splunk user, with an expiration.
- **Connected** the Continue AI assistant in VS Code to your Splunk Cloud stack through the Splunk MCP Server, and saw the tools it can call.
- **Reviewed** PCI compliance logging from plain-language questions: what is collected, what is missing, possible issues, the searches behind them and a report.
- **Analyzed** cloud spend by provider, account and service, with the searches and a report for the CFO, approving each tool call along the way.

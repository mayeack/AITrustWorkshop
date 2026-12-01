+++
title       = "Setup & Prerequisites"
description = "Sign in to your Splunk Cloud stack and your VS Code IDE."
duration    = "10 min"
weight      = 10
+++

All lab work happens in your web browser; there is nothing to install. Before you start [Lab 1](/workshops/platform-ai/03-lab-1-ai-assistant/), confirm you can reach each environment below.

## What You Need

- A laptop with a current web browser
- A text editor or notes app, to keep the MCP token and endpoint you create in [Lab 2](/workshops/platform-ai/04-lab-2-mcp-server/)

## What You Will Use

| **Environment** | **Instance in the event** | **What it is** | **Used in** |
| --- | --- | --- | --- |
| **Splunk Cloud** | **Splunk AI Assistant for SPL** | Your workshop stack: the Splunk AI Assistant, Search and the Splunk MCP Server app | [Lab 1](/workshops/platform-ai/03-lab-1-ai-assistant/) and [Lab 2](/workshops/platform-ai/04-lab-2-mcp-server/) |
| **VS Code** | **MCP Instance** | A browser-based VS Code with the Continue AI assistant, which you connect to your Splunk Cloud stack | [Lab 2](/workshops/platform-ai/04-lab-2-mcp-server/) |

Your facilitator provides the event link where you access your instances. The event lists two instances: **Splunk AI Assistant for SPL** gives you your Splunk Cloud stack address, your Splunk username (for example **user_5**) and password, and **MCP Instance** gives you the address and password of your VS Code IDE.

{{% notice note %}}
**SLC event, 1 December:** the event link is [splunk.show/LkIyO](https://splunk.show/LkIyO).
{{% /notice %}}

## 1. How to Access Splunk Cloud

Open your Splunk Cloud stack address from the **Splunk AI Assistant for SPL** instance in the event.

![Splunk Cloud sign-in page](/images/image-793.png)

Enter your Splunk username and password and click on **Sign In**.

![Splunk Cloud Terms of Service with I accept these terms ticked](/images/image-794.png)

The first time you sign in, Splunk Cloud shows its Terms of Service. Tick **I accept these terms** and click on **Ok**.

{{% notice tip %}}
Paste the password rather than typing it. A few failed attempts lock the account.
{{% /notice %}}

## 2. How to Access VS Code

Open your VS Code IDE address from the **MCP Instance** in the event. You use it in [Lab 2](/workshops/platform-ai/04-lab-2-mcp-server/).

![Splunk MCP Server IDE sign-in page](/images/image-795.png)

Enter the **MCP Instance** password and click on **Sign In**. [Lab 2.2](/workshops/platform-ai/04-lab-2-mcp-server/#lab-22-configure-the-mcp-client) takes you through the first screens.

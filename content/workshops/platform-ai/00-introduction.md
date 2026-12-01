+++
title       = "Introduction"
description = "Get answers from Splunk in plain English, and bring Splunk data into the AI tools your teams already use, under Splunk's own access controls."
duration    = "10 min"
weight      = 5
+++

*A hands-on workshop for the teams who need answers from Splunk, and have never written a line of SPL.*

## The Problem: The Answers Are in Splunk, the Language Is a Barrier

Splunk already holds the evidence most teams need: who signed in, which emails arrived, what the firewall blocked, what the cloud bill was. Getting that evidence out has meant learning the Search Processing Language (SPL), or waiting for someone who has.

That wait is the bottleneck. A new SOC analyst can't yet tell which index holds email logs. A detection engineer inherits searches built from macros and lookups nobody documented. A compliance manager needs to know whether the logs required for PCI DSS are being collected. A finance analyst needs cloud spend by provider, account and service. Each question has an answer in Splunk, and each one waits in a queue for a Splunk specialist.

Teams are also adopting AI assistants in the tools they already work in. Without a governed connection, those assistants can't see Splunk data at all, or they reach it through shared credentials that nobody can audit.

**The data is there. What's missing is a way for anyone to ask Splunk a question, and for AI tools to reach Splunk data with the same controls as a human.**

---

## The Solution: AI Inside Splunk, and Splunk Inside Your AI Tools

**The Splunk AI Assistant** answers questions in plain English inside Splunk Cloud. It finds the data that fits the question, writes the SPL, asks before it runs a search, and explains the results. It also explains, documents and corrects searches written by others. Every answer it gives is recorded in Splunk's audit index.

**The Splunk MCP Server** brings Splunk to any AI assistant that speaks the Model Context Protocol (MCP). The assistant connects with an expiring token tied to a Splunk user, so it sees only what that user's roles allow, and the client asks a human before each tool call.

## The Journey

| Lab | What you do | What it proves | Time |
| --- | --- | --- | --- |
| [**Lab 1 — Splunk AI Assistant**](/workshops/platform-ai/03-lab-1-ai-assistant/) | Investigate a burst of email from Gmail senders, explain and document a detection, find what is wrong with a broken search, and review how AI was used in the audit log | Anyone can get trustworthy answers from Splunk without writing SPL, and every answer is on the record | 45 min |
| [**Lab 2 — Splunk MCP Server**](/workshops/platform-ai/04-lab-2-mcp-server/) | Create an MCP token, connect VS Code with the Continue extension to Splunk, then review PCI compliance logging and cloud spend from plain-language questions | Splunk data reaches the AI tools teams already use, with the same access controls as a human | 60 min |

## Executive Outcomes

Five outcomes that put Splunk's answers in reach of every team, with AI that stays accountable.

**Faster Time to Insight** — A plain-language question becomes a validated search and an answer in minutes, and the SPL is shown so the team can reuse it.

**Knowledge That Scales** — Complex searches are explained, documented and corrected on demand, so a specialist's knowledge reaches the whole team.

**Auditable AI** — Every answer the Splunk AI Assistant gives is recorded in Splunk's audit index, so the platform team can see how AI is used.

**Governed Access for Any AI Client** — Any MCP-compatible assistant can use Splunk data through an expiring token tied to a Splunk user and that user's roles, with a human approving each tool call.

**Business-Ready Reporting** — Compliance and cost questions turn into evidence-based reports drawn from live Splunk data.

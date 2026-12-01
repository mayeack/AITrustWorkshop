+++
title       = "Lab 1 — Splunk AI Assistant"
description = "Ask Splunk in plain English: investigate suspicious email, explain and document a detection, find what is wrong with a broken search, and review AI usage in the audit log."
duration    = "45 min"
weight      = 30
+++

**Pillar:** Ask<br>
**Tool:** Splunk AI Assistant, Search<br>
**Outcome:** Faster Time to Insight

<!-- persona:start -->

{{% notice style="info" title="Who this is for" icon="users" %}}
**SOC analysts** new to Splunk, **detection engineers** and anyone who needs answers from Splunk data. Primary question: _Can I get a trustworthy answer from Splunk without learning SPL first?_ This is where a plain-language question becomes a search you can see, run and reuse.
{{% /notice %}}

<!-- persona:end -->

{{% notice style="info" title="Objective" icon="target" %}}
Use the Splunk AI Assistant to write, run and explain SPL from plain-language prompts: investigate a burst of email from Gmail senders, explain and document a detection rule, find what is wrong with a search that fails, and review how AI was used in Splunk's audit log.
{{% /notice %}}

## Background

You are a new analyst on a SOC team that uses Splunk. You are not yet familiar with the platform, but you have read that the Splunk AI Assistant can help you get value from Splunk faster.

The Splunk AI Assistant works in agent mode. It looks up which data exists, writes the SPL, asks you before it runs a search, and explains the results. Each answer shows the SPL it used, so you can open it in Search or copy it.

{{% notice note %}}
AI answers are non-deterministic, and the data in each environment differs. Your answers, searches and numbers will not match the screenshots exactly. The assistant can take from 15 seconds to about two minutes to answer, while it looks up data and runs searches.
{{% /notice %}}

## Labs

### Lab 1.1 Identify Suspicious Emails

There have been reports of a high volume of email arriving from Gmail accounts, and you have been asked to investigate what is going on.

#### 1.1.1 Open the Splunk AI Assistant

![Splunk Cloud home page with the Apps panel](/images/image-796.png)

In the **Apps** panel, click on **Splunk AI Assistant**.

#### 1.1.2 Ask Whether There Are Email Logs

![Splunk AI Assistant on a new chat](/images/image-797.png)

The Splunk AI Assistant opens on a new chat, where a plain-language question is all it takes to start an investigation.

Chat history — Every chat you start is kept here, so you can return to an investigation and see how you got to an answer.

Suggested prompts — Starting points for common questions about SPL and your data.

Ask Splunk AI Assistant — The chat box, where you ask in your own words.

{{% notice note %}}
If a **Failed to load the chat history** message appears on your first visit, reload the page.
{{% /notice %}}

Type the example prompt in **Ask Splunk AI Assistant**.

**Example prompt:** Is there any data in this environment that contains email logs?

![The first prompt typed in the chat box](/images/image-798.png)

Press **Enter** to send it.

![Approve tool execution dialog for a Splunk search](/images/image-799.png)

Approve tool execution keeps a human in control: before the assistant runs a search, it shows exactly what it will run.

Tool, Earliest, Latest and Max events — The tool the assistant wants to use, the time range it chose and how many events it will read.

Search — The SPL the assistant wrote. You can read it before anything runs.

Deny, Approve and Always execute for this chat — Refuse the search, allow this one search, or allow every search in this chat so the assistant can work without stopping.

Click on **Always execute for this chat**.

![The assistant's answer about email logs](/images/image-800.png)

The answer names the data that fits the question and the evidence behind it, so you know where to look next.

Worked for — The time the assistant spent and, collapsed, every step it took.

Answer — The best source for email logs, the fields it found in sample events and the related sources, with how much data each one holds.

Click on **Worked for** to see the steps the assistant took.

![The assistant's steps, expanded](/images/image-801.png)

The steps show how the assistant reached its answer, which is what makes the answer something you can check.

Thinking — The assistant's reasoning between steps, in plain language.

Retrieve sourcetype metadata, Activate skill, Splunk search — The tools it used: looking up which sourcetypes exist, switching to its data-discovery skill and running searches.

#### 1.1.3 Find Senders With a Gmail Domain

Type the next example prompt in the chat box.

**Example prompt:** From those email log sources can you identify any data that contains senders with a gmail domain?

![The Gmail prompt typed in the chat box](/images/image-802.png)

Press **Enter** to send it.

![The assistant's answer about Gmail senders](/images/image-803.png)

The answer turns a vague report into a specific sender, with the search that found it.

Result — How many message-trace events have a Gmail sender, and an example sender address. In the workshop data, the sender is **am6115912\@gmail.com**.

SPL — The search the assistant ran. The icons on the SPL box open it in Search or copy it.

#### 1.1.4 Find the Recipients

Type the next example prompt in the chat box.

**Example prompt:** Can you show me who the recipients of those emails are?

![The recipients prompt typed in the chat box](/images/image-804.png)

Press **Enter** to send it.

![The assistant's answer listing the recipients](/images/image-805.png)

The answer shows who the Gmail messages were sent to, so you know which mailbox is being targeted.

Result table — Each recipient of the Gmail senders' messages, with a count and example senders. In the workshop data, every message goes to **compliance\@froth.ly**.

SPL — The search behind the table, ready to reuse.

#### 1.1.5 Chart the Volume Day by Day

Type the next example prompt in the chat box.

**Example prompt:** Can you show me the volume of emails over time from that sender to that recipient, broken down day-by-day?

![The daily volume prompt typed in the chat box](/images/image-806.png)

Press **Enter** to send it.

![The day-by-day volume, scrolled to the spike](/images/image-807.png)

The daily breakdown shows when the traffic started, which is the pattern behind the reports.

Daily counts — The number of messages per day. The volume is zero for most of the period, then spikes.

SPL — A timechart search with one-day buckets.

#### 1.1.6 Summarize the Findings

Type the next example prompt in the chat box.

**Example prompt:** Can you summarize the findings from this chat for me in 200 words or less?

![The summary prompt typed in the chat box](/images/image-808.png)

Press **Enter** to send it.

![The assistant's summary of the investigation](/images/image-809.png)

The summary is a short report you can take back to your SOC manager: the data source, the sender, the recipient and the spike, in a few paragraphs.

You have found the spike of email from a Gmail account, and you have a report for your manager.

### Lab 1.2 Support the Detection Engineering Team

Your manager has asked you to spend a few days with the detection engineering team. Some of their searches are complex, and you want the Splunk AI Assistant to help demystify them.

#### 1.2.1 Describe a Detection Rule

![The summary answer, with + New chat at the top left](/images/image-809.png)

Click on **+ New chat**.

You have been handed a detection rule to add to the detection engineers' knowledge base, with a description of what it does. Type the example prompt in the chat box, then paste the detection rule on a new line after it.

**Example prompt:** Please help describe what this SPL is doing:

```text
| tstats `security_content_summariesonly` count min(_time) as firstTime max(_time) as lastTime
  from datamodel=Web
  where Web.http_user_agent=* NOT Web.http_user_agent IN ("-", "unknown")
  by Web.http_user_agent Web.dest Web.src Web.status
| `security_content_ctime(firstTime)`
| `security_content_ctime(lastTime)`
| `drop_dm_object_name(Web)`
| eval http_user_agent = lower(http_user_agent)
| lookup scripting_tools_user_agents tool_user_agent AS http_user_agent OUTPUT tool
| where isnotnull(tool)
| stats count min(firstTime) as first_seen max(lastTime) as last_seen values(tool) as tool
  by http_user_agent dest src status
| `security_content_ctime(first_seen)`
| `security_content_ctime(last_seen)`
| `http_scripting_tool_user_agent_filter`
```

![The detection rule pasted in the chat box](/images/image-810.png)

Press **Enter** to send it.

![The assistant's explanation of the detection rule](/images/image-811.png)

The explanation turns a dense detection rule into something a new team member can follow, step by step.

Query overview — What the search looks for: web requests whose User-Agent matches known scripting tools.

Step-by-step breakdown — Each part of the search in order, with the SPL for that part and what it does.

#### 1.2.2 Find Where the Rule Came From

The macros look like they come from Splunk's Enterprise Security Content Update (ESCU) repository. Type the next example prompt in the chat box.

**Example prompt:** Please help me understand where this detection rule came from. Is it from the Splunk ESCU content?

![The ESCU prompt typed in the chat box](/images/image-812.png)

Press **Enter** to send it.

![The assistant's answer about the rule's origin](/images/image-813.png)

The answer explains why the rule looks like ESCU content, so you know where to find its documentation and updates.

Indicators — The macros and patterns in the search that are characteristic of Splunk Security Content.

Check the recommended next steps at the end of the answer, if there are any.

#### 1.2.3 Learn What Macros Are

Type the next example prompt in the chat box.

**Example prompt:** Please help me understand what macros are, how to use them and how Splunk stores them

![The macros prompt typed in the chat box](/images/image-814.png)

Press **Enter** to send it.

![The assistant's answer about search macros](/images/image-815.png)

The answer is a short lesson on search macros, with links to the Splunk documentation it drew on.

Concept overview — What a macro is and why teams use them.

Fundamentals — How to call a macro with backticks, how arguments work and where Splunk stores macros.

#### 1.2.4 Document the Search for the Knowledge Base

Type the next example prompt in the chat box.

**Example prompt:** Please summarize the findings of this chat so I can document this SPL search in my knowledge base

![The knowledge base prompt typed in the chat box](/images/image-816.png)

Press **Enter** to send it.

![The knowledge base summary of the detection rule](/images/image-817.png)

The summary is ready for the knowledge base: what the search detects, how it works and what it depends on.

### Lab 1.3 Help a Friend

The detection engineering team have been given a search by one of the SREs, who doesn't use Splunk often and has asked for help. Can the assistant explain the search and find where the SRE could improve it?

#### 1.3.1 Run the Search

![The Splunk AI Assistant, with Search in the app bar](/images/image-817.png)

Click on **Search** in the app bar.

![The SRE's search pasted in the search bar](/images/image-818.png)

Paste the SRE's search in the search bar and press **Enter**.

```text
index=_internal (host="*") (sourcetype=aws:s3:log OR sourcetype=aws:logs:log OR sourcetype=aws:sqsbaseds3:log OR sourcetype=aws:metadata*:log OR sourcetype=aws:cloudwatch:log OR sourcetype=aws:cloudwatchlogs:log OR sourcetype=aws:kinesis:log) (datainput="*") level=ERROR
| fillnull value="" ErrorCode, ErrorDetail
| eval ErrorDetail = if((ErrorDetail == "" or ErrorDetail == "''") and !isnull(message), message, ErrorDetail)
| table count by _time, message, host, sourcetype, datainput, ErrorCode, ErrorDetail
| eval error_count=1
| lookup aws_health_error_type_lookup ErrorCode, ErrorDetail, sourcetype OUTPUT ErrorType
| rename error_count as count
| lookup aws_log_sourcetype_modinput_lookup sourcetype OUTPUT modinput
| timechart sum(count) by modinput
```

![The search fails with lookup errors](/images/image-819.png)

The search fails before it returns anything, and the error messages alone don't tell a newcomer what to fix.

Errors — Splunk can't construct the first lookup, and the lookup table doesn't exist or isn't available to you. It might look like a permissions problem.

Click on **Splunk AI Assistant** in the app bar.

#### 1.3.2 Ask the Assistant What Is Wrong

![The Splunk AI Assistant with + New chat](/images/image-820.png)

Click on **+ New chat**.

Type the example prompt in the chat box, then paste the SRE's search on a new line after it.

**Example prompt:** Explain this SPL and point out anything that looks wrong:

![The SRE's search pasted in the chat box](/images/image-821.png)

Press **Enter** to send it.

![The assistant's explanation of the SRE's search](/images/image-822.png)

The explanation tells you what the SRE was trying to do before it says what is wrong, so the fix keeps the intent.

What this SPL is trying to do — The goal of the search, in one paragraph.

Step-by-step breakdown — Each part of the search and what it is meant to do.

Scroll down to **Things that look wrong**.

![The list of problems the assistant found](/images/image-823.png)

The assistant finds the problems you would otherwise learn by trial and error.

Things that look wrong — The table command does not support by and does not count, the fillnull and lookup field lists use commas, the count field is defined twice, and AWS sourcetypes in the _internal index are unusual. Each comes with what the SRE probably meant.

### Lab 1.4 You Have Been Caught Using AI

After being praised for your work, you tell your manager it was thanks to AI. Instead of being annoyed, they are impressed, and they want the rest of the team to learn from how you did it.

#### 1.4.1 Review Your Chat History

![The chat history in the left panel](/images/image-823.png)

Click on your first chat, at the bottom of the chat history.

![The first chat, reopened](/images/image-824.png)

Your chat history is a record of how you reached each answer, not just the answers themselves.

Prompts — Notice how the questions are structured: start broad (is there any email data?), narrow down (Gmail senders, then recipients, then volume over time), and finish with a summary.

Click on **Search** in the app bar.

#### 1.4.2 Search the AI Assistant's Audit Log

![The audit log search in the search bar](/images/image-825.png)

Paste the search in the search bar and press **Enter**.

```text
index=_audit sourcetype=splunk_ai_assistant_chat_log earliest=-24h
```

![The AI Assistant's chat log events](/images/image-826.png)

The audit log is how a platform team sees how AI is being used across Splunk, by whom and with what answers.

Events — One event per answer the assistant gave, with its full text in content.

Fields — chat_id ties answers to a chat, user names who asked, and role is assistant. The log records the assistant's answers; your own prompts are in your chat history.

{{% notice note %}}
On the workshop stacks you can run this search yourself, and you see the answers given to everyone on your stack. In most environments only Splunk administrators can search the _audit index.
{{% /notice %}}

## Summary

In this lab, you used the Splunk AI Assistant to:

- **Investigate** a burst of email from a Gmail sender, from "is there any email data?" to a day-by-day chart and a short report, without writing SPL.
- **Explain and document** a detection rule, find its origin in Splunk Security Content and learn what macros are.
- **Find what is wrong** with a failing search, with the intent kept and each problem explained.
- **Review AI usage**, in your chat history and in Splunk's audit log.

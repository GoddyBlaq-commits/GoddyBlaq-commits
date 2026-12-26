# God'slove Tingwey Fon

**Goddy Blaq** · [@GoddyBlaq-commits](https://github.com/GoddyBlaq-commits) · Aspiring cybersecurity analyst · Python, log analysis and incident response

I enjoy tracing suspicious activity from the first log entry to a decision about what to escalate. I’m looking for a junior security analyst role where I can investigate alerts and automate routine checks with Python.

## Featured project · SentinelLog

I built a browser-based dashboard with AI assistance to practice triaging login events. It reads CSV and TXT files locally, flags repeated failures and unusual hours, and exports filtered findings for review.

![SentinelLog showing login activity and alerts by severity for simulated data](assets/dashboard.png)

[View SentinelLog](projects/SentinelLog.html) · [Read the investigation notes](projects/triage.md)

**Try it yourself.** Download the HTML file, open it in a browser and select **Explore sample data**. Choose **High** and look for the guest account. The third failed attempt triggers the alert.

## Security labs

| Project | What I investigated | Tools and techniques |
| --- | --- | --- |
| [DNS incident report](projects/dns-investigation.md) | Why did a website fail to load? I traced three unanswered DNS queries and identified what to check on the resolver. | tcpdump, DNS, UDP, ICMP |
| [Python allow-list update](projects/allow-list.md) | How can I remove revoked addresses while preserving approved entries? | Python, file handling, lists |
| [Botium Toys audit](projects/security-audit.md) | Which gaps put customer and payment data at risk? I prioritized access controls and recovery testing. | Risk assessment, least privilege, compliance |

These labs use simulated scenarios from my Google Cybersecurity Certificate coursework.

## What I’m working on next

I’m interested in improving alert quality. My next experiment is to compare repeated login failures from one account with failures spread across several accounts and document when each pattern merits escalation.


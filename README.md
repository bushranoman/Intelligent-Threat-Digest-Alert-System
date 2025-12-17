# Intelligent-Threat-Digest-Alert-System
Think of it as a smart, automated security guard. Every morning, it reads the latest "bad guy" lists (from AlienVault OTX, Abuse.ch, etc.), checks if any of those bad guys are targeting your house (your IPs, domains, etc.), and immediately calls you if there's trouble or leaves a summary report on your desk.
How to Build It (The Short Version)
Follow these phases for the n8n project:
1.	⏰ The Trigger (Start Daily): Add a Schedule Trigger node. Set it to run every day (e.g., at 8:00 AM).
2.	🌐 The Data Fetchers (Gather Intel): Create three separate HTTP Request nodes connected to the trigger:
o	AlienVault OTX: GET https://otx.alienvault.com/api/v1/pulses/subscribed. You'll need a free API key (add as X-OTX-API-KEY header).
o	Abuse.ch Malware IPs: GET https://feodotracker.abuse.ch/downloads/ipblocklist.json.
o	Phishing Army Domains: GET https://phishing.army/download/phishing_army_blocklist.txt.
3.	🧠 The "Brain" (Your Asset List & Check):
o	Asset List: Use a Code node to create a simple list of your company's important IPs, domains, and file hashes. This is your "watch list."
o	Merge & Compare: Use another Code node connected to all three HTTP nodes. Here, write logic to:
1.	Extract just the IPs/domains/hashes from the threat feeds.
2.	Check each one against your Asset List.
3.	Tag matches as STATUS: "CRITICAL" and non-matches as STATUS: "INFORMATIONAL".
4.	⚡ The Triage & Alert (Take Action):
o	Add an IF node after the comparison. Split items based on STATUS.
o	Connect the CRITICAL branch to a Slack or Email node for instant alerts.
o	Connect the INFORMATIONAL branch to another node to compile and send a Daily Digest Email with a summary.
Final Tip: The "Code" nodes are where the magic happens, but the logic is simple: "Is this bad thing on my important list?" Test each step as you build it.
Cost Estimation:
The cost depends entirely on how you choose to host and run n8n. Here are the two main paths:
Option 1: Using n8n's Cloud Service (Easiest)
When we use n8n's servers, pricing is based on monthly "workflow executions." Each time the daily workflow runs, it consumes several executions (one for each node that processes data).
•	Relevant Plan: The Starter Plan at $20/month (approx. pkr 5560/month).
•	Will it be enough? This plan includes 2,500 executions. A single run of the Threat Intel workflow uses 5-7 executions. Running it daily (~30 days/month) would use 150-210 executions, well within the limit.
•	Monthly Estimate: $20 (pkr 5560).
Option 2: Self-Hosting n8n (Most Flexible)
While installing the free n8n software on your own server (VPS). This has no software cost but requires you to pay for the server infrastructure.
•	Relevant Infrastructure: A basic Virtual Private Server (VPS). Providers like Hottinger offer plans specifically for n8n.
•	Monthly Server Cost: Starts from ~$5/month (approx. PKR 1399/month) for a capable VPS.
•	Other Potential Costs:
o	Domain Name: Optional, ~$10/year.
o	Your Time: You are responsible for updates, security, and backups.
•	Monthly Estimate: $5 - $15 (≈1399-5560) for the server.
•	One-Time Cost: Your setup time. Some hosts offer one-click installs.
💡 Recommendation & Final Advice
•	For Testing & Getting Started: Try the n8n Cloud Starter Plan ($20/month). It's hassle-free, and you can monitor your execution usage in the dashboard. If your team grows or you add many more workflows, you can re-evaluate later.
•	For Full Control & Scaling: If you have some technical comfort, self-hosting on a $5/month VPS is the most cost-effective long-term solution and offers unlimited runs.
•	Important: These costs do not include the API keys for services like Slack or Telegram that you use for notifications, though those often have generous free tiers for this level of use.

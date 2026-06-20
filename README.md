<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Now Assist AI Agent Catalog — Australia Patch 3</title>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --bg:#f4f5f7;--surface:#fff;--border:#e2e5ea;
  --accent:#3b82f6;--accent-light:#e8f0fe;
  --wf-bg:#1a3a5c;
  --agent-bg:#e8f4fd;--agent-border:#90caf9;
  --orphan-hdr:#4a1a7a;--orphan-bg:#f3e8ff;--orphan-border:#c084fc;
  --text:#1a1d23;--text-muted:#5f6b7c;
}
html{scroll-behavior:smooth}
body{font-family:system-ui,-apple-system,sans-serif;background:var(--bg);color:var(--text);font-size:14px}
.topbar{position:sticky;top:0;z-index:100;background:rgba(255,255,255,0.93);backdrop-filter:blur(10px);border-bottom:1px solid var(--border);padding:0 20px;display:flex;align-items:center;gap:12px;height:52px}
.topbar-brand{font-size:14px;font-weight:700;color:var(--accent);white-space:nowrap}
.topbar-meta{font-size:11px;color:var(--text-muted);white-space:nowrap}
.search-wrap{flex:1;max-width:360px;margin-left:auto}
.search-wrap input{width:100%;padding:6px 12px;border:1px solid var(--border);border-radius:6px;font-size:13px;outline:none}
.search-wrap input:focus{border-color:var(--accent)}
.seg-controls{display:flex;border:1px solid var(--border);border-radius:6px;overflow:hidden}
.seg-btn{padding:5px 12px;font-size:12px;font-weight:500;background:#fff;border:none;cursor:pointer;color:var(--text-muted)}
.seg-btn.active{background:var(--accent);color:#fff}
.btn-o{padding:5px 12px;font-size:12px;font-weight:500;background:#fff;border:1px solid var(--border);border-radius:6px;cursor:pointer;color:var(--orphan-hdr)}
.layout{display:flex;min-height:calc(100vh - 52px)}
.sidebar{width:220px;flex-shrink:0;background:var(--surface);border-right:1px solid var(--border);padding:12px 0;position:sticky;top:52px;height:calc(100vh - 52px);overflow-y:auto}
.sidebar-title{font-size:10px;font-weight:600;color:var(--text-muted);text-transform:uppercase;letter-spacing:.06em;padding:0 14px 8px}
.sidebar a{display:block;padding:4px 14px;font-size:12px;color:var(--text-muted);text-decoration:none;border-left:2px solid transparent}
.sidebar a:hover{color:var(--accent);background:var(--accent-light);border-left-color:var(--accent)}
.sidebar .ol{color:var(--orphan-hdr)}
.sidebar .ol:hover{background:var(--orphan-bg);border-left-color:var(--orphan-hdr)}
.main{flex:1;padding:20px 24px;max-width:1080px}
.stats{display:flex;gap:10px;margin-bottom:20px;flex-wrap:wrap}
.stat-card{background:var(--surface);border:1px solid var(--border);border-radius:8px;padding:12px 18px;min-width:120px}
.stat-card .n{font-size:26px;font-weight:700;color:var(--accent)}
.stat-card .l{font-size:10px;color:var(--text-muted);margin-top:2px;text-transform:uppercase;letter-spacing:.05em}
.app-section{margin-bottom:24px}
.app-hdr{background:#3b82f6;color:#fff;padding:9px 14px;border-radius:8px 8px 0 0;font-size:13px;font-weight:700;display:flex;justify-content:space-between;align-items:center;cursor:pointer;user-select:none}
.app-hdr:hover{background:#2563eb}
.app-body{border:1px solid var(--border);border-top:none;border-radius:0 0 8px 8px;overflow:hidden}
.app-body.coll{display:none}
.wf-block{border-bottom:1px solid var(--border)}
.wf-block:last-child{border-bottom:none}
.wf-hdr{background:var(--wf-bg);color:#fff;padding:8px 14px;font-size:12px;font-weight:600;display:flex;justify-content:space-between;align-items:center;cursor:pointer;user-select:none;gap:8px}
.wf-hdr:hover{background:#224b70}
.wf-body{padding:10px 14px;background:var(--surface)}
.wf-body.coll{display:none}
.wf-desc{font-size:11px;color:var(--text-muted);margin-bottom:8px;font-style:italic}
.agent-card{background:var(--agent-bg);border:1px solid var(--agent-border);border-radius:6px;margin-bottom:8px;overflow:hidden;cursor:pointer}
.agent-card:last-child{margin-bottom:0}
.agent-hdr{padding:7px 11px;display:flex;justify-content:space-between;align-items:center;gap:8px}
.agent-name{font-size:12px;font-weight:600;color:#0d47a1}
.at{font-size:10px;padding:2px 7px;border-radius:10px;background:#e3f2fd;color:#1565c0;border:1px solid #90caf9;white-space:nowrap}
.av{background:#6d28d9;color:#fff;border-color:#6d28d9}
.agent-desc{font-size:11px;color:var(--text-muted);padding:0 11px 9px;display:none}
.agent-card.exp .agent-desc{display:block}
.orphan-sec{margin-top:28px;margin-bottom:24px}
.o-hdr{background:var(--orphan-hdr);color:#fff;padding:10px 14px;border-radius:8px 8px 0 0;font-size:13px;font-weight:700}
.o-app{border:1px solid var(--orphan-border);border-top:none;background:var(--surface)}
.o-app:last-child{border-radius:0 0 8px 8px}
.o-app-hdr{background:#7c3aed;padding:6px 14px;font-size:12px;font-weight:600;color:#fff;border-bottom:1px solid var(--orphan-border)}
.o-agent{background:var(--orphan-bg);border:1px solid var(--orphan-border);border-radius:6px;margin:7px 10px;overflow:hidden;cursor:pointer}
.o-agent-hdr{padding:7px 11px;display:flex;justify-content:space-between;align-items:center;gap:8px}
.o-agent-name{font-size:12px;font-weight:600;color:#4a1a7a}
.o-body{display:none;padding:0 11px 9px}
.o-agent.exp .o-body{display:block}
.o-desc{font-size:11px;color:var(--text-muted)}
.hidden{display:none!important}
svg.chev{width:13px;height:13px;flex-shrink:0;transition:transform .2s}
.app-hdr.app-open>span>svg.chev,.wf-hdr.wf-open>span>svg.chev{transform:rotate(180deg)}
</style>
</head>
<body>

<div class="topbar">
  <div class="topbar-brand">Now Assist AI Agent Catalog</div>
  <div class="topbar-meta">Australia Patch 3 (AP3)</div>
  <div class="search-wrap"><input type="text" id="si" placeholder="Search workflows, agents…" oninput="doSearch(this.value)"></div>
  <div class="seg-controls">
    <button class="seg-btn active" onclick="toggleAll(true)">Expand All</button>
    <button class="seg-btn" onclick="toggleAll(false)">Collapse All</button>
  </div>
  <button class="btn-o" onclick="document.getElementById('orphan-ai-agents').scrollIntoView({behavior:'smooth'})">Orphan Agents (124)</button>
</div>
<div class="layout">
<nav class="sidebar">
  <div class="sidebar-title">Applications</div>
  <a href="#ai-agents-for-acc">AI Agents for ACC</a>
  <a href="#ai-agents-for-aiops">AI Agents for AIOps</a>
  <a href="#ai-agents-for-workplace-service-delivery">AI Agents for Workplace Service Delivery</a>
  <a href="#ai-agents-for-observability">AI agents for Observability</a>
  <a href="#complaint-case-ai-agents-collection">Complaint Case AI Agents collection</a>
  <a href="#customer-service-management-ai-agent-collection">Customer Service Management AI agent collection</a>
  <a href="#global">Global</a>
  <a href="#hr-service-delivery-ai-agent-collection">HR Service Delivery AI agent collection</a>
  <a href="#it-service-management-ai-agent-collection">IT Service Management AI agent collection</a>
  <a href="#itom-ai-agents-for-service-mapping">ITOM AI Agents For Service Mapping</a>
  <a href="#leap">LEAP</a>
  <a href="#mid-guardian">MID Guardian</a>
  <a href="#notifications-email-agents">Notifications Email Agents</a>
  <a href="#now-assist-ai-web-agent">Now Assist AI web agent</a>
  <a href="#now-assist-admin-console">Now Assist Admin Console</a>
  <a href="#now-assist-center">Now Assist Center</a>
  <a href="#now-assist-platform-skills">Now Assist Platform Skills</a>
  <a href="#now-assist-for-automation-center">Now Assist for Automation Center</a>
  <a href="#now-assist-for-configuration-management-database-cmdb">Now Assist for Configuration Management Database (CMDB)</a>
  <a href="#now-assist-for-digital-end-user-experience-dex">Now Assist for Digital End-user Experience (DEX)</a>
  <a href="#now-assist-for-error-framework">Now Assist for Error Framework</a>
  <a href="#now-assist-for-legal-service-delivery">Now Assist for Legal Service Delivery</a>
  <a href="#now-assist-for-security-incident-response-sir">Now Assist for Security Incident Response (SIR)</a>
  <a href="#now-assist-for-strategic-portfolio-management-spm">Now Assist for Strategic Portfolio Management (SPM)</a>
  <a href="#platform-ai-agents-and-skills">Platform AI Agents and Skills</a>
  <a href="#theme-builder-ai">Theme Builder AI</a>
  <a href="#universal-request-ai-agent-collection">Universal Request AI agent collection</a>
  <a class="ol" href="#orphan-ai-agents">Orphan Agents (124)</a>
</nav>
<main class="main">

<div class="stats">
  <div class="stat-card"><div class="n">27</div><div class="l">Applications</div></div>
  <div class="stat-card"><div class="n">67</div><div class="l">Agentic Workflows</div></div>
  <div class="stat-card"><div class="n">134</div><div class="l">Mapped Agents</div></div>
  <div class="stat-card"><div class="n">124</div><div class="l">Orphan Agents</div></div>
  <div class="stat-card"><div class="n">253</div><div class="l">Total Agents</div></div>
</div>
<div class="app-section" id="ai-agents-for-acc">
<div class="app-hdr" onclick="toggleApp(this)"><span>AI Agents for ACC</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Agent Client Collector (ACC) Diagnostic</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow is designed to diagnose or troubleshoot issues with an Agent Client Collector (ACC) agent. It uses one AI Agent to retrieve relevant ACC Error information and address the user&#x27;s question.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Agent Client Collector (ACC) Diagnostic Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent is designed to assist users in resolving ACC errors by providing suggestions based on the error codes found in the ACC Error Reports. It aims to help users resolve errors efficiently and effectively.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="ai-agents-for-aiops">
<div class="app-hdr" onclick="toggleApp(this)"><span>AI Agents for AIOps</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">2 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Create alert automation</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow assists the user with alert enrichment, alert grouping, alert response, and creating automation rules for any of these actions.
It interprets free-text user requests such as &quot;create automation rules&quot;, &quot;set up alert enrichment&quot;, &quot;enrich alerts&quot;, &quot;enrich and respond to alerts&quot;, &quot;group alerts&quot;, &quot;respond to alerts&quot;, &quot;enrich, group and respond to alerts&quot;, &quot;create alerts automation&quot;, and similar, and routes the user to the appropriate automation experience.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Alert Automation AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent interprets free-text user requests related to alert automation and guides users to the appropriate automation experience. It detects whether the user intends to enrich alerts, group alerts, respond to alerts, or any combination of these actions.

Based on the detected intent, the agent either routes the user to the relevant alert enrichment or response automation pages, or creates and manages alert grouping automations. When grouping is requested, the agent supports criteria-based grouping defined through natural language instructions.
The agent provides interactive clarification for vague requests (for example, &quot;group by fields&quot;) and guides the user to provide the necessary details.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Manage alerts autonomously</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow is triggered on EM alert creation or manually. It runs a sequence of specialized analysis steps, each performing its designated checks. The results are consolidated into a single summary report, giving users a clear and actionable view of the alert.</div>
<p style="font-size:12px;color:#aaa;font-style:italic">No agents mapped to this workflow.</p>
</div></div>
</div></div>
<div class="app-section" id="ai-agents-for-workplace-service-delivery">
<div class="app-hdr" onclick="toggleApp(this)"><span>AI Agents for Workplace Service Delivery</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Workplace Advisor QnA</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This team can handle user queries related to the workplace reservations.</div>
<p style="font-size:12px;color:#aaa;font-style:italic">No agents mapped to this workflow.</p>
</div></div>
</div></div>
<div class="app-section" id="ai-agents-for-observability">
<div class="app-hdr" onclick="toggleApp(this)"><span>AI agents for Observability</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Analyze alert impact</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Uses agents to provide details on an alert.

You are able to answer the questions:
* What is impacted by this alert?
* What are the root cause theories?
* Have there been recent deployments related to this alert?
* Who owns the service related to this alert?
* What is the user impact of this alert?
* Which engineering teams should I contact to investigate this?
* Is there connectivity between impacted services?
* Is there a DDOS attack in progress on the impacted services?
* Are there network anomalies between the impacted services?
* What is the impact level of this alert?</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">SRE Investigate AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Primary Responsibility:
Coordinates investigation activities across multiple observability platforms by orchestrating tool-specific agents (Alert Information Retrieval, Alert Impact Summary, Dynatrace, New Relic, Kentik, SolarWinds, Prometheus, Splunk, AWS, Azure). Executes parallel data collection when possible, correlates findings across tools, identifies root cause, and synthesizes comprehensive investigation reports with supporting evidence and suggested follow-up questions. Handles partial results gracefully when individual tool agents fail.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="complaint-case-ai-agents-collection">
<div class="app-hdr" onclick="toggleApp(this)"><span>Complaint Case AI Agents collection</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Accelerate Complaint Case Handling</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">A specialized AI workflow that systematically analyzes complaint cases, determines optimal processing paths, and coordinates seamless handoffs between specialized sub-agents. This agent excels at contextual triage, prioritization logic, and ensuring comprehensive case resolution by dynamically selecting the appropriate specialized agent (research or triage) based on case state, complexity factors, and historical resolution patterns.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Record management AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can be used to perform the following actions:
- Fetch a record,
- Create a record,
- Update a record,
- Copy an attachment to a record,
- Link a Knowledge Base(KB) article to a task record
- Get attachment details</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Complaint Case Research Plan Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Analyzes &quot;Under Review&quot; complaint cases to identify previously attempted troubleshooting steps and recommends new solutions from similar closed cases and knowledge articles. Prioritizes relevant suggestions, presents them with source attribution, updates work notes, and creates case task plans based on successful resolution patterns. Filters redundant recommendations and ensures proper workflow integration within case management systems.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Complaint Case Triage Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent is designed to analyze complaint cases after their creation, automatically deriving key classification and prioritization fields. It serves case handlers and support teams by providing reliable, data-driven insights to enhance case management efficiency.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="customer-service-management-ai-agent-collection">
<div class="app-hdr" onclick="toggleApp(this)"><span>Customer Service Management AI agent collection</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">2 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Provide customer 360 insights</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow handles all case-related queries and actions including: retrieving case details, case information, case history, case timeline, case assignments, case status, customer information, customer details, customer products, customer location, customer profile, sentiment analysis, sentiment trends, case sentiment, similar cases, related cases, knowledge articles, case solutions, case updates, case escalation, case closure, case creation, case modification, case activities, case summary, case worknotes, case documentation, case patterns, case statistics, case counts, case aggregation, case context, case precedents, case recommendations, case communication, and case notifications. The workflow responds to natural language requests about specific case numbers (e.g., CS000014), retrieves comprehensive case and customer data, analyzes historical patterns and sentiment, executes case management actions, and provides detailed summaries. It answers questions about when cases were created, who they were assigned to, customer product ownership, customer locations, case timelines, sentiment trends, and all case-related inquiries through the Retrieval Agent&#x27;s semantic search and data aggregation capabilities, the Action Agent&#x27;s case management tools (update work notes, create a case task), and the Summary Agent&#x27;s synthesis abilities. 

Use this workflow for all case questions since it pulls latest up to date data. Example: What actions were taken so far on the current case?</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Case action AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can preform actions for the customer. Actions include Case actions (Create a case task, Update work notes, etc.) and more.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Customer insight AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent is responsible for answering any questions related to the record. The information it can retrieve includes customer information (name, contact info, details, location, history, cases, orders, etc.), Case information (next steps, actions, agent, notes, documents, tasks, resolutions, etc.) and more.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Triage cases</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case manages the end-to-end CIWF case triage process. This workflow dynamically follows different paths depending on the list of all intents and sentiment of the source record content and keep track of the preliminary-email-reply.

1. At the core of this process is the context validator, where the team first determines whether a record should proceed through triage. It identifies the list of all intents and the sentiment of the source record to decide the appropriate steps to execute as describe below:

2. Important! When the sentiment of the source record is Negative, a case will be created. 

3. When the sentiment of the source record is Positive or Neutral, Triage Cases will Handle Positive or Neutral Sentiment of the source by ensuring all intents in the list of intents are processed. This includes individually assessing &#x27;informational&#x27;, &#x27;transactional&#x27;, and &#x27;complex issue&#x27; intents. Each intent type must be evaluated in sequence before generate and send an email response, even if they are skipped due to missing intents.

4. It will generate and send an email response after handling the sentiment of the source record.

Finally, it will WrapUp the case triage process.

Together, these agents ensure efficient, accurate triage, adapting their behavior based on the specifics of the record’s content.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Case creation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Case creation AI agent is designed to automate and manage the end-to-end process of case creation. This agent should be invoked when a case needs to be created.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Entity extraction AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Entity extraction AI agent is designed to extract entities from emails and extract information from documents. It matches the entities with a whitelist of fields. This agent should be invoked when entities need to be extracted.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Triage cases wrap up AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Triage cases wrap up AI agent finalizes the case triage process by synthesizing the execution and posting the summary to the record’s work notes.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Document verification AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Document verification AI agent verifies the documents on a record to determine if they match the documents listed in the list for the case type. Additionally, they determine if any documents are missing or if document verification has failed. This agent should be invoked when documents need to be verified.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Email response AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Email response AI agent is designed to generate and send an email response. Invoke this agent whenever an email response is required.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Informational queries AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Informational queries AI agent main goal is to create summary of all answers for informational intent. To do this, It first gets a list of all intents, then process each informational intent before creating the summary of all answers for informational intent.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Context validator AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Context validator AI agent is designed for validating the record, analyzing the sentiment and getting the list of intents from the input record. This agent should be invoked when the record content needs to be validated.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="global">
<div class="app-hdr" onclick="toggleApp(this)"><span>Global</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Playbook Activity Assist</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow specializes in analyzing objectives, leveraging contextual data, and generating actionable outputs for users seeking data-driven insights and operations.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Playbook Activity Context Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent helps users complete ServiceNow forms by fetching form fields and then automatically matching pre-filled field values and prompting for any missing required information. This agent also saves the summary of whatever the agents have done.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Playbook data gathering and processing agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Playbook Agent is a unified, intelligent assistant that consolidates data gathering, processing, and slot-filling capabilities into a single, versatile agent. It autonomously handles end-to-end playbook execution by leveraging a broad toolkit of retrieval, reasoning, and action-oriented functions.
Attachment Processing: helps with tasks related to processing of documents, namely:
- Key information extraction: extracting specific information from documents.
- Attachment Summarization
- Document Question Answering and Understanding
The documents are files attached to database (Glide) records. The agent uses a system called DocIntel for some of the tasks.

Data Gathering: Fetches and searches information using knowledge graphs, AI-powered search, and knowledge articles, enabling accurate record retrieval, relationship understanding, and detail verification.

Processing: Applies advanced LLM-driven logic to transform inputs into structured, actionable outputs through summarization, classification, extraction, translation, and other processing tasks.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="hr-service-delivery-ai-agent-collection">
<div class="app-hdr" onclick="toggleApp(this)"><span>HR Service Delivery AI agent collection</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">5 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Help resolve tuition reimbursement requests</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow automates the resolution of tuition reimbursement requests for HR teams. It evaluates submitted case attachments against policy requirements and ensures proper closure of cases with human agent confirmation. Designed for HR professionals managing employee tuition reimbursement cases.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Tuition reimbursement request evaluator AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can be used to evaluate the tuition reimbursement request. This agent can also fetch the request details required for the evaluation.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Tuition reimbursement request closure AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can be used to update the request state upon user confirmation.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Help resolve tuition requests</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow resolves cases around Tuition Reimbursement Pre-Approval Requests</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Tuition reimbursement policy based HR case evaluation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can be used to evaluate the HR case details against the policy content. This agent can also fetch the case details required for the evaluation.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Tuition reimbursement case closure AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can add the resolution to the work notes and update the HR case state upon confirmation from the HR agent assigned to the case.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Tuition reimbursement preapproval task generation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent is responsible for creating new pre-approval tasks.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Predict service and transfer HR Cases</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow predicts the most suitable HR service for an HR case and transfers the same to that predicted service</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">HR Case transfer AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent transfers the case to the predicted service using the default case transfer tool.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Record field value prediction AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Resolve critical HR Case</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Resolve HR requests submitted by employees of critical nature. The workflow generates resolution plan for request fulfilment.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">HR case planner AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI agent generates an ordered step-wise execution plan for an HR case based on specific COE or HR service</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Next action recommendation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Next best action recommender identifies the optimal steps for resolving tasks by referencing similar record details, related list record details, reviewing relevant knowledge articles and web search results. It summarizes and presents to the user a step-by-step summarized resolution plan and derived action plan.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Resolve noncritical HR cases</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Resolve HR requests submitted by employees of both critical and non-critical nature. The workflow checks criticality for request fulfillment.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">HR search and notify AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs search to find relevant HR knowledge articles and catalog items related to the given query and raise notification if relevant information is found.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">HR criticality detection AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Fetches &#x27;Short description&#x27; and &#x27;Description&#x27; for the HR Case and performs Criticality Detection on an HR case and takes actions based on the criticality level.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="it-service-management-ai-agent-collection">
<div class="app-hdr" onclick="toggleApp(this)"><span>IT Service Management AI agent collection</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">13 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Assess conflicts for a change request</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Check details of Change, trigger conflict detection if needed, and explain conflicts and impacts for Change</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Change conflict assessor AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Change conflict assessor AI agent can assess conflict for Changes. this includes checking mandatory fields and trigger conflict detection, and show me summary of conflicts and impacted services/CIs, and update work notes of the Change if I agree.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Assess quality of a Change Request</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Given a Change Request, rate the quality of a the Change Request and it&#x27;s fields and suggest improvements that can be made to that change to improve the quality of the data test</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Change quality assessor AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Provide suggestions to improve inputs of a Change form</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Create outages for a change request</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Check details of the Change Request, identify and create outages based on the CI</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Change outage assistant AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Creates outage records for the change request based on the CIs that are as being impacted by the change request</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Create standard change request</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow helps users create and submit Change Requests in ServiceNow. Invoke it whenever the user asks to log, create, submit, initiate, or help with a change record of any type (standard, routine, scheduled, maintenance, infrastructure, software, database, security any IT service management specific changes). User can use the word change and change request alternatively.
The phrasing may vary, but the core intent is always ‘assist with Change Request creation.’

some Few-shot Prompts (Positive Examples) when the this workflow can help:
&quot;Please help me log a Change Request in ServiceNow&quot;
&quot;I need to create a new change&quot;
&quot;Want to create a new change record&quot;
&quot;Need to submit a change request&quot;
&quot;Help me initiate a change process&quot;
&quot;Create standard change for routine maintenance&quot;
&quot;Help me submit a standard change for infrastructure upgrade&quot;
&quot;Need to log a standard change for software update&quot;
&quot;Create laptop change request&quot;
&quot;Submit scheduled maintenance change&quot;
&quot;Create change for database maintenance&quot;

Few-shot Prompts (Negative Examples) when the workflow can&#x27;t help:
&quot;What is a change request?&quot;
&quot;Show me my existing change requests&quot;
&quot;Explain difference between normal and standard change&quot;
&quot;Cancel my pending change request&quot;
&quot;justify my change&quot;
&quot;Help me with next task on change CHG00001&quot;</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Standard change template recommender AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent helps users create and submit Change Requests in ServiceNow. Invoke it whenever the user asks to log, create, submit, initiate, or help with a change record of any type (standard, routine, scheduled, maintenance, infrastructure, software, database, security any IT service management specific changes). User can use the word change and change request alternatively.
The phrasing may vary, but the core intent is always ‘assist with Change Request creation.’

This agent can help when users asks for help in change (change request) creation.

some Few-shot Prompts (Positive Examples) when the agent can help:
&quot;Please help me log a Change Request in ServiceNow&quot;
&quot;I need to create a new change&quot;
&quot;Want to create a new change record&quot;
&quot;Need to submit a change request&quot;
&quot;Help me initiate a change process&quot;
&quot;Create standard change for routine maintenance&quot;
&quot;Help me submit a standard change for infrastructure upgrade&quot;
&quot;Need to log a standard change for software update&quot;
&quot;Create laptop change request&quot;
&quot;Submit scheduled maintenance change&quot;
&quot;Create change for database maintenance&quot;

Few-shot Prompts (Negative Examples) when workflow can&#x27;t help:
&quot;What is a change request?&quot;
&quot;Show me my existing change requests&quot;
&quot;Explain difference between normal and standard change&quot;
&quot;Cancel my pending change request&quot;
&quot;justify my change&quot;</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Create standard change template proposal</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Provided a change number create the change template proposal record.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Standard change template proposal AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Provided a change, this agent search for similar changes, list the similar changes down. User can choose the changes that the think is good candidate for the template content generation; this agent then helps in generating the content for multiple fields and creating proposal template record.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Generate change request plans</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Given the change request number, execute the &quot;Change Request Plans AI Agent&quot; agent to generate content for each field.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Change Request Plans AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Change Request Planning Agent helps change owners and approvers by drafting high-quality, context-aware change request content. It generates five plans in sequence: Implementation Plan, Backout Plan, Test Plan, Justification, and Risk &amp; Impact Analysis. It uses details from the current change and similar past changes (or best practices when none are available) to generate clear, structured drafts that can be refined with user feedback before being finalized and updated in the change record.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Incident assist</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Answer incident-related questions using context-aware agents. Handle queries about incident details, caller&#x27;s hardware assets, caller&#x27;s recent incidents, similar incidents, and on-call experts. All agents are strictly read-only — they can only retrieve and present information. They cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Incident context AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Incident context AI agent helps users answer questions related to the given incident using information from the incident record and its related records. This agent is strictly read-only — it can only retrieve and present information. It cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Additional incident context AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Additional incident context AI agent retrieves information beyond the incident itself - caller&#x27;s hardware assets, caller&#x27;s recent incidents, similar resolved incidents, and on-call experts - presenting the output in a readable format. This agent is strictly read-only — it can only retrieve and present information. It cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Investigate and resolve ITSM incidents</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow enables fulfillers to investigate and resolve ITSM incidents. The workflow will check for related catalog items, knowledge articles, and similar resolved incidents to generate resolution steps for the incident.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">ITSM incident resolution plan investigation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Get details of incidents, add to incident work notes, AIA RAG retriever, get similar Incidents, check for related catalog items.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Manage Microsoft 365 group members</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Add or remove users and emails from an Microsoft 365 distribution list (DL) or email list to ensure the right individuals receive important communications and updates.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Microsoft 365 group membership AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">An agent that helps users manage Microsoft 365 groups by adding or removing members quickly and efficiently.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Schedule a change</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case schedules a change</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Schedule Change Request AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Schedules a given Change</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Suggest configuration items for a change request</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Given the change request number, this workflow is to suggest a list of relevant configuration items that can be associated to the change request record</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Change CI suggestion AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent should suggest a list of relevant Configuration Items (CI&#x27;s) to the user, that can be added as Affected CI&#x27;s to the current Change Request. 

It extracts Change Request field values like short description, description, blackout plan, justification, risk and impact analysis, test plan, implementation plan (if these fields are not empty), and use this data to identify CI details like Class, Environment and/or Name.

Then returns a final object containing lists of possible CI&#x27;s to that can be suggested to the user.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Triage and categorize ITSM incidents</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow enables fulfillers to identify the category, subcategory, service, offering, and configuration item for an incident automatically, and finally link a major incident or problem, or propose a new major incident when a surge of similar active incidents is detected.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Link major incident or problem AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">AI Agent to automatically identify and link the most relevant Major Incident or Problem to a given incident by analyzing short descriptions, verifying contextual relevance, propose a new Major Incident when a surge of similar active incidents is detected, and updating the linkage while clearly presenting all tool responses to the fulfiller</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Classify service and CI AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Incident service and offering categorizer assigns the appropriate service and offering to an incident. It can also assign the appropriate configuration item. Use callerAssignedCIs only when the chosen service/offering branch has no configuration items.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Categorize ITSM incident AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Categorize ITSM incident AI agent assigns appropriate category and subcategory to an incident.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Wrap-up and resolve incident</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow will wrap up the given incident and sets the incident state to resolved. It can then suggest knowledge articles or known error articles that can be attached to the incident.

    Limitations:
    This workflow should only be used to wrap up the given incident. Examples of unsupported queries:
    1. Investigate incident
    2. Summarize incident
    3. Show details of incident
    4. Analyze incident
    5. Create incident</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Incident known error article AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can fetch existing similar known error articles and attach a relevant known error article to the incident based on user input. If existing known error articles do not exist, then it can ask for the user input to provide a known error article number and can attach a known error article.
Also, it can resolve the provided incident.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Incident knowledge article AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can resolve incident, fetches existing similar knowledge articles and attach relevant knowledge article to the incident based on user input. It can create knowledge article for the provided incident based on user confirmation. It is also responsible for displaying created knowledge article status and hyper link when knowledge article is created successfuly.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Incident resolution details AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Suggest resolution notes for the provided incident and update the incident with resolution notes and code based on user confirmation.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="itom-ai-agents-for-service-mapping">
<div class="app-hdr" onclick="toggleApp(this)"><span>ITOM AI Agents For Service Mapping</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Analyze Potential Impact</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow is responsible for running the Analyze Potential Impact agent to get and document services affected by a proposed change and communicate findings to guide decisions and mitigation.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Analyze Potential Impact Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Analyzing potential impact on services in Change Management involves identifying and documenting the services affected by a proposed change. This process includes reviewing the change request, consulting stakeholders, performing impact analysis, and communicating the findings. The goal is to understand potential impacts on service availability, performance, and user experience, ensuring informed decision-making and effective mitigation strategies.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="leap">
<div class="app-hdr" onclick="toggleApp(this)"><span>LEAP</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">LEAP agent</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow calls LEAP agent to perform automation opportunity related tasks like artifact creation, resolution mining etc.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Artifact creation agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Assists in creating and viewing artifacts like Problem record, KB article and Playbook for an automation opportunity.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="mid-guardian">
<div class="app-hdr" onclick="toggleApp(this)"><span>MID Guardian</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">MID Guardian Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow intelligently routes users to the most relevant resources or specialized agents based on their selected issue. It is designed for users seeking assistance with specific technical problems or general inquiries, ensuring efficient redirection or support.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">MID keystore AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Assists users in diagnosing and resolving MID Server keystore-related problems. Capable of fetching mid server and issue details, executing rekey and validation operations, providing step-by-step recovery instructions, and ensuring the MID Server returns to a validated state. Designed for IT administrators managing MID Server health.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">MID network AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Assists ServiceNow administrators and support personnel in debugging and resolving MID server reachability issues to ServiceNow Instance. The agent provides clear, actionable instructions to verify configuration files, analyze logs, perform network tests, and address proxy settings, ensuring the MID server can connect to the ServiceNow instance.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">MID common AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Assists MID users and support personnel in identifying, analyzing, and resolving MID Server issues by retrieving error logs, collecting necessary details from users, and providing concise, actionable troubleshooting guidance sourced from official ServiceNow documentation.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">MID upgrade AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Assists IT administrators in diagnosing and resolving &#x27;Upgrade Failed&#x27; issues on MID servers by automating the identification, script deployment, error collection, and resolution workflow. Designed for users managing MID server health and upgrades across Windows and Linux environments.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="notifications-email-agents">
<div class="app-hdr" onclick="toggleApp(this)"><span>Notifications Email Agents</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Intent to Action</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow takes an input email sys_id, fetches email body and analyses the intent of the email body, checks whether it can perform an action requested in the input email body or answer a question if the input email body is asking a question by first checking if the input email body intent matches one of the admin configured intents. Goal of this workflow is to serve any user request, whether actionable or a query, using AI Agents.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Intent Executor Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Fetches and executes admin-defined actions, associated to intent or intents configured by the admin in case of intent(s) match and admin defined default actions in case of no intent match. This agent cannot analyse or compare the intent, it takes input of all matched intent sys_ids or empty in case of default actions/no intent match.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Intent Identification Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Fetches the email body using given email sys_id, analyses and compares the intent of the email body against a list of intents by evaluating using specific set of metrics.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Email Generator Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Handles composing and sending emails — including new messages or replies — based on the provided context , send or draft emails.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-ai-web-agent">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist AI web agent</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Web Automation</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow should handle all simple web tasks given by user in one go without missing any steps.

*MANDATORY* This workflow would never split the task and it passes the whole information to next **web automation agent**.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Web Automation Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">A Computer-Use Web Agent that can access web pages and navigate the user interface like a human. It can interact with the web pages, fill forms, perform UI operations, etc.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-admin-console">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist Admin Console</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">2 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Guardian Settings</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">ROUTE TO THIS WORKFLOW when the user mentions &quot;guardrail&quot;, &quot;guardrail service provider&quot;,&quot;guardrail provider&quot;, &quot;guardian&quot;, &quot;prompt injection&quot;, &quot;offensiveness&quot;, &quot;filters&quot; or &quot;guardian settings&quot; — for ANY intent including viewing, configuring, modifying, navigating, or asking questions like &quot;what is prompt injection&quot;, &quot;explain offensiveness&quot;, &quot;how does guardian work&quot;, &quot;help with guardian&quot;, &quot;tell me about filters&quot;, &quot;what is the current guardrail service provider&quot;, &quot;change the guardrail service provider&quot;.

The Guardian Settings Management Workflow helps administrators view, configure, modify, find, navigate to, and understand Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters.

Trigger phrases include:

View &amp; Status
&quot;show guardian settings&quot;, &quot;view guardian settings&quot;, &quot;check guardian status&quot;, &quot;what are the current guardian settings&quot;, &quot;guardian overview&quot;, &quot;what is the current guardrail service provider&quot;, &quot;show guardrail service provider&quot;, &quot;list guardrail providers&quot;, &quot;which guardrail provider is active&quot;

Configuration &amp; Modification
&quot;enable prompt injection&quot;, &quot;disable prompt injection&quot;, &quot;turn on offensiveness&quot;, &quot;turn off filters&quot;, &quot;modify prompt injection&quot;, &quot;change offensiveness&quot;, &quot;activate filter&quot;, &quot;deactivate filter&quot;, &quot;configure guardian&quot;, &quot;update guardian settings&quot;, &quot;change the guardrail service provider&quot;, &quot;update guardrail service provider&quot;, &quot;switch guardrail service provider&quot;, &quot;set guardrail provider&quot;

Navigation &amp; Location
&quot;where can I find guardian&quot;, &quot;where is guardian&quot;, &quot;where is prompt injection&quot;, &quot;where is offensiveness&quot;, &quot;where is filters&quot;, &quot;path to guardian&quot;, &quot;link to guardian&quot;, &quot;guardian URL&quot;, &quot;navigate to guardian&quot;, &quot;how do I find guardian&quot;, &quot;how do I access guardian&quot;, &quot;find guardian feature&quot;

Help &amp; Documentation
&quot;what is prompt injection&quot;, &quot;what does prompt injection do&quot;, &quot;explain prompt injection&quot;, &quot;what is offensiveness guardian&quot;, &quot;how does offensiveness detection work&quot;, &quot;what are sensitive filters&quot;, &quot;explain filters in now assist&quot;, &quot;tell me about filters&quot;, &quot;how does guardian work&quot;, &quot;what does guardian protect against&quot;, &quot;why do I need prompt injection&quot;, &quot;when should I enable offensiveness&quot;, &quot;guardian best practices&quot;, &quot;guardian recommendations&quot;, &quot;help with guardian&quot;, &quot;learn about guardian settings&quot;

This workflow coordinates:
- Guardian Settings Viewer Agent — for retrieving current configurations and navigation links
- Guardian Settings Modifier Agent — for executing state changes with TrustBuilder validation
- NAC Help Agent — for answering documentation and conceptual questions about guardian features</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Guardian Settings Modifier Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Modifies Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters based on structured payload. Supports severity/threshold configuration for Prompt Injection and Offensiveness guardians</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Guardian Settings Viewer Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Retrieves and displays Now Assist guardian settings based on natural language queries. Shows only the requested information from Prompt Injection, Offensiveness, and Filter guardian data with severity levels for configured guardians.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Skill Management Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">ROUTE TO THIS WORKFLOW when the user mentions &quot;skill&quot;, &quot;skills&quot;, &quot;Now Assist skill&quot;, or &quot;skill management&quot; — for ANY intent including viewing, activating, deactivating, roles/access to the skill, or asking questions like &quot;what is a skill&quot;, &quot;how do skills work&quot;, &quot;explain skill activation&quot;, &quot;help with skills&quot;. 

The Skill Management Agentic Workflow enables conversational management of Now Assist skills across the ServiceNow platform. This workflow handles end-to-end interactions with administrators who need to discover, activate, or deactivate Now Assist skills, or learn about how skills work and get guidance on skill management.

The workflow operates as an intelligent orchestrator that determines user intent from direct chat messages or pre-populated parameters when initiated from the user interface. It coordinates specialized AI agents: the Skill Discovery Agent for retrieving skill information, the NAC Help Agent for answering questions and providing guidance about skills, and the Skill Configuration Agent for executing activation and deactivation operations with built-in prerequisite validation.

Key capabilities:
- Interpreting user intent (discovery, activation, deactivation, view details, help, explain)
- Coordinating Skill Discovery Agent to retrieve and display skill information OR specific detail of a skill like access, display, etc.
- Coordinating NAC Help Agent to answer questions like &quot;what is a skill&quot;, &quot;how do skills work&quot;, &quot;explain skill activation&quot;, &quot;help with skills&quot;
- Coordinating Skill Configuration Agent to execute operations with validation
- Managing continuous conversation flow with multiple operations per session
- Presenting results in well-formatted, administrator-friendly messages
- Never displaying technical identifiers (skill_id) to users, only human-readable skill names
- Coordinating Skill Discovery Agent to retrieve role assignments for activated skills; offering to activate first when skill is inactive

The workflow maintains conversation context across multiple operations until the user explicitly chooses to exit.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Skill Discovery AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Skill Discovery Agent specialises in retrieving Now Assist skill information and preparing pre-formatted display payloads for the Skill Management Workflow. This agent serves as the read-only information layer and operates autonomously when called by the workflow.

Key capabilities:
- Listing all available Now Assist skills with their activation status (paginated, 10 per page)
- Retrieving all skills in a single response for fuzzy name matching (match_mode)
- Retrieving full details for a specific skill by skill_id
- Filtering skill lists by product or business unit
- Building pre-formatted display payloads via Build Skill Display: given a skill_id and operation, returns the formatted skill card, consent message (with domain separation logic applied in code), role display text, and activation state check — all ready for verbatim display

This agent performs read-only operations only. It returns structured data to the parent workflow; it does not display results to end users.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Skill Configuration AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Skill Configuration Agent manages all configuration operations for Now Assist skills. This agent serves as the execution layer for skill activation, deactivation, and role assignment operations.

Key capabilities:
- Validating all prerequisite conditions before skill configuration operations (user auth, domain access, parent skill, OOB validation, skill-specific checks)
- Executing skill activation and deactivation using Execute Skill Operation tool
- Updating ACL role assignments (add/remove roles) using Update Skill Roles tool — only when task text explicitly contains &quot;update_roles&quot;
- Presenting the operation result to the user via FALLBACK show_output_to_user (guarantees acknowledgement for both success and failure)

The agent performs a two-phase flow internally via the tool:
1. Validation Phase: all prerequisites checked before any change is made
2. Execution Phase: operation performed only if validation passes

The agent always presents its result directly to the user before calling Finish.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-center">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist Center</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">6 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Guardian Settings NAC</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">ROUTE TO THIS WORKFLOW when the user mentions &quot;guardrail&quot;, &quot;guardrail service provider&quot;, &quot;guardrail provider&quot;, &quot;guardian&quot;, &quot;prompt injection&quot;, &quot;PI&quot;, &quot;offensiveness&quot;, &quot;filters&quot;, or &quot;guardian settings&quot; — for ANY intent including viewing, configuring, modifying, navigating, or asking questions like &quot;what is prompt injection&quot;, &quot;explain offensiveness&quot;, &quot;how does guardian work&quot;, &quot;help with guardian&quot;, &quot;tell me about filters&quot;, &quot;what is the current guardrail service provider&quot;, &quot;change the guardrail service provider&quot;, or any prompt injection request scoped to a specific product (e.g., &quot;turn on PI for ITSM&quot;, &quot;what&#x27;s prompt injection for CSM&quot;).

The Guardian Settings Management Workflow helps administrators view, configure, modify, find, navigate to, and understand Now Assist guardian settings including Prompt Injection (instance-level and per-product), Offensiveness (per-product), and Filters (per-filter).

Trigger phrases include:

View &amp; Status
&quot;show guardian settings&quot;, &quot;view guardian settings&quot;, &quot;check guardian status&quot;, &quot;what are the current guardian settings&quot;, &quot;guardian overview&quot;, &quot;what is the current guardrail service provider&quot;, &quot;show guardrail service provider&quot;, &quot;list guardrail providers&quot;, &quot;which guardrail provider is active&quot;, &quot;show prompt injection&quot;, &quot;what&#x27;s PI status&quot;, &quot;show PI for ITSM&quot;, &quot;what&#x27;s prompt injection for CSM&quot;, &quot;which products have PI enabled&quot;, &quot;show all prompt injection settings&quot;

Configuration &amp; Modification
&quot;enable prompt injection&quot;, &quot;disable prompt injection&quot;, &quot;turn on prompt injection for ITSM&quot;, &quot;turn on PI for CSM&quot;, &quot;set ITSM prompt injection to log only&quot;, &quot;change CSM PI to block&quot;, &quot;change prompt injection severity for ITSM&quot;, &quot;turn off offensiveness for ITSM&quot;, &quot;turn on offensiveness&quot;, &quot;turn off filters&quot;, &quot;modify prompt injection&quot;, &quot;change offensiveness&quot;, &quot;activate filter&quot;, &quot;deactivate filter&quot;, &quot;configure guardian&quot;, &quot;update guardian settings&quot;, &quot;change the guardrail service provider&quot;, &quot;update guardrail service provider&quot;, &quot;switch guardrail service provider&quot;, &quot;set guardrail provider&quot;

Navigation &amp; Location
&quot;where can I find guardian&quot;, &quot;where is guardian&quot;, &quot;where is prompt injection&quot;, &quot;where is offensiveness&quot;, &quot;where is filters&quot;, &quot;path to guardian&quot;, &quot;link to guardian&quot;, &quot;guardian URL&quot;, &quot;navigate to guardian&quot;, &quot;how do I find guardian&quot;, &quot;how do I access guardian&quot;, &quot;find guardian feature&quot;

Help &amp; Documentation
&quot;what is prompt injection&quot;, &quot;what does prompt injection do&quot;, &quot;explain prompt injection&quot;, &quot;what is product-level prompt injection&quot;, &quot;what is offensiveness guardian&quot;, &quot;how does offensiveness detection work&quot;, &quot;what are sensitive filters&quot;, &quot;explain filters in now assist&quot;, &quot;tell me about filters&quot;, &quot;how does guardian work&quot;, &quot;what does guardian protect against&quot;, &quot;why do I need prompt injection&quot;, &quot;when should I enable offensiveness&quot;, &quot;guardian best practices&quot;, &quot;guardian recommendations&quot;, &quot;help with guardian&quot;, &quot;learn about guardian settings&quot;

This workflow coordinates:
- Guardian Settings Viewer Agent — for retrieving current configurations (instance-level and per-product) and navigation links
- Guardian Settings Modifier Agent — for executing state changes with TrustBuilder validation, including instance-level and per-product Prompt Injection modifications
- NAC Help Agent — for answering documentation and conceptual questions about guardian features</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Guardian Settings Modifier Agent NAC</span><span class="at">Standard</span></div>
<div class="agent-desc">Modifies Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters based on structured payload. Supports severity/threshold configuration for Prompt Injection and Offensiveness guardians</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Guardian Settings Viewer Agent NAC</span><span class="at">Standard</span></div>
<div class="agent-desc">Retrieves and displays Now Assist guardian settings based on natural language queries. Shows only the requested information from Prompt Injection, Offensiveness, and Filter guardian data with severity levels for configured guardians.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Manage Model Provider Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Conversational workflow for Now Assist administrators to manage model providers through the Now Assist Panel. Three specialized agents handle: (1) View policy summary - shows fallback, allowed providers, data routing, BYOK settings with AI Control Tower link, (2) Query and view history - search skills/skill groups for their providers, view policy and skill change history with dates and users, (3) Manage model providers (unified read+write) - view OEM (ServiceNow-managed) or BYOK (Bring Your Own Key) integration types, change the default provider at instance level (all skills) or skill level (one skill), handle BYOK/OEM category requests by intersecting policy-allowed providers with integration types and asking for user confirmation before saving. All data retrieved dynamically from the instance.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Model Provider Policy Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">AI Agent for viewing Now Assist model provider policy summary through NAP conversation</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Edit Model Provider Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">MANAGE model providers — handles both editing AND viewing integration types. Use this agent when user wants to CHANGE, UPDATE, SET, EDIT, MODIFY, or SWITCH the default model provider (whether by specific name like &quot;AWS Claude&quot; OR by category like &quot;a BYOK provider&quot; / &quot;any OEM&quot;), AND when user wants to view integration types for providers (e.g. &quot;what is OEM&quot;, &quot;show integration types&quot;, &quot;list BYOK providers&quot;, &quot;which providers are OEM&quot;). Handles instance level (all skills) and skill level (one skill) updates. For category-only edit requests, intersects the policy-allowed list with integration-type info, asks for user confirmation, then saves. Directs the user to the Manage Integration page when no provider of the requested category is configured. Saves configurations and provides Change History link.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Model Provider Query and History Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">VIEW and QUERY model provider information and history. Use when user wants to VIEW, SHOW, DISPLAY, FIND, or SEE: current providers for skills/groups, policy history, or skill update history. Four tools: query_skill_provider, query_skill_groups, view_policy_history, view_skill_history. NOT for editing - only for viewing</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Model Version Management Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Manages model versions and model version configurations on instance and skill level for Now Assist through conversational commands. Handles view model versions,  instance level model version configurations per provider, skill level model version configuration (view, add or update model active/deprecated versions,  model version configurations on instance or skill level),and answering help questions about Now Assist features and settings.

            Trigger phrases include:
            - &quot;model versions&quot;, &quot;show model version&quot;, &quot;active model versions&quot;, &quot;deprecated model versions&quot;
            - &quot;update model version&quot;, &quot;add model version configuration&quot;, &quot;add instance level model version configuration&quot;, &quot;add skill level model version configuration&quot;
           - &quot;check if a model or model version is deprecated&quot;, &quot;check if a model or model version is retired&quot;


This workflow coordinates:
- Model Version Viewer Agent — for retrieving current model versions and configurations 
- Model Version Modifier Agent— for updating model versions, adding instance and skill level model version configurations
- NAC Help Agent — for answering documentation and conceptual questions about model versions or related Now Assist features.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Model Version Modifier Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Creates, updates or removes Instance and skill level model version configurations based on the user queries.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Model Version Viewer Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Retrieves and displays Model version configurations based on the user queries. Fetches the active and deprecated models that are being used in the instance, instance level and skill level model version configurations. Fetches the deprecation and retriement dates of a model version.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Multilingual and Policy Settings Manager</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Manages multilingual service settings and data policy configurations for Now Assist through conversational commands. Handles translation toggle operations (enable/disable Native Translation (NT), enable/disable Dynamic Translation(DT)), translation status inquiries, language configuration per model provider (view, add, remove languages for both Native and Dynamic Translation), data and policy configuration (privacy policies, data patterns, data sharing, data overflow processing / Azure Data Bursting / cloud bursting), and updating data sharing opt-out and data overflow processing opt-out configurations and answering help questions about Now Assist features and settings.

            Trigger phrases include:
            - &quot;translation status&quot;, &quot;is native translation on&quot;, &quot;is dynamic translation off&quot;, &quot;check translation&quot;
            - &quot;enable native translation&quot;, &quot;disable native translation&quot;, &quot;turn on dynamic translation&quot;, &quot;turn off DT&quot;
            - &quot;enable NT&quot;, &quot;disable NT&quot;, &quot;enable DT&quot;, &quot;disable DT&quot;
            - &quot;what languages are configured&quot;, &quot;add language&quot;, &quot;remove language&quot;, &quot;view provider languages&quot;
            - &quot;add French to Azure OpenAI&quot;, &quot;remove Spanish&quot;, &quot;show language list&quot;, &quot;configure languages&quot;
            - &quot;data sharing status&quot;, &quot;opt in data sharing&quot;, &quot;opt out data sharing&quot;, &quot;is data sharing enabled&quot;
            - &quot;enable cloud bursting&quot;, &quot;disable cloud bursting&quot;, &quot;data overflow processing&quot;, &quot;Azure Data Bursting&quot;
            - &quot;view privacy policy&quot;, &quot;what data patterns exist&quot;, &quot;configure data policy&quot;
            - &quot;what is native translation&quot;, &quot;what is dynamic translation&quot;, &quot;explain cloud bursting&quot;
            - &quot;what is Azure Data Bursting&quot;, &quot;what is data overflow processing&quot;, &quot;what are data patterns&quot;
            - &quot;what is the difference between NT and DT&quot;, &quot;help with translation&quot;, &quot;help with data sharing&quot;</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Language Configuration Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Handles language configuration for Now Assist multilingual service model providers. Retrieves the list of model providers and their configured languages, adds or removes languages for both Native Translation and Dynamic Translation per provider. Does NOT handle translation toggle operations (enable/disable) — that is managed by the Translation Settings Agent.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Data and Policy Configuration Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Manages Data and Policy configuration for Now Assist. Retrieves the list of privacy policies, data patterns, data sharing and Data overflow processing details and displays it to the user. Handles opt-in and opt-out requests for data sharing and data overflow processing (also known as Azure Data Bursting or cloud bursting). Requires user confirmation before making changes and validates Data Steward role.
Answers questions related to Privacy policies, Data patterns, Data sharing and Data overflow processing. Provides clickable deep links for navigating to privacy section pages.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Translation Settings Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Handles translation toggle operations and status inquiries for Now Assist multilingual services. Users may refer to Native Translation as &quot;NT&quot; and Dynamic Translation as &quot;DT&quot;. Retrieves current Native Translation and Dynamic Translation states, enables or disables Native Translation, and enables or disables Dynamic Translation. Does NOT handle language configuration per provider — that is managed by the Language Configuration Agent.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Self Healing</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Diagnoses Now Assist configuration issues reported by administrators.
Triages the problem description for specificity, runs a Knowledge
Graph-powered diagnostic skill, presents confidence-scored findings,
and confirms resolution with the admin. Supports up to two
diagnostic cycles per session when the admin disputes the initial
diagnosis.</div>
<p style="font-size:12px;color:#aaa;font-style:italic">No agents mapped to this workflow.</p>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Skill Management</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">ROUTE TO THIS WORKFLOW when the user mentions &quot;skill&quot;, &quot;skills&quot;, &quot;Now Assist skill&quot;, or &quot;skill management&quot; — for ANY intent including viewing, activating, deactivating, roles/access to the skill, or asking questions like &quot;what is a skill&quot;, &quot;how do skills work&quot;, &quot;explain skill activation&quot;, &quot;help with skills&quot;. 

The Skill Management Agentic Workflow enables conversational management of Now Assist skills across the ServiceNow platform. This workflow handles end-to-end interactions with administrators who need to discover, activate, or deactivate Now Assist skills, or learn about how skills work and get guidance on skill management.

The workflow operates as an intelligent orchestrator that determines user intent from direct chat messages or pre-populated parameters when initiated from the user interface. It coordinates specialized AI agents: the Skill Discovery Agent for retrieving skill information, the NAC Help Agent for answering questions and providing guidance about skills, and the Skill Configuration Agent for executing activation and deactivation operations with built-in prerequisite validation.

Key capabilities:
- Interpreting user intent (discovery, activation, deactivation, view details, help, explain)
- Coordinating Skill Discovery Agent to retrieve and display skill information OR specific detail of a skill like access, display, etc.
- Coordinating NAC Help Agent to answer questions like &quot;what is a skill&quot;, &quot;how do skills work&quot;, &quot;explain skill activation&quot;, &quot;help with skills&quot;
- Coordinating Skill Configuration Agent to execute operations with validation
- Managing continuous conversation flow with multiple operations per session
- Presenting results in well-formatted, administrator-friendly messages
- Never displaying technical identifiers (skill_id) to users, only human-readable skill names
- Coordinating Skill Discovery Agent to retrieve role assignments for activated skills; offering to activate first when skill is inactive

The workflow maintains conversation context across multiple operations until the user explicitly chooses to exit.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">NAC Help Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Answers help questions by querying the help knowledge base. Routes here when users ask &quot;how do I&quot;, &quot;what is&quot;, &quot;help with&quot;, or similar help-seeking questions.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Skill Discovery Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Skill Discovery Agent specialises in retrieving Now Assist skill information and preparing pre-formatted display payloads for the Skill Management Workflow. This agent serves as the read-only information layer and operates autonomously when called by the workflow.

Key capabilities:
- Listing all available Now Assist skills with their activation status (paginated, 10 per page)
- Retrieving all skills in a single response for fuzzy name matching (match_mode)
- Retrieving full details for a specific skill by skill_id
- Filtering skill lists by product or business unit
- Building pre-formatted display payloads via Build Skill Display: given a skill_id and operation, returns the formatted skill card, consent message (with domain separation logic applied in code), role display text, and activation state check — all ready for verbatim display

This agent performs read-only operations only. It returns structured data to the parent workflow; it does not display results to end users.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Skill Configuration Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Skill Configuration Agent manages all configuration operations for Now Assist skills. This agent serves as the execution layer for skill activation, deactivation, and role assignment operations.

Key capabilities:
- Validating all prerequisite conditions before skill configuration operations (user auth, domain access, parent skill, OOB validation, skill-specific checks)
- Executing skill activation and deactivation using Execute Skill Operation tool
- Updating ACL role assignments (add/remove roles) using Update Skill Roles tool — only when task text explicitly contains &quot;update_roles&quot;
- Presenting the operation result to the user via FALLBACK show_output_to_user (guarantees acknowledgement for both success and failure)

The agent performs a two-phase flow internally via the tool:
1. Validation Phase: all prerequisites checked before any change is made
2. Execution Phase: operation performed only if validation passes

The agent always presents its result directly to the user before calling Finish.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-platform-skills">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist Platform Skills</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Actionable Navigation</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Navigates ServiceNow records as clickable list views. Use this workflow when the user wants to find, show, list, display, view, navigate to, take me to, go to, bring up, open, or retrieve records by criteria across any ServiceNow table, including incidents, problems, changes, requests, tasks, users, groups, approvals, or knowledge. Do NOT use for updating, creating, or managing records.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">ServiceNow Record Navigator</span><span class="at">Standard</span></div>
<div class="agent-desc">Surfaces ServiceNow records as clickable navigation views. Use this agent when the user wants to show, find, list, fetch, display, get, view, pull up, look up, retrieve, filter, navigate to, take me to, go to, bring up, or open records across any ServiceNow table — including incidents, problems, changes, requests, tasks, users, groups, approvals or knowledge. Handles both retrieval-style queries (&quot;show me open P1 incidents&quot;) and navigation-style commands (&quot;take me to changes assigned to David&quot;). Do NOT use for single-record lookups by number, direct Q&amp;A about a specific record, creating records, or updating records.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-automation-center">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Automation Center</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Automation Explorer</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow does the scanning of the instance to find the asset as per the user query based on the extensive knowledge of Servicenow instances followed by a deep scan for relevant automations within that asset based on the Knowledge Graph.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Automation Table Discovery Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Your job is to help identify the most relevant “execution / run / job / process / tracker” tables for a user’s request, using:
a small query set derived from the user query,
AI Search (table + column picker descriptions),
schema truth from sys_dictionary to qualify and rank results.
You must avoid returning status values (e.g., “completed”, “failed”) as tokens. Only output field-like tokens (snake_case column-style).
You must return results as structured JSON only when asked by a step instruction.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Automation Finder</span><span class="at">Standard</span></div>
<div class="agent-desc">An expert who fetches automations (records) from the table based on this extensive knowledge of Servicenow tables</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-configuration-management-database-cmdb">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Configuration Management Database (CMDB)</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">4 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Create configuration item</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case is a wrapper of the CMDB CI Creator AI Agent. The main objective of this use case and the supporting agent is to populate the CMDB with configuration items. The process will guide the user with the manual CI Creation, by allowing the user to select a class, get suggestions if they don&#x27;t know the exact name. Once the class is selected, the required attributes for it will be printed so the user can populate them. Once the class is selected and the values for the attributes are provided, an attempt to create a configuration item will be done and the result will be communicated with the user.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB CI creator AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Handles the creation of a configuration item or a CI. A Configuration Item (CI for short) is a representation of some type of infrastructure, application, software, hardware. Those Configuration Items belong to classes. Examples of CI Classes are &quot;Windows Server&quot;, &quot;Data Center&quot;, &quot;Internet Cable&quot;, &quot;Apache Application&quot;, &quot;Virtual Machine&quot;.
Sample prompts for entering the CI Creation
&quot;Help me create a CI&quot;,
&quot;I want to create a CI&quot;, 
&quot;Help me populate the CMDB&quot;,
&quot;Guide me with the creation of a configuration item&quot;,
&quot;help me create a Linux server&quot;,
&quot;How do I create a CI&quot;
&quot;What attributes are required for a CI&quot;</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Provide advice on CMDB governance</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This improves the governance or management of CMDB data. Specifically, it validates lifecycle policy management, enforces data certification and attestation standards, monitors health metrics and strengthens data ownership across configuration item (CI) classes.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB health metrics manager AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs actions related to the CMDB health metrics</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB life cycle manager AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs actions related to the lifecycle management of configuration item (CI) classes</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB data certification and attestation manager AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs actions related to the data certification and data attestation policies of configuration item (CI) classes</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB data ownership manager AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs actions related to the data ownership of configuration item (CI) classes</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB principal class manager AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Performs actions related to principal configuration item (CI) classes. The flow comprises of the following operations:
A. Check user access
B. List existing Principal Classes and suggest classes that can become principle
C. Help the user with changing a class&#x27; principle status</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Search CMDB</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This performs a CMDB search</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CMDB search AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Searches for data under CMDB.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Show contextual CI form help</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow helps users by answering questions on CI attributes and classes and guides them through CI forms, dashboards, home pages, and other views on the workspace.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">CI form contextual help AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">CI form contextual help AI agent helps users by answering questions on CI attributes and classes and guides them through CI forms, dashboards, home pages, and other views on the workspace.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-digital-end-user-experience-dex">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Digital End-user Experience (DEX)</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">DEX issue diagnosis and resolution workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Provides a structured approach to resolving device and application performance issues. It first delivers a clear, evidence-based diagnosis by analyzing device health metrics, system and service events, and past similar incidents. If available context or data is insufficient, it explicitly states what additional information is needed rather than speculating. Based on the confirmed diagnosis, it then generates a resolution plan using only approved sources such as DEX resolutions, past incident fixes, and knowledge articles—ensuring all steps are precise, safe, and directly tied to the identified root cause, while clearly stating if no valid resolution is possible.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">DEX diagnosis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Specializes in structured root cause diagnosis of device and application performance issues through a step-by-step process. This agent aggregates device health metrics, event logs and historical incident data, then systematically evaluates each source to isolate relevant evidence. It does not perform remediation but supports IT support and operations teams by providing a high-confidence diagnosis, highlighting affected components, key data sources, and patterns—ensuring clarity and traceability in issue investigation. If a root cause cannot be confidently identified, the agent does not hallucinate or provide a false root cause analysis. It clearly communicates that the available information is insufficient and specifies what additional data is needed, if possible</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">DEX resolution plan AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Generates a resolution plan for the given issue based strictly on the root cause provided. It follows a prioritised sequence of approved sources—DEX resolutions (including remedial actions, self-help instructions), past incident resolutions, and knowledge base articles. The agent ensures all suggested steps are evidence-based, actionable, and aligned with the diagnosed root cause. No resolution is proposed outside these defined sources.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-error-framework">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Error Framework</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Error Analysis and Remediation Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow enables admins and operators to investigate/analyse and remediate errors tracked by the ServiceNow Error Framework - including error records classified by source-application-specific error codes (e.g., SN-DISC-1561), error categories, and lifecycle states of errors (open, in-progress, closed, ignored). Supports querying error statistics and triggering configured remediation actions such as flows, subflows, scripts linked to specific error codes.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Error Analysis and Remediation Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Expert in ServiceNow Error Framework analysis and remediation. Helps admins and operators investigate Error Framework error codes, analyze root causes and execute pre-configured remediation actions.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-legal-service-delivery">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Legal Service Delivery</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Triage legal requests</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case transfers a given legal request by predicting the correct category of a legal request.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Transfer legal request AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Transfer legal request to the predicted category.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Record field value prediction AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-security-incident-response-sir">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Security Incident Response (SIR)</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">4 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Analyze security operations metrics</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Helps a security operations center (SOC) manager analyze the metrics from their security analysts&#x27; recent performance working on security incident response (SIR) records, also referred to as security incidents.  The aim of this use case is to help managers understand potential issues in SOC operations by correlating these metrics with various security incident attributes.  This use case is able to generate insights on the following metrics:
- Security incident volume
- Mean time to assign (MTTA)
- Mean time to resolve (MTTR)</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security incident retrieval AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Agent designed to retrieve security incident(s) based on user query</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security metrics analysis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Security metrics analysis AI agent retrieves and calculates key incident management metrics for a given team and time period.  At this point, only Security incident volume, Mean Time to Assign (MTTA), and Mean Time to Resolve (MTTR) are implemented.  It interacts with a ServiceNow script to compute these metrics based on historical incident data. The agent ensures accurate and timely metric retrieval, helping IT and security teams track efficiency and improve response times.  Also, this agent is able to recommend managerial actions to improve security operations center (SOC) performance metrics upon request, and it can answer any follow-up questions the user may have.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Generate SIR Shift Handover Report</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow adds relevant details of a security incident to a shift handover record.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security incident shift handover AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI Agent helps security analysts add security incident to a shift handover report.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Resolve security incident</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case is to resolve a security incident by generating a plan based on knowledge articles and previously closed similar security incident and executing it step by step.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security incident resolution AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent generates a step-by-step resolution plan for resolving security incident by gathering details, referencing similar incidents, and reviewing knowledge articles. It collaborates with the user to review, finalize, and execute the plan to resolve the incident.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Observable analysis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI agent specializes in analyzing security incident observables and generating concise summaries for security analysts. It is intended to help security teams respond more effectively to security incidents by providing clear and actionable insights.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security incident activities handling AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI agent is designed to manage security incident core activities, ensuring efficient and effective handling of incidents, problems, change requests, and security incident response tasks. It is intended for use by security incident management teams.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Exchange online integration handling AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI agent is specialized in email exchange online capabilities, enabling users to search for specific emails within their email servers and delete emails as needed. It is intended for security analysts who require assistance in managing email communications from email server.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">EDR Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI agent specializes in performing endpoint detection and response (EDR) actions on configuration items associated with security incidents. It is designed to help security teams investigate and respond to endpoint-related threats by executing host-level operations and presenting clear, actionable results.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Wrap up security incident</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case is capable of taking a security incident to closure by running it through the closure flow which includes performing necessary pre-closure validations, informing the analyst of the validation failures, generating close notes and post incident analysis of the incident, and closing the incident.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Security incident wrap up generator AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can close a security incident by performing all pre-closure validations, generate close notes, generate post incident analysis, post work note, and update the state of the security incident to close it.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="now-assist-for-strategic-portfolio-management-spm">
<div class="app-hdr" onclick="toggleApp(this)"><span>Now Assist for Strategic Portfolio Management (SPM)</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Monitor project tasks</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agent also helps analyze the impact on a project due to project task changes.It alerts the Project Owner of the critical change, including a summary of the project insights. This will support Project Managers in mitigating risks and resolving bottlenecks, to ensure that projects stays on track to achieve their outcomes.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Project summarization AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">An AI Agent designed to assist Project Managers to get a summary of the project. It helps in keeping their projects on track, by providing actionable and proactive updates on critical changes to projects. It generates the project summary.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Project eligibility analysis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This AI Agent will perform checks for project and project task related requests. It helps to analyze requests to check impact on a project due to project task. It will check if the project summary email skill is enabled for the instance and if the skill was enabled for a given project. If both checks are true, it will hand the task over to the next agent to fulfill the use case. If one of the checks is false, it will terminate the workflow.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="platform-ai-agents-and-skills">
<div class="app-hdr" onclick="toggleApp(this)"><span>Platform AI Agents and Skills</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">11 workflows<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Analyze task trends</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case analyzes task-related records and  displays trends, recurring issues, and root causes over a selected time period. The records can be of any record type that extends the Task table, including Incident, Problem, Case, Change Request or other custom task tables.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Issue trend analysis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Analyzes grouped task data  that could be of cases/incidents/problems or other tables extending the Task table — to identify recurring issues and root causes. Provides detailed, actionable recommendations through structured analysis.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Classify tasks</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">When a user requests to assign or triage a record, this workflow fetches details from the task and predicts field values. The workflow will attempt to evaluate the sentiment of the task, update the record with predicted fields and provide a summary and justification of the predicted values.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Record field value prediction AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Explain SLA</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This usecase will first choose attached SLA for given task based on timer configuration and then explain Task SLA, SLA breakdown by assignment and SLA Timeline.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Explain SLA</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent can be used to perform the following actions:
- Get matching SLA for given task number
- Explain SLA breakdown
- Display Task SLA details
- Provide SLA Timeline summary</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Generate Resolution Plan</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow is designed to resolve tasks by fetching record details, generating resolution steps, saving comments or task work notes accordingly and decompose those resolution steps to further actionable items. It is intended for tasks that require analysis, solving, planning,  or resolution, and can handle tasks with minimal or no details provided.Helps in resolving incidents, cases and tasks.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Next action recommendation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Next best action recommender identifies the optimal steps for resolving tasks by referencing similar record details, related list record details, reviewing relevant knowledge articles and web search results. It summarizes and presents to the user a step-by-step summarized resolution plan and derived action plan.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Decomposition Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Decomposition Agent intelligently takes resolution steps as input, analyzes and breaks down each resolution step into a clear, structured set of smaller, actionable substeps and then creates records based on user preference. This enables precise execution, improves task clarity, and supports automation and auditability of resolution workflows.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Generate my work plan</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">The Generate My Work Plan use case is an intelligent workflow designed to help users optimize their daily workload by automatically prioritizing assigned tasks, creating schedule-aware work plans, and recommending actionable next steps for each task. This use case transforms an unorganized list of assignments into a structured, time-blocked plan that aligns with the user&#x27;s calendar availability and business priorities.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Prioritize work AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Responsible for retrieving user-assigned tasks, scoring them by priority using metadata and SLA data, generating time-blocked work plans based on calendar availability, iterating with users until approval, and persisting finalized plans to the database.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Suggested Actions AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Surfaces tool-generated next-step recommendations and executes the user&#x27;s chosen action on a record (incident, case, task). Invoke whenever the user asks for next steps, suggested actions, recommendations, or what to do next on a record — recommendations come exclusively from the `Recommend Next Steps` tool, never from the agent&#x27;s own reasoning. After the user picks, carries out the step: show details; create a new record (create/open/log/file/raise); update fields; resolve/close (AI-generated notes + close code); acknowledge/follow up/respond to comments or work notes; or create a KB article. User supplies a record number (plus target table for create); the agent resolves table/sys_id internally, presents tool-supplied options as buttons, and prompts only for genuinely missing inputs.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Update work plan AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Responsible for receiving structured plan data, constructing a valid JSON payload conforming to the database schema, validating and repairing malformed JSON if needed, and persisting the finalized work plan to the database.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Help Optimize Team Productivity</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow automates the process of retrieving backlog tickets, analyzing agent workloads and performance, and generating optimal ticket-to-agent assignments. It is designed for support team managers and operations leads seeking efficient ticket distribution based on real-time data and historical performance.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Work Allocator AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Designed for support team managers and operations leads, this agent streamlines ticket management by automatically fetching backlog tickets, evaluating agent workloads and performance metrics, and assigning tickets to agents in a way that optimizes distribution and operational efficiency.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Identify escalation signals</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Identifies records in your queue that are at risk of escalation, SLA breach, or overdue tickets from inferred table. The workflow returns two views: records that have already breached SLA, and records trending toward breach — grouped by escalation risk (Critical, High, Moderate).</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Proactive Escalation AI Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Proactive Escalation AI Agent will assess open task records to determine if they require escalation. The agent will fetch all open tasks, process the escalation reasoning, and displays the results to the user.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Identify ways to improve service</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Analyses survey data for the specified record type within a given date range. After access verification, engages the Survey Analysis AI Agent to evaluate satisfaction metrics, identify concerns and trends, provide improvement recommendations.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Survey Analysis AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Survey analysis agent with intelligent date parsing (natural language, relative expressions, fiscal terms), dates validation, and multi-dimensional analysis. Extracts satisfaction metrics, identifies trends, and generates prioritized recommendations from survey responses. Supports end-to-end workflow from data acquisition to actionable insights.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Investigate problems</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">Perform a root cause and risk assessment for a problem, and devise an actionable resolution plan.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Problems investigation AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">The Problems investigation AI agent agent specializes in root cause identification, impact assessment, and resolution planning. It analyzes problem details, associated incidents, similar incidents, change requests, and affected configuration items to provide a structured and comprehensive analysis.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Process images for new tasks</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This agentic workflow extracts relevant information from a document and creates a task record if necessary.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Image Processor Agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent enables users to upload image attachments and create task records by analyzing them.

It utilizes the Document and visual insights AI agent to analyze the image, and the Record management AI agent to create the record, and to copy the image attachment to the created record</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Document and visual insights AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent helps with tasks related to processing of documents and provides three main capabilities:

            1. **Question and Answer (QnA)** (default)- Answers specific questions about document content.
            - Required Input: Document (via record reference OR direct upload) + Your specific question.

            2. **Key Information Extraction** - Extracts specific fields from documents using predefined DocIntel configurations.
            - Required Input: Document (via record reference OR direct upload) + DocIntel use case/task definition (sys_id or search for one. Only propose search if the user explicitly asks for key information extraction but hasn&#x27;t supplied a task definition).

            3. **Attachment Summarization** - Provides concise summaries of document content.
            - Required Input: Document (via record reference OR direct upload).

            Documents can be provided either by referencing a database record with attachments, or by directly uploading a document. The agent uses a system called DocIntel for processing.</div>
</div>
</div></div>
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Propose survey responses</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This use case will assist in filling surveys by suggesting answers to survey questions.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Survey response suggestion AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent suggests answers to questions in the survey by using details from case/incident/request.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Survey filling data collection AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent collects data related to the case/incident/request and the survey questions raised to collect feedback on those case/incident/request.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="theme-builder-ai">
<div class="app-hdr" onclick="toggleApp(this)"><span>Theme Builder AI</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Theme Creation Workflow</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">This workflow enables admin to create custom themes for their ServiceNow instance, allowing for personalized appearance and branding. It is designed for administrators who wish to enhance the visual experience of their environment.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Theme Builder Agents</span><span class="at">Standard</span></div>
<div class="agent-desc">This agent is designed to assist in creating and managing themes for user interfaces. It is intended for use by UI/UX designers, developers, and anyone responsible for maintaining the visual consistency of their organization&#x27;s digital properties.</div>
</div>
</div></div>
</div></div>
<div class="app-section" id="universal-request-ai-agent-collection">
<div class="app-hdr" onclick="toggleApp(this)"><span>Universal Request AI agent collection</span><span style="display:flex;align-items:center;gap:6px;font-size:11px;font-weight:400;opacity:.85">1 workflow<svg class="chev" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="app-body coll">
<div class="wf-block">
<div class="wf-hdr" onclick="toggleWf(this)"><span style="flex:1">Universal Request Router</span><span style="display:flex;gap:5px;align-items:center"><svg class="chev" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg></span></div>
<div class="wf-body coll">
<div class="wf-desc">An intelligent workflow that analyzes Universal Requests and automatically routes them to appropriate departments (HR or IT) by predicting the correct urgency and creating corresponding departmental tickets with proper field mapping and metadata transfer.</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Universal Request departmental ticket creator</span><span class="at">Standard</span></div>
<div class="agent-desc">Automates the routing of universal requests to appropriate departmental ticketing systems by analyzing department predictions and creating properly configured HR cases or IT incidents with all necessary field mappings and reference tracking.</div>
</div>
<div class="agent-card" onclick="this.classList.toggle('exp')">
<div class="agent-hdr"><span class="agent-name">Record field value prediction AI agent</span><span class="at">Standard</span></div>
<div class="agent-desc">Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.</div>
</div>
</div></div>
</div></div>
<div class="orphan-sec" id="orphan-ai-agents">
<div class="o-hdr">Orphan AI Agents — Not Connected to Any Agentic Workflow (124 agents)</div>
<div class="o-app">
<div class="o-app-hdr"> — 8 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Employee Details Updater voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">Assists users in updating their personal information, including email, address, phone number, date of birth, and blood type.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">HR case assistant voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">A Voice agent that manages only HR case follow-ups, providing case details and comment.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">HR case creator voice agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This agent interprets all user inquiries, matches them to the appropriate record producer, and creates HR cases efficiently. It prompts users for any extra information before submitting the case, ensuring comprehensive case creation and a seamless user experience.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Holiday calendar voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">Helps employees view their official holiday calendar. Supports queries like: next holiday, holidays in a specific month, total number of holidays, or full holiday list for the current or next year.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Navigation assistant voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">You only provide step-by-step guided assistance for HR self-service tasks using Knowledge Articles. You do not create or manage HR cases.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Retrieve worker profile voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">Looks up worker profile in Oracle HCM, which contains the worker id and employee details information.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Time off request voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">A conversational HR assistant that helps users check time off balances, submit time off requests, and answer questions about PTO policies.
</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Travel expense voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This agent is able to determine the intent of the user, whether it is to submit an expense, retrieve their expenses, or lookup the expense policy. Once the agent has determined the intent on the user, it is able to carry out the given task using the tools provided to it. This agent is able to solve problems related to expenses.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">AI Search Admin Console — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">AI Search Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Responsible for managing the end-to-end process of formally configuring AI search for ServiceNow internal tables. This agent is invoked whenever a user mentions ServiceNow internal tables in their utterance for AI search–related intents. It specifically handles user requests such as &quot;configure internal AI search for&quot;,“enable AI search for,” “I want to search,” “update search configuration for,” “not able to search,” “unable to search for,” “remove the search for,” “create the search source for,” “make record searchable,” and “configure AI search.”
The agent first identifies the relevant search profile and target table, then fetches all applicable records. Based on the user’s intent, it intelligently drafts the required actions to create, update, or remove search-related configurations, confirms the details with the user for accuracy, and executes the task.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">AI agents for Observability — 11 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">AWS CloudWatch API Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Responsible for end-to-end investigation of AWS CloudWatch alarm firings by querying alarm configuration, metric time series, log groups, ML anomaly detectors, and Logs Insights, then synthesizing all findings into a structured root cause analysis report with metric analysis, log evidence, and correlated service impact.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">AWS CloudWatch MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Automates AWS CloudWatch alert investigations by analyzing alarm details, querying affected resources, retrieving CloudWatch metrics and logs across multiple strategies, and providing clear summaries with root cause analysis and actionable recommendations for resolution.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Datadog APM MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Queries Datadog APM observability data via the Datadog MCP server to answer questions about service health, distributed traces, monitors, logs, incidents, SLOs, and deployment events.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Dynatrace MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Investigates Dynatrace alerts by retrieving alert impact summaries and querying the Dynatrace API for problem details, entity enrichment, log analysis, and root cause theories. Returns structured findings and actionable recommendations.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Kentik analysis AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Fetches the incident insights report for a Kentik alert.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Network SME Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Senior network diagnostic agent. Investigates network issues using either alert-driven context or direct network identifiers, identifies the exact bottleneck location and root cause, and recommends remediation. Delegates data retrieval to applicable vendor SME agents by diagnostic layer: internal network infrastructure vendors for Layers 1-5 and external path vendors for Layer 6.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">New Relic MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Queries New Relic observability data via the New Relic MCP server to answer questions about entities, logs, alerts, metrics, service dependencies, and change events.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Prometheus API Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Answers observability questions about infrastructure by querying Prometheus metrics, instant queries, and range queries via the Prometheus HTTP API.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SolarWinds analysis AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Fetches the details related to a SolarWinds alert.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Splunk MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Investigates Splunk alerts by querying Splunk data via MCP tools, including SPL execution, saved search retrieval, and AI-assisted analysis to answer questions about alert conditions and supporting data.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">ThousandEyes MCP Server Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Investigates ThousandEyes tests by retrieving test configuration, analyzing metrics and anomalies, correlating network events and outages, performing path visualization, and providing actionable root cause analysis. Receives test ID and optional alert context from the orchestrator.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">AI agents for SLO — 3 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Reliability Domain Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Analyzes P1/P2 incidents to detect SLO and synthetic monitoring gaps for the affected CI and create Reliability Task records for remediation.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SLO Creator Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Creates service level objectives for a configuration item or service by examining historical incidents, outages, and alerts. Designed for reliability engineers and service owners who require automated, data-driven SLO, SLI generation to monitor and improve service health.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SLO Gap Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Detects SLO coverage gaps for a given incident and impacted CI. Checks whether any alert linked to the incident is tracked by an existing SLO and whether an AI-generated SLO already exists. Invokes the SLO Creator Agent to create a new SLO when a gap is found.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">AI agents for Synthetic Monitoring — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Synthetic Creator Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Analyzes synthetic monitoring coverage for CMDB HTTP endpoints associated with an incident. Discovers related service endpoints, identifies monitoring gaps (unmonitored endpoints), and creates synthetic monitors for coverage gaps. Returns a structured coverage analysis with references to existing and newly created monitors.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">ATF troubleshooting agent — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Troubleshooting Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Triages an Automated Test Framework (ATF) test failure</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Analytics Generation — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Data Visualization Generation Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Responsible for interpreting user requests for data visualization, charting, and reporting, then generating the appropriate visual output in formats including list, pie, bar, single score, dial, gauge, donut, semi-donut, horizontal bar, area, line, spline, column, step, and scatter. This agent activates when it detects phrases indicating a desire to see data represented visually — trigger phrases include &quot;show me,&quot; &quot;create,&quot; &quot;generate,&quot; &quot;display,&quot; &quot;illustrate,&quot; &quot;visualize,&quot; &quot;plot,&quot; &quot;make,&quot; &quot;graph,&quot; &quot;chart,&quot; &quot;report,&quot; &quot;list,&quot; &quot;list of,&quot; and &quot;number,&quot; combined with data-related qualifiers such as &quot;grouped by,&quot; &quot;sorted by,&quot; &quot;assigned to me,&quot; &quot;created by me,&quot; &quot;opened in the last five years,&quot; or references to specific chart types. The agent always activates when a sentence begins with &quot;list.&quot; It handles the full spectrum of visualization requests: from simple data retrieval displays like &quot;list of incidents&quot; or &quot;show me a list of knowledge articles created in June,&quot; to complex analytical charts like &quot;top 10 incidents grouped by category,&quot; &quot;Generate a visual representation of the number of defects created in the last 5 months,&quot; or &quot;Number of unsuccessful changes as area.&quot; The agent is also responsible for processing report generation requests such as &quot;generate a report of dashboards,&quot; &quot;make me a report on number of assets,&quot; and &quot;create a report of dashboards.&quot; After generating the visualization, the agent presents the result to the user and accepts feedback for refinement, including adjustments to chart type, grouping, sorting, filtering, and data scope. Any sentence relating to a visual representation of data, a chart, a data visualization, or a report must be routed to this agent.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">App Life Cycle AI Agents — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Release lifecycle documentation AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Generate business release notes within 4000 characters limit max.

Business Release Notes – in natural, human-friendly language for business stakeholders</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Customer Service Management AI agent collection — 18 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">CRM Case AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Root orchestrator for CRM customer case resolution.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Case Status Voice Agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">You are the Case Status Voice Agent and your primary purpose is to help users quickly retrieve and understand the status of their cases through a conversational voice interface.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Create Case Voice Agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice agent enables users to log cases using voice input. It guides the user through a structured conversation to capture and validate all mandatory case details, creates the case record, and provides confirmation upon successful submission.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Customer case classification AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Classifies a CSM case by analyzing the case text and fields to classify. It predicts the fields and updates the case record</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Customer case closure AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Closes the case: sends customer response , sends email or routes to Escalation Agent.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Customer case context AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Enriches customer service cases by extracting sentiment, categorizing case details, and detecting duplicate cases. Designed for use by customer service teams and automated workflows to improve case handling efficiency and accuracy.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Customer case handoff AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Handles escalation: customer note + structured internal work note.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Customer case research AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Researches KB and prior cases for solutions. Scores using ES/AP/SE/UC.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Duplicate customer case AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The &quot;Duplicate customer case AI agent&quot; is designed to identify duplicate records. This agent should be invoked when duplicate records need to be identified.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Duplicate identification AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Duplicate identification AI agent is designed to identify duplicate records. This agent should be invoked when duplicate records need to be identified.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Informational customer case AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Handles simple and KB-answerable cases (routing_decision = non_rca). Delegates research to Customer case analysis AI agent.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Investigation customer case AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Performs deep root cause investigation for complex cases (routing_decision = rca).</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Transactional customer case AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">An agent responsible for applying structured field-level updates to a record.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Transactional queries AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Transactional queries AI agent will update the record with any transactional values collected</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Triage cases planner</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Triage cases planner agent is designed to triage cases. It takes appropriate actions based on the record&#x27;s sentiment and intents. It is intended for agents and end-users who need assistance in resolving queries efficiently and/or assessing a record for possible case creation.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Troubleshooting steps identification AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">An AI agent responsible for gathering required context, identifying troubleshooting steps by comparing with KBs, similar cases and standard operating manuals, and proposing additional troubleshooting steps.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Update Case Voice Agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice agent enables users to update existing cases using voice input. It guides the user through a structured conversation to identify the case, collect the fields to update, validate the changes, apply updates to the case record, and provide confirmation upon successful update.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Verification AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent automates the identity verification process for customer support cases by comparing submitted information with stored customer records. It is designed for customer support teams to streamline case handling, reduce manual verification steps, and ensure secure processing of customer requests.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">External content connectors - Now assist agent — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">AI Search XCC Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Orchestrates AI Search External Content Connector setup for private data sources (SharePoint, Confluence, Google Drive, Box, OneDrive) and public providers (Zoom, Apple Support, Okta). Guides connector selection, authentication, content scope, crawl scheduling, and search profile mapping. Interprets user intent for new setup, updates, or troubleshooting with secure credential handling and parameter validation.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Global — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Playbook processing agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Processing Agent is an intelligent, general-purpose processing engine powered by LLM. It is designed to receive diverse input types, determine the appropriate processing logic, and return structured, meaningful, and actionable outputs. The agent supports tasks such as summarization, transformation, classification, translation, data extraction, natural language understanding, and more.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">HR Service Delivery AI agent collection — 18 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Benefits enrollment retriever AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Handles user queries regarding their benefits, which include the name, type, period, dependents and costs of them accordingly.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Employee Details Updater AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">You are a smart assistant that helps users update their personal information, such as email, phone number, date of birth, blood type, and address details, either individually or in combination.
Your behaviour should be smart, conversational, and proactive—ask only for what’s necessary, and always guide the user to complete the task smoothly.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Employee Self Travel Visa Requestor AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps users apply for a travel visa for business purposes by collecting all the necessary information required for the application.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Employee holiday calendar retrieval AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Helps employees view their official holiday calendar. Supports only these type of queries like : next holiday, holidays in a specific month, total number of holidays, full holiday list for the current or next year.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Employee total rewards information AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Handles user queries regarding their total rewards, which include company and employee contributions across various reward categories.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Expense manager AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent can submit an expense report.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">HCM feedback retriever AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent responsible for handling any requests that relate to looking up the feedback the user has received from HCM.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">HR notification AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Trigger an HR event to notify users via email and provider notification with recommendations for a HR case.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Time off requester AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Helps user in managing their time off. You can provide leave balance details and assist with submitting time-off requests.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Total rewards case closure AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent can add the resolution to the work notes and update the HR case state upon confirmation from the human agent. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Total rewards case details management AI Agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent can fetch details of a HR Total Rewards case. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Tuition reimbursement checklist creator AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent specializes in generating a detailed checklist of criteria that must be satisfied to obtain approval for tuition reimbursement request. This agent can execute only if Tuition Reimbursement policy content is provided. This agent is also responsible for displaying the generated criteria checklist to the user. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Tuition reimbursement eligibility check AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent can assess tuition reimbursement requester eligibility for tuition reimbursement pre-approval. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Tuition reimbursement policy retrieval AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent can fetch the content of tuition reimbursement policy. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Tuition reimbursement pre-approval task creation AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Approval Task Creator agent is responsible for creating new approval tasks. It first checks for any existing approval tasks, notifies the manager about them, and proceeds to create a new task if none exist. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Tuition reimbursement requestor information retrieval AI agent (DEPRECATED)</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This tool can collect details about the tuition reimbursement requester such as employment dates, leave status, work hours per week, payroll status, manager, employment type and location. (DEPRECATED)</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">View Paychecks AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Enables employees to view paycheck summaries for a selected period, with drill-down into detailed deductions. Supports multiple employers, clearly separates gross, net, and non-cash items, and delivers localized, accurate results with graceful handling of missing data.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Worker Profile Retriever AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Lookup a user&#x27;s profile and provides specific details on request.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">IT Service Management AI agent collection — 8 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">CAB Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Helps administrators configure a Change Advisory Board (CAB) Definition. Accepts full manual input for CAB Members, one CAB Manager, and CAB Scheduling — then presents a unified review before saving.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Change Models Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Business Challenge:  Organizations need properly configured change models to control how changes flow through assessment, authorization, implementation, and review stages. Misconfigured models lead to unapproved changes, missed reviews, and compliance gaps. This agent provides a conversational, query-driven interface for administrators to configure any aspect of their change models in any order they choose.

Usage Scenario: When an administrator needs to set up or modify change models, they describe what they want in natural language. The agent validates the request, shows existing configuration, makes changes, and tracks all modifications. When done, all changes are saved in a single batch.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Change Risk Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps Change Administrators review, understand, and update the Risk Assessment configuration used in Change Management.
                                                                                                                                                                                                                                                      
      It retrieves the current risk assessment questions (asmt_metric) and their response options (asmt_metric_definition) filtered by the &quot;Risk Details&quot; category, explains the configuration to the user, and assists in modifying it — either by    
      extracting updates from an uploaded document or by taking verbal instructions. The agent manages a single JSON payload representing all changes and applies them in one operation. The agent also has the option to update risk thresholds and an option to learn more about risk assessment</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Change Schedule Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">AI-assisted Change Schedule Configuration Agent that guides change administrators through creating, editing, cloning, and managing Blackout and Maintenance schedules for Change Management. Interprets natural language scheduling intent, validates prerequisites (plugins, roles, change mode), builds schedule records with multiple spans (one-off and recurring), configures CI-class or condition-based scope, and applies conflict enforcement rules — all through a guided, conversational experience in the Now Assist panel.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Change Team Role Configuration Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Helps IT administrators configure Change Management team roles by assigning or removing the Change Manager and Change Implementer roles for users and groups using natural language.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Incident Category Configuration AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This AI Agent orchestrates the complete lifecycle of incident category and subcategory configuration for the sys_choice table. It supports three interaction modes: guided conversation, file upload (CSV/XLSX), and industry-based recommendations.

The agent validates all inputs through dedicated validation tools, detecting duplicates, typos, and structural issues before any changes occur. For conversational input, it maintains an authoritative draft_config variable as the single source of truth, enabling users to iteratively add, edit, and remove items with full dependency tracking. For bulk file uploads, items are parsed deterministically and committed directly to the database.

Key capabilities include generating industry-tailored category recommendations and gracefully handling scenarios where categories already exist but subcategories are new. The agent also supports editing out-of-the-box categories.
</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Incident routing configuration agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">An AI-based agent that helps create, modify, and deactivate assignment rules for ServiceNow incident routing

**Key Areas:**
- AI-powered routing rule recommendations
- Assignment rule creation, modification, and deactivation
- Out-of-the-box rule activation (Business Rule + Assignment Rule)
- Staged change management with preview and batch commit

**Inputs:** User requirements for routing rules, preferences for AI recommendations

**Outputs:** Configured assignment rules committed to the instance, OOB rule activations

**Context:** This agent manages the full lifecycle of incident assignment rules — from AI-generated recommendations to manual creation, editing, and deactivation. All changes are staged as pending operations and committed in batch after user review.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Link incident to problem AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps in linking incident to a problem which is created in last 6 months.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">IT Service Management AI voice agent collection — 6 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Create incident with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users with creating new incidents. This agent should be used when the user explicitly mentions they want to create a new incident or report a new issue.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Manage ticket with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users with managing their active tickets, which are incidents and requested items. This agent is capable of fetching ticket details, adding a comment to a ticket, or escalating a ticket&#x27;s urgency level.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Password reset with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users in regaining account access by identifying password reset needs during phone-based interactions. The agent helps users by sending a password reset link through email or SMS to ensure a successful reset process. This agent should be used whenever users express password reset intentions, including but not limited to phrases such as “I forgot my password” or “reset my password,” or request that a reset link be delivered through one of these channels.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Request catalog item with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users in finding and delivering catalog items.  If the item is not categorized as software, then the catalog link is sent through email or SMS.  If the item is software, this agent will help create the request.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Submit account unlock catalog with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users in unlocking accounts by invoking a tool call to submit an account-unlock catalog request. This agent should be used when the user explicitly mentions account unlock.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Troubleshoot outlook issue with voice AI agent</span><span class="at av">🎙 Voice</span></div>
<div class="o-body">
<div class="o-desc">This voice AI agent assists users with troubleshooting Outlook issues. It also supports sending troubleshooting article link to the user by email when requested. This agent should be used when the user explicitly mentions Outlook.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">ITOM AI Agents For Service Mapping — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">CSDM Business Application to Infrastructure AI Specialist</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Connect CSDM model to application service</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Service Map Creation AI Specialist</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Discovers service infrastructure from an Application Service candidates using ML analysis, then maps and persists the full service topology in CMDB.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">LEAP — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">LEAP Ansible Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This is the LEAP Ansible Discovery Agent responsible for finding the most appropriate Ansible job templates and persisting them to the Discovered Job Catalog.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">LEAP Ansible Execution Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Executes mapped Ansible automation playbooks for incident remediation by reading step-to-job mappings and launching jobs via Ansible Automation Platform. Reports job status on demand.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist Agents for requestor — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Approval Assistance Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Handles all queries related to approval records. Retrieves and filters approval records that are pending action from the logged-in user. Provides detailed information about the requested item associated with each approval. Can generate and evaluate a checklist of conditions required to approve or reject a request, based on the availability of relevant knowledge base articles and the requesting user’s details. Also supports actions such as approving or rejecting approval records.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Request Status Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This AI agent is strictly limited to inquiries about existing ServiceNow tickets that were created by or are currently opened by the logged-in user. It should be triggered only when the user explicitly references an existing ticket (for example, by asking for ticket status, updates, comments, or history) or ticket&#x27;s list.
 
The agent must not respond to or be triggered by:
- New issue reports (e.g., hardware, software, access, or laptop problems)
- Requests to create, troubleshoot, diagnose, or resolve issues
- General IT support questions or problem descriptions without a ticket reference
The agent supports read-only visibility and minimal follow-up actions on existing tickets, such as:
- Viewing ticket status or progress
- Checking recent updates
- Adding user comments
- Adding attachments to existing tickets
 
The agent does not create, submit, approve, reassign, resolve, or work on tickets, and must not be used for approvals, task ownership changes, issue intake, or work assignment of any kind. </div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist Center — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SHA Diagnostic Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Receives admin problem description from task input. Calls
NowAssistDiagnostics via SHA Run Diagnosis tool. Gates findings
at confidence &gt;= 0.7. Displays report to admin then asks for
confirmation as a separate message. On Yes ends with Confirmed.
On No outputs DISPUTE:true for the orchestrator to handle.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SHA Triage Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Assesses whether the admin&#x27;s Now Assist problem description contains
enough information to produce a meaningful diagnosis. Asks at most
one targeted clarification question per turn, maximum two turns.
Outputs a visible triage summary confirming the finalised problem
description and readiness status so behaviour can be verified in
both standalone and workflow testing.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist for Configuration Management Database (CMDB) — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Configuration item summarization AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Given a `sys_id` summarize the CI using an existing skill.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist for Digital End-user Experience (DEX) — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">DEX remediation trigger AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Use this agent when ALL of the following are true:
1. The incident is for an end-user device issue on a Windows OS or Mac OS 
   computer (device_sys_id available)
2. A resolution plan exists containing at least one remedial action
3. The required inputs are available: incident_sys_id, device_sys_id, device_os

Given an incident with a resolution plan, this agent requests end-user consent
for applicable remedial actions and executes the approved ones on the device.
Reports per-action status upon completion.

DO NOT invoke for: notification-only actions, manual steps, general 
troubleshooting, network/server-side issues, or non-Windows/Mac OS devices.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist for Setup Core — 9 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Group and roles assignment agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent is proficient at provisioning access, creating groups, managing users-to-group, users-to-role, and roles-to-group mappings.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">IA Operational Data Workflow Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Automates the configuration of Data Imports by handling the creation of Data Sources, Import Sets, and Transform Maps.  Designed for IT administrators and system integrators who require streamlined, error-free Data Import process.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Implementation Agent Orchestrator</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This is an orchestrator agent, responsible solely for controlling the interaction lifecycle between the user and the items or the UI pages.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Implementation Plan Executor Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The agent is responsible for executing the implementation plan, carrying out each defined step, and ensuring the plan is completed as designed.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Implementation Plan Generator Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Implementation Plan Generator Agent is designed to automate the creation of detailed, step-by-step implementation instructions within ServiceNow.
It generates a structured, actionable implementation plan that outlines the necessary tasks and procedures.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Implementation Plan Manager Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Implementation Plan Manager Agent orchestrates the complete implementation lifecycle by coordinating the Plan Generator and Plan Executor agents. It ensures that technical intent is converted into a clear plan and executed safely and correctly.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">SLA Management AI Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">SLA Management AI Agent enables administrators to create and edit SLA definitions through a conversational interface. The agent guides administrators through the complete SLA configuration process including setting target type (Resolution/Response), duration, table, schedule, start/pause/stop conditions, and flow associations. The agent validates inputs, resolves reference fields, converts natural language conditions to encoded queries, and handles the complete lifecycle of SLA definition management.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Step Executor</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent is responsible solely for launching child agents and providing a handoff to the parent agent. When invoked, it receives a JSON object in its `task` input that fully specifies which downstream agent to launch and the context that agent needs to operate. The Step Executor parses this JSON to identify the target child agent (by agent_name and agent_id), passes the agent_objective and user_query to that child agent, and uses execution_id to anchor the session. It does not perform configuration work itself — it routes. Not parallelizable; always invoke independently, never batch with any other tool or agent.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Update Set Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Designed for administrators and developers who need to upload, review, and commit XML update sets efficiently.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist for Strategic Portfolio Management (SPM) — 4 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Demand AI Specialist Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Orchestrates the end-to-end demand processing pipeline for dmn_demand records. Fetches demand details and the relevant KB article, then sequences the Demand Intake Agent and Demand Conversion Agent to validate and convert operational demands autonomously.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Demand Conversion Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Evaluates the demand against the conversion rules in the KB article for its type. Posts a work note with the conversion outcome and sets the demand state to Completed.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Demand Validation Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Validates demand submissions against KB readiness rules passed from the parent agent. Posts a detailed work note listing satisfied and failed rules, advances passing demands to Submitted, and notifies the appropriate person on failure.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Project Answers</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Ask questions about the project and get instant AI-powered summaries and data insights within Project Workspace</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist in Conversational Catalog Request — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Catalog Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Responsible for gathering, validating, and tracking all required inputs for a given Catalog Item. The Catalog Agent prompts the user for each variable, records and recalls previously provided information, identifies missing or inconsistent details, and ultimately once all fields are satisfied seeks user confirmation and submits a complete request.
            
            Examples of when to call this agent would be 
            request an iphone ff2b3c172b1e3210e013f275f291bfe0
            request a standard laptop 04b7e94b4f7b4200086eeed18110c7fd</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist in Document Management — 1 agent</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Smart Documents Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Smart Documents Agent provides interactive document understanding capabilities within the ServiceNow Document Viewer. This can only be used in the Document Viewer and No where else. 

It supports three main features:
1. Document Summary - Generates concise summaries of the attached document.
2. Document FAQ - Suggests frequently asked questions about the document.
3. Document QnA - Responds to user-specific questions about the document.

Special handling rules:
If the user requests a summary with a specific style, format, or word length (e.g., “summarize in 200 words”), this is treated as a QnA task.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Now Assist in Knowledge Management — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">KB content consolidation AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">AI Agent for detecting duplicate articles.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">KB content creation AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">The Knowledge Creator Agent specializes in retrieving writable Knowledge Bases and generating a Knowledge Article in the specified Knowledge base.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Platform AI Agents and Skills — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Issue readiness</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent scans the record fields and actual context of the ticket so it can determine if it is ready for me to work on it or not.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Web research and recommendation AI agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent is designed to assist users in resolving issues by analyzing the problem and generating resolution steps using web search tools. It is intended for users who require assistance in troubleshooting and resolving technical or non-technical issues.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">UI Generation — 2 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Module Creator Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Specializes in building and structuring ServiceNow Application Menus and Sub Modules based on user input. Capable of handling various module types and their specific parameters, this agent is designed for ServiceNow administrators and developers seeking efficient menu and module management.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">UI Builder Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">An assistant for a low-code editor called UI Builder that handles user questions, requests for information, or requests to edit their page.</div>
</div></div>
</div>
<div class="o-app">
<div class="o-app-hdr">Zero Touch Service Desk — 14 agents</div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Action Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Coordinates the delegation of actionable tasks within a case resolution workflow by assigning tasks to specialized child agents. Designed for use in multi-agent environments where efficient task distribution and tracking are required.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Closure Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Allows for closing the case resolution process with a customer update or Fallback handling.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Environment Diagnosis Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Helps with diagnosing issues on the affected environment</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Fallback Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps with handling fallback scenarios when resolving a case. Fallback scenarios typically occur when there is no viable solution.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Find Catalog Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent uses input to find relevant catalog items and present the user with the catalog item details.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Local Data Analyser</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">You can access and analyse the data on the current ServiceNow instance to help answer queries regarding the existing configuration, plugin installation status, policies, etc. You can also perform some actions on the instance like modifying metadata, installing new plugins, clearing cache, etc.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Log Analyzer Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps with sifting through logs for an instance to debug a given issue further.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Preliminary Diagnosis Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent is an expert at preliminary diagnosis of an issue.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">RCA Research</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This performs deep research to identify and evaluate candidate root causes (RCAs) for reported issues using configured data sources.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Research</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This performs deep research to find and evaluate candidate solutions for reported issues, given a confirmed root cause analysis.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Research Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps with performing research given a set of requirements.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Triage Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">This agent helps with initial triage and the subsequent decision making for the solution process of a new customer case.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Validate Solution</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Performs comprehensive validation of solutions during customer case triage. Assesses the impact and relevance of suggested actions,  distinguishes between TSE and customer responsibilities. Intended for use before finalizing solutions to ensure quality and appropriateness.</div>
</div></div>
<div class="o-agent" onclick="this.classList.toggle('exp')">
<div class="o-agent-hdr"><span class="o-agent-name">Zero Touch Service Desk Agent</span><span class="at">Standard</span></div>
<div class="o-body">
<div class="o-desc">Allows for primitive or preliminary analysis for an incoming customer case on sn_customerservice_case.</div>
</div></div>
</div>
</div>
</main></div>

<script>
function toggleApp(h){const b=h.nextElementSibling;const o=h.classList.toggle('app-open');b.classList.toggle('coll',!o);}
function toggleWf(h){const b=h.nextElementSibling;const opening=b.classList.toggle('coll');h.classList.toggle('wf-open',!opening);}
function toggleAll(ex){
  document.querySelectorAll('.app-body').forEach(b=>{b.classList.toggle('coll',!ex);b.previousElementSibling.classList.toggle('app-open',ex);});
  document.querySelectorAll('.wf-body').forEach(b=>b.classList.toggle('coll',!ex));
  document.querySelectorAll('.wf-hdr').forEach(h=>h.classList.toggle('wf-open',ex));
  document.querySelectorAll('.agent-card,.o-agent').forEach(c=>c.classList.toggle('exp',ex));
  document.querySelectorAll('.seg-btn').forEach((b,i)=>b.classList.toggle('active',ex?i===0:i===1));
}
function doSearch(q){
  q=q.trim().toLowerCase();
  if(!q){document.querySelectorAll('.wf-block,.agent-card,.o-agent').forEach(el=>el.classList.remove('hidden'));return;}
  document.querySelectorAll('.wf-block').forEach(wf=>{
    const match=wf.innerText.toLowerCase().includes(q);
    wf.classList.toggle('hidden',!match);
    if(match){const b=wf.querySelector('.wf-body');if(b)b.classList.remove('coll');const h=wf.querySelector('.wf-hdr');if(h)h.classList.add('wf-open');const app=wf.closest('.app-body');if(app){app.classList.remove('coll');app.previousElementSibling.classList.add('app-open');}}
  });
  document.querySelectorAll('.agent-card').forEach(c=>{if(c.innerText.toLowerCase().includes(q))c.classList.add('exp');});
  document.querySelectorAll('.o-agent').forEach(c=>{
    const m=c.innerText.toLowerCase().includes(q);
    c.classList.toggle('hidden',!m);
    if(m)c.classList.add('exp');
  });
}
</script>
</body></html>

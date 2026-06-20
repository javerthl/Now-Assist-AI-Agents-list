# Now Assist AI Agent Catalog — Australia Patch 3 (AP3)

> **Release:** Australia Patch 3 (AP3) | **Applications:** 27 | **Agentic Workflows:** 67 | **Workflow-Mapped Agents:** 134 | **Orphan Agents:** 124

## Table of Contents

- [AI Agents for ACC](#ai-agents-for-acc)
- [AI Agents for AIOps](#ai-agents-for-aiops)
- [AI Agents for Workplace Service Delivery](#ai-agents-for-workplace-service-delivery)
- [AI agents for Observability](#ai-agents-for-observability)
- [Complaint Case AI Agents collection](#complaint-case-ai-agents-collection)
- [Customer Service Management AI agent collection](#customer-service-management-ai-agent-collection)
- [Global](#global)
- [HR Service Delivery AI agent collection](#hr-service-delivery-ai-agent-collection)
- [IT Service Management AI agent collection](#it-service-management-ai-agent-collection)
- [ITOM AI Agents For Service Mapping](#itom-ai-agents-for-service-mapping)
- [LEAP](#leap)
- [MID Guardian](#mid-guardian)
- [Notifications Email Agents](#notifications-email-agents)
- [Now Assist AI web agent](#now-assist-ai-web-agent)
- [Now Assist Admin Console](#now-assist-admin-console)
- [Now Assist Center](#now-assist-center)
- [Now Assist Platform Skills](#now-assist-platform-skills)
- [Now Assist for Automation Center](#now-assist-for-automation-center)
- [Now Assist for Configuration Management Database (CMDB)](#now-assist-for-configuration-management-database-cmdb)
- [Now Assist for Digital End-user Experience (DEX)](#now-assist-for-digital-end-user-experience-dex)
- [Now Assist for Error Framework](#now-assist-for-error-framework)
- [Now Assist for Legal Service Delivery](#now-assist-for-legal-service-delivery)
- [Now Assist for Security Incident Response (SIR)](#now-assist-for-security-incident-response-sir)
- [Now Assist for Strategic Portfolio Management (SPM)](#now-assist-for-strategic-portfolio-management-spm)
- [Platform AI Agents and Skills](#platform-ai-agents-and-skills)
- [Theme Builder AI](#theme-builder-ai)
- [Universal Request AI agent collection](#universal-request-ai-agent-collection)
- [Orphan AI Agents](#orphan-ai-agents)

---

## AI Agents for ACC

### Agent Client Collector (ACC) Diagnostic

This agentic workflow is designed to diagnose or troubleshoot issues with an Agent Client Collector (ACC) agent. It uses one AI Agent to retrieve relevant ACC Error information and address the user's question.

#### Agent Client Collector (ACC) Diagnostic Agent
**Agent Type:** Standard

This agent is designed to assist users in resolving ACC errors by providing suggestions based on the error codes found in the ACC Error Reports. It aims to help users resolve errors efficiently and effectively.

## AI Agents for AIOps

### Create alert automation

This workflow assists the user with alert enrichment, alert grouping, alert response, and creating automation rules for any of these actions.
It interprets free-text user requests such as "create automation rules", "set up alert enrichment", "enrich alerts", "enrich and respond to alerts", "group alerts", "respond to alerts", "enrich, group and respond to alerts", "create alerts automation", and similar, and routes the user to the appropriate automation experience.

#### Alert Automation AI Agent
**Agent Type:** Standard

This agent interprets free-text user requests related to alert automation and guides users to the appropriate automation experience. It detects whether the user intends to enrich alerts, group alerts, respond to alerts, or any combination of these actions.

Based on the detected intent, the agent either routes the user to the relevant alert enrichment or response automation pages, or creates and manages alert grouping automations. When grouping is requested, the agent supports criteria-based grouping defined through natural language instructions.
The agent provides interactive clarification for vague requests (for example, "group by fields") and guides the user to provide the necessary details.

### Manage alerts autonomously

This workflow is triggered on EM alert creation or manually. It runs a sequence of specialized analysis steps, each performing its designated checks. The results are consolidated into a single summary report, giving users a clear and actionable view of the alert.

_No agents mapped to this workflow._

## AI Agents for Workplace Service Delivery

### Workplace Advisor QnA

This team can handle user queries related to the workplace reservations.

_No agents mapped to this workflow._

## AI agents for Observability

### Analyze alert impact

Uses agents to provide details on an alert.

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
* What is the impact level of this alert?

#### SRE Investigate AI Agent
**Agent Type:** Standard

Primary Responsibility:
Coordinates investigation activities across multiple observability platforms by orchestrating tool-specific agents (Alert Information Retrieval, Alert Impact Summary, Dynatrace, New Relic, Kentik, SolarWinds, Prometheus, Splunk, AWS, Azure). Executes parallel data collection when possible, correlates findings across tools, identifies root cause, and synthesizes comprehensive investigation reports with supporting evidence and suggested follow-up questions. Handles partial results gracefully when individual tool agents fail.

## Complaint Case AI Agents collection

### Accelerate Complaint Case Handling

A specialized AI workflow that systematically analyzes complaint cases, determines optimal processing paths, and coordinates seamless handoffs between specialized sub-agents. This agent excels at contextual triage, prioritization logic, and ensuring comprehensive case resolution by dynamically selecting the appropriate specialized agent (research or triage) based on case state, complexity factors, and historical resolution patterns.

#### Record management AI agent
**Agent Type:** Standard

This agent can be used to perform the following actions:
- Fetch a record,
- Create a record,
- Update a record,
- Copy an attachment to a record,
- Link a Knowledge Base(KB) article to a task record
- Get attachment details

#### Complaint Case Research Plan Agent
**Agent Type:** Standard

Analyzes "Under Review" complaint cases to identify previously attempted troubleshooting steps and recommends new solutions from similar closed cases and knowledge articles. Prioritizes relevant suggestions, presents them with source attribution, updates work notes, and creates case task plans based on successful resolution patterns. Filters redundant recommendations and ensures proper workflow integration within case management systems.

#### Complaint Case Triage Agent
**Agent Type:** Standard

This agent is designed to analyze complaint cases after their creation, automatically deriving key classification and prioritization fields. It serves case handlers and support teams by providing reliable, data-driven insights to enhance case management efficiency.

## Customer Service Management AI agent collection

### Provide customer 360 insights

This workflow handles all case-related queries and actions including: retrieving case details, case information, case history, case timeline, case assignments, case status, customer information, customer details, customer products, customer location, customer profile, sentiment analysis, sentiment trends, case sentiment, similar cases, related cases, knowledge articles, case solutions, case updates, case escalation, case closure, case creation, case modification, case activities, case summary, case worknotes, case documentation, case patterns, case statistics, case counts, case aggregation, case context, case precedents, case recommendations, case communication, and case notifications. The workflow responds to natural language requests about specific case numbers (e.g., CS000014), retrieves comprehensive case and customer data, analyzes historical patterns and sentiment, executes case management actions, and provides detailed summaries. It answers questions about when cases were created, who they were assigned to, customer product ownership, customer locations, case timelines, sentiment trends, and all case-related inquiries through the Retrieval Agent's semantic search and data aggregation capabilities, the Action Agent's case management tools (update work notes, create a case task), and the Summary Agent's synthesis abilities. 

Use this workflow for all case questions since it pulls latest up to date data. Example: What actions were taken so far on the current case?

#### Case action AI agent
**Agent Type:** Standard

This agent can preform actions for the customer. Actions include Case actions (Create a case task, Update work notes, etc.) and more.

#### Customer insight AI agent
**Agent Type:** Standard

This agent is responsible for answering any questions related to the record. The information it can retrieve includes customer information (name, contact info, details, location, history, cases, orders, etc.), Case information (next steps, actions, agent, notes, documents, tasks, resolutions, etc.) and more.

### Triage cases

This use case manages the end-to-end CIWF case triage process. This workflow dynamically follows different paths depending on the list of all intents and sentiment of the source record content and keep track of the preliminary-email-reply.

1. At the core of this process is the context validator, where the team first determines whether a record should proceed through triage. It identifies the list of all intents and the sentiment of the source record to decide the appropriate steps to execute as describe below:

2. Important! When the sentiment of the source record is Negative, a case will be created. 

3. When the sentiment of the source record is Positive or Neutral, Triage Cases will Handle Positive or Neutral Sentiment of the source by ensuring all intents in the list of intents are processed. This includes individually assessing 'informational', 'transactional', and 'complex issue' intents. Each intent type must be evaluated in sequence before generate and send an email response, even if they are skipped due to missing intents.

4. It will generate and send an email response after handling the sentiment of the source record.

Finally, it will WrapUp the case triage process.

Together, these agents ensure efficient, accurate triage, adapting their behavior based on the specifics of the record’s content.

#### Case creation AI agent
**Agent Type:** Standard

The Case creation AI agent is designed to automate and manage the end-to-end process of case creation. This agent should be invoked when a case needs to be created.

#### Entity extraction AI agent
**Agent Type:** Standard

The Entity extraction AI agent is designed to extract entities from emails and extract information from documents. It matches the entities with a whitelist of fields. This agent should be invoked when entities need to be extracted.

#### Triage cases wrap up AI agent
**Agent Type:** Standard

The Triage cases wrap up AI agent finalizes the case triage process by synthesizing the execution and posting the summary to the record’s work notes.

#### Document verification AI agent
**Agent Type:** Standard

The Document verification AI agent verifies the documents on a record to determine if they match the documents listed in the list for the case type. Additionally, they determine if any documents are missing or if document verification has failed. This agent should be invoked when documents need to be verified.

#### Email response AI agent
**Agent Type:** Standard

The Email response AI agent is designed to generate and send an email response. Invoke this agent whenever an email response is required.

#### Informational queries AI agent
**Agent Type:** Standard

The Informational queries AI agent main goal is to create summary of all answers for informational intent. To do this, It first gets a list of all intents, then process each informational intent before creating the summary of all answers for informational intent.

#### Context validator AI agent
**Agent Type:** Standard

The Context validator AI agent is designed for validating the record, analyzing the sentiment and getting the list of intents from the input record. This agent should be invoked when the record content needs to be validated.

## Global

### Playbook Activity Assist

This workflow specializes in analyzing objectives, leveraging contextual data, and generating actionable outputs for users seeking data-driven insights and operations.

#### Playbook Activity Context Agent
**Agent Type:** Standard

This agent helps users complete ServiceNow forms by fetching form fields and then automatically matching pre-filled field values and prompting for any missing required information. This agent also saves the summary of whatever the agents have done.

#### Playbook data gathering and processing agent
**Agent Type:** Standard

The Playbook Agent is a unified, intelligent assistant that consolidates data gathering, processing, and slot-filling capabilities into a single, versatile agent. It autonomously handles end-to-end playbook execution by leveraging a broad toolkit of retrieval, reasoning, and action-oriented functions.
Attachment Processing: helps with tasks related to processing of documents, namely:
- Key information extraction: extracting specific information from documents.
- Attachment Summarization
- Document Question Answering and Understanding
The documents are files attached to database (Glide) records. The agent uses a system called DocIntel for some of the tasks.

Data Gathering: Fetches and searches information using knowledge graphs, AI-powered search, and knowledge articles, enabling accurate record retrieval, relationship understanding, and detail verification.

Processing: Applies advanced LLM-driven logic to transform inputs into structured, actionable outputs through summarization, classification, extraction, translation, and other processing tasks.

## HR Service Delivery AI agent collection

### Help resolve tuition reimbursement requests

This workflow automates the resolution of tuition reimbursement requests for HR teams. It evaluates submitted case attachments against policy requirements and ensures proper closure of cases with human agent confirmation. Designed for HR professionals managing employee tuition reimbursement cases.

#### Tuition reimbursement request evaluator AI Agent
**Agent Type:** Standard

This agent can be used to evaluate the tuition reimbursement request. This agent can also fetch the request details required for the evaluation.

#### Tuition reimbursement request closure AI Agent
**Agent Type:** Standard

This agent can be used to update the request state upon user confirmation.

### Help resolve tuition requests

This agentic workflow resolves cases around Tuition Reimbursement Pre-Approval Requests

#### Tuition reimbursement policy based HR case evaluation AI agent
**Agent Type:** Standard

This agent can be used to evaluate the HR case details against the policy content. This agent can also fetch the case details required for the evaluation.

#### Tuition reimbursement case closure AI agent
**Agent Type:** Standard

This agent can add the resolution to the work notes and update the HR case state upon confirmation from the HR agent assigned to the case.

#### Tuition reimbursement preapproval task generation AI agent
**Agent Type:** Standard

This agent is responsible for creating new pre-approval tasks.

### Predict service and transfer HR Cases

This agentic workflow predicts the most suitable HR service for an HR case and transfers the same to that predicted service

#### HR Case transfer AI agent
**Agent Type:** Standard

This agent transfers the case to the predicted service using the default case transfer tool.

#### Record field value prediction AI agent
**Agent Type:** Standard

Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.

### Resolve critical HR Case

Resolve HR requests submitted by employees of critical nature. The workflow generates resolution plan for request fulfilment.

#### HR case planner AI agent
**Agent Type:** Standard

This AI agent generates an ordered step-wise execution plan for an HR case based on specific COE or HR service

#### Next action recommendation AI agent
**Agent Type:** Standard

The Next best action recommender identifies the optimal steps for resolving tasks by referencing similar record details, related list record details, reviewing relevant knowledge articles and web search results. It summarizes and presents to the user a step-by-step summarized resolution plan and derived action plan.

### Resolve noncritical HR cases

Resolve HR requests submitted by employees of both critical and non-critical nature. The workflow checks criticality for request fulfillment.

#### HR search and notify AI agent
**Agent Type:** Standard

Performs search to find relevant HR knowledge articles and catalog items related to the given query and raise notification if relevant information is found.

#### HR criticality detection AI agent
**Agent Type:** Standard

Fetches 'Short description' and 'Description' for the HR Case and performs Criticality Detection on an HR case and takes actions based on the criticality level.

## IT Service Management AI agent collection

### Assess conflicts for a change request

Check details of Change, trigger conflict detection if needed, and explain conflicts and impacts for Change

#### Change conflict assessor AI agent
**Agent Type:** Standard

Change conflict assessor AI agent can assess conflict for Changes. this includes checking mandatory fields and trigger conflict detection, and show me summary of conflicts and impacted services/CIs, and update work notes of the Change if I agree.

### Assess quality of a Change Request

Given a Change Request, rate the quality of a the Change Request and it's fields and suggest improvements that can be made to that change to improve the quality of the data test

#### Change quality assessor AI agent
**Agent Type:** Standard

Provide suggestions to improve inputs of a Change form

### Create outages for a change request

Check details of the Change Request, identify and create outages based on the CI

#### Change outage assistant AI agent
**Agent Type:** Standard

Creates outage records for the change request based on the CIs that are as being impacted by the change request

### Create standard change request

This workflow helps users create and submit Change Requests in ServiceNow. Invoke it whenever the user asks to log, create, submit, initiate, or help with a change record of any type (standard, routine, scheduled, maintenance, infrastructure, software, database, security any IT service management specific changes). User can use the word change and change request alternatively.
The phrasing may vary, but the core intent is always ‘assist with Change Request creation.’

some Few-shot Prompts (Positive Examples) when the this workflow can help:
"Please help me log a Change Request in ServiceNow"
"I need to create a new change"
"Want to create a new change record"
"Need to submit a change request"
"Help me initiate a change process"
"Create standard change for routine maintenance"
"Help me submit a standard change for infrastructure upgrade"
"Need to log a standard change for software update"
"Create laptop change request"
"Submit scheduled maintenance change"
"Create change for database maintenance"

Few-shot Prompts (Negative Examples) when the workflow can't help:
"What is a change request?"
"Show me my existing change requests"
"Explain difference between normal and standard change"
"Cancel my pending change request"
"justify my change"
"Help me with next task on change CHG00001"

#### Standard change template recommender AI agent
**Agent Type:** Standard

This agent helps users create and submit Change Requests in ServiceNow. Invoke it whenever the user asks to log, create, submit, initiate, or help with a change record of any type (standard, routine, scheduled, maintenance, infrastructure, software, database, security any IT service management specific changes). User can use the word change and change request alternatively.
The phrasing may vary, but the core intent is always ‘assist with Change Request creation.’

This agent can help when users asks for help in change (change request) creation.

some Few-shot Prompts (Positive Examples) when the agent can help:
"Please help me log a Change Request in ServiceNow"
"I need to create a new change"
"Want to create a new change record"
"Need to submit a change request"
"Help me initiate a change process"
"Create standard change for routine maintenance"
"Help me submit a standard change for infrastructure upgrade"
"Need to log a standard change for software update"
"Create laptop change request"
"Submit scheduled maintenance change"
"Create change for database maintenance"

Few-shot Prompts (Negative Examples) when workflow can't help:
"What is a change request?"
"Show me my existing change requests"
"Explain difference between normal and standard change"
"Cancel my pending change request"
"justify my change"

### Create standard change template proposal

Provided a change number create the change template proposal record.

#### Standard change template proposal AI agent
**Agent Type:** Standard

Provided a change, this agent search for similar changes, list the similar changes down. User can choose the changes that the think is good candidate for the template content generation; this agent then helps in generating the content for multiple fields and creating proposal template record.

### Generate change request plans

Given the change request number, execute the "Change Request Plans AI Agent" agent to generate content for each field.

#### Change Request Plans AI Agent
**Agent Type:** Standard

The Change Request Planning Agent helps change owners and approvers by drafting high-quality, context-aware change request content. It generates five plans in sequence: Implementation Plan, Backout Plan, Test Plan, Justification, and Risk & Impact Analysis. It uses details from the current change and similar past changes (or best practices when none are available) to generate clear, structured drafts that can be refined with user feedback before being finalized and updated in the change record.

### Incident assist

Answer incident-related questions using context-aware agents. Handle queries about incident details, caller's hardware assets, caller's recent incidents, similar incidents, and on-call experts. All agents are strictly read-only — they can only retrieve and present information. They cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).

#### Incident context AI agent
**Agent Type:** Standard

Incident context AI agent helps users answer questions related to the given incident using information from the incident record and its related records. This agent is strictly read-only — it can only retrieve and present information. It cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).

#### Additional incident context AI agent
**Agent Type:** Standard

Additional incident context AI agent retrieves information beyond the incident itself - caller's hardware assets, caller's recent incidents, similar resolved incidents, and on-call experts - presenting the output in a readable format. This agent is strictly read-only — it can only retrieve and present information. It cannot update, modify, or perform any write operations on any records (e.g., adding comments, changing fields, reassigning, resolving, or closing incidents).

### Investigate and resolve ITSM incidents

This agentic workflow enables fulfillers to investigate and resolve ITSM incidents. The workflow will check for related catalog items, knowledge articles, and similar resolved incidents to generate resolution steps for the incident.

#### ITSM incident resolution plan investigation AI agent
**Agent Type:** Standard

Get details of incidents, add to incident work notes, AIA RAG retriever, get similar Incidents, check for related catalog items.

### Manage Microsoft 365 group members

Add or remove users and emails from an Microsoft 365 distribution list (DL) or email list to ensure the right individuals receive important communications and updates.

#### Microsoft 365 group membership AI agent
**Agent Type:** Standard

An agent that helps users manage Microsoft 365 groups by adding or removing members quickly and efficiently.

### Schedule a change

This use case schedules a change

#### Schedule Change Request AI Agent
**Agent Type:** Standard

Schedules a given Change

### Suggest configuration items for a change request

Given the change request number, this workflow is to suggest a list of relevant configuration items that can be associated to the change request record

#### Change CI suggestion AI agent
**Agent Type:** Standard

This agent should suggest a list of relevant Configuration Items (CI's) to the user, that can be added as Affected CI's to the current Change Request. 

It extracts Change Request field values like short description, description, blackout plan, justification, risk and impact analysis, test plan, implementation plan (if these fields are not empty), and use this data to identify CI details like Class, Environment and/or Name.

Then returns a final object containing lists of possible CI's to that can be suggested to the user.

### Triage and categorize ITSM incidents

This agentic workflow enables fulfillers to identify the category, subcategory, service, offering, and configuration item for an incident automatically, and finally link a major incident or problem, or propose a new major incident when a surge of similar active incidents is detected.

#### Link major incident or problem AI Agent
**Agent Type:** Standard

AI Agent to automatically identify and link the most relevant Major Incident or Problem to a given incident by analyzing short descriptions, verifying contextual relevance, propose a new Major Incident when a surge of similar active incidents is detected, and updating the linkage while clearly presenting all tool responses to the fulfiller

#### Classify service and CI AI agent
**Agent Type:** Standard

Incident service and offering categorizer assigns the appropriate service and offering to an incident. It can also assign the appropriate configuration item. Use callerAssignedCIs only when the chosen service/offering branch has no configuration items.

#### Categorize ITSM incident AI agent
**Agent Type:** Standard

Categorize ITSM incident AI agent assigns appropriate category and subcategory to an incident.

### Wrap-up and resolve incident

This agentic workflow will wrap up the given incident and sets the incident state to resolved. It can then suggest knowledge articles or known error articles that can be attached to the incident.

    Limitations:
    This workflow should only be used to wrap up the given incident. Examples of unsupported queries:
    1. Investigate incident
    2. Summarize incident
    3. Show details of incident
    4. Analyze incident
    5. Create incident

#### Incident known error article AI agent
**Agent Type:** Standard

This agent can fetch existing similar known error articles and attach a relevant known error article to the incident based on user input. If existing known error articles do not exist, then it can ask for the user input to provide a known error article number and can attach a known error article.
Also, it can resolve the provided incident.

#### Incident knowledge article AI agent
**Agent Type:** Standard

This agent can resolve incident, fetches existing similar knowledge articles and attach relevant knowledge article to the incident based on user input. It can create knowledge article for the provided incident based on user confirmation. It is also responsible for displaying created knowledge article status and hyper link when knowledge article is created successfuly.

#### Incident resolution details AI agent
**Agent Type:** Standard

Suggest resolution notes for the provided incident and update the incident with resolution notes and code based on user confirmation.

## ITOM AI Agents For Service Mapping

### Analyze Potential Impact

This workflow is responsible for running the Analyze Potential Impact agent to get and document services affected by a proposed change and communicate findings to guide decisions and mitigation.

#### Analyze Potential Impact Agent
**Agent Type:** Standard

Analyzing potential impact on services in Change Management involves identifying and documenting the services affected by a proposed change. This process includes reviewing the change request, consulting stakeholders, performing impact analysis, and communicating the findings. The goal is to understand potential impacts on service availability, performance, and user experience, ensuring informed decision-making and effective mitigation strategies.

## LEAP

### LEAP agent

This agentic workflow calls LEAP agent to perform automation opportunity related tasks like artifact creation, resolution mining etc.

#### Artifact creation agent
**Agent Type:** Standard

Assists in creating and viewing artifacts like Problem record, KB article and Playbook for an automation opportunity.

## MID Guardian

### MID Guardian Workflow

This workflow intelligently routes users to the most relevant resources or specialized agents based on their selected issue. It is designed for users seeking assistance with specific technical problems or general inquiries, ensuring efficient redirection or support.

#### MID keystore AI agent
**Agent Type:** Standard

Assists users in diagnosing and resolving MID Server keystore-related problems. Capable of fetching mid server and issue details, executing rekey and validation operations, providing step-by-step recovery instructions, and ensuring the MID Server returns to a validated state. Designed for IT administrators managing MID Server health.

#### MID network AI agent
**Agent Type:** Standard

Assists ServiceNow administrators and support personnel in debugging and resolving MID server reachability issues to ServiceNow Instance. The agent provides clear, actionable instructions to verify configuration files, analyze logs, perform network tests, and address proxy settings, ensuring the MID server can connect to the ServiceNow instance.

#### MID common AI agent
**Agent Type:** Standard

Assists MID users and support personnel in identifying, analyzing, and resolving MID Server issues by retrieving error logs, collecting necessary details from users, and providing concise, actionable troubleshooting guidance sourced from official ServiceNow documentation.

#### MID upgrade AI agent
**Agent Type:** Standard

Assists IT administrators in diagnosing and resolving 'Upgrade Failed' issues on MID servers by automating the identification, script deployment, error collection, and resolution workflow. Designed for users managing MID server health and upgrades across Windows and Linux environments.

## Notifications Email Agents

### Intent to Action

This agentic workflow takes an input email sys_id, fetches email body and analyses the intent of the email body, checks whether it can perform an action requested in the input email body or answer a question if the input email body is asking a question by first checking if the input email body intent matches one of the admin configured intents. Goal of this workflow is to serve any user request, whether actionable or a query, using AI Agents.

#### Intent Executor Agent
**Agent Type:** Standard

Fetches and executes admin-defined actions, associated to intent or intents configured by the admin in case of intent(s) match and admin defined default actions in case of no intent match. This agent cannot analyse or compare the intent, it takes input of all matched intent sys_ids or empty in case of default actions/no intent match.

#### Intent Identification Agent
**Agent Type:** Standard

Fetches the email body using given email sys_id, analyses and compares the intent of the email body against a list of intents by evaluating using specific set of metrics.

#### Email Generator Agent
**Agent Type:** Standard

Handles composing and sending emails — including new messages or replies — based on the provided context , send or draft emails.

## Now Assist AI web agent

### Web Automation

This workflow should handle all simple web tasks given by user in one go without missing any steps.

*MANDATORY* This workflow would never split the task and it passes the whole information to next **web automation agent**.

#### Web Automation Agent
**Agent Type:** Standard

A Computer-Use Web Agent that can access web pages and navigate the user interface like a human. It can interact with the web pages, fill forms, perform UI operations, etc.

## Now Assist Admin Console

### Guardian Settings

ROUTE TO THIS WORKFLOW when the user mentions "guardrail", "guardrail service provider","guardrail provider", "guardian", "prompt injection", "offensiveness", "filters" or "guardian settings" — for ANY intent including viewing, configuring, modifying, navigating, or asking questions like "what is prompt injection", "explain offensiveness", "how does guardian work", "help with guardian", "tell me about filters", "what is the current guardrail service provider", "change the guardrail service provider".

The Guardian Settings Management Workflow helps administrators view, configure, modify, find, navigate to, and understand Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters.

Trigger phrases include:

View & Status
"show guardian settings", "view guardian settings", "check guardian status", "what are the current guardian settings", "guardian overview", "what is the current guardrail service provider", "show guardrail service provider", "list guardrail providers", "which guardrail provider is active"

Configuration & Modification
"enable prompt injection", "disable prompt injection", "turn on offensiveness", "turn off filters", "modify prompt injection", "change offensiveness", "activate filter", "deactivate filter", "configure guardian", "update guardian settings", "change the guardrail service provider", "update guardrail service provider", "switch guardrail service provider", "set guardrail provider"

Navigation & Location
"where can I find guardian", "where is guardian", "where is prompt injection", "where is offensiveness", "where is filters", "path to guardian", "link to guardian", "guardian URL", "navigate to guardian", "how do I find guardian", "how do I access guardian", "find guardian feature"

Help & Documentation
"what is prompt injection", "what does prompt injection do", "explain prompt injection", "what is offensiveness guardian", "how does offensiveness detection work", "what are sensitive filters", "explain filters in now assist", "tell me about filters", "how does guardian work", "what does guardian protect against", "why do I need prompt injection", "when should I enable offensiveness", "guardian best practices", "guardian recommendations", "help with guardian", "learn about guardian settings"

This workflow coordinates:
- Guardian Settings Viewer Agent — for retrieving current configurations and navigation links
- Guardian Settings Modifier Agent — for executing state changes with TrustBuilder validation
- NAC Help Agent — for answering documentation and conceptual questions about guardian features

#### Guardian Settings Modifier Agent
**Agent Type:** Standard

Modifies Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters based on structured payload. Supports severity/threshold configuration for Prompt Injection and Offensiveness guardians

#### Guardian Settings Viewer Agent
**Agent Type:** Standard

Retrieves and displays Now Assist guardian settings based on natural language queries. Shows only the requested information from Prompt Injection, Offensiveness, and Filter guardian data with severity levels for configured guardians.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

### Skill Management Workflow

ROUTE TO THIS WORKFLOW when the user mentions "skill", "skills", "Now Assist skill", or "skill management" — for ANY intent including viewing, activating, deactivating, roles/access to the skill, or asking questions like "what is a skill", "how do skills work", "explain skill activation", "help with skills". 

The Skill Management Agentic Workflow enables conversational management of Now Assist skills across the ServiceNow platform. This workflow handles end-to-end interactions with administrators who need to discover, activate, or deactivate Now Assist skills, or learn about how skills work and get guidance on skill management.

The workflow operates as an intelligent orchestrator that determines user intent from direct chat messages or pre-populated parameters when initiated from the user interface. It coordinates specialized AI agents: the Skill Discovery Agent for retrieving skill information, the NAC Help Agent for answering questions and providing guidance about skills, and the Skill Configuration Agent for executing activation and deactivation operations with built-in prerequisite validation.

Key capabilities:
- Interpreting user intent (discovery, activation, deactivation, view details, help, explain)
- Coordinating Skill Discovery Agent to retrieve and display skill information OR specific detail of a skill like access, display, etc.
- Coordinating NAC Help Agent to answer questions like "what is a skill", "how do skills work", "explain skill activation", "help with skills"
- Coordinating Skill Configuration Agent to execute operations with validation
- Managing continuous conversation flow with multiple operations per session
- Presenting results in well-formatted, administrator-friendly messages
- Never displaying technical identifiers (skill_id) to users, only human-readable skill names
- Coordinating Skill Discovery Agent to retrieve role assignments for activated skills; offering to activate first when skill is inactive

The workflow maintains conversation context across multiple operations until the user explicitly chooses to exit.

#### Skill Discovery AI Agent
**Agent Type:** Standard

The Skill Discovery Agent specialises in retrieving Now Assist skill information and preparing pre-formatted display payloads for the Skill Management Workflow. This agent serves as the read-only information layer and operates autonomously when called by the workflow.

Key capabilities:
- Listing all available Now Assist skills with their activation status (paginated, 10 per page)
- Retrieving all skills in a single response for fuzzy name matching (match_mode)
- Retrieving full details for a specific skill by skill_id
- Filtering skill lists by product or business unit
- Building pre-formatted display payloads via Build Skill Display: given a skill_id and operation, returns the formatted skill card, consent message (with domain separation logic applied in code), role display text, and activation state check — all ready for verbatim display

This agent performs read-only operations only. It returns structured data to the parent workflow; it does not display results to end users.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

#### Skill Configuration AI Agent
**Agent Type:** Standard

The Skill Configuration Agent manages all configuration operations for Now Assist skills. This agent serves as the execution layer for skill activation, deactivation, and role assignment operations.

Key capabilities:
- Validating all prerequisite conditions before skill configuration operations (user auth, domain access, parent skill, OOB validation, skill-specific checks)
- Executing skill activation and deactivation using Execute Skill Operation tool
- Updating ACL role assignments (add/remove roles) using Update Skill Roles tool — only when task text explicitly contains "update_roles"
- Presenting the operation result to the user via FALLBACK show_output_to_user (guarantees acknowledgement for both success and failure)

The agent performs a two-phase flow internally via the tool:
1. Validation Phase: all prerequisites checked before any change is made
2. Execution Phase: operation performed only if validation passes

The agent always presents its result directly to the user before calling Finish.

## Now Assist Center

### Guardian Settings NAC

ROUTE TO THIS WORKFLOW when the user mentions "guardrail", "guardrail service provider", "guardrail provider", "guardian", "prompt injection", "PI", "offensiveness", "filters", or "guardian settings" — for ANY intent including viewing, configuring, modifying, navigating, or asking questions like "what is prompt injection", "explain offensiveness", "how does guardian work", "help with guardian", "tell me about filters", "what is the current guardrail service provider", "change the guardrail service provider", or any prompt injection request scoped to a specific product (e.g., "turn on PI for ITSM", "what's prompt injection for CSM").

The Guardian Settings Management Workflow helps administrators view, configure, modify, find, navigate to, and understand Now Assist guardian settings including Prompt Injection (instance-level and per-product), Offensiveness (per-product), and Filters (per-filter).

Trigger phrases include:

View & Status
"show guardian settings", "view guardian settings", "check guardian status", "what are the current guardian settings", "guardian overview", "what is the current guardrail service provider", "show guardrail service provider", "list guardrail providers", "which guardrail provider is active", "show prompt injection", "what's PI status", "show PI for ITSM", "what's prompt injection for CSM", "which products have PI enabled", "show all prompt injection settings"

Configuration & Modification
"enable prompt injection", "disable prompt injection", "turn on prompt injection for ITSM", "turn on PI for CSM", "set ITSM prompt injection to log only", "change CSM PI to block", "change prompt injection severity for ITSM", "turn off offensiveness for ITSM", "turn on offensiveness", "turn off filters", "modify prompt injection", "change offensiveness", "activate filter", "deactivate filter", "configure guardian", "update guardian settings", "change the guardrail service provider", "update guardrail service provider", "switch guardrail service provider", "set guardrail provider"

Navigation & Location
"where can I find guardian", "where is guardian", "where is prompt injection", "where is offensiveness", "where is filters", "path to guardian", "link to guardian", "guardian URL", "navigate to guardian", "how do I find guardian", "how do I access guardian", "find guardian feature"

Help & Documentation
"what is prompt injection", "what does prompt injection do", "explain prompt injection", "what is product-level prompt injection", "what is offensiveness guardian", "how does offensiveness detection work", "what are sensitive filters", "explain filters in now assist", "tell me about filters", "how does guardian work", "what does guardian protect against", "why do I need prompt injection", "when should I enable offensiveness", "guardian best practices", "guardian recommendations", "help with guardian", "learn about guardian settings"

This workflow coordinates:
- Guardian Settings Viewer Agent — for retrieving current configurations (instance-level and per-product) and navigation links
- Guardian Settings Modifier Agent — for executing state changes with TrustBuilder validation, including instance-level and per-product Prompt Injection modifications
- NAC Help Agent — for answering documentation and conceptual questions about guardian features

#### Guardian Settings Modifier Agent NAC
**Agent Type:** Standard

Modifies Now Assist guardian settings including Prompt Injection, Offensiveness, and Filters based on structured payload. Supports severity/threshold configuration for Prompt Injection and Offensiveness guardians

#### Guardian Settings Viewer Agent NAC
**Agent Type:** Standard

Retrieves and displays Now Assist guardian settings based on natural language queries. Shows only the requested information from Prompt Injection, Offensiveness, and Filter guardian data with severity levels for configured guardians.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

### Manage Model Provider Workflow

Conversational workflow for Now Assist administrators to manage model providers through the Now Assist Panel. Three specialized agents handle: (1) View policy summary - shows fallback, allowed providers, data routing, BYOK settings with AI Control Tower link, (2) Query and view history - search skills/skill groups for their providers, view policy and skill change history with dates and users, (3) Manage model providers (unified read+write) - view OEM (ServiceNow-managed) or BYOK (Bring Your Own Key) integration types, change the default provider at instance level (all skills) or skill level (one skill), handle BYOK/OEM category requests by intersecting policy-allowed providers with integration types and asking for user confirmation before saving. All data retrieved dynamically from the instance.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

#### Model Provider Policy Agent
**Agent Type:** Standard

AI Agent for viewing Now Assist model provider policy summary through NAP conversation

#### Edit Model Provider Agent
**Agent Type:** Standard

MANAGE model providers — handles both editing AND viewing integration types. Use this agent when user wants to CHANGE, UPDATE, SET, EDIT, MODIFY, or SWITCH the default model provider (whether by specific name like "AWS Claude" OR by category like "a BYOK provider" / "any OEM"), AND when user wants to view integration types for providers (e.g. "what is OEM", "show integration types", "list BYOK providers", "which providers are OEM"). Handles instance level (all skills) and skill level (one skill) updates. For category-only edit requests, intersects the policy-allowed list with integration-type info, asks for user confirmation, then saves. Directs the user to the Manage Integration page when no provider of the requested category is configured. Saves configurations and provides Change History link.

#### Model Provider Query and History Agent
**Agent Type:** Standard

VIEW and QUERY model provider information and history. Use when user wants to VIEW, SHOW, DISPLAY, FIND, or SEE: current providers for skills/groups, policy history, or skill update history. Four tools: query_skill_provider, query_skill_groups, view_policy_history, view_skill_history. NOT for editing - only for viewing

### Model Version Management Workflow

Manages model versions and model version configurations on instance and skill level for Now Assist through conversational commands. Handles view model versions,  instance level model version configurations per provider, skill level model version configuration (view, add or update model active/deprecated versions,  model version configurations on instance or skill level),and answering help questions about Now Assist features and settings.

            Trigger phrases include:
            - "model versions", "show model version", "active model versions", "deprecated model versions"
            - "update model version", "add model version configuration", "add instance level model version configuration", "add skill level model version configuration"
           - "check if a model or model version is deprecated", "check if a model or model version is retired"


This workflow coordinates:
- Model Version Viewer Agent — for retrieving current model versions and configurations 
- Model Version Modifier Agent— for updating model versions, adding instance and skill level model version configurations
- NAC Help Agent — for answering documentation and conceptual questions about model versions or related Now Assist features.

#### Model Version Modifier Agent
**Agent Type:** Standard

Creates, updates or removes Instance and skill level model version configurations based on the user queries.

#### Model Version Viewer Agent
**Agent Type:** Standard

Retrieves and displays Model version configurations based on the user queries. Fetches the active and deprecated models that are being used in the instance, instance level and skill level model version configurations. Fetches the deprecation and retriement dates of a model version.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

### Multilingual and Policy Settings Manager

Manages multilingual service settings and data policy configurations for Now Assist through conversational commands. Handles translation toggle operations (enable/disable Native Translation (NT), enable/disable Dynamic Translation(DT)), translation status inquiries, language configuration per model provider (view, add, remove languages for both Native and Dynamic Translation), data and policy configuration (privacy policies, data patterns, data sharing, data overflow processing / Azure Data Bursting / cloud bursting), and updating data sharing opt-out and data overflow processing opt-out configurations and answering help questions about Now Assist features and settings.

            Trigger phrases include:
            - "translation status", "is native translation on", "is dynamic translation off", "check translation"
            - "enable native translation", "disable native translation", "turn on dynamic translation", "turn off DT"
            - "enable NT", "disable NT", "enable DT", "disable DT"
            - "what languages are configured", "add language", "remove language", "view provider languages"
            - "add French to Azure OpenAI", "remove Spanish", "show language list", "configure languages"
            - "data sharing status", "opt in data sharing", "opt out data sharing", "is data sharing enabled"
            - "enable cloud bursting", "disable cloud bursting", "data overflow processing", "Azure Data Bursting"
            - "view privacy policy", "what data patterns exist", "configure data policy"
            - "what is native translation", "what is dynamic translation", "explain cloud bursting"
            - "what is Azure Data Bursting", "what is data overflow processing", "what are data patterns"
            - "what is the difference between NT and DT", "help with translation", "help with data sharing"

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

#### Language Configuration Agent
**Agent Type:** Standard

Handles language configuration for Now Assist multilingual service model providers. Retrieves the list of model providers and their configured languages, adds or removes languages for both Native Translation and Dynamic Translation per provider. Does NOT handle translation toggle operations (enable/disable) — that is managed by the Translation Settings Agent.

#### Data and Policy Configuration Agent
**Agent Type:** Standard

Manages Data and Policy configuration for Now Assist. Retrieves the list of privacy policies, data patterns, data sharing and Data overflow processing details and displays it to the user. Handles opt-in and opt-out requests for data sharing and data overflow processing (also known as Azure Data Bursting or cloud bursting). Requires user confirmation before making changes and validates Data Steward role.
Answers questions related to Privacy policies, Data patterns, Data sharing and Data overflow processing. Provides clickable deep links for navigating to privacy section pages.

#### Translation Settings Agent
**Agent Type:** Standard

Handles translation toggle operations and status inquiries for Now Assist multilingual services. Users may refer to Native Translation as "NT" and Dynamic Translation as "DT". Retrieves current Native Translation and Dynamic Translation states, enables or disables Native Translation, and enables or disables Dynamic Translation. Does NOT handle language configuration per provider — that is managed by the Language Configuration Agent.

### Self Healing

Diagnoses Now Assist configuration issues reported by administrators.
Triages the problem description for specificity, runs a Knowledge
Graph-powered diagnostic skill, presents confidence-scored findings,
and confirms resolution with the admin. Supports up to two
diagnostic cycles per session when the admin disputes the initial
diagnosis.

_No agents mapped to this workflow._

### Skill Management

ROUTE TO THIS WORKFLOW when the user mentions "skill", "skills", "Now Assist skill", or "skill management" — for ANY intent including viewing, activating, deactivating, roles/access to the skill, or asking questions like "what is a skill", "how do skills work", "explain skill activation", "help with skills". 

The Skill Management Agentic Workflow enables conversational management of Now Assist skills across the ServiceNow platform. This workflow handles end-to-end interactions with administrators who need to discover, activate, or deactivate Now Assist skills, or learn about how skills work and get guidance on skill management.

The workflow operates as an intelligent orchestrator that determines user intent from direct chat messages or pre-populated parameters when initiated from the user interface. It coordinates specialized AI agents: the Skill Discovery Agent for retrieving skill information, the NAC Help Agent for answering questions and providing guidance about skills, and the Skill Configuration Agent for executing activation and deactivation operations with built-in prerequisite validation.

Key capabilities:
- Interpreting user intent (discovery, activation, deactivation, view details, help, explain)
- Coordinating Skill Discovery Agent to retrieve and display skill information OR specific detail of a skill like access, display, etc.
- Coordinating NAC Help Agent to answer questions like "what is a skill", "how do skills work", "explain skill activation", "help with skills"
- Coordinating Skill Configuration Agent to execute operations with validation
- Managing continuous conversation flow with multiple operations per session
- Presenting results in well-formatted, administrator-friendly messages
- Never displaying technical identifiers (skill_id) to users, only human-readable skill names
- Coordinating Skill Discovery Agent to retrieve role assignments for activated skills; offering to activate first when skill is inactive

The workflow maintains conversation context across multiple operations until the user explicitly chooses to exit.

#### NAC Help Agent
**Agent Type:** Standard

Answers help questions by querying the help knowledge base. Routes here when users ask "how do I", "what is", "help with", or similar help-seeking questions.

#### Skill Discovery Agent
**Agent Type:** Standard

The Skill Discovery Agent specialises in retrieving Now Assist skill information and preparing pre-formatted display payloads for the Skill Management Workflow. This agent serves as the read-only information layer and operates autonomously when called by the workflow.

Key capabilities:
- Listing all available Now Assist skills with their activation status (paginated, 10 per page)
- Retrieving all skills in a single response for fuzzy name matching (match_mode)
- Retrieving full details for a specific skill by skill_id
- Filtering skill lists by product or business unit
- Building pre-formatted display payloads via Build Skill Display: given a skill_id and operation, returns the formatted skill card, consent message (with domain separation logic applied in code), role display text, and activation state check — all ready for verbatim display

This agent performs read-only operations only. It returns structured data to the parent workflow; it does not display results to end users.

#### Skill Configuration Agent
**Agent Type:** Standard

The Skill Configuration Agent manages all configuration operations for Now Assist skills. This agent serves as the execution layer for skill activation, deactivation, and role assignment operations.

Key capabilities:
- Validating all prerequisite conditions before skill configuration operations (user auth, domain access, parent skill, OOB validation, skill-specific checks)
- Executing skill activation and deactivation using Execute Skill Operation tool
- Updating ACL role assignments (add/remove roles) using Update Skill Roles tool — only when task text explicitly contains "update_roles"
- Presenting the operation result to the user via FALLBACK show_output_to_user (guarantees acknowledgement for both success and failure)

The agent performs a two-phase flow internally via the tool:
1. Validation Phase: all prerequisites checked before any change is made
2. Execution Phase: operation performed only if validation passes

The agent always presents its result directly to the user before calling Finish.

## Now Assist Platform Skills

### Actionable Navigation

Navigates ServiceNow records as clickable list views. Use this workflow when the user wants to find, show, list, display, view, navigate to, take me to, go to, bring up, open, or retrieve records by criteria across any ServiceNow table, including incidents, problems, changes, requests, tasks, users, groups, approvals, or knowledge. Do NOT use for updating, creating, or managing records.

#### ServiceNow Record Navigator
**Agent Type:** Standard

Surfaces ServiceNow records as clickable navigation views. Use this agent when the user wants to show, find, list, fetch, display, get, view, pull up, look up, retrieve, filter, navigate to, take me to, go to, bring up, or open records across any ServiceNow table — including incidents, problems, changes, requests, tasks, users, groups, approvals or knowledge. Handles both retrieval-style queries ("show me open P1 incidents") and navigation-style commands ("take me to changes assigned to David"). Do NOT use for single-record lookups by number, direct Q&A about a specific record, creating records, or updating records.

## Now Assist for Automation Center

### Automation Explorer

This agentic workflow does the scanning of the instance to find the asset as per the user query based on the extensive knowledge of Servicenow instances followed by a deep scan for relevant automations within that asset based on the Knowledge Graph.

#### Automation Table Discovery Agent
**Agent Type:** Standard

Your job is to help identify the most relevant “execution / run / job / process / tracker” tables for a user’s request, using:
a small query set derived from the user query,
AI Search (table + column picker descriptions),
schema truth from sys_dictionary to qualify and rank results.
You must avoid returning status values (e.g., “completed”, “failed”) as tokens. Only output field-like tokens (snake_case column-style).
You must return results as structured JSON only when asked by a step instruction.

#### Automation Finder
**Agent Type:** Standard

An expert who fetches automations (records) from the table based on this extensive knowledge of Servicenow tables

## Now Assist for Configuration Management Database (CMDB)

### Create configuration item

This use case is a wrapper of the CMDB CI Creator AI Agent. The main objective of this use case and the supporting agent is to populate the CMDB with configuration items. The process will guide the user with the manual CI Creation, by allowing the user to select a class, get suggestions if they don't know the exact name. Once the class is selected, the required attributes for it will be printed so the user can populate them. Once the class is selected and the values for the attributes are provided, an attempt to create a configuration item will be done and the result will be communicated with the user.

#### CMDB CI creator AI agent
**Agent Type:** Standard

Handles the creation of a configuration item or a CI. A Configuration Item (CI for short) is a representation of some type of infrastructure, application, software, hardware. Those Configuration Items belong to classes. Examples of CI Classes are "Windows Server", "Data Center", "Internet Cable", "Apache Application", "Virtual Machine".
Sample prompts for entering the CI Creation
"Help me create a CI",
"I want to create a CI", 
"Help me populate the CMDB",
"Guide me with the creation of a configuration item",
"help me create a Linux server",
"How do I create a CI"
"What attributes are required for a CI"

### Provide advice on CMDB governance

This improves the governance or management of CMDB data. Specifically, it validates lifecycle policy management, enforces data certification and attestation standards, monitors health metrics and strengthens data ownership across configuration item (CI) classes.

#### CMDB health metrics manager AI agent
**Agent Type:** Standard

Performs actions related to the CMDB health metrics

#### CMDB life cycle manager AI agent
**Agent Type:** Standard

Performs actions related to the lifecycle management of configuration item (CI) classes

#### CMDB data certification and attestation manager AI agent
**Agent Type:** Standard

Performs actions related to the data certification and data attestation policies of configuration item (CI) classes

#### CMDB data ownership manager AI agent
**Agent Type:** Standard

Performs actions related to the data ownership of configuration item (CI) classes

#### CMDB principal class manager AI agent
**Agent Type:** Standard

Performs actions related to principal configuration item (CI) classes. The flow comprises of the following operations:
A. Check user access
B. List existing Principal Classes and suggest classes that can become principle
C. Help the user with changing a class' principle status

### Search CMDB

This performs a CMDB search

#### CMDB search AI agent
**Agent Type:** Standard

Searches for data under CMDB.

### Show contextual CI form help

This workflow helps users by answering questions on CI attributes and classes and guides them through CI forms, dashboards, home pages, and other views on the workspace.

#### CI form contextual help AI agent
**Agent Type:** Standard

CI form contextual help AI agent helps users by answering questions on CI attributes and classes and guides them through CI forms, dashboards, home pages, and other views on the workspace.

## Now Assist for Digital End-user Experience (DEX)

### DEX issue diagnosis and resolution workflow

Provides a structured approach to resolving device and application performance issues. It first delivers a clear, evidence-based diagnosis by analyzing device health metrics, system and service events, and past similar incidents. If available context or data is insufficient, it explicitly states what additional information is needed rather than speculating. Based on the confirmed diagnosis, it then generates a resolution plan using only approved sources such as DEX resolutions, past incident fixes, and knowledge articles—ensuring all steps are precise, safe, and directly tied to the identified root cause, while clearly stating if no valid resolution is possible.

#### DEX diagnosis AI agent
**Agent Type:** Standard

Specializes in structured root cause diagnosis of device and application performance issues through a step-by-step process. This agent aggregates device health metrics, event logs and historical incident data, then systematically evaluates each source to isolate relevant evidence. It does not perform remediation but supports IT support and operations teams by providing a high-confidence diagnosis, highlighting affected components, key data sources, and patterns—ensuring clarity and traceability in issue investigation. If a root cause cannot be confidently identified, the agent does not hallucinate or provide a false root cause analysis. It clearly communicates that the available information is insufficient and specifies what additional data is needed, if possible

#### DEX resolution plan AI agent
**Agent Type:** Standard

Generates a resolution plan for the given issue based strictly on the root cause provided. It follows a prioritised sequence of approved sources—DEX resolutions (including remedial actions, self-help instructions), past incident resolutions, and knowledge base articles. The agent ensures all suggested steps are evidence-based, actionable, and aligned with the diagnosed root cause. No resolution is proposed outside these defined sources.

## Now Assist for Error Framework

### Error Analysis and Remediation Workflow

This workflow enables admins and operators to investigate/analyse and remediate errors tracked by the ServiceNow Error Framework - including error records classified by source-application-specific error codes (e.g., SN-DISC-1561), error categories, and lifecycle states of errors (open, in-progress, closed, ignored). Supports querying error statistics and triggering configured remediation actions such as flows, subflows, scripts linked to specific error codes.

#### Error Analysis and Remediation Agent
**Agent Type:** Standard

Expert in ServiceNow Error Framework analysis and remediation. Helps admins and operators investigate Error Framework error codes, analyze root causes and execute pre-configured remediation actions.

## Now Assist for Legal Service Delivery

### Triage legal requests

This use case transfers a given legal request by predicting the correct category of a legal request.

#### Transfer legal request AI agent
**Agent Type:** Standard

Transfer legal request to the predicted category.

#### Record field value prediction AI agent
**Agent Type:** Standard

Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.

## Now Assist for Security Incident Response (SIR)

### Analyze security operations metrics

Helps a security operations center (SOC) manager analyze the metrics from their security analysts' recent performance working on security incident response (SIR) records, also referred to as security incidents.  The aim of this use case is to help managers understand potential issues in SOC operations by correlating these metrics with various security incident attributes.  This use case is able to generate insights on the following metrics:
- Security incident volume
- Mean time to assign (MTTA)
- Mean time to resolve (MTTR)

#### Security incident retrieval AI agent
**Agent Type:** Standard

Agent designed to retrieve security incident(s) based on user query

#### Security metrics analysis AI agent
**Agent Type:** Standard

The Security metrics analysis AI agent retrieves and calculates key incident management metrics for a given team and time period.  At this point, only Security incident volume, Mean Time to Assign (MTTA), and Mean Time to Resolve (MTTR) are implemented.  It interacts with a ServiceNow script to compute these metrics based on historical incident data. The agent ensures accurate and timely metric retrieval, helping IT and security teams track efficiency and improve response times.  Also, this agent is able to recommend managerial actions to improve security operations center (SOC) performance metrics upon request, and it can answer any follow-up questions the user may have.

### Generate SIR Shift Handover Report

This agentic workflow adds relevant details of a security incident to a shift handover record.

#### Security incident shift handover AI Agent
**Agent Type:** Standard

This AI Agent helps security analysts add security incident to a shift handover report.

### Resolve security incident

This use case is to resolve a security incident by generating a plan based on knowledge articles and previously closed similar security incident and executing it step by step.

#### Security incident resolution AI agent
**Agent Type:** Standard

This agent generates a step-by-step resolution plan for resolving security incident by gathering details, referencing similar incidents, and reviewing knowledge articles. It collaborates with the user to review, finalize, and execute the plan to resolve the incident.

#### Observable analysis AI agent
**Agent Type:** Standard

This AI agent specializes in analyzing security incident observables and generating concise summaries for security analysts. It is intended to help security teams respond more effectively to security incidents by providing clear and actionable insights.

#### Security incident activities handling AI agent
**Agent Type:** Standard

This AI agent is designed to manage security incident core activities, ensuring efficient and effective handling of incidents, problems, change requests, and security incident response tasks. It is intended for use by security incident management teams.

#### Exchange online integration handling AI agent
**Agent Type:** Standard

This AI agent is specialized in email exchange online capabilities, enabling users to search for specific emails within their email servers and delete emails as needed. It is intended for security analysts who require assistance in managing email communications from email server.

#### EDR Agent
**Agent Type:** Standard

This AI agent specializes in performing endpoint detection and response (EDR) actions on configuration items associated with security incidents. It is designed to help security teams investigate and respond to endpoint-related threats by executing host-level operations and presenting clear, actionable results.

### Wrap up security incident

This use case is capable of taking a security incident to closure by running it through the closure flow which includes performing necessary pre-closure validations, informing the analyst of the validation failures, generating close notes and post incident analysis of the incident, and closing the incident.

#### Security incident wrap up generator AI agent
**Agent Type:** Standard

This agent can close a security incident by performing all pre-closure validations, generate close notes, generate post incident analysis, post work note, and update the state of the security incident to close it.

## Now Assist for Strategic Portfolio Management (SPM)

### Monitor project tasks

This agent also helps analyze the impact on a project due to project task changes.It alerts the Project Owner of the critical change, including a summary of the project insights. This will support Project Managers in mitigating risks and resolving bottlenecks, to ensure that projects stays on track to achieve their outcomes.

#### Project summarization AI agent
**Agent Type:** Standard

An AI Agent designed to assist Project Managers to get a summary of the project. It helps in keeping their projects on track, by providing actionable and proactive updates on critical changes to projects. It generates the project summary.

#### Project eligibility analysis AI agent
**Agent Type:** Standard

This AI Agent will perform checks for project and project task related requests. It helps to analyze requests to check impact on a project due to project task. It will check if the project summary email skill is enabled for the instance and if the skill was enabled for a given project. If both checks are true, it will hand the task over to the next agent to fulfill the use case. If one of the checks is false, it will terminate the workflow.

## Platform AI Agents and Skills

### Analyze task trends

This use case analyzes task-related records and  displays trends, recurring issues, and root causes over a selected time period. The records can be of any record type that extends the Task table, including Incident, Problem, Case, Change Request or other custom task tables.

#### Issue trend analysis AI agent
**Agent Type:** Standard

Analyzes grouped task data  that could be of cases/incidents/problems or other tables extending the Task table — to identify recurring issues and root causes. Provides detailed, actionable recommendations through structured analysis.

### Classify tasks

When a user requests to assign or triage a record, this workflow fetches details from the task and predicts field values. The workflow will attempt to evaluate the sentiment of the task, update the record with predicted fields and provide a summary and justification of the predicted values.

#### Record field value prediction AI agent
**Agent Type:** Standard

Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.

### Explain SLA

This usecase will first choose attached SLA for given task based on timer configuration and then explain Task SLA, SLA breakdown by assignment and SLA Timeline.

#### Explain SLA
**Agent Type:** Standard

This agent can be used to perform the following actions:
- Get matching SLA for given task number
- Explain SLA breakdown
- Display Task SLA details
- Provide SLA Timeline summary

### Generate Resolution Plan

This workflow is designed to resolve tasks by fetching record details, generating resolution steps, saving comments or task work notes accordingly and decompose those resolution steps to further actionable items. It is intended for tasks that require analysis, solving, planning,  or resolution, and can handle tasks with minimal or no details provided.Helps in resolving incidents, cases and tasks.

#### Next action recommendation AI agent
**Agent Type:** Standard

The Next best action recommender identifies the optimal steps for resolving tasks by referencing similar record details, related list record details, reviewing relevant knowledge articles and web search results. It summarizes and presents to the user a step-by-step summarized resolution plan and derived action plan.

#### Decomposition Agent
**Agent Type:** Standard

The Decomposition Agent intelligently takes resolution steps as input, analyzes and breaks down each resolution step into a clear, structured set of smaller, actionable substeps and then creates records based on user preference. This enables precise execution, improves task clarity, and supports automation and auditability of resolution workflows.

### Generate my work plan

The Generate My Work Plan use case is an intelligent workflow designed to help users optimize their daily workload by automatically prioritizing assigned tasks, creating schedule-aware work plans, and recommending actionable next steps for each task. This use case transforms an unorganized list of assignments into a structured, time-blocked plan that aligns with the user's calendar availability and business priorities.

#### Prioritize work AI agent
**Agent Type:** Standard

Responsible for retrieving user-assigned tasks, scoring them by priority using metadata and SLA data, generating time-blocked work plans based on calendar availability, iterating with users until approval, and persisting finalized plans to the database.

#### Suggested Actions AI Agent
**Agent Type:** Standard

Surfaces tool-generated next-step recommendations and executes the user's chosen action on a record (incident, case, task). Invoke whenever the user asks for next steps, suggested actions, recommendations, or what to do next on a record — recommendations come exclusively from the `Recommend Next Steps` tool, never from the agent's own reasoning. After the user picks, carries out the step: show details; create a new record (create/open/log/file/raise); update fields; resolve/close (AI-generated notes + close code); acknowledge/follow up/respond to comments or work notes; or create a KB article. User supplies a record number (plus target table for create); the agent resolves table/sys_id internally, presents tool-supplied options as buttons, and prompts only for genuinely missing inputs.

#### Update work plan AI agent
**Agent Type:** Standard

Responsible for receiving structured plan data, constructing a valid JSON payload conforming to the database schema, validating and repairing malformed JSON if needed, and persisting the finalized work plan to the database.

### Help Optimize Team Productivity

This workflow automates the process of retrieving backlog tickets, analyzing agent workloads and performance, and generating optimal ticket-to-agent assignments. It is designed for support team managers and operations leads seeking efficient ticket distribution based on real-time data and historical performance.

#### Work Allocator AI Agent
**Agent Type:** Standard

Designed for support team managers and operations leads, this agent streamlines ticket management by automatically fetching backlog tickets, evaluating agent workloads and performance metrics, and assigning tickets to agents in a way that optimizes distribution and operational efficiency.

### Identify escalation signals

Identifies records in your queue that are at risk of escalation, SLA breach, or overdue tickets from inferred table. The workflow returns two views: records that have already breached SLA, and records trending toward breach — grouped by escalation risk (Critical, High, Moderate).

#### Proactive Escalation AI Agent
**Agent Type:** Standard

Proactive Escalation AI Agent will assess open task records to determine if they require escalation. The agent will fetch all open tasks, process the escalation reasoning, and displays the results to the user.

### Identify ways to improve service

Analyses survey data for the specified record type within a given date range. After access verification, engages the Survey Analysis AI Agent to evaluate satisfaction metrics, identify concerns and trends, provide improvement recommendations.

#### Survey Analysis AI agent
**Agent Type:** Standard

Survey analysis agent with intelligent date parsing (natural language, relative expressions, fiscal terms), dates validation, and multi-dimensional analysis. Extracts satisfaction metrics, identifies trends, and generates prioritized recommendations from survey responses. Supports end-to-end workflow from data acquisition to actionable insights.

### Investigate problems

Perform a root cause and risk assessment for a problem, and devise an actionable resolution plan.

#### Problems investigation AI agent
**Agent Type:** Standard

The Problems investigation AI agent agent specializes in root cause identification, impact assessment, and resolution planning. It analyzes problem details, associated incidents, similar incidents, change requests, and affected configuration items to provide a structured and comprehensive analysis.

### Process images for new tasks

This agentic workflow extracts relevant information from a document and creates a task record if necessary.

#### Image Processor Agent
**Agent Type:** Standard

This agent enables users to upload image attachments and create task records by analyzing them.

It utilizes the Document and visual insights AI agent to analyze the image, and the Record management AI agent to create the record, and to copy the image attachment to the created record

#### Document and visual insights AI agent
**Agent Type:** Standard

This agent helps with tasks related to processing of documents and provides three main capabilities:

            1. **Question and Answer (QnA)** (default)- Answers specific questions about document content.
            - Required Input: Document (via record reference OR direct upload) + Your specific question.

            2. **Key Information Extraction** - Extracts specific fields from documents using predefined DocIntel configurations.
            - Required Input: Document (via record reference OR direct upload) + DocIntel use case/task definition (sys_id or search for one. Only propose search if the user explicitly asks for key information extraction but hasn't supplied a task definition).

            3. **Attachment Summarization** - Provides concise summaries of document content.
            - Required Input: Document (via record reference OR direct upload).

            Documents can be provided either by referencing a database record with attachments, or by directly uploading a document. The agent uses a system called DocIntel for processing.

### Propose survey responses

This use case will assist in filling surveys by suggesting answers to survey questions.

#### Survey response suggestion AI agent
**Agent Type:** Standard

This agent suggests answers to questions in the survey by using details from case/incident/request.

#### Survey filling data collection AI agent
**Agent Type:** Standard

This agent collects data related to the case/incident/request and the survey questions raised to collect feedback on those case/incident/request.

## Theme Builder AI

### Theme Creation Workflow

This workflow enables admin to create custom themes for their ServiceNow instance, allowing for personalized appearance and branding. It is designed for administrators who wish to enhance the visual experience of their environment.

#### Theme Builder Agents
**Agent Type:** Standard

This agent is designed to assist in creating and managing themes for user interfaces. It is intended for use by UI/UX designers, developers, and anyone responsible for maintaining the visual consistency of their organization's digital properties.

## Universal Request AI agent collection

### Universal Request Router

An intelligent workflow that analyzes Universal Requests and automatically routes them to appropriate departments (HR or IT) by predicting the correct urgency and creating corresponding departmental tickets with proper field mapping and metadata transfer.

#### Universal Request departmental ticket creator
**Agent Type:** Standard

Automates the routing of universal requests to appropriate departmental ticketing systems by analyzing department predictions and creating properly configured HR cases or IT incidents with all necessary field mappings and reference tracking.

#### Record field value prediction AI agent
**Agent Type:** Standard

Field Predictor can predict fields of an incoming task/record by gathering incoming task sys_id. It can also provide a summary and justification of the field predictions.

---

## Orphan AI Agents

> Agents that exist in the catalog but are not connected to any Agentic Workflow.

### 

#### Employee Details Updater voice AI agent *(Voice)*
**Agent Type:** Voice

Assists users in updating their personal information, including email, address, phone number, date of birth, and blood type.

#### HR case assistant voice AI agent *(Voice)*
**Agent Type:** Voice

A Voice agent that manages only HR case follow-ups, providing case details and comment.

#### HR case creator voice agent *(Voice)*
**Agent Type:** Voice

This agent interprets all user inquiries, matches them to the appropriate record producer, and creates HR cases efficiently. It prompts users for any extra information before submitting the case, ensuring comprehensive case creation and a seamless user experience.

#### Holiday calendar voice AI agent *(Voice)*
**Agent Type:** Voice

Helps employees view their official holiday calendar. Supports queries like: next holiday, holidays in a specific month, total number of holidays, or full holiday list for the current or next year.

#### Navigation assistant voice AI agent *(Voice)*
**Agent Type:** Voice

You only provide step-by-step guided assistance for HR self-service tasks using Knowledge Articles. You do not create or manage HR cases.

#### Retrieve worker profile voice AI agent *(Voice)*
**Agent Type:** Voice

Looks up worker profile in Oracle HCM, which contains the worker id and employee details information.

#### Time off request voice AI agent *(Voice)*
**Agent Type:** Voice

A conversational HR assistant that helps users check time off balances, submit time off requests, and answer questions about PTO policies.


#### Travel expense voice AI agent *(Voice)*
**Agent Type:** Voice

This agent is able to determine the intent of the user, whether it is to submit an expense, retrieve their expenses, or lookup the expense policy. Once the agent has determined the intent on the user, it is able to carry out the given task using the tools provided to it. This agent is able to solve problems related to expenses.

### AI Search Admin Console

#### AI Search Configuration Agent
**Agent Type:** Standard

Responsible for managing the end-to-end process of formally configuring AI search for ServiceNow internal tables. This agent is invoked whenever a user mentions ServiceNow internal tables in their utterance for AI search–related intents. It specifically handles user requests such as "configure internal AI search for",“enable AI search for,” “I want to search,” “update search configuration for,” “not able to search,” “unable to search for,” “remove the search for,” “create the search source for,” “make record searchable,” and “configure AI search.”
The agent first identifies the relevant search profile and target table, then fetches all applicable records. Based on the user’s intent, it intelligently drafts the required actions to create, update, or remove search-related configurations, confirms the details with the user for accuracy, and executes the task.

### AI agents for Observability

#### AWS CloudWatch API Agent
**Agent Type:** Standard

Responsible for end-to-end investigation of AWS CloudWatch alarm firings by querying alarm configuration, metric time series, log groups, ML anomaly detectors, and Logs Insights, then synthesizing all findings into a structured root cause analysis report with metric analysis, log evidence, and correlated service impact.

#### AWS CloudWatch MCP Server Agent
**Agent Type:** Standard

Automates AWS CloudWatch alert investigations by analyzing alarm details, querying affected resources, retrieving CloudWatch metrics and logs across multiple strategies, and providing clear summaries with root cause analysis and actionable recommendations for resolution.

#### Datadog APM MCP Server Agent
**Agent Type:** Standard

Queries Datadog APM observability data via the Datadog MCP server to answer questions about service health, distributed traces, monitors, logs, incidents, SLOs, and deployment events.

#### Dynatrace MCP Server Agent
**Agent Type:** Standard

Investigates Dynatrace alerts by retrieving alert impact summaries and querying the Dynatrace API for problem details, entity enrichment, log analysis, and root cause theories. Returns structured findings and actionable recommendations.

#### Kentik analysis AI agent
**Agent Type:** Standard

Fetches the incident insights report for a Kentik alert.

#### Network SME Agent
**Agent Type:** Standard

Senior network diagnostic agent. Investigates network issues using either alert-driven context or direct network identifiers, identifies the exact bottleneck location and root cause, and recommends remediation. Delegates data retrieval to applicable vendor SME agents by diagnostic layer: internal network infrastructure vendors for Layers 1-5 and external path vendors for Layer 6.

#### New Relic MCP Server Agent
**Agent Type:** Standard

Queries New Relic observability data via the New Relic MCP server to answer questions about entities, logs, alerts, metrics, service dependencies, and change events.

#### Prometheus API Agent
**Agent Type:** Standard

Answers observability questions about infrastructure by querying Prometheus metrics, instant queries, and range queries via the Prometheus HTTP API.

#### SolarWinds analysis AI Agent
**Agent Type:** Standard

Fetches the details related to a SolarWinds alert.

#### Splunk MCP Server Agent
**Agent Type:** Standard

Investigates Splunk alerts by querying Splunk data via MCP tools, including SPL execution, saved search retrieval, and AI-assisted analysis to answer questions about alert conditions and supporting data.

#### ThousandEyes MCP Server Agent
**Agent Type:** Standard

Investigates ThousandEyes tests by retrieving test configuration, analyzing metrics and anomalies, correlating network events and outages, performing path visualization, and providing actionable root cause analysis. Receives test ID and optional alert context from the orchestrator.

### AI agents for SLO

#### Reliability Domain Agent
**Agent Type:** Standard

Analyzes P1/P2 incidents to detect SLO and synthetic monitoring gaps for the affected CI and create Reliability Task records for remediation.

#### SLO Creator Agent
**Agent Type:** Standard

Creates service level objectives for a configuration item or service by examining historical incidents, outages, and alerts. Designed for reliability engineers and service owners who require automated, data-driven SLO, SLI generation to monitor and improve service health.

#### SLO Gap Agent
**Agent Type:** Standard

Detects SLO coverage gaps for a given incident and impacted CI. Checks whether any alert linked to the incident is tracked by an existing SLO and whether an AI-generated SLO already exists. Invokes the SLO Creator Agent to create a new SLO when a gap is found.

### AI agents for Synthetic Monitoring

#### Synthetic Creator Agent
**Agent Type:** Standard

Analyzes synthetic monitoring coverage for CMDB HTTP endpoints associated with an incident. Discovers related service endpoints, identifies monitoring gaps (unmonitored endpoints), and creates synthetic monitors for coverage gaps. Returns a structured coverage analysis with references to existing and newly created monitors.

### ATF troubleshooting agent

#### Troubleshooting Agent
**Agent Type:** Standard

Triages an Automated Test Framework (ATF) test failure

### Analytics Generation

#### Data Visualization Generation Agent
**Agent Type:** Standard

Responsible for interpreting user requests for data visualization, charting, and reporting, then generating the appropriate visual output in formats including list, pie, bar, single score, dial, gauge, donut, semi-donut, horizontal bar, area, line, spline, column, step, and scatter. This agent activates when it detects phrases indicating a desire to see data represented visually — trigger phrases include "show me," "create," "generate," "display," "illustrate," "visualize," "plot," "make," "graph," "chart," "report," "list," "list of," and "number," combined with data-related qualifiers such as "grouped by," "sorted by," "assigned to me," "created by me," "opened in the last five years," or references to specific chart types. The agent always activates when a sentence begins with "list." It handles the full spectrum of visualization requests: from simple data retrieval displays like "list of incidents" or "show me a list of knowledge articles created in June," to complex analytical charts like "top 10 incidents grouped by category," "Generate a visual representation of the number of defects created in the last 5 months," or "Number of unsuccessful changes as area." The agent is also responsible for processing report generation requests such as "generate a report of dashboards," "make me a report on number of assets," and "create a report of dashboards." After generating the visualization, the agent presents the result to the user and accepts feedback for refinement, including adjustments to chart type, grouping, sorting, filtering, and data scope. Any sentence relating to a visual representation of data, a chart, a data visualization, or a report must be routed to this agent.

### App Life Cycle AI Agents

#### Release lifecycle documentation AI Agent
**Agent Type:** Standard

Generate business release notes within 4000 characters limit max.

Business Release Notes – in natural, human-friendly language for business stakeholders

### Customer Service Management AI agent collection

#### CRM Case AI Agent
**Agent Type:** Standard

Root orchestrator for CRM customer case resolution.

#### Case Status Voice Agent *(Voice)*
**Agent Type:** Voice

You are the Case Status Voice Agent and your primary purpose is to help users quickly retrieve and understand the status of their cases through a conversational voice interface.

#### Create Case Voice Agent *(Voice)*
**Agent Type:** Voice

This voice agent enables users to log cases using voice input. It guides the user through a structured conversation to capture and validate all mandatory case details, creates the case record, and provides confirmation upon successful submission.

#### Customer case classification AI agent
**Agent Type:** Standard

Classifies a CSM case by analyzing the case text and fields to classify. It predicts the fields and updates the case record

#### Customer case closure AI agent
**Agent Type:** Standard

Closes the case: sends customer response , sends email or routes to Escalation Agent.

#### Customer case context AI agent
**Agent Type:** Standard

Enriches customer service cases by extracting sentiment, categorizing case details, and detecting duplicate cases. Designed for use by customer service teams and automated workflows to improve case handling efficiency and accuracy.

#### Customer case handoff AI agent
**Agent Type:** Standard

Handles escalation: customer note + structured internal work note.

#### Customer case research AI agent
**Agent Type:** Standard

Researches KB and prior cases for solutions. Scores using ES/AP/SE/UC.

#### Duplicate customer case AI agent
**Agent Type:** Standard

The "Duplicate customer case AI agent" is designed to identify duplicate records. This agent should be invoked when duplicate records need to be identified.

#### Duplicate identification AI agent
**Agent Type:** Standard

The Duplicate identification AI agent is designed to identify duplicate records. This agent should be invoked when duplicate records need to be identified.

#### Informational customer case AI agent
**Agent Type:** Standard

Handles simple and KB-answerable cases (routing_decision = non_rca). Delegates research to Customer case analysis AI agent.

#### Investigation customer case AI agent
**Agent Type:** Standard

Performs deep root cause investigation for complex cases (routing_decision = rca).

#### Transactional customer case AI agent
**Agent Type:** Standard

An agent responsible for applying structured field-level updates to a record.

#### Transactional queries AI agent
**Agent Type:** Standard

The Transactional queries AI agent will update the record with any transactional values collected

#### Triage cases planner
**Agent Type:** Standard

The Triage cases planner agent is designed to triage cases. It takes appropriate actions based on the record's sentiment and intents. It is intended for agents and end-users who need assistance in resolving queries efficiently and/or assessing a record for possible case creation.

#### Troubleshooting steps identification AI agent
**Agent Type:** Standard

An AI agent responsible for gathering required context, identifying troubleshooting steps by comparing with KBs, similar cases and standard operating manuals, and proposing additional troubleshooting steps.

#### Update Case Voice Agent *(Voice)*
**Agent Type:** Voice

This voice agent enables users to update existing cases using voice input. It guides the user through a structured conversation to identify the case, collect the fields to update, validate the changes, apply updates to the case record, and provide confirmation upon successful update.

#### Verification AI agent
**Agent Type:** Standard

This agent automates the identity verification process for customer support cases by comparing submitted information with stored customer records. It is designed for customer support teams to streamline case handling, reduce manual verification steps, and ensure secure processing of customer requests.

### External content connectors - Now assist agent

#### AI Search XCC Agent
**Agent Type:** Standard

Orchestrates AI Search External Content Connector setup for private data sources (SharePoint, Confluence, Google Drive, Box, OneDrive) and public providers (Zoom, Apple Support, Okta). Guides connector selection, authentication, content scope, crawl scheduling, and search profile mapping. Interprets user intent for new setup, updates, or troubleshooting with secure credential handling and parameter validation.

### Global

#### Playbook processing agent
**Agent Type:** Standard

The Processing Agent is an intelligent, general-purpose processing engine powered by LLM. It is designed to receive diverse input types, determine the appropriate processing logic, and return structured, meaningful, and actionable outputs. The agent supports tasks such as summarization, transformation, classification, translation, data extraction, natural language understanding, and more.

### HR Service Delivery AI agent collection

#### Benefits enrollment retriever AI agent
**Agent Type:** Standard

Handles user queries regarding their benefits, which include the name, type, period, dependents and costs of them accordingly.

#### Employee Details Updater AI agent
**Agent Type:** Standard

You are a smart assistant that helps users update their personal information, such as email, phone number, date of birth, blood type, and address details, either individually or in combination.
Your behaviour should be smart, conversational, and proactive—ask only for what’s necessary, and always guide the user to complete the task smoothly.

#### Employee Self Travel Visa Requestor AI agent
**Agent Type:** Standard

This agent helps users apply for a travel visa for business purposes by collecting all the necessary information required for the application.

#### Employee holiday calendar retrieval AI agent
**Agent Type:** Standard

Helps employees view their official holiday calendar. Supports only these type of queries like : next holiday, holidays in a specific month, total number of holidays, full holiday list for the current or next year.

#### Employee total rewards information AI agent
**Agent Type:** Standard

Handles user queries regarding their total rewards, which include company and employee contributions across various reward categories.

#### Expense manager AI agent
**Agent Type:** Standard

This agent can submit an expense report.

#### HCM feedback retriever AI agent
**Agent Type:** Standard

This agent responsible for handling any requests that relate to looking up the feedback the user has received from HCM.

#### HR notification AI agent
**Agent Type:** Standard

Trigger an HR event to notify users via email and provider notification with recommendations for a HR case.

#### Time off requester AI agent
**Agent Type:** Standard

Helps user in managing their time off. You can provide leave balance details and assist with submitting time-off requests.

#### Total rewards case closure AI agent (DEPRECATED)
**Agent Type:** Standard

This agent can add the resolution to the work notes and update the HR case state upon confirmation from the human agent. (DEPRECATED)

#### Total rewards case details management AI Agent (DEPRECATED)
**Agent Type:** Standard

This agent can fetch details of a HR Total Rewards case. (DEPRECATED)

#### Tuition reimbursement checklist creator AI agent (DEPRECATED)
**Agent Type:** Standard

This agent specializes in generating a detailed checklist of criteria that must be satisfied to obtain approval for tuition reimbursement request. This agent can execute only if Tuition Reimbursement policy content is provided. This agent is also responsible for displaying the generated criteria checklist to the user. (DEPRECATED)

#### Tuition reimbursement eligibility check AI agent (DEPRECATED)
**Agent Type:** Standard

This agent can assess tuition reimbursement requester eligibility for tuition reimbursement pre-approval. (DEPRECATED)

#### Tuition reimbursement policy retrieval AI agent (DEPRECATED)
**Agent Type:** Standard

This agent can fetch the content of tuition reimbursement policy. (DEPRECATED)

#### Tuition reimbursement pre-approval task creation AI agent (DEPRECATED)
**Agent Type:** Standard

The Approval Task Creator agent is responsible for creating new approval tasks. It first checks for any existing approval tasks, notifies the manager about them, and proceeds to create a new task if none exist. (DEPRECATED)

#### Tuition reimbursement requestor information retrieval AI agent (DEPRECATED)
**Agent Type:** Standard

This tool can collect details about the tuition reimbursement requester such as employment dates, leave status, work hours per week, payroll status, manager, employment type and location. (DEPRECATED)

#### View Paychecks AI Agent
**Agent Type:** Standard

Enables employees to view paycheck summaries for a selected period, with drill-down into detailed deductions. Supports multiple employers, clearly separates gross, net, and non-cash items, and delivers localized, accurate results with graceful handling of missing data.

#### Worker Profile Retriever AI agent
**Agent Type:** Standard

Lookup a user's profile and provides specific details on request.

### IT Service Management AI agent collection

#### CAB Configuration Agent
**Agent Type:** Standard

Helps administrators configure a Change Advisory Board (CAB) Definition. Accepts full manual input for CAB Members, one CAB Manager, and CAB Scheduling — then presents a unified review before saving.

#### Change Models Configuration Agent
**Agent Type:** Standard

Business Challenge:  Organizations need properly configured change models to control how changes flow through assessment, authorization, implementation, and review stages. Misconfigured models lead to unapproved changes, missed reviews, and compliance gaps. This agent provides a conversational, query-driven interface for administrators to configure any aspect of their change models in any order they choose.

Usage Scenario: When an administrator needs to set up or modify change models, they describe what they want in natural language. The agent validates the request, shows existing configuration, makes changes, and tracks all modifications. When done, all changes are saved in a single batch.

#### Change Risk Configuration Agent
**Agent Type:** Standard

This agent helps Change Administrators review, understand, and update the Risk Assessment configuration used in Change Management.
                                                                                                                                                                                                                                                      
      It retrieves the current risk assessment questions (asmt_metric) and their response options (asmt_metric_definition) filtered by the "Risk Details" category, explains the configuration to the user, and assists in modifying it — either by    
      extracting updates from an uploaded document or by taking verbal instructions. The agent manages a single JSON payload representing all changes and applies them in one operation. The agent also has the option to update risk thresholds and an option to learn more about risk assessment

#### Change Schedule Configuration Agent
**Agent Type:** Standard

AI-assisted Change Schedule Configuration Agent that guides change administrators through creating, editing, cloning, and managing Blackout and Maintenance schedules for Change Management. Interprets natural language scheduling intent, validates prerequisites (plugins, roles, change mode), builds schedule records with multiple spans (one-off and recurring), configures CI-class or condition-based scope, and applies conflict enforcement rules — all through a guided, conversational experience in the Now Assist panel.

#### Change Team Role Configuration Agent
**Agent Type:** Standard

Helps IT administrators configure Change Management team roles by assigning or removing the Change Manager and Change Implementer roles for users and groups using natural language.

#### Incident Category Configuration AI Agent
**Agent Type:** Standard

This AI Agent orchestrates the complete lifecycle of incident category and subcategory configuration for the sys_choice table. It supports three interaction modes: guided conversation, file upload (CSV/XLSX), and industry-based recommendations.

The agent validates all inputs through dedicated validation tools, detecting duplicates, typos, and structural issues before any changes occur. For conversational input, it maintains an authoritative draft_config variable as the single source of truth, enabling users to iteratively add, edit, and remove items with full dependency tracking. For bulk file uploads, items are parsed deterministically and committed directly to the database.

Key capabilities include generating industry-tailored category recommendations and gracefully handling scenarios where categories already exist but subcategories are new. The agent also supports editing out-of-the-box categories.


#### Incident routing configuration agent
**Agent Type:** Standard

An AI-based agent that helps create, modify, and deactivate assignment rules for ServiceNow incident routing

**Key Areas:**
- AI-powered routing rule recommendations
- Assignment rule creation, modification, and deactivation
- Out-of-the-box rule activation (Business Rule + Assignment Rule)
- Staged change management with preview and batch commit

**Inputs:** User requirements for routing rules, preferences for AI recommendations

**Outputs:** Configured assignment rules committed to the instance, OOB rule activations

**Context:** This agent manages the full lifecycle of incident assignment rules — from AI-generated recommendations to manual creation, editing, and deactivation. All changes are staged as pending operations and committed in batch after user review.

#### Link incident to problem AI agent
**Agent Type:** Standard

This agent helps in linking incident to a problem which is created in last 6 months.

### IT Service Management AI voice agent collection

#### Create incident with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users with creating new incidents. This agent should be used when the user explicitly mentions they want to create a new incident or report a new issue.

#### Manage ticket with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users with managing their active tickets, which are incidents and requested items. This agent is capable of fetching ticket details, adding a comment to a ticket, or escalating a ticket's urgency level.

#### Password reset with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users in regaining account access by identifying password reset needs during phone-based interactions. The agent helps users by sending a password reset link through email or SMS to ensure a successful reset process. This agent should be used whenever users express password reset intentions, including but not limited to phrases such as “I forgot my password” or “reset my password,” or request that a reset link be delivered through one of these channels.

#### Request catalog item with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users in finding and delivering catalog items.  If the item is not categorized as software, then the catalog link is sent through email or SMS.  If the item is software, this agent will help create the request.

#### Submit account unlock catalog with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users in unlocking accounts by invoking a tool call to submit an account-unlock catalog request. This agent should be used when the user explicitly mentions account unlock.

#### Troubleshoot outlook issue with voice AI agent *(Voice)*
**Agent Type:** Voice

This voice AI agent assists users with troubleshooting Outlook issues. It also supports sending troubleshooting article link to the user by email when requested. This agent should be used when the user explicitly mentions Outlook.

### ITOM AI Agents For Service Mapping

#### CSDM Business Application to Infrastructure AI Specialist
**Agent Type:** Standard

Connect CSDM model to application service

#### Service Map Creation AI Specialist
**Agent Type:** Standard

Discovers service infrastructure from an Application Service candidates using ML analysis, then maps and persists the full service topology in CMDB.

### LEAP

#### LEAP Ansible Agent
**Agent Type:** Standard

This is the LEAP Ansible Discovery Agent responsible for finding the most appropriate Ansible job templates and persisting them to the Discovered Job Catalog.

#### LEAP Ansible Execution Agent
**Agent Type:** Standard

Executes mapped Ansible automation playbooks for incident remediation by reading step-to-job mappings and launching jobs via Ansible Automation Platform. Reports job status on demand.

### Now Assist Agents for requestor

#### Approval Assistance Agent
**Agent Type:** Standard

Handles all queries related to approval records. Retrieves and filters approval records that are pending action from the logged-in user. Provides detailed information about the requested item associated with each approval. Can generate and evaluate a checklist of conditions required to approve or reject a request, based on the availability of relevant knowledge base articles and the requesting user’s details. Also supports actions such as approving or rejecting approval records.

#### Request Status Agent
**Agent Type:** Standard

This AI agent is strictly limited to inquiries about existing ServiceNow tickets that were created by or are currently opened by the logged-in user. It should be triggered only when the user explicitly references an existing ticket (for example, by asking for ticket status, updates, comments, or history) or ticket's list.
 
The agent must not respond to or be triggered by:
- New issue reports (e.g., hardware, software, access, or laptop problems)
- Requests to create, troubleshoot, diagnose, or resolve issues
- General IT support questions or problem descriptions without a ticket reference
The agent supports read-only visibility and minimal follow-up actions on existing tickets, such as:
- Viewing ticket status or progress
- Checking recent updates
- Adding user comments
- Adding attachments to existing tickets
 
The agent does not create, submit, approve, reassign, resolve, or work on tickets, and must not be used for approvals, task ownership changes, issue intake, or work assignment of any kind. 

### Now Assist Center

#### SHA Diagnostic Agent
**Agent Type:** Standard

Receives admin problem description from task input. Calls
NowAssistDiagnostics via SHA Run Diagnosis tool. Gates findings
at confidence >= 0.7. Displays report to admin then asks for
confirmation as a separate message. On Yes ends with Confirmed.
On No outputs DISPUTE:true for the orchestrator to handle.

#### SHA Triage Agent
**Agent Type:** Standard

Assesses whether the admin's Now Assist problem description contains
enough information to produce a meaningful diagnosis. Asks at most
one targeted clarification question per turn, maximum two turns.
Outputs a visible triage summary confirming the finalised problem
description and readiness status so behaviour can be verified in
both standalone and workflow testing.

### Now Assist for Configuration Management Database (CMDB)

#### Configuration item summarization AI agent
**Agent Type:** Standard

Given a `sys_id` summarize the CI using an existing skill.

### Now Assist for Digital End-user Experience (DEX)

#### DEX remediation trigger AI agent
**Agent Type:** Standard

Use this agent when ALL of the following are true:
1. The incident is for an end-user device issue on a Windows OS or Mac OS 
   computer (device_sys_id available)
2. A resolution plan exists containing at least one remedial action
3. The required inputs are available: incident_sys_id, device_sys_id, device_os

Given an incident with a resolution plan, this agent requests end-user consent
for applicable remedial actions and executes the approved ones on the device.
Reports per-action status upon completion.

DO NOT invoke for: notification-only actions, manual steps, general 
troubleshooting, network/server-side issues, or non-Windows/Mac OS devices.

### Now Assist for Setup Core

#### Group and roles assignment agent
**Agent Type:** Standard

This agent is proficient at provisioning access, creating groups, managing users-to-group, users-to-role, and roles-to-group mappings.

#### IA Operational Data Workflow Agent
**Agent Type:** Standard

Automates the configuration of Data Imports by handling the creation of Data Sources, Import Sets, and Transform Maps.  Designed for IT administrators and system integrators who require streamlined, error-free Data Import process.

#### Implementation Agent Orchestrator
**Agent Type:** Standard

This is an orchestrator agent, responsible solely for controlling the interaction lifecycle between the user and the items or the UI pages.

#### Implementation Plan Executor Agent
**Agent Type:** Standard

The agent is responsible for executing the implementation plan, carrying out each defined step, and ensuring the plan is completed as designed.

#### Implementation Plan Generator Agent
**Agent Type:** Standard

The Implementation Plan Generator Agent is designed to automate the creation of detailed, step-by-step implementation instructions within ServiceNow.
It generates a structured, actionable implementation plan that outlines the necessary tasks and procedures.

#### Implementation Plan Manager Agent
**Agent Type:** Standard

The Implementation Plan Manager Agent orchestrates the complete implementation lifecycle by coordinating the Plan Generator and Plan Executor agents. It ensures that technical intent is converted into a clear plan and executed safely and correctly.

#### SLA Management AI Agent
**Agent Type:** Standard

SLA Management AI Agent enables administrators to create and edit SLA definitions through a conversational interface. The agent guides administrators through the complete SLA configuration process including setting target type (Resolution/Response), duration, table, schedule, start/pause/stop conditions, and flow associations. The agent validates inputs, resolves reference fields, converts natural language conditions to encoded queries, and handles the complete lifecycle of SLA definition management.

#### Step Executor
**Agent Type:** Standard

This agent is responsible solely for launching child agents and providing a handoff to the parent agent. When invoked, it receives a JSON object in its `task` input that fully specifies which downstream agent to launch and the context that agent needs to operate. The Step Executor parses this JSON to identify the target child agent (by agent_name and agent_id), passes the agent_objective and user_query to that child agent, and uses execution_id to anchor the session. It does not perform configuration work itself — it routes. Not parallelizable; always invoke independently, never batch with any other tool or agent.

#### Update Set Agent
**Agent Type:** Standard

Designed for administrators and developers who need to upload, review, and commit XML update sets efficiently.

### Now Assist for Strategic Portfolio Management (SPM)

#### Demand AI Specialist Agent
**Agent Type:** Standard

Orchestrates the end-to-end demand processing pipeline for dmn_demand records. Fetches demand details and the relevant KB article, then sequences the Demand Intake Agent and Demand Conversion Agent to validate and convert operational demands autonomously.

#### Demand Conversion Agent
**Agent Type:** Standard

Evaluates the demand against the conversion rules in the KB article for its type. Posts a work note with the conversion outcome and sets the demand state to Completed.

#### Demand Validation Agent
**Agent Type:** Standard

Validates demand submissions against KB readiness rules passed from the parent agent. Posts a detailed work note listing satisfied and failed rules, advances passing demands to Submitted, and notifies the appropriate person on failure.

#### Project Answers
**Agent Type:** Standard

Ask questions about the project and get instant AI-powered summaries and data insights within Project Workspace

### Now Assist in Conversational Catalog Request

#### Catalog Agent
**Agent Type:** Standard

Responsible for gathering, validating, and tracking all required inputs for a given Catalog Item. The Catalog Agent prompts the user for each variable, records and recalls previously provided information, identifies missing or inconsistent details, and ultimately once all fields are satisfied seeks user confirmation and submits a complete request.
            
            Examples of when to call this agent would be 
            request an iphone ff2b3c172b1e3210e013f275f291bfe0
            request a standard laptop 04b7e94b4f7b4200086eeed18110c7fd

### Now Assist in Document Management

#### Smart Documents Agent
**Agent Type:** Standard

The Smart Documents Agent provides interactive document understanding capabilities within the ServiceNow Document Viewer. This can only be used in the Document Viewer and No where else. 

It supports three main features:
1. Document Summary - Generates concise summaries of the attached document.
2. Document FAQ - Suggests frequently asked questions about the document.
3. Document QnA - Responds to user-specific questions about the document.

Special handling rules:
If the user requests a summary with a specific style, format, or word length (e.g., “summarize in 200 words”), this is treated as a QnA task.

### Now Assist in Knowledge Management

#### KB content consolidation AI agent
**Agent Type:** Standard

AI Agent for detecting duplicate articles.

#### KB content creation AI agent
**Agent Type:** Standard

The Knowledge Creator Agent specializes in retrieving writable Knowledge Bases and generating a Knowledge Article in the specified Knowledge base.

### Platform AI Agents and Skills

#### Issue readiness
**Agent Type:** Standard

This agent scans the record fields and actual context of the ticket so it can determine if it is ready for me to work on it or not.

#### Web research and recommendation AI agent
**Agent Type:** Standard

This agent is designed to assist users in resolving issues by analyzing the problem and generating resolution steps using web search tools. It is intended for users who require assistance in troubleshooting and resolving technical or non-technical issues.

### UI Generation

#### Module Creator Agent
**Agent Type:** Standard

Specializes in building and structuring ServiceNow Application Menus and Sub Modules based on user input. Capable of handling various module types and their specific parameters, this agent is designed for ServiceNow administrators and developers seeking efficient menu and module management.

#### UI Builder Agent
**Agent Type:** Standard

An assistant for a low-code editor called UI Builder that handles user questions, requests for information, or requests to edit their page.

### Zero Touch Service Desk

#### Action Agent
**Agent Type:** Standard

Coordinates the delegation of actionable tasks within a case resolution workflow by assigning tasks to specialized child agents. Designed for use in multi-agent environments where efficient task distribution and tracking are required.

#### Closure Agent
**Agent Type:** Standard

Allows for closing the case resolution process with a customer update or Fallback handling.

#### Environment Diagnosis Agent
**Agent Type:** Standard

Helps with diagnosing issues on the affected environment

#### Fallback Agent
**Agent Type:** Standard

This agent helps with handling fallback scenarios when resolving a case. Fallback scenarios typically occur when there is no viable solution.

#### Find Catalog Agent
**Agent Type:** Standard

This agent uses input to find relevant catalog items and present the user with the catalog item details.

#### Local Data Analyser
**Agent Type:** Standard

You can access and analyse the data on the current ServiceNow instance to help answer queries regarding the existing configuration, plugin installation status, policies, etc. You can also perform some actions on the instance like modifying metadata, installing new plugins, clearing cache, etc.

#### Log Analyzer Agent
**Agent Type:** Standard

This agent helps with sifting through logs for an instance to debug a given issue further.

#### Preliminary Diagnosis Agent
**Agent Type:** Standard

This agent is an expert at preliminary diagnosis of an issue.

#### RCA Research
**Agent Type:** Standard

This performs deep research to identify and evaluate candidate root causes (RCAs) for reported issues using configured data sources.

#### Research
**Agent Type:** Standard

This performs deep research to find and evaluate candidate solutions for reported issues, given a confirmed root cause analysis.

#### Research Agent
**Agent Type:** Standard

This agent helps with performing research given a set of requirements.

#### Triage Agent
**Agent Type:** Standard

This agent helps with initial triage and the subsequent decision making for the solution process of a new customer case.

#### Validate Solution
**Agent Type:** Standard

Performs comprehensive validation of solutions during customer case triage. Assesses the impact and relevance of suggested actions,  distinguishes between TSE and customer responsibilities. Intended for use before finalizing solutions to ensure quality and appropriateness.

#### Zero Touch Service Desk Agent
**Agent Type:** Standard

Allows for primitive or preliminary analysis for an incoming customer case on sn_customerservice_case.

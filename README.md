# AI-Powered RCA Operating Model

AI-powered Root Cause Analysis (RCA) system built with **n8n** and **OpenAI** to automate operational routing, generate leadership intelligence, and create a closed-loop feedback system for continuous improvement.

---

## Overview

Support teams don’t just need to resolve tickets — they need to understand **why issues are happening and how to act on them**.

In most organizations:
- RCA is fragmented or manual  
- Trends are identified too late  
- Operational follow-through is inconsistent  
- Leadership lacks clear, actionable insights  

This project introduces an **AI-powered RCA Operating Model** that connects:

- **Operational execution (task routing)**
- **Strategic intelligence (trend analysis & reporting)**

The result is a system that not only identifies root causes — but **acts on them and continuously improves over time**.

This is **Project 7** in a broader system:

- Project 1 → AI Ticket Triage  
- Project 2 → Escalation Risk Detection  
- Project 3 → SLA Breach Prediction  
- Project 4 → Weekly Support Intelligence Report  
- Project 5 → AI Response Suggestion  
- Project 6 → AI Support RCA Engine  
- Project 7 → AI RCA Operating Model *(this project)*  

---

## Architecture

This system introduces a **dual-flow operating model**:

- **Flow 1 → Operational RCA Routing**
- **Flow 2 → RCA Intelligence & Reporting**

Together, they create a **closed-loop system** where insights directly influence operational actions.

![Architecture](process-workflow.png)

---

## AI Support Automation Series

This project builds on a multi-stage AI-powered support system designed to evolve teams from reactive support to **intelligence-driven operations**.

### 🔹 Project 1: AI Ticket Triage  
Classifies incoming support tickets and structures data for downstream workflows.  
👉 https://github.com/jesseautomates/ai-support-ticket-triage-automation

---

### 🔹 Project 2: Escalation Risk Detection  
Identifies tickets likely to escalate using AI signals.  
👉 https://github.com/jesseautomates/ai-support-escalation-risk-detection

---

### 🔹 Project 3: SLA Breach Prediction  
Predicts SLA risk before deadlines are missed.  
👉 https://github.com/jesseautomates/ai-sla-breach-prediction

---

### 🔹 Project 4: Weekly Support Intelligence Report  
Generates structured leadership insights from support data.  
👉 https://github.com/jesseautomates/ai-support-intelligence-report/

---

### 🔹 Project 5: AI Response Suggestion  
Generates context-aware responses to assist agents.  
👉 https://github.com/jesseautomates/ai-support-response-suggestion

---

### 🔹 Project 6: AI Support RCA Engine  
Identifies root causes and separates known vs unknown issues.  
👉 https://github.com/jesseautomates/ai-support-rca-engine

---

### 🔹 Project 7: AI RCA Operating Model *(this project)*  
Transforms RCA insights into operational actions and leadership intelligence.

---

Together, these projects form a layered system:

**Triage → Risk Detection → SLA Prediction → Intelligence → Agent Assistance → RCA → Operational Execution**

---

## What this workflow does

- Routes RCA-driven work to the correct teams automatically  
- Classifies issues into operational action buckets  
- Generates weekly RCA intelligence reports for leadership  
- Combines deterministic metrics with AI-generated insights  
- Identifies risks, improvements, and emerging issues  
- Creates a feedback loop between insights and operations  
- Reduces manual triage and improves prioritization  

---

## How it works

### 1. RCA Data Intake
- Pulls structured RCA dataset (Google Sheets / ticket system)  
- Serves as the single source of truth for issue trends  

---

## Flow 1: Operational RCA Routing

### 2. RCA Enrichment
- Assigns each RCA to an action category:
  - Engineering  
  - Knowledge Base  
  - Automation  
  - Monitoring  

---

### 3. Classification Layer (Decision Engine)
- Applies rules to determine the correct action path  
- Translates RCA insights into operational decisions  

---

### 4. Action Routing
Triggers execution based on RCA type:

- Engineering → Create engineering task  
- Knowledge → Create KB / enablement task  
- Automation → Create automation opportunity  
- Monitoring → Notify support team  

---

### 5. Operational Execution
- Tasks are created or alerts are sent automatically  
- Eliminates manual triage and routing  

---

## Flow 2: RCA Intelligence & Reporting

### 6. Data Structuring & Trend Analysis
- Normalizes RCA dataset  
- Calculates week-over-week changes  
- Applies priority flags  

---

### 7. Aggregation Layer
- Condenses RCA data into a summary payload  
- Prepares inputs for both analytics and AI  

---

### 8. Dual Processing Layer

#### Deterministic Analytics
- KPI generation:
  - Total RCAs  
  - High priority issues  
  - New issues  
  - Resolved issues  
  - Trend shifts  

---

#### AI-Generated Insights
- LLM generates:
  - Executive summary  
  - Top risks  
  - Improvements  
  - Emerging issues  
  - Leadership recommendations  

---

### 9. Response Processing
- Cleans and parses structured AI output  
- Merges AI insights with KPI data  

---

### 10. Leadership Report Delivery
- Sends formatted HTML report via email  
- Provides clear, actionable intelligence  

---

## Closed-Loop Feedback System

The most important system design element:

**Insights → Operational Feedback Loop**

- Intelligence feeds directly back into RCA routing  
- Ensures:
  - High-risk issues are prioritized  
  - Improvements are reinforced  
  - New issues are monitored early  

This transforms RCA from a reporting exercise into an **operational driver**.

---

## Example Outputs

### Leadership Report Includes:
- Executive Summary  
- Top Risks  
- Top Improvements  
- New Issues  
- Recommendations  

---

### Operational Outputs:
- Engineering tickets  
- Knowledge base updates  
- Automation opportunities  
- Support alerts  

---

## Screenshots

### Architecture Diagram
![Architecture](architecture-workflow.png)

### Process Flow
![Process](process-workflow.png)

### Leadership Email Output
![Leadership Email](sample-leadership-email.png)

### Engineering Task Example
![Engineering Task](sample-engineering-ticket.png)

### Knowledge Task Example
![Knowledge Task](sample-knowledge-ticket.png)

### Monitoring Alert
![Monitoring Alert](sample-monitoring-alert.png)

---

## Tech Stack

- **n8n** (workflow orchestration)  
- **OpenAI API** (analysis + insight generation)  
- **Google Sheets** (data source + logging)  
- Email integrations (Gmail / SMTP)  

---

## Setup

1. Import workflow JSON into n8n  
2. Connect Google Sheets dataset  
3. Configure OpenAI credentials  
4. Define RCA categories and routing logic  
5. Set up email delivery node  
6. Test with sample RCA dataset  
7. Iterate on prompts and thresholds  

---

## Key Takeaways

- Demonstrates **end-to-end RCA operationalization**  
- Connects **data → insight → action**  
- Combines **rules-based systems with AI reasoning**  
- Enables **proactive support operations**  
- Introduces a **closed-loop improvement system**  

---

## Why this matters

Most teams stop at identifying problems.

This system shows how to:

> **Turn root cause insights into real operational change.**

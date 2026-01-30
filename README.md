# Google Ads Performance Analyzer (Agentic AI using LangChain)

## Overview

This project is an **Agentic AI system** designed to **automate Google Ads performance analysis and optimization insights**.

The system reads campaign-level data, calculates key performance metrics, identifies inefficiencies, and generates actionable recommendations using a combination of **rule-based logic and LLM reasoning**.

It is built to support **day-to-day paid marketing operations** where fast, consistent, and explainable insights are required.

---

## Business Problem

Google Ads performance monitoring typically involves:

* Manual KPI calculation
* Repetitive analysis of CTR, CPC, and CPA
* Subjective decision-making based on experience

As campaign volume grows, this process becomes:

* Time-consuming
* Error-prone
* Difficult to scale

---

## Solution Approach

This system automates the complete analysis workflow.

Once campaign data is provided, the agent:

1. Processes performance metrics
2. Evaluates campaigns against defined efficiency thresholds
3. Identifies underperforming and high-performing campaigns
4. Produces clear optimization recommendations in natural language

The entire flow runs automatically with minimal human intervention.

---

## Agentic Design

The solution is implemented as an **Agentic AI pipeline**:

* **Observation**: Reads Google Ads campaign data
* **Analysis**: Computes CTR, CPC, and CPA
* **Decision**: Applies marketing rules to detect issues
* **Action**: Generates optimization recommendations using an LLM

LangChain enables the agent to:

* Use tools independently
* Reason step-by-step
* Control execution flow dynamically

---

## Technology Stack

* Python
* LangChain
* Groq LLM (LLaMA-3)
* Pandas
* CSV-based campaign data

---

## Project Structure

---

## Metrics Evaluated

The system focuses on commonly used paid media KPIs:

* **CTR (Click-Through Rate)**
* **CPC (Cost per Click)**
* **CPA (Cost per Acquisition)**

### Evaluation Logic

* Low CTR indicates ad creative or keyword relevance issues
* High CPC suggests bidding inefficiency
* High CPA highlights targeting or conversion quality problems
* Strong conversion volume indicates scalable opportunities

Thresholds are configurable based on business requirements.

---

## Execution Flow

1. Campaign data is loaded from CSV
2. KPIs are calculated programmatically
3. Performance issues are detected using rule-based logic
4. The agent generates optimization recommendations
5. Final insights are returned in a readable format

---

## Sample Output

```
Campaign: Search_Firewall
Issues Detected:
- Low CTR
- High CPA

Recommended Actions:
- Improve ad copy relevance
- Refine keyword targeting
- Reallocate budget toward higher converting campaigns
```

---

## Practical Applications

* Daily Google Ads performance monitoring
* Consistent optimization recommendations
* Analyst workload reduction
* Decision support for paid media teams

---

## Extensibility

The system is designed to be easily extended:

* Integration with Google Ads API
* Historical performance memory
* Automated reporting
* Campaign-level or keyword-level analysis
* Dashboard or workflow automation


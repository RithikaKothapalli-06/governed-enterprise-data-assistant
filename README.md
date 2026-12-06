
# Governed Enterprise Data Assistant with Agentic AI and Observability

A conversational AI assistant for enterprise data interaction, combining LangGraph-based agent workflows, Databricks integration, SQL validation, policy-based access controls, and application observability.

## Overview

Enterprise data environments require more than a natural-language interface. AI applications interacting with business data also need appropriate execution controls, sensitive information protection, and visibility into application behaviour.

This project involved developing a conversational data assistant using Python, FastAPI, and LangGraph to query Databricks data.

The application incorporated SQL validation, PII protection, and policy-based access controls to govern agent-driven data interaction.

The solution was containerized and deployed on Azure Kubernetes Service (AKS), using Docker, Helm, and Terraform. Azure OpenAI, Azure Key Vault, and Redis were integrated into the application environment.

OpenTelemetry was integrated with Azure Monitor and Application Insights to track agent execution, LLM usage, routing latency, and SQL errors.

## Problem Statement

Conversational AI applications that interact with enterprise databases need to address several engineering concerns beyond generating responses.

These include:

- Controlled access to enterprise data.
- Validation of generated SQL.
- Protection of personally identifiable information.
- Policy-based execution controls.
- Reliable application deployment.
- Visibility into agent execution and application behaviour.
- Monitoring of LLM usage, latency, and SQL errors.

The objective was to develop a conversational data assistant that combined natural-language interaction with governed data access and operational observability.

## Project Objectives

- Develop a conversational AI assistant for Databricks data interaction.
- Implement agent workflows using LangGraph.
- Develop backend services using Python and FastAPI.
- Integrate SQL validation into the query workflow.
- Incorporate PII protection.
- Implement policy-based access controls.
- Integrate Azure OpenAI, Azure Key Vault, and Redis.
- Containerize and deploy the application on AKS.
- Provision infrastructure using Terraform.
- Integrate OpenTelemetry with Azure Monitor and Application Insights.
- Monitor agent execution, LLM usage, routing latency, and SQL errors.

## System Architecture

- [System Architecture](diagrams/system-architecture.md)
- [Agent Workflow](diagrams/agent-workflow.md)
- [Governance and Execution Controls](diagrams/governance-controls.md)
- [Observability Architecture](diagrams/observability-architecture.md)

## Agent Workflow

The application uses LangGraph to implement the conversational agent workflow.

Python and FastAPI provide the application backend, while Databricks integration supports enterprise data interaction.

The workflow incorporates SQL validation, PII protection, and policy-based execution controls.

See [Agent Workflow](diagrams/agent-workflow.md).

## Data Governance and Execution Controls

Enterprise data interaction requires safeguards around query execution and sensitive information.

The application incorporated the following mechanisms:

### SQL Validation

SQL validation was integrated into the agent-driven data interaction workflow.

### PII Protection

PII protection was incorporated to address the handling of sensitive information.

### Policy-Based Access Controls

Policy-based controls were implemented to govern agent-driven data access and execution.

These mechanisms form part of the application's governed data interaction approach.

See [Governance and Execution Controls](diagrams/governance-controls.md).

## Deployment and Infrastructure

The application was containerized and deployed on Azure Kubernetes Service.

The deployment and infrastructure stack included:

- Docker for containerization.
- Helm for Kubernetes deployment.
- Azure Kubernetes Service (AKS) as the deployment environment.
- Terraform for infrastructure provisioning.
- Azure Key Vault integration.
- Redis integration.

## Observability and Monitoring

OpenTelemetry was integrated with Azure Monitor and Application Insights.

The implementation tracked:

- Agent execution.
- LLM usage.
- Agent routing latency.
- SQL errors.

Observability provides visibility into application execution and helps identify operational issues in agent-based systems.

See [Observability Architecture](diagrams/observability-architecture.md).

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Backend | FastAPI |
| Agent Framework | LangGraph |
| Data Platform | Databricks |
| LLM Integration | Azure OpenAI |
| Security | SQL Validation, PII Protection, Policy-Based Access Controls |
| Infrastructure | Azure Kubernetes Service |
| Containerization | Docker |
| Deployment | Helm |
| Infrastructure Provisioning | Terraform |
| Application Services | Azure Key Vault, Redis |
| Observability | OpenTelemetry |
| Monitoring | Azure Monitor, Application Insights |

## Key Engineering Contributions

- Developed a conversational AI assistant using Python, FastAPI, and LangGraph.
- Integrated the application with Databricks for enterprise data querying.
- Incorporated SQL validation, PII protection, and policy-based access controls.
- Containerized and deployed the application on Azure Kubernetes Service.
- Used Docker and Helm for containerization and deployment.
- Used Terraform for infrastructure provisioning.
- Integrated Azure OpenAI, Azure Key Vault, and Redis.
- Integrated OpenTelemetry with Azure Monitor and Application Insights.
- Implemented monitoring of agent execution, LLM usage, routing latency, and SQL errors.

## Engineering Challenges

### Governed Data Interaction

Conversational data assistants need to operate within appropriate data-access boundaries.

The application incorporated SQL validation, PII protection, and policy-based execution controls.

### Agent Execution Visibility

Understanding how an agent behaves requires visibility into its execution and routing behaviour.

OpenTelemetry was integrated with Azure monitoring services to track execution, LLM usage, routing latency, and SQL errors.

### Deployment of AI Applications

Agent-based applications require an appropriate deployment environment.

The solution was containerized and deployed on AKS using Docker and Helm, with Terraform used for infrastructure provisioning.

### Enterprise Service Integration

The application incorporated Azure OpenAI, Azure Key Vault, and Redis as part of its technology environment.

## Research Relevance

This project connects to several areas of applied AI and systems research:

- Trustworthy and Governed AI Systems
- LLM-Based Data Access
- Agent Execution Reliability
- SQL Validation for LLM Applications
- PII Protection in AI Workflows
- LLM Observability
- Distributed AI Application Deployment
- Monitoring of Agent-Based Systems

## Potential Research Directions

The following are potential areas for further investigation, not claims of completed experiments:

- Evaluating SQL validation approaches for LLM-generated queries.
- Investigating policy enforcement in agent-driven data access.
- Studying PII protection mechanisms in conversational data systems.
- Evaluating observability metrics for agent execution.
- Investigating the relationship between routing latency and multi-step agent workflows.
- Exploring monitoring strategies for LLM usage and SQL errors.
- Studying reliability and operational considerations for deploying agentic applications on Kubernetes.

## Project Outcomes

The work resulted in a conversational enterprise data assistant deployed on Azure Kubernetes Service.

The implementation brought together:

- LangGraph-based conversational agent workflows.
- Databricks data interaction.
- SQL validation and policy-based execution controls.
- PII protection.
- Containerized deployment and infrastructure provisioning.
- Agent observability through OpenTelemetry and Azure monitoring services.

## Confidentiality Notice

This repository contains sanitized technical documentation describing a professional project.

The original implementation was developed in a professional environment. Company source code, internal database schemas, customer information, credentials, proprietary configurations, and confidential infrastructure details are not included.

The architecture diagrams and examples are conceptual reconstructions based on documented project components. They are not reproductions of internal company infrastructure.

---

**Focus Areas:** Agentic AI | Enterprise Data Systems | AI Governance | Databricks | LLM Observability | Secure AI Applications | Cloud-Native Deployment


# Technical Methodology

## 1. Backend Development

Python and FastAPI were used to develop the application backend and support conversational interaction.

## 2. Agent Workflow

LangGraph was used to implement the conversational agent workflow.

## 3. LLM Integration

Azure OpenAI was integrated into the application.

## 4. Enterprise Data Interaction

Databricks was integrated as the enterprise data platform for querying data.

## 5. Governance and Validation

The application incorporated:

- SQL validation.
- PII protection.
- Policy-based access controls.

These mechanisms supported governed agent-driven data interaction.

## 6. Containerization and Deployment

The application was containerized using Docker and deployed on Azure Kubernetes Service.

Helm was used for deployment, while Terraform supported infrastructure provisioning.

## 7. Cloud Service Integration

Azure OpenAI, Azure Key Vault, and Redis were integrated into the application environment.

## 8. Observability

OpenTelemetry was integrated with Azure Monitor and Application Insights.

The implementation tracked agent execution, LLM usage, routing latency, and SQL errors.


# Technology Decisions

| Technology | Role |
|---|---|
| Python | Application development |
| FastAPI | Backend services |
| LangGraph | Agent workflow orchestration |
| Azure OpenAI | LLM integration |
| Databricks | Enterprise data interaction |
| Docker | Containerization |
| Azure Kubernetes Service | Application deployment |
| Helm | Kubernetes deployment management |
| Terraform | Infrastructure provisioning |
| Azure Key Vault | Integrated cloud service |
| Redis | Integrated application service |
| OpenTelemetry | Observability instrumentation |
| Azure Monitor | Monitoring |
| Application Insights | Application observability |

## Architectural Considerations

### Agent Workflow Management

LangGraph was used to manage the conversational agent workflow.

### Backend Architecture

FastAPI provided the backend application layer.

### Enterprise Data Interaction

Databricks was integrated to support enterprise data querying.

### Governance

SQL validation, PII protection, and policy-based access controls were incorporated into the application.

### Cloud-Native Deployment

Docker, AKS, Helm, and Terraform supported application containerization, deployment, and infrastructure provisioning.

### Observability

OpenTelemetry was integrated with Azure monitoring services to provide visibility into agent execution and application behaviour.

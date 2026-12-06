
# System Architecture

This diagram represents the major components of the governed enterprise data assistant.

```mermaid
flowchart TD
    A["Business User"] --> B["Conversational Request"]

    B --> C["FastAPI Backend"]

    C --> D["LangGraph Agent Workflow"]

    D <--> E["Azure OpenAI"]

    D --> F["Governed Data Interaction"]

    F --> G["SQL Validation"]

    F --> H["PII Protection"]

    F --> I["Policy-Based Access Controls"]

    G --> J["Databricks Data"]

    H --> J

    I --> J

    J --> K["Query Results"]

    K --> L["Agent Response Processing"]

    L --> M["User-Facing Response"]

    N["Azure Key Vault"] -.-> C
    O["Redis"] -.-> C

    C -.-> P["OpenTelemetry"]

    D -.-> P

    P --> Q["Azure Monitor"]

    P --> R["Application Insights"]
```

## Architecture Components

| Component | Responsibility |
|---|---|
| FastAPI | Application backend |
| LangGraph | Conversational agent workflow |
| Azure OpenAI | LLM integration |
| Databricks | Enterprise data interaction |
| SQL Validation | Query validation |
| PII Protection | Sensitive information protection |
| Policy-Based Controls | Governed data interaction |
| Azure Key Vault | Integrated cloud service |
| Redis | Integrated application service |
| OpenTelemetry | Observability instrumentation |
| Azure Monitor | Monitoring |
| Application Insights | Application observability |

Note: Supporting services are shown as integrations, not as verified direct connections to particular internal components.
```


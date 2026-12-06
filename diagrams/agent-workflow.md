
# Conversational Agent Workflow

This diagram illustrates the high-level request-processing workflow of the enterprise data assistant.

```mermaid
flowchart TD
    A["User Submits Data Question"]

    A --> B["FastAPI Request Handling"]

    B --> C["LangGraph Agent Workflow"]

    C --> D["LLM-Assisted Request Processing"]

    D --> E["Prepare Data Query"]

    E --> F["SQL Validation"]

    F --> G["Policy-Based Access Controls"]

    G --> H["PII Protection"]

    H --> I["Databricks Data Interaction"]

    I --> J["Retrieve Query Results"]

    J --> K["Agent Response Processing"]

    K --> L["Return Conversational Response"]
```

## Workflow Description

1. The user submits a natural-language data question.
2. FastAPI handles the application request.
3. LangGraph manages the conversational agent workflow.
4. Azure OpenAI is integrated into the agent application.
5. The workflow prepares the data query.
6. SQL validation is incorporated.
7. Policy-based access controls and PII protection are applied.
8. The application interacts with Databricks data.
9. Results are processed and returned through the conversational interface.

Note: This is a conceptual request flow, not a verified execution trace or exact sequence of the original implementation.

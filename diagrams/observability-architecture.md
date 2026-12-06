
# Agent Observability and Monitoring Architecture

This diagram represents the observability integration used to monitor the enterprise data assistant.

```mermaid
flowchart TD
    A["FastAPI Application"] --> D["OpenTelemetry"]

    B["LangGraph Agent Workflow"] --> D

    C["LLM and Query Operations"] --> D

    D --> E["Telemetry Data"]

    E --> F["Azure Monitor"]

    E --> G["Application Insights"]

    H["Agent Execution"] --> I["Execution Tracking"]

    J["LLM Usage"] --> K["Usage Monitoring"]

    L["Agent Routing"] --> M["Routing Latency"]

    N["SQL Operations"] --> O["SQL Error Tracking"]

    I --> D

    K --> D

    M --> D

    O --> D
```

## Observability Areas

| Area | What was tracked |
|---|---|
| Agent execution | Agent execution activity |
| LLM usage | LLM usage |
| Agent routing | Routing latency |
| SQL operations | SQL errors |

## Technology Integration

- OpenTelemetry was used for observability instrumentation.
- Azure Monitor was integrated for monitoring.
- Application Insights was integrated for application-level observability.

## Why Observability Matters

Agent-based applications involve multiple processing stages and LLM interactions.

Monitoring execution, usage, routing latency, and SQL errors helps provide visibility into application behaviour and operational issues.

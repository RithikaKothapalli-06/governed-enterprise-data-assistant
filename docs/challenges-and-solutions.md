
# Engineering Challenges and Approaches

## 1. Governed Data Interaction

**Challenge:** Conversational agents interacting with enterprise data require appropriate execution controls.

**Approach:** Incorporated SQL validation, PII protection, and policy-based access controls.

## 2. Agent Workflow Management

**Challenge:** Conversational data interaction involves coordinated processing through an agent workflow.

**Approach:** Used LangGraph to implement the conversational agent workflow.

## 3. Application Deployment

**Challenge:** The application needed to run in a cloud-native deployment environment.

**Approach:** Containerized and deployed the application on AKS using Docker and Helm, with Terraform for infrastructure provisioning.

## 4. Application Observability

**Challenge:** Agent execution, LLM usage, routing latency, and SQL errors require visibility.

**Approach:** Integrated OpenTelemetry with Azure Monitor and Application Insights.

## 5. Enterprise Service Integration

**Challenge:** The application required integration with supporting cloud and application services.

**Approach:** Integrated Azure OpenAI, Azure Key Vault, and Redis into the application environment.

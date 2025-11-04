# Top Agent Tools Research: GCP, Azure, and OpenSource (2025)

**Research Date:** November 2025
**Format:** Top 2 tools per capability for GCP & Azure, Top 1 for OpenSource

---

## 1. Agent Identity & Authorization

### Agent ID (Centric / IAM Service Agents)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Service Agents** - Google-managed service accounts that allow services to access resources automatically | **Workload Identity** - Allows workloads to impersonate service accounts without managing keys |
| **Azure** | **Managed Identity** - Azure AD identities for Azure services without credential management | **Service Principals** - Application identities for automated access to resources |
| **OpenSource** | **Keycloak** - Open-source identity and access management with service account support |

### Agent Authorization

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **IAM Roles & Policies** - Fine-grained access control for service agents | **Policy Intelligence** - Recommends and enforces least-privilege access |
| **Azure** | **Azure RBAC** - Role-based access control with built-in and custom roles | **Azure AD Conditional Access** - Context-aware authorization policies |
| **OpenSource** | **Open Policy Agent (OPA)** - Policy-based control for cloud-native environments |

### Auth Token Management

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Workload Identity Federation** - Exchange external credentials for Google Cloud tokens (OAuth 2.0 token exchange) | **Security Token Service (STS)** - Short-lived token generation and exchange |
| **Azure** | **Managed Identity Token Service** - Automatic token acquisition and refresh for Azure resources | **Azure AD Token Service** - OAuth 2.0/OIDC token management |
| **OpenSource** | **Keycloak** - Comprehensive OAuth 2.0/OIDC token management |

### Secret Management

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Secret Manager** - Secure storage with automatic replication, versioning, and IAM integration | **Cloud KMS** - Cryptographic key management with HSM support |
| **Azure** | **Azure Key Vault** - Keys, secrets, and certificates with HSM protection and auto-rotation | **Azure Managed HSM** - Dedicated HSM for cryptographic operations |
| **OpenSource** | **HashiCorp Vault** - Multi-cloud secret management with dynamic secrets, encryption as a service |

### Certificate Management

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Certificate Authority Service** - Managed private CA with automated certificate lifecycle | **Certificate Manager** - Automated provisioning and management of SSL/TLS certificates |
| **Azure** | **Azure Key Vault Certificates** - Lifecycle management with automatic renewal | **Azure App Service Certificates** - SSL/TLS certificates for Azure services |
| **OpenSource** | **cert-manager (Kubernetes)** - Automated certificate management and renewal for cloud VMs |

---

## 2. Agent API Gateway & Networking

### API Gateway (Routing, Load Balancing, Service Auth)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Apigee** - Enterprise API management with analytics, security, and monetization | **Cloud API Gateway** - Fully managed gateway for serverless workloads |
| **Azure** | **Azure API Management** - Comprehensive API management with policies, monitoring | **Azure Application Gateway** - Layer-7 load balancer with WAF and SSL termination |
| **OpenSource** | **Kong Gateway** - Cloud-native API gateway with plugins for auth, rate limiting, logging |

### Service Mesh Sidecar

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Anthos Service Mesh (Istio)** - Google's managed Istio distribution with observability | **Cloud Service Mesh** - Fully managed service mesh on GKE |
| **Azure** | **Istio on AKS** - Self-managed Istio service mesh on Azure Kubernetes Service | **Open Service Mesh (OSM)** - Microsoft-supported lightweight service mesh |
| **OpenSource** | **Linkerd** - Lightweight, secure service mesh with better performance than Istio (163ms faster at p99) |

### Circuit Breakers & Fallbacks

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Istio Traffic Management** - Built-in circuit breakers, retries, and timeouts | **Cloud Load Balancing** - Health checks and automatic failover |
| **Azure** | **Azure API Management Policies** - Circuit breaker patterns with retry and fallback | **Azure Application Gateway** - Health probes and backend pool management |
| **OpenSource** | **Resilience4j** - Java library for circuit breakers, rate limiting, retry, bulkhead isolation |

*Alternative:* **Polly** (.NET library for resilience patterns)

### Cross-Cloud Networking (Private Links)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Cross-Cloud Interconnect** - Private connectivity to other cloud providers (Azure, AWS) | **Cloud VPN (HA VPN)** - IPsec VPN with 99.99% SLA for cross-cloud connectivity |
| **Azure** | **Azure ExpressRoute** - Private connection to other clouds via partner interconnects | **VPN Gateway (Active-Active)** - High-availability VPN for cross-cloud scenarios |
| **OpenSource** | **WireGuard** - Modern, fast VPN protocol for secure cross-cloud networking |

### Agent Callbacks (WebSockets, Long Polling, Streamable HTTP SSE)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Cloud Run with WebSockets** - Serverless WebSocket support (GA 2024) | **Firebase Realtime Database** - Real-time synchronization with server-sent events |
| **Azure** | **Azure SignalR Service** - Fully managed real-time messaging with WebSockets/SSE | **Azure Web PubSub** - Publish-subscribe messaging for real-time applications |
| **OpenSource** | **Socket.IO** - Real-time bidirectional communication with WebSocket, fallback to long polling |

---

## 3. Agent Frameworks/Blueprints

### Agent Framework

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Agent Engine (Reasoning Engine)** - Managed LangChain framework for building agents | **Vertex AI Agent Builder** - No-code/low-code agent development with Gemini |
| **Azure** | **Azure AI Foundry Agent Service** - Multi-agent orchestration with Semantic Kernel and AutoGen | **Semantic Kernel** - Open-source SDK for AI orchestration (Microsoft) |
| **OpenSource** | **LangGraph** - Graph-based stateful agent workflows (most popular for complex agents) |

### Ready-to-Go Bootstrap

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Agent Builder Templates** - Pre-built agent templates for common use cases | **Google GenAI SDK Samples** - Quick-start templates for Gemini agents |
| **Azure** | **Azure AI Foundry Agent Templates** - Enterprise-ready agent templates with MCP support | **Semantic Kernel Starter Templates** - .NET/Python templates for rapid development |
| **OpenSource** | **CrewAI Templates** - Role-based multi-agent templates with predefined workflows |

---

## 4. Agent Governance

### Agent Registry

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Model Registry** - Track agent models, versions, and metadata | **Artifact Registry** - Store and manage agent artifacts, containers |
| **Azure** | **Azure AI Foundry Model Registry** - Centralized model and agent tracking | **Azure Machine Learning Registry** - Cross-workspace model and asset management |
| **OpenSource** | **MLflow Model Registry** - Open-source model versioning and lifecycle management |

### Agent Guardrails

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Responsible AI Toolkit** - Content filtering, safety ratings, grounding checks | **Cloud DLP API** - Data loss prevention and PII detection |
| **Azure** | **Azure AI Content Safety** - Real-time content moderation and safety filters | **Azure OpenAI Content Filters** - Built-in jailbreak, harm prevention |
| **OpenSource** | **NeMo Guardrails** - NVIDIA's open-source guardrails for conversational AI (programmable rules) |

### Agent Cards

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Model Cards** - Automated documentation for model transparency | **Model Card Toolkit** - Generate standardized model documentation |
| **Azure** | **Azure AI Foundry Model Cards** - Built-in model card generation and documentation | **Responsible AI Dashboard** - Comprehensive model documentation and fairness metrics |
| **OpenSource** | **Model Card Toolkit (TensorFlow)** - Open-source library for generating model cards |

### RAI (Responsible AI)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Responsible AI Toolkit** - Fairness, explainability, privacy tools | **Cloud AI Platform Explainability** - Feature attributions and model interpretability |
| **Azure** | **Azure Responsible AI Dashboard** - End-to-end RAI assessment and mitigation | **Fairlearn Integration** - Fairness assessment and bias mitigation |
| **OpenSource** | **AI Fairness 360 (IBM)** - Comprehensive toolkit for detecting and mitigating bias |

### Agent Evals

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Evaluation Service** - Automated evaluation with custom metrics | **Vertex AI Rapid Eval** - Quick evaluation of agent responses |
| **Azure** | **Azure AI Evaluation SDK** - Comprehensive evaluation framework in AI Foundry | **Prompt Flow Evaluation** - Built-in evaluation for agent workflows |
| **OpenSource** | **Langfuse** - Open-source LLM evaluation with tracing and metrics (50K events/month free) |

### Agent Evals (LLM as a Judge)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Gen AI Evaluation** - Use Gemini models as judges for evaluation | **AutoSxS (Automatic Side-by-Side)** - Automated LLM-based comparison |
| **Azure** | **Azure OpenAI Evaluation** - GPT-4 as judge for agent response quality | **AI Foundry Evaluation Metrics** - Built-in LLM-as-judge evaluators |
| **OpenSource** | **DSPy LLM Judge** - Programmatic LLM evaluation with optimization (46.2% → 64.0% accuracy improvement) |

### Agent Model/System Card

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Model Cards** - Comprehensive model documentation with transparency artifacts | **Vertex AI Metadata Store** - Track model lineage and metadata |
| **Azure** | **Azure AI System Cards** - Document AI system architecture, data, and governance | **Azure ML Model Registry Documentation** - Attach model cards to registered models |
| **OpenSource** | **CRAI-MCF Framework** - Comprehensive Responsible AI Model Card Framework (quantitative approach) |

---

## 5. Agent Workflow & Orchestration

### Agent Compute (AKS, Cloud Run, V4s, AI Foundry)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Cloud Run** - Serverless containers with auto-scaling and GPU support | **Vertex AI Workbench** - Managed JupyterLab for agent development and deployment |
| **Azure** | **Azure Container Apps** - Serverless containers with built-in AI model integration and GPU support | **Azure Kubernetes Service (AKS)** - Managed Kubernetes with KAITO for AI model deployment |
| **OpenSource** | **Kubernetes** - Container orchestration with extensive AI/ML operator ecosystem |

### Agent Workflow and Job Management

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Pipelines** - Serverless ML workflow orchestration (Kubeflow-based) | **Cloud Composer (Airflow)** - Managed Apache Airflow for complex workflows |
| **Azure** | **Azure AI Foundry Multi-Agent Workflows** - Stateful orchestration with error recovery | **Azure Data Factory** - ETL and data workflow orchestration |
| **OpenSource** | **Temporal** - Durable workflow engine with fault tolerance (code survives crashes, week-long delays) |

### Background Job Execution

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Cloud Tasks** - Asynchronous task queue with rate limiting and retries | **Cloud Scheduler** - Cron job service for scheduled execution |
| **Azure** | **Azure Functions** - Event-driven serverless compute for background jobs | **Azure Batch** - Large-scale job scheduling and compute management |
| **OpenSource** | **Celery** - Distributed task queue for Python (battle-tested, widely adopted) |

---

## 6. Agent Tools

### Agent Tools (API)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Extensions** - Pre-built and custom function calling for agents | **Vertex AI Function Calling** - Native tool/function execution in Gemini |
| **Azure** | **Azure AI Foundry Agent Tools** - Extensible tool framework with Azure Functions integration | **Azure OpenAI Function Calling** - Tools and function execution for GPT models |
| **OpenSource** | **LangChain Tools** - 200+ pre-built tools for agent capabilities |

### MCP Registry

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI MCP Toolbox for Databases** - Structured MCP server connections | **GCP Artifact Registry** - Can host private MCP servers |
| **Azure** | **Azure AI Foundry MCP Integration** - Built-in MCP support (GA Preview as of July 2025) | **Azure Container Registry** - Host private MCP server containers |
| **OpenSource** | **Official MCP Registry** - Launched September 2025, single secure source for MCP servers |

### MCP Servers

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI MCP Server Templates** - Pre-built MCP servers for GCP services | **Cloud Run MCP Hosting** - Serverless hosting for custom MCP servers |
| **Azure** | **Azure AI Foundry MCP Servers** - Native MCP server integration with AI Foundry | **Azure Container Apps** - Host and scale MCP servers |
| **OpenSource** | **Anthropic MCP Servers** - Open-source reference implementations (GitHub) |

### MCP Security Allowlists/Blocklists

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **VPC Service Controls** - Perimeter-based access control for MCP servers | **Cloud Armor** - DDoS protection and WAF for MCP endpoints |
| **Azure** | **Azure Firewall** - Network-level filtering for MCP traffic | **Azure Front Door WAF** - Application-level protection for MCP endpoints |
| **OpenSource** | **Windows MCP Registry (Microsoft)** - Only MCP servers meeting baseline security criteria (announced May 2025) |

### MCP Security Assessments

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Security Command Center** - Vulnerability scanning and security posture management | **Binary Authorization** - Deploy-time security policy enforcement |
| **Azure** | **Microsoft Defender for Cloud** - Security posture assessment and recommendations | **Azure Policy** - Compliance and security policy enforcement |
| **OpenSource** | **OWASP ZAP** - Security testing for MCP endpoints (note: MCP security is immature - June 2025 updates added auth clarifications) |

---

## 7. Agent Context

### Memory Agent

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Conversation History** - Built-in conversation memory in Agent Builder | **Firestore** - Document database for agent memory storage |
| **Azure** | **Azure Managed Redis** - High-performance memory layer for AI agents (dedicated Azure integration) | **Azure Cosmos DB** - Multi-model database with vector search for memory |
| **OpenSource** | **Mem0** - Self-improving memory layer with personalization (integrates with Redis, Qdrant, Chroma) |

### Agent Session Management

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Conversation Sessions** - Managed session tracking in Agent Builder | **Memorystore (Redis)** - In-memory session state management |
| **Azure** | **Azure AI Foundry Session Management** - Built-in session handling with state persistence | **Azure Cache for Redis** - High-performance session storage |
| **OpenSource** | **Zep** - Session-based conversation memory with auto-summarization |

### State Management for Entities

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Firestore** - Real-time entity state synchronization with offline support | **Cloud Spanner** - Globally distributed relational database for complex entity state |
| **Azure** | **Azure Cosmos DB** - Multi-model database with global distribution | **Azure Table Storage** - NoSQL key-value store for lightweight entity state |
| **OpenSource** | **Redis** - In-memory data structure store for fast entity state access |

### Context Management (Vector DB)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Vector Search** - Managed vector similarity search with Gemini integration | **AlloyDB for PostgreSQL (pgvector)** - Relational database with vector embeddings |
| **Azure** | **Azure AI Search** - Hybrid search with vector and keyword capabilities | **Azure Cosmos DB (vector search)** - Multi-model database with vector indexing |
| **OpenSource** | **Pinecone** - Serverless vector database with sub-50ms latency at billion-scale |

---

## 8. Agent Optimization

### Hill Climbing Strategies

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Vizier** - Black-box optimization service for hyperparameter tuning | **Vertex AI Training** - Distributed training with custom optimization algorithms |
| **Azure** | **Azure Machine Learning Hyperparameter Tuning** - Automated parameter optimization | **Azure ML Sweep Jobs** - Parallel hyperparameter search |
| **OpenSource** | **Augmented Hill-Climb (RL)** - 45x sample efficiency improvement over REINVENT |

### Prompt Optimization Tool (DSPy)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Prompt Optimizer** - Automated prompt engineering and optimization | **Vertex AI Studio Prompt Management** - Version control and A/B testing for prompts |
| **Azure** | **Azure AI Foundry Prompt Flow** - Visual prompt engineering with optimization | **Azure OpenAI Prompt Engineering** - Guidance and best practices for prompt optimization |
| **OpenSource** | **DSPy** - Declarative framework for systematic prompt optimization (46.2% → 64.0% accuracy) |

---

## 9. Agent - Core Intelligence

### AI Gateway (Public LLMs)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Model Garden** - Access to 200+ models (Anthropic, Meta, Mistral, Gemini) | **Vertex AI Unified API** - Single API for multiple LLM providers |
| **Azure** | **Azure AI Model Catalog** - 1,800+ models including GPT, Llama, Mistral, and Phi | **Azure OpenAI Service** - Enterprise-grade OpenAI model access with private networking |
| **OpenSource** | **LiteLLM** - Call 100+ LLMs with OpenAI format (Bedrock, Azure, Vertex, HuggingFace) |

### AI Gateway (Proprietary SLM)

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Private Endpoints** - Deploy custom models with private connectivity | **Model Garden Self-Deployed Models** - Host proprietary models on Vertex AI |
| **Azure** | **Azure AI Foundry Custom Models** - Deploy proprietary models with managed infrastructure | **Azure ML Managed Online Endpoints** - Secure deployment of custom SLMs |
| **OpenSource** | **Portkey AI Gateway** - Multi-provider gateway with 200+ LLMs, 50 guardrails ($49/month) |

---

## 10. Agent Observability

### Agent Observability

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Cloud Trace** - Distributed tracing for agent request flows | **Cloud Logging** - Centralized logging with agent-specific filters |
| **Azure** | **Azure Application Insights** - APM with distributed tracing and telemetry | **Azure Monitor** - Comprehensive observability across agent infrastructure |
| **OpenSource** | **Arize Phoenix** - Open-source LLM observability built on OpenTelemetry (strong for RAG, unlimited usage) |

### Agent Cost Tracker

| Cloud Provider | Tool 1 | Tool 2 |
|---------------|---------|---------|
| **GCP** | **Vertex AI Billing Reports** - Token usage, API calls, and cost breakdown by agent | **Cloud Billing API** - Programmatic cost tracking and alerts |
| **Azure** | **Azure Cost Management** - Detailed AI service cost tracking and optimization | **Azure AI Foundry Usage Analytics** - Token and request cost visibility |
| **OpenSource** | **Langfuse** - Open-source cost tracking with token usage analytics (free tier: 50K events/month) |

---

## Summary Statistics

- **Total Categories:** 10
- **Total Capabilities:** 38
- **GCP Tools:** 76
- **Azure Tools:** 76
- **OpenSource Tools:** 38

---

## Key Trends & Insights (2025)

### 1. **Agent Frameworks Maturity**
- LangGraph dominates for complex, stateful workflows
- Azure AI Foundry Agent Service reached GA with multi-agent orchestration
- Vertex AI rebranded Reasoning Engine to Agent Engine (March 2025)

### 2. **MCP (Model Context Protocol) Emergence**
- Official MCP Registry launched (September 2025)
- Security concerns identified (June 2025 spec updates for auth)
- Azure AI Foundry added native MCP support (July 2025 preview)
- Windows MCP Registry enforces baseline security (May 2025)

### 3. **Cross-Cloud Identity Federation**
- Workload Identity Federation enables keyless authentication
- Azure ↔ GCP integration via OAuth 2.0 token exchange
- Akeyless introduced AI Agent Identity Provider (Oct 2025)

### 4. **Observability Consolidation**
- LangSmith and Langfuse lead open-source observability
- Arize Phoenix strong for RAG workloads (OpenTelemetry-based)
- Native cloud observability integrated with agent platforms

### 5. **Responsible AI & Governance**
- Policy Cards introduced for runtime governance (2025)
- CRAI-MCF framework for quantitative model cards
- NeMo Guardrails becoming standard for conversational safety

### 6. **Service Mesh Evolution**
- Linkerd outperforms Istio by 163ms at p99 (2025 benchmarks)
- Ambient mesh architectures reduce sidecar overhead
- Istio graduated CNCF (2025 milestone)

### 7. **Workflow Orchestration Specialization**
- Temporal gaining traction for mission-critical durable workflows
- Prefect for ML workflows with ControlFlow for AI agents
- Airflow remains dominant for batch processing

### 8. **Vector Database Maturation**
- Pinecone leads for production (sub-50ms at billion-scale)
- Weaviate for hybrid search (vector + BM25)
- ChromaDB for prototyping and local development

### 9. **Prompt Engineering Evolution**
- DSPy enabling programmatic prompt optimization
- LLM-as-Judge mainstream for evaluation
- Prompt management becoming first-class feature in agent platforms

### 10. **Compute Options Diversification**
- Cloud Run (GCP) and Container Apps (Azure) with GPU support
- AKS with KAITO for simplified AI model deployment
- Serverless-first for agent workloads

---

## Notes on Research Methodology

This research was conducted through:
- Web search of official documentation (GCP, Azure, Microsoft Learn)
- Industry blogs and technical articles (Medium, DEV Community, InfoQ)
- Academic papers (arXiv, journal publications)
- GitHub repositories and open-source project documentation
- Vendor comparisons and benchmarks (2024-2025)

**Last Updated:** November 2025

---

## Recommendations by Use Case

### **For Enterprise with Multi-Cloud Strategy:**
- Identity: Workload Identity Federation (GCP) + Managed Identity (Azure)
- Secrets: HashiCorp Vault (cross-cloud)
- Observability: Langfuse (open-source) or LangSmith
- Agent Framework: LangGraph (portable)
- Vector DB: Pinecone (cloud-agnostic)

### **For GCP-Native Deployments:**
- Agent Platform: Vertex AI Agent Builder + Agent Engine
- Compute: Cloud Run (serverless) or GKE (complex workloads)
- Memory: Vertex AI Vector Search + Firestore
- Observability: Cloud Trace + Langfuse

### **For Azure-Native Deployments:**
- Agent Platform: Azure AI Foundry Agent Service
- Compute: Azure Container Apps (serverless) or AKS (complex)
- Memory: Azure AI Search + Azure Managed Redis
- Observability: Application Insights + Azure Monitor

### **For Cost-Conscious Startups:**
- Agent Framework: LangGraph + CrewAI (open-source)
- LLM Gateway: LiteLLM (free, open-source)
- Vector DB: ChromaDB (local) → Pinecone (scale)
- Observability: Langfuse (50K events/month free)
- Workflow: Temporal (open-source) or Prefect

### **For Regulated Industries (Finance, Healthcare):**
- Secrets: Azure Key Vault or GCP Secret Manager (compliance certifications)
- Governance: Azure Responsible AI Dashboard or Vertex AI RAI Toolkit
- Model Cards: CRAI-MCF framework
- Guardrails: NeMo Guardrails + native cloud content filters
- Audit: Native cloud logging (Cloud Audit Logs, Azure Monitor)

---

## Changelog

- **Nov 2025**: Initial comprehensive research across 38 capabilities
- Security updates noted for MCP (June 2025 spec changes)
- MCP Registry launch (Sept 2025)
- Azure AI Foundry GA and MCP support (2025)
- Vertex AI Reasoning Engine → Agent Engine rebrand (March 2025)

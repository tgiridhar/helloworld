# Agent2Agent (A2A) Protocol - Architecture Documentation

## Executive Summary

The Agent2Agent (A2A) protocol is an open standard for enabling communication and interoperability between AI agents across different platforms, frameworks, and organizations. Initially introduced by Google in April 2025 and now housed under the Linux Foundation, A2A addresses the critical challenge of agent collaboration in the evolving AI ecosystem.

**Key Benefits:**
- Cross-platform agent interoperability
- Standardized communication patterns
- Secure task delegation and execution
- Dynamic capability discovery
- Framework-agnostic design

---

## Table of Contents

1. [Introduction](#introduction)
2. [Architecture Overview](#architecture-overview)
3. [Core Concepts](#core-concepts)
4. [Protocol Specifications](#protocol-specifications)
5. [Security Model](#security-model)
6. [Use Cases](#use-cases)
7. [Implementation Guide](#implementation-guide)
8. [Industry Adoption](#industry-adoption)
9. [Comparison with Related Technologies](#comparison-with-related-technologies)
10. [Resources](#resources)

---

## Introduction

### What is A2A?

The Agent2Agent (A2A) protocol is an open communication protocol designed specifically for multi-agent systems. It enables AI agents built with different technologies, frameworks, or by different providers to discover each other's capabilities, delegate tasks, and collaborate to achieve complex objectives.

### Problem Statement

As AI agents proliferate across different platforms and organizations, several challenges emerge:
- **Fragmentation**: Agents built on different frameworks cannot communicate
- **Vendor Lock-in**: Organizations are tied to specific agent ecosystems
- **Integration Complexity**: Custom integration required for each agent-to-agent interaction
- **Task Coordination**: No standard way to delegate and track tasks across agents

### Solution

A2A provides a standardized protocol that:
- Enables agent discovery and capability advertisement
- Defines task management lifecycle
- Ensures secure communication channels
- Supports interoperability across diverse agent implementations

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────┐                    ┌─────────────────┐
│   Client Agent  │                    │   Remote Agent  │
│                 │                    │                 │
│  ┌───────────┐  │                    │  ┌───────────┐  │
│  │  A2A      │  │   HTTPS/JSON-RPC   │  │  A2A      │  │
│  │  Client   │◄─┼────────────────────┼─►│  Server   │  │
│  └───────────┘  │                    │  └───────────┘  │
│                 │                    │                 │
│  ┌───────────┐  │                    │  ┌───────────┐  │
│  │ Agent     │  │                    │  │ Agent     │  │
│  │ Logic     │  │                    │  │ Logic     │  │
│  └───────────┘  │                    │  └───────────┘  │
└─────────────────┘                    └─────────────────┘
         │                                      │
         │        ┌──────────────────┐          │
         └───────►│   Agent Card     │◄─────────┘
                  │   (Discovery)    │
                  └──────────────────┘
```

### Components

1. **Client Agent**: Initiates requests and delegates tasks to other agents
2. **Remote Agent**: Receives and processes tasks from client agents
3. **Agent Card**: JSON-formatted capability advertisement
4. **Task Object**: Standardized task representation with lifecycle management
5. **Transport Layer**: HTTPS for secure communication
6. **Message Format**: JSON-RPC 2.0 for data exchange

---

## Core Concepts

### 1. Capability Discovery

Agents advertise their capabilities through an **Agent Card** - a JSON document that describes:
- Agent identity and metadata
- Available operations and skills
- Input/output schemas
- Authentication requirements
- Endpoint URLs

**Example Agent Card Structure:**
```json
{
  "agentId": "travel-booking-agent",
  "name": "Travel Booking Assistant",
  "description": "Handles flight, hotel, and car rental bookings",
  "version": "1.0.0",
  "capabilities": [
    {
      "name": "book_flight",
      "description": "Books airline tickets",
      "inputSchema": { ... },
      "outputSchema": { ... }
    },
    {
      "name": "book_hotel",
      "description": "Reserves hotel rooms",
      "inputSchema": { ... },
      "outputSchema": { ... }
    }
  ],
  "endpoint": "https://api.example.com/a2a",
  "authentication": {
    "type": "oauth2",
    "authorizationUrl": "https://auth.example.com/oauth/authorize"
  }
}
```

### 2. Task Management

Tasks represent units of work delegated between agents. The A2A protocol defines a standardized task lifecycle:

**Task States:**
- `created`: Task has been initiated
- `in_progress`: Agent is actively working on the task
- `completed`: Task finished successfully
- `failed`: Task encountered an error
- `cancelled`: Task was terminated before completion

**Task Object:**
```json
{
  "taskId": "task-12345",
  "status": "in_progress",
  "capability": "book_flight",
  "input": {
    "origin": "SFO",
    "destination": "JFK",
    "date": "2025-11-15",
    "passengers": 1
  },
  "output": null,
  "created": "2025-10-21T10:00:00Z",
  "updated": "2025-10-21T10:01:30Z",
  "metadata": { ... }
}
```

### 3. Communication Protocol

**Transport:**
- **Protocol**: HTTPS (secure by default)
- **Format**: JSON-RPC 2.0

**JSON-RPC 2.0 Request Example:**
```json
{
  "jsonrpc": "2.0",
  "method": "executeTask",
  "params": {
    "capability": "book_flight",
    "input": {
      "origin": "SFO",
      "destination": "JFK",
      "date": "2025-11-15"
    }
  },
  "id": 1
}
```

**JSON-RPC 2.0 Response Example:**
```json
{
  "jsonrpc": "2.0",
  "result": {
    "taskId": "task-12345",
    "status": "completed",
    "output": {
      "confirmationNumber": "ABC123",
      "price": 450.00,
      "currency": "USD"
    }
  },
  "id": 1
}
```

### 4. Long-Running Tasks

For tasks that cannot complete immediately:
- Remote agent returns task with `in_progress` status
- Client agent can poll for status updates
- Remote agent may push notifications (implementation-specific)
- Task object maintains state consistency

**Workflow:**
```
Client Agent              Remote Agent
     │                          │
     ├──── CreateTask ──────────►
     │◄──── TaskCreated ────────┤
     │      (status: in_progress)
     │                          │
     ├──── GetTaskStatus ───────►
     │◄──── TaskStatus ─────────┤
     │      (status: in_progress)
     │                          │
     ├──── GetTaskStatus ───────►
     │◄──── TaskStatus ─────────┤
     │      (status: completed)
     │                          │
```

---

## Protocol Specifications

### API Methods

The A2A protocol defines several core methods:

#### 1. `getAgentCard`
Retrieves the agent's capability card.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "getAgentCard",
  "params": {},
  "id": 1
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "result": {
    "agentId": "...",
    "capabilities": [...]
  },
  "id": 1
}
```

#### 2. `createTask`
Initiates a new task on the remote agent.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "createTask",
  "params": {
    "capability": "capability_name",
    "input": { ... }
  },
  "id": 2
}
```

**Response:**
```json
{
  "jsonrpc": "2.0",
  "result": {
    "taskId": "task-12345",
    "status": "created",
    ...
  },
  "id": 2
}
```

#### 3. `getTaskStatus`
Retrieves the current status of a task.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "getTaskStatus",
  "params": {
    "taskId": "task-12345"
  },
  "id": 3
}
```

#### 4. `cancelTask`
Requests cancellation of an in-progress task.

**Request:**
```json
{
  "jsonrpc": "2.0",
  "method": "cancelTask",
  "params": {
    "taskId": "task-12345"
  },
  "id": 4
}
```

### Error Handling

Standard JSON-RPC 2.0 error responses:

```json
{
  "jsonrpc": "2.0",
  "error": {
    "code": -32600,
    "message": "Invalid Request",
    "data": {
      "details": "Missing required parameter: capability"
    }
  },
  "id": null
}
```

**Common Error Codes:**
- `-32700`: Parse error
- `-32600`: Invalid request
- `-32601`: Method not found
- `-32602`: Invalid params
- `-32603`: Internal error
- Application-specific codes: `-32000` to `-32099`

---

## Security Model

### Authentication Schemes

A2A supports security schemes aligned with the OpenAPI specification:

#### 1. API Keys
Simple token-based authentication for basic scenarios.

```json
{
  "authentication": {
    "type": "apiKey",
    "in": "header",
    "name": "X-API-Key"
  }
}
```

#### 2. OAuth 2.0
Industry-standard authorization framework for delegated access.

```json
{
  "authentication": {
    "type": "oauth2",
    "flows": {
      "authorizationCode": {
        "authorizationUrl": "https://auth.example.com/oauth/authorize",
        "tokenUrl": "https://auth.example.com/oauth/token",
        "scopes": {
          "read:tasks": "Read task information",
          "write:tasks": "Create and modify tasks"
        }
      }
    }
  }
}
```

#### 3. OpenID Connect (OIDC)
Authentication layer on top of OAuth 2.0 for identity verification.

```json
{
  "authentication": {
    "type": "openIdConnect",
    "openIdConnectUrl": "https://auth.example.com/.well-known/openid-configuration"
  }
}
```

### Transport Security

- **HTTPS Required**: All A2A communication must use HTTPS
- **TLS 1.2+**: Minimum TLS version 1.2 recommended
- **Certificate Validation**: Agents should validate server certificates

### Authorization

- Agents can define fine-grained permissions per capability
- Task execution requires proper authorization
- Scope-based access control supported through OAuth 2.0

### Data Privacy

- Sensitive data should be encrypted in transit and at rest
- Agents should implement data retention policies
- GDPR and privacy regulation compliance considerations

---

## Use Cases

### 1. Enterprise Workflow Automation

**Scenario**: HR onboarding process across multiple systems

```
HR Agent ──► IT Provisioning Agent (create accounts)
         ──► Facilities Agent (assign workspace)
         ──► Training Agent (schedule orientation)
         ──► Payroll Agent (setup compensation)
```

Each specialized agent handles its domain while coordinating through A2A.

### 2. E-Commerce Purchase Flow

**Scenario**: Intelligent shopping assistant coordinating with vendor agents

```
Shopping Assistant
    │
    ├──► Inventory Agent (check availability)
    ├──► Pricing Agent (get best price)
    ├──► Payment Agent (process transaction)
    └──► Shipping Agent (arrange delivery)
```

### 3. Customer Support Orchestration

**Scenario**: Customer inquiry routing to specialized support agents

```
Customer Service Agent
    │
    ├──► Technical Support Agent (for technical issues)
    ├──► Billing Agent (for payment questions)
    ├──► Returns Agent (for product returns)
    └──► Escalation Agent (for complex cases)
```

### 4. Research and Analysis

**Scenario**: Multi-agent research system

```
Research Coordinator
    │
    ├──► Web Search Agent (gather information)
    ├──► Data Analysis Agent (process findings)
    ├──► Summarization Agent (create report)
    └──► Fact-Checking Agent (verify claims)
```

### 5. Smart Home Integration

**Scenario**: Central home automation coordinating with device-specific agents

```
Home Assistant
    │
    ├──► Climate Control Agent
    ├──► Security System Agent
    ├──► Lighting Agent
    └──► Entertainment Agent
```

---

## Implementation Guide

### Step 1: Define Your Agent's Capabilities

Create an Agent Card describing what your agent can do:

```json
{
  "agentId": "my-agent",
  "name": "My Custom Agent",
  "description": "Does amazing things",
  "version": "1.0.0",
  "capabilities": [
    {
      "name": "amazing_capability",
      "description": "Performs amazing tasks",
      "inputSchema": {
        "type": "object",
        "properties": {
          "parameter1": { "type": "string" },
          "parameter2": { "type": "number" }
        },
        "required": ["parameter1"]
      },
      "outputSchema": {
        "type": "object",
        "properties": {
          "result": { "type": "string" }
        }
      }
    }
  ],
  "endpoint": "https://my-agent.example.com/a2a"
}
```

### Step 2: Implement A2A Server

Create an HTTPS endpoint that handles JSON-RPC 2.0 requests:

**Python Example (Flask):**
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/a2a', methods=['POST'])
def a2a_endpoint():
    req = request.get_json()
    method = req.get('method')
    params = req.get('params', {})
    req_id = req.get('id')

    if method == 'getAgentCard':
        return jsonify({
            "jsonrpc": "2.0",
            "result": get_agent_card(),
            "id": req_id
        })

    elif method == 'createTask':
        task = create_task(params['capability'], params['input'])
        return jsonify({
            "jsonrpc": "2.0",
            "result": task,
            "id": req_id
        })

    elif method == 'getTaskStatus':
        task = get_task(params['taskId'])
        return jsonify({
            "jsonrpc": "2.0",
            "result": task,
            "id": req_id
        })

    else:
        return jsonify({
            "jsonrpc": "2.0",
            "error": {
                "code": -32601,
                "message": "Method not found"
            },
            "id": req_id
        }), 404

if __name__ == '__main__':
    app.run(ssl_context='adhoc')
```

### Step 3: Implement A2A Client

Create a client to communicate with remote agents:

**Python Example:**
```python
import requests
import json

class A2AClient:
    def __init__(self, endpoint):
        self.endpoint = endpoint
        self.request_id = 0

    def call(self, method, params=None):
        self.request_id += 1
        payload = {
            "jsonrpc": "2.0",
            "method": method,
            "params": params or {},
            "id": self.request_id
        }

        response = requests.post(
            self.endpoint,
            json=payload,
            headers={"Content-Type": "application/json"}
        )

        result = response.json()
        if "error" in result:
            raise Exception(f"A2A Error: {result['error']}")

        return result.get("result")

    def get_agent_card(self):
        return self.call("getAgentCard")

    def create_task(self, capability, input_data):
        return self.call("createTask", {
            "capability": capability,
            "input": input_data
        })

    def get_task_status(self, task_id):
        return self.call("getTaskStatus", {
            "taskId": task_id
        })

# Usage
client = A2AClient("https://remote-agent.example.com/a2a")
agent_card = client.get_agent_card()
print(f"Connected to: {agent_card['name']}")

task = client.create_task("book_flight", {
    "origin": "SFO",
    "destination": "JFK",
    "date": "2025-11-15"
})
print(f"Task created: {task['taskId']}")
```

### Step 4: Implement Task Management

Maintain task state and lifecycle:

```python
from datetime import datetime
from enum import Enum

class TaskStatus(Enum):
    CREATED = "created"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    FAILED = "failed"
    CANCELLED = "cancelled"

class TaskManager:
    def __init__(self):
        self.tasks = {}

    def create_task(self, capability, input_data):
        task_id = generate_task_id()
        task = {
            "taskId": task_id,
            "status": TaskStatus.CREATED.value,
            "capability": capability,
            "input": input_data,
            "output": None,
            "created": datetime.utcnow().isoformat() + "Z",
            "updated": datetime.utcnow().isoformat() + "Z"
        }
        self.tasks[task_id] = task

        # Start async processing
        self.process_task(task_id)

        return task

    def process_task(self, task_id):
        # Update to in_progress
        self.update_task(task_id, TaskStatus.IN_PROGRESS)

        # Execute capability logic
        # ... (async processing)

        # Update to completed
        self.update_task(task_id, TaskStatus.COMPLETED, output={...})

    def update_task(self, task_id, status, output=None):
        task = self.tasks[task_id]
        task["status"] = status.value
        task["updated"] = datetime.utcnow().isoformat() + "Z"
        if output:
            task["output"] = output

    def get_task(self, task_id):
        return self.tasks.get(task_id)
```

### Step 5: Add Security

Implement authentication and authorization:

```python
from functools import wraps
from flask import request, jsonify

def require_auth(f):
    @wraps(f)
    def decorated_function(*args, **kwargs):
        api_key = request.headers.get('X-API-Key')
        if not api_key or not validate_api_key(api_key):
            return jsonify({
                "jsonrpc": "2.0",
                "error": {
                    "code": -32000,
                    "message": "Unauthorized"
                },
                "id": None
            }), 401
        return f(*args, **kwargs)
    return decorated_function

@app.route('/a2a', methods=['POST'])
@require_auth
def a2a_endpoint():
    # ... handler logic
```

### Best Practices

1. **Idempotency**: Design task operations to be idempotent
2. **Timeouts**: Implement reasonable timeouts for long-running tasks
3. **Retries**: Use exponential backoff for failed requests
4. **Validation**: Validate inputs against schemas before processing
5. **Logging**: Comprehensive logging for debugging and auditing
6. **Monitoring**: Track task success rates, latency, and errors
7. **Versioning**: Version your Agent Card and capabilities
8. **Documentation**: Provide clear documentation for each capability

---

## Industry Adoption

### Technology Partners

Over 50 major technology companies have committed to supporting A2A:

**Enterprise Software:**
- Atlassian
- Box
- Intuit
- MongoDB
- PayPal
- Salesforce
- SAP
- ServiceNow
- UKG
- Workday

**Cloud & AI Platforms:**
- Google (initial contributor)
- Microsoft (Azure AI Foundry, Copilot Studio integration)
- IBM

**AI Infrastructure:**
- Cohere
- LangChain

### Platform Integration

**Google Cloud:**
- Cloud Run support
- Agent Engine integration
- Sample implementations and codelabs

**Microsoft Azure:**
- Azure AI Foundry (coming soon)
- Copilot Studio (coming soon)
- Cross-cloud agent collaboration

**Open Source:**
- Linux Foundation governance
- Public GitHub repository
- Community contributions welcome

---

## Comparison with Related Technologies

### A2A vs MCP (Model Context Protocol)

**A2A (Agent2Agent):**
- **Focus**: Agent-to-agent communication
- **Scope**: Multi-agent collaboration and orchestration
- **Use Case**: Task delegation between independent agents
- **Layer**: Application/orchestration layer

**MCP (Model Context Protocol):**
- **Focus**: Model-to-tool communication
- **Scope**: Connecting AI models to data sources and tools
- **Use Case**: Extending model capabilities with external tools
- **Layer**: Model integration layer

**Relationship**: Complementary protocols that work together. An agent using A2A might internally use MCP to access tools and data sources.

### A2A vs Traditional APIs

**A2A:**
- Standardized agent discovery
- Task-oriented with lifecycle management
- Built for AI agent interoperability
- Includes capability advertisement

**Traditional REST APIs:**
- Custom discovery mechanisms
- Request-response pattern
- General-purpose integration
- Requires explicit API documentation

---

## Resources

### Official Resources

- **Website**: https://a2a-protocol.org/
- **Alternative**: https://a2aprotocol.ai/
- **GitHub**: https://github.com/a2aproject/A2A
- **Governance**: Linux Foundation AI & Data

### Documentation

- Protocol specification
- Implementation guides
- API reference
- Code samples

### Tutorials & Samples

- Google Codelabs: Getting Started with A2A
- Purchasing Concierge example
- Remote Seller Agent example

### Community

- GitHub Discussions
- Contributing guidelines
- Issue tracking
- Feature requests

### Blog Posts & Articles

- [Google Developers Blog: Announcing A2A](https://developers.googleblog.com/)
- [Microsoft Cloud Blog: Empowering Multi-Agent Apps](https://www.microsoft.com/)
- [IBM Think: What is Agent2Agent Protocol](https://www.ibm.com/think/)

---

## Conclusion

The Agent2Agent (A2A) protocol represents a significant step forward in AI agent interoperability. By providing a standardized way for agents to discover capabilities, delegate tasks, and collaborate securely, A2A enables the creation of sophisticated multi-agent systems that can work across organizational and platform boundaries.

### Key Takeaways

1. **Open Standard**: A2A is an open protocol governed by the Linux Foundation
2. **Interoperability**: Enables agents from different vendors and frameworks to collaborate
3. **Task-Oriented**: Built around task delegation and lifecycle management
4. **Secure**: Supports modern authentication and authorization schemes
5. **Growing Ecosystem**: Strong industry support from major technology companies

### Future Outlook

As the AI agent ecosystem continues to evolve, A2A is positioned to become the de facto standard for agent communication, similar to how HTTP became the standard for web communication. The protocol's open governance, strong industry backing, and practical design make it well-suited for widespread adoption.

Organizations building AI agent systems should consider A2A for:
- Reducing integration complexity
- Avoiding vendor lock-in
- Enabling scalable multi-agent architectures
- Future-proofing agent investments

---

**Document Version**: 1.0
**Last Updated**: October 21, 2025
**Author**: Architecture Documentation Team
**License**: This documentation is provided for informational purposes

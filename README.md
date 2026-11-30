# Multi-Agent E-Commerce RAG System

**An AWS-powered multi-agent customer support system built with Python, Strands Agents, Amazon Bedrock and Amazon Bedrock AgentCore.**

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)](https://www.python.org/)
[![AWS](https://img.shields.io/badge/AWS-Amazon%20Bedrock-orange?logo=amazon-aws)](https://aws.amazon.com/bedrock/)
[![AI Agents](https://img.shields.io/badge/Architecture-Multi--Agent-purple)](https://strandsagents.com/)
[![RAG](https://img.shields.io/badge/AI-RAG-green)](https://aws.amazon.com/what-is/retrieval-augmented-generation/)

## Overview

The Multi-Agent E-Commerce RAG System is an intelligent customer support solution developed around a simulated e-commerce platform called **NovaMart**.

The system uses multiple specialised AI agents that collaborate to handle customer enquiries, retrieve relevant business policies, check order information and process refund-related decisions.

Rather than relying on a single AI agent to handle every task, the application uses an **orchestrator-worker architecture**. A central orchestrator analyses incoming requests and delegates them to specialised agents according to the customer's needs.

The system also incorporates Retrieval-Augmented Generation (RAG), shared workflow state, safety guardrails and observability to support structured, context-aware customer interactions.

## Architecture

The system follows a hierarchical multi-agent architecture consisting of one orchestrator and four specialist agents.

![NovaMart Architecture Overview](diagrams/architecture-overview.png)

### Agent Responsibilities

| Agent | Model | Responsibility |
|---|---|---|
| **Orchestrator Agent** | Claude 3 Haiku | Analyses customer requests, determines the appropriate workflow and coordinates specialist agents. |
| **Inventory Agent** | Claude 3 Sonnet | Retrieves customer information, order details, order status and customer membership tier from DynamoDB. |
| **Policy Agent** | Claude 3 Sonnet | Coordinates policy retrieval using three specialised retriever agents operating in parallel. |
| **Refund Agent** | Claude 3 Sonnet | Evaluates return and refund eligibility using customer information, order details and applicable policies. |
| **Communication Agent** | Claude 3 Sonnet | Combines workflow results and generates the final customer-facing response. |

### Multi-Agent RAG Workflow

The Policy Agent coordinates three specialised policy retrievers:

- Returns Policy Retriever
- Shipping Policy Retriever
- Warranty Policy Retriever

These retrievers use Amazon Bedrock Knowledge Bases to retrieve relevant policy information.

The retrieval operations run concurrently using Python's `ThreadPoolExecutor`. Their results are subsequently combined, deduplicated and ranked by relevance before being returned to the Policy Agent.

![Agents and Tools Reference](diagrams/agents-and-tools-reference.png)

## Key Features

### 1. Multi-Agent Orchestration

A central orchestrator coordinates specialised agents rather than handling every customer request independently.

Requests are routed according to their intent, allowing different agents to focus on specific responsibilities.

### 2. Parallel Retrieval-Augmented Generation

The Policy Agent coordinates three policy retrievers concurrently, retrieves relevant documents from Amazon Bedrock Knowledge Bases and combines the results.

This provides a structured approach to retrieving information from multiple knowledge sources.

### 3. Shared Workflow State

The application uses a DynamoDB-backed `WorkflowStateTable` to maintain information across agent interactions.

Optimistic locking with version-based conditional writes helps manage concurrent updates and maintain workflow consistency.

### 4. AI Safety Guardrails

Amazon Bedrock Guardrails are incorporated to support responsible AI interactions through:

- Content filtering.
- Personally Identifiable Information (PII) protection.
- Topic restrictions.
- Profanity filtering.

### 5. Observability

The system incorporates AWS observability services to support monitoring and debugging:

- **Amazon CloudWatch:** Application logging.
- **AWS X-Ray:** Request tracing and visibility into agent interactions.

### 6. AgentCore Deployment

The application includes deployment functionality for Amazon Bedrock AgentCore Runtime, with support for configuring memory, guardrails and observability.

## Example Customer Workflows

The system supports different types of customer requests and routes them through the appropriate agents.

| Customer Request | Workflow |
|---|---|
| "I want to return my order ORD-12345." | Orchestrator → Inventory → Refund → Communication |
| "What is the return policy for premium customers?" | Orchestrator → Policy → Parallel RAG Retrieval → Communication |
| "What is my customer tier?" | Orchestrator → Inventory → Communication |
| "How much are 5 items at $29.99 with 10% off?" | Orchestrator handles the calculation directly → Communication |

![Request Flow Scenarios](diagrams/request-flow-scenarios.png)

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11+ |
| Agent Framework | Strands Agents SDK |
| Foundation Models | Anthropic Claude through Amazon Bedrock |
| AI Infrastructure | Amazon Bedrock, Amazon Bedrock AgentCore |
| Retrieval-Augmented Generation | Amazon Bedrock Knowledge Bases |
| Database | Amazon DynamoDB |
| Storage | Amazon S3 |
| Safety | Amazon Bedrock Guardrails |
| Monitoring | Amazon CloudWatch, AWS X-Ray |
| Infrastructure as Code | AWS CloudFormation, AWS CDK |
| Concurrency | Python ThreadPoolExecutor |
| Testing | Python-based automated test suite |

## Project Structure

```text
multi-agent-ecommerce-rag/
│
├── agentcore/
│   └── cdk/                       # AWS CDK infrastructure project
│
├── diagrams/
│   ├── architecture-overview.png
│   ├── agents-and-tools-reference.png
│   └── request-flow-scenarios.png
│
├── infrastructure/
│   ├── clean.py                   # AWS resource cleanup utility
│   ├── seed_data.py               # Sample data and policy seeding
│   └── starter_stack.yaml         # CloudFormation infrastructure
│
├── src/
│   ├── agent_orchestrator.py      # Agent definitions and orchestration
│   ├── agent_observability.py     # Observability functionality
│   ├── agent_utils.py             # Agent and terminal utilities
│   ├── agentcore_cli.py           # AgentCore CLI integration
│   ├── bedrock_kb_retrieval.py    # Knowledge Base retrieval
│   └── demo.py                    # End-to-end demonstration
│
├── tests/
│   └── test_agent.py              # Automated test suite
│
├── .env.example                   # Environment configuration template
├── config.py                      # Central configuration
├── requirements.txt               # Python dependencies
└── README.md
```

## Getting Started

### Prerequisites

Before running the application, ensure you have:

- Python 3.11 or later.
- An AWS account.
- AWS credentials configured locally.
- Access to the required Amazon Bedrock models in your selected AWS region.
- The required AWS infrastructure and services configured.

Some functionality depends on AWS resources, including DynamoDB tables, S3 buckets, Bedrock Knowledge Bases and AgentCore Runtime.

### 1. Clone the Repository

```bash
git clone https://github.com/DILHT/multi-agent-ecommerce-rag.git

cd multi-agent-ecommerce-rag
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create your local environment file:

```bash
cp .env.example .env
```

On Windows CMD:

```cmd
copy .env.example .env
```

Configure the required AWS settings, Knowledge Base IDs and AgentCore deployment values in `.env` as applicable.

**Never commit your `.env` file or AWS credentials to GitHub.**

### 5. Configure AWS

Ensure your AWS credentials are configured and that the required infrastructure is available.

Inspect the application's configuration using:

```bash
python config.py
```

## Running the Application

The repository includes an end-to-end demonstration and an interactive chat interface.

**Run the demonstration:**

```bash
python src/demo.py
```

**Start the interactive agent chat:**

```bash
python src/agent_orchestrator.py chat
```

The interactive experience provides visibility into how the orchestrator delegates requests to specialist agents.

Note: Running the application may require configured AWS services, credentials and model access.

## Testing

The automated test suite supports individual components and the complete workflow.

Run individual test groups:

```bash
python tests/test_agent.py task2
python tests/test_agent.py task3
python tests/test_agent.py task4
python tests/test_agent.py task5
python tests/test_agent.py task6
```

Run the complete suite:

```bash
python tests/test_agent.py all
```

For live end-to-end testing:

```bash
python src/agent_orchestrator.py test
```

AWS-dependent tests require the corresponding services and resources to be configured.

## Engineering Highlights

This project explores several important concepts in modern AI and backend engineering:

- Designing hierarchical multi-agent systems using an orchestrator-worker architecture.
- Implementing specialised AI agents with clearly defined responsibilities and tools.
- Building parallel RAG retrieval workflows using concurrent execution.
- Managing shared application state with DynamoDB and optimistic locking.
- Integrating foundation models through Amazon Bedrock.
- Applying AI safety controls using Bedrock Guardrails.
- Implementing application monitoring and distributed tracing.
- Structuring an AI application for deployment through Amazon Bedrock AgentCore.

## Documentation and Resources

- [Strands Agents SDK](https://github.com/strands-agents/sdk-python)
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/)
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-create.html)
- [DynamoDB Optimistic Locking](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)

## Learning and Acknowledgements

This project was developed as part of the **Udacity AWS Agentic AI Nanodegree**, under the Multi-Agent Systems capstone.

The project provided practical experience in designing, implementing and integrating agentic AI systems using AWS services and modern agent frameworks.

## Author

**Daniel Kasambala**

Computer Science Graduate | AI Engineer | Backend & Agentic AI Systems

- GitHub: [@DILHT](https://github.com/DILHT)
- Location: Lilongwe, Malawi

---

*Built to explore how specialised AI agents can collaborate to solve real-world customer support problems.*

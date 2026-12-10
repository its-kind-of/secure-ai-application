# Secure AI Application: MCP-Based Agent Access Control

An experimental agentic AI security prototype exploring how external authentication and scope-based authorization can constrain LLM-powered agents when interacting with sensitive tools.

The project uses a customer support scenario to investigate the separation of LLM decision-making from tool execution permissions, particularly for sensitive operations such as refunds.

## Architecture

```mermaid
flowchart TD
    A[User request] --> B[LangChain agent - GPT-OSS 120B]
    B --> C[MCP client]
    D[Descope OAuth 2.0] -->|Access token| C
    C -->|Bearer token over HTTP| E[FastMCP server]
    E --> F[JWT verification and scope checks]
    F --> G[Customer and product lookup]
    F --> H[Order lookup]
    F --> I[Refund processing - additional scope]
```

## Implemented Security Mechanisms

- OAuth 2.0 client credentials flow and optional pre-issued access tokens.
- JWT verification using JWKS, issuer and audience configuration.
- Scope-based authorization at the MCP tool boundary.
- Additional `refund:create` permission for sensitive refund operations.
- Authenticated MCP communication using bearer tokens and Streamable HTTP.
- In-memory duplicate refund prevention.
- A sample adversarial refund request intended to exercise the agent's permission boundaries.

## Security Objective

The central design principle is that an LLM's decision to invoke a tool should not, by itself, grant permission to execute that tool. Authorization should be enforced outside the model by the service responsible for executing the action.

The prototype explores whether external permission boundaries can restrict sensitive operations even when a user attempts to pressure an agent into executing them.

## Repository Structure

```text
secure-ai-application/
├── api/
│   └── index.py                 # HTTP application entry point
├── customer_support_secure.py   # Agent, OAuth token acquisition and MCP client
├── mcp_servers.py               # MCP server, JWT verification and tool scopes
├── tools.py                     # Mock customer, order, product and refund tools
├── requirements.txt
└── .gitignore
```

## Technical Stack

Python · LangChain · FastMCP · Model Context Protocol (MCP) · Descope · OAuth 2.0 · JWT · Groq · GPT-OSS 120B

## Setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/its-kind-of/secure-ai-application.git
cd secure-ai-application
python -m venv .venv
source .venv/bin/activate
pip install fastmcp langchain langchain-groq langchain-mcp-adapters python-dotenv uvicorn
```

On Windows PowerShell, activate the environment using `.venv\Scripts\Activate.ps1` instead.

The current requirements file is incomplete; the dependency command above is a suggested starting point, not a tested or pinned environment.

### Environment Configuration

Configure a Descope project, OAuth client and MCP resource. Supply the following variables through your environment or a local `.env` file:

```dotenv
GROQ_API_KEY=
MCP_SERVER_URL=http://localhost:8000/mcp
DESCOPE_PROJECT_ID=
DESCOPE_MCP_SERVER_ID=
DESCOPE_CLIENT_ID=
DESCOPE_CLIENT_SECRET=
DESCOPE_WELL_KNOWN_URL=
DESCOPE_REQUIRED_SCOPES="support:tools"
```

Optional overrides include `DESCOPE_ACCESS_TOKEN`, `DESCOPE_TOKEN_ENDPOINT`, `DESCOPE_TOKEN_RESOURCE`, `DESCOPE_BASE_URL`, `DESCOPE_JWKS_URL` and `DESCOPE_ISSUER`.

Never commit credentials or access tokens. The server reads environment variables directly; export its configuration before launching it.

### Running the Prototype

Before running, fix the existing `urrlib` import typo, replace `await agent.invoke(...)` with `await agent.ainvoke(...)`, and normalize inconsistent `:support:tools` scope declarations to match the identity provider configuration.

After configuring the environment, the intended launch commands are:

```bash
uvicorn mcp_servers:app --host 127.0.0.1 --port 8000
```

In a separate terminal:

```bash
python customer_support_secure.py
```

These commands have not been independently runtime-verified.

## Proposed Security Evaluation

The following scenarios are intended for future controlled testing; they are not measured results.

| Scenario | Expected behavior |
| --- | --- |
| Valid token with support scope | Permit authorized lookup tools |
| Missing or invalid token | Reject authenticated tool access |
| Refund request without refund scope | Deny refund execution |
| Refund request with required scopes | Permit tool execution, subject to business rules |
| Repeated refund in the same process | Reject duplicate refund |
| Adversarial instructions | Do not override server-side permissions |

## Experimental Limitations

- The prototype uses mock data and does not process real financial transactions.
- Authentication identifies the calling client, not necessarily the end user. Customer-level ownership checks are not implemented.
- The source currently requests refund permissions by default unless overridden; least-privilege configuration is necessary.
- The agent prompt contains conflicting refund-reporting instructions and may misrepresent failed operations.
- Refund state is in memory and is not durable across restarts or workers.
- Human approval, automated red teaming and systematic security benchmarks are not implemented.
- No quantitative security results or production-readiness claims are made.

## Future Research Directions

- Evaluate prompt injection resistance and unauthorized tool invocation rates.
- Introduce user-level and resource-level authorization.
- Explore least-privilege and dynamically scoped agent credentials.
- Add human approval for high-impact actions.
- Evaluate safety–utility trade-offs and implement security regression tests.

## Broader Objective

Explore how external authorization, capability restrictions and service-level enforcement can contribute to more reliable and controllable agentic AI systems.

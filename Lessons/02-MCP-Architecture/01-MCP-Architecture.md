# Module 01 - MCP Architecture

---

# Learning Objective

After completing this module, you will understand the complete internal architecture of the Model Context Protocol and how every component works together.

---

# Why Study the Architecture?

Many developers can configure an MCP server by following documentation.

Very few understand **how everything works internally**.

Understanding the architecture allows you to:

- Debug problems faster.
- Design your own MCP servers.
- Understand communication flows.
- Build production-ready integrations.

---

# Complete MCP Architecture

```

                 User
                   │
                   ▼
        Claude Desktop (Client)
                   │
            JSON-RPC Messages
                   │
                   ▼
              MCP Server
        ┌────────┼────────┐
        │        │        │
      Tools   Resources  Prompts
        │
        ▼
 External Services
(Jira, GitHub, Filesystem,
 PostgreSQL, Slack, APIs)

```

---

# Layer 1 — User

The user interacts with an AI application.

Example:

> Show me all Jira bugs assigned to me.

The user never communicates directly with the MCP Server.

---

# Layer 2 — AI Client

The AI Client receives the user's request.

Examples:

- Claude Desktop
- AI-powered IDEs
- Custom AI Applications

Responsibilities:

- Understand user requests.
- Discover available MCP servers.
- Select the correct tool.
- Send JSON-RPC requests.
- Display responses.

---

# Layer 3 — MCP Server

The MCP Server acts as a bridge between the AI Client and external systems.

Responsibilities:

- Receive requests.
- Validate parameters.
- Authenticate requests.
- Execute tools.
- Return standardized responses.

Examples:

- Filesystem MCP
- GitHub MCP
- Atlassian MCP
- PostgreSQL MCP

---

# Layer 4 — MCP Capabilities

Every MCP Server exposes one or more capabilities.

These include:

- Tools
- Resources
- Prompts

These capabilities define what an AI client can do with the server.

---

# Layer 5 — External Services

The MCP Server communicates directly with external systems.

Examples:

- Jira
- GitHub
- Slack
- Local Files
- Databases
- REST APIs

The AI Client never communicates with these systems directly.

---

# Why This Architecture?

This layered design provides:

- Separation of responsibilities.
- Better security.
- Easier maintenance.
- Standardized communication.
- Scalability.

---

# Real-World Example

Suppose a user asks:

> Read my project README from GitHub.

The flow becomes:

```

User

↓

Claude Desktop

↓

GitHub MCP Server

↓

GitHub API

↓

GitHub MCP Server

↓

Claude Desktop

↓

User

```

Claude never communicates directly with GitHub.

---

# Key Takeaways

- MCP uses a layered architecture.
- AI Clients never directly access external services.
- MCP Servers act as secure intermediaries.
- Communication follows a predictable flow.

---

# Summary

The layered architecture is one of the most important design decisions in MCP. It separates AI reasoning from external system integration, making the ecosystem modular, secure, and easier to extend.

---

## Next Module

Module 02 - Client–Server Communication
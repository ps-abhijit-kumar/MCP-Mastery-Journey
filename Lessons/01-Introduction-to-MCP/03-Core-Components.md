# Module 03 - Core Components of MCP

---

# Learning Objective

After completing this module, you will understand the fundamental building blocks of the Model Context Protocol.

---

# MCP Architecture Overview

The Model Context Protocol is built around a small number of core components.

```
User

↓

AI Client

↓

MCP Server

↓

External System
```

Each component has a specific responsibility.

---

# 1. MCP Client

The MCP Client is the application that communicates with one or more MCP Servers.

Examples include:

- Claude Desktop
- AI IDEs
- Custom AI Applications

Responsibilities:

- Discover available tools
- Send requests
- Receive responses
- Display results to the user

---

# 2. MCP Server

An MCP Server connects the AI Client to an external system.

Examples include:

- Filesystem MCP
- GitHub MCP
- PostgreSQL MCP
- Atlassian MCP

Responsibilities:

- Receive requests
- Execute operations
- Return structured responses

---

# 3. Tools

Tools are executable capabilities exposed by an MCP Server.

Examples:

Filesystem MCP

- Read File
- Write File
- List Directory

GitHub MCP

- Create Issue
- Search Repository
- Read Pull Request

Atlassian MCP

- Search Issues
- Create Issue
- Update Ticket

Tools perform actions.

---

# 4. Resources

Resources provide information without necessarily performing actions.

Examples:

- Documentation
- Configuration Files
- Database Records
- Repository Metadata

Resources are primarily used for reading information.

---

# 5. Prompts

Prompts are reusable prompt templates exposed by an MCP Server.

Instead of rewriting instructions repeatedly, predefined prompts can be reused by AI clients.

---

# 6. Transport

Transport defines how the Client communicates with the Server.

Common transports include:

- Standard Input / Standard Output (stdio)
- HTTP
- WebSocket

The transport layer only moves data.

It does not perform business logic.

---

# Relationship Between Components

```
User

↓

AI Client

↓

MCP Server

├── Tools

├── Resources

└── Prompts

↓

External Service
```

---

# Key Takeaways

- Clients communicate with Servers.
- Servers expose Tools.
- Servers expose Resources.
- Servers expose Prompts.
- Transport carries communication.

---

# Summary

The MCP ecosystem is intentionally small and modular.

Every integration follows the same architecture, making it easier to learn, maintain, and extend.

---

## Next Module

Module 04 - Request Lifecycle
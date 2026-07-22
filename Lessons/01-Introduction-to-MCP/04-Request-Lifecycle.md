# Module 04 - MCP Request Lifecycle

---

# Learning Objective

After completing this module, you will understand how a request travels from a user to an external system through the Model Context Protocol.

---

# Complete Request Flow

```
User

↓

AI Client

↓

MCP Server

↓

External Service

↓

MCP Server

↓

AI Client

↓

User
```

Every request follows this lifecycle.

---

# Step 1 - User Request

The user asks the AI assistant to perform a task.

Example:

> Search all open Jira bugs assigned to me.

---

# Step 2 - AI Client

The AI Client determines:

- Which MCP Server is required.
- Which Tool should be executed.
- What parameters should be provided.

---

# Step 3 - MCP Server

The MCP Server receives the request.

It validates:

- Permissions
- Parameters
- Authentication
- Tool availability

The server then executes the requested operation.

---

# Step 4 - External Service

The external system performs the requested action.

Examples include:

- Jira
- GitHub
- PostgreSQL
- Local File System
- Slack

The service returns data to the MCP Server.

---

# Step 5 - Response Processing

The MCP Server converts the response into a standardized format understood by the AI Client.

---

# Step 6 - AI Response

The AI Client interprets the structured response and presents the result to the user.

---

# End-to-End Example

```
User

↓

Claude Desktop

↓

Atlassian MCP Server

↓

Jira Cloud

↓

Atlassian MCP Server

↓

Claude Desktop

↓

User
```

Notice that Claude never communicates directly with Jira.

All communication passes through the MCP Server.

---

# Why This Design?

This separation provides:

- Security
- Standardization
- Maintainability
- Scalability

AI Clients remain independent of service-specific APIs.

---

# Key Takeaways

- Every request follows a predictable lifecycle.
- MCP Servers handle communication with external systems.
- AI Clients communicate only through MCP.
- Responses are standardized before reaching the AI Client.

---

# Summary

The request lifecycle is the foundation of the Model Context Protocol.

Understanding this flow is essential before configuring or building MCP Servers.

---

## Next Module

Exercises
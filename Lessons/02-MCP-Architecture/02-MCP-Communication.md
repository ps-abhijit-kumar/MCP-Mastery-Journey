# Module 02 - MCP Client–Server Communication

---

# Learning Objective

After completing this module, you will understand how an AI client and an MCP server communicate from the moment the server starts until the final response is returned to the user.

---

# Why is Communication Important?

The Model Context Protocol is not just about connecting AI to external systems.

It defines **how two independent applications communicate using a common language.**

That common language is **JSON-RPC**.

---

# Communication Overview

The complete communication flow looks like this:

```
User

↓

Claude Desktop

↓

MCP Client

↓

JSON-RPC Messages

↓

MCP Server

↓

External Service

↓

MCP Server

↓

JSON-RPC Response

↓

Claude Desktop

↓

User
```

Every request follows this same lifecycle.

---

# Step 1 – Server Starts

When Claude Desktop starts, it launches every configured MCP Server.

Example:

```
Claude Desktop

↓

Start Filesystem MCP

↓

Start GitHub MCP

↓

Start Atlassian MCP
```

At this stage, Claude does not yet know what each server can do.

---

# Step 2 – Initialization

After starting, Claude Desktop sends an initialization request.

Purpose:

- Verify the server is running.
- Negotiate protocol compatibility.
- Exchange basic information.

If initialization fails, the server is not available for use.

---

# Step 3 – Capability Discovery

Next, Claude asks:

> "What can you do?"

The MCP Server responds with information about its available:

- Tools
- Resources
- Prompts

Claude stores this information internally.

---

# Step 4 – User Request

The user submits a request.

Example:

> Search all open Jira bugs.

Claude analyzes the request and determines:

- Which MCP Server should be used.
- Which Tool should be executed.
- Which parameters are required.

---

# Step 5 – Tool Execution

Claude sends a JSON-RPC request to the selected MCP Server.

Example:

```
Execute Tool

↓

search_issues

↓

status = Open

↓

project = MCP
```

The MCP Server validates the request before communicating with the external service.

---

# Step 6 – External Service

The MCP Server communicates with the external system.

Examples:

- Jira
- GitHub
- PostgreSQL
- Local Files

The external system returns data.

---

# Step 7 – Response

The MCP Server converts the result into a standardized JSON-RPC response.

Claude receives the response.

---

# Step 8 – User Response

Claude interprets the structured response and presents it in natural language.

The user never sees the JSON-RPC messages exchanged internally.

---

# Complete Communication Lifecycle

```
User

↓

Claude Desktop

↓

Initialize Server

↓

Discover Capabilities

↓

User Request

↓

Execute Tool

↓

External Service

↓

Tool Response

↓

Claude Desktop

↓

User
```

---

# Why is Discovery Important?

Claude Desktop does not have hardcoded knowledge of every MCP Server.

Instead, every server tells Claude:

- What tools it provides.
- What resources it exposes.
- Which prompts are available.

This makes MCP highly extensible.

---

# Key Takeaways

- Claude starts MCP Servers.
- Claude initializes each server.
- Claude discovers capabilities.
- Claude executes tools using JSON-RPC.
- MCP Servers communicate with external systems.
- Responses return through the same communication path.

---

# Summary

MCP communication is a structured conversation between an AI client and an MCP server. By using initialization, capability discovery, standardized requests, and standardized responses, the protocol allows AI applications to interact with many different services in a consistent way.

---

## Next Module

Module 03 - JSON-RPC
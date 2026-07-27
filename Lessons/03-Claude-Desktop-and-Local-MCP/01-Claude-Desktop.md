# Module 01 – Claude Desktop

---

# Objective

Understand the role of Claude Desktop in the Model Context Protocol (MCP) ecosystem and why it is considered an MCP Client.

---

# What is Claude Desktop?

Claude Desktop is an AI application developed by Anthropic.

Besides providing conversational AI, Claude Desktop also acts as an MCP Client capable of communicating with external MCP Servers.

Instead of relying only on the model's internal knowledge, Claude can access tools, external data sources, databases, APIs, and local resources through MCP.

---

# Claude Desktop as an MCP Client

The MCP Client is responsible for:

- Discovering available MCP servers
- Connecting to MCP servers
- Listing available tools
- Calling tools when required
- Displaying results to the user
- Managing permissions
- Protecting the local machine

Claude Desktop never performs filesystem operations directly.

Instead it delegates those operations to MCP servers.

---

# Architecture

User
│
▼
Claude Desktop (MCP Client)
│
▼
Filesystem Extension
│
▼
Filesystem MCP Server
│
▼
Windows File System

---

# Key Responsibilities

Claude Desktop:

- Sends JSON-RPC requests
- Receives JSON-RPC responses
- Requests permission before dangerous operations
- Manages installed extensions
- Displays tool results naturally

---

# Practical Lab

Completed:

- Installed Claude Desktop
- Verified Node.js detection
- Located configuration directory
- Located log files
- Explored Extensions page

---

# Verification

Successfully confirmed:

- Claude Desktop starts normally.
- Extensions page is available.
- Filesystem Extension is installed.
- Node.js is detected.
- Python is detected.

---

# Interview Questions

### What is Claude Desktop?

Claude Desktop is an MCP Client capable of communicating with MCP Servers using the Model Context Protocol.

---

### Is Claude Desktop itself an MCP Server?

No.

Claude Desktop is the MCP Client.

Extensions internally launch or connect to MCP Servers.

---

### Why use Claude Desktop instead of directly calling an MCP server?

Claude Desktop provides:

- AI reasoning
- Tool orchestration
- Permission handling
- Secure communication
- User-friendly interface

---

# Common Mistakes

- Assuming Claude directly accesses files.
- Thinking MCP Servers contain AI models.
- Editing configuration files without understanding the architecture.

---

# Summary

Claude Desktop is the application that connects users with MCP Servers.

It provides the intelligence, while MCP Servers provide capabilities.
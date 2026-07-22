# Module 01 — What is Model Context Protocol (MCP)?

---

# Learning Objective

After completing this module, you will be able to answer:

- What is MCP?
- Why was MCP created?
- What problem does it solve?
- Why is it becoming an industry standard?

---

# What is MCP?

**Model Context Protocol (MCP)** is an open standard that allows AI applications to securely communicate with external tools, applications, databases, APIs, and services using one common protocol.

Instead of every AI application building a separate integration for every external service, MCP provides one standardized way for them to communicate.

Think of MCP as a universal language between AI and external systems.

---

# The Problem Before MCP

Imagine an AI assistant that needs access to:

- Jira
- GitHub
- Slack
- Google Drive
- PostgreSQL
- Local Files

Without MCP, developers would have to build a completely different integration for every service.

```
AI
│
├── Jira Integration
├── GitHub Integration
├── Slack Integration
├── Google Drive Integration
├── PostgreSQL Integration
└── Local File Integration
```

Every integration has:

- Different APIs
- Different authentication
- Different documentation
- Different error handling
- Different maintenance

This quickly becomes difficult to build and maintain.

---

# The Solution

MCP introduces a common protocol.

Instead of learning how every application works, an AI application only needs to understand MCP.

```
AI Application
        │
        ▼
Model Context Protocol (MCP)
        │
        ├── Jira
        ├── GitHub
        ├── Slack
        ├── Database
        ├── Filesystem
        └── Hundreds of other services
```

Now every integration follows the same communication model.

---

# Real World Analogy

Think about USB-C.

Years ago every device had its own charging cable.

- Nokia
- Samsung
- Sony
- Motorola

Every company used something different.

USB-C solved this problem by introducing one common connector.

MCP does the same thing for AI.

Instead of every AI application learning hundreds of APIs, it learns one protocol.

---

# Simple Definition

> Model Context Protocol (MCP) is a standard communication protocol that enables AI models to securely interact with external systems through a consistent interface.

---

# Why is MCP Important?

Because AI is becoming more useful when it can interact with real-world systems.

Examples include:

- Reading Jira tickets
- Searching GitHub repositories
- Reading local files
- Accessing databases
- Sending Slack messages
- Creating calendar events

Without MCP, every one of these requires a custom integration.

With MCP, they all follow the same protocol.

---

# Key Takeaways

- MCP is an open standard.
- MCP is not an AI model.
- MCP is not Claude.
- MCP is not ChatGPT.
- MCP is the communication layer between AI and external systems.

---

# Summary

Model Context Protocol solves one of the biggest challenges in modern AI development:

**Standardized communication between AI applications and external services.**

Instead of creating hundreds of different integrations, developers build or use MCP-compatible servers, allowing AI systems to interact with many services using one common protocol.

---

## Next Module

Module 02 — Why MCP?
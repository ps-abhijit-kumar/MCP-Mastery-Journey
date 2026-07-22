# Module 03 - JSON-RPC

---

# Learning Objective

After completing this module, you will understand why MCP uses JSON-RPC, how requests are structured, and how clients and servers exchange messages.

---

# What is JSON-RPC?

JSON-RPC is a lightweight remote procedure call protocol that allows one application to execute functions on another application using JSON messages.

Think of it as a standardized way for two programs to communicate.

---

# Why Does MCP Use JSON-RPC?

MCP needs a communication protocol that is:

- Simple
- Lightweight
- Language independent
- Easy to parse
- Easy to debug

JSON-RPC satisfies all of these requirements.

---

# JSON-RPC Request Structure

A request contains:

- JSON-RPC version
- Request ID
- Method
- Parameters

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {}
}
```

---

# JSON-RPC Response Structure

A successful response contains:

- JSON-RPC version
- Request ID
- Result

Example:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": []
  }
}
```

---

# Error Response

If something goes wrong:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

---

# Why IDs Matter

The request ID allows the client to match each response with the correct request.

This is especially important when multiple requests are processed simultaneously.

---

# Common MCP Methods

Examples include:

- initialize
- tools/list
- tools/call
- resources/list
- prompts/list

Each method performs a specific protocol operation.

---

# Communication Example

```
Claude Desktop

↓

tools/list

↓

Filesystem MCP

↓

Available Tools

↓

Claude Desktop
```

---

# Key Takeaways

- MCP communicates using JSON-RPC.
- Every request has an ID.
- Every response matches the request ID.
- Errors are standardized.
- JSON-RPC is lightweight and language independent.

---

# Summary

JSON-RPC is the communication language used by MCP. It provides a consistent and structured way for AI clients and MCP servers to exchange requests and responses.

---

## Next Module

Module 04 - Transport Layer
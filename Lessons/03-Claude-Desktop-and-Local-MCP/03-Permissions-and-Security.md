# Module 03 – Permissions and Security

---

# Objective

Understand how Claude Desktop protects the user's system when interacting with MCP tools.

---

# Why Permissions Exist

MCP Servers can perform real actions such as:

- Reading files
- Writing files
- Renaming files
- Calling APIs
- Executing operations

Without permissions, an AI could perform unintended actions.

Claude Desktop prevents this through an approval workflow.

---

# Permission Modes

Typical permission modes include:

- Ask Every Time
- Ask Once
- Always Allow (for the configured resource)

Choose the least permissive option that supports your workflow.

---

# Security Boundary

Current Allowed Directory:
C:\MCP-Practice

Everything outside this directory remains inaccessible to the Filesystem Extension.

---

# Best Practices

- Never expose your entire drive unless absolutely necessary.
- Create dedicated practice folders.
- Restrict production data.
- Review requested operations before approving them.

---

# Practical Lab

Observed:

- Claude requested approval before tool execution.
- Permission was granted.
- Tool completed successfully.

---

# Interview Questions

### Why does Claude ask for permission?

Because MCP tools can perform real-world actions, and user approval helps prevent unintended operations.

---

### What principle is followed?

Principle of Least Privilege.

---

# Summary

Permissions are a core security feature of MCP, ensuring that powerful tools are used only with appropriate user authorization.
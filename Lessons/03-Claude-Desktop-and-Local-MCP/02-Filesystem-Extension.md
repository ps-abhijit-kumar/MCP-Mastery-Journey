# Module 02 – Filesystem Extension

---

# Objective

Understand how the Filesystem Extension exposes local file operations to Claude Desktop using MCP.

---

# What is the Filesystem Extension?

The Filesystem Extension is a packaged MCP integration that launches the official Filesystem MCP Server.

It provides secure access to selected directories on the local machine.

---

# Available Tools

The extension exposes tools such as:

- List Directory
- Directory Tree
- Read File
- Read Multiple Files
- Search Files
- Get File Information
- Write File
- Edit File
- Create Directory
- Move File

---

# Allowed Directories

The Filesystem Extension does not automatically access the entire computer.

Instead, access is limited to explicitly configured directories.

Example:
Allowed Directories

C:\MCP-Practice

Claude cannot access folders outside this list.

---

# Practical Lab

Completed:

- Installed Filesystem Extension
- Configured Allowed Directory
- Enabled Extension
- Verified tools loaded

---

# Verification

Claude successfully:

- Listed allowed directories
- Listed files
- Created hello.txt
- Used the Filesystem integration

---

# Interview Questions

### Why are Allowed Directories required?

They enforce the principle of least privilege by limiting the server's access to only approved locations.

---

### Can Claude read C:\Users automatically?

No.

Only directories explicitly configured in Allowed Directories are accessible.

---

# Common Mistakes

- Granting access to C:\
- Assuming the extension can bypass Windows permissions.
- Believing the extension replaces Claude.

---

# Summary

The Filesystem Extension securely exposes local filesystem operations through MCP while restricting access to configured directories.
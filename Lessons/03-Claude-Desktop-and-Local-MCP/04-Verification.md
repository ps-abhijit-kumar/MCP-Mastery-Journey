# Module 04 – Verification

---

# Objective

Verify that the Filesystem Extension is functioning correctly.

---

# Verification Steps Performed

## Test 1

Prompt:
List the allowed directories available through the Filesystem extension.

Result:

Success.

---

## Test 2

Prompt:
List the files inside C:\MCP-Practice

Result:

Directory listed successfully.

---

## Test 3

Prompt:
Create hello.txt inside C:\MCP-Practice

Result:

Success.

---

# Expected Tool Flow
User
│
▼
Claude
│
▼
Filesystem Tool
│
▼
Filesystem MCP Server
│
▼
Windows File System
│
▼
Result

---

# What Was Verified

- Extension loaded successfully.
- MCP tools were available.
- Permission workflow functioned correctly.
- Filesystem operations completed successfully.

---

# Troubleshooting Checklist

If a tool fails:

- Check the extension is enabled.
- Verify the allowed directory.
- Restart Claude Desktop.
- Inspect the logs.
- Confirm Node.js is available.

---

# Summary

Successful verification confirms that the MCP Client, Extension, Server, and operating system are communicating correctly.
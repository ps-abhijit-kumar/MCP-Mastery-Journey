# Module 05 - Glossary

---

# Purpose

This glossary contains the important terminology introduced during Sprint 02.

These concepts form the architectural foundation for all future MCP implementation work.

---

# Architecture

The overall design and organization of the Model Context Protocol ecosystem.

---

# AI Client

An application that communicates with one or more MCP Servers.

Example:

- Claude Desktop

---

# Capability Discovery

The process where an AI Client asks an MCP Server which Tools, Resources, and Prompts it provides.

---

# External Service

A third-party application or system connected through an MCP Server.

Examples:

- GitHub
- Jira
- Slack
- PostgreSQL
- Filesystem

---

# HTTP

A request-response communication protocol commonly used for remote services.

---

# JSON

JavaScript Object Notation.

A lightweight format used to exchange structured data.

---

# JSON-RPC

A lightweight Remote Procedure Call protocol based on JSON.

MCP uses JSON-RPC as its communication protocol.

---

# MCP Client

The application that communicates with MCP Servers.

Responsibilities:

- Discover servers
- Execute tools
- Receive responses

---

# MCP Server

A server that exposes capabilities to AI Clients.

Capabilities include:

- Tools
- Resources
- Prompts

---

# Prompt

A reusable prompt template that an MCP Server makes available to AI Clients.

---

# Request Lifecycle

The complete flow of a request from the user through the AI Client, MCP Server, external service, and back.

---

# Resource

Information exposed by an MCP Server.

Examples:

- Files
- Configuration
- Documentation

---

# Standard Input / Standard Output (stdio)

A local communication mechanism used by Claude Desktop to exchange JSON-RPC messages with MCP Servers.

---

# Tool

An executable operation provided by an MCP Server.

Examples:

- Read File
- Search GitHub
- Create Jira Issue

---

# Transport Layer

The communication channel used to exchange JSON-RPC messages between an MCP Client and an MCP Server.

---

# WebSocket

A persistent, bidirectional communication protocol suitable for real-time systems.

---

# Sprint 02 Summary

After completing Sprint 02, you should be able to explain:

- The layered MCP architecture.
- Client–Server communication.
- JSON-RPC messaging.
- Transport mechanisms.
- Why Claude Desktop uses stdio.

These concepts prepare you for configuring and using real MCP Servers in the next sprint.
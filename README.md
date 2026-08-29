# 💰 Expense Tracker Remote MCP Server

A simple **Model Context Protocol (MCP) server** built with **Python and FastMCP** that provides tools for managing and analyzing personal expenses through an SQLite database.

The server supports adding expenses, retrieving expenses within a date range, summarizing expenses by category, and accessing available expense categories as an MCP resource.

---

## 🚀 Features

- ➕ Add new expense records
- 📋 List expenses within a specific date range
- 📊 Summarize expenses by category
- 🗂️ Expose expense categories through an MCP resource
- 💾 Persistent storage using SQLite
- 🌐 Runs as a remote/HTTP MCP server
- 🔌 Compatible with MCP clients and MCP Inspector
- ⚡ Built with FastMCP

---

## 🛠️ Tech Stack

- **Python**
- **FastMCP**
- **Model Context Protocol (MCP)**
- **SQLite**
- **uv** – Python package/project manager
- **JSON**

---

## 📁 Project Structure

```text
Expense_Tracker_Remote_MCP_Server/
│
├── src/
│   └── test_remote_mcp_server/
│       └── __init__.py
│
├── categories.json
├── expenses.db
├── main.py
├── pyproject.toml
├── uv.lock
├── .gitignore
└── README.md
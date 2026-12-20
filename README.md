# Expense Tracker Remote MCP Server

A lightweight remote [FastMCP](https://github.com/jlowin/fastmcp) server for tracking personal expenses in SQLite (async via `aiosqlite`).

## Features

- **Add expenses** with date, amount, category, optional subcategory, and notes
- **List expenses** within an inclusive date range (newest first)
- **Summarize expenses** by category with totals and entry counts
- **Expense categories resource** served directly from `categories.json`

## Project Structure

```text
.
├── main.py            # FastMCP server, tools, resource, and DB init
├── categories.json    # Expense categories and subcategories
├── pyproject.toml     # Project metadata and dependencies
└── README.md

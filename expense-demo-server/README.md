# Expense Demo Server

A small Python server for experimenting with expense records and category-based organization. The source and dependency metadata are included here; local databases and virtual environments are intentionally excluded.

## Run locally

1. Install Python and `uv`.
2. Clone this repository and open `expense-demo-server/`.
3. Install dependencies with `uv sync`.
4. Start the server with `uv run python main.py`.

The demo creates or uses local data files as configured by the application. Do not commit personal expense records, credentials, or generated database files.

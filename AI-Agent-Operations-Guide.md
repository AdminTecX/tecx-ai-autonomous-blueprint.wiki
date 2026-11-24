# Operating TecX AI with Autonomous AI Coders

This repository includes native instruction files (`AGENTS.md` and `.cursorrules`) recognized by **Cursor**, **Claude Code**, **OpenAI Codex**, and **Windsurf**.

## Standard Prompt for Adding a New Product
Open the repository in your AI IDE and run:
> *"Read `AGENTS.md` and `ARCHITECTURE.md`. Create a new MCP server in `mcp-servers/`, add its product card and dual Razorpay/Polar buttons to `storefront/index.html`, add its pack ID to `storefront/download.html` and `storefront/llms.txt`, update `.env.example` and `scripts/sync-env.js`, and run `npm run verify:all`."*

## Built-In Workspace Commands

| Command | Action |
| :--- | :--- |
| `npm run bootstrap` | Creates missing directories (`storefront/`, `mcp-servers/`, `.github/workflows/`) and enforces `.gitignore`. |
| `npm run sync` | Reads `.env` and injects live payment URLs, Google Drive ZIP links, and support info across all storefront files. |
| `npm run verify:all` | Validates workspace structure, JSON syntax, and module integrity before pushing to GitHub. |

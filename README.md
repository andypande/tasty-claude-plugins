# Tasty Claude Plugins

A marketplace of Claude AI plugins designed to accelerate developer workflows at Tastytrade.

## Overview

This repository serves as a centralized hub for Claude plugins that can be utilized by all developers across Tastytrade. Each plugin contains reusable commands, prompts, and configurations that integrate with Claude to streamline common development tasks.

## Available Plugins

| Plugin | Description |
|--------|-------------|
| **[browser-debug](./plugins/browser-debug)** | Automated browser debugging — login, navigate, capture screenshots, collect console errors, detect network failures, and generate a markdown report |
| **[release-manager](./plugins/release-manager)** | Simplifies release management for the web monorepo — automates ticket extraction, release summary generation, and more |

## Getting Started

### Prerequisites

- [Cursor IDE](https://cursor.sh/) or Claude Code with plugin support
- MCP (Model Context Protocol) support enabled

### Using a Plugin

1. Clone this repository to your local machine:
   ```bash
   git clone git@github.com:tastytrade/tasty-claude-plugins.git
   ```

2. Navigate to the plugin you want to use (e.g., `plugins/release-manager`)

3. Follow the plugin-specific setup instructions in its directory

4. Import the plugin into your Claude-enabled IDE or reference its commands directly

## Plugin Structure

Each plugin follows a consistent structure:

```
plugins/
└── plugin-name/
    ├── .claude-plugin/
    │   └── plugin.json      # Plugin metadata and configuration
    ├── .mcp.json            # MCP server configurations (if needed)
    ├── commands/
    │   └── *.md             # Individual command definitions
    ├── agents/
    │   └── *.md             # Autonomous agent definitions
    └── hooks/
        └── *.md             # Lifecycle hook definitions
```

### Key Files & Directories

- **`plugin.json`** — Defines plugin name, version, author, and available commands
- **`.mcp.json`** — Configures external MCP servers the plugin depends on (e.g., Atlassian)
- **`commands/*.md`** — Markdown files containing command definitions with instructions for Claude
- **`agents/`** — Directory for autonomous agent definitions that can perform multi-step tasks independently
- **`hooks/`** — Directory for lifecycle hooks that trigger automatically on specific events (e.g., pre-commit, post-push)

## Contributing

We encourage all Tastytrade developers to contribute plugins that can benefit the team!

### Adding a New Plugin

1. Create a new directory under `plugins/` with your plugin name
2. Add the required configuration files:
   ```
   plugins/your-plugin-name/
   ├── .claude-plugin/
   │   └── plugin.json
   ├── .mcp.json (optional)
   ├── commands/
   │   └── your-command.md
   ├── agents/ (optional)
   │   └── your-agent.md
   └── hooks/ (optional)
       └── your-hook.md
   ```

3. Update the marketplace registry in `.claude-plugin/marketplace.json`:
   ```json
   {
     "plugins": [
       {
         "name": "your-plugin-name",
         "source": "./plugins/your-plugin-name",
         "description": "Brief description of what your plugin does"
       }
     ]
   }
   ```

4. Submit a pull request with your changes

### Writing Commands

Commands are written in Markdown and should include:

- **Objective** — Clear description of what the command accomplishes
- **Critical Rules** — Constraints and guidelines Claude must follow
- **Step-by-Step Process** — Detailed instructions for execution
- **Output Format** — Expected format of the command's output

See existing commands in `plugins/release-manager/commands/` for reference.

## Support

For questions or issues related to these plugins, reach out via Slack or open an issue in this repository.

---

*Maintained by the Tastytrade Engineering Team*


# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Repository Overview

This repository provides curated, ready-to-use JSON configurations for Model Context Protocol (MCP) servers. The focus is on tools that require minimal setup - either no credentials at all, or only local system dependencies (no external API keys).

## Repository Structure

```
├── README.md                          # User documentation and tool descriptions
├── mcp-config-no-credentials.json     # Zero-setup MCP server configurations
├── mcp-config.json                    # Extended configurations (may require local setup)
└── LICENSE                            # MIT License
```

## Configuration Files

### mcp-config-no-credentials.json
- **Purpose**: Contains only MCP servers that require absolutely zero setup
- **Target Users**: Users who want immediate functionality without any configuration
- **Tools Included**: filesystem, puppeteer, memory, sqlite, time, git, fetch, shell, everything (Windows)

### mcp-config.json  
- **Purpose**: Comprehensive list including tools that may require local setup but no external credentials
- **Additional Tools**: brave-search (requires API key), postgres (requires local database), sentry, everart
- **Target Users**: Users willing to do minimal local setup for extended functionality

## Common Development Tasks

### JSON Validation
```bash
# Validate JSON syntax
jq empty mcp-config-no-credentials.json
jq empty mcp-config.json

# Pretty-print and validate structure
jq . mcp-config-no-credentials.json
jq . mcp-config.json
```

### Testing MCP Server Configurations
```bash
# Test if an MCP server can be reached (example with memory server)
npx -y @modelcontextprotocol/server-memory --help

# Check if required dependencies exist
which git  # For git server
which node # For all npx-based servers
```

### Adding New MCP Server Configurations

When adding a new MCP server, use this template structure:

```json
"server-name": {
  "command": "npx",
  "args": [
    "-y",
    "@modelcontextprotocol/server-package-name",
    "additional-args-if-needed"
  ],
  "env": {
    "REQUIRED_ENV_VAR": "placeholder-value"
  },
  "description": "Brief description of server functionality and requirements"
}
```

**Decision Criteria for File Placement:**
- **mcp-config-no-credentials.json**: No API keys, no external services, works immediately
- **mcp-config.json**: May require local setup (databases, API keys, system dependencies)

## Architecture Notes

### MCP Server Structure
Each server configuration follows the MCP client standard:
- `command`: Always "npx" for Node.js packages  
- `args`: Package name with `-y` flag for auto-install, plus any required arguments
- `env`: Environment variables (only include if actually required)
- `description`: User-facing description including setup requirements

### Path Placeholders
- Replace `YOUR_USERNAME` with actual username paths
- Replace `YOUR_DATABASE`, `YOUR_TOKEN`, etc. with actual values
- Keep placeholders obvious and descriptive for users

### Platform-Specific Considerations
- Mark Windows-only tools clearly (e.g., "everything" server)
- Ensure filesystem paths use forward slashes for cross-platform compatibility
- Test configurations on multiple platforms when possible

## Validation Workflow

Before committing changes:

1. **JSON Syntax**: `jq empty *.json`
2. **Functional Test**: Try running at least one server from each config file
3. **Documentation**: Update README.md if adding new tools
4. **Placeholder Check**: Ensure all placeholder values are clearly marked

## Contributing Guidelines

### Commit Message Format
```
feat: add [server-name] MCP server configuration
fix: correct [server-name] configuration issue  
docs: update [file] documentation
```

### Pull Request Requirements
- Test the configuration locally
- Include server description and setup requirements
- Verify it fits the target file's criteria (credentials vs no-credentials)
- Update README.md with tool description if adding new servers

### Code Style
- Use 2-space indentation for JSON
- Sort server entries alphabetically within each file
- Include clear, concise descriptions
- Follow existing patterns for env variable naming

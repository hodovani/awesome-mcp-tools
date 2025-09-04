# Awesome MCP Tools Configuration

Ready-to-use JSON configurations for Model Context Protocol (MCP) servers that don't require credentials or API keys.

## 📁 Configuration Files

- **`mcp-config-no-credentials.json`** - Only tools that require zero setup (recommended)
- **`mcp-config.json`** - Complete list including tools that may require local setup but no external credentials

## 🚀 Quick Setup

### For Claude Desktop (macOS)

1. Copy your preferred configuration file
2. Replace `YOUR_USERNAME` with your actual username
3. Add the configuration to Claude Desktop settings:

```bash
# Navigate to Claude config directory
cd ~/Library/Application\ Support/Claude/

# Edit the configuration file
nano claude_desktop_config.json
```

4. Merge the `mcpServers` section from this repository into your existing configuration

### For Other MCP Clients

Copy the relevant configuration and adapt it according to your MCP client's configuration format.

## 🔧 Tool Descriptions

### Filesystem
- **Package**: `@modelcontextprotocol/server-filesystem`
- **Purpose**: Read, write, create, delete files and directories
- **Setup**: Replace `/Users/YOUR_USERNAME` with your actual path

### Puppeteer
- **Package**: `@modelcontextprotocol/server-puppeteer`
- **Purpose**: Browser automation and web scraping
- **Setup**: None required, installs Chromium automatically

### Memory
- **Package**: `@modelcontextprotocol/server-memory`
- **Purpose**: Persistent memory and knowledge graph storage
- **Setup**: None required, creates local storage

### SQLite
- **Package**: `@modelcontextprotocol/server-sqlite`
- **Purpose**: Local database operations
- **Setup**: None required, creates database file if it doesn't exist

### Time
- **Package**: `@modelcontextprotocol/server-time`
- **Purpose**: Current time and timezone operations
- **Setup**: None required

### Git
- **Package**: `@modelcontextprotocol/server-git`
- **Purpose**: Local git operations (status, log, diff, commit)
- **Setup**: Requires git to be installed on your system

### Fetch
- **Package**: `@modelcontextprotocol/server-fetch`
- **Purpose**: Fetch web content and convert to text/markdown
- **Setup**: None required

### Shell
- **Package**: `@modelcontextprotocol/server-shell`
- **Purpose**: Execute shell commands safely
- **Setup**: None required

### Everything (Windows Only)
- **Package**: `@modelcontextprotocol/server-everything`
- **Purpose**: Fast file search using Everything search engine
- **Setup**: Requires Everything to be installed on Windows

### Sequential Thinking
- **Package**: `@modelcontextprotocol/server-sequential-thinking`
- **Purpose**: Structured thinking and problem-solving with step-by-step reasoning
- **Setup**: None required

### Enhanced Git
- **Package**: `@cyanheads/git-mcp-server`
- **Purpose**: Advanced Git operations including worktree, cherry-pick, rebase, and comprehensive repository management
- **Setup**: Requires Git to be installed

### Perplexity Search
- **Package**: `server-perplexity-ask`
- **Purpose**: Search and ask questions using Perplexity AI
- **Setup**: Requires Perplexity API key

## 🔄 Usage

After adding these configurations to your MCP client, you can use natural language to interact with these tools:

- "List files in my home directory"
- "Take a screenshot of example.com"
- "What time is it in Tokyo?"
- "Search my files for 'project'"
- "Run `ls -la` command"
- "Create a new SQLite database"

## ⚠️ Important Notes

1. **Security**: These tools have access to your local system. Only use with trusted MCP clients.
2. **Node.js Required**: Most tools use `npx` and require Node.js to be installed.
3. **Platform Specific**: Some tools (like Everything) are platform-specific.
4. **Local Only**: These configurations prioritize local tools that don't require external APIs.

## 🤝 Contributing

Found a credential-free MCP tool that should be included? Please submit a PR with:

1. The tool configuration
2. A brief description
3. Setup requirements (if any)
4. Verification that it works without credentials

## 📝 License

MIT License - feel free to use and modify these configurations.

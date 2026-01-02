# AGP Marketplace

Custom plugins marketplace for AGP's Claude Code extensions.

## Available Plugins

### openai-agents-sdk
A comprehensive plugin for creating AI agents using the OpenAI Agents SDK for TypeScript.

**Features:**
- Natural language project creation
- Automatic tool generation
- Multi-agent orchestration with handoffs
- MCP (Model Context Protocol) integration
- Guardrails and human-in-the-loop patterns
- Built-in tools (web search, file search, browser automation)
- Complete examples and templates

**Repository:** https://github.com/adrianpuiu/openai-agents-sdk

## Installation

### Option 1: Install the Marketplace (Recommended)

1. **Clone the marketplace:**
   ```bash
   cd ~/.claude/plugins/marketplaces
   git clone https://github.com/adrianpuiu/agp-marketplace.git
   ```

2. **Enable the marketplace in Claude Code:**
   - Open Claude Code settings
   - Add `agp-marketplace` to your enabled marketplaces

3. **Install plugins from the marketplace:**
   - Use the `/openai-agent-create` command
   - All plugins from this marketplace will be available

### Option 2: Install Plugin Directly

If you only want to install a specific plugin without the marketplace:

1. **Clone the plugin repository:**
   ```bash
   cd ~/.claude/plugins
   git clone https://github.com/adrianpuiu/openai-agents-sdk.git
   ```

2. **Enable the plugin in Claude Code settings**

## Usage

### Creating an OpenAI Agent

After installing the openai-agents-sdk plugin:

```bash
# Create a new agent project
/openai-agent-create "I need a customer support agent that can look up orders and process returns"

# Interactive mode
/openai-agent-create
```

The plugin will:
1. Ask clarifying questions if needed
2. Generate a complete project structure
3. Create agent code with tools
4. Set up multi-agent handoffs if needed
5. Run verification to ensure everything compiles

### Available Commands

- `/openai-agent-create` [description] - Create a new OpenAI agent project

### Available Skills

- **openai-sdk-patterns** - Core SDK patterns, tool definitions, agent configuration
- **agent-orchestration** - Handoffs, multi-agent coordination, triage patterns

## Project Structure

```
agp-marketplace/
├── marketplace.json          # Marketplace configuration
├── README.md                 # This file
└── plugins/
    └── openai-agents-sdk/    # OpenAI Agents SDK plugin
        ├── .claude-plugin/   # Plugin metadata
        ├── commands/         # Slash commands
        ├── skills/           # Help skills
        ├── agents/           # Verification agents
        ├── examples/         # Example patterns
        └── README.md         # Plugin documentation
```

## Examples

The openai-agents-sdk plugin includes comprehensive examples:

**Core Patterns:**
- Single agent with tools
- Multi-agent with handoffs
- Advanced patterns (memory, streaming)
- Triage patterns
- MCP integration

**Advanced Patterns:**
- Human-in-the-loop approval workflows
- Guardrails (input/output validation)
- Parallelization
- Structured outputs
- Built-in tools (web search, file search, browser automation)

## Contributing

This marketplace is maintained by AGP. For issues or contributions:

1. Check the individual plugin repository
2. Open an issue on the plugin's GitHub repository
3. Submit pull requests to the plugin repository

## License

MIT License - See individual plugin repositories for specific licensing information.

## Author

**AGP** - agp@adrianpuiu.com

## Links

- **Marketplace Repository:** https://github.com/adrianpuiu/agp-marketplace
- **OpenAI Agents SDK Plugin:** https://github.com/adrianpuiu/openai-agents-sdk
- **Official OpenAI Agents SDK (JS):** https://github.com/openai/openai-agents-js
- **Official OpenAI Agents SDK (Python):** https://github.com/openai/openai-agents-python

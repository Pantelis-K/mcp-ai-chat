# MCP Chat: Interactive AI CLI with Model Context Protocol

A command-line application demonstrating **Model Context Protocol (MCP)** integration with Claude AI. This project showcases a full-stack MCP implementation with a client-server architecture, enabling interactive AI conversations with extensible tool support.

## What This Demonstrates

This project is an exploration of the **Model Context Protocol**, a new standard for AI tool integration. It demonstrates:

- **MCP Server Implementation** (`mcp_server.py`): Custom MCP server exposing document retrieval and command tools
- **MCP Client Integration** (`mcp_client.py`): Client-side integration with the Anthropic SDK for tool execution
- **Interactive CLI**: Real-time chat interface with document references and command execution
- **Tool Extensibility**: Easy addition of new tools and resources via MCP architecture
- **Multi-module Architecture**: Clean separation of concerns across chat logic, CLI, and AI integration

## Features

- **Interactive Chat**: Real-time conversation with Claude AI
- **Document Integration**: Reference documents with `@document_id` syntax
- **Tool Execution**: Run commands defined in the MCP server using `/command` syntax
- **Extensible Architecture**: Add custom tools and resources through the MCP server
- **Modular Design**: Clean separation between CLI, chat logic, and AI integration

## Project Structure

```
mcp-ai-chat/
├── core/
│   ├── chat.py           # Core chat orchestration logic
│   ├── claude.py         # Anthropic Claude API integration
│   ├── cli.py            # CLI interface and prompts
│   ├── cli_chat.py       # Chat UI and user interaction
│   ├── tools.py          # Tool definitions and utilities
│   └── __init__.py
├── main.py              # Application entry point
├── mcp_server.py        # MCP server with tools and resources
├── mcp_client.py        # MCP client for communicating with server
├── pyproject.toml       # Project configuration and dependencies
└── README.md            # This file
```

## Quick Start

### Prerequisites

- Python 3.10+
- [Anthropic API Key](https://console.anthropic.com)
- `uv` package manager (recommended) or `pip`

### Installation

#### Option 1: Using uv (Recommended)

```bash
# Clone the repository
git clone <repository-url>
cd mcp-ai-chat

# Create virtual environment
uv venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
uv pip install -e .
```

#### Option 2: Using pip

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -e .
```

### Configuration

1. Create a `.env` file in the project root:

```env
ANTHROPIC_API_KEY=your_api_key_here
```

2. (Optional) Add documents to the MCP server by editing the `docs` dictionary in `mcp_server.py`

### Running the Application

```bash
# Using uv
uv run main.py

# Using Python directly
python main.py
```

## Usage Examples

### Basic Chat
```
> What is the Model Context Protocol?
```

### Document Reference
```
> Summarize @document_name.md
```

### Command Execution
```
> /summarize document_name.md
```

## Technical Highlights

### MCP Server (`mcp_server.py`)
- Exposes document resources
- Implements custom tools for document handling
- Handles tool execution and resource retrieval

### MCP Client (`mcp_client.py`)
- Communicates with the MCP server
- Processes tool calls from Claude
- Returns tool results for continued conversation

### Chat Flow (`core/chat.py`)
- Orchestrates conversation between user and Claude
- Manages MCP tool integration
- Handles multi-turn interactions with context

## Customization

### Adding New Tools

Edit `mcp_server.py` to add new tools:

```python
server.call_tool("tool_name", {"param": "value"})
```

### Adding Documents

Update the `docs` dictionary in `mcp_server.py` to include new documents for retrieval.

## Learning Resources

- [Model Context Protocol Documentation](https://modelcontextprotocol.io/)
- [Anthropic Claude API Guide](https://docs.anthropic.com/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)

## License

This project is provided as-is for educational and portfolio purposes.

## About

This is a personal exploration project built to understand and demonstrate the Model Context Protocol in action. It serves as a learning resource and portfolio piece for software engineering interviews.


### Implementing MCP Features

To fully implement the MCP features:

1. Complete the TODOs in `mcp_server.py`
2. Implement the missing functionality in `mcp_client.py`

### Linting and Typing Check

There are no lint or type checks implemented.

## Course Attribution

This project is based on the **Anthropic Academy Course: "Introduction to MCP"**, which provides comprehensive training on the Model Context Protocol and its integration with Claude AI.

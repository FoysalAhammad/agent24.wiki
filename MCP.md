# MCP Integration

Model Context Protocol (MCP) servers extend the agent with external tools.

## Tool naming

MCP tools are prefixed: `mcp_{serverName}_{toolName}`

Example: `mcp_github_create_issue`, `mcp_slack_send_message`

## How it works

- A connected server's **instructions** are added to the system prompt.
- Its **tool definitions** are sent with every API call.
- The agent calls an MCP tool like any built-in tool; the MCP manager executes it.

## Connecting

Configure servers in the MCP config file (`~/.config/agent24/`), then restart the session. Connected servers show up in the system prompt automatically.

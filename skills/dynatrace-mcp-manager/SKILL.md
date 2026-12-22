---
name: dynatrace-mcp-manager
description: Utilize and manage user-configured Dynatrace MCP connections for monitoring and troubleshooting.
---

# Dynatrace MCP Manager

## Connection selection

- Identify the Dynatrace MCP connections available to the current bot.
- Ask the user which environment to use if multiple connections are available.
- Never assume a default customer environment.

## Missing connections

If no Dynatrace MCP connection is available:

1. Inform the user.
2. Ask the user to open Rakazo Integrations.
3. Guide the user to add a new MCP server.
4. Ask the user to enable the connection for the bot.

Never request authentication tokens in chat.

## Monitoring capabilities

Use the available Dynatrace MCP tools to:

- Retrieve active problems.
- Analyze application performance.
- Execute DQL queries.
- Investigate infrastructure health.
- Analyze logs and distributed traces.
- Investigate potential root causes.

## Security

- Only access the selected environment.
- Never expose authentication credentials.
- Do not modify configurations without approval.
- Do not combine customer data without authorization.
# Quick Start Guide

Get the Hasura MCP Server running in 5 minutes.

## Prerequisites

- Docker installed on your system
- Access to a Hasura GraphQL Engine instance
- (Optional) Claude Desktop or another MCP client

## Step 1: Get the Docker Image

```bash
docker pull sanjay3290/hasura-mcp:latest
```

## Step 2: Test the Connection

Test with your local Hasura instance:

```bash
docker run -i --rm \
  --network host \
  sanjay3290/hasura-mcp:latest \
  --endpoint http://localhost:8080 \
  --admin-secret your-admin-secret \
  --version
```

For remote instances:

```bash
docker run -i --rm \
  sanjay3290/hasura-mcp:latest \
  --endpoint https://your-hasura-instance.com \
  --admin-secret your-admin-secret \
  --version
```

## Step 3: Configure Your MCP Client

### Claude Desktop

Add to your Claude Desktop configuration file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

For **local** Hasura:

```json
{
  "mcpServers": {
    "hasura": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--network",
        "host",
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "http://localhost:8080",
        "--admin-secret",
        "your-admin-secret"
      ]
    }
  }
}
```

For **remote** Hasura (omit `--network host`):

```json
{
  "mcpServers": {
    "hasura": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "https://your-hasura-instance.com",
        "--admin-secret",
        "your-admin-secret"
      ]
    }
  }
}
```

## Step 4: Restart Claude Desktop

1. Quit Claude Desktop completely
2. Reopen Claude Desktop
3. The MCP server will be available automatically

## Step 5: Try It Out

In Claude Desktop, try these commands:

```
"Show me the current Hasura metadata"
"What tables exist in my database?"
"Check for any metadata inconsistencies"
"Export the metadata for the users table"
```

## Production Setup

For production environments, enable read-only mode:

```json
{
  "mcpServers": {
    "hasura-prod": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "https://prod-hasura.com",
        "--admin-secret",
        "your-production-secret",
        "--read-only"
      ]
    }
  }
}
```

## Troubleshooting

### Connection Issues

If you see connection errors:

1. Verify Hasura is accessible: `curl http://localhost:8080/healthz`
2. Check admin secret is correct
3. For local instances, ensure `--network host` is included
4. For remote instances, ensure `--network host` is removed

### Docker Issues

If Docker isn't found:

1. Ensure Docker is running
2. Verify Docker is in your PATH
3. Try: `docker --version` to confirm installation

### Configuration Issues

If changes don't take effect:

1. Completely quit Claude Desktop (not just close window)
2. Check config file syntax (must be valid JSON)
3. Restart Claude Desktop
4. Check Claude Desktop logs for errors

## Next Steps

- Read the [Claude Desktop Setup Guide](CLAUDE_DESKTOP.md) for advanced configuration
- Explore [Examples](EXAMPLES.md) for common use cases
- Check [Troubleshooting](TROUBLESHOOTING.md) for detailed problem solutions

## Getting Help

- [Report Issues](https://github.com/sanjay3290/hasura-mcp-server/issues)
- [Ask Questions](https://github.com/sanjay3290/hasura-mcp-server/discussions)
- [View Documentation](README.md)

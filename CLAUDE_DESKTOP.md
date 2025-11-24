# Claude Desktop Setup

Complete guide for integrating Hasura MCP Server with Claude Desktop.

## Configuration File Location

Find your Claude Desktop configuration file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

## Basic Configuration

### Local Hasura Instance

```json
{
  "mcpServers": {
    "hasura-local": {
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

### Remote Hasura Instance

```json
{
  "mcpServers": {
    "hasura-remote": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "https://your-hasura.com",
        "--admin-secret",
        "your-admin-secret"
      ]
    }
  }
}
```

## Multiple Environments

Configure multiple Hasura environments:

```json
{
  "mcpServers": {
    "hasura-dev": {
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
        "dev-secret",
        "--name",
        "hasura-dev"
      ]
    },
    "hasura-staging": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "https://staging-hasura.com",
        "--admin-secret",
        "staging-secret",
        "--name",
        "hasura-staging"
      ]
    },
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
        "prod-secret",
        "--read-only",
        "--name",
        "hasura-prod"
      ]
    }
  }
}
```

## Advanced Options

### Read-Only Mode

Enable read-only mode to prevent destructive operations:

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
        "https://your-hasura.com",
        "--admin-secret",
        "your-secret",
        "--read-only"
      ]
    }
  }
}
```

### Custom Server Name

Set a custom server name for better identification:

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
        "https://your-hasura.com",
        "--admin-secret",
        "your-secret",
        "--name",
        "my-hasura-instance"
      ]
    }
  }
}
```

### Using Environment Variables

For better security, use environment variables:

```json
{
  "mcpServers": {
    "hasura": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "HASURA_GRAPHQL_ENDPOINT=https://your-hasura.com",
        "-e",
        "HASURA_GRAPHQL_ADMIN_SECRET=your-secret",
        "sanjay3290/hasura-mcp:latest"
      ]
    }
  }
}
```

## Verification

After updating the configuration:

1. **Save the file** with valid JSON syntax
2. **Quit Claude Desktop** completely (not just close window)
3. **Reopen Claude Desktop**
4. **Test the connection**:
   ```
   Ask Claude: "What is the Hasura version?"
   ```

## Troubleshooting

### Configuration Not Loading

1. Verify JSON syntax (use a JSON validator)
2. Check file location is correct
3. Ensure Claude Desktop was fully restarted
4. Look for syntax errors in the config file

### Connection Errors

**Local Hasura**:
- Verify `--network host` is present
- Check Hasura is running: `curl http://localhost:8080/healthz`
- Confirm admin secret is correct

**Remote Hasura**:
- Verify `--network host` is NOT present
- Check URL is accessible from your machine
- Confirm admin secret is correct

### Permission Errors

If you see "permission denied" errors:
- Ensure Docker has necessary permissions
- On macOS, check Docker Desktop preferences
- On Linux, ensure user is in docker group

### Docker Not Found

If Claude can't find Docker:
- Verify Docker is installed: `docker --version`
- Ensure Docker is in PATH
- On macOS, Docker Desktop must be running

## Example Usage

Once configured, you can interact naturally with Hasura:

### Metadata Operations
```
"Show me the current metadata"
"Export metadata for the users table"
"Check for metadata inconsistencies"
```

### Schema Queries
```
"What tables exist in the database?"
"Show me the schema for the users table"
"What are the relationships for the orders table?"
```

### SQL Operations
```
"Count the number of users"
"Show me the last 10 orders"
"List all tables in the public schema"
```

### Interactive Setup
```
"Help me set up permissions for the users table"
"Guide me through creating a migration"
"Debug the current metadata issues"
```

## Security Best Practices

1. **Never commit secrets** to version control
2. **Use read-only mode** for production environments
3. **Rotate admin secrets** regularly
4. **Limit network access** to Hasura instances
5. **Use environment variables** instead of hardcoded secrets

## Next Steps

- Explore [Examples](EXAMPLES.md) for common patterns
- Read [Troubleshooting](TROUBLESHOOTING.md) for detailed solutions
- Check [Contributing](CONTRIBUTING.md) to improve this guide

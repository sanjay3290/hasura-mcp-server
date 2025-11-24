# Troubleshooting Guide

Common issues and solutions for the Hasura MCP Server.

## Connection Issues

### Cannot Connect to Hasura

**Symptom**: Connection errors, timeouts, or "failed to connect" messages

**Solutions**:

1. **Verify Hasura is Running**
   ```bash
   curl http://localhost:8080/healthz
   # Should return: {"status":"ok"}
   ```

2. **Check Endpoint URL**
   - Local: Use `http://localhost:8080` (not `https://`)
   - Remote: Use full URL with `https://`
   - Remove trailing slashes
   - Remove `/console` from URL

3. **Verify Admin Secret**
   - Check for typos
   - Ensure no extra spaces
   - Confirm secret is correct in Hasura config

4. **Network Configuration**
   - **Local Hasura**: Must use `--network host` in Docker args
   - **Remote Hasura**: Must NOT use `--network host`

### Network Host Issues

**Symptom**: "Connection refused" with localhost

**Solution**: Add `--network host` for local connections:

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
        "host",  // <- Required for localhost
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "http://localhost:8080",
        "--admin-secret",
        "your-secret"
      ]
    }
  }
}
```

### Remote Connection Issues

**Symptom**: Can't connect to remote Hasura, or "network unreachable"

**Solution**: Remove `--network host` for remote connections:

```json
{
  "mcpServers": {
    "hasura": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        // NO --network host for remote
        "sanjay3290/hasura-mcp:latest",
        "--endpoint",
        "https://your-hasura.com",
        "--admin-secret",
        "your-secret"
      ]
    }
  }
}
```

## Configuration Issues

### Claude Desktop Not Loading MCP Server

**Symptom**: MCP server doesn't appear in Claude Desktop

**Solutions**:

1. **Validate JSON Syntax**
   - Use a JSON validator
   - Check for missing commas
   - Verify proper quotes
   - Ensure correct file path

2. **Restart Claude Desktop Completely**
   - Don't just close the window
   - Quit the application fully (Cmd+Q on Mac)
   - Reopen Claude Desktop

3. **Check Config File Location**
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
   - Linux: `~/.config/Claude/claude_desktop_config.json`

4. **View Claude Desktop Logs**
   - macOS: `~/Library/Logs/Claude/`
   - Windows: `%APPDATA%\Claude\logs\`
   - Look for error messages about MCP servers

### Invalid JSON Configuration

**Symptom**: "Invalid configuration" or Claude Desktop won't start

**Solution**: Validate your JSON:

```bash
# On macOS/Linux
cat ~/Library/Application\ Support/Claude/claude_desktop_config.json | python3 -m json.tool

# Should output formatted JSON or show syntax errors
```

Common JSON mistakes:
- Missing commas between objects
- Extra comma after last item
- Unescaped quotes in strings
- Missing closing brackets

### Environment Variables Not Working

**Symptom**: MCP server can't find endpoint or secret

**Solution**: Pass environment variables correctly:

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
        "HASURA_GRAPHQL_ENDPOINT=http://localhost:8080",
        "-e",
        "HASURA_GRAPHQL_ADMIN_SECRET=your-secret",
        "sanjay3290/hasura-mcp:latest"
      ]
    }
  }
}
```

## Docker Issues

### Docker Not Found

**Symptom**: "docker: command not found" or "cannot find docker"

**Solutions**:

1. **Verify Docker Installation**
   ```bash
   docker --version
   # Should show: Docker version X.Y.Z
   ```

2. **Ensure Docker is Running**
   - macOS: Open Docker Desktop application
   - Windows: Start Docker Desktop
   - Linux: `sudo systemctl start docker`

3. **Check PATH**
   - Docker must be in system PATH
   - Try full path: `/usr/local/bin/docker` (macOS)

### Permission Denied

**Symptom**: "permission denied while trying to connect to Docker daemon"

**Solutions**:

1. **macOS**: Check Docker Desktop permissions in System Preferences

2. **Linux**: Add user to docker group
   ```bash
   sudo usermod -aG docker $USER
   # Log out and back in
   ```

3. **Windows**: Run Docker Desktop as administrator

### Image Pull Fails

**Symptom**: "Error response from daemon: pull access denied"

**Solution**: Pull the image manually first:

```bash
docker pull sanjay3290/hasura-mcp:latest
```

## Runtime Issues

### Read-Only Mode Blocking Operations

**Symptom**: "Operation not allowed in read-only mode"

**This is intentional**! Read-only mode prevents:
- `apply_metadata`
- `clear_metadata`
- `drop_inconsistent_metadata`

**Solutions**:

1. **For Development**: Remove `--read-only` flag

2. **For Production**: This is correct behavior - use read-only for safety

3. **For Specific Operations**: Configure separate dev and prod servers

### Metadata Inconsistencies

**Symptom**: "Metadata is inconsistent" errors

**Solutions**:

1. **Check Inconsistencies**
   ```
   "Show me the inconsistent metadata"
   ```

2. **Common Causes**:
   - Deleted tables still in metadata
   - Missing database objects
   - Broken relationships
   - Invalid permissions

3. **Fix Inconsistencies**
   ```
   "Drop the inconsistent metadata objects"
   ```

4. **Reload Metadata**
   ```
   "Reload the metadata"
   ```

### Timeout Errors

**Symptom**: "Request timed out" or "deadline exceeded"

**Solutions**:

1. **Check Hasura Response Time**
   - Large metadata exports may take time
   - Complex SQL queries may timeout

2. **Increase Docker Timeout** (if needed)
   - This is rarely necessary
   - Contact support if persistent

3. **Verify Network Connectivity**
   - Check for network latency
   - Ensure stable connection

## Performance Issues

### Slow Responses

**Symptom**: MCP operations take a long time

**Solutions**:

1. **Check Hasura Performance**
   - Is Hasura itself slow?
   - Check Hasura logs for bottlenecks

2. **Reduce Metadata Size**
   - Large metadata takes time to export
   - Consider filtering by table

3. **Network Latency**
   - Remote instances have network overhead
   - Consider read-only mode to reduce writes

### High Memory Usage

**Symptom**: Docker container using lots of memory

**Solutions**:

1. **This is Normal**: MCP server is lightweight (~41MB image)

2. **Check for Leaks**: Restart Claude Desktop if memory grows continuously

3. **Limit Container Resources** (if needed):
   ```json
   {
     "mcpServers": {
       "hasura": {
         "command": "docker",
         "args": [
           "run",
           "-i",
           "--rm",
           "--memory=256m",
           "sanjay3290/hasura-mcp:latest",
           "--endpoint",
           "http://localhost:8080",
           "--admin-secret",
           "your-secret"
         ]
       }
     }
   }
   ```

## Error Messages

### "Unauthorized" or "Access Denied"

**Cause**: Incorrect admin secret

**Solution**: Verify admin secret matches Hasura configuration

### "Bad Gateway" or "502"

**Cause**: Hasura is not running or not accessible

**Solution**: Check Hasura status and network connectivity

### "Invalid Endpoint"

**Cause**: Malformed endpoint URL

**Solution**:
- Use `http://` or `https://`
- Remove `/console` suffix
- Remove trailing slashes
- Example: `http://localhost:8080` ✓ not `http://localhost:8080/` ✗

### "Connection Reset"

**Cause**: Network issues or Hasura restart

**Solution**:
- Check Hasura logs
- Verify network stability
- Retry the operation

## Advanced Debugging

### Enable Debug Logging

The MCP server logs to stderr. To see logs:

1. **Check Claude Desktop logs** for MCP server output

2. **Run manually for testing**:
   ```bash
   docker run -i --rm \
     --network host \
     sanjay3290/hasura-mcp:latest \
     --endpoint http://localhost:8080 \
     --admin-secret your-secret \
     2>&1 | tee mcp-debug.log
   ```

### Test Without Claude Desktop

Test the MCP server independently:

```bash
# Run the server
docker run -i --rm \
  --network host \
  sanjay3290/hasura-mcp:latest \
  --endpoint http://localhost:8080 \
  --admin-secret your-secret

# Should see startup logs and wait for input
```

### Verify Docker Image

Check image integrity:

```bash
# Pull latest
docker pull sanjay3290/hasura-mcp:latest

# Inspect
docker inspect sanjay3290/hasura-mcp:latest

# Verify labels
docker inspect sanjay3290/hasura-mcp:latest | grep -A 10 Labels
```

## Getting Help

If you're still experiencing issues:

1. **Search Existing Issues**: https://github.com/sanjay3290/hasura-mcp-server/issues

2. **Open a New Issue**: Include:
   - OS and version
   - Docker version
   - Hasura version
   - MCP server version
   - Configuration (remove secrets)
   - Error messages
   - Steps to reproduce

3. **Start a Discussion**: https://github.com/sanjay3290/hasura-mcp-server/discussions

4. **Check Documentation**:
   - [README](README.md)
   - [Quick Start](QUICK_START.md)
   - [Claude Desktop Setup](CLAUDE_DESKTOP.md)
   - [Examples](EXAMPLES.md)

## Common Solutions Checklist

- [ ] Hasura is running and accessible
- [ ] Admin secret is correct
- [ ] Endpoint URL is properly formatted
- [ ] Using `--network host` for localhost
- [ ] NOT using `--network host` for remote
- [ ] JSON configuration is valid
- [ ] Claude Desktop was fully restarted
- [ ] Docker is installed and running
- [ ] Image was pulled successfully
- [ ] No firewall blocking connections

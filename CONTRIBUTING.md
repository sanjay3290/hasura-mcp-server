# Contributing to Hasura MCP Server

Thank you for your interest in contributing!

## Project Structure

This repository contains **documentation and community resources** for the Hasura MCP Server.

The **source code** lives in a fork of the Hasura GraphQL Engine repository:

- **Repository**: https://github.com/sanjay3290/graphql-engine
- **Location**: `cli/cmd/mcp-server/` and `cli/internal/mcp/`

## Ways to Contribute

### 1. Documentation Improvements

Submit PRs directly to this repository for:

- Fixing typos or unclear explanations
- Adding new examples or use cases
- Improving setup instructions
- Adding troubleshooting tips
- Translating documentation

**Process**:
```bash
# Fork this repository
git clone https://github.com/YOUR-USERNAME/hasura-mcp-server.git
cd hasura-mcp-server

# Create a branch
git checkout -b improve-docs

# Make your changes
# ... edit documentation ...

# Commit and push
git add .
git commit -m "docs: improve quick start guide"
git push origin improve-docs

# Open a pull request
```

### 2. Report Issues

Use this repository's [Issues](https://github.com/sanjay3290/hasura-mcp-server/issues) to:

- Report bugs
- Request features
- Ask questions
- Share use cases

**Good bug reports include**:
- Steps to reproduce
- Expected behavior
- Actual behavior
- Environment details (OS, Docker version, Hasura version)
- Configuration (sanitized, without secrets)

### 3. Share Use Cases

Open a [Discussion](https://github.com/sanjay3290/hasura-mcp-server/discussions) to:

- Share how you're using the MCP server
- Propose new features or improvements
- Discuss architecture or implementation
- Help other users

### 4. Code Contributions

Since the source code is in the Hasura fork, code contributions require a different workflow:

#### For Code Changes:

1. **Fork the Hasura repository**: https://github.com/sanjay3290/graphql-engine
2. **Clone your fork**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/graphql-engine.git
   cd graphql-engine/cli/cmd/mcp-server
   ```

3. **Make your changes** to:
   - `cli/cmd/mcp-server/` - Main entry point and CLI
   - `cli/internal/mcp/` - MCP server implementation
   - `cli/internal/mcp/handlers/` - Tool, resource, and prompt handlers

4. **Test locally**:
   ```bash
   # Build
   cd cli
   go build -o hasura-mcp-server ./cmd/mcp-server/main.go

   # Test
   ./hasura-mcp-server --endpoint http://localhost:8080 --admin-secret secret
   ```

5. **Open an issue** in this repository describing your changes and why they're beneficial

6. We can coordinate merging the changes into the main fork

#### Building from Source:

```bash
# Clone the Hasura fork
git clone https://github.com/sanjay3290/graphql-engine.git
cd graphql-engine/cli

# Build the MCP server
go build -o hasura-mcp-server ./cmd/mcp-server/main.go

# Run locally
./hasura-mcp-server \
  --endpoint http://localhost:8080 \
  --admin-secret your-secret

# Build Docker image
docker build -f cmd/mcp-server/Dockerfile -t hasura-mcp-server:dev cli/
```

## Development Setup

### Prerequisites

- Go 1.24 or later
- Docker
- Access to a Hasura instance (for testing)

### Source Code Structure

```
graphql-engine/
└── cli/
    ├── cmd/
    │   └── mcp-server/
    │       ├── main.go           # Entry point
    │       ├── Dockerfile        # Docker build
    │       ├── LICENSE           # Apache 2.0 license
    │       └── README.md         # Technical docs
    └── internal/
        └── mcp/
            ├── server.go         # MCP server implementation
            └── handlers/
                ├── metadata.go   # Metadata operations
                ├── query.go      # SQL and schema queries
                ├── resources.go  # Resource handlers
                └── prompts.go    # Interactive prompts
```

### Dependencies

The MCP server depends on:

- `github.com/hasura/graphql-engine/cli/v2/internal/hasura` - Hasura API clients
- `github.com/mark3labs/mcp-go` - MCP protocol implementation
- `github.com/spf13/pflag` - CLI flag parsing
- `github.com/sirupsen/logrus` - Logging

### Running Tests

```bash
cd cli/internal/mcp
go test ./...
```

## Coding Guidelines

### Code Style

- Follow standard Go conventions
- Use `gofmt` for formatting
- Add comments for exported functions
- Keep functions focused and small

### Commit Messages

Use conventional commits:

```
feat: add new SQL query tool
fix: resolve metadata export issue
docs: improve setup instructions
test: add handler tests
chore: update dependencies
```

### Error Handling

- Always handle errors explicitly
- Provide clear error messages
- Log errors with appropriate context
- Don't panic in production code

## Documentation Guidelines

### Style

- Use clear, simple language
- Include code examples
- Provide context for why, not just how
- Link to related documentation

### Format

- Use markdown
- Include table of contents for long docs
- Use code blocks with language tags
- Add headings for easy navigation

## Testing

### Manual Testing

1. Build the Docker image
2. Test with local Hasura
3. Test with remote Hasura
4. Test read-only mode
5. Test all tools and resources
6. Verify error handling

### Integration Testing

Test with actual Claude Desktop:
1. Configure Claude Desktop
2. Try example queries
3. Test error scenarios
4. Verify all capabilities work

## Release Process

New releases are managed by the maintainer:

1. Code changes merged to fork
2. Docker image built and pushed to Docker Hub
3. Documentation updated in this repository
4. GitHub release created with changelog

## Questions?

- Open an [Issue](https://github.com/sanjay3290/hasura-mcp-server/issues/new)
- Start a [Discussion](https://github.com/sanjay3290/hasura-mcp-server/discussions/new)
- Check existing documentation

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0.

See [LICENSE](LICENSE) for details.

## Code of Conduct

Be respectful and constructive:

- Welcome newcomers
- Provide helpful feedback
- Focus on the issue, not the person
- Assume good intentions
- No harassment or discrimination

## Attribution

Contributors will be acknowledged in:

- GitHub contributor list
- Release notes (for significant contributions)
- Documentation (for major doc improvements)

Thank you for helping improve the Hasura MCP Server!

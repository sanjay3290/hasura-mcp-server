# Changelog

All notable changes to the Hasura MCP Server will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2025-11-24

### Added

- Initial release of Hasura MCP Server
- 9 tools for Hasura operations:
  - `export_metadata` - Export Hasura metadata
  - `apply_metadata` - Apply metadata changes
  - `reload_metadata` - Reload metadata from database
  - `clear_metadata` - Clear all metadata
  - `get_inconsistent_metadata` - List metadata inconsistencies
  - `drop_inconsistent_metadata` - Drop inconsistent metadata
  - `run_sql` - Execute SQL queries
  - `get_version` - Get Hasura version
  - `get_schema` - Get database schema
- 4 resources for data access:
  - `hasura://metadata` - Current metadata
  - `hasura://version` - Version information
  - `hasura://schema` - Database schema
  - `hasura://inconsistent-metadata` - Inconsistencies list
- 4 interactive prompts:
  - `setup_table` - Interactive table setup
  - `debug_metadata` - Metadata debugging
  - `create_migration` - Migration creation
  - `setup_permissions` - Permission configuration
- Docker support with Alpine-based image (~41MB)
- Read-only mode for production safety
- Environment variable configuration
- CLI flags for flexible configuration
- Comprehensive documentation
- Example configurations for Claude Desktop
- Docker Compose stack for local development

### Technical Details

- Built with Go 1.24
- Uses MCP-Go SDK for protocol implementation
- Integrates with Hasura CLI internal libraries
- Apache 2.0 licensed
- Non-root container execution (user hasura:1000)

## Docker Tags

- `sanjay3290/hasura-mcp:latest` - Latest stable release
- `sanjay3290/hasura-mcp:1.0.0` - Version 1.0.0

## Source Code

- Repository: https://github.com/sanjay3290/graphql-engine
- Location: `cli/cmd/mcp-server/`

## Links

- [Documentation](README.md)
- [Quick Start](QUICK_START.md)
- [Docker Hub](https://hub.docker.com/r/sanjay3290/hasura-mcp)
- [Issues](https://github.com/sanjay3290/hasura-mcp-server/issues)
- [Discussions](https://github.com/sanjay3290/hasura-mcp-server/discussions)

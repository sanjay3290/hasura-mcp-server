# Usage Examples

Common usage patterns and example interactions with the Hasura MCP Server.

## Metadata Management

### Export Current Metadata

```
"Export the current Hasura metadata"
"Show me the metadata configuration"
"What's in the metadata right now?"
```

### Export Specific Table Metadata

```
"Show me the metadata for the users table"
"Export configuration for the orders table"
```

### Apply Metadata Changes

```
"Apply this metadata configuration: [paste JSON]"
"Update the metadata with these changes"
```

### Check for Inconsistencies

```
"Are there any metadata inconsistencies?"
"Check if the metadata is valid"
"Debug the current metadata"
```

### Reload Metadata

```
"Reload the metadata from the database"
"Refresh Hasura's metadata cache"
```

## Schema Operations

### List All Tables

```
"What tables exist in the database?"
"Show me all tables in the public schema"
"List the database tables"
```

### Inspect Table Schema

```
"What's the schema for the users table?"
"Show me the columns in the orders table"
"Describe the structure of the products table"
```

### Check Relationships

```
"What are the relationships for the users table?"
"Show me foreign keys for the orders table"
```

## SQL Queries

### Count Records

```
"Count the total number of users"
"How many orders are in the database?"
```

### Data Analysis

```
"Show me the top 10 users by registration date"
"What are the most recent orders?"
"Count orders by status"
```

### Schema Queries

```
"List all tables in the public schema"
"Show me all views in the database"
"What indexes exist on the users table?"
```

## Interactive Prompts

### Table Setup

```
"Help me set up a new users table"
"Guide me through tracking a table in Hasura"
```

The setup wizard will ask:
- Table name
- Schema name
- Custom table name (optional)
- Custom root fields (optional)

### Permission Configuration

```
"Help me configure permissions for the users table"
"Set up select permissions for the user role"
```

The permission wizard helps with:
- Selecting table and role
- Choosing operations (select, insert, update, delete)
- Defining row-level security
- Setting column permissions

### Migration Creation

```
"Help me create a migration"
"Guide me through creating a migration file"
```

The migration helper assists with:
- Migration name
- SQL statements
- Up/down migrations
- Version management

### Debugging Metadata

```
"Debug my metadata configuration"
"Why is my metadata inconsistent?"
```

The debug assistant helps:
- Identify inconsistencies
- Explain error messages
- Suggest fixes
- Validate configuration

## Production Scenarios

### Read-Only Operations

With read-only mode enabled:

```
"Show me the production metadata"
"What tables are configured?"
"Check for any issues in production"
```

These are safe operations that won't modify anything.

### Version Checking

```
"What version of Hasura is running?"
"Show me the server version"
```

### Health Checks

```
"Is there any inconsistent metadata?"
"Are all tables properly configured?"
"Check the database schema status"
```

## Development Workflows

### Setting Up New Features

```
1. "Help me set up a new articles table"
2. "Create relationships between articles and users"
3. "Configure permissions for the articles table"
4. "Export the new metadata configuration"
```

### Debugging Issues

```
1. "Check for metadata inconsistencies"
2. "Show me the configuration for the problematic table"
3. "What relationships exist for this table?"
4. "Validate the permissions setup"
```

### Migration Workflow

```
1. "Help me create a migration for adding a new column"
2. "Show me the current schema for the users table"
3. "Apply the migration"
4. "Reload the metadata"
```

## Complex Queries

### Multi-Step Operations

```
"First, show me all tables. Then, for each table,
 check if there are any permission issues. Finally,
 export the complete metadata."
```

### Analytical Queries

```
"Run a SQL query to show:
 - Total number of users
 - Users created this month
 - Active users (logged in last 30 days)"
```

### Configuration Review

```
"Review the entire Hasura configuration and tell me:
 - Which tables are tracked
 - What permissions are set up
 - Any potential security issues
 - Missing indexes or optimizations"
```

## Tips for Effective Use

### Be Specific

❌ "Show me the data"
✅ "Show me the metadata for the users table"

### Use Natural Language

You don't need to know exact commands:
- "What's the Hasura version?" works fine
- "get_version" also works, but isn't necessary

### Combine Operations

```
"Check for inconsistencies, and if there are any,
 explain what they mean and suggest how to fix them"
```

### Request Explanations

```
"Show me the metadata and explain what each section does"
"Run this SQL query and help me understand the results"
```

## Common Patterns

### Daily Development

```
# Morning check
"Check for any metadata issues"
"Show me what changed in the database schema"

# Feature development
"Help me set up the new feature tables"
"Configure permissions for the new roles"

# Before committing
"Export the metadata"
"Verify all tables are properly configured"
```

### Production Monitoring

```
# Health checks
"Check Hasura version"
"Are there any inconsistencies?"
"Show me the current configuration"

# Troubleshooting
"Debug the metadata issues"
"What tables are causing problems?"
```

### Team Collaboration

```
# Onboarding
"Show me all the tables in the system"
"Explain the permission model for the users table"

# Code review
"Review this metadata configuration"
"Check if these permissions are secure"
```

## Next Steps

- Read [Troubleshooting](TROUBLESHOOTING.md) for common issues
- Check [CLAUDE_DESKTOP.md](CLAUDE_DESKTOP.md) for configuration details
- See [CONTRIBUTING.md](CONTRIBUTING.md) to add your own examples

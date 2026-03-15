# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user connects in that category. For example, `~~source control` might mean GitHub, GitLab, or any other VCS with an MCP server.

Plugins are **tool-agnostic** — they describe workflows in terms of categories (source control, monitoring, etc.) rather than specific products. The `.mcp.json` pre-configures specific MCP servers, but any MCP server in that category works.

## Connectors for this plugin

| Category | Placeholder | Included servers | Other options |
|----------|-------------|-----------------|---------------|
| Source control | `~~source control` | GitHub | GitLab, Bitbucket |
| Chat | `~~chat` | Slack | Microsoft Teams |
| Project tracker | `~~project tracker` | Linear, Atlassian (Jira) | Asana, Shortcut, ClickUp |
| Knowledge base | `~~knowledge base` | Notion, Atlassian (Confluence) | Guru, Coda, Slite |
| Monitoring | `~~monitoring` | Datadog | New Relic, Grafana, Splunk |

## What each connector adds

### Source control (GitHub, GitLab, etc.)
- Pull repository metadata, branch structure, and contributor stats
- Analyze PR history and review patterns
- Check commit frequency and churn rates
- Access commit history for tech debt velocity analysis
- Check branch protection rules and merge policies

### Chat (Slack, Teams, etc.)
- Share analysis reports to team channels
- Notify stakeholders of critical findings

### Project tracker (Linear, Jira, etc.)
- Correlate code complexity with open bug tickets
- Identify areas with most issues filed
- Link tech debt findings to existing tickets
- Create new tickets for critical findings

### Knowledge base (Notion, Confluence, etc.)
- Cross-reference findings with Architecture Decision Records (ADRs)
- Check against documented coding standards
- Pull existing documentation for freshness comparison
- Access team runbooks and guides

### Monitoring (Datadog, New Relic, etc.)
- Correlate code quality with runtime error rates
- Identify code paths with highest failure frequency
- Include performance metrics in architecture analysis
- Link tech debt to production incidents

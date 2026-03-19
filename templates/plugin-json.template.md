# Plugin JSON Template

Use this template when generating a standalone plugin's `plugin.json` file.

## Template

```json
{
  "name": "{{PROJECT_SLUG}}",
  "version": "0.1.0",
  "description": "{{PROJECT_DESCRIPTION}}",
  "author": {
    "name": "{{AUTHOR_NAME}}"
  },
  "license": "MIT"
}
```

## Placeholder Guide

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{{PROJECT_SLUG}}` | Kebab-case project identifier | `czech-language-app-flow` |
| `{{PROJECT_DESCRIPTION}}` | One-line description of what the flow does | `AI workflow for building a Czech language learning app with domain experts and process agents` |
| `{{AUTHOR_NAME}}` | Name of the person creating the flow | `Ahmed Hasaad` |

## Rules

- `name` must be kebab-case, lowercase
- `version` always starts at `0.1.0` for new flows
- `description` should mention the project domain and that it's an AI workflow
- Do not add `mcpServers` unless the project explicitly needs external tool servers

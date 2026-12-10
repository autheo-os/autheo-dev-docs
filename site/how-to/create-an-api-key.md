# Create an API key

An API key lets the CLI, a script, an AI agent or the [Autheo MCP server](../mcp/index.md) act for your team. Every request carries `Authorization: Bearer <key>`, and the key is scoped to the team that created it.

**You need:** a DevHub account at [dev.autheo.com](https://dev.autheo.com) and membership of the team.

## In the dashboard

1. Sign in and choose your team in the top-left switcher.
2. Open **Settings** in the top navigation.
3. Find the API keys section, create a key and give it a name that says what uses it (for example `ci-deploy` or `mcp-agent`).
4. Copy the key now. The full token is shown once and only its hash is stored, so it cannot be shown again.

![Team settings: API keys, webhooks, notifications and the node the team runs on.](../assets/devhub-team-settings.png)

## With the API

If you already hold a key, you can create another:

```bash
curl -s -X POST https://dev.autheo.com/cloud/v1/apikeys \
  -H "Authorization: Bearer $AUTHEO_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"ci-deploy"}'
```

`GET /v1/apikeys` lists keys by display prefix, and `DELETE /v1/apikeys/{id}` revokes one; a revoked token stops working immediately. See [Tokens and API keys](../devhub/api.md).

## Check it works

```bash
curl -s https://dev.autheo.com/cloud/v1/whoami -H "Authorization: Bearer $AUTHEO_KEY"
```

You should get your team back. A `401` means the key is wrong, revoked or belongs to another host.

## Keep it safe

- Put the key in an environment variable or a secret store, never in a repository, a chat message or a screenshot.
- Use one key per tool so you can revoke one without breaking the others.
- Revoke any key that has been pasted somewhere it should not be, then create a new one.

Next: [deploy a project](./deploy-a-project.md).

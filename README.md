# Agentia MCP Server by Copado

Agentia Headless MCP server: ship Salesforce changes via Copado's governed pipeline from any agent.

This repository is a public landing page for the official MCP Registry listing `com.copado/agentia-cli` (version 1.26.0). The Agentia CLI is closed-source and is distributed through npm as [`@copado/agentia-cli`](https://www.npmjs.com/package/@copado/agentia-cli). Documentation: [developer.copado.com/docs](https://developer.copado.com/docs?utm_source=github-mcp-registry&utm_medium=referral&utm_campaign=agentia-mcp).

## Prerequisite: store credentials

The MCP server reads the same keychain-backed credentials as the CLI. Store them once before starting the server. Pass at least one credential, for example your Copado CICD API key and region:

```sh
npx -y @copado/agentia-cli auth set --cicd <api-key> --region na
```

Run `npx -y @copado/agentia-cli auth set --help` for the other credentials (Copado AI, Agentia Testing, Pipelines Advanced) and regions.

No credentials are passed through MCP client configuration or environment variables.

## Start the server

```sh
npx -y @copado/agentia-cli mcp start
```

### One-click install (after storing credentials)

<!-- Cursor badge URL from Cursor's MCP install-links docs: https://cursor.com/docs/context/mcp/install-links -->
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Agentia_MCP-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522args%2522%253A%255B%2522-y%2522%252C%2522%2540copado%252Fagentia-cli%2522%252C%2522mcp%2522%252C%2522start%2522%255D%252C%2522command%2522%253A%2522npx%2522%252C%2522name%2522%253A%2522agentia%2522%252C%2522type%2522%253A%2522stdio%2522%257D)
<a href="https://cursor.com/en/install-mcp?name=agentia&amp;config=eyJhcmdzIjpbIi15IiwiQGNvcGFkby9hZ2VudGlhLWNsaSIsIm1jcCIsInN0YXJ0Il0sImNvbW1hbmQiOiJucHgifQ%3D%3D"><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Agentia MCP server to Cursor" height="20"></a>

### Cursor

```json
{
  "mcpServers": {
    "agentia": {
      "command": "npx",
      "args": ["-y", "@copado/agentia-cli", "mcp", "start"]
    }
  }
}
```

### Claude Code

```sh
claude mcp add agentia -- npx -y @copado/agentia-cli mcp start
```

### Cline

In Cline, open **MCP Servers → Configure MCP Servers** (`cline_mcp_settings.json`) and add:

```json
{
  "mcpServers": {
    "agentia": {
      "command": "npx",
      "args": ["-y", "@copado/agentia-cli", "mcp", "start"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Already installed the CLI globally?

If you installed the Agentia CLI with `npm install -g @copado/agentia-cli`, you can skip `npx` and run the installed `agentia` command instead. Store credentials with `agentia auth set` and the same flags, then point your client at `agentia` with the arguments `mcp start`. For Claude Code, `agentia setup` can add the MCP server entry to your project for you. Both routes use the same stored credentials. Full setup steps are in the [npm README](https://www.npmjs.com/package/@copado/agentia-cli).

## Tool categories

- auth
- credential
- data
- environment
- function
- job template
- job
- pipeline
- project
- repository
- user
- work
- promotion
- metadata
- testing

## Support and security

- Security reports: see [SECURITY.md](SECURITY.md)
- License: see [LICENSE.md](LICENSE.md)
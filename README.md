# Runner in the MCP Registry

[Runner](https://www.runtheworld.ai) is Business Super Intelligence: AI Super Advisors that know your business and keep it moving. They find leads, draft your posts, emails and follow-ups, and flag the deals going quiet, and you choose what goes out on its own and what waits for your OK.

This repository holds Runner's entry in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `io.github.runtheworldai/runner`. Runner's MCP server is hosted, so there is nothing to install:

```
https://app.runtheworld.ai/api/mcp
```

Sign-in is OAuth with your own Runner account. Setup for Claude, Claude Code and ChatGPT: [Use Runner in Claude and ChatGPT](https://www.runtheworld.ai/guides/use-runner-in-claude-and-chatgpt).

## Publishing

`server.json` is published by `.github/workflows/publish-mcp.yml` through GitHub OIDC, so no registry token is stored anywhere. Change `server.json`, bump `version`, push to `main`, and the workflow publishes the new version. It can also be run by hand from the Actions tab.

Questions: team@runtheworld.ai

# Heights Platform Agent Plugin

The official [Agent Plugins v1.0.0](https://agent-plugins.org/specification) distribution for the Heights Platform MCP server and Agent Skills.

This repository contains distribution artifacts only. The private [`Velora/heights-mcp-server`](https://github.com/Velora/heights-mcp-server) repository is the canonical source for the server and skills. Distribution files in this repository are synchronized from tagged server releases; do not edit generated skills here.

## Quick start

1. Install this repository as an Agent Plugin in a compatible client.
2. Replace `<subdomain>` in the remote server URL with your Heights account subdomain:

   ```text
   https://mcp.heightsplatform.com/accounts/<subdomain>/mcp
   ```

3. Configure the client's MCP authentication with a bearer token. Use your Heights admin API key as the token value:

   ```text
   Authorization: Bearer <heights-admin-api-key>
   ```

Account-specific URLs are required. `https://mcp.heightsplatform.com/` by itself is not an MCP endpoint.

The API key is supplied through your MCP client or its secret store. Never add an API key to `mcp.json`, a skill, or a committed client configuration.

## Included skills

- `manage-heights-products` manages product records and their product-specific fields.
- `manage-heights-community-channels` manages Heights community channels.
- `manage-heights-ai-3` recommends and configures the appropriate Heights AI feature.

## Remote only

The portable manifest connects to the production HTTPS deployment. It intentionally has no local `stdio` entry because server source is not distributed in this repository.

For development or self-hosting, use the setup instructions in [`Velora/heights-mcp-server`](https://github.com/Velora/heights-mcp-server). Access to that repository may require authorization.

## Releases and source of truth

The plugin version tracks the corresponding Heights MCP server release. On each tagged server release, automation in the canonical server repository updates `plugin.json`, `mcp.json`, the three `skills/` directories, and release documentation in this repository.

Report server or skill source changes in the server repository. Distribution packaging issues can be reported in this repository.

## License

This distribution is available under the [MIT License](LICENSE).

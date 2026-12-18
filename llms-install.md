# Install Scrollhound in Cline

Use Cline's own MCP installer. For Cline CLI 3.0.77 the command is

```sh
cline mcp install scrollhound --transport streamable-http https://api.scrollhound.com/mcp
```

Review the URL and approve the installation. Alternatively add that URL as a remote Streamable HTTP server in Cline's MCP settings. Use one route only.

Authorize Scrollhound in your browser with your own account. Do not add keys, access tokens or personal data to the configuration. Ask Cline to call `get_usage` to verify the connected account. This costs no credits.

For a free example, ask for up to five public Hacker News discussions about customer feedback using `search_mentions` with only the `hackernews` platform. Link the original discussions. Other platforms can use credits. Do not enable tracking without the user's explicit request.

[Support](mailto:hello@scrollhound.com) · [Full guide](https://scrollhound.com/docs/mcp/cline/) · [Privacy](https://scrollhound.com/privacy/)

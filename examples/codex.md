# Codex setup

1. Add the hosted Streamable HTTP server.

   ```sh
   codex mcp add wizmade --url "https://wizmade.si/api/mcp"
   ```

2. Start the OAuth flow.

   ```sh
   codex mcp login wizmade
   ```

3. Use `list_models` and `get_credits` to verify the connection.

For a generation, ask Wizmade for a quote first. Review the returned cost and expiration, then explicitly approve the credit limit before calling the generation tool.

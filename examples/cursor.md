# Cursor setup

1. Open Cursor MCP settings (`~/.cursor/mcp.json` globally or `.cursor/mcp.json` in a project).
2. Register the hosted Wizmade Streamable HTTP endpoint:

   ```json
   {
     "mcpServers": {
       "wizmade": {
         "url": "https://wizmade.si/api/mcp"
       }
     }
   }
   ```

3. Restart or reload MCP servers in Cursor and complete the Wizmade OAuth login prompt in your browser.
4. Ask Cursor to call `list_models` and `get_credits` to confirm authentication.

Before submitting a generation job, request a credit quote, review the returned cost and expiration timestamp, and explicitly approve the credit limit.

# Wizmade AI Image & Video Generation MCP

Wizmade provides a hosted Model Context Protocol server for creating images and videos from coding agents such as Codex and Claude Code.

- Documentation: <https://wizmade.si/mcp>
- MCP endpoint: <https://wizmade.si/api/mcp>
- Official Registry entry: `io.github.monica-1988/wizmade`
- Transport: Streamable HTTP
- Authentication: OAuth through Wizmade

This repository contains public integration documentation and examples. The Wizmade service, model integrations, task queue, and billing systems remain hosted and closed source.

## Connect from Codex

```sh
codex mcp add wizmade --url "https://wizmade.si/api/mcp"
codex mcp login wizmade
```

Then ask the agent to use `list_models` and `get_credits` to verify the connection. See [the Codex example](examples/codex.md).

## Connect from Claude Code

Add the Streamable HTTP endpoint in Claude Code's MCP settings, then complete the Wizmade OAuth flow. See [the Claude Code example](examples/claude-code.md).

## Available workflow

The hosted server exposes model discovery, credit lookup, generation quotes, approved generation submission, task status, asset lookup, result reuse, generation history, and secure upload or download preparation. Request a quote, review the credit cost and expiration, and explicitly approve the amount before submitting a generation.

Supported workflows include text-to-image, image-to-image, text-to-video, and image-to-video. The current documentation lists Nano Banana Pro, FLUX 3 Image Klein, and Kling 2.6 among the supported models and modes.

## Security and scope

OAuth access is handled by Wizmade in the browser. Keep credentials in the MCP client's OAuth flow. Do not place tokens, API keys, private assets, or commercial backend code in this repository. See [SECURITY.md](SECURITY.md).

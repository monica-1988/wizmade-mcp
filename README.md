# Wizmade AI Image & Video Generation MCP

Wizmade provides a hosted [Model Context Protocol (MCP)](https://wizmade.si/mcp) server for generating images and videos directly from AI coding agents such as Codex, Claude Code, Claude Desktop, and Cursor.

- **Studio homepage**: <https://wizmade.si/>
- **MCP documentation**: <https://wizmade.si/mcp>
- **MCP endpoint**: <https://wizmade.si/api/mcp>
- **Official MCP Registry**: `io.github.monica-1988/wizmade`
- **Model catalog**: <https://wizmade.si/models>
- **Pricing**: <https://wizmade.si/pricing> (60 free signup credits; non-expiring credit packs and plans from 12 USD/month)
- **Transport**: Streamable HTTP
- **Authentication**: OAuth through Wizmade

This repository contains public integration documentation, client setup guides, and workflow references. The hosted Wizmade studio, model routing, task queue, and billing systems remain closed source.

## Quick start by client

### Codex

```sh
codex mcp add wizmade --url "https://wizmade.si/api/mcp"
codex mcp login wizmade
```

Verify the connection by asking Codex to call `list_models` and `get_credits`. See [examples/codex.md](examples/codex.md).

### Claude Code

Add the Streamable HTTP endpoint `https://wizmade.si/api/mcp` in Claude Code's MCP settings and complete the Wizmade OAuth flow in your browser. See [examples/claude-code.md](examples/claude-code.md).

### Cursor

Add Wizmade as a Streamable HTTP MCP server (`https://wizmade.si/api/mcp`) in `~/.cursor/mcp.json` or `.cursor/mcp.json` and authorize via OAuth. See [examples/cursor.md](examples/cursor.md).

### Claude Desktop

Add `https://wizmade.si/api/mcp` as a Custom Connector in Claude Desktop settings and sign in with your Wizmade account. See [examples/claude-desktop.md](examples/claude-desktop.md).

## MCP workflow

The hosted server exposes model discovery, credit balance lookup, upfront credit quotes, explicit approval-gated generation submission, task polling, asset lookup, result reuse, generation history, and secure upload/download preparation:

1. Call `list_models` to inspect live model families, parameters, and modes.
2. Call `get_credits` to check available account balance.
3. Request an upfront quote before generating and review the exact credit cost and quote expiration.
4. Explicitly approve the credit amount before submitting a text-to-image, image-to-image, text-to-video, or image-to-video job.

Supported model families include Veo, Kling, Seedance, Wan, FLUX, Nano Banana, GPT Image, Seedream, and Suno. Because model versions evolve continuously, call `list_models` or browse the live [Wizmade Models Directory](https://wizmade.si/models) for current identifiers.

## Companion web studio tools

Teams using the MCP server for agentic automation can also open dedicated web workflows for prompt preparation, visual comparison, and post-processing without managing separate subscriptions:

| Workflow | Web tool | Use case |
| :--- | :--- | :--- |
| Text-to-Video | [AI Video Generator](https://wizmade.si/tools/ai-video-generator) | Generate commercial-ready videos across Veo, Kling, Seedance, and Wan |
| Image-to-Video | [AI Video Generator from Image](https://wizmade.si/tools/ai-video-generator-from-image) | Animate product shots, keyframes, and storyboards |
| Motion Control | [Kling Motion Control](https://wizmade.si/tools/kling-motion-control) | Transfer camera and subject motion onto reference visuals |
| Text-to-Image | [AI Text-to-Image Generator](https://wizmade.si/tools/ai-text-to-image) | Compare FLUX, Nano Banana, GPT Image, and Seedream outputs side by side |
| Image Editing | [AI Image Editor](https://wizmade.si/tools/image-editor) | Targeted image edits, text replacement, and composition adjustments |
| Image Upscaling | [AI Image Upscaler](https://wizmade.si/tools/ai-image-upscaler) | Upscale creative assets up to 4K watermark-free |
| Localization | [AI Image Translator](https://wizmade.si/tools/ai-image-translator) | Translate marketing visuals and product posters while preserving layout |
| Cleanup | [AI Watermark Remover](https://wizmade.si/tools/ai-watermark-remover) | Remove watermarks, overlays, and distracting artifacts |
| Background Removal | [AI Background Remover](https://wizmade.si/tools/ai-background-remover) | Cut out transparent product and portrait assets |
| Prompt Reverse-Engineering | [Free Image to Prompt](https://wizmade.si/tools/image-to-prompt) | Free, no-login utility to extract structured prompts from reference images |
| Batch Prompting | [Batch Image to Prompt](https://wizmade.si/tools/batch-image-to-prompt) | Extract prompts across multiple reference images in one queue |
| Model Comparisons | [Wizmade Alternatives & Comparisons](https://wizmade.si/alternatives) | Compare unified studio workflows against single-purpose tools |

For full end-to-end creative pipelines, model family hubs, and free media utilities, see [docs/workflows.md](docs/workflows.md).

## Security and scope

OAuth access is handled by Wizmade in the browser. Keep credentials inside your MCP client's OAuth flow. Do not place tokens, API keys, private assets, or commercial backend code in this repository. See [SECURITY.md](SECURITY.md).

## Support

- Website: <https://wizmade.si/>
- Documentation: <https://wizmade.si/mcp>
- Contact: <support@wizmade.si>

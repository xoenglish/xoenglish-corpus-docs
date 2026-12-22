# MCP Server, Browser Extension & OpenAPI 3.1

Developers and AI assistant builders can query the XO English 4.84M-sentence corpus directly with **zero API key** via the official Model Context Protocol (MCP) server or the OpenAPI 3.1 schema.

## Quickstart: Model Context Protocol (MCP)

Published to the Official MCP Registry (`io.github.xoenglish/xoenglish-mcp`), [npm (`xoenglish-mcp`)](https://www.npmjs.com/package/xoenglish-mcp), and [PyPI (`xoenglish-mcp`)](https://pypi.org/project/xoenglish-mcp/):

```bash
# Node.js (zero install)
npx -y xoenglish-mcp

# Python (uvx zero install)
uvx xoenglish-mcp
```

### Claude Desktop / Cursor / Windsurf Configuration

```json
{
  "mcpServers": {
    "xoenglish": {
      "command": "npx",
      "args": ["-y", "xoenglish-mcp"]
    }
  }
}
```

## OpenAPI 3.1 & Custom GPT Actions

Import the live schema directly into OpenAI Custom GPT Actions or any OpenAPI-compatible agent runtime:

- **OpenAPI JSON:** [https://www.xoenglish.com/openapi-gpt.json](https://www.xoenglish.com/openapi-gpt.json)
- **Developer Docs:** [https://www.xoenglish.com/docs/](https://www.xoenglish.com/docs/)
- **Browser Extension & MCP Hub:** [https://www.xoenglish.com/extensions/](https://www.xoenglish.com/extensions/)
- **Chrome Web Store:** [XO English Chrome Extension](https://chromewebstore.google.com/detail/xo-english-hear-words-idi/alcfgnaigjjepibngnjcgfipocbhmpko)

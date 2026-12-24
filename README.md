# Playwright MCP for ZCode

> Microsoft Playwright browser automation tools for ZCode through the Model Context Protocol (MCP).

## Release

- ZCode marketplace plugin: **0.1.2**
- Upstream server: **`@playwright/mcp@0.0.88`**
- MCP server id: **`playwright`**
- PDF capability: enabled with **`--caps=pdf`**

## Features

- Browser navigation and tab management
- Accessibility snapshots and page inspection
- Screenshots
- PDF export
- Form filling, typing, clicking, and selection
- Browser-side JavaScript evaluation
- Console and network inspection
- A bundled ZCode skill with safe, verifiable browser-workflow guidance

## Requirements

- ZCode with plugin and MCP support
- Node.js **20 or newer**
- npm (included with Node.js)
- Internet access for the initial package and browser downloads

## Install

1. In ZCode, open **Settings → Plugins**.
2. Use **Add → Add plugin marketplace** and enter `HaiderAli314/playwright-browser-market`.
3. Review the marketplace source and acknowledge the third-party marketplace warning.
4. Open the **Personal** marketplace section, find **Playwright MCP**, and install it.
5. Confirm that the plugin is enabled. Its bundled MCP server is named `playwright`.

When a new marketplace release is published, refresh the marketplace source in ZCode and use the plugin's available update action. Updates apply to new sessions; reload an existing task if needed.

## MCP configuration

The plugin manifest starts the official Microsoft Playwright MCP server with this configuration:

```json
{
  "command": "npx",
  "args": ["-y", "@playwright/mcp@0.0.88", "--caps=pdf"]
}
```

The package is pinned to a specific version for reproducible installs. Upgrade it only after reviewing upstream release notes and testing the new version.

## Bundled skill

The plugin includes a ZCode skill at:

```text
skills/playwright-mcp/SKILL.md
```

It gives the agent a recommended browser workflow: navigate, inspect with an accessibility snapshot, interact with accessible elements, verify the resulting state, and report actual outcomes. It also instructs the agent not to silently fall back to a different browser tool when MCP calls fail.

## Suggested smoke test

In a new ZCode chat, ask the agent to use the Playwright MCP tools to:

1. Navigate to `https://example.com`.
2. Capture a browser snapshot.
3. Read the page title.
4. Report the exact tools used and their results.

Do not treat a green status indicator or a tool-discovery list alone as proof of a successful browser operation.

## Repository layout

```text
playwright-browser-market/
├── README.md
├── .gitignore
├── marketplace.json
└── plugins/
    └── playwright-mcp/
        ├── .zcode-plugin/
        │   └── plugin.json
        └── skills/
            └── playwright-mcp/
                └── SKILL.md
```

## Security notes

- This plugin launches an external MCP server process on the local machine.
- The server inherits the environment available to the ZCode agent session.
- Browser automation can interact with websites and local files within the server's configured access boundaries.
- Do not enter secrets into untrusted websites or automate consequential actions without explicit authorization.
- Review third-party marketplace source code before enabling it.

This repository is an independent ZCode marketplace integration. It uses Microsoft's official `@playwright/mcp` package; the upstream package's license is separate from this marketplace wrapper. This repository currently has no standalone license.

## References

- [Microsoft Playwright MCP](https://github.com/microsoft/playwright-mcp)
- [Playwright MCP on npm](https://www.npmjs.com/package/@playwright/mcp)
- [ZCode plugin documentation](https://www.zcode.network/en/docs/plugin/)
- [ZCode skill documentation](https://www.zcode.network/en/docs/skill/)

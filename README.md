# @kubova/mcp

Model Context Protocol server for the [Kubova](https://kubova.com) container loading calculator.

Lets Claude, Cursor, Cline, ChatGPT, n8n, and any other MCP-aware AI agent pack shipping containers as a tool call.

## Connector and Claude Code plugin (no API key)

The quickest way in is the remote connector `https://kubova.com/mcp`: your AI assistant opens a sign-in to your
Kubova account, with no API key and no install. It works on every plan, the Free plan included, and tool calls
count toward the same monthly limits as the web calculator.

- **Claude Code:** this repository is also a plugin marketplace.

  ```
  /plugin marketplace add Kubova-com/kubova-mcp
  /plugin install kubova-plugin@kubova
  ```

  The plugin adds the connector and the `plan-container-load` skill. See [plugins/kubova-plugin/README.md](plugins/kubova-plugin/README.md).
- **Claude (claude.ai, Desktop, mobile):** Settings → Connectors → add a custom connector with `https://kubova.com/mcp`.
- **ChatGPT:** Settings → Apps & Connectors → Developer mode → Create, with `https://kubova.com/mcp`.

The rest of this page covers the local npm package below, which signs in with an API key instead.

## Install

```bash
# Get an API key first at
#   https://kubova.com/dashboard/api-keys
# (Pro or Team plan; both start with a free trial.)
npx -y @kubova/mcp
```

No API key? Use the remote connector `https://kubova.com/mcp` instead: it signs in with your Kubova account and works on the Free plan.

## Configure

### Claude Code / Claude Desktop

Add to `~/.claude/settings.json` (or the Claude Desktop config file):

```json
{
  "mcpServers": {
    "kubova": {
      "command": "npx",
      "args": ["-y", "@kubova/mcp@latest"],
      "env": {
        "KUBOVA_API_KEY": "kbv_..."
      }
    }
  }
}
```

### Cursor / Cline / Codex

Same JSON shape — point your MCP-aware client at the package via `npx`.

## Tools exposed

| Tool | Purpose |
|---|---|
| `pack_containers` | Pack a list of cargo SKUs into one or more shipping containers. Returns placements, utilization, weight, and any unplaced pieces. |
| `generate_report` | PDF and 3D PNG report for a plan; pass the `result` of `pack_containers` to render that exact plan. |
| `estimate_capacity` | How many complete sets of one product fit in one container, with the limit that binds (space, weight or dimensions). |
| `verify_key` | Sanity-check the configured API key. Returns identity, scopes, and rate limit. |

## Input schema (pack_containers)

```ts
{
  cargos: [
    {
      id: string,
      name: string,
      shape?: "box" | "cylinder",
      lengthCm: number,
      widthCm: number,
      heightCm: number,
      quantity: number,
      weightKg: number,
      color?: string,
      includeInLoading?: boolean,
      allowStacking?: boolean,
      allowRotation?: boolean
    }
  ],
  container?: {
    id: string,
    name: string,
    innerLengthCm: number,
    innerWidthCm: number,
    innerHeightCm: number,
    doorWidthCm: number,
    doorHeightCm: number,
    maxPayloadKg: number
  },
  containers?: [ /* multiple types — Kubova picks the best mix */ ],
  options?: {
    loadingDirection?: "floor-to-top" | "right-to-left",
    maxContainers?: number,
    restraint?: "dunnage" | "off",   // load restraint check; when the service has it on, each container carries
                                     // `restraint`. "off" skips it for this plan, where the service offers that choice.
    layoutPriority?: "least-filler" | "keep-together"   // what the plan prefers once pieces and containers are equal,
                                     // where the service offers the choice; the plan then carries `skuGroups`
  }
}
```

## Env

| Variable | Default | Notes |
|---|---|---|
| `KUBOVA_API_KEY` | — | **Required.** Generated from the dashboard. |

## License

MIT.

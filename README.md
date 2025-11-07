# @eldoraui/mcp

[![npm version](https://badge.fury.io/js/@eldoraui%2Fmcp.svg?icon=si%3Anpm)](https://badge.fury.io/js/@eldoraui%2Fmcp)

Official ModelContextProtocol (MCP) server for [Eldora UI](https://eldoraui.site/).

<div align="center">
  <img src="https://github.com/eldorauiofficial/mcp/blob/main/public/mcp.png" alt="MCP" />
</div>

<a href="https://glama.ai/mcp/servers/@eldorauiofficial/mcp">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@eldorauiofficial/mcp/badge" alt="Eldora UI Server MCP server" />
</a>

## Install MCP configuration

```bash
npx @eldoraui/cli@latest install <client>
```

### Supported Clients

- [x] cursor
- [x] windsurf
- [x] claude
- [x] cline
- [x] roo-cline

## Manual Installation

Add to your IDE's MCP config:

```json
{
  "mcpServers": {
    "@eldoraui/mcp": {
      "command": "npx",
      "args": ["-y", "@eldoraui/mcp@latest"]
    }
  }
}
```

## Example Usage

Once configured, you can questions like:

> "Make a marquee of logos"

> "Add a live button with shine effect"

> "Add a novatrix background"

## Available Tools

The server provides the following tools callable via MCP:

| Tool Name       | Description                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `getUIComponents` | Provides a comprehensive list of all Eldora UI components.                                                                                                                                                                                                                                                                                                                                                     |
| `getLayout`       | Provides implementation details for [grid](https://eldoraui.site/docs/components/grid) components.         |
| `getMedia`        | Provides implementation details for [terminal](https://eldoraui.site/docs/components/terminal), [marquee](https://eldoraui.site/docs/components/marquee), [github-inline-comments](https://eldoraui.site/docs/components/github-inline-comments) components.                                                               |
| `getMotion`       | Provides implementation details for [animated-badge](https://eldoraui.site/docs/components/animated-badge), [card-flip-hover](https://eldoraui.site/docs/components/card-flip-hover), [integrations](https://eldoraui.site/docs/components/integrations), [testimonal-slider](https://eldoraui.site/docs/components/testimonal-slider) components. |
| `getTextEffects`  | Provides implementation details for [blur-in-text](https://eldoraui.site/docs/components/blur-in-text), [fade-text](https://eldoraui.site/docs/components/fade-text), [font-weight-text](https://eldoraui.site/docs/components/font-weight-text), [gradual-spacing-text](https://eldoraui.site/docs/components/gradual-spacing-text), [letter-pull-up-text](https://eldoraui.site/docs/components/letter-pull-up-text), [multi-direction-slide-text](https://eldoraui.site/docs/components/multi-direction-slide-text), [scale-letter-text](https://eldoraui.site/docs/components/scale-letter-text), [seperate-away-text](https://eldoraui.site/docs/components/seperate-away-text), [wavy-text](https://eldoraui.site/docs/components/wavy-text), [word-pull-up-text](https://eldoraui.site/docs/components/word-pull-up-text) components.       |
| `getButtons`      | Provides implementation details for [live-button](https://eldoraui.site/docs/components/live-button), [animated-shiny-button](https://eldoraui.site/docs/components/animated-shiny-button) components. |
| `getEffects`      | Provides implementation details for [animated-frameworks](https://eldoraui.site/docs/components/animated-frameworks), [map](https://eldoraui.site/docs/components/map), [svg-ripple-effect](https://eldoraui.site/docs/components/svg-ripple-effect), [clerk-otp](https://eldoraui.site/docs/components/clerk-otp), [cobe-globe](https://eldoraui.site/docs/components/cobe-globe) components. |
| `getBackgrounds`  | Provides implementation details for [novatrix-background](https://eldoraui.site/docs/components/novatrix-background), [hacker-background](https://eldoraui.site/docs/components/hacker-background) components.                                                               |
| `getDevices`      | Provides implementation details for [afari-browser](https://eldoraui.site/docs/components/safari-browseri), [iphone-17-pro](https://eldoraui.site/docs/components/iphone-17-pro), [macbook-pro](https://eldoraui.site/docs/components/macbook-pro) ,[ipad](https://eldoraui.site/docs/components/ipad) ,[browser](https://eldoraui.site/docs/components/browser) components.                                                                                                                                                            |

## MCP Limitations

Some clients have a [limit](https://docs.cursor.com/context/model-context-protocol#limitations) on the number of tools they can call. This is why we opted to group the tools into categories. Note: For more specific context on each component, run the MCP locally and modify the logic that groups the components.


[MIT](https://github.com/eldorauiofficial/mcp/blob/main/LICENSE.md)
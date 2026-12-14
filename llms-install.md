# Installing the SVGcinema MCP server (for AI agents such as Cline)

SVGcinema is an animated SVG editor. Its MCP server is built into the **SVGcinema desktop app** (Windows, macOS,
Linux). The editor on svgcinema.com has no MCP server. Follow these steps in order.

## 1. Check that the desktop app is installed

Run:

```
npx -y svgcinema-mcp --where
```

- It prints the path of the SVGcinema program: go on to step 2.
- It prints `SVGcinema not found`: ask the user to install the free desktop app from
  https://www.svgcinema.com/downloads/ (or the Microsoft Store on Windows), open it once, then run the command again.
  A portable copy can't always be found: ask the user for the program's path and set it as `SVGCINEMA_EXE` (step 2).

Node.js 18 or later is needed for `npx`. Without Node.js, use the HTTP setting in step 2 instead.

## 2. Add the server to the MCP settings

Add this to `cline_mcp_settings.json` (keep any servers already there):

```json
{
  "mcpServers": {
    "svgcinema": {
      "command": "npx",
      "args": ["-y", "svgcinema-mcp"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

- **Windows,** if `npx` can't be started: `"command": "cmd"` and `"args": ["/c", "npx", "-y", "svgcinema-mcp"]`.
- **A portable copy:** add `"env": { "SVGCINEMA_EXE": "<the full path of the SVGcinema program>" }`.
- **Without Node.js:** while SVGcinema is open, its server answers at `http://127.0.0.1:39270/mcp`
  (streamable HTTP). SVGcinema's Agent panel › **Local MCP server** shows the exact address if that port was taken.

## 3. Check it works

Call the `get_scene` tool. SVGcinema opens by itself on the first tool call and the tool returns the open project's
layers. If the only tool listed is `svgcinema_setup`, the desktop app wasn't found: go back to step 1.

## What it can do

More than 60 tools: draw shapes and import SVG, style and arrange layers, keyframe any property, apply animation
presets, rig with bones and pins, add sound, build interactive state machines, and export animated SVG, Lottie,
video and GIF. A whole session is one undo step in SVGcinema. Details: https://www.svgcinema.com/agent/#mcp

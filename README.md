# SVGcinema for Windows, macOS and Linux

**SVGcinema** is an editor for animated SVG. Draw or import artwork, animate it on a keyframe timeline, and export
one self-contained animated SVG, a video, a GIF or animated WebP, a Lottie file or still images.

This is the desktop app: the same editor as [svgcinema.com](https://www.svgcinema.com/), in its own window, working
fully offline. This repository only holds the downloads and their release notes; it has no source code.

## Download

### [**Download the newest version**](https://github.com/asafco83/svgcinema-releases/releases/latest)

That page lists the files of the newest release, each named with its version (`<version>` below, for example
`1.1.0`). Pick the one for your system:

| System                                               | Installed                                   | Portable (no installing)                           |
| ---------------------------------------------------- | ------------------------------------------- | -------------------------------------------------- |
| **Windows** 10 and 11 (x64)                          | `SVGcinema-<version>-windows-x64-setup.exe` | `SVGcinema-<version>-windows-x64-portable.zip`     |
| **macOS** 11 or later (Apple silicon and Intel)      | `SVGcinema-<version>-macos-universal.dmg`   | `SVGcinema-<version>-macos-universal-portable.zip` |
| **Linux** (x64): Ubuntu 24.04+, Debian 13+, Mint 22+ | `SVGcinema-<version>-linux-x64.deb`         | `SVGcinema-<version>-linux-x64.AppImage`           |
| **Linux** (x64): Fedora 40+, openSUSE…               | `SVGcinema-<version>-linux-x64.rpm`         | `SVGcinema-<version>-linux-x64-portable.tar.gz`    |

Older versions are on the [Releases](https://github.com/asafco83/svgcinema-releases/releases) page.
Each release also lists `SHA256SUMS.txt`, to check a download.

The **Source code (zip)** and **Source code (tar.gz)** links that GitHub adds to every release are only this
repository (this README and the licence), not SVGcinema's source code. You don't need them.

### The first start

The downloads aren't signed with a paid certificate yet, so the system warns the first time:

- **Windows:** SmartScreen says “Windows protected your PC”. Choose **More info**, then **Run anyway**. The installer
  installs for you only, with no administrator rights.
- **macOS:** open the .dmg and drag SVGcinema to Applications. The first time, right-click (or Control-click) the
  app and choose **Open**, then **Open** again. (On macOS 15 and later: System Settings › Privacy & Security ›
  **Open Anyway**.)
- **Linux:** install the .deb (`sudo apt install ./SVGcinema-<version>-linux-x64.deb`) or .rpm
  (`sudo dnf install ./SVGcinema-<version>-linux-x64.rpm`). The AppImage runs as it is: `chmod +x SVGcinema-<version>-linux-x64.AppImage`,
  then run it. Linux needs a recent desktop: Ubuntu 24.04, Debian 13, Fedora 40 or newer.

### Installed or portable?

- **Installed** versions add SVGcinema to the Start menu, Applications or your app list, open `.SVGcinema` projects
  when you double-click them, and show each project's first frame as its thumbnail in File Explorer, Finder or your
  Linux file manager.
- **Portable** versions run from any folder or a USB stick, with nothing installed. Everything the app keeps
  (settings, recent projects, the agent's chat) stays in a `data` folder beside the program, so the folder can move
  between computers. On Windows, `Turn on thumbnails.cmd` in the folder adds the File Explorer thumbnails for you
  only.

## What's in the desktop app

Everything the editor on svgcinema.com does, plus:

- **Fully offline.** The help, the guided tours and their clips, the help pages, the fonts in the font list and the
  image converters are all inside the app. Nothing is loaded from svgcinema.com.
- **Your files, in place.** Open, Save and Save as use your system's own dialogs, and Save writes back to the same
  file. Exports ask where to save.
- **AI apps on your computer.** In the Agent panel, **Local MCP server** lets Claude Desktop, Claude Code, Cursor or
  any app that speaks MCP edit your open project with SVGcinema's own tools, on that app's own subscription. The
  server only answers this computer. The **API key** way (a chat in the panel with your own key) works as on the
  website.
- **Project thumbnails** on Windows, macOS (Quick Look) and Linux, built in.
- **Update check.** Once a day the app checks whether a newer version is out, and offers to download it
  (Help › Check for updates… to check yourself; you can turn the daily check off there).

## MCP server: let your AI app animate

The desktop app has a **local MCP server** built in, so the AI app you already use can draw, keyframe, morph, rig
and export in SVGcinema, as real layers you can keep editing. No API key is needed in SVGcinema: the AI app uses its
own subscription. The MCP server is only in the desktop app, not in the editor on svgcinema.com.

Works with Claude Desktop, Claude Code, the ChatGPT desktop app and Codex, the Gemini CLI, Grok Build, Cursor,
VS Code with GitHub Copilot, and any app that speaks MCP.

- **Endpoint:** `http://127.0.0.1:39270/mcp` (HTTP transport; another port when it's taken). It answers only this computer, and turns away web
  pages, so web chats can't connect.
- **Claude Code:**

  ```
  claude mcp add --scope user --transport http svgcinema http://127.0.0.1:39270/mcp
  ```

- **Claude Desktop** (`claude_desktop_config.json`):

  ```json
  { "mcpServers": { "svgcinema": { "command": "svgcinema", "args": ["--mcp"] } } }
  ```

  Or in one click, with no settings and no Node.js: open
  [svgcinema.mcpb](https://github.com/asafco83/svgcinema-releases/releases/download/mcp-v1.0.2/svgcinema.mcpb),
  SVGcinema's Claude extension.

- **Other apps:** in SVGcinema, open the Agent panel › **Local MCP server**. It shows the setting for each AI app,
  with the full path on your computer.
- **Optional, with Node.js:** the same line on any computer (it finds SVGcinema by itself):

  ```json
  { "mcpServers": { "svgcinema": { "command": "npx", "args": ["-y", "svgcinema-mcp"] } } }
  ```

  Also in the [MCP Registry](https://registry.modelcontextprotocol.io/) as `io.github.asafco83/svgcinema`.

SVGcinema starts by itself when the AI app first uses it. Each step shows in the Agent panel, and a whole session is
one undo step.

**Tools (60+):**

| Group               | Tools                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------- |
| Look                | `get_scene`, `get_layer`, `list_presets`, `list_assets`, `snapshot`, `seek`                 |
| Draw                | `add_shape`, `import_svg`, `generate_vector`, `generate_image`, `place_image`, `boolean`, `path_op` |
| Arrange and style   | `update_layer`, `group`, `reorder`, `make_mask`, `make_symbol`, `add_filter`, `delete` (asks first) |
| Animate             | `set_keyframes`, `apply_preset`, `set_modifier`, `offset_animation`, `set_marker`           |
| Rig                 | `add_bone`, `pose_bone`, `bind_to_bone`, `add_pins`, `pose_pin`, `set_mesh`                 |
| Sound               | `add_clip`, `update_clip`, `split_clip`, `set_volume_keys`                                  |
| Interactive         | `set_state`, `set_flow`, `set_theme`, `set_token`                                           |
| Project and export  | `set_document`, `set_export`, `open_export`                                                 |

More on the [agent page](https://www.svgcinema.com/agent/#mcp).

## Privacy

The app has no account and counts nothing. Your projects stay on your computer. The only thing it reads from the
internet by itself is the daily update check, a small file on svgcinema.com that says what the newest version is.
An AI model is reached only when you connect one in the Agent panel, and then directly from your computer. See the
[Privacy page](https://www.svgcinema.com/privacy/).

## Support SVGcinema

SVGcinema is free, with no ads. If it helps you, [buy me a coffee](https://ko-fi.com/svgcinema).

Questions, problems or ideas: see the [help](https://www.svgcinema.com/help/) (also inside the app, Shift F1) or get
in touch through [svgcinema.com](https://www.svgcinema.com/).

## License

Proprietary, all rights reserved: see [LICENSE](LICENSE). You may download, install and use the app, and the files
you export with it are yours to use for any purpose, including commercially. Please link to this page rather than
sharing the downloads yourself.

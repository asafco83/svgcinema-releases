# SVGcinema for Windows, macOS and Linux

**SVGcinema** is an editor for animated SVG. Draw or import artwork, animate it on a keyframe timeline, and export
one self-contained animated SVG, a video, a GIF or animated WebP, a Lottie file or still images.

This is the desktop app: the same editor as [svgcinema.com](https://www.svgcinema.com/), in its own window, working
fully offline. This repository only holds the downloads and their release notes; it has no source code.

## Download

The newest version is always on the [**Releases**](https://github.com/asafco83/svgcinema-releases/releases/latest)
page. These links always download the newest version:

| System                                               | Installed                                                                                                                                  | Portable (no installing)                                                                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Windows** 10 and 11 (x64)                          | [SVGcinema-windows-x64-setup.exe](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-windows-x64-setup.exe) | [SVGcinema-windows-x64-portable.zip](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-windows-x64-portable.zip)         |
| **macOS** 11 or later (Apple silicon and Intel)      | [SVGcinema-macos-universal.dmg](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-macos-universal.dmg)     | [SVGcinema-macos-universal-portable.zip](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-macos-universal-portable.zip) |
| **Linux** (x64): Ubuntu 24.04+, Debian 13+, Mint 22+ | [SVGcinema-linux-x64.deb](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-linux-x64.deb)                 | [SVGcinema-linux-x64.AppImage](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-linux-x64.AppImage)                     |
| **Linux** (x64): Fedora 40+, openSUSE…               | [SVGcinema-linux-x64.rpm](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-linux-x64.rpm)                 | [SVGcinema-linux-x64-portable.tar.gz](https://github.com/asafco83/svgcinema-releases/releases/latest/download/SVGcinema-linux-x64-portable.tar.gz)       |

Each release also lists `SHA256SUMS.txt`, to check a download.

### The first start

The downloads aren't signed with a paid certificate yet, so the system warns the first time:

- **Windows:** SmartScreen says “Windows protected your PC”. Choose **More info**, then **Run anyway**. The installer
  installs for you only, with no administrator rights.
- **macOS:** open the .dmg and drag SVGcinema to Applications. The first time, right-click (or Control-click) the
  app and choose **Open**, then **Open** again. (On macOS 15 and later: System Settings › Privacy & Security ›
  **Open Anyway**.)
- **Linux:** install the .deb (`sudo apt install ./SVGcinema-linux-x64.deb`) or .rpm
  (`sudo dnf install ./SVGcinema-linux-x64.rpm`). The AppImage runs as it is: `chmod +x SVGcinema-linux-x64.AppImage`,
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

<div align="center">

<img src="brand/logo.svg" width="96" alt="">

# Inkspect

**Browser tools for working with AI agents.**

Two products in one repository: VS Code Browser, a full Chromium browser in an editor tab with an element picker, drawing, screenshots and agent tools; and the Inkspect extension for Chrome, Edge, Brave and Firefox, which keeps your bookmarks in sync with it.

![VS Code](https://img.shields.io/badge/VS_Code-1.101%2B-1a1b26?style=for-the-badge&logo=visualstudiocode&logoColor=7dcfff&labelColor=292e42) ![Chromium](https://img.shields.io/badge/Chromium-CDP-1a1b26?style=for-the-badge&logo=googlechrome&logoColor=6b8fe0&labelColor=292e42) ![MCP](https://img.shields.io/badge/MCP-tools-1a1b26?style=for-the-badge&logo=modelcontextprotocol&logoColor=c0caf5&labelColor=292e42) ![Firefox](https://img.shields.io/badge/Firefox-too-1a1b26?style=for-the-badge&logo=firefoxbrowser&logoColor=e0af68&labelColor=292e42) ![TypeScript](https://img.shields.io/badge/TypeScript-workspaces-1a1b26?style=for-the-badge&logo=typescript&logoColor=6b8fe0&labelColor=292e42)

[**Features**](#features) &nbsp;·&nbsp; [**Getting started**](#getting-started) &nbsp;·&nbsp; [**How it works**](#how-it-works) &nbsp;·&nbsp; [**Development**](#development)

</div>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Features</h3>
<p align="center">Show an agent exactly what you mean on a page.</p>

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b>A real browser in VS Code</b><br><sub>Tabs, bookmarks, history, downloads, DevTools and Chrome extensions, in an editor tab.</sub></td>
    <td width="33%" align="center" valign="top"><b>Element selector</b><br><sub>Selector, role, styles and the component's source file, copied as Markdown for an agent.</sub></td>
    <td width="33%" align="center" valign="top"><b>Draw and capture</b><br><sub>Draw on a page and capture the area around it; full-page, region and element shots.</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>Agent tools</b><br><sub>Agents drive the browser through VS Code's chat tools, or an MCP server with a token.</sub></td>
    <td align="center" valign="top"><b>Any device</b><br><sub>Test at any resolution or device: pixel ratio, rotation, touch and mobile emulation.</sub></td>
    <td align="center" valign="top"><b>Bookmarks both ways</b><br><sub>The browser extension pairs with VS Code and syncs bookmarks live, in both directions.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Getting started</h3>
<p align="center">Both packaged builds are committed: install them as they are.</p>

```sh
git clone https://github.com/sami999khan999/inkspect.git
code --install-extension inkspect/vscode-extension/release/vscode-browser-0.0.1.vsix
# Chrome, Edge, Brave: chrome://extensions → Developer mode → Load unpacked → browser-extension/release
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">How it works</h3>
<p align="center">Chromium renders, VS Code shows the stream, and both products share one library.</p>

```mermaid
flowchart LR
  C["Chromium (Chrome for Testing)"] -->|CDP screencast| T["Editor tab"]
  T -->|mouse + keys| C
  A["AI agent"] -->|chat tools / MCP| C
  T <-->|bookmarks, live| X["Browser extension"]
```

<table>
  <tr>
    <td width="33%" align="center" valign="top"><b><a href="vscode-extension/README.md">vscode-extension/</a></b><br><sub>VS Code Browser: Chromium downloaded once (about 150 MB), driven over the DevTools Protocol.</sub></td>
    <td width="33%" align="center" valign="top"><b><a href="browser-extension/README.md">browser-extension/</a></b><br><sub>The Inkspect toolbar and the bookmark sync, for Chromium browsers and Firefox.</sub></td>
    <td width="33%" align="center" valign="top"><b>shared/</b><br><sub>Element details, drawing, devices, Copy-for-AI formats and the bookmark merge.</sub></td>
  </tr>
</table>

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Development</h3>
<p align="center">Node 22.12+ and VS Code 1.101+; press <code>F5</code> to try the VS Code extension.</p>

```sh
npm install                  # once, at the root: npm workspaces
npm run build                # every package
npm run typecheck && npm run lint && npm test
npm run test:e2e             # VS Code extension integration tests
npm run test:e2e:browser     # browser extension end-to-end tests
npm run package              # vscode-extension/release/*.vsix (committed)
```

```
vscode-extension/    VS Code Browser: extension host, webview, agent tools
browser-extension/   the Inkspect extension for Chromium browsers and Firefox
shared/              @inkspect/shared, used by both
plans/               plans with phase checklists
brand/               the logo and its renderer
```

<p align="center"><img src="docs/readme/divider.svg" width="100%" height="48" alt=""></p>

<h3 align="center">Inkspect</h3>
<p align="center"><a href="#inkspect">Back to top</a> &nbsp;·&nbsp; <a href="vscode-extension/README.md">VS Code Browser</a> &nbsp;·&nbsp; <a href="browser-extension/README.md">The extension</a> &nbsp;·&nbsp; <a href="https://github.com/sami999khan999/inkspect/issues">Report an issue</a></p>
<p align="center"><sub>Made by <a href="https://github.com/sami999khan999">sami999khan999</a></sub></p>

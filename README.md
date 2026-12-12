<table width="100%">
  <tr>
    <td align="left" width="120">
      <img src="https://assets.opencut.app/branding/symbol.svg" alt="OpenCut Logo" width="100" />
    </td>
    <td align="right">
      <h1>OpenCut</h1>
      <h3 style="margin-top: -10px;">A free and open source video editor for web, desktop, and mobile.</h3>
    </td>
  </tr>
</table>

[![Discord](https://img.shields.io/discord/1386309140057690133?label=Discord&logo=discord&logoColor=fff&color=5865F2&style=flat)](https://discord.gg/zmR9N35cjK)
[![X](https://img.shields.io/badge/follow-%40opencutapp-000?logo=x&logoColor=fff&style=flat)](https://x.com/opencutapp)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)

## Status

**OpenCut is being rewritten from the ground up.** What's coming:

- An Editor API
- First-class third party plugins (made possible by a plugin-first architecture)
- Desktop, mobile, and browser from one codebase (Rust core)
- MCP server (for AI agents)
- Headless mode (automation, batch rendering)
- A scripting tab directly in the editor

You can still find the previous version at [opencut-app/opencut-classic](https://github.com/opencut-app/opencut-classic), which is the one to reach for today. [opencut.app](https://opencut.app) still runs the classic version. The rewrite will live at [new.opencut.app](https://new.opencut.app) until it's ready to take over.

## Development

Install [proto](https://moonrepo.dev/proto) if you haven't already:

**Linux, macOS, WSL:**

```sh
bash <(curl -fsSL https://moonrepo.dev/install/proto.sh)
```

**Windows (PowerShell):**

```powershell
irm https://moonrepo.dev/install/proto.ps1 | iex
```

If shims fail to run, allow local scripts for your user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

From the repo root:

```sh
proto use    # installs the tools pinned in .prototools
```

```sh
moon run web:dev       # localhost:5173
moon run api:dev       # localhost:8787
moon run desktop:dev   # see apps/desktop/README.md
```

### VS Code

Open the repository root in VS Code. After installing the recommended **rust-analyzer** and **CodeLLDB** extensions, run `proto use` and restart VS Code so the tools are on its `PATH`. On Windows, Rust also needs the Visual Studio Build Tools C++ workload and Windows SDK.

- **Build**: `Ctrl+Shift+B` builds the desktop app in release mode. Use **Tasks: Run Task** for `desktop: build (debug)`, `desktop: check`, or `desktop: run (release)`.
- **Debug / run desktop**: select **Desktop: Release (Rust)**, then press `F5` to build and debug, or `Ctrl+F5` to run without debugging. CodeLLDB discovers the Cargo executable, including the Windows `.exe` suffix, automatically. The release build, run, and debug configurations set `CARGO_PROFILE_RELEASE_DEBUG=2` to retain debug symbols with release optimizations; optimized code may skip source lines or optimize away variables.
- **Debug web**: run the `web: install` task once, then select **Web: Debug (Edge)** and press `F5`. This starts Vite at `http://localhost:5173` and opens Edge for client-side breakpoints.
- **Debug API**: run the `api: install` task once, then select **API: Debug (Cloudflare Worker)** and press `F5`. Send a request to `http://127.0.0.1:8787/health` to hit a breakpoint. The API inspector uses port `9230` to avoid the web worker's default inspector port `9229`.

The web and API servers run as background tasks. After stopping a debug session, use **Tasks: Terminate Task** to stop those servers. Web and API builds are also available as `web: build` and `api: build`; the API build is Wrangler's local dry run.

The Worker debugger settings follow [Cloudflare's VS Code guide](https://developers.cloudflare.com/workers/observability/dev-tools/breakpoints/).

## Contributing

We're not set up to take outside contributions yet while the architecture is being designed. If you want to follow along, ask questions, or just hang out, [join the Discord](https://discord.gg/zmR9N35cjK) or [open an issue](https://github.com/opencut-app/opencut/issues).

## Sponsors

OpenCut is supported by companies that believe in open source creator tools.

- [**fal.ai**](https://fal.ai?utm_source=github-opencut&utm_campaign=oss): Generative image, video, and audio models all in one place.

Want your logo here? Reach out at [sponsor@opencut.app](mailto:sponsor@opencut.app).

## License

[MIT](LICENSE)

<p align="center">
  <img src="web/banner.svg" alt="GT4-Revisited For Web" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/release-v1.0-1f5fbf?style=flat-square&labelColor=555" alt="release v1.0">
  <img src="https://img.shields.io/badge/platform-Web%20Browser-1f5fbf?style=flat-square&labelColor=555" alt="platform: web browser">
  <img src="https://img.shields.io/badge/runs%20on-WebAssembly%20%7C%20WebGL2-1f5fbf?style=flat-square&labelColor=555" alt="WebAssembly | WebGL2">
  <img src="https://img.shields.io/badge/browser-Chrome%20%7C%20Chromium%20%7C%20Edge-1f5fbf?style=flat-square&labelColor=555" alt="browser: Chromium-based">
  <img src="https://img.shields.io/badge/license-MIT-1f5fbf?style=flat-square&labelColor=555" alt="license MIT">
  <a href="https://github.com/matt-pulsipher/GT4-revisited"><img src="https://img.shields.io/badge/based%20on-GT4%20Revisited%20v0.1.5-c0182f?style=flat-square&labelColor=1a1f36" alt="based on GT4 Revisited v0.1.5"></a>
  <a href="https://github.com/sxdot/GT3-Revisited-Web"><img src="https://img.shields.io/badge/engine-GT3%20Revisited%20v0.9.4%20(web)-c0182f?style=flat-square&labelColor=1a1f36" alt="engine: GT3 Revisited v0.9.4 (web)"></a>
</p>

<p align="center">
  <a href="https://www.buymeacoffee.com/sxdot"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=sxdot&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="50"></a>
</p>

# GT4-Revisited For Web

[Play GT4 Revisited in your browser](https://www.gtmods.site/gt4/). Bring your own game disc image.

[GT4 Revisited](https://github.com/matt-pulsipher/GT4-revisited), the reimplementation of
*Gran Turismo 4* on GT3 Revisited's engine, compiled to **WebAssembly** so it runs in a web
browser, with WebGL2 graphics. No emulator is involved.

Like the desktop version, it needs a disc image of **your own** copy of the game. Nothing from the
game is included. The game reads your disc on demand in the browser, and it is never uploaded anywhere.

The browser port of the shared engine is [GT3-Revisited For Web](https://github.com/sxdot/GT3-Revisited-Web).
Its README explains in detail how disc reading, threads, rendering and saves work in the browser. This repository
uses that engine (the `engine/gt3r` submodule, branch `gt4r-engine-web`) and adds the GT4-specific parts.

## Quick start

Requirements: the [Emscripten SDK](https://emscripten.org/docs/getting_started/downloads.html), CMake ≥ 3.21,
Python 3, and a Chromium-based browser (Chrome, Chromium, Edge, Brave).

```bash
# 1. Get the code, with the engine submodule
git clone --recurse-submodules https://github.com/sxdot/GT4-Revisited-Web.git
cd GT4-Revisited-Web

# 2. Emscripten (once)
git clone https://github.com/emscripten-core/emsdk.git ~/emsdk
~/emsdk/emsdk install latest && ~/emsdk/emsdk activate latest
source ~/emsdk/emsdk_env.sh

# 3. Configure and build
emcmake cmake -S . -B build-web -DCMAKE_BUILD_TYPE=Release \
  -DGT3R_FETCH_SDL=ON -DGT3R_GLES=ON -DGT4R_BUILD_TESTS=OFF -DGT4R_BUILD_TOOLS=OFF \
  -DCMAKE_C_FLAGS="-pthread -fwasm-exceptions" -DCMAKE_CXX_FLAGS="-pthread -fwasm-exceptions"
cmake --build build-web -j2

# 4. Play locally with your disc image
python3 web/serve.py --iso "/path/to/Gran Turismo 4.iso"
```

Then open **http://localhost:8080/**. Click the page once to enable sound: browsers only allow audio after a click or
key press, and gamepad buttons don't count.

## Hosting it on a server

`web/hosted/index.html` is the page for putting online. Each visitor picks **their own** GT4 ISO,
which is read in their browser through a `blob:` URL and never uploaded. The server holds no game data.

Put these three files in one folder on your server:

```
web/hosted/index.html
build-web/gt4r.js
build-web/gt4r.wasm
```

Serve them over **HTTPS** with the cross-origin isolation headers, or the game's threads can't start.
The page loads `gt4r.js` relative to itself, so it works under a sub-path. An example
[Caddy](https://caddyserver.com/) site serving it at `/gt4/`:

```
example.com {
	redir /gt4 /gt4/ 308
	handle_path /gt4/* {
		root * /srv/gt4web
		header Cross-Origin-Opener-Policy same-origin
		header Cross-Origin-Embedder-Policy require-corp
		file_server
	}
}
```

To upgrade, rebuild and replace `gt4r.js` and `gt4r.wasm` together. Players' saves stay in their own browsers.

## Page options

| Option | Effect |
| --- | --- |
| `?mute=1` | No sound (the audio context stays suspended). |
| `?gldebug=1` | Log every WebGL error the renderer hits, and where (`GT4R_GPU_DEBUG`). |
| `?args=--some-option` | Extra GT4R command-line options, separated by spaces. |

## What this port changes

**In the engine** (`engine/gt3r`, branch `gt4r-engine-web` of
[GT3-Revisited-Web](https://github.com/sxdot/GT3-Revisited-Web)): the same web changes as GT3-Revisited For Web,
applied to the engine commit GT4 Revisited uses. They are reading the disc by URL (`blob:` or HTTP), no
shader warm-up thread, and missing `<cstdlib>` includes.

**In GT4 Revisited:**

| Change | Why |
| --- | --- |
| Window created with `SDL_WINDOW_OPENGL` on the web (`src/gt4r/app/app.cpp`) | Otherwise SDL recreates the window when the GLES renderer starts, and a recreated window on the page's single canvas comes back 1×1, so the screen stays black. |
| OpenGL ES renderer forced on the web | SDL_GPU has no browser backend. Emscripten maps OpenGL ES 3.0 onto WebGL2. |
| GT4's pipeline warm-up thread skipped on the web | WebGL works only on the browser's main thread, so pipelines are built on first use. |
| `GT4R_GPU_DEBUG` environment variable | GL error logging, for the page's `?gldebug=1`. |
| Version check (`src/gt4r/net/version_check.cpp`) | It now compiles for CPUs with no release download, such as WebAssembly. |
| `#include <cstdlib>` in several files | Emscripten's libc++ doesn't pull it in indirectly. |
| Emscripten link options (`CMakeLists.txt`, `if(EMSCRIPTEN)`) | Threads, WebGL2, memory growth and the file system. |

All web-specific code is behind `__EMSCRIPTEN__` / `SDL_PLATFORM_EMSCRIPTEN` / `if(EMSCRIPTEN)`.
Desktop and mobile builds are unchanged.

## Known limitations

- **Chromium-based browsers only** have been tested.
- **Sound needs one click** on the page (the browser's autoplay rule).
- **Online play and update checks** don't work in a browser. The failed connection in the console is harmless.
- **Shader hitches:** without the warm-up threads, each pipeline compiles the first time it is used.
- Only start-up and the first menus have been checked so far.

## About GT4 Revisited

This is a web build of [GT4 Revisited](https://github.com/matt-pulsipher/GT4-revisited) by Matt Pulsipher and
contributors, running on their [GT3 Revisited](https://github.com/matt-pulsipher/GT3-revisited) engine. The game
itself, with its physics, rendering, menus and game modes, is their work. See the upstream project for its status,
known problems and desktop or mobile releases. Its README is also kept here as [docs/GT4R_README.md](docs/GT4R_README.md).

## License

GT4 Revisited is MIT licensed (see `LICENSE`). Gran Turismo is a trademark of Sony Interactive
Entertainment. This project contains no game data and is not affiliated with Sony or Polyphony Digital.

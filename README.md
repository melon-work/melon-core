# melon-core

**English** | [简体中文](./README.zh-CN.md)

Releases of the Melon host program of [Melon Work](https://github.com/melon-work/melon). The host is the back end that does the work: it runs the built-in plugins, loads external plugins, and serves clients such as the desktop app and the web front end over WebSocket.

The host is not open source. This repository publishes its compiled builds only. It contains no source code and no design documents.

## Downloads

Builds are attached to [Releases](https://github.com/melon-work/melon-core/releases). Only Windows x64 builds are published for now.

You do not need a standalone build to use the desktop app: [melon](https://github.com/melon-work/melon/releases) publishes the complete desktop application with the host bundled. Use the builds here when you want to run a host on its own.

## Package contents

Each Release carries `melon-core-<version>-win-x64.zip` and a `.sha256` file next to it. The package is self-contained:

```text
melon-app.exe            the host
config/melon-sys.toml    the default configuration, with comments on the settings you are likely to change
data/                    empty. Accounts and everything else the host stores are created here on first start
logs/                    empty
plugins/                 empty. Put external plugins here, one directory per plugin
```

It is the host alone: no web front end and no plugins are included.

## Running

Unpack the zip and run `melon-app.exe` from its directory. It reads `config/melon-sys.toml` next to the executable, so there is no need to pass `--config`. With the default configuration the host listens on stdio and serves plugin pages over HTTP at http://127.0.0.1:9100.

A front end connects over WebSocket, which is off by default. Turn it on with `melon-app.exe --ws 127.0.0.1:9001`, or by setting `enabled = true` under `[server.websocket]` in the configuration. Leave `listen_addr` empty there to pick a free local port at startup, or set one to fix the port.

On first start the host creates a built-in administrator account named `admin`. The default configuration only listens on 127.0.0.1; change that password before you expose a host to a network.

## Web front end

The host can serve the web front end itself:

1. Build it from [melon-ui](https://github.com/melon-work/melon-ui): run `npm install` in a clone, then `npm run build` inside `melon-web`.
2. Copy the resulting `melon-web/dist` directory into the package as `web/`, so that `web/index.html` sits next to `melon-app.exe`.
3. In `config/melon-sys.toml`, uncomment `web_root = "./web"` under `[server.http]`, and turn on the WebSocket server as described above.
4. Open http://127.0.0.1:9100.

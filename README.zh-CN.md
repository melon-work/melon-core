# melon-core

[English](./README.md) | **简体中文**

[Melon Work](https://github.com/melon-work/melon) 宿主程序的发布仓。宿主是干活的后端：它运行内置插件、加载外部插件，并通过 WebSocket 为桌面端、Web 前端等客户端提供服务。

宿主程序不开源。本仓库只发布编译好的包，不放源码，也不放设计文档。

## 下载

编译好的包挂在 [Releases](https://github.com/melon-work/melon-core/releases)，目前只发布 Windows x64 版本。

使用桌面端不需要单独的宿主：[melon](https://github.com/melon-work/melon/releases) 仓库发布的是自带宿主的完整桌面端程序。需要单独运行一个宿主时，再取这里的包。

## 包的内容

每个 Release 挂着 `melon-core-<版本号>-win-x64.zip` 和旁边的 `.sha256` 文件。包是自包含的：

```text
melon-app.exe            宿主程序
config/melon-sys.toml    默认配置，可能要改的设置都有注释说明
data/                    空目录。账号以及宿主存储的其他数据在首次启动时在这里创建
logs/                    空目录
plugins/                 空目录。外部插件放在这里，每个插件一个目录
```

包里只有宿主：不带 Web 前端，也不带插件。

## 运行

解压后在包目录里运行 `melon-app.exe`。它会读取可执行文件旁边的 `config/melon-sys.toml`，不需要再传 `--config`。默认配置下，宿主监听 stdio，并在 http://127.0.0.1:9100 托管插件页面。

前端通过 WebSocket 连接宿主，而 WebSocket 默认是关闭的。用 `melon-app.exe --ws 127.0.0.1:9001` 打开它，或者把配置里 `[server.websocket]` 的 `enabled` 改成 `true`。`listen_addr` 留空时每次启动随机选一个空闲的本机端口，填上则固定端口。

首次启动时宿主会创建一个名为 `admin` 的内置管理员账号。默认配置只监听 127.0.0.1；要把宿主暴露到网络之前，先改掉这个账号的口令。

## Web 前端

宿主可以自己托管 Web 前端：

1. 从 [melon-ui](https://github.com/melon-work/melon-ui) 构建：克隆后先运行 `npm install`，再在 `melon-web` 里运行 `npm run build`。
2. 把得到的 `melon-web/dist` 目录拷到包里，命名为 `web/`，也就是让 `web/index.html` 与 `melon-app.exe` 并列。
3. 在 `config/melon-sys.toml` 的 `[server.http]` 下取消 `web_root = "./web"` 的注释，并按上面说的打开 WebSocket。
4. 用浏览器打开 http://127.0.0.1:9100。

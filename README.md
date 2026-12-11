# LANShare-PC（C++ 旧版，已归档）

> ⚠️ **本项目已归档，不再维护。** LANShare 的 PC 端已迁移到 Rust 版本，请使用：
> **[fgsq-team/LANShare-PC-Rust](https://github.com/fgsq-team/LANShare-PC-Rust)**
>
> 功能演进、问题修复与发布都在 Rust 仓库进行，本仓库仅作历史存档保留。

LANShare 是一款局域网文件传输与即时通讯工具，在同一局域网内的 Windows、macOS、Linux、Android、iOS 与浏览器之间互传文件、互发消息，全程不经过互联网、不依赖任何服务器。**新用户请直接下载 Rust 版本使用，无需从本仓库构建。**

## 请改用 Rust 版本

- **项目仓库** — [fgsq-team/LANShare-PC-Rust](https://github.com/fgsq-team/LANShare-PC-Rust)
- **下载** — [GitHub Releases](https://github.com/fgsq-team/LANShare-PC-Rust/releases) · 官方网站 [lanshares.com](http://lanshares.com) · QQ 群 `538809905` 群文件
- **安装** — 解压后双击 `LANShare-RS.exe` 即可。单个可执行文件，**不需要 Qt 运行时，也不需要其它系统依赖**
- **与旧版互通** — 新版本同时支持协议 V1~V5，可与本仓库的 C++ 客户端、Android 客户端互相发现并传输，不必所有设备一起升级

### 相比 C++ 版的改进

| 方面 | Rust 版 |
|------|---------|
| 分发 | 一个 exe 跑遍，零系统依赖；C++ 版需随包分发 Qt 运行时 DLL |
| 剪贴板发送 | `Ctrl+V` 直接发送剪贴板里的文件或截图，图片在设备选择对话框里可预览缩略图 |
| 发送状态 | 完成状态落库，重启后不会把已发出的文件显示成「发送失败」 |
| 传输 | V5 断点续传；目录按清单逐项推进，可中途取消，失败可一键重发 |
| 界面 | 自绘 UI，亮 / 暗主题，逻辑与界面分层，不绑定 Qt |

## 旧版（本仓库）

代码保留，可自行构建运行，但不再接受功能更新与缺陷修复。

**依赖**：Qt 6（Core / Gui / Widgets / Network / Sql）+ CMake ≥ 3.22.1 + C++17 编译器

```bash
# Windows（MinGW）
mkdir build && cd build
cmake .. -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
mingw32-make -j

# macOS / Linux
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j
```

若 CMake 找不到 Qt，修改 `CMakeLists.txt` 中对应平台的 `CMAKE_PREFIX_PATH`。

**默认端口**：UDP `4573`（设备发现）、TCP `5856`（文件传输）

**目录结构**

```
LANShare-PC/
├── src/              # 主程序源码（UI、业务逻辑、设备管理）
├── tools/            # 网络工具库（TCP/UDP、编解码等）
├── httpserver/       # 内置 HTTP/WebSocket 服务器
├── web/              # Web 端前端页面（HTML/CSS/JS）
├── zip/              # 压缩/解压库（miniz）
├── icons/ img/ style/  # 图标、图片与 QSS 主题
├── ffmpeg/           # FFmpeg 头文件与库（可选，媒体处理）
└── build-tools/      # 构建辅助工具（资源打包等）
```

使用中遇到问题请到 [Rust 仓库的 Issues](https://github.com/fgsq-team/LANShare-PC-Rust/issues) 反馈，本仓库不再处理。

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 开源。

## 相关链接

- **PC 端（推荐）** — [fgsq-team/LANShare-PC-Rust](https://github.com/fgsq-team/LANShare-PC-Rust)
- **移动端（Android）** — [fgsq-team/LANShare](https://github.com/fgsq-team/LANShare)
- **官方网站** — [lanshares.com](http://lanshares.com)
- **QQ 群** — 538809905

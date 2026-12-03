# NSGo 试点

[English](README.en.md)

用 [NSGo](https://nsgo.dev/) 独立验证 VeneraCat Core 的漫画浏览、网页登录与视频播放流程。Nekularity 和 Nekophage 独立开发。

## 运行

在 Windows 的 PowerShell 中，从仓库根目录构建并启动：

```powershell
go build -o pilot.exe .
.\pilot.exe
```

iOS 模拟器构建、离线验证、播放器契约和 Core 本地联调见[运行与集成](docs/pilot.md)。

## 许可

LGPL-3.0-or-later，附 App Store 例外，见 [LICENSE](LICENSE)。[离线媒体夹具](docs/pilot.md#离线媒体夹具)使用 CC BY 3.0。

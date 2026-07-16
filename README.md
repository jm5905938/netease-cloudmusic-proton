# 网易云音乐 3.1.36 在 Wine/Proton 下的崩溃绕过

> NetEase Cloud Music 3.1.36 crash workaround for Wine/Proton. English documentation: [README_EN.md](README_EN.md)

我尝试在arch上安装网易云音乐，当我使用soda和wine时我遇到了很多问题，并且他们是难以修复的，于是我尝试了proton中运行网易云音乐，在略微修正后得以正常运行。

刚开始我发现在 Arch Linux + Steam Proton 环境中，网易云音乐 Windows 客户端 `3.1.36.205322`（32 位）启动后会在数秒内关闭。

Proton 日志显示，网易云自带的 `winrt_utils.dll` 调用了 Wine 尚未完整实现的 Windows Runtime 媒体接口。接口查询返回 `E_NOINTERFACE` 后，程序随即在 `winrt_utils.dll` 内触发 `0xc0000005` 访问违规。

将 `winrt_utils.dll` 临时改名后，客户端可以正常启动并持续运行。

## 已验证环境

- Arch Linux
- Hyprland / Wayland
- Linux `7.1.3-arch1-3`
- Steam Proton Hotfix `hotfix-20260710`
- 网易云音乐 Windows 版 `3.1.36.205322`，32 

## 崩溃链

1. 加载 `winrt_utils.dll`；
2. 请求 `Windows.Media.Playback.MediaPlayer`；
3. Wine 对相关接口返回 `E_NOINTERFACE`；
4. 请求 `Windows.Media.SystemMediaTransportControls`；
5. Wine 再次返回 `E_NOINTERFACE`；
6. `winrt_utils.dll+0x3156` 发生 `EXCEPTION_ACCESS_VIOLATION`，`eax=0`。

精简后的原始日志见 [`logs/minimal-crash.log`](logs/minimal-crash.log)。

目前最合理的解释是：网易云没有安全处理 WinRT 媒体接口不可用的返回值，随后解引用了空指针。

## 手动绕过

先完全退出网易云，然后找到 Steam Proton 前缀中的安装目录：

```bash
find ~/.local/share/Steam/steamapps/compatdata \
  -type f \
  -path '*/pfx/drive_c/Program Files (x86)/NetEase/CloudMusic/winrt_utils.dll' \
  -print
```

将该 DLL 改名：

```bash
mv \
  "/path/to/CloudMusic/winrt_utils.dll" \
  "/path/to/CloudMusic/winrt_utils.dll.disabled"
```

再从 Steam 启动网易云。

恢复方法：

```bash
mv \
  "/path/to/CloudMusic/winrt_utils.dll.disabled" \
  "/path/to/CloudMusic/winrt_utils.dll"
```

## 自动绕过脚本

复制脚本：

```bash
install -Dm755 scripts/netease-proton-wrapper \
  ~/.local/bin/netease-proton-wrapper
```

Steam → 网易云音乐 → 属性 → 启动选项：

```bash
~/.local/bin/netease-proton-wrapper %command%
```

脚本优先使用 Steam 提供的 `STEAM_COMPAT_DATA_PATH`，找不到时再搜索当前用户的 Steam Proton 前缀。每次启动前，如果更新程序重新放回 `winrt_utils.dll`，脚本会自动将其改名为 `.disabled`。

## 可能受影响的功能

禁用该 DLL 预计会影响 Windows 系统媒体会话集成，例如：

- Windows 系统媒体浮层中的歌曲信息；
- `SystemMediaTransportControls`；
- 部分系统级媒体键或播放状态同步。

它不等同于禁用网易云的播放核心。当前已确认的是：禁用后客户端能够正常启动并保持运行、登录、播放、下载、云盘。桌面歌词、托盘和媒体键等功能未验证。

## 不需要做的事情

针对这个崩溃，以下操作没有解决根因：

- 手工注册 WebView2 COM 类；
- 切换 32 位/64 位 Wine prefix；
- 单纯关闭 GPU；
- 在 Bottles 中直接使用 GE-Proton runner。

不要把 `{D9B3211D-E57F-4426-AAEF-30A806ADD397}` 手工指向 `msedgewebview2.exe`。该 COM 类与本问题的 WebView2 无关。

## 状态

这是兼容性绕过，不是 Wine 补丁。长期修复需要满足至少一个条件：

- Wine 完整实现网易云请求的 WinRT 媒体接口；或
- 网易云在接口不可用时安全降级，而不是继续使用无效对象。

## License

脚本和文档采用 [MIT License](LICENSE)。日志片段仅用于兼容性问题分析。

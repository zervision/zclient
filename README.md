# zclient

zeroo vision 的 Windows 桌面视频客户端，连接 zweb-server 使用。

## 做什么的

登录平台后看平台下的通道，做实时预览、云台控制、录像回放。视频由 libmpv 直接连媒体引擎（ZMS 分发 / ZCS 存储）播放，平台只走信令和控制，不搬运视频。

## 有什么

- 登录与目录：填平台地址和账号，左侧按组织 / 分组树浏览通道
- 实时预览：1×1、2×2、3×3、4×4、1+5 宫格；点通道自动占格，重复点击复用已有格
- 云台控制：8 方向、变倍、速度，经平台透传给设备；不支持云台的通道置灰
- 录像回放：云端录像（ZCS）和设备本地录像（GB28181 设备存储 / ONVIF Profile G）都支持，时间轴拖动，起播和查询失败分开提示
- 抓图、本地 MP4 录制（默认无损 remux，可选烧录水印）、屏显水印
- 画面调节：亮度 / 对比度 / 饱和度 / 色相、去隔行、硬解（d3d11va / cuda / dxva2）

## 优势

- 原生 Windows 客户端（Qt + libmpv），支持硬解和画面调节
- 预览、回放直连媒体引擎，平台不中转，延迟低
- 云端录像和设备本地录像（GB28181、ONVIF Profile G）同一个回放界面，不用切工具
- 多宫格 1×1 到 4×4 / 1+5，点通道自动占格
- 抓图、本地录制、水印、画面调节都在本地完成

## 怎么编译

只支持 Windows x64。

依赖：

- Visual Studio 2019（C++ x64 工具集）
- Qt 5.14.2 MSVC 2019 x64
- libmpv SDK，放在 `3rdpart\mpv-sdk\` 下。DLL 不入库，需要自己准备；重编方法见 `3rdpart\mpv-sdk\BUILD.md`

如果 VS 或 Qt 装的位置和默认不同，改 `build.local.bat` 里的 `VCVARS` 和 `QT_BIN`，然后：

```bat
build.bat
```

脚本会做四件事：qmake + nmake 编译到 `build\`，exe 拷到 `zclient\`，windeployqt 拷 Qt 运行时，再拷 `3rdpart\mpv-sdk\bin\x64\*.dll`。产物是 `zclient\zclient.exe`，整个 `zclient\` 目录可以直接拷到别的机器运行。

## 怎么用

```bat
zclient\zclient.exe
```

登录页填服务器地址（例如 `http://127.0.0.1:18091`）和平台账号。

exe 同目录的 `zclient.ini` 是本地配置：日志、RTSP 传输方式、水印、录制、解码与画面调节、界面，改完重启生效。

开发调试可以用环境变量：`ZP_DEMO=1` 不连服务器、用内置 mock 数据直接进播放器；`ZP_BASE` + `ZP_USER` + `ZP_PASS` 自动登录。

## 目录

- `src/app/` 登录与播放主窗口
- `src/platform/` 平台 API 对接（HTTP 客户端、Web / Mock 实现）
- `src/player/` 视频宫格与播放窗格（libmpv 封装）
- `src/config/`、`src/ui/`、`src/resources/` 配置、界面与资源
- `conf/zclient.ini` 配置模板；`3rdpart/mpv-sdk/` 播放内核 SDK

## 许可

MIT，见 [LICENSE](LICENSE)。Copyright (c) 2026 chenqianwu (Zeroo Vision)。

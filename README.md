# Saturn Orbit
## 土星及土卫系统

一个桌面悬停的土星及做圆周环绕的土星环。

当前公开版本：**v.1.0**

<img width="521" height="356" alt="Saturn" src="https://github.com/user-attachments/assets/56bc57c7-84a3-4023-b1aa-b22b14c3a305" />

<img width="574" height="476" alt="moons" src="https://github.com/user-attachments/assets/33b61387-d353-47a1-81a5-74277fb45181" />

## Function
## 主要功能

- 鼠标拖动土星可移动窗口，窗口置顶。<br>
- 鼠标悬停于土星时，鼠标会有冰气效果、卫星会呈扇形展开，移开后收回。<br>
- 常规状态及鼠标远离土星表面时，卫星会附着在星环上进行环绕运动。<br>
- 卫星只显示名称，例如「土卫六 · Titan」。<br>
- 除土卫八外，点击单颗卫星可触发效果：亮、闪、灭。<br>
- 土卫八为设置，包含当前版本及退出按键。 **v.1.0**。

## Installation
## 安装运行

需要 Node.js、Rust 和 Tauri 2 的系统依赖。

```bash
npm install
npm run tauri:dev
```

macOS 安装包：

```bash
npm run tauri:build
```

Windows 安装包：<br>

解压后直接双击里面的 **Saturn Task Console.exe**，Windows 10 或 11 需要系统里已安装 WebView2：[WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## Note
## 说明

此app仅为桌搭版本，无接口和可编译代码。
需要工程源文件请私信作者。

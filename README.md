# Saturn Orbit

一个透明窗口里的土星。悬停展开卫星，只显示卫星名字。点卫星可以让光晕亮起或闪烁。最后一颗卫星打开设置，里面是版本号和退出。

当前公开版本：**v.1.0**

<img width="848" height="420" alt="saturn" src="https://github.com/user-attachments/assets/7cf80be5-9070-45c9-acd3-533f1b59b565" />

<img width="1036" height="1071" alt="moons" src="https://github.com/user-attachments/assets/19615bd2-6955-440f-a62b-39dc7b327d58" />


## 能做什么

- 拖动土星移动窗口，窗口置顶。
- 悬停后卫星沿扇形展开，移开后收回。
- 卫星只显示名称，例如「土卫六 · Titan」。
- 除最后一颗外，点击切换光晕：亮、闪、灭。
- 最后一颗打开设置。设置里、退出按钮左边是 **v.1.0**。

## 运行

需要 Node.js、Rust 和 Tauri 2 的系统依赖。

```bash
npm install
npm run tauri:dev
```

macOS 安装包：

```bash
npm run tauri:build
```

Windows 安装包需要在 Windows 上构建，或使用带 WebView2 的交叉编译环境。运行时需要 [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。

## 说明

仅为桌搭版本，无接口和工程代码。

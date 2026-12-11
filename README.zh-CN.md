# 音轨提取器

[English](README.md) - **简体中文**

[![前端](https://img.shields.io/badge/%E5%89%8D%E7%AB%AF-%E7%BA%AF%E9%9D%99%E6%80%81-HTML5?logo=html5&logoColor=white)](https://github.com/xia3179679755-ui/video-audio-extractor)
[![处理方式](https://img.shields.io/badge/%E5%A4%84%E7%90%86%E6%96%B9%E5%BC%8F-%E6%B5%8F%E8%A7%88%E5%99%A8%E6%9C%AC%E5%9C%B0%E3%83%BB%E9%9B%B6%E4%B8%8A%E4%BC%A0-success)](https://github.com/xia3179679755-ui/video-audio-extractor)
[![在线使用](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E4%BD%BF%E7%94%A8-GitHub%20Pages-181717?logo=github&logoColor=white)](https://xia3179679755-ui.github.io/video-audio-extractor/)

一个在浏览器**本地**从视频中提取音频的静态网页工具。视频文件不会上传到任何服务器——转码由 [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm) 在浏览器内完成，转换时不需要网络，导出 MP3 / WAV / AAC。

**[👉 直接在线使用](https://xia3179679755-ui.github.io/video-audio-extractor/)**

## 功能特性

- 🎬 **广泛输入格式**：支持 MP4、MOV、MKV、AVI、WebM、FLV、M4V 等常见视频格式
- 🎧 **三种导出格式**：MP3（兼容性最好）、WAV（无损 PCM）、AAC（体积小）
- 🎚️ **质量可选**：MP3/AAC 支持 128 / 192 / 320 kbps 码率；WAV 固定 16-bit PCM 无损
- 🖱️ **拖放操作**：拖放或点选视频文件，实时进度条显示转换进度，可中途取消
- ▶️ **结果预览**：转换完成后可直接在页面内试听，并提供下载按钮
- 🔒 **隐私优先**：所有处理在本地浏览器完成，文件零上传；FFmpeg 转码组件已随仓库内置，离线可用

## 环境要求

- 支持 WebAssembly 的现代浏览器（Chrome、Edge、Firefox、Safari 均可）
- 通过 **HTTP(S)** 访问页面（本地服务器或 GitHub Pages）——**不能直接双击 `index.html`**，file:// 协议无法加载 wasm 模块

## 使用方法

### 方式一：在线使用（推荐）

直接访问 GitHub Pages 部署的页面：

**https://xia3179679755-ui.github.io/video-audio-extractor/**

**操作流程**：① 拖放或选择视频 → ② 选择导出格式与质量 → ③ 点击“提取音频” → ④ 试听并下载。

### 方式二：Windows 一键启动

下载 [`OpenAudioExtractor.bat`](https://github.com/xia3179679755-ui/video-audio-extractor/releases/download/v1.0.1/OpenAudioExtractor.bat)（Release v1.0.1），双击即可在默认浏览器中打开在线页面。

> 该启动文件只是打开 GitHub Pages 地址的快捷方式，需要联网。

### 方式三：本地运行

任意静态文件服务器均可，例如：

```bash
# Python
python -m http.server 8000

# 或 Node.js
npx serve .
```

浏览器访问 `http://localhost:8000` 即可。FFmpeg 运行时（约 32 MB 的 wasm 文件）已包含在 `ffmpeg/` 目录，无需另外下载。

## 部署到 GitHub Pages

1. 将本仓库（或本目录）推送到 GitHub 仓库的默认分支（`main`）。
2. 在仓库 **Settings → Pages** 中选择 **Deploy from a branch**，分支设为 `main`、文件夹设为 `/(root)`。
3. 保存后稍等片刻，GitHub 会提供公开访问链接。

## 用了哪些语言，为什么用

| 语言 | 负责什么 | 为什么用它 |
|---|---|---|
| **JavaScript**（原生，无框架） | 整条流水线：文件校验、拖放处理、调用 FFmpeg、进度上报、取消、下载。 | 页面必须能从任何静态主机直接运行、不需要构建步骤，所以只能选浏览器直接执行的语言。不引入框架意味着你读到的文件就是运行的文件，刷新浏览器就是全部开发循环。 |
| **HTML + CSS** | 拖放区、格式单选组、质量选择器、进度条与结果面板。 | 原生表单控件免费提供正确的语义与键盘行为；CSS 负责深色主题与布局，不需要一行 JavaScript。 |
| **C**（编译到 WASM，第三方） | 真正的转码：解封装、解码、重采样、编码为 MP3 / WAV / AAC。 | 视频编解码是性能敏感的底层代码。把 FFmpeg 编译成 WebAssembly 才让「本地、零上传」的转换成为可能 —— 这正是本工具能承诺文件不离开你机器原因。 |
| **Batch** | 一行 Windows 启动器，打开托管页面。 | 在不发布可执行文件的前提下，让 Windows 用户体验「双击就能用」的唯一方式。 |

### 为什么转码放在 WASM 而不是服务器

上传视频意味着把文件交给陌生人、等它传完、再等结果。把 FFmpeg 放进浏览器彻底消除了上传环节：文件在本地读取、本地转换、结果直接写入磁盘。32 MB 的 wasm 核心随仓库分发，转换时不需要再下载任何东西。

---

## 目录结构

```text
video-audio-extractor/
├── index.html              # 页面结构（拖放区、格式选择、进度与结果面板）
├── app.js                  # 核心逻辑：文件校验、ffmpeg.wasm 调用、进度与下载
├── styles.css               # 页面样式
├── OpenAudioExtractor.bat   # Windows 启动文件（打开 GitHub Pages 页面）
└── ffmpeg/                  # ffmpeg.wasm 0.8.14 本地运行时（含 32 MB wasm 核心）
    ├── ffmpeg.js / util.js        # @ffmpeg/ffmpeg 库文件
    ├── ffmpeg-core.js / .wasm     # 转码核心
    └── 814.ffmpeg.js              # 版本标识文件
```

## 开发者与智能体指引

- **技术栈**：无构建步骤、无依赖管理——原生 HTML/CSS/JS，修改后刷新浏览器即可生效。
- **转码命令**在 `app.js` 的 `extractAudio()` 中组装：`ffmpeg.exec(['-i', input, '-vn', ...编码参数, output])`。
  - MP3 → `libmp3lame` + `-b:a`（取自质量下拉框）
  - AAC → `aac` 编码器 + `-b:a`
  - WAV → `pcm_s16le`（此格式下质量选择框会被禁用）
- **新增导出格式**：在 `app.js` 顶部的 `formatInfo` 对象与 `index.html` 的 radiogroup 中各加一项，并在 `extractAudio()` 的编码分支中处理。
- **wasm 加载路径**：`loadFfmpeg()` 以页面 URL 为基准拼接 `ffmpeg/` 相对路径，因此子路径部署（如 GitHub Pages 项目页）也能正常工作。
- **取消机制**：进度面板的取消按钮调用 `ffmpeg.terminate()` 销毁 worker 后重建实例，注意取消后 `state.ffmpeg` 会被置空。

## 常见问题

| 问题 | 说明 |
| --- | --- |
| 双击 `index.html` 打不开 | 必须通过 HTTP 访问（本地服务器或 GitHub Pages），file:// 无法加载 wasm |
| 转换失败 | 确认视频格式受支持（MP4/MOV/MKV/AVI/WebM/FLV/M4V），或尝试较小的文件 |
| 大文件转换慢 | ffmpeg.wasm 在浏览器内运行，速度不及原生 FFmpeg；请耐心等待或先用工具裁剪片段 |
| 音频没有质量选项 | WAV 为无损 PCM 导出，码率选项仅对 MP3/AAC 生效 |

## 许可

[MIT](LICENSE) © 2026 Lily Sterling

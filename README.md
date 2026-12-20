# RectSolve — 网页框选 AI 解题助手

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Chrome](https://img.shields.io/badge/Chrome-Manifest%20V3-4285f4.svg)](https://developer.chrome.com/docs/extensions/develop/migrate)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7%2B-3178c6.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/build-Vite%206-646cff.svg)](https://vite.dev/)
[![Version](https://img.shields.io/badge/version-1.0.0-informational.svg)](https://github.com/Dream-Tian/RectSolve)

**中文** | [English](README.en.md)

在任意网页上框选一道题，RectSolve 会把截图发给你自己配置的 AI 视觉模型，解答直接流式显示在页面里的悬浮窗中。公式用 KaTeX 渲染，代码带语法高亮，不跳转、不开新标签页，做完一题可以接着框下一题。

RectSolve 是一个 Manifest V3 浏览器扩展。模型服务需要你自己提供，任何 OpenAI 兼容、支持图片输入的接口都可以。

## 功能

- **框选解题**：拖拽框出题目区域即可；开启智能框选后，直接点击题目所在的区块也行。自动适配高分屏的坐标换算。
- **流式解答**：回答边生成边显示，不用等整段输出完。
- **多轮追问**：针对当前这道题继续提问，模型会带着截图和上下文回答。
- **公式与代码**：LaTeX 公式用 KaTeX 渲染，支持 `$…$`、`$$…$$`、`\(...\)`、`\[...\]` 四种写法；代码块用 highlight.js 高亮。
- **历史记录**：侧边栏按时间保存最近的解答和对应截图，点一下即可回看，保留条数可选 5 / 10 / 20 / 50 条。
- **用量统计**：累计与今日的解题数、Token 消耗，并单独列出 Prompt 和 Completion 的用量。
- **可定制**：自定义系统提示词、回答语言、界面语言；浅色 / 深色主题；界面透明度；工具条和侧边栏靠左或靠右。
- **快捷键**：一键开始框选或打开历史记录，组合键可以在浏览器里改。

## 安装

### 环境要求

- Chrome 或其他 Chromium 内核的浏览器（Edge、Brave 等），需要支持 Manifest V3。
- 一个 OpenAI 兼容且支持图片输入的模型服务。
- 从源码构建需要 Node.js 20 及以上和 npm（只构建、不跑测试的话，18 也可以）。

### 从源码构建

```bash
git clone https://github.com/Dream-Tian/RectSolve.git
cd RectSolve
npm install
npm run build
```

构建产物在 `dist/` 目录。

### 加载到浏览器

1. 打开 `chrome://extensions/`。
2. 打开右上角的**开发者模式**。
3. 点击**加载已解压的扩展程序**，选择项目里的 `dist/` 目录。

## 配置模型

首次使用需要先配置模型服务。在浏览器工具栏里右键 RectSolve 图标，选择**选项**：

1. 填写 **API Base URL** 和 **API Key**。Base URL 可以只写域名（如 `https://api.openai.com`），保存时会自动补上 `/v1`。
2. 点击**测试连接**，确认地址和密钥可用。
3. 点击**获取模型列表**，选一个支持图片输入的模型（如 `gpt-4o`）作为默认模型。
4. 点击**授权 API 域名**，允许扩展访问这个接口地址。
5. 点击**保存配置**。

之后想改配置，也可以直接在页面的侧边栏里打开「设置」，改动会自动保存。

## 使用方法

### 解题

1. 点击浏览器工具栏里的 RectSolve 图标，页面边缘会出现工具条。工具条默认在右侧，平时是隐藏的，再点一次图标可以收起。
2. 点击工具条上的**搜题**，或按下快捷键，页面会变暗并进入框选模式。
3. 拖拽框出题目区域后松开鼠标，按 `Esc` 可以取消。开启了智能框选时，也可以直接点击题目所在的区块，扩展会自动选中整个元素。
4. 解答会出现在选区旁边的悬浮窗里，顶部同时显示这次截取的题目截图。

悬浮窗可以拖动、缩放。底部有**复制**按钮和追问输入框，输入后按回车发送；聚焦输入框时还会出现「详细解释」「举个例子」两个快捷追问。解题失败时，悬浮窗会显示原因并提供**重试**按钮。

### 历史记录

点击工具条上的**历史**或按快捷键打开侧边栏。每次解题的首次回答会自动存入历史记录，点击某一条即可在悬浮窗里回看。历史记录只用于查看，回看时不能继续追问。

### 快捷键

| 操作 | macOS | Windows / Linux |
| --- | --- | --- |
| 开始框选 | `⌘ ⇧ S` | `Ctrl + Shift + S` |
| 打开历史记录 | `⌘ ⇧ H` | `Ctrl + Shift + H` |

快捷键不依赖工具条是否显示，任何时候都能用。想换组合键，可以到 `chrome://extensions/shortcuts` 修改，也可以在侧边栏的「设置」里点快捷键旁边的铅笔图标跳转过去。

## 设置项

侧边栏的「设置」页包含以下选项：

| 设置项 | 说明 |
| --- | --- |
| API Base URL / API Key | 模型服务的接口地址和密钥 |
| 模型选择 | 测试连接后，从接口返回的模型列表里选择 |
| 回答语言 | 中文或 English |
| 界面语言 | 中文或 English，首次使用时跟随浏览器语言 |
| 系统提示词 | 自定义 AI 的行为。留空则使用内置的数学解题提示词，按「复述题意、思路、步骤、最终答案、备注」的结构作答 |
| 历史记录数量限制 | 5 / 10 / 20（默认）/ 50 条 |
| 启用智能框选 | 默认开启；关闭后只能拖拽框选 |
| 显示位置 | 工具条和侧边栏靠右（默认）或靠左 |
| 主题 | 浅色（默认）或深色 |
| 界面透明度 | 20% 到 100%，默认 100% |
| 使用统计 | 累计解题、今日解题、首次使用日期 |
| Token 消耗 | 累计与今日的 Token，以及 Prompt / Completion 的拆分 |

## 工作原理

```text
触发框选 → 截取当前可视区域 → 按选区裁剪并压缩 → 发送给模型 → 流式渲染到悬浮窗
```

- 进入框选之前，扩展会先截好当前标签页的图，所以变暗的遮罩不会出现在题目截图里。
- 截图按设备像素比裁剪，最长边缩放到 1536 px 以内，以 JPEG（质量 0.8）编码后随请求发送。
- 请求发往 `{Base URL}/chat/completions`，使用 `Authorization: Bearer <API Key>` 鉴权，以 SSE 流式接收回答。
- 回答按 Markdown 解析，经过 DOMPurify 净化后再渲染，AI 输出的内容不会作为脚本执行。

## 隐私与权限

- **截图只发给你自己配置的模型接口。** 扩展没有自己的服务器；KaTeX、highlight.js 等前端资源全部打包在扩展里，运行时不从 CDN 加载。
- **保存在 `chrome.storage.sync` 的数据**：API 配置（包括 API Key）、默认模型、系统提示词、回答语言、历史条数上限和外观设置。如果浏览器登录了账号并开启了同步，这些数据会随账号在你的设备之间同步。
- **保存在 `chrome.storage.local` 的数据**：历史记录（含题目截图）、解题统计、Token 统计、界面语言。这些只留在本机。
- API Key 以明文形式保存，请不要在公用电脑上配置。

扩展申请的权限：

| 权限 | 用途 |
| --- | --- |
| `<all_urls>`（主机权限） | 在任意网页上显示框选遮罩、悬浮窗、工具条和侧边栏 |
| `activeTab`、`tabs` | 截取当前标签页的可视区域 |
| `scripting` | 页面上还没有扩展脚本时（比如刚重新加载过扩展），点击图标后重新注入 |
| `storage`、`unlimitedStorage` | 保存配置、历史记录和统计 |

## 开发

```bash
npm run dev         # 监听文件变化并持续构建
npm run build       # 生产构建
npm run type-check  # TypeScript 类型检查
npm test            # 运行 Vitest 单元测试
```

改完代码后，到 `chrome://extensions/` 点击扩展卡片上的刷新按钮，重新加载 `dist/` 目录。

## 目录结构

```text
RectSolve/
├── src/
│   ├── background/             # Service Worker
│   │   ├── main.ts             #   消息与快捷键分发、截图缓存、统计累加
│   │   ├── capture.ts          #   截取当前标签页
│   │   ├── cropper.ts          #   按选区裁剪、缩放并转成 JPEG
│   │   ├── apiClient.ts        #   调用 /chat/completions
│   │   └── __tests__/
│   ├── content/                # 注入网页的脚本
│   │   ├── main.ts             #   入口：组装各组件，响应快捷键和设置变化
│   │   ├── selection.ts        #   框选遮罩与智能框选
│   │   ├── floatingWindow.ts   #   解答悬浮窗（Shadow DOM）
│   │   ├── historySidebar.ts   #   历史记录与设置侧边栏
│   │   ├── actionButtons.ts    #   页面边缘的工具条
│   │   ├── renderer.ts         #   Markdown 渲染：公式保护、HTML 净化、代码高亮
│   │   └── katexBridge.ts      #   在页面主环境中调用 KaTeX
│   ├── options/                # 独立的选项页
│   ├── utils/                  # 配置读写、多语言
│   ├── types/                  # 类型定义
│   └── assets/                 # 图标
├── manifest.json               # Manifest V3 配置
├── vite.config.ts
└── dist/                       # 构建产物（加载这个目录）
```

## 已知限制

- 只能截取当前可视区域，需要滚动才能看全的长题目得分几次框选。
- 依赖网页可截图、可注入脚本，`chrome://` 页面和 Chrome 网上应用店等受保护页面无法使用。
- 模型必须支持图片输入，纯文本模型不可用。
- Base URL 需要是以 `/v1` 结尾的 OpenAI 兼容接口。不以 `/v1` 结尾的地址会被自动追加 `/v1`，路径是 `/v4` 之类写法的服务暂时用不了。
- 代码高亮内置 JavaScript、TypeScript、Python、HTML/XML、CSS、JSON、Bash、Markdown，其他语言按纯文本显示。
- Token 统计依赖接口在流式响应里返回用量信息，不返回的服务商不会累计。
- 历史记录只在本机保存，不支持搜索、删除单条或导出。
- 界面语言切换目前覆盖主要标签和悬浮窗文案，部分设置项仍是中文。
- 只适配了 Chromium 内核的浏览器，没有适配 Firefox。

## 许可证

本项目基于 [MIT License](LICENSE) 开源，Copyright (c) 2026 Dream-Tian。

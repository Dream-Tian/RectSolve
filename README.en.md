# RectSolve — AI Problem Solver for Any Webpage

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Chrome](https://img.shields.io/badge/Chrome-Manifest%20V3-4285f4.svg)](https://developer.chrome.com/docs/extensions/develop/migrate)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7%2B-3178c6.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/build-Vite%206-646cff.svg)](https://vite.dev/)
[![Version](https://img.shields.io/badge/version-1.0.0-informational.svg)](https://github.com/Dream-Tian/RectSolve)

[中文](README.md) | **English**

Select a problem on any webpage and RectSolve sends the screenshot to a vision model you configure yourself, then streams the solution into a floating window right on the page. Formulas are rendered with KaTeX, code is syntax-highlighted, and nothing opens a new tab, so you can move straight on to the next problem.

RectSolve is a Manifest V3 browser extension. You bring your own model service: any OpenAI-compatible API that accepts image input will work.

## Features

- **Select to solve**: drag a box around the problem, or just click the block it sits in when smart selection is on. High-DPI screens are handled automatically.
- **Streaming answers**: the solution appears as it is generated, with no wait for the full response.
- **Follow-up questions**: keep asking about the current problem, and the model answers with the screenshot and the conversation so far.
- **Formulas and code**: LaTeX is rendered with KaTeX (`$…$`, `$$…$$`, `\(...\)`, `\[...\]`), and code blocks are highlighted with highlight.js.
- **History**: the sidebar keeps your recent solutions together with their screenshots. Click one to read it again. Choose to keep 5 / 10 / 20 / 50 entries.
- **Usage statistics**: problems solved and tokens used, today and in total, with Prompt and Completion counted separately.
- **Customizable**: system prompt, answer language and interface language; light / dark theme; UI opacity; toolbar and sidebar on the left or the right.
- **Keyboard shortcuts**: start a selection or open the history with a single keypress. The key combinations can be changed in the browser.

## Installation

### Requirements

- Chrome or another Chromium-based browser (Edge, Brave, etc.) with Manifest V3 support.
- An OpenAI-compatible model service that accepts image input.
- To build from source, Node.js 20 or later and npm (Node 18 is enough if you only build and never run the tests).

### Build from source

```bash
git clone https://github.com/Dream-Tian/RectSolve.git
cd RectSolve
npm install
npm run build
```

The build output is written to `dist/`.

### Load it in the browser

1. Open `chrome://extensions/`.
2. Turn on **Developer mode** in the top right.
3. Click **Load unpacked** and select the `dist/` directory in the project.

## Set up a model

Before the first use, configure the model service. Right-click the RectSolve icon in the browser toolbar and choose **Options**. The options page is in Chinese; the English meaning of each button is given here.

1. Fill in **API Base URL** and **API Key**. The base URL can be just the domain (for example `https://api.openai.com`); `/v1` is appended automatically when you save.
2. Click **测试连接** (Test connection) to confirm that the address and key work.
3. Click **获取模型列表** (Fetch model list) and pick a model that accepts image input (such as `gpt-4o`) as the default.
4. Click **授权 API 域名** (Grant API domain access) to let the extension reach that endpoint.
5. Click **保存配置** (Save).

To change the configuration later, you can also open the **Settings** tab of the on-page sidebar. Changes there are saved automatically.

## Usage

### Solving a problem

1. Click the RectSolve icon in the browser toolbar. A toolbar appears at the edge of the page. It sits on the right by default and stays hidden until you click the icon; click the icon again to hide it.
2. Click **搜题** (Solve) on the toolbar, or press the shortcut. The page dims and selection mode starts.
3. Drag a box around the problem and release the mouse. Press `Esc` to cancel. With smart selection on, you can also just click the block the problem is in, and the whole element is selected.
4. The solution appears in a floating window next to your selection, with the captured screenshot shown at the top.

The floating window can be dragged and resized. At the bottom are a **Copy** button and a follow-up input; press Enter to send. When the input has focus, two quick prompts appear: **详细解释** (explain in more detail) and **举个例子** (give an example). If a request fails, the window shows the reason and offers a **Retry** button.

### History

Click **历史** (History) on the toolbar or press the shortcut to open the sidebar. The first answer to each problem is saved automatically; click an entry to read it again in the floating window. History is view-only, so you can't follow up from a saved entry.

### Keyboard shortcuts

| Action | macOS | Windows / Linux |
| --- | --- | --- |
| Start selection | `⌘ ⇧ S` | `Ctrl + Shift + S` |
| Open history | `⌘ ⇧ H` | `Ctrl + Shift + H` |

The shortcuts work whether or not the toolbar is visible. To change them, go to `chrome://extensions/shortcuts`, or click the pencil icon next to a shortcut in the sidebar's **Settings** tab.

## Settings

The sidebar's **Settings** tab contains the following options. Some labels are Chinese-only, so the Chinese wording is listed alongside.

| Setting | Description |
| --- | --- |
| API Base URL / API Key | Endpoint and key of the model service |
| Model (模型选择) | Pick from the models returned by the endpoint after a successful connection test |
| Answer language (回答语言) | Chinese or English |
| Interface language (界面语言) | Chinese or English; starts out following the browser language |
| System prompt (系统提示词) | Customize how the AI behaves. Leave it empty to use the built-in math prompt, which asks for a restatement of the problem, an approach, the steps, a final answer and notes. |
| History limit (历史记录数量限制) | 5 / 10 / 20 (default) / 50 entries |
| Smart selection (启用智能框选) | On by default; when off, you can only drag a box |
| Position (显示位置) | Toolbar and sidebar on the right (default) or on the left |
| Theme (主题) | Light (default) or dark |
| UI opacity (界面透明度) | 20% to 100%, 100% by default |
| Usage statistics (使用统计) | Problems solved in total and today, and the date of first use |
| Token usage (Token 消耗) | Tokens in total and today, with Prompt / Completion counted separately |

## How it works

```text
Start selection → capture the visible area → crop and compress → send to the model → stream into the floating window
```

- The extension captures the current tab before the selection overlay appears, so the dimmed overlay never shows up in the screenshot.
- The screenshot is cropped using the device pixel ratio, scaled so that its longest side is at most 1536 px, and sent as JPEG (quality 0.8).
- The request goes to `{Base URL}/chat/completions` with `Authorization: Bearer <API Key>`, and the answer arrives as an SSE stream.
- The answer is parsed as Markdown and sanitized with DOMPurify before rendering, so AI output is never executed as script.

## Privacy and permissions

- **Screenshots go only to the model endpoint you configure.** The extension has no server of its own. KaTeX, highlight.js and the other front-end libraries are bundled with it, and nothing is loaded from a CDN at runtime.
- **Stored in `chrome.storage.sync`**: API settings (including the API key), the default model, system prompt, answer language, history limit and appearance settings. If you are signed in to the browser with sync turned on, this data syncs across your devices with your account.
- **Stored in `chrome.storage.local`**: history (with screenshots), solve statistics, token statistics and the interface language. This stays on the machine.
- The API key is stored in plain text, so avoid configuring it on a shared computer.

Permissions requested by the extension:

| Permission | Used for |
| --- | --- |
| `<all_urls>` (host permission) | Showing the selection overlay, floating window, toolbar and sidebar on any webpage |
| `activeTab`, `tabs` | Capturing the visible area of the current tab |
| `scripting` | Re-injecting the content script on pages that don't have it yet (for example right after the extension is reloaded) |
| `storage`, `unlimitedStorage` | Saving settings, history and statistics |

## Development

```bash
npm run dev         # watch for changes and rebuild
npm run build       # production build
npm run type-check  # TypeScript type checking
npm test            # run the Vitest unit tests
```

After changing the code, click the reload button on the extension card in `chrome://extensions/` to reload `dist/`.

## Project structure

```text
RectSolve/
├── src/
│   ├── background/             # Service Worker
│   │   ├── main.ts             #   message and shortcut dispatch, screenshot cache, statistics
│   │   ├── capture.ts          #   capture the current tab
│   │   ├── cropper.ts          #   crop, scale and convert to JPEG
│   │   ├── apiClient.ts        #   calls to /chat/completions
│   │   └── __tests__/
│   ├── content/                # scripts injected into webpages
│   │   ├── main.ts             #   entry point: wires up the components, reacts to shortcuts and settings
│   │   ├── selection.ts        #   selection overlay and smart selection
│   │   ├── floatingWindow.ts   #   solution window (Shadow DOM)
│   │   ├── historySidebar.ts   #   history and settings sidebar
│   │   ├── actionButtons.ts    #   toolbar at the edge of the page
│   │   ├── renderer.ts         #   Markdown rendering: math protection, HTML sanitizing, code highlighting
│   │   └── katexBridge.ts      #   runs KaTeX in the page's main world
│   ├── options/                # standalone options page
│   ├── utils/                  # settings storage, i18n
│   ├── types/                  # type definitions
│   └── assets/                 # icons
├── manifest.json               # Manifest V3 configuration
├── vite.config.ts
└── dist/                       # build output (load this directory)
```

## Known limitations

- Only the visible area can be captured, so a problem that needs scrolling to read has to be selected in several passes.
- The page must allow screenshots and script injection. `chrome://` pages, the Chrome Web Store and other protected pages can't be used.
- The model must accept image input; text-only models don't work.
- The base URL must be an OpenAI-compatible endpoint ending in `/v1`. Any other address has `/v1` appended automatically, so services on paths such as `/v4` don't work for now.
- Syntax highlighting is bundled for JavaScript, TypeScript, Python, HTML/XML, CSS, JSON, Bash and Markdown. Other languages are shown as plain text.
- Token statistics depend on the endpoint reporting usage in the stream; providers that don't send it won't be counted.
- History is stored on the machine only, with no search, per-entry delete or export.
- The interface language switch currently covers the main labels and the floating window; some settings are still Chinese-only.
- Only Chromium-based browsers are supported. There is no Firefox support.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Dream-Tian.

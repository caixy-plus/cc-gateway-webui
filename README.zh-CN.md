<div align="center">

<h1>cc-gateway WebUI</h1>

<p><strong>内嵌于 cc-gateway 的浏览器控制台与实时对话界面</strong></p>

<p>基于 React 18、TypeScript、Vite 5 与 Tailwind CSS v4 构建，提供流式 Markdown / ANSI 渲染、多会话切换、设备配对审批及远程目录管理。</p>

<p>
  <img src="https://img.shields.io/badge/Stack-React_18_%2B_TypeScript-61DAFB?style=flat-square" alt="React 18 + TypeScript" />
  <img src="https://img.shields.io/badge/Build-Vite_5_%2B_Tailwind_v4-646CFF?style=flat-square" alt="Vite 5 + Tailwind CSS v4" />
  <a href="https://github.com/caixy-plus/cc-gateway"><img src="https://img.shields.io/badge/Companion-cc--gateway-7c3aed?style=flat-square" alt="Companion: cc-gateway" /></a>
  <img src="https://img.shields.io/badge/E2E-Playwright-2EAD33?style=flat-square" alt="Playwright E2E" />
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#开发者参考">开发者参考</a> ·
  <a href="#社区与关联项目">社区与关联项目</a>
</p>

</div>

---

## 核心亮点

- **流式 Markdown 与 ANSI 渲染** — 集成 `streamdown`、`@streamdown/code` 与自定义 ANSI 终端色彩解析（`MessageMarkdown`、`ansi.ts`），流畅呈现智能体输出与代码块。
- **多会话与模型即时切换** — 支持多工作区会话列表、新建会话控制（`SessionList`、`StartSessionControls`）以及交互式模型选择器（`ModelPickerBubble`）。
- **文件附件与剪贴板直贴** — 支持文件上传气泡与剪贴板文件/图片直贴发送（`FileAttachmentBubble`、`clipboardFiles.ts`）。
- **设备配对审批与令牌鉴权** — 提供 IM 新聊天配对审批弹窗（`PairingModal`）与访问令牌登录页（`TokenPage`）。
- **网关设置、目录浏览与中英双语** — 内置远程目录选择器（`DirModal`）、飞书/Telegram 平台设置（`PlatformsModal`）、全局配置面板（`SettingsModal`）、中英双语切换与明暗主题切换。

---

## 快速上手

### 本地开发与嵌入后端（`Node.js 20+`）

```bash
# 1. 与 cc-gateway 并排克隆仓库并安装依赖
git clone https://github.com/caixy-plus/cc-gateway-webui.git
cd cc-gateway-webui
npm install

# 2. 启动 Vite 开发服务器（http://localhost:5173）
npm run dev

# 3. 构建生产产物并同步至同级 ../cc-gateway/webui/dist
npm run build:embed

# 4. 运行 Playwright 端到端测试（需先在 http://127.0.0.1:17534 启动 cc-gateway）
npm run test:e2e
```

> [!TIP]
> 执行 `npm run build:embed` 会先运行 `tsc && vite build`，随后通过 `scripts/copy-to-backend.mjs` 将静态产物同步到 `../cc-gateway/webui/dist`，以便 Rust 主程序打包嵌入。

---

## 开发者参考

<details>
<summary><b>目录结构</b></summary>

```text
cc-gateway-webui/
├── e2e/                     # Playwright 端到端测试套件
├── scripts/
│   └── copy-to-backend.mjs  # 将 dist/ 复制到同级 ../cc-gateway/webui/dist
├── src/
│   ├── api/client.ts        # 对接 cc-gateway 守护进程的 HTTP / WebSocket 客户端
│   ├── components/          # ChatArea、SessionList、ModelPickerBubble、DirModal、
│   │                        # PairingModal、PlatformsModal、SettingsModal、TokenPage
│   ├── hooks/useTheme.ts    # 明暗主题持久化 Hook
│   ├── i18n/                # 英文与简体中文语言包
│   ├── types/index.ts       # TypeScript 类型定义
│   └── utils/               # ANSI 解析、剪贴板文件、附件常量与配置标准化工具
├── playwright.config.ts     # 默认测试地址 http://127.0.0.1:17534
└── vite.config.ts
```

</details>

<details>
<summary><b>NPM 脚本说明</b></summary>

| 脚本 | 说明 |
| :--- | :--- |
| `npm run dev` | 在 `5173` 端口启动 Vite 开发服务器 |
| `npm run build` | 执行 `tsc` 类型检查并构建生产产物到 `dist/` |
| `npm run build:embed` | 构建并将 `dist/` 复制到 `../cc-gateway/webui/dist` |
| `npm run preview` | 本地预览生产静态资源 |
| `npm run test:e2e` | 对运行中的 `cc-gateway`（`127.0.0.1:17534`）运行 Playwright 测试 |

</details>

---

## 社区与关联项目

- 关联主仓库：[caixy-plus/cc-gateway](https://github.com/caixy-plus/cc-gateway)
- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/cc-gateway-webui/issues)

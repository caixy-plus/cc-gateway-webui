<div align="center">

<h1>cc-gateway WebUI</h1>

<p><strong>Browser Dashboard &amp; Live Chat Interface Embedded in cc-gateway</strong></p>

<p>Built with React 18, TypeScript, Vite 5, and Tailwind CSS v4 — providing streaming Markdown/ANSI chat, multi-session switching, device pairing approval, and remote directory controls.</p>

<p>
  <img src="https://img.shields.io/badge/Stack-React_18_%2B_TypeScript-61DAFB?style=flat-square" alt="React 18 + TypeScript" />
  <img src="https://img.shields.io/badge/Build-Vite_5_%2B_Tailwind_v4-646CFF?style=flat-square" alt="Vite 5 + Tailwind CSS v4" />
  <a href="https://github.com/caixy-plus/cc-gateway"><img src="https://img.shields.io/badge/Companion-cc--gateway-7c3aed?style=flat-square" alt="Companion: cc-gateway" /></a>
  <img src="https://img.shields.io/badge/E2E-Playwright-2EAD33?style=flat-square" alt="Playwright E2E" />
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#for-developers">For Developers</a> ·
  <a href="#community">Community</a>
</p>

</div>

---

## Highlights

- **Streaming Markdown & ANSI Rendering** — Renders rich agent responses in real time using `streamdown`, `@streamdown/code`, and custom ANSI escape sequence formatting (`MessageMarkdown`, `ansi.ts`).
- **Multi-Session & Model Management** — Create, switch, and resume per-directory sessions (`SessionList`, `StartSessionControls`) with interactive provider/model selection (`ModelPickerBubble`).
- **File Attachments & Clipboard Paste** — Attach local files or paste clipboard images directly into the chat composer (`FileAttachmentBubble`, `clipboardFiles.ts`).
- **Device Pairing & Access Control** — Approve or reject newly paired IM chats (`PairingModal`) and authenticate dashboard sessions via access tokens (`TokenPage`).
- **Unified Gateway & Bot Settings** — Browse remote workspace folders (`DirModal`), configure Feishu/Telegram platforms (`PlatformsModal`), and tune gateway preferences (`SettingsModal`) with bilingual `EN / 中文` i18n and theme toggling.

---

## Quick Start

### Local Development & Backend Embedding (`Node.js 20+`)

```bash
# 1. Clone alongside cc-gateway and install dependencies
git clone https://github.com/caixy-plus/cc-gateway-webui.git
cd cc-gateway-webui
npm install

# 2. Start Vite dev server (http://localhost:5173)
npm run dev

# 3. Build production bundle and copy into sibling ../cc-gateway/webui/dist
npm run build:embed

# 4. Run Playwright E2E tests (requires cc-gateway daemon on http://127.0.0.1:17534)
npm run test:e2e
```

> [!TIP]
> Running `npm run build:embed` executes `tsc && vite build` and invokes `scripts/copy-to-backend.mjs` to replace `../cc-gateway/webui/dist` cleanly before compiling the Rust binary.

---

## For Developers

<details>
<summary><b>Project Structure</b></summary>

```text
cc-gateway-webui/
├── e2e/                     # Playwright end-to-end tests
├── scripts/
│   └── copy-to-backend.mjs  # Copies dist/ into sibling ../cc-gateway/webui/dist
├── src/
│   ├── api/client.ts        # HTTP / WebSocket client against cc-gateway daemon
│   ├── components/          # ChatArea, SessionList, ModelPickerBubble, DirModal,
│   │                        # PairingModal, PlatformsModal, SettingsModal, TokenPage
│   ├── hooks/useTheme.ts    # Light / dark theme persistence
│   ├── i18n/                # Built-in English & Simplified Chinese locales
│   ├── types/index.ts       # Shared TypeScript interfaces
│   └── utils/               # ANSI parser, clipboard files, file attachments, normalization
├── playwright.config.ts     # Targets http://127.0.0.1:17534
└── vite.config.ts
```

</details>

<details>
<summary><b>NPM Scripts</b></summary>

| Script | Description |
| :--- | :--- |
| `npm run dev` | Start Vite dev server on port `5173` |
| `npm run build` | Typecheck (`tsc`) and build production assets to `dist/` |
| `npm run build:embed` | Build and sync `dist/` into `../cc-gateway/webui/dist` |
| `npm run preview` | Preview built static assets locally |
| `npm run test:e2e` | Run Playwright suite against a running `cc-gateway` daemon (`127.0.0.1:17534`) |

</details>

---

## Community

- Companion gateway repository: [caixy-plus/cc-gateway](https://github.com/caixy-plus/cc-gateway)
- Feedback and bug reports: [GitHub Issues](https://github.com/caixy-plus/cc-gateway-webui/issues)

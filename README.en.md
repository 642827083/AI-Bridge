<p align="center">
  <img src="assets/readme-banner.webp" alt="Ai Bridge: send selected card content, handwriting, and prompts to an AI website draft" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/AI-Bridge/releases/latest"><img alt="Release 1.0.5" src="https://img.shields.io/badge/release-v1.0.5-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.5.0+" src="https://img.shields.io/badge/MarginNote-4.5.0%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<h1 align="center">Ai Bridge</h1>

**Ai Bridge** is a MarginNote extension that adds selected card text and images, saved handwriting, and prompts to a draft in DeepSeek, Doubao, ChatGPT, or Gemini. Save a workflow to reuse the same setup, then review and send the draft yourself.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Four AI websites** | DeepSeek, Doubao, ChatGPT, and Gemini each have their own page. Pages load on first use and retain their state and unsent drafts when you switch. DeepSeek and Doubao appear by default. |
| **Card content and handwriting** | Choose content from a single card and optionally add saved mind-map or card handwriting. Text retains Markdown and formulas. Card images come first, and duplicate images are added once. |
| **Workflow library** | Save up to 20 workflows with a target website, card entries, a handwriting source, and a prompt. Workflows can be duplicated, reordered, imported, and exported in batches as JSON. |
| **Focus Switch integration** | Choose a workflow from **Ask AI** in a compatible version of Focus Switch. Ai Bridge opens the workflow's selected website and prepares the draft. |
| **Refresh protection** | Refresh reloads only the active website. The extension checks for unsent content first and pauses refresh during an upload. |

## 🚀 Installation

1. Use **MarginNote 4.5.0 or later** and turn on **Allow uncertified extensions** in the extension settings.
2. Download the latest **.mnaddon** from [GitHub Releases](https://github.com/642827083/AI-Bridge/releases/latest), open it with MarginNote, and follow the prompts.
3. Enable **Ai Bridge** in your current immersive scene template. Open the extension and sign in to the AI website you want to use. Reading full cards and images requires a **MarginNote 5** version with the official media interfaces.

## 🧭 Quick reference

| To do this | Use these controls |
| --- | --- |
| **Create a workflow** | Go to **Settings → Workflows** and create a workflow. Choose a target website, card entries, a handwriting source, and a prompt. A workflow can also contain just a prompt. |
| **Add card content to the active website** | Select a single mind-map card and choose a workflow from the active website's top toolbar. This menu adds content to the current website. Review the draft before sending. |
| **Start from Focus Switch** | Choose a workflow from **Ask AI** in Focus Switch. This entry point opens the website configured for the workflow. |
| **Choose which website tabs appear** | Select the sites you want under **Settings → About → Top Navigation**. Keep at least one website enabled. |
| **Back up or import workflows** | Use the JSON import or export commands in the workflow library. Import shows a preview, renames duplicates, and appends workflows after confirmation. |

## 🔒 Data and limitations

- Sign in to each AI website directly in the extension. No API key or MN Utils is required. The websites manage sign-in sessions. Executing a workflow hands the selected card content and images to the target website. Cards are accessed read-only.
- A workflow reads one card at a time. A batch supports up to five images totaling 10 MiB. Card text is limited to 180,000 characters and the added prompt to 10,000. Websites may impose their own limits.
- Handwriting comes from saved media associated with the selected card. Exit handwriting mode first so the strokes are saved. If an upload fails, check the website's attachment list before retrying.
- Exported workflow JSON contains settings and prompts. Actual card content and handwriting images are excluded. Websites can change how their editors and attachments work.

## 🛠 Development

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

The development build creates `Ai Bridge Test.mnaddon`. The release build creates `Ai Bridge-v<version>.mnaddon` and stops if the installer already exists. Website adapters live in `web/src/` and share [composer-bridge.js](web/src/composer-bridge.js). Media access and attachment uploads still need to be verified in MarginNote on a device and on signed-in websites.

## 🙏 Acknowledgments

- [mn-docs](https://mn-docs.museday.top), the community-maintained MarginNote extension API documentation.
- The MarginNote team and the [MarginNote Chinese community](https://bbs.marginnote.com.cn).

## 📄 License

[Noncommercial License](LICENSE) © 2026 [Joe233333](https://github.com/642827083).

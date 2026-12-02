<p align="center">
  <img src="assets/readme-banner.webp" alt="Ai Bridge：把卡片图文、手写和提示词加入 AI 网页草稿" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="非商业许可" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/AI-Bridge/releases/latest"><img alt="正式版 1.0.5" src="https://img.shields.io/badge/release-v1.0.5-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.5.0+" src="https://img.shields.io/badge/MarginNote-4.5.0%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<h1 align="center">Ai Bridge</h1>

**Ai Bridge** 是一个 MarginNote 插件，可将选中卡片的图文、已保存的手写图片和提示词加入 DeepSeek、豆包、ChatGPT 或 Gemini 的网页草稿。在设置里保存工作流，下次就能用同一套配置准备提问。内容加入草稿后，由你检查并发送。

## ✨ 功能

| 功能 | 说明 |
| --- | --- |
| **四个 AI 网页** | DeepSeek、豆包、ChatGPT 和 Gemini 使用独立页面，首次打开时才加载，切换保留页面和未发送草稿。默认显示 DeepSeek 和豆包，可在设置中更改。 |
| **卡片图文和手写** | 按工作流选择单张卡片的内容条目，可附加已保存的脑图或卡片手写。文字保留 Markdown 和公式，卡片图片排在手写之前，重复图片只添加一次。 |
| **工作流库** | 最多保存 20 个工作流，每个可以设置目标网站、卡片条目、手写来源及提示词。支持复制、排序，以及用 JSON 批量导入和导出。 |
| **Focus Switch 联动** | 在支持联动的 Focus Switch 中，从「问 AI」选择工作流，Ai Bridge 会打开工作流指定的网页并准备草稿。 |
| **网页刷新保护** | 刷新只重载当前网页。检测到未发送内容时会先提示，上传处理中暂不刷新。 |

## 🚀 安装

1. 使用 **MarginNote 4.5.0 或以上**。在扩展设置中开启「允许未认证的扩展」。
2. 从 [GitHub Releases](https://github.com/642827083/AI-Bridge/releases/latest) 下载最新 **.mnaddon**，用 MarginNote 打开并按提示安装。
3. 在当前沉浸式场景模板的插件列表中启用 **Ai Bridge**，打开插件并登录要使用的 AI 网站。完整卡片和图片读取需要支持官方媒体接口的 **MarginNote 5** 版本。

## 🧭 用法速查

| 我要做什么 | 在哪里操作 |
| --- | --- |
| **创建工作流** | 打开「设置 → 工作流」，点击「新增工作流」。选择目标网站、卡片条目、手写来源和提示词，再保存。也可以建一个只包含提示词的工作流。 |
| **把卡片内容加入当前网页** | 在脑图单选卡片，从当前 AI 网页顶栏的工作流菜单选择配置。顶栏菜单把内容加入当前打开的网页，检查草稿后自行发送。 |
| **从 Focus Switch 发起** | 在 Focus Switch 的「问 AI」菜单选择工作流。通过这个入口发起时，Ai Bridge 会打开配置指定的网站。 |
| **调整顶部网站页签** | 在「设置 → 关于插件 → 顶部导航」勾选要显示的网页。至少保留一个。 |
| **备份或导入工作流** | 从工作流库顶部的「导入／导出」使用 JSON 文件。导入前可预览，重名会自动调整，确认后追加到现有列表。 |

## 🔒 数据与限制

- 在插件内直接登录各网站，无需 API Key 或 MN Utils。登录态由网页管理。执行工作流时，选中的卡片内容和图片会交给当前目标网站，原卡片保持只读。
- 一次读取一张卡片。每批最多 5 张图片，合计 10 MiB。卡片文字最多 18 万字符，提示词最多 1 万字符。网站可能有自己的限制。
- 手写读取使用选中卡片关联的已保存媒体。开始前先退出手写编辑，确保要用的笔迹已保存。若上传失败，先检查网页里的附件再重试。
- 导出的工作流 JSON 包含设置和提示词，不含实际卡片内容或手写图。各网站的输入区和附件流程可能随网页改版而变化。

## 🛠 开发

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

开发构建生成 `Ai Bridge Test.mnaddon`。正式构建生成 `Ai Bridge-v<版本号>.mnaddon`，同名包存在时停止。各网站适配位于 `web/src/`，共用传输逻辑见 [composer-bridge.js](web/src/composer-bridge.js)。媒体读取和实际附件上传仍需在 MarginNote 真机及登录后的网页验证。

## 🙏 致谢

- [mn-docs](https://mn-docs.museday.top)——社区维护的 MarginNote 插件 API 文档。
- MarginNote 团队与 [MarginNote 中文社区](https://bbs.marginnote.com.cn)。

## 📄 许可

[非商业许可](LICENSE) © 2026 [乔木Joe](https://github.com/642827083)。

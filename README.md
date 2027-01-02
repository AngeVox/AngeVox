<p align="center">
  <a href="https://angehub.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-night.webp">
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-day.webp">
      <img src="./assets/hero-night.webp" alt="安歌的工作台 · AngeVox" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://angehub.com"><strong>AngeHub</strong></a> &nbsp;·&nbsp; <a href="https://angehub.com/docs/">使用文档</a> &nbsp;·&nbsp; <a href="https://blog.angehub.com">随手记</a> &nbsp;·&nbsp; <a href="https://www.bilibili.com/video/BV1S3LX6zEDm/">B 站演示</a> &nbsp;·&nbsp; <a href="https://blog.angehub.com/rss.xml">RSS</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-night.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/divider-day.svg">
    <img src="./assets/divider-night.svg" alt="" width="100%">
  </picture>
</p>

### `01` &nbsp;正在维护 · Projects

<p align="center">
  <a href="https://github.com/AngeVox/AngeVoice"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-angevoice-night.webp"><source media="(prefers-color-scheme: light)" srcset="./assets/card-angevoice-day.webp"><img src="./assets/card-angevoice-night.webp" alt="AngeVoice — 自托管中文语音合成" width="48.5%"></picture></a>&nbsp;&nbsp;<a href="https://github.com/AngeVox/AngeMedia-gateway"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/card-angemedia-night.webp"><source media="(prefers-color-scheme: light)" srcset="./assets/card-angemedia-day.webp"><img src="./assets/card-angemedia-night.webp" alt="AngeMedia — 私人画图与视频工作台" width="48.5%"></picture></a>
</p>

- **[AngeVoice](https://github.com/AngeVox/AngeVoice)** — 面向电脑与 NAS 的自托管中文 TTS 服务。集成 Kokoro、MOSS-TTS-Nano、ZipVoice、CosyVoice 3 与 Ming-Omni，支持音色克隆、多音字标注、WebSocket 流式输出，可接入阅读器、小智与 AI Agent。
  <br><sub>[源码](https://github.com/AngeVox/AngeVoice) · [项目页](https://angehub.com/voice/) · [使用文档](https://angehub.com/docs/voice/) · [发行版](https://github.com/AngeVox/AngeVoice/releases) · Docker / PyPI / fnOS</sub>

- **[AngeMedia Gateway](https://github.com/AngeVox/AngeMedia-gateway)** — 把常用画图、改图与视频渠道聚合成私人网页工作台，提供 OpenAI 兼容接口与提示词小助手。生成交由上游渠道，NAS 免 GPU 即可运行，任务与成品留在本地。
  <br><sub>[源码](https://github.com/AngeVox/AngeMedia-gateway) · [项目页](https://angehub.com/media/) · [使用文档](https://angehub.com/docs/media/) · [发行版](https://github.com/AngeVox/AngeMedia-gateway/releases) · Docker / fnOS</sub>

- **[AngeVoice-Skill](https://github.com/AngeVox/AngeVoice-Skill)** — 给 AI Agent 用的轻量语音调用 Skill，直接连接已有 AngeVoice 服务，不侵入宿主部署。

- **[AngeHub](https://angehub.com)** — 统一整理项目入口、互动工作室、部署文档与踩坑记录的小站。

<br>

### `02` &nbsp;工作台 · Workbench

> 不追求堆砌功能，更在意边界情况、资源占用和升级恢复。在 NAS、小主机和日常工作流里长期跑得住，才算真正做完。

后端和接口日常用 `Python`、`FastAPI`、`WebSocket`，存储偏爱 `SQLite` 和 `PostgreSQL`；部署围绕 `Docker Compose`、`fnOS / FPK`、`Linux`、`Nginx` 和家用 NAS 展开。近期主要在做中文 TTS、音色克隆、多渠道媒体聚合，以及把本地工具顺手接进 AI Agent 工作流。

<br>

### `03` &nbsp;随手记 · Field Notes

<!-- BLOG-POST-LIST:START -->
- [2026，折腾了一年](https://blog.angehub.com/posts/2026-year-in-review) · 2027-01-01
- [Agent 用着用着就“流口水”了？聊聊配置管理、记忆瘦身和 AGENTS.md](https://blog.angehub.com/posts/agent-stability-guide-20260619) · 2026-06-18
- [给 AI Agent 接上文生图：本地 OpenAI-compatible 图片网关 + 自动选模型 + 提示词增强](https://blog.angehub.com/posts/ai-agent-image-proxy-gateway-prompt-routing) · 2026-06-02
- [AngeVoice：一个支持三种引擎的自托管 TTS 平台](https://blog.angehub.com/posts/5461hhbf) · 2026-05-25
- [Embedding 模型是什么：以 Qwen3-Embedding 与 pgvector 为例](https://blog.angehub.com/posts/embedding-models-deep-dive-20260523) · 2026-05-23
<!-- BLOG-POST-LIST:END -->

<sub>查看更多部署笔记与踩坑记录 → <a href="https://blog.angehub.com">blog.angehub.com</a></sub>

<br>

<p align="center">
  <a href="https://angehub.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-night.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-day.svg">
      <img src="./assets/footer-night.svg" alt="Ange · Local AI Projects" width="100%">
    </picture>
  </a>
</p>

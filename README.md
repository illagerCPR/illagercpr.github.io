# 我的个人主页

基于 GitHub Pages 的个人主页（自定义域名）：<https://www.illageraris.dpdns.org/>

采用作品展厅布局：顶部导航、个人介绍、带轻量示意图的重点项目与项目目录。单页纯静态站，零依赖、无构建，手机与桌面自适应。默认跟随系统的明暗偏好，也可以手动切换；项目可按类型或语言筛选。条目会标注许可协议，以及是否提供 Docker 镜像、是否部署在 GitHub Pages 或 Cloudflare，有版本发布的仓库还会给出 Releases 入口。

## 网页项目

可直接在线体验的 Web 应用：

- [watermark](https://www.illageraris.dpdns.org/watermark/) — 图片水印工具
- [Tiderift](https://www.illageraris.dpdns.org/Tiderift/) — 网页版 3D 沙盒游戏
- [10492](https://www.illageraris.dpdns.org/10492/) — 做好心理准备。
- [net-tools](https://net-tools.illageraris.dpdns.org/) — 网络检测工具集（Cloudflare 部署，访问时可能需通过人机验证）
- [cf-chat](https://chat.illageraris.dpdns.org/) — AI 对话页（Cloudflare 部署，入口受 Access 认证保护）
- [pic-privacy-rm](https://www.illageraris.dpdns.org/pic-privacy-rm/) — 图片元数据清理
- [chat](https://www.illageraris.dpdns.org/chat/) — Aris Chat，基于 DeepSeek API 的聊天客户端（另有 [BYOK 专用入口](https://byokonly.chat.illageraris.dpdns.org/)）
- 预留一个占位，供未来项目使用

## 开源项目

托管在 GitHub 上的仓库：

- [Tiderift](https://github.com/illagerCPR/Tiderift) — JavaScript / Three.js（含 Docker 镜像）
- [watermark](https://github.com/illagerCPR/watermark) — TypeScript / Canvas
- [keyshow](https://github.com/illagerCPR/keyshow) — Vue 3 / Tauri 2 / Rust
- [hanoi](https://github.com/illagerCPR/hanoi) — Rust，单文件三入口（GUI / TUI / CLI）的汉诺塔
- [video-watermark](https://github.com/illagerCPR/video-watermark) — Rust / ffmpeg，桌面视频水印
- [LAN-Drop](https://github.com/illagerCPR/LAN-Drop) — Kotlin 客户端 / Node.js 服务端，局域网传输
- [the-truth](https://github.com/illagerCPR/the-truth) — Java / NeoForge
- [creative-container](https://github.com/illagerCPR/creative-container) — Java / NeoForge
- [uncrafting-table-limit](https://github.com/illagerCPR/uncrafting-table-limit) — Java / NeoForge
- [dsh-sudo-approve](https://github.com/illagerCPR/dsh-sudo-approve) — JavaScript / DeepSeek Harness 插件
- [dsh-init](https://github.com/illagerCPR/dsh-init) — JavaScript / DeepSeek Harness 插件
- [fake-llm-provider](https://github.com/illagerCPR/fake-llm-provider) — TypeScript，可编排的假 LLM 上游（含 Docker 镜像）
- [container-demo](https://github.com/illagerCPR/container-demo) — C，约 700 行的极简容器 minictr

## 分支项目

以上游仓库为起点继续开发或接手维护的分支：

- [AppliedE](https://github.com/illagerCPR/AppliedE) — ProjectE EMC 与 AE2 ME 网络的集成，上游 `62832/AppliedE` 的维护分支
- [chat](https://github.com/illagerCPR/chat) — 基于 DeepSeek API 的聊天客户端（Aris Chat），上游 `deepseek-ai/chat-demo` 的分支；可静态托管、Docker 自托管或部署到 Cloudflare，含 Docker 镜像

## 链接

- GitHub：<https://github.com/illagerCPR>
- 博客：<https://www.illageraris.dpdns.org/blog/>

## 自建服务

以下服务均需通过 Cloudflare Access 认证：

- [GitLab](https://gitlab.illageraris.dpdns.org/) — 私有 GitLab
- [Docker 监测](https://docker.illageraris.dpdns.org/) — Docker 服务监测

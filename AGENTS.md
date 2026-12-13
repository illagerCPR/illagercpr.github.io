# AGENTS.md

illagerCPR 个人主页仓库（GitHub Pages）。单页纯静态站点，无构建、无测试、无依赖。

## 仓库事实

- 默认分支是 `master`（不是 main）。推送 `master` 即触发 GitHub Pages 自动构建部署，无需手动部署。
- 站点域名是 `https://www.illageraris.dpdns.org/`（`CNAME` 固定为此值）；`https://illagercpr.github.io/` 会 301 跳转到该域名，网页子项目与博客在新域名下同路径可访问（如 `/watermark/`、`/blog/`）。所有面向用户的地址一律写新域名。
- 页面唯一入口：根目录 `index.html`（零依赖，HTML + 内联 CSS/JS，中文界面 + 英文标签）。根目录另有 `CNAME`、`.nojekyll`、`robots.txt`、`favicon.ico` 与 `.well-known/` 等静态文件。
- 构建部署约需 1 分钟。验证上线：

  ```bash
  gh api repos/illagerCPR/illagercpr.github.io/actions/runs --jq '.workflow_runs[0] | {status, conclusion}'
  ```

  或直接 curl 检查线上内容。

## 不可改动的内容

- `robots.txt` 原样保留，不得修改。
- `CNAME` 内容固定为 `www.illageraris.dpdns.org`，不得修改或删除；删除会解绑自定义域名（历史上出现过反复删除重建的提交）。
- `.nojekyll` 必须保留：没有它 GitHub Pages 会按 Jekyll 处理，忽略以 `.` 开头的目录，导致 `.well-known/` 下的验证文件 404。
- `.well-known/microsoft-identity-association` 与 `.well-known/microsoft-identity-association.json` 是 Microsoft Entra 域验证文件，内容逐字保留（`applicationId` 不可改），不得删除。
- `index.html` 中的 Bing 站长认证标签必须保留，值逐字不变：

  ```html
  <meta name="msvalidate.01" content="7CC5F80953B78F78F664A58A171CC826">
  ```

## 页面结构

- 作品展厅布局：顶部 `.topbar` 放品牌、章节导航与主题开关；`main` 依次是 `.intro` 身份介绍（头像、名字、定位语、外链）、sticky 筛选条与三个 section。
- 三个 section 固定为「网页项目」`#web`、「开源项目」`#oss`、「分支项目」`#fork`。
- 网页项目区：2 个 `.plate` 版面（watermark、Tiderift，内联 SVG 示意图 + `.plate-body` 内容）+ 5 个目录行（10492、net-tools、cf-chat、pic-privacy-rm、chat）+ 1 个 `.soon-item` 占位行（共 7 个项目）。chat 条目有两个入口：整行指向 `/chat/`，许可证右侧的 `BYOK ↗` 指向 `byokonly.chat.illageraris.dpdns.org`。示意图为装饰元素，使用 `aria-hidden="true"`，配色引用主题变量；立体示意图用 `.cube-top` / `.cube-left` / `.cube-right` / `.cube-line`（Tiderift 是 3×3 的浮空体素块）。
- 开源项目区：13 个条目，Tiderift 是 feature 行（它同时列在网页项目区），其余为普通目录行。
- 分支项目区：2 个条目，AppliedE 是 feature 行（上游 `62832/AppliedE` 的维护分支），chat 是普通行（上游 `deepseek-ai/chat-demo`）。AppliedE 文档在本地 `~/projects/AppliedE/wiki`。
- 目录行结构是 `<li>` → `div.row` → 整行覆盖链接 `a.row-cover` + 内容列 + `.row-meta`。**整行链接不是 `<a class="row">`**：行内还要放 Releases 链接，`<a>` 不能嵌套。`a.row-cover` 绝对定位铺满整行（`z-index:1`），行内其他链接用 `a.flag`（`z-index:2`）叠在其上。

## 增删项目

- 新条目必须带 `.entry` 与 `data-kind="web|oss|fork"`、`data-stack="js|ts|java|rust|c|kotlin|vue|astro"`。筛选与计数依赖这两个属性，漏写会导致条目在筛选时消失或计数错误。
- 语言标注以 GitHub 仓库页显示的主语言为准（`gh api repos/illagerCPR/<repo> --jq .language`）。当前筛选 chip 为：全部、网页应用、开源项目、分支项目、JavaScript、TypeScript、Java、Rust、C、Kotlin、Vue、Astro；`py` 与 `node` chip 已随条目改语言而移除（Python / Node.js 项目不再存在）。
- 增加或删除条目后，必须同步更新脚本中的 `totals`、筛选条总数与各 section 的 `data-count` / `data-nav-count`。
- 网页项目链接到 `https://www.illageraris.dpdns.org/<name>/`；独立子域部署的项目写自己的域名（`net-tools.illageraris.dpdns.org`、`chat.illageraris.dpdns.org`）。开源与分支项目链接到 `https://github.com/illagerCPR/<name>`，不要混用前缀。
- 描述里不要把项目写成「只在浏览器里运行」这类限定：网页项目里既有本地运行的静态工具，也有带服务端的服务（net-tools、cf-chat 部署在 Cloudflare，访问会先遇到托管挑战，cf-chat 还要过 Access 认证，需在描述里说明）。
- 网页项目条目默认带 `.tags`；例外：`10492` 不写标签（保持仅有标题 + 描述）。
- 新增语言时，必须同时添加对应的 `.fchip[data-filter]` 按钮与条目的 `data-stack`。
- 占位行使用 `.soon-item`，不可点击；新项目上线时替换它，并始终保留 1 个。
- 头像使用固定 GitHub 头像 URL（`https://avatars.githubusercontent.com/u/63698328?v=4&s=192`），随 GitHub 头像自动更新，勿替换为本地文件。加载失败时脚本回退为 `iC` 字形，不要删除该逻辑。
- favicon 使用根目录 `favicon.ico`（多尺寸 16–256px，`<link rel="icon">` 引用），勿改回内联 data URI。
- 首屏元素用 `.anim` + `style="--i:n"` 做 60ms 递增的进入动画；`prefers-reduced-motion` 下会自动关闭。

## 许可协议标注

- 只在仓库**确有许可协议**时显示徽标 `.lic`，没有协议的项目不显示。
- 数据源：`gh api repos/illagerCPR/<repo> --jq '.license'`。若返回 `NOASSERTION`，必须读取 LICENSE 原文确认（`the-truth` 与 `creative-container` 实为 LGPL-3.0）。
- 徽标放在 `<h3>` 标题后，可见文本用 SPDX 标识（如 `MIT`、`Unlicense`、`LGPL-3.0`），`title` 写完整名称，前面加 `.sr-only` 的「许可协议：」。
- 新增或替换项目时，若上游许可变化，同步更新徽标。

## 部署与镜像标注

- `.lic` 之后可跟一组 `.flags` 徽标，每枚 `.flag` 是一个事实标注，`title` 写完整说明，可见文本保持大写短词：
  - `DOCKER` —— 有公开 Docker 镜像，`title` 写镜像地址（如 `Docker 镜像 ghcr.io/illagercpr/chat`）。只标在开源／分支区。
  - `PAGES` —— GitHub Pages 部署，`title` 固定「GitHub Pages 部署」。
  - `CF` —— Cloudflare 部署，`title` 区分「Cloudflare Workers 部署」与「Cloudflare Pages 部署」。
  - `RELEASES ↗` —— 唯一的行内链接，指向 `https://github.com/illagerCPR/<repo>/releases`，**不带版本号**；网页项目区不放它。
- 事实来源：镜像看仓库 workflow 的 `ghcr.io` 推送与 `ghcr.io/<owner>/<image>:latest` manifest；Pages 看 `gh api repos/illagerCPR/<repo>/pages`；Cloudflare 看 workflow 里的 `cloudflare/wrangler-action`。标注前先核实，别按仓库名猜。
- 有 Release 的仓库才标 `RELEASES`；网页项目区已有 LIVE 与「打开」入口，不再重复放版本链接。
- 同一项目的第二个入口写成 `a.flag` 链接（如 chat 的 `BYOK ↗` → `byokonly.chat.illageraris.dpdns.org`），紧贴 `.lic` 右侧，整行主链接仍指向主入口。

## 主题与样式

- 默认跟随系统明暗偏好；手动切换后写入 `localStorage.theme`，以手动选择为准，并监听系统变化（仅在未手动选择时生效）。
- 所有颜色走 `:root` / `html[data-theme="dark"]` 的 CSS 变量，不要在组件里写死颜色。
- 不引入 Web Font、CDN、框架或构建步骤；单文件是硬约束。

## 本地预览

playwright-cli 禁止 `file://` 协议，必须先起本地服务器：

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

浏览器访问 <http://127.0.0.1:8787/>。验证后清理 `.playwright-cli`。

## 提交

- 提交信息风格：`feat: ...` / `docs: ...` 等英文前缀。
- 提交必须 GPG 签名（密钥指纹 `D2E7DBACB6E233780954B2DEF09BEB5215872019`），提交后检查签名信息。
- 推送到 GitHub 必须使用隐私邮箱 `63698328+illagerCPR@users.noreply.github.com`。
- 完成后推送 `master`，等待构建成功后再报告完成。

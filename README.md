# Morris Mo (莫江钊) — 个人求职官网

基于 Haldoren **"Laptop Dive"** 单屏交互架构打造的个人求职官网（单文件 `index.html`，零框架、无构建步骤，开箱即用）。

## 特性概览

- **电影级首屏 & 推镜转场**：深绿摄影棚视觉、人物抠图分层遮罩、巨型渐变 `MORRIS MO` Wordmark、手写副标、悬垂物理摇摆工牌（悬停可甩动、点击直达联系方式），滚轮/按键/点击 `projects` 丝滑推入笔记本屏幕。
- **6 大核心项目交互屏**：笔记本屏幕内定制展示你的 6 个代表项目（凡狮会中台、Tower Supply OS、领星 RPA、Tower PLM、Tower OS Mobile、AICommander & DevFleet），内置硬核量化 KPI、架构链路图与性能 Before/After 对比条，搭配打孔纸质票卡与左右切换按钮。
- **完整求职闭环**：顶部白底硬阴影贴纸标签支持随时打开「完整技能与经历简历 (`resume`)」和「一键复制联系方式名片 (`contact me`)」。
- **桌面 & 移动端全适配**：支持滚轮、触屏滑动、方向键/空格切换，以及 `prefers-reduced-motion` 无障碍降级。

## 如何修改你的个人配置与素材

打开 [index.html](index.html)，在 `<script>` 顶部的 `SITE_CONFIG` 对象中一处修改即可：

1. **修改真实联系方式**：更新 `SITE_CONFIG.contact` 中的 `email`、`phone`、`wechat`、`github`、`website`。
2. **替换为自己的头像或实拍底图**：
   - 仅换工牌头像：给 `SITE_CONFIG.assets.customAvatarUrl` 填入你的证件照/头像 URL。
   - 换整套本人实拍与推镜视频：替换 `SITE_CONFIG.assets` 下的 `plate`、`cut`、`casePlate`、`trans`。
3. **更新项目或简历内容**：直接修改 `SITE_CONFIG.cases` 与 `SITE_CONFIG.resume`。

## 本地预览与部署

- **直接预览**：双击 `index.html` 或运行任意静态服务（推荐本地静态服务以避免部分浏览器对 `file://` 下视频 Blob 预加载的限制）：
  ```powershell
  cd d:\morris\morris-site
  python -m http.server 4173
  ```
  浏览器访问 `http://localhost:4173`。
- **免费上线部署**：直接将 `d:\morris\morris-site` 拖入 **Cloudflare Pages**、**Vercel** 或推送至 **GitHub Pages** 即可零配置上线。

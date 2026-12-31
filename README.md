# mc.ohtoai.top

OhtoAi 的 Minecraft 相关站点导航页，纯静态页面，通过 **Cloudflare Pages 直接连接本仓库** 自动部署，绑定域名 `mc.ohtoai.top`。

![mc.ohtoai.top](docs/home.png)

## 内容

- `public/index.html`：导航页
- `public/styles.css`：样式（跟随系统明暗主题、直角风格、移动端适配）
- `public/favicon.svg`、`public/_headers`、`public/robots.txt`
- `wrangler.worker.jsonc`：旧版 Worker 部署配置（保留用于回滚，不再参与 Pages 构建）

导航入口：

| 站点 | 地址 |
| --- | --- |
| MC 服务器状态 | <https://server.mc.ohtoai.top/> |
| 自定义头颅生成器 | <https://head.mc.ohtoai.top/> |

## 部署

Pages 项目连接 GitHub 仓库 `ohto-ai/mc.ohtoai.top`，`main` 分支推送即自动构建部署：

- 构建命令：留空
- 输出目录：`public`

也可手动上传预览：

```bash
npx wrangler pages deploy public --project-name mc-ohtoai-top
```

## 回滚到 Worker（可选）

旧版 Worker 配置改名保留为 `wrangler.worker.jsonc`，需要回滚时：

```bash
npm install
npm run deploy
```

再把 `mc.ohtoai.top` 的自定义域名从 Pages 项目移回 Worker `mc-ohtoai-top` 即可。

## 仓库说明

- `head/` 与 `server/` 是本地子项目目录，各自维护独立仓库：
  - 自定义头颅生成器：<https://github.com/ohto-ai/custom_texture_head_generator>
  - 服务器状态页：<https://github.com/ohto-ai/server.mc.ohtoai.top>
- 根仓库只包含导航页本身；`.gitignore` 已忽略这两个目录和 `.github/modernize/` 本地运行时文件。

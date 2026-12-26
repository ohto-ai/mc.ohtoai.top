# mc.ohtoai.top

OhtoAi 的 Minecraft 相关站点导航页，纯静态页面，部署在 **Cloudflare Workers Static Assets** 上，绑定根域名 `mc.ohtoai.top`。

![mc.ohtoai.top](docs/home.png)

## 内容

- `public/index.html`：导航页
- `public/styles.css`：样式（自动跟随系统明暗主题、直角风格、移动端适配）
- `public/favicon.svg`、`public/_headers`、`public/robots.txt`
- `wrangler.jsonc`：Workers Static Assets 配置与 `mc.ohtoai.top` 自定义域名

导航入口：

| 站点 | 地址 |
| --- | --- |
| MC 服务器状态 | <https://server.mc.ohtoai.top/> |
| 自定义头颅生成器 | <https://head.mc.ohtoai.top/> |

## 本地开发

```bash
npm install
npm run dev      # http://127.0.0.1:8787
```

## 部署

```bash
npx wrangler login
npm run deploy
```

`wrangler.jsonc` 已声明 `mc.ohtoai.top` 自定义域名，部署时会自动绑定。页面全部由 Static Assets 直接返回，不消耗 Worker 请求额度。

## 仓库说明

- `head/` 与 `server/` 是本地子项目目录，各自维护独立仓库：
  - 自定义头颅生成器：<https://github.com/ohto-ai/custom_texture_head_generator>
  - 服务器状态页：<https://github.com/ohto-ai/server.mc.ohtoai.top>
- 根仓库只包含导航页本身；`.gitignore` 已忽略这两个目录和 `.github/modernize/` 本地运行时文件。

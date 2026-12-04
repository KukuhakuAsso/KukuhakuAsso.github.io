# KukuhakuAsso.github.io

空白解谜组（Ku2uhakuAsso）旧版 GitHub Pages 站点的**跳转镜像仓库**。

旧站点（`https://kukuhakuasso.github.io/`）已迁移至腾讯云 CVM：

- 官网（新）：<https://www.ku2hakuasso.site/>
- 本仓库唯一的职责：把旧 GitHub Pages 链接 **转发（跳转）** 到新站点，不再承载实际内容。

## 为什么需要这个仓库

GitHub 组织/用户的根 Pages 站点只能用 `<组织名>.github.io` 这个仓库名来提供。
旧站点的所有链接（例如 `https://kukuhakuasso.github.io/TelemetryInstruments/`）都建立在这个根路径下，
因此需要重建该仓库并放置跳转页，才能让旧链接重新可用。

## 文件与跳转规则

| 文件 | 作用 | 跳转目标 |
| --- | --- | --- |
| `index.html` | 旧站首页 | `https://www.ku2hakuasso.site/` |
| `TelemetryInstruments/index.html` | 旧站子应用「TelemetryInstruments」 | `https://www.ku2hakuasso.site/TelemetryInstruments/` |
| `404.html` | 所有其他旧链接兜底 | 按原路径转发到 `https://www.ku2hakuasso.site` + 原路径 |
| `.nojekyll` | 关闭 Jekyll 处理，按纯静态文件发布 | - |
| `robots.txt` | 禁止搜索引擎索引镜像页（新站才是规范地址） | - |

补充说明：

- 跳转使用 JavaScript `location.replace()`，保留原来的 query 与 hash
  （游戏使用 hash 路由，如 `#/puzzle/3`），并会尝试把旧域名 `localStorage` 中的游戏进度
  通过 `_migrate` 参数带到新站点（由新站点 `vue-TelemetryInstruments` 的 `App.vue` 接收写入）。
- `404.html` 中所有 `TelemetryInstruments`（大小写不敏感）开头的旧链接，会先回到本站
  `/TelemetryInstruments/` 跳转页，再统一携带进度数据跳转到新站。
- 旧镜像与新站的目录结构一致（`/posts/...`、`/puzzles/`、`/TelemetryInstruments/` 等），
  所以兜底转发可以直接沿用原路径。

## 部署方式

本仓库使用 GitHub Pages 的「分支 + 根目录」发布方式：

- 发布分支：`main`
- 发布目录：`/`
- **不要**添加 `CNAME` 文件（新站点域名由 CVM 提供服务，GitHub Pages 不应占用该域名）

修改后直接推送到 `main` 分支，GitHub Pages 会自动重新构建并发布，通常 1~2 分钟内生效。

## 相关仓库

- 新站点主仓库：<https://github.com/KukuhakuAsso/ku2hakuasso.site>
- 谜题「TelemetryInstruments」仓库：<https://github.com/KukuhakuAsso/telemetry-instruments>

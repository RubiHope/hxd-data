# hxd-data · 红小豆MOD工坊数据更新仓

客户端（Windows / 安卓）启动时按顺序请求本仓 `version.json`；远端 `build` 大于本地内置 `build` 时，下载 `pack.file`（`data-<version>.zip`，约 2.5 MB），校验 `pack.sha256` 后原子替换并自动刷新页面。

- 客户端源地址配置：`desktop-tauri/update-config.json` → `sources`：
  - `https://cdn.jsdelivr.net/gh/RubiHope/hxd-data@main`
  - `https://raw.githubusercontent.com/RubiHope/hxd-data/main`
  - 国内加速前缀 + raw 地址
- 包内文件：`mods.js`、`extimg.js`、`search.js`、`order.js`（与客户端 `app/data/` 同格式）
- 本仓必须保持 **公开**（jsDelivr 免费版只服务公开仓）

## 发布新数据

在代码仓 `desktop-tauri/` 下：

```bash
node tools/make_pack.js --out ../hxd-data --version 2026-W52 --build 20261226 \
  --label "2026-12-26 周更 · 15399 条" --notes "更新说明"
cd ../hxd-data && git add -A && git commit -m "data: 2026-W52 (build 20261226)" && git push
```

`build` 必须大于客户端当前内置版本（`app/data/version.json` 的 `build`）才会触发更新。

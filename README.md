# 欧姆科技 · 业务进度看板

武汉欧姆科技有限公司内部业务看板的 GitHub Pages 部署仓库。

- `index.html`：静态看板页面（零外部依赖，浏览器本地解密）
- `data.json`：AES-256-GCM 加密后的业务台账快照（口令不在本仓库中）
- 更新方式：由本地 `ohm-business-report` skill 的 `publish_dashboard.py` 生成并推送，勿手工编辑
- 页面不加入搜索引擎索引（`robots.txt` / `noindex`）

> 本仓库为公开仓库，但 `data.json` 仅为密文；没有口令无法还原客户、金额等信息。

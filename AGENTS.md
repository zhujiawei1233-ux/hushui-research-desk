# 湖水投研工作台同步说明

- 本仓库托管「湖水投研工作台」在线版：https://zhujiawei1233-ux.github.io/hushui-research-desk/
- 主文件为仓库根目录下的 `index.html`（通过 GitHub Pages 从 `main` 分支自动发布）。
- 当用户在对话中提供新的投研材料、资金流观察、周度/月度观点或要求修改工作台界面时：
  1. 直接修改本仓库中的 `index.html`；
  2. 同步更新 `INITIAL_DATA.meta.updatedAt`（避免用户浏览器被旧的 `localStorage` 缓存覆盖）；
  3. 提交并 `git push origin main`，使在线网页链接自动同步最新内容（约 30–60 秒生效）。

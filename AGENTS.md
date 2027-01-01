# 湖水投研工作台同步说明

- 本仓库托管「湖水投研工作台」在线版：https://zhujiawei1233-ux.github.io/hushui-research-desk/
- 架构为**零构建双文件**：`index.html`（视图与交互逻辑）+ `data.js`（全量 `window.INITIAL_DATA` 数据，通过 GitHub Pages 从 `main` 分支自动发布）。
- 滚动状态快照见仓库根目录 `WORKBENCH_STATE.md`。
- 当用户在对话中提供新的投研材料、资金流观察、周度/月度观点或要求修改工作台界面时：
  1. 日常增量数据更新只改本仓库中的 `data.js`（仅界面/渲染逻辑改动才动 `index.html`）；
  2. 同步更新 `data.js` 中的 `window.INITIAL_DATA.meta.updatedAt`（避免用户浏览器被旧的 `localStorage` 缓存覆盖）；
  3. 提交并 `git push origin main`，使在线网页链接自动同步最新内容（约 30–60 秒生效）。

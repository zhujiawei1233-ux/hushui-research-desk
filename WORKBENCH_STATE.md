# 启明星投研 · Venus — 滚动维护状态快照（WORKBENCH_STATE）

> 本文件作为跨对话上下文恢复的轻量级状态锚点，与全局 Skill `venus-research-desk` 配合使用。每次更新 `index.html` 后同步刷新本文件并随 `main` 分支提交。

## 1. 当前版本与数据资产统计

- **最新 `INITIAL_DATA.meta.updatedAt`**：`2026-12-31 v1`
- **基准代码 Commit**：`a148d21`（`main` → `origin/main`）
- **在线地址**：https://zhujiawei1233-ux.github.io/hushui-research-desk/
- **当前周度归档**：`week53`（`2026 W53 · 12/28–1/3（跨年周进行中）`，共 2 份材料）
- **历史周度归档**：`week46`、`week47`、`week49`、`week50`、`week51`、`week52`（7 份材料）
- **公司基本面档案**：`29` 家标的（5 个赛道）
  - 速查 ID / Code：`aapl (AAPL)`、`alab (ALAB)`、`amd (AMD)`、`amzn (AMZN)`、`anthropic (Anthropic)`、`app (APP)`、`asml (ASML)`、`avgo (AVGO)`、`crdo (CRDO)`、`crwd (CRWD)`、`dash (DASH)`、`googl (GOOGL)`、`intel (INTC)`、`meta (META)`、`msft (MSFT)`、`mu (MU)`、`nbis (NBIS)`、`nvda (NVDA)`、`openai (OpenAI)`、`orcl (ORCL)`、`pins (PINS)`、`rddt (RDDT)`、`samsung (Samsung)`、`spcx (SPCX)`、`spot (SPOT)`、`tsm (TSM)`、`u (U)`、`uber (UBER)`、`wdc (WDC)`
  - 财报筛选已启用：`MU`、`AVGO`、`NVDA`、`CRDO`、`NBIS`
- **前沿动向专栏（`frontier`）**：`4` 篇
  1. `2026-12-30`：微软 AI 总裁 Mustafa Suleyman 2027 预测（`fr_20261230_suleyman_2027_predictions`）
  2. `2026-12-27`：Jukan 深度析 Anthropic「Token 消耗最大化」与网安格局（`fr_20261227_jukan_anthropic_cyber`）
  3. `2026-12-26`：OpenAI 高管 Peter Welinder 谈机器人新范式 Agentic Robotics（`fr_20261226_welinder_agentic_robotics`）
  4. `2026-12-24`：404K《模型吞噬一切：硬件的黄昏，智力的黎明》（`fr_20261224_404k_model_eats_all`，含 3 张本地图表）
- **资金流观察（`flows`）**：`2` 条（最新 `2026-12-22 盘前` + `2026-12-08`）
- **唐史主任司马迁专版（`tangshi`）**：`2` 条（`2026-12-18`、`2026-12-17`，常驻闭环图 `assets/tangshi-ai-flywheel.png`）
- **材料台账（`ledger`）**：`37` 份
- **本地静态图片资产（`assets/`）**：
  - `tangshi-ai-flywheel.png`
  - `frontier-404k-opus-cost.png`
  - `frontier-404k-ant-compute-ratio.png`
  - `frontier-404k-ant-valuation-2027.png`

## 2. 当前首页跟踪主线（截至 2026-12-31 v1）

1. **大模型 & 算力合约**：Anthropic 断供 SpaceX/特斯拉后月度 $30 亿算力合约续约走向，及谷歌是否加码承接 xAI 明年新增 6 GW 电力与算力；
2. **地缘 & 出口反制**：华盛顿对伊军事会议结果与油价，及本周末美国芯片出口管制生效后中方「小步反制」清单；
3. **网安 & 新云分化**：网安板块脱离年末税务空头回补后 CRWD/PANW/RBRK 真实成色；Fermi 转租反跌 16% 原因排查 vs Sharon AI 每兆瓦 $1820 万定价；
4. **社交监管 & 算力周期**：TikTok/YouTube 是否跟进青少年限时长触发 Meta $53 亿十年期或有费用；Doug「今年底 ARR $1500 亿 → 明年 $4000 亿但当下算力阶段性过剩」框架。

## 3. 最近维护日志（本地接管以来）

| 日期 / 版本 | Commit | 变更摘要 |
| :--- | :--- | :--- |
| `2026-12-31 v1` | `a148d21` | 入库 12/31 180K 速览（ANT 断供 SpaceX、网安暴涨 5%–11%、中方小步反制、Meta $53 亿或有费用、Doug $4000 亿 ARR 拆账）；更新 7 家公司 + W53 第 2 条 + 台账第 37 份 |
| `2026-12-30 v2` | `f68cd71` | 前沿动向第 4 篇：微软 AI 总裁 Mustafa Suleyman 2027 预测（8 月白领分水岭、10 万台机器人、算力税）+ 台账第 36 份 |
| `2026-12-30 v1` | `ca44f99` | 入库 12/30 180K 速览（AWS 五连涨 B200 租金、2027 开局双主轴、谷歌 Gemini 4 代码失窃、CRWD 炮轰 ANT、长鑫 5949）；新建 `week53` + 更新 8 家公司 + 顺手修复 404K 文章美元符号 |
| `2026-12-28 v1` | `00ec0cb` | 前沿动向新增 2 篇（Jukan 析 Anthropic 网安战略 + Peter Welinder 析 OpenAI Agentic Robotics）+ 更新 Anthropic/CRWD/OpenAI + 台账至 34 份 |
| `2026-12-25 v3` | `9ce831a` | 入库 12/25 180K 速览（特朗普不否决芯片法案、设备 vs 算力预期差、2028 CapEx 22% 门槛、ANT 逼空余温）；更新 4 家公司 + W52 第 7 条 + 台账第 32 份 |
| `2026-12-25 v2` | `0ecbbce` | 修复 `renderAll()` 漏调用 `renderFrontierView()` 导致前沿动向空白的 Bug |
| `2026-12-25 v1` | `07cb378` | 前沿动向首篇：404K《模型吞噬一切：硬件的黄昏，智力的黎明》+ 3 张本地图表 + 台账第 31 份 |
| `2026-12-24 v2` | `9b10abb` | 本地接管基准 Commit |

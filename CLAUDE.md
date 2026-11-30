# githubio — Leon 个人主页 (changchun-zhou.github.io)

- Jekyll (academicpages)；remote `git@github.com:changchun-zhou/changchun-zhou.github.io.git`，分支 main。
- 主内容：`_pages/about.md`；头像/favicon：`_config.yml` avatar + `_includes/head/custom.html`（换头像必同步重生成 favicon 并把 `?v=` +1）。
- Chip Gallery 大图 `images/chips_platform.jpg` 由 `_harness/build_chip_gallery.py` 重生成。
- harness 产物（截图证据、脚本、QA）进 `_harness/`；旧图标等归档在 `backup/`。
- `*-LAPTOP-790P2OGK.*` 是 OneDrive 冲突副本，未跟踪，勿提交。
- **push = 公开发布**：commit 可直接做，push 前需 Leon 确认（除非本轮已明确授权）。
- ISSCC27 禁令已解除（AP 于 2026-11-23 发布）：Fornax(34.6)/LYRA(34.2) 两篇均为 Session 34 Highlight（证据 `_harness/ISSCC27_Session34_Highlights_*.png`） 已上主页；缩略图由 `_harness/build_isscc27_cards.py <AP.pdf>` 从 AP 裁生成。die photo/S1/highlight 外数字仍等 2027-02-17 报告后再放。
- **本地预览（无 Jekyll）**：kramdown 渲染 `_pages/about.md`（去 liquid）→ 套进线上 HTML 的 `section.page__content` + `<base href="https://changchun-zhou.github.io/">` → Chrome headless 截图；改完先给 Leon 预览再 push。
- Full Publication List（#full-list）为 Cong Guo 式段落：`[n]` + 会议胶囊（ISSCC 红 #c8102e，其余蓝 #3b6fc4）+ 作者; 标题. In 会议, 年份.；奖项用红色 ★ 标签。作者行星号必须写 `\*`。
- **Research 区研究图**（2026-11-29 上线，commit b23d958）：`images/research_overview.jpg` 由 `_harness/research_fig/build.py --web` 生成（HTML→Chrome 截图，RS Fig.1 风格）。四方向 Physical AI / Large Models / BCI / Verifiable AI 围绕中心 Cross-Stack Co-Design 叠层+环，底座 Chip Agents，右侧应用栏与方向行对齐。口径：每方向 3–4 条主线；**未发表工作不写名字**（Volans/ZKPU/SLASH 等只写方向），在审只写 [under review ×N] 不写会议；一作/通讯黑、合作浅灰、无红色；×N 对应论文写在脚本注释里。ZKP 应用照来自 Wikimedia（CC BY/BY-SA，来源 `_harness/research_fig/img/STOCK_SOURCES.md`）。改完 `about.md` 里 `?v=` 要改。
- **Chip Gallery** 现为 3 行×5（空框已删，Crypto 并入第 3 行），`build_chip_gallery.py` 的 `main()` 已重写（旧版 `main_pre_20261129`）。

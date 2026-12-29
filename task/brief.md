# 原始需求 · 城市设计周 2026 开场片头（代码生成视频）

> Visual Coding 题包 · 场景「代码生成视频」· 子题「开场片头」· 难度：中等 · 编号 #03470
>
> 本题是一道**评测题**：给出节拍规范（`inputs/design/spec.md`）、设计 token（`inputs/tokens.json`）与 5 张分镜参考帧（`inputs/storyboard/s1..s5.png`，1280×720），要求用原生 Canvas 2D 代码生成一支 8 秒的「城市设计周 2026」开场片头。`solution/` 为通过全部 rubric 的标准答案，`rubric.md` 为评分器。需求分三轮演进（R1–R10）。

## 背景（委托方口吻）

「城市设计周」组委会要一支 8 秒开场片头，在主会场大屏和直播片头里播放。外包方只留下了节拍表：四拍（开场框线 → 主标题 → 色带与日期 → 落版）。现在要用代码逐帧画出来，不许用视频素材或动画库，并且要能导出静帧给组委会核对每一拍。

## 第一轮需求（v1 · 画布、时长与纯函数时间轴）

- **R1 画布与时长**：`1280×720` Canvas 2D（后备缓冲固定 1280×720），总时长 `8000 ms`，按 `inputs/tokens.json` 的 `chapters` 分四拍：开场框线 / 主标题 / 色带横扫与日期 / 落版。
- **R2 纯函数时间轴**：全部画面由 `drawFrame(t)` 确定性地计算（不得使用随机数、`Date.now()`、CSS 动画、SMIL 或独立定时器）。`sceneIndexAt(t)` 取首个 `t < chapter.end` 的下标，`t ≥ 8000` 取末拍。
- **R3 分镜衔接**：非首拍自 `chapter.start` 起 260 ms 以 `easeOutCubic` 淡入；非末拍在 `chapter.end − 240 ms` 起用背景色 `#0b0e13` 淡出（末拍末尾同样淡回背景）。

## 第二轮需求（v2 · 四拍画面与动效）

- **R4 开场框线（s1，0–1600）**：四角 L 形框线（内缩 64、臂长 104）自外侧 +34 px 滑入（`easeOutCubic` 0–800 ms）；引题「2026 · 城市设计周」700–1300 ms 淡入；主色横线 900–1500 ms 由中心展开到 520 px（y=382）。
- **R5 主标题（s2，1600–3600）**：「城 市 设 计 周」五字 132 px、间距 152 px，逐字自 `1650 + 110i` ms 起 500 ms 上浮（`y = 392 + (1 − p)·84`）；英文副标 `CITY DESIGN WEEK · 2026`（26 px、字距 8 px、主色）2650–3300 ms；细横线 2900–3450 ms 展开到 600 px。
- **R6 色带横扫与日期（s3，3600–5600）**：300 px 宽主色色带（带 10 px 斜纹）自右向左扫过，`bx = −360 + 2000·easeInOutCubic(seg(t, 3600, 4650))`；日期 `05.16 — 05.24`（88 px）4400–5100 ms 上浮 26 px；地点「乌鲁木齐 · 红山会展中心」（38 px）4700–5400 ms；日期上方次强调色短线 0→180 px。
- **R7 落版（s4，5600–8000）**：34×34 主色方块 5650–6300 ms 上浮 10 px；`CITY DESIGN WEEK`（34 px、字距 8）5850–6500 ms；「城市设计周 2026」（56 px）6000–6700 ms；主色横线 6200–6900 ms 展开到 360 px；标语「向新而建 · BUILD FORWARD」6500–7150 ms；底注 `2026.05.16 — 05.24` 6900–7400 ms。

## 第三轮需求（v3 · 控制、定格、导出与交付）

- **R8 播放控制**：默认 `t=0` 暂停；`#btn-play` 播放/暂停（到 8000 ms 自动停）；`#btn-reset` 回 0；速度 0.5× / 1× / 2×。
- **R9 时间轴、节拍跳转与导出**：`#scrub` 0–8000（step 25）拖动即暂停；`#chapterList` 四个按钮（`data-start` = 0 / 1600 / 3600 / 5600）点击跳转并高亮；`#nowScene` 显示 `Sx · 名称`；`Space` 播放/暂停、`←/→` 步进 ∓250 ms；「导出当前帧 PNG」写入 `window.__app.lastExport = {t, len, head}` 并显示状态；`?t=` 定格、`?clean=1` 隐藏外框并以 1280×720 纯净渲染、`?diag=1` 输出诊断 JSON；暴露 `window.__app`。
- **R10 交付结构与合规**：公开仓库含中英双语 `README.md`、`LICENSE`、`PROVENANCE.md`、`task/brief.md`、`inputs/`（spec、tokens.json、storyboard 5 帧、reference.png）、`solution/`（原生实现 + 对照表）、`rubric.md`、`tools/capture_storyboard.py`、`tools/verify.py`、`evidence/`、`verification-evidence.json`。零依赖、无外链、无外部字体与图片；素材原创，MIT 授权覆盖 AI 训练与评测并允许改写。

## 验收标准映射

| 平台验收标准 | 对应交付 |
|---|---|
| 1. 四部分齐全，放一个目录/仓库 | `task/brief.md`、`inputs/`、`solution/`、`rubric.md` |
| 2. 参考成品干净环境可运行，与原始需求逐条对应 | `solution/index.html`（直接双击或静态服务），`solution/README.md` 需求→实现对照表 |
| 3. rubric 对视觉、功能、定量结果各有可判定（是/否）条件 | `rubric.md` V1–V5 / F1–F6 / Q1–Q6 |
| 4. 附素材来源与授权说明 | `PROVENANCE.md`、`LICENSE` |
| 5. 属指定场景与题型，不与其他单重复 | 「开场片头」8 秒四拍动态标题，纯函数 Canvas 时间轴 + 5 帧分镜比对，编号 #03470 |

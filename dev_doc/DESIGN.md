# 设计文档（DESIGN.md）

> 本文件用于存档每次需求的技术规划与架构设计。
> 每次新增规划请在文件顶部追加，按时间倒序排列。

---

## [2026-12-15] 临时屏蔽 Sakura Bot 成绩导入 - 技术规划

### 总体方案
采用最小显示层改动：为 `index.html` 中 Sakura Bot 的 `.import-section` 容器添加 HTML `hidden` 属性。现有 `.import-section` 样式未设置 `display`，浏览器默认的 `[hidden] { display: none; }` 可隐藏整个卡片，不需要新增 CSS 或 JavaScript 开关。

### 模块划分与数据流
- **界面层**：Sakura 卡片保留在 DOM 中，但不显示、不参与可见网格布局，用户无法点击其同步按钮。
- **凭据层**：保留 `5y3d_sakura_token` 的读取与回填逻辑。隐藏输入框仍存在，因此 `loadData()` 不会因元素缺失报错，也不会清除或改写缓存。
- **请求层**：保留 `syncFromSakura()`、`importFromSakura()` 和共享适配器；本次不改变接口行为，也不主动发起请求。
- **其他来源**：donder、菌菌、本地 JSON 和手动成绩管理继续使用原有 DOM 与事件处理。

### 关键实现步骤
1. 在浏览器回归修改前状态，确认 Sakura 卡片当前可见，作为隐藏验证的对照。
2. 将 `index.html` 的 Sakura 容器改为 `<div class="import-section" hidden>`。
3. 刷新页面，验证卡片隐藏、无 Sakura 请求、无脚本错误、Token 缓存不变。
4. 回归其余三个导入入口、手动成绩管理、成绩展示和窄屏布局。
5. 更新 TODO 与 VERSION 记录。

### 回退策略
删除 Sakura 容器上的 `hidden` 属性即可恢复完整入口；无需数据迁移或缓存清理。

---

## [2026-11-16] 新增菌菌与 Sakura Bot 成绩来源 - 技术规划

### 总体方案
采用「共享适配器 + 分来源请求函数」。在 `index.html` 内分别实现菌菌和 Sakura 请求，共享响应解析、成绩归一化与提交逻辑。所有来源在成功导入后整体替换真实成绩，核心段位计算不感知数据来源。

参考实现位于 `F:\codes\taiko-rating-analyzer\src\utils\scoreImport.ts`，仅移植数据请求与转换思路，不引入 React、TypeScript 或构建流程。

### 模块划分
1. **来源请求层**
   - `importFromKinoko(apiKey, playerId)`：GET `https://kinoko.zorua.cn/api/v1/scores/hiroba`，携带 `Authorization: Bearer <API Key>`；玩家 ID 非空时附加 `player_id` 查询参数。
   - `importFromSakura(token)`：POST `https://sakura-bot.cn/api/public-score/by-token`，JSON 请求体为 `{ token }`。
   - 共享响应错误读取逻辑，HTTP 错误优先提取 `message`、`detail` 或 `error`。
2. **共享适配层**
   - 从 `data.playedRecords.scoreInfo`、`data.songs`、`data.scoreInfo`、`data.records`、`data.scores`、对应根字段、根 `data` 或根数组中定位首个成绩数组。
   - 兼容参考实现已支持的 ID、难度、得分、良、可、不可、连打和连击字段别名。
   - 输出 `{ song_no, level, high_score, high_score_result: [良, 可, 不可, 连打, 最大连击] }`。
   - 跳过无效歌曲 ID 或难度不在 1～5 的记录；没有有效记录时判定导入失败。
3. **共享提交层**
   - 抽取统一提交函数，供 donder、菌菌、Sakura 和 JSON 上传复用。
   - 成功时替换 `scoreData` → 调用 `buildScoreMaps()` → 写入 `5y3d_score_data` → 显示条数并跳转到「成绩展示－本篇」。
   - 失败时不修改 `scoreData` 或 `5y3d_score_data`。
4. **界面与凭据层**
   - 导入面板使用响应式来源卡片：桌面两列、窄屏单列。
   - 菌菌包含密码格式 API Key、可选数字玩家 ID；Sakura 包含密码格式 Token。
   - 新键：`5y3d_kinoko_api_key`、`5y3d_kinoko_player_id`、`5y3d_sakura_token`，加载时回填。
   - 每个来源使用独立状态文字，加载期间只禁用当前提交按钮。

### 数据流
```
来源表单 → 分来源请求 → 共享响应解析/字段适配 → 有效成绩校验
       → 整体替换 scoreData → 重建 Map → 写入 localStorage → 刷新矩阵
```

手动成绩仍由 `manualScoreMap` / `manualHighScoreMap` 独立管理，并保持高于真实成绩的读取优先级。新导入不会清除手动修改。

### 关键实现步骤
1. 抽取共享成绩提交函数并回归现有 donder、JSON 导入。
2. 移植并简化响应定位与字段归一化逻辑。
3. 实现菌菌和 Sakura 请求、输入校验、错误处理。
4. 新增响应式表单、状态提示和凭据持久化。
5. 执行适配样例、失败保护、持久化和现有功能回归。
6. 使用有效凭据在浏览器中验证两个真实接口。

### 风险与回退策略
- **响应差异**：以参考项目的容器路径和字段别名为兼容基线；无法识别时失败并保留旧成绩。
- **跨域限制**：`Authorization` 和 JSON POST 可能触发预检。若真实接口不允许当前站点跨域，纯静态方案无法绕过，需另行评估代理，不在本次范围内。
- **凭据风险**：Key/Token 保存在当前浏览器 localStorage，使用密码输入框并提供隐私提示。
- **回退**：移除两个新增来源的界面和请求函数即可；成绩仍使用原格式，无需迁移。共享提交函数可继续供原有来源使用。

### 验证约束
项目没有自动化测试或构建命令，不新增测试框架。通过浏览器样例与真实接口进行端到端验证；真实凭据由用户在页面输入，不写入文档、日志或对话。

---

## [2026-05-11] 曲名中日文切换 - 技术规划

### 总体方案
在现有详情面板的曲名渲染逻辑中增加一层语言选择。通过全局状态 `currentLang` 控制显示 `name_zh` 还是 `name`，切换时仅刷新展示层，不触发数据重算。

### 关键设计决策

1. **状态管理**
   - 新增全局变量 `currentLang`，取值为 `'zh'` 或 `'ja'`
   - 默认值 `'zh'`，优先从 `localStorage('5y3d_lang')` 恢复
   - 切换按钮点击后更新 `currentLang` → 写入 localStorage → 刷新详情面板

2. **曲名显示逻辑**
   - 统一封装 `getSongName(song)` 函数：
     - `currentLang === 'zh'` 且 `song.name_zh` 非空 → 返回 `song.name_zh`
     - 否则 → 返回 `song.name`
   - 调用点：仅 `buildDetailHTML` 中的课题曲列表渲染

3. **UI 位置**
   - 切换按钮放在 `h1` 标题右侧，使用 `display: flex` 水平排列
   - 按钮样式：小尺寸、圆角、当前选中态用蓝色背景区分

4. **刷新策略**
   - 切换语言后，若当前有展开的详情面板（`selectedCellKey` 不为 null）：
     - 先 `selectedCellKey = null`
     - 调用 `renderMatrix()` 重绘矩阵
     - 再模拟点击原单元格重新展开详情面板
   - 无需重新 fetch 数据或重建 scoreMap

### 文件改动点
- 修改 `index.html`：
  - `<style>` 中新增 `.lang-switch`、`.lang-btn`、`.lang-btn.active` 样式
  - `<body>` 中在 `h1` 旁插入语言切换按钮组
  - `<script>` 中新增 `currentLang` 变量、`loadLang()`、`switchLang(lang)`、`getSongName(song)` 函数
  - `<script>` 中修改 `buildDetailHTML()`，曲名显示调用 `getSongName(s)`

### 回退策略
- 纯展示层改动，移除切换按钮和相关函数即可 100% 回退

---

## [2026-05-11] 手动成绩编辑与假设分析 - 技术规划

### 总体方案
在现有成绩查询体系上增加一层「手动覆盖层」。手动修改的数据与真实数据物理隔离存储，查询时优先读取手动层。UI 上在详情面板的每首课题曲旁提供内联编辑入口，保存后实时刷新当前段位计算结果与矩阵图标。

### 关键设计决策

1. **数据隔离存储**
   - 新增 localStorage key：`5y3d_manual_scores`
   - 存储格式：`{"songNo_level": {"high_score_result": [g,o,b,r,c], "high_score": number}}`
   - 真实成绩 key `5y3d_score_data` 完全不动，确保不会污染

2. **查询优先级**
   修改 `getScore(songId, difficulty)` 与 `getHighScore(songId, difficulty)`：
   - 先从 `manualScoreMap` 查找（Key 格式与 scoreMap 相同：`${songNo}_${level}`）
   - 未命中则回退到 `scoreMap` / `highScoreMap`
   - 计算逻辑（`computeDaniResult`）完全复用，不感知数据来源

3. **手动数据加载**
   在 `buildScoreMaps()` 末尾增加：
   - 从 localStorage 读取 `5y3d_manual_scores`
   - 解析为 `manualScoreMap`（Map 结构，与 scoreMap 一致）
   - 同时维护 `manualHighScoreMap` 用于 `getHighScore()` 查询

4. **UI 编辑交互**
   - 详情面板每首课题曲的成绩行末尾增加「✏️ 编辑」小按钮
   - 点击后在该行下方插入编辑表单 DOM（5 个 `<input type="number">` + 保存/取消按钮）
   - 已有成绩时 input 预填充当前值（优先取手动值，其次真实值）
   - 无成绩时 input 预填充 0
   - 保存时校验：所有字段为非负整数
   - 保存后：写入 `manualScoreMap` → 写入 localStorage → 调用 `renderMatrix()` 重绘矩阵 → 重新展开当前详情面板

5. **视觉标记**
   - 在 `buildDetailHTML` 中，判断某首歌曲是否被手动修改（检查 `manualScoreMap.has(key)`）
   - 若是，在成绩区末尾追加一个 `<span class="manual-badge">🖊️ 手动</span>`
   - CSS 样式：小字、浅灰色背景、圆角

6. **重置功能**
   - 在「导入数据」面板的右侧（JSON 上传区下方）增加「重置手动修改」按钮
   - 点击后：`manualScoreMap.clear()` → `localStorage.removeItem('5y3d_manual_scores')` → 提示已重置
   - 若当前在「成绩展示」Tab，自动调用 `renderMatrix()` 刷新

### 文件改动点
- 修改 `index.html`：
  - `<style>` 中新增 `.edit-btn`、`.edit-form`、`.manual-badge`、`.reset-manual-btn` 样式
  - `<script>` 中新增 `manualScoreMap`、`manualHighScoreMap` 变量
  - `<script>` 中修改 `getScore()`、`getHighScore()`，增加手动层查询
  - `<script>` 中修改 `buildScoreMaps()`，增加手动数据加载
  - `<script>` 中修改 `buildDetailHTML()`，增加编辑按钮与手动标记
  - `<script>` 中新增 `startEditSong(...)`、`saveManualScore(...)`、`cancelEditSong(...)`、`resetManualScores()` 函数
  - `<body>` 中「导入数据」面板增加「重置手动修改」按钮

### 回退策略
- 手动数据与真实数据完全隔离，删除 `5y3d_manual_scores` 即可 100% 回退
- 若编辑功能异常，可注释掉 `buildDetailHTML` 中的编辑按钮渲染，不影响核心矩阵展示

---

## [2025-04-14] 课题曲成绩详细展示 - 技术规划

### 总体方案
在现有详情面板的"课题曲"列表中，为每首 `<li>` 元素追加成绩统计区。成绩区采用内联块（`inline-block`）布局，通过固定宽度样式实现三行对齐效果。

### 关键设计决策

1. **DOM 结构调整**
   每个课题曲 `<li>` 分为两个区域：
   - **信息区**：`序号. 曲名 [难度星数] ID:乐曲id`
   - **成绩区**：`良:xxx 可:xxx 不可:xxx 连打:xxx 连击:xxx/xxx`

   两区之间用分隔符 `—` 连接。

2. **对齐实现**
   成绩区内部拆分为多个 `.stat-item` 块，每个块再拆分为 `.stat-label`（标签）和 `.stat-val`（数值）。
   - `.stat-label`：固定宽度（如 `3em`），右对齐
   - `.stat-val`：固定宽度（如 `5em`），左对齐
   - 这样三首歌曲的成绩数据能在列方向上自然对齐

3. **全连高亮**
   在渲染时判断 `high_score_result[4] >= song.notes`，若成立则为连击数的 `<span>` 添加一个类名（如 `.stat-highlight`），设置 `font-weight: bold`。

4. **未游玩处理**
   当 `song_id === -1` 或成绩数据未匹配到时，成绩区整个替换为 `<span class="song-missing">未游玩</span>`，不再渲染各字段。

### 文件改动点
- 修改 `index.html` 中的 `buildDetailHTML` 函数（课题曲列表渲染逻辑）
- 修改 `index.html` 中的 `<style>`（新增 `.stat-item`、`.stat-label`、`.stat-val`、`.stat-highlight` 样式）

### 兼容性
纯 CSS 方案，无新增 JS 依赖，不引入额外库。

---

## [2025-04-09] v1.0.0 初始版本技术规划

### 总体方案
采用**单文件纯静态页面**方案，不引入任何构建工具或前端框架。所有逻辑集中在一个 `index.html` 中，通过原生 `fetch()` 加载本地 JSON 数据文件，由 Vanilla JavaScript 完成数据解析、成绩计算和 DOM 渲染。

### 模块划分

| 模块 | 职责 | 所在位置 |
|-----|------|---------|
| 数据加载 | 并行 fetch 段位数据和成绩数据 | `index.html` `<script>` |
| 成绩索引 | 构建 `Map<"songNo_level", highScoreResult>` 用于快速查询 | `index.html` `<script>` |
| 矩阵渲染 | 按版本×段位生成表格，每格展示理论合格结果图标 | `index.html` `<script>` |
| 合格计算 | 对每首课题曲匹配成绩，按条件类型聚合，对比 red/gold 条件 | `index.html` `<script>` |
| 框判定 | 根据三曲全良/全连状态判定 Perfect / FullCombo / Normal | `index.html` `<script>` |
| 详情面板 | 点击单元格展开该行下方详情，展示课题曲和条件对比 | `index.html` `<script>` |
| 样式渲染 | 矩阵表格样式、Sticky 表头、响应式适配、详情面板卡片式布局 | `index.html` `<style>` |

### 数据流设计

```
dani_data.json ──┐
                  ├─→ index.html ──→ 解析/计算 ──→ DOM 渲染 ──→ 用户交互
score_example.json─┘
```

### 关键技术决策

1. **无构建工具**：直接维护 `index.html`，降低项目门槛，便于快速迭代
2. **Map 索引成绩**：Key 格式为 `${songNo}_${level}`，查询复杂度 O(1)
3. **矩阵按列固定顺序渲染**：列顺序由前端 `DANI_ORDER` 数组硬编码，确保各版本段位对齐
4. **魂槽条件仅展示不计算**：由于成绩数据中无魂槽信息，`gauge` 类型条件跳过计算，仅在详情面板展示要求值
5. **里谱面兼容**：`difficulty: 5` 直接匹配 `level: 5` 的成绩数据

### 文件改动点
- 新建 `index.html`（页面入口）
- 新建 `dani_datas/dani_data.json`（v3.0 段位配置数据）
- 新建 `score_example.json`（玩家成绩示例数据）
- 新建 `dani_score_logo/*.webp`（合格状态图标素材）

### 风险与回退策略
- **风险**：`score_example.json` 约 70k 行，低端设备加载较慢 → 后续可考虑懒加载或数据分片
- **风险**：颜色版大量曲目 `song_id = -1`，无法匹配成绩 → 当前标记为"未完全游玩"，后续可补充曲库匹配
- **回退**：纯静态页面无服务端依赖，任何时刻回滚只需替换 `index.html` 即可

---

## [2025-04-19] 外传数据修复与 score 条件支持 - 技术规划

### 总体方案
修复 `gaiden_data.json` 中的数据错误，并在 `index.html` 的成绩计算与详情展示模块中新增对 `score` 条件类型的支持。`score` 使用玩家成绩 JSON 中的 `high_score` 字段，计算方式与其他数值型条件完全一致（shared 求和 / per_song 单曲折算）。

### 关键设计决策

1. **数据修复**
   - `gaiden_014`（烈伝！日本一決定戦2010）三曲 notes 分别为 640 + 777 + 728 = 2145，将 `total_notes` 从 2130 改为 2145

2. **`score` 条件类型定义**
   - 在 `TYPE_LABELS` 中增加 `score: '得分'`
   - 在 `json_structure_design.md` 的条件类型表中追加 `score` 行
   - 在 `AGENTS.md` 的条件类型对照表中追加 `score` 行

3. **成绩索引扩展**
   - 现有 `scoreMap`：Key 为 `${songNo}_${level}`，Value 为 `high_score_result`（数组）
   - 新增 `highScoreMap`：Key 格式相同，Value 为 `high_score`（整数，单首歌曲总得分）
   - 新增 `getHighScore(songId, difficulty)` 函数，供 `computeDaniResult` 调用

4. **合格计算扩展**
   - `computeDaniResult` 中 `songResults` 每项增加 `highScore` 字段
   - `values` 对象增加 `score: 三曲 highScore 之和`
   - `perSongValues` 增加 `score` 数组（每曲的 `highScore`）
   - 合格判定循环本身已是泛型（通过 `values[typeKey]` / `perSongValues[typeKey]` 取值），无需额外改动即可支持 `score`

5. **详情面板展示**
   - `buildDetailHTML` 中对 `score` 条件的渲染走现有的 `shared` / `per_song` 分支，无需新增 DOM 结构
   - 仅需确保 `TYPE_LABELS[cond.type]` 能正确映射为中文标签

### 文件改动点
- 修改 `dani_datas/gaiden_data.json`：修正 `gaiden_014.total_notes`
- 修改 `index.html`：
  - `<script>` 中新增 `highScoreMap`、`getHighScore()`
  - `<script>` 中 `TYPE_LABELS`、`values`、`perSongValues` 增加 `score`
- 修改 `dev_doc/json_structure_design.md`：条件类型表追加 `score`
- 修改 `AGENTS.md`：条件类型对照表追加 `score`

### 回退策略
- 纯数据与前端展示层改动，不涉及后端
- 若 `score` 支持异常，移除 `TYPE_LABELS` 中的 `score` 条目即可让该条件显示为原始英文，计算逻辑不受影响（因为计算不依赖标签）

---

## [2025-04-17] 本传/外传 Tab 切换 - 技术规划

### 总体方案
在现有 `index.html` 中增加一个轻量的 Tab 导航栏，通过全局状态 `currentTab` 控制矩阵渲染内容。本阶段仅实现 UI 骨架和本传矩阵的完整展示，外传视图用占位符占位。

### 关键设计决策

1. **状态管理**
   - 新增全局变量 `currentTab`，取值为 `'main'` 或 `'extra'`
   - Tab 切换时更新 `currentTab`，关闭已展开的详情面板（`selectedCellKey = null`），然后调用 `renderMatrix()`

2. **DOM 结构**
   - 在 `#app` 内部、`.matrix-wrapper` 上方插入 `.tab-bar`
   - `.tab-bar` 包含两个按钮，通过 `.active` 类区分选中态
   - 矩阵表格 `#matrix` 仍放在 `.matrix-wrapper` 内，切换时清空并重绘

3. **本传渲染**
   - 复用现有 `DANI_ORDER` 和 `DANI_NAME_MAP`
   - 逻辑完全不变

4. **外传占位**
   - 当 `currentTab === 'extra'` 时：
     - 清空 `#matrix`
     - 在 `.matrix-wrapper` 内（或 `#matrix` 位置）显示一个居中的占位提示 `<div>`
   - 后续只需把占位替换为 `EXTRA_DANI_ORDER` 的矩阵渲染逻辑即可

5. **样式设计**
   - Tab 栏采用 flex 布局，按钮等高
   - 未选中：白底灰字；选中：白底蓝字 + 底部蓝色下划线（或浅蓝背景）
   - 与现有 `#app` 容器同宽，位于 `.matrix-wrapper` 上方

### 文件改动点
- 修改 `index.html` 的 `<style>`：新增 `.tab-bar`、`.tab-btn`、`.tab-btn.active` 样式
- 修改 `index.html` 的 `<body>`：在 `#app` 中插入 Tab 按钮
- 修改 `index.html` 的 `<script>`：
  - 新增 `currentTab` 变量
  - 修改 `renderMatrix()`，根据 `currentTab` 分支处理
  - 新增 `switchTab(tab)` 函数
  - 在 `loadData()` 完成后默认渲染本传

### 回退策略
- 纯客户端改动，不修改 JSON 数据结构
- 若 Tab 功能异常，可直接注释掉 Tab DOM 和 `renderMatrix` 分支，恢复到之前的纯矩阵页面

---

## [2025-04-19] 外传面板实际渲染 - 技术规划

### 总体方案
将「外传」Tab 的占位提示替换为基于 `dani_datas/gaiden_data.json` 的实际段位矩阵。数据加载、合格计算、详情面板全部复用现有逻辑，仅需在矩阵渲染层增加外传分支。

### 关键设计决策

1. **数据加载**
   - `loadData()` 中增加 `fetch('dani_datas/gaiden_data.json')`，与现有数据并行加载
   - 解析后存入全局变量 `extraDanniData`
   - 失败时不阻断页面，外传 Tab 降级显示错误提示

2. **矩阵渲染**
   - `renderMatrix()` 中 `currentTab === 'extra'` 分支：
     - 移除占位符 `<div>`，恢复表格显示
     - 表头第一列为「版本」，后续列直接使用各段位 `dani.name`（日文原名）
     - 列顺序遵循 JSON 中 `version.danis` 数组顺序（用户已确认）
     - 行遍历 `extraDanniData.versions`，每行构建 `daniMap` 后按表头顺序填充单元格
     - 单元格内容生成逻辑完全复用：调用 `computeDaniResult(dani)`，根据 `hasMissing` / `clear` / `frame` 渲染图标或文字

3. **详情面板适配**
   - `toggleDetail()` 中 `detailCell.colSpan` 当前写死为 `allDaniIds.length + 1`（本传 26 列）
   - 改为动态读取当前表格表头列数：`document.querySelectorAll('#matrix thead th').length`
   - 这样无论本传（26 列）还是外传（~61 列）都能正确跨列

4. **交互复用**
   - `computeDaniResult`、`buildDetailHTML`、`formatValue` 等函数对 dani 对象结构无本传/外传假设，直接复用
   - 点击单元格 → `toggleDetail` → 展开详情面板 → 展示课题曲与条件对比，流程完全一致

### 文件改动点
- 修改 `index.html`：
  - `<script>` 中 `loadData()` 增加 `gaiden_data.json` fetch
  - `<script>` 中新增 `extraDanniData` 变量
  - `<script>` 中 `renderMatrix()` 重写 `extra` 分支
  - `<script>` 中 `toggleDetail()` 修改 `colSpan` 为动态计算

### 回退策略
- 纯客户端展示层改动，数据结构不受影响
- 若外传渲染异常，可将 `renderMatrix()` 的 `extra` 分支恢复为占位提示，本传完全不受影响

---

## [2025-04-19] 查分页面（导入数据）- 技术规划

### 总体方案
在现有单页面架构下，将顶部 Tab 升级为两层结构：
- **顶层 Tab**：「导入数据」|「成绩展示」
- **成绩展示子 Tab**：「本篇」|「外传」

导入数据面板提供两种成绩来源：donder 查分器 API 同步、本地 JSON 文件上传。成绩成功导入后存入浏览器 `localStorage`，并自动跳转到「成绩展示-本篇」。

### 关键设计决策

1. **Tab 嵌套结构**
   - 顶层 `.main-tab-bar` 控制「导入数据面板」与「成绩展示面板」的显隐
   - 成绩展示面板内嵌 `.sub-tab-bar`（原 `tab-bar`），控制本篇/外传矩阵切换
   - 使用 CSS `.panel.active` 控制显隐，避免频繁的 DOM 重建

2. **数据加载优先级**
   ```
   localStorage ('5y3d_score_data') → 存在且合法 → 直接使用
                                     ↓ 不存在或解析失败
   fetch('score_example.json')     → 作为默认数据加载
   ```
   段位数据（dani_data.json / gaiden_data.json）仍通过并行 fetch 加载，不受成绩来源影响。

3. **localStorage 键设计**
   - `5y3d_donder_id`：缓存用户输入的 donder ID，页面加载时自动回填
   - `5y3d_score_data`：缓存成绩 JSON 字符串，页面加载时优先解析

4. **API 同步逻辑**
   - URL：`https://hasura.llx.life/api/rest/donder/get-score?id={id}`
   - 使用标准 `fetch()` GET 请求
   - 错误处理：HTTP 错误、JSON 解析错误、CORS 网络错误均需给出中文提示
   - CORS 特殊提示：若遇到 `Failed to fetch` / `NetworkError`，提示用户可能因跨域限制导致失败，建议改用 JSON 上传
   - 同步成功后：更新 scoreMap → 写入 localStorage → 延迟 800ms 自动跳转至「成绩展示-本篇」

5. **JSON 上传逻辑**
   - 使用 `<input type="file" accept=".json">`
   - FileReader 读取文本 → JSON.parse → 简单字段校验（是否为数组、是否含 `song_no` / `high_score_result`）
   - 成功后：更新 scoreMap → 写入 localStorage → 自动跳转

6. **向后兼容**
   - `computeDaniResult`、`buildDetailHTML`、`toggleDetail` 等核心函数完全不动
   - `renderMatrix` 仅将 `currentTab` 变量名改为 `currentSubTab`，逻辑不变

### 文件改动点
- 修改 `index.html`：
  - `<body>`：重写 Tab 与面板 DOM 结构
  - `<style>`：新增 `.main-tab-bar`、`.sub-tab-bar`、`.import-card`、`.input-group` 等样式
  - `<script>`：新增 `currentMainTab` / `currentSubTab`、数据加载优先级、`syncFromApi`、`handleFileSelect`、localStorage 读写

### 风险与回退策略
- **CORS 风险**：第三方 API 可能不支持浏览器跨域。已加入友好错误提示，引导用户 fallback 到 JSON 上传
- **localStorage 容量风险**：score_example.json 约 2MB，localStorage 一般限制 5-10MB，容量充足。若超限可后续迁移到 IndexedDB
- **回退**：若导入功能异常，用户仍可使用默认的 score_example.json 数据查看矩阵

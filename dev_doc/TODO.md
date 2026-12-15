# 开发任务清单（TODO.md）

> 本文件用于跟踪计划中的开发任务与实现进度。
> 每次新增任务请在文件顶部追加，按时间倒序排列。

---

## [2026-12-15] 临时屏蔽 Sakura Bot 成绩导入

> **状态**：✅ 已完成
> **实施约束**：只隐藏 Sakura 导入卡片，保留其 JavaScript 和 Token 缓存；不修改其他导入来源、成绩数据或段位计算。

- [x] 任务 1：在修改前通过浏览器确认 Sakura 卡片可见，记录隐藏验证的对照结果
- [x] 任务 2：为 `index.html` 的 Sakura `.import-section` 添加 `hidden` 属性
- [x] 任务 3：验证 Sakura 卡片及控件不可见、无 Sakura 请求、无脚本错误且 Token 缓存不变
- [x] 任务 4：回归 donder、菌菌、本地 JSON、手动成绩管理、成绩展示及窄屏布局
- [x] 任务 5：更新 REQUIREMENTS_DOC.md 验收状态、VERSION.md 和本任务状态，清理验证临时产物

---

## [2026-11-16] 新增菌菌与 Sakura Bot 成绩来源

> **状态**：开发已完成，真实接口待验收
> **实施约束**：只修改 `index.html` 的导入层与对应样式；不新增依赖、测试框架或后端，不改段位计算与数据文件。

- [x] 任务 1：抽取共享成绩提交函数，统一校验、整体替换、Map 重建、localStorage 持久化与成功跳转
  - [x] 1.1 从 `syncFromApi()` 和 `handleFileSelect()` 提取共享提交函数，接收当前项目成绩数组与状态元素
  - [x] 1.2 提交前确认数据为非空数组；替换 `scoreData`，调用 `buildScoreMaps()`，写入 `5y3d_score_data`
  - [x] 1.3 统一成功条数提示和跳转「成绩展示－本篇」；存储失败时不得表现为完整成功
  - [x] 1.4 保留 donder ID 保存、JSON 文件输入清空等来源专属行为
- [x] 任务 2：实现共享响应定位与字段归一化适配器，输出当前项目成绩格式
  - [x] 2.1 添加对象判断、有限数值转换、成绩数组定位和单条记录归一化辅助函数
  - [x] 2.2 按 DESIGN.md 的顺序检查 `playedRecords.scoreInfo`、`songs`、`scoreInfo`、`records`、`scores`、`data` 与根数组
  - [x] 2.3 映射歌曲 ID、难度、得分及良/可/不可/连打/连击字段别名，生成 `high_score_result`
  - [x] 2.4 跳过无效 ID 和难度记录；响应无法解析或没有有效成绩时抛出中文错误
- [x] 任务 3：实现菌菌 API 请求、API Key/可选数字玩家 ID 校验及错误处理
  - [x] 3.1 实现 GET 请求、Bearer Authorization 和可选 `player_id` 查询参数
  - [x] 3.2 实现表单处理：必填 Key、数字玩家 ID、保存凭据、调用适配器和共享提交函数
  - [x] 3.3 解析 HTTP 错误中的 `message/detail/error`；网络与跨域失败显示友好提示
- [x] 任务 4：实现 Sakura Bot API 请求、Token 校验及错误处理
  - [x] 4.1 实现 POST 请求、`Content-Type: application/json` 和 `{ token }` 请求体
  - [x] 4.2 实现表单处理：必填 Token、保存凭据、调用适配器和共享提交函数
  - [x] 4.3 复用共享 HTTP、JSON、网络与跨域错误处理
- [x] 任务 5：调整导入面板为响应式来源卡片，保留 donder、JSON 与手动成绩管理
  - [x] 5.1 新增菌菌与 Sakura 表单、密码输入框、来源说明、同步按钮和独立状态元素
  - [x] 5.2 调整 `.import-card` 为桌面两列、窄屏单列，移除不再适用的分隔线布局
  - [x] 5.3 加载期间只禁用当前来源按钮；保留手动成绩管理入口与现有操作逻辑
- [x] 任务 6：实现菌菌与 Sakura 凭据的 localStorage 保存、加载回填及独立加载状态
  - [x] 6.1 在 `loadData()` 中读取 `5y3d_kinoko_api_key`、`5y3d_kinoko_player_id`、`5y3d_sakura_token`
  - [x] 6.2 提交时保存去除首尾空白后的凭据，界面增加“仅保存在当前浏览器”提示
  - [x] 6.3 验证凭据不会写入成绩 JSON、日志或详情面板
- [x] 任务 7：验证有效转换、整体替换、失败不覆盖、刷新持久化与手动成绩隔离
  - [x] 7.1 用样例覆盖各响应容器和字段别名，核对 ID、难度、得分与五项判定值
  - [x] 7.2 验证无效 ID/难度被跳过，空数据、无效 JSON、HTTP/网络错误不修改内存成绩或本地缓存
  - [x] 7.3 预先放入旧成绩再导入，确认整体替换而非按键合并；刷新后恢复新成绩与凭据
  - [x] 7.4 验证手动成绩仍优先显示，重置手动修改后回到新导入成绩
- [x] 任务 8：回归 donder、JSON、本篇、外传、详情面板和 score 条件
  - [x] 8.1 启动静态服务器，在浏览器检查四个来源表单与移动端单列布局
  - [x] 8.2 回归 donder 和 JSON 成功/失败路径，确认共享提交未改变来源专属行为
  - [x] 8.3 检查本篇/外传矩阵、详情、全良/全连图标、score 合计与单曲条件、手动编辑和中日文切换
- [ ] 任务 9：使用有效凭据完成菌菌与 Sakura 真实接口端到端验证
  - [ ] 9.1 用户在页面输入有效菌菌凭据，确认请求、转换、保存与矩阵刷新；记录导入条数和跨域结果，不记录凭据
  - [ ] 9.2 用户在页面输入有效 Sakura Token，完成同等验证
  - [ ] 9.3 若真实响应与参考结构不同，先补充样例和适配规则再回归；若跨域被拒，暂停并提交代理方案供用户决策
- [x] 任务 10：开发完成后更新 VERSION.md 并同步勾选任务状态
  - [x] 10.1 仅在上述验证完成后勾选对应任务；真实接口未验证时明确保留任务 9
  - [x] 10.2 更新 `VERSION.md`，汇总新增来源、适配规则、凭据存储和已知限制
  - [x] 10.3 检查工作区，删除验证产生的临时文件，不提交或保留无关产物

---

## [2026-05-11] 曲名中日文切换

> **状态**：✅ 已完成

- [x] 任务 1：新增 `currentLang` 变量与 localStorage 持久化（`5y3d_lang`）
- [x] 任务 2：封装 `getSongName(song)` 函数，支持 zh/ja 切换与 null 回退
- [x] 任务 3：页面顶部增加「中 / 日」切换按钮及 CSS 样式
- [x] 任务 4：修改 `buildDetailHTML()`，曲名渲染调用 `getSongName()`
- [x] 任务 5：实现 `switchLang()`，切换后刷新矩阵与保持详情面板展开
- [x] 任务 6：测试场景：中文显示、null 回退日文、切换实时生效、刷新持久化
- [x] 任务 7：更新 REQUIREMENTS_DOC.md / DESIGN.md / TODO.md / VERSION.md

---

## [2026-05-11] 手动成绩编辑与假设分析

> **状态**：✅ 已完成

- [x] 任务 1：新增 `manualScoreMap` / `manualHighScoreMap` 变量，修改 `getScore()` / `getHighScore()` 增加手动层查询
- [x] 任务 2：修改 `buildScoreMaps()`，从 localStorage 加载 `5y3d_manual_scores`
- [x] 任务 3：在详情面板每首课题曲旁增加「编辑」按钮，点击展开/收起编辑表单
- [x] 任务 4：实现 `saveManualScore()` —— 校验输入、写入 Map 与 localStorage、刷新矩阵与详情面板
- [x] 任务 5：在详情面板中对手动修改的成绩显示 🖊️ 视觉标记
- [x] 任务 6：在「导入数据」面板增加「重置手动修改」按钮，实现 `resetManualScores()`
- [x] 任务 7：测试场景：未游玩歌曲手动赋值、已游玩歌曲覆盖、重置后恢复真实成绩、刷新页面持久化
- [x] 任务 8：更新 REQUIREMENTS_DOC.md / DESIGN.md / TODO.md / VERSION.md

---

## [2025-04-14] 课题曲成绩详细展示

> **状态**：✅ 已完成

- [x] 修改详情面板课题曲 DOM 结构，拆分为"信息区 + 成绩区"
- [x] 实现成绩字段的提取与格式化（良/可/不可/连打/连击）
- [x] 添加 CSS 样式实现成绩区三行对齐
- [x] 实现全连高亮（连击数 = note 数时加粗）
- [x] 处理未游玩状态统一显示
- [x] 更新 VERSION.md 并标记完成

---

## [2025-04-09] v1.0.0 初始版本开发任务

> **状态**：✅ 全部完成

- [x] 搭建单文件静态页面骨架（HTML + CSS + JS）
- [x] 实现段位矩阵渲染（版本为行、段位为列）
- [x] 实现成绩数据加载与 Map 索引构建
- [x] 实现段位合格计算逻辑（shared / per_song 条件聚合与比较）
- [x] 实现附加框判定（Perfect / FullCombo / Normal）
- [x] 实现矩阵单元格图标显示规则（8 种图标 + 未完全游玩 + NotClear）
- [x] 实现详情面板展开/收起交互
- [x] 实现详情面板内容渲染（课题曲列表、条件对比、魂槽特殊处理）
- [x] 准备段位配置数据（`dani_data.json` v3.0，含 10 个版本）
- [x] 准备玩家成绩示例数据（`score_example.json`）
- [x] 补充项目文档（`AGENTS.md`、`requirements_doc.md`、`json_structure_design.md`）
- [x] 修复段位 ID 拼写不一致问题（`beginner`→`shokyu`、`chojin`→`choujin`）

---

## [2025-04-19] 外传面板实际渲染与成绩展示

> **状态**：✅ 已完成

- [x] 任务 1：`loadData()` 增加并行 fetch `dani_datas/gaiden_data.json`
- [x] 任务 2：`renderMatrix()` 重写 `extra` 分支，渲染实际外传段位矩阵
- [x] 任务 3：`toggleDetail()` 中 `colSpan` 改为动态读取表头列数
- [x] 任务 4：验证外传矩阵渲染、点击详情、条件计算与本传一致
- [x] 任务 5：更新 REQUIREMENTS_DOC.md / DESIGN.md / TODO.md / VERSION.md

---

## [2025-04-19] 外传数据修复与 score 条件支持

> **状态**：✅ 已完成

- [x] 任务 1：修复 `gaiden_data.json` 中 `gaiden_014` 的 `total_notes`（2130 → 2145）
- [x] 任务 2：更新 `json_structure_design.md`，在条件类型表中追加 `score`
- [x] 任务 3：更新 `AGENTS.md`，在条件类型对照表中追加 `score`
- [x] 任务 4：修改 `index.html`，新增 `highScoreMap` 与 `getHighScore()`
- [x] 任务 5：修改 `index.html`，在 `TYPE_LABELS`/`values`/`perSongValues` 中增加 `score`
- [x] 任务 6：运行完整性检查脚本验证 `gaiden_data.json` 无 ERROR
- [x] 任务 7：更新 VERSION.md 并标记完成

---

## [2025-04-17] 本传/外传 Tab 切换

> **状态**：✅ 已完成

- [x] 任务 1：在 `index.html` 中增加 Tab 栏 HTML 与 CSS 样式
- [x] 任务 2：实现 `switchTab()` 与 `renderMatrix()` 分支逻辑
- [x] 任务 3：本传 Tab 保持现有矩阵完整功能
- [x] 任务 4：外传 Tab 显示占位提示
- [x] 任务 5：更新 VERSION.md 并标记完成

---

## [2025-04-19] 查分页面（导入数据）开发

> **状态**：✅ 已完成

- [x] 任务 1：修改 `index.html` body 结构，增加顶层 Tab（导入数据 / 成绩展示）与导入数据面板
- [x] 任务 2：修改 CSS，增加 `.main-tab-bar`、`.sub-tab-bar`、导入表单、状态提示等样式
- [x] 任务 3：修改 JS 状态管理（`currentMainTab` / `currentSubTab`），重写 `switchMainTab` / `switchSubTab`
- [x] 任务 4：修改 `loadData()`，实现成绩数据加载优先级：localStorage → score_example.json
- [x] 任务 5：实现 `syncFromApi()`，调用 donder 查分器 API，处理成功/失败/CORS 情况
- [x] 任务 6：实现 `handleFileSelect()`，支持 JSON 文件上传、解析、校验与存储
- [x] 任务 7：实现 localStorage 读写（`5y3d_donder_id`、`5y3d_score_data`），页面加载时自动恢复
- [x] 任务 8：验证本篇/外传矩阵渲染、详情面板、条件计算不受 Tab 重构影响
- [x] 任务 9：更新 VERSION.md

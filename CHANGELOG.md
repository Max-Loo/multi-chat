# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [0.5.21] - 2026-12-19

### 🔧 杂项

- **更新版本 v0.5.21**：同步 `package.json`、`src-tauri/Cargo.toml`、`src-tauri/tauri.conf.json` 与 `Cargo.lock` 中的版本号

---

## [0.5.20] - 2026-12-07

### 🔧 杂项

- **同步 openspec skills 支持生命周期动作**：更新 13 个 openspec skill 定义（15 个文件，+141/-134 行）
  - 各步骤 skill 支持 lifecycle actions 配置与触发，store 作用域命令列表新增 `lifecycle actions`
  - `openspec-onboard` 改为复用已安装的 propose/apply workflow，不再内置独立流程
  - `openspec/references/answers.md` 新增 checks and actions 说明，移除过时的 `without-skills.md` 参考

---

## [0.5.19] - 2026-11-28

### 🔧 杂项

- **`.claude/skills` 收敛为 `.agents` 符号链接并新增 openspec skill**：
  - 删除 `.claude/skills/` 下逐个符号链接与实体 skill（explaining-code、health），`.claude/skills` 整体改为指向 `../.agents/skills` 的符号链接，skills 统一收敛管理
  - 新增 `.agents/skills/openspec/`（含 SKILL.md 与 references/ 参考文档）
- **CI Node 版本升级至 24**：`build-and-release.yml` 中 setup-node 的 node-version 由 22 升级为 24

---

## [0.5.18] - 2026-11-25

### 📝 文档变更

- **精简 AGENTS.md，文档维护原则迁至 docs/conventions**：
  - 新增 `docs/conventions/doc-maintenance.md`：汇总内容分类规则、文档拆分决策树、添加新内容检查清单、优先级原则、`docs/` 目录结构规范、维护规范与文档同步要求，AGENTS.md 原整章迁出仅留一行指针
  - 更新 `docs/README.md`：文档索引新增文档维护约定条目
- **新增「分叉前先对齐」工作规范**：需求存在 ≥ 2 种合理解释时，禁止在思维链中推演未确认分支、对齐前只读侦察最多 1 轮、零顺手扩写；采用单轮合并确认，有限方案选择调用结构化提问工具（推荐项置顶），开放式目标澄清用单句纯文本提问
- **合并使用规范**：原「Skill / 子智能体 / MCP / 工具使用规范」四个小节合并为一节，执行任务后在响应中统一列举本次使用的 Skill、子智能体、MCP 和调用的工具
- **收窄代码注释要求**：中文注释范围从「函数、类型、变量」调整为「导出的函数、类型和非显而易见的逻辑」，自解释的局部变量不强制
- **补充项目概述**：项目概述新增 Multi-Chat 一句话定位描述（多模型聊天桌面应用，同一会话同时提问并对比回答）
- **精简工作规范第 7 条**：「先读后写」移除「不确定代码结构原因时先提问」尾句

---

## [0.5.17] - 2026-11-24

### 🔧 杂项

- **增强 OpenSpec 归档冲突检查**：`openspec-archive-change` 工作流将归档目标名检查前置，避免冲突时已写入主 spec 才失败
  - 归档前提前记录目标名 `<target-name>`：变更名已带 `YYYY-MM-DD-` 前缀则原样使用，否则叠加当前日期前缀；若归档目录已存在同名目标，在写入任何主 spec 前停止并报告冲突，保持 `changeRoot` 原位，并建议重命名现有归档或本变更
  - 同步选项确认后、移动归档目录前再次校验目标名；移动步骤改为复用已记录的目标名，不再二次生成
- **调整规划完成提示语**：`openspec-continue-change` 在规划完成时的提示从「先审查方案再开始实施」改为引导用户准备好后主动申请实施
- **更新 `.gitignore`**：新增 `.worktrees` 与 `worktress` 忽略规则

---

## [0.5.16] - 2026-11-19

### 🔧 杂项

- **移除 `.trae` / `.zcode` 平台目录**：删除两个平台目录下全部 30 个文件（均为指向 `.agents/skills/` 单一来源的符号链接与命令），目录随之移除
  - 删除 `.trae/skills/` 下 15 个符号链接（12 个 openspec skills + commit-draft / review-proposal / software-design-philosophy）及 `.trae/commands/review-proposal.md`
  - 删除 `.zcode/skills/` 下 14 个符号链接（12 个 openspec skills + commit-draft / review-proposal）
  - `.agents/skills/.openspec-target` 目标 agent 列表同步调整：移除 `trae` / `zcode`（own-files），新增 `agents` / `dsh`

---

## [0.5.15] - 2026-11-19

### 🔧 杂项

- **OpenSpec skills 调整为 project scope 并同步生成产物**：6 个平台目录（`.agents` / `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode`）下 170 个文件同步更新，skills 收敛为 `.agents/skills/` 单一来源
  - `openspec/config.yaml` 新增 `skillsScope: project` 配置项，skills 由项目侧管理
  - `.agents/skills/.openspec-target` 目标 agent 列表从 `codex` 扩展至 6 个（`claude` / `codex` / `opencode` / `pi` / `trae` / `zcode`），其中 `claude` / `trae` / `zcode` 为 own-files 模式
  - 更新 `.agents/skills/` 下 13 个 openspec skill 定义：移除 `generatedBy` 元数据，移除各平台 slash command 硬编码引用（改为通用 skill 名称引用），blocked 状态提示改为展示缺失产物与 CLI 恢复步骤
  - 删除 `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode` 五个平台目录下的旧 opsx commands 与 skills 完整副本（约 2.8 万行）
  - 新增 `.claude` / `.trae` / `.zcode` 三套 skills 符号链接，指向 `.agents/skills/` 单一来源

---

## [0.5.14] - 2026-10-24

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.15.0**：6 个平台目录（`.agents` / `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode`）下 77 个自动生成的文件同步更新
  - verify 工作流更新 REMOVED 需求匹配规则：由近似名称扫描改为按规范化名称精确匹配（大小写敏感），与 OpenSpec 应用 REMOVED 块的规则保持一致；措辞相近的标题不再视为匹配，重命名需求应归入 RENAMED
  - 基线恢复指引补充：主 spec 中近名 ADDED 需求已替换原需求的场景，也纳入从 git 历史恢复需求基线的触发条件

---

## [0.5.13] - 2026-10-18

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.14.3**：6 个平台目录（`.agents` / `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode`）下 102 个自动生成的文件同步更新
  - 新增输出路径安全校验：产物输出路径在解析符号链接后仍须位于 `changeRoot` 内（校验父目录与已存在文件），否则停止并告知用户
  - 产物补全增强：委托 skill/command 创建产物时，仅在其能写入已校验路径时调用，否则停止并告知用户
  - verify 工作流增强 REMOVED 需求验证：先从主 spec（必要时经 git 历史）恢复需求基线，再搜索残留实现；无可用基线时标记 not verified，不得视为通过

---

## [0.5.12] - 2026-10-10

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.14.1**：6 个平台目录（`.agents` / `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode`）下 117 个自动生成的文件同步更新
  - verify 工作流新增 Not applicable / Not verified 区分，并补充 REMOVED / RENAMED 需求检查
  - archive 工作流任务统计改用 CLI 数据，归档前新增 sync 结构校验
  - continue 工作流支持补全因中断而部分写入的 glob 产物：检测缺失文件并仅补写缺失部分

---

## [0.5.11] - 2026-09-21

### 📝 文档变更

- **精简 AGENTS.md 工作规范**：删除第 6 条工作规范「Token 预算必须遵守」，工作规范由十二条精简为十一条，后续条目重新编号
- **更新文档统计**：同步更新「当前文档状态」章节的总行数统计（218 → 229 行）

---

## [0.5.10] - 2026-09-20

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.13.1**：6 个平台目录（`.agents` / `.claude` / `.opencode` / `.pi` / `.trae` / `.zcode`）下 132 个自动生成的文件同步更新
  - 各 skill description 增加触发短语（如 "opsx new"），提升 skill 自动激活的匹配率
  - 新增项目初始化检查流程，避免在未初始化 OpenSpec 的项目中误创建 `openspec/` 目录

---

## [0.5.9] - 2026-09-08

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.12.0**：5 个平台目录（`.agents` / `.claude` / `.opencode` / `.trae` / `.zcode`）下 72 个自动生成的文件同步更新
  - explore 模式新增 "Planning a Change" 章节：规划变更时提供聚焦式探索提问与决策引导，先查证代码与 artifacts 再向用户提问，按依赖顺序逐个解决阻塞性决策
  - ff-change / propose 工作流新增「起草前检查相关项目」指导：起草 artifact 前先只读检查相关实现、测试、配置与文档，让范围、方案和任务基于实际代码而非假设
  - 新增 `.pi/` 平台支持：Pi 工具的 12 个 skills 与 12 个 prompts

---

## [0.5.8] - 2026-08-27

### 🔧 杂项

- **OpenSpec skills/commands 升级到 CLI 1.11.0**：5 个平台目录（`.agents` / `.claude` / `.opencode` / `.trae` / `.zcode`）下 64 个自动生成的文件同步更新
  - explore 模式新增写入前确认机制：首次执行写入类操作前需列明将变更的 artifact 或文件并征得用户确认，确认仅覆盖所述范围，扩大范围需再次确认
  - 图表指引由 Unicode 制图字符改为纯 ASCII，避免不同终端、字体和语言环境下宽度不一致导致的排版漂移

---

## [0.5.7] - 2026-08-27

### 📝 文档变更

- **新增 agent 使用披露规范**：在 AGENTS.md 的「Skill 使用规范」后新增「子智能体使用规范」「MCP 使用规范」「工具使用规范」三个小节，要求执行任务后在响应中明确列举所使用的子智能体、MCP 和工具

---

## [0.5.6] - 2026-08-20

### 🔧 重构

- **删除冲突的 i18next 类型声明**：删除 `src/types/i18n.d.ts`（defaultNS、扁平结构与运行时不一致），保留与运行时 `addResourceBundle` 一致的生成式 `src/@types/i18next.d.ts`，消除被 `skipLibCheck` 掩盖的双 `.d.ts` 冲突（migrate-to-svelte 阶段 0 前置清理）

### 🔧 杂项

- **新增 ZCode skill 链接**：在 `.zcode/skills/` 下新增 `commit-draft` 和 `review-proposal` 符号链接，指向 `.agents/skills/` 单一来源
- **OpenSpec skills/commands 升级到 CLI 1.10.0**：5 个平台目录（`.agents` / `.claude` / `.opencode` / `.trae` / `.zcode`）下 108 个文件同步更新
  - store 命令列表新增 `schemas` 子命令支持
  - apply/verify 工作流新增范围蔓延暂停规则与任务完成判定标准
  - onboard 任务模板新增验证提示，Verify 章节更名为 Integration Verification
  - expanded-profile workflow 措辞统一调整为 optional workflow

---

## [0.5.5] - 2026-08-07

### 🔧 杂项

- **新增 .agents 平台支持**：新增 `.agents` 作为 agent 配置的统一来源，覆盖 5 个 agent 平台（`.claude` / `.opencode` / `.trae` / `.zcode` / `.agents`），新增 12 个 skill 目录（`.agents/skills/openspec-*/`）
- **OpenSpec skills/commands 全量更新**：frontmatter 格式规范化（值加引号），store 命令列表新增 `view`，`--store` 标记为 sticky
- **增强工作流说明**：新增 `context` 和 `operationGuidance` 字段的处理逻辑，增强 `archive` / `bulk-archive` / `sync` 工作流说明
- **通用化工具引用**：移除对 `AskUserQuestion` 工具的硬编码引用，改为通用表述

---

## [0.5.4] - 2026-07-23

### 🔧 杂项

- **新增 OpenSpec propose/update 工作流**：新增 `openspec-propose` 和 `openspec-update-change` skill 及对应 command，支持一步生成完整方案（design + specs + tasks）以及修订已有 planning artifacts
- **同步各编辑器 opsx 配置**：向 `.claude` / `.opencode` / `.trae` / `.zcode` 四套编辑器配置同步新增的 propose、update 命令与 skill，并规范化 `.opencode/command/` 目录为 `.opencode/commands/`
- **清理冗余配置**：移除 `.kiro/skills/software-design-philosophy` 符号链接

---

## [0.5.3] - 2026-07-07

### 🔧 杂项

- **OpenSpec skill/command 升级到 1.5.0**：将 `.claude` / `.opencode` / `.trae` 三套 skill 与 command 配置的 `generatedBy` 从 1.4.1 升级到 1.5.0
- **统一 agent 的 skills 和 commands**：将各编辑器（`.claude` / `.opencode` / `.trae`）的 skill 和 command 收敛到 `.agents/` 单一来源，编辑器目录通过符号链接引用，消除多份重复维护

---

## [0.5.2] - 2026-06-14

### 🔧 杂项

- **OpenSpec skill/command 同步到 1.4.1**：将 `.claude` / `.opencode` / `.trae` 三套 skill 与 command 配置的 `generatedBy` 从 1.3.0 升级到 1.4.1
  - 新增 `workspace-planning` 守卫：检测到全工作区规划且无 `allowedEditRoots` 时停止编辑并提示用户
  - 完善 `contextFiles`（artifact ID → 文件路径数组）与 `planningHome` / `changeRoot` / `actionContext` 等 planning scope 说明

---

## [0.5.1] - 2026-05-22

### 🔧 杂项

- **清理未使用 skill**：移除未使用的 `review-code` skill 及其符号链接
- **迁移 pnpm 构建配置**：将 `pnpm.onlyBuiltDependencies` 从 `package.json` 迁移到 `pnpm-workspace.yaml` 的 `allowBuilds`

---

## [0.5.0] - 2026-05-15

### ✨ 新功能

- **流式增量渲染**：实现流式增量渲染与 Markdown 安全分割，提升流式响应的渲染性能和安全性
- **消息操作功能**：添加消息编辑、重新生成和复制操作，支持用户对已发送消息进行修改
- **重新生成历史版本**：支持重新生成指定历史版本并原地流式显示，重新生成策略改为覆盖模式
- **代码块复制按钮**：为代码块添加一键复制按钮，提升代码复制体验
- **历史翻页控件重构**：使用 shadcn/ui Pagination 组件重构历史消息翻页控件
- **基础测试命令**：增加基础测试命令，简化测试运行流程

### 🐛 Bug 修复

- **修复聊天切换竞态条件**：修复聊天切换时的竞态条件，并补充删除聊天时的 URL 清理
- **修复滚动到底部按钮问题**：修复流式响应期间滚动到底部按钮闪现和无效的问题
- **阻止表单默认提交**：阻止表单默认提交行为，避免输入框回车导致页面刷新
- **修复 Vitest 竞态**：将 Vitest 池从 threads 切换为 forks，消除 react-redux 测试竞态问题

### 🔧 重构

- **流式渲染与历史辅助模块优化**：质量审查优化流式渲染与历史辅助模块
- **气泡布局重构**：重新生成策略改为覆盖模式并重构聊天气泡布局
- **状态结构适配**：适配 chatMetaList/activeChatData 新状态结构
- **无障碍国际化**：国际化 aria-label，为 BottomNav 等组件添加无障碍标签
- **服务层效率优化**：组件无障碍国际化与服务层效率优化
- **Store 导入统一**：统一 createLazyStore 导入源并简化测试 mock
- **删除死代码**：删除 getStandardRole 等死代码并排除不可测覆盖率项
- **测试基础设施重构**：拆分单体测试设置为分层模块，统一 mock 工厂和语义化断言

### 🧪 测试增强

- **引入 Stryker 突变测试**：引入 Stryker 突变测试基础设施，全面提升测试质量标准
- **突变测试覆盖率**：全面提升各模块突变测试覆盖率
  - chatSlices 提升至 93%、masterKey 提升至 99%、resourceLoader 提升至 97.83%
  - 覆盖 metadataCollector、modelRemote、providerLoader、crypto、hooks、密钥环安全模块、跨平台兼容层等
- **单元测试补充**：补充 chatStorage 迁移逻辑、chatExport 服务层、ProviderGrid、ModelHeader、SettingSidebar、ChatButton 交互等模块的单元测试
- **测试基础设施**：统一 mock 工厂、提取共享存储 mock、迁移 CSS 类断言为语义化选择器
- **测试质量改进**：修复误判通过的测试、修复零信心断言、修复 mock 状态泄漏、重构集成测试分类
- **性能行为测试**：添加流式渲染和代码高亮性能行为测试
- **覆盖率工具**：切换 Istanbul 覆盖率提供者并调整分模块覆盖率阈值

### 🎨 样式优化

- **统一 UI 组件库**：统一编辑态和操作栏使用 shadcn/ui 组件库

### 📝 文档变更

- **工作规范更新**：更新 AGENTS.md 行数目标并新增十二条工作规范
- **测试文档精简**：精简测试 README 从 2085 行到 489 行，补充 AI SDK Mock JSDoc

---

## [0.4.2] - 2026-04-27

### ✨ 新功能

- **聊天存储架构重构**：重构聊天存储架构，支持按 key 存储、懒加载和导出功能
- **Shift+悬停快捷删除聊天**：添加 Shift+悬停快捷删除聊天功能
- **放宽聊天标题长度限制**：放宽聊天标题长度限制至 20 字符

### 🐛 Bug 修复

- **修复聊天名称过长时右侧按钮被压缩**：修复聊天名称过长时右侧按钮被压缩的问题
- **修复后台聊天内存泄漏**：修复后台聊天发送结束后 activeChatData 未正确释放的问题
- **修复 chunk 分类错误**：精确匹配包名，修复 pnpm 路径导致的 chunk 分类错误

### 🧪 测试增强

- **修复路由测试类型兼容性**：修复路由测试辅助函数与 react-router-dom 7.14.x 的类型兼容性
- **修复自动命名集成测试**：修复自动命名集成测试，适配后台聊天释放逻辑

### 🔧 杂项

- **更新翻译资源类型定义**：更新 i18n 翻译资源类型定义

### 📝 文档变更

- **README 双语支持**：添加 README 中英文双语支持

---

## [0.4.1] - 2026-04-20

### 🧪 测试增强

- **测试基础设施重构**：统一 i18n mock、store 创建模式、hook 测试 wrapper，消除手动构建和假阳性断言
- **测试质量全面改进**：消除 `as any` 模式和占位断言，建立类型安全的测试辅助工具，行为断言替代样式断言
- **统一 mock 工具**：统一 `createMockModel` 为单一来源，新增 mock 工具简化 virtua mock
- **补充单元测试**：补充自定义组件、聊天面板子组件、中间件、工具函数等模块的单元测试
- **修复测试问题**：修复 IndexedDB 异步清理、虚拟滚动 mock、FatalErrorScreen 依赖和 i18n 翻译键等问题

### 🐛 Bug 修复

- **修复 Logo 类型检查**：导出 COLORS 常量修复类型检查和测试失败

### 🔧 杂项

- **清理未使用代码**：清理 knip 检出的未使用代码、MSW 测试基础设施和过期配置
- **移除 i18next-cli 依赖**：移除不必要的 i18next-cli 开发依赖

### 📝 文档变更

- 更新 AI SDK LLM 参考文档
- 更新 commit-draft skill guardrail

---

## [0.4.0] - 2026-04-20

### ✨ 新功能

- **主密钥恢复功能**：实现主密钥恢复与相关功能
- **Skill 优化**：优化 commit-draft 和 review-proposal 技能
- **OpenSpec 升级**：升级 openspec 版本

### 🔧 重构

- **初始化步骤类型安全**：定义 StepName 联合类型，合并步骤名常量为 STEP_NAMES 对象并自动派生类型，收紧 dependencies 类型
- **Keyring 代码简化**：简化代码结构，提取 isModelEncrypted 并复用 modelStorage 消除重复逻辑
- **滚动容器 Hook 提取**：从设置页面提取滚动容器逻辑为 useScrollContainer hook

### ⚡ 性能优化

- **虚拟滚动优化**：稳定化回调引用并简化滚动状态管理

### 🐛 Bug 修复

- **修复构建循环依赖**：合并 chunk-initsteps 到 chunk-init 消除循环依赖
- **修复 Skills 符号链接**：修复符号链接文件没有使用相对路径的问题

### 🧪 测试增强

- **补充单元测试**：补充 streamProcessor、codeBlockUpdater、Chat hooks 模块的单元测试
- **简化组件测试**：简化 NoProvidersAvailable 测试，用 fireEvent 替换 userEvent

### 🎨 样式优化

- **错误页面布局优化**：优化错误页面布局和按钮排列
- **密钥管理卡片布局**：调整密钥管理卡片为左右布局并居中按钮

### 📝 文档变更

- 更新 README

---

## [0.3.10] - 2026-04-12

### ✨ 新功能

- **增加 software-design-philosophy skill**：新增软件设计哲学 skill

### 🔧 重构

- **消除 src/lib/ 目录**：将 `src/lib/` 下所有模块统一迁移至 `src/services/` 和 `src/utils/`，消除中间层
- **消除 keyring 和 storeUtils 浅模块**：统一 keyring 实例导出，移除不必要的中间模块
- **提取共享模块消除重复代码**：从 keyring/store/migration 间提取共享逻辑（`crypto-helpers.ts`、`indexedDB.ts`）
- **提取 appendHistoryToModel 辅助函数**：从聊天服务中提取历史消息拼接逻辑，提升可测试性

### ⚡ 性能优化

- **使用 createSelector 优化选中聊天 memoization**：新增 `chatSelectors.ts`，使用 Reselect 的 createSelector 缓存派生状态计算，减少无关变更导致的重渲染

### 🧪 测试增强

- **提取 buildTitlePrompt 纯函数**：从 titleGenerator 中提取 prompt 构建为纯函数，补充完整单元测试
- **补充 appConfig middleware 持久化测试**：为 setAutoNamingEnabled 监听器添加持久化验证
- **全面改进测试质量**：补充工具函数单元测试（codeBlockUpdater、htmlEscape、crypto-helpers），改进测试基础设施

### 📝 文档变更

- 新增 OpenSpec 变更记录：`merge-lib-into-services`、`eliminate-shallow-modules`、`extract-chat-history-helper`、`optimize-selected-chat-selector`、`test-quality-improvement` 等

---

## [0.3.9] - 2026-03-31

### ✨ 新功能

- **新建聊天插入列表头部并同步选中状态**：新建聊天时将其插入到列表头部，并自动选中该聊天
- **增加 claude health skill**：新增 Claude health 检查 skill
- **更新 AGENTS.md**：更新 agent spec 文档

### ⚡ 性能优化

- **收窄 Redux selector 订阅粒度减少不必要重渲染**：优化聊天页面 Redux selector 订阅策略，减少无关状态变更导致的重渲染
  - ChatButton：selectedChatId 从内部订阅改为 isSelected props 下沉
  - Sidebar：新增 selectedChatId 订阅，传递给子组件
  - Detail：runningChat selector 收窄到 chatId + modelId 精确路径
  - useIsSending：runningChat selector 收窄到当前 chatId
  - Title：合并 useAppSelector + useMemo 为单个 selector

### 🐛 Bug 修复

- **修复测试运行报错**：修复测试运行时的报错问题

---

## [0.3.8] - 2026-03-20

### ⚡ 性能优化

- **Splitter 组件异步加载**：将 Splitter 组件改为异步加载，优化 bundle 大小

### 🔧 重构

- **聊天页面组件结构优化**：重构 Chat 页面的目录和组件结构，提升可维护性
  - 新增 Panel 组件及其子组件（Grid、Header、Sender、Splitter、Skeleton）
  - 新增页面级 Hooks（`useBoard`、`useIsSending`、`useSelectedChat`）
  - 优化组件目录结构，提升代码组织清晰度

### 🧪 测试增强

- **新增测试文件**：Grid 组件、Splitter 组件测试
- **新增测试工具**：`panelLayout` mock 工具

### 📝 文档变更

- **新增 OpenSpec 变更记录**：
  - `lazy-load-splitter` - Splitter 组件异步加载
  - `flatten-chat-components` - 聊天页面组件结构扁平化

---

## [0.3.7] - 2026-03-18

### ✨ 新功能

- **Keyring V1 到 V2 迁移**：实现 Web 环境下密钥派生方式的自动迁移
  - V2 密钥派生不再依赖 `navigator.userAgent`，解决浏览器更新导致密钥变化的问题
  - 应用启动时自动检测并执行迁移，用户无感知
  - 新增 `keyringMigration.ts` 处理迁移逻辑

### 🧪 测试增强

- 为 keyring 迁移功能添加完整的单元测试覆盖

### 📝 文档变更

- 更新跨平台兼容层文档，补充迁移说明
- 新增 keyring-migration 和 web-keyring-compat 规格文档

---

## [0.3.6] - 2026-03-18

### ⚡ 性能优化

- **渐进式加载能力**：实现 Web 应用启动时的渐进式加载机制，优化首屏加载体验
  - HTML 内联 Spinner：在 JavaScript 加载完成前立即显示加载动画（<100ms）
  - 初始化动画优先加载：InitializationController 及其依赖独立打包为 `chunk-init`（~50KB）
  - 主应用按需加载：将重型依赖（Redux store、React Router）延迟到初始化完成后加载
  - 弱网环境优化：三阶段加载策略确保弱网环境下也能提供良好体验
- **InitializationController 轻量化**：移除对 Redux store 的直接依赖，通过 InitResult 回调传递状态
- **错误处理增强**：为 chunk 加载失败提供友好的错误提示和重试机制

### 🔧 重构

- **MainApp 组件独立**：创建独立的 `MainApp.tsx` 文件，使用动态 `import()` 实现主应用按需加载
- **initSteps 动态加载**：将 initSteps 独立打包为 `chunk-initsteps`（~10KB），在 App 组件挂载时动态加载
- **Vite 配置优化**：配置 manualChunks 实现代码分割策略

### 🧪 测试增强

- **InitializationController 测试更新**：更新测试用例以适配无 store 依赖的新架构

### 📝 文档变更

- **新增规格文档**：添加 `progressive-loading` 规格说明
- **OpenSpec 归档**：归档 `optimize-web-initial-loading` 变更记录

---

## [0.3.5] - 2026-03-18

### 🧪 测试增强

- **Toast 模块测试覆盖**：为 Toast 模块添加完整的测试覆盖
- **Hook 和工具测试**：为 ToastQueue 和 useCreateChat 模块添加单元测试
- **清理测试代码**：删除无用的测试文件

---

## [0.3.4] - 2026-03-17

### ✨ 新功能

- **初始化进度条**：为初始化内容增加进度条，提升用户等待体验
- **Logo 和加载动画**：增加应用 Logo 和加载动画，增强品牌识别
- **初始化页面骨架屏**：完善初始化动画和页面骨架屏，优化首屏加载体验

---

## [0.3.3] - 2026-03-15

### 🐛 Bug 修复

- **修复桌面端构建路径错误**：修复构建桌面端应用时路径配置错误的问题

### 🔧 重构

- **优化版本号更新脚本**：重构 `scripts/update-version.js`，提升脚本可维护性

---

## [0.3.2] - 2026-03-12

### 🐛 Bug 修复

- **修复聊天页面按钮重复**：修复聊天页面出现两个「新建聊天」按钮的问题

---

## [0.3.1] - 2026-03-12

### ✨ 新功能

- **错误消息国际化支持**：新增 error.json 命名空间，支持英文、中文、法文三种语言的错误消息翻译
  - 新增 tSafely() 函数，用于非 React 环境的安全翻译获取（支持降级策略）
  - 创建 en/zh/fr/error.json 翻译文件（包含初始化和应用配置相关的 11 个错误消息）
  - 替换 appConfigSlices.ts 中 3 个 thunk 的硬编码错误消息
  - 替换 initSteps.ts 中 8 个初始化步骤的硬编码错误消息
- **自动调整输入框高度**：新增 useAutoResizeTextarea Hook，根据内容自动调整输入框高度，提升输入体验
- **Toast API 优化**：重构 Toast 系统，优化不同布局下的展示逻辑
  - 新增统一的 Toast API（`toast/index.ts`）
  - 优化移动端和桌面端的 Toast 展示策略
  - 新增 Toast 测试页面（`ToastTest`）
- **侧边栏抽屉最小宽度限制**：为侧边栏抽屉添加最小宽度限制，提升移动端布局稳定性

### 🐛 Bug 修复

- **修复兜底语言持久化问题**：修复触发国际化语言兜底策略时，兜底语言没有持久化储存的问题
- **i18n 初始化文案优化**：将 i18n 初始化时的提示文案改成英文，提升国际化体验

### 🧪 测试增强

- **新增 Hook 测试**：useAutoResizeTextarea Hook 测试（474 行新增，覆盖所有边界情况）
- **新增组件测试**：ChatPanelSender 组件测试增强（314 行新增）
- **新增 i18n 测试**：tSafely() 函数单元测试（12 个测试场景）
- **新增中间件测试**：appConfigMiddleware 测试增强（语言持久化相关测试）

### 🔧 重构

- **ChatPanelSender 组件重构**：优化输入框布局和交互逻辑，集成自动调整高度功能
- **Toast 系统重构**：重构 toastQueue.ts，提升代码可维护性和可测试性

### 📝 文档变更

- **更新国际化系统文档**：更新 `i18n-system.md`，补充错误消息国际化和语言检测相关说明
- **新增 OpenSpec 变更记录**：新增 6 个 OpenSpec 变更目录
  - `i18n-error-messages` - 错误消息国际化
  - `i18n-init-language-english` - i18n 初始化文案英文化
  - `language-detection` - 语言检测和兜底策略
  - `mobile-toast-optimization` - Toast 优化
  - `refactor-chat-input-layout` - 输入框布局重构
  - `auto-resize-textarea` - 自动调整输入框高度

---

## [0.3.0] - 2026-03-10

### ✨ 新功能

- **响应式布局系统**：实现完整的响应式布局系统，支持桌面端和移动端无缝切换
  - 新增底部导航栏组件（`BottomNav`）
  - 新增移动端抽屉组件（`MobileDrawer`）
  - 新增 `useResponsive` Hook（响应式状态管理）
  - 新增 `useMediaQuery` Hook（媒体查询，150ms 节流）
  - 响应式聊天按钮（移动端浮动按钮，桌面端侧边栏按钮）
  - 响应式顶部栏（移动端简化显示，桌面端完整显示）
  - 自适应侧边栏（根据屏幕尺寸自动调整布局）
- **导航配置统一**：统一导航配置管理，集中管理所有页面导航项
- **UI 文本国际化扩展**：扩展导航和通用组件的国际化支持，更新 3 种语言翻译资源
- **新增模型页面返回按钮**：在移动端新增模型页面添加返回按钮，提升导航体验

### 🧪 测试增强

- **新增组件测试**：
  - 底部导航栏测试（`BottomNav.test.tsx`）
  - 移动端抽屉测试（`MobileDrawer.test.tsx`）
  - 聊天侧边栏测试（`ChatSidebar.test.tsx`）
  - 聊天按钮测试（`ChatButton.test.tsx`）
- **新增 Hook 测试**：
  - `useMediaQuery` Hook 测试
  - `useResponsive` Hook 测试
- **新增集成测试**：
  - 底部导航栏集成测试
  - 抽屉状态集成测试
  - 响应式布局切换集成测试
- **测试工具增强**：新增 Redux State 测试工具（`fixtures/reduxState.ts`）
- **测试覆盖率提升**：大幅提升响应式布局相关组件和 Hook 的测试覆盖率

### 📝 文档变更

- **AGENTS.md 精简重构**：将 AGENTS.md 从 447 行精简到 150 行（减少 66%），详细内容迁移到子文档
- **文档结构优化**：建立清晰的文档层级结构
  - `docs/design/` - 设计文档（架构、流程、决策）
  - `docs/conventions/` - 项目约定（最佳实践、规范）
  - `docs/reference/` - 参考文档（外部教程、指南）
- **新增设计文档**：
  - 应用启动初始化流程（`initialization.md`）
  - 远程模型数据获取（`model-remote.md`）
  - 聊天服务层架构（`chat-service.md`）
  - 按需加载机制（`lazy-loading.md`）
  - 国际化系统（`i18n-system.md`）
  - 跨平台兼容层（`cross-platform.md`）
- **新增约定文档**：
  - 时间戳工具函数约定（`timestamps.md`）
  - Tauri 命令添加指南（`tauri-commands.md`）
- **文档索引完善**：更新 `docs/README.md` 作为完整文档索引
- **AGENTS.md 更新**：新增响应式布局系统相关文件路径索引
- **OpenSpec 变更记录**：新增 4 个 OpenSpec 变更目录，包含完整的设计文档、规格说明和任务清单
  - `docs-structure` - 文档结构优化
  - `i18n-ui-text` - UI 文本国际化
  - `mobile-header-back-button` - 移动端头部返回按钮
  - `responsive-layout-system` - 响应式布局系统
  - `unify-navigation-config` - 统一导航配置

### 🔧 重构

- **页面结构优化**：重构聊天页、模型页、设置页的布局结构，统一使用响应式组件
- **样式优化**：重构 `main.css`，优化全局样式和响应式断点
- **状态管理优化**：新增页面级 Redux Slices（`chatPageSlices`、`modelPageSlices`、`settingPageSlices`）

---

## [0.2.4] - 2026-03-10

### ✨ 新功能

- **国际化翻译完整性检查**：新增自动化工具验证所有支持语言的翻译文件具有相同的键值结构，确保不存在遗漏的翻译
- **法语翻译完善**：补充法语翻译内容（`fr/setting.json`）
- **添加 LICENSE**：添加 MIT 许可证
- **README 更新**：完善项目文档和使用说明

### 🐛 Bug 修复

- **修复 reasoning content 缺失的问题**：确保推理内容正确传播和显示
- **修复翻译检查工具的依赖问题**：确保检查脚本正确运行

### ⚡ 性能优化

- **升级 fake-indexeddb**：从 5.x 升级到 6.x，提升测试环境性能
- **升级 lucide-react**：升级图标库到最新版本，获取最新的图标和修复
- **批量更新依赖**：更新生产依赖和开发依赖到最新稳定版本
- **集成翻译检查到 pre-commit hook**：在提交前自动验证翻译完整性

### 🧪 测试增强

- **新增模型存储集成测试**：为模型存储功能添加完整的集成测试（`modelStorage.integration.test.ts`）
- **新增 IndexedDB 测试**：为 IndexedDB 兼容层添加测试（`test-indexeddb.test.ts`）
- **新增 Keyring 测试**：为 Keyring 功能添加测试（`test-keyring.test.ts`）
- **测试文档完善**：更新测试 README，补充测试策略说明

### 🔧 重构

- **优化 fake-indexeddb 升级**：重构 IndexedDB mock 实现，提升测试可靠性
- **分离测试工具文件**：将测试专用工具提取到独立文件（`test-indexeddb.test.ts`、`test-keyring.test.ts`）

---

## [0.2.3] - 2026-03-08

### ✨ 新功能

- **国际化缓存验证与迁移**：应用启动时验证缓存语言有效性，自动迁移旧语言代码并清理无效缓存
- **国际化 Toast 消息队列**：使用消息队列机制管理初始化期间的语言切换提示，解决 `<Toaster />` 组件未挂载时的时序问题
- **国际化自动持久化**：通过 Redux Middleware 自动监听语言变更并同步到 localStorage，消除手动持久化代码

### ⚡ 性能优化

- **模型供应商快速初始化**：优化远程数据获取的初始化逻辑，提升启动性能
- **移动模型远程配置**：将网络和缓存配置提取到独立文件，提升代码可维护性

### 🐛 Bug 修复

- 修复加载不存在的 localStorage 缓存的国际化语言标识时，没有正确还原显示兜底语言的问题
- 更新遗留的版本号
- 修复合并错误

### 🔧 重构

- 重构国际化架构：优化初始化逻辑，分离加载和切换逻辑

---

## [0.2.2] - 2026-03-08

### 📝 文档变更

- 添加 v0.2.2 版本变更日志
- 补充历史版本变更记录（v0.0.1 - v0.2.1）

### ⚡ 性能优化

- **模型供应商 SDK 按需加载**：实现通用资源加载器，减少初始 bundle 大小约 125KB（gzipped）
- **国际化按需加载**：优化语言资源加载策略，减少 33%-67% 初始加载量
- **代码高亮优化**：常用语言固定打包 + 不常用语言按需加载，显著提升加载性能

### ✨ 新功能

- **聊天标题自动生成**：支持 AI 自动生成聊天标题，并提供 UI 开关控制
- **聊天重命名验证**：增强聊天重命名的输入验证机制
- **法语支持**：新增法语国际化支持（`fr`）
- **供应商 Logo**：在模型供应商卡片中显示品牌标识
- **Review 方案命令**：新增 `/review-proposal` 命令用于审查设计方案
- **完善 Skill 配置**：新增 OpenSpec 相关的 11 个 skill 配置

### 🔧 重构

- **聊天服务层模块化**：将 `chatService` 重构为多文件架构
  - `messageTransformer.ts` - 消息转换
  - `metadataCollector.ts` - 元数据收集
  - `providerFactory.ts` - 供应商工厂
  - `streamProcessor.ts` - 流式处理

### 🐛 Bug 修复

- 修复聊天页面「滚动到底部按钮」定位错误
- 修复密钥输入框同时展示两个「显示/隐藏」按钮
- 修复删除聊天后 `selectedChatId` 未正确清除的问题

### 🎨 其他变更

- 调整默认窗口大小（1200×800 → 1280×780）

---

## [0.2.1] - 2026-03-04

### ✨ 新功能

- **GitHub Pages 自动部署**：添加自动部署到 GitHub Pages 的 CI/CD 工作流
- **自定义聊天组件**：重构聊天气泡组件，移除第三方依赖，自主实现 UI 组件

### 🧪 测试优化

- **启用被跳过的单元测试**：修复并启用之前跳过的 chatService 和 masterKey 测试
- **测试质量优化**：从测试实现转向测试行为，移除过度 Mock，聚焦测试用户可见行为
- **集成测试增强**：为聊天流程、模型配置、设置变更添加集成测试
- **测试文档完善**：添加详细的测试指南、Mock 策略配置文档

### 🐛 Bug 修复

- 修复测试文件报错问题

---

## [0.2.0] - 2026-03-02

### ⚡ 性能优化

- **聊天页面性能优化**：添加骨架屏动效，优化组件加载卡顿问题
- **打包优化**：优化打包后单个 chunk 的体积

### ✨ 新功能

- **项目初始化重构**：抽象统一的初始化框架（`InitializationManager`），支持依赖关系、并行执行和三级错误处理
- **模型供应商动态获取**：从 `https://models.dev/api.json` 动态获取模型供应商数据，支持远程数据 + 本地缓存双重策略
- **AI SDK v6 升级**：使用 `ai-sdk` 替换 `openai` 包，统一 Token Usage 字段命名
- **UI 优化**：
  - 模型供应商卡片改为瀑布流样式
  - 调整模型供应商卡片的响应式列数
  - 添加聊天记录原始数据保存功能
- **OpenSpec 升级**：更新到 1.2.0 版本

### 🧪 测试增强

- 为关键模块添加测试（跨平台兼容层、数据持久化层、国际化模块）
- 为自定义 hooks 添加单元测试
- 为部分核心组件添加测试
- 优化 `chatService` 模块的测试

### 🐛 Bug 修复

- 修复 `streamChatCompletion` 没有正确使用 `conversationId` 参数的问题
- 修复删除聊天时没有正确清理路由参数的问题
- 修复部分测试文件报错的问题
- 修复 AI SDK v6 Token Usage 字段名称问题

### 🔧 重构

- 移除硬编码的供应商类，简化供应商数据架构
- 移除写死的 `logoUrl`，改为动态拼接
- 重构 `useNavigateToChat` hook

### 📝 文档变更

- 更新和优化 AGENTS.md 文档
- 添加 AI SDK 的文档使用描述

---

## [0.1.1] - 2026-02-27

### ✨ 新功能

- **跨平台兼容层**：
  - 添加 Store 和 Keyring 插件的 Web 兼容层支持
  - 实现 HTTP Fetch 跨平台兼容层
  - 添加 Shell 和 OS 插件的 Web 兼容层支持
- **UI 组件升级**：
  - 添加密码输入组件
  - 修改前端组件为 shadcn/ui
  - 优化滚动按钮样式
- **开发工具**：
  - 添加基础 openspec 配置
  - 添加 opencode 的配置以及 skills
- **存储优化**：去除 Stronghold 相关逻辑，改为简单的 JSON 存储

### 🐛 Bug 修复

- 为编辑模型弹窗添加标题和描述

### 📝 文档变更

- 更新文档

---

## [0.0.4] - 2026-02-26

### 🔧 重构

- 将 ESLint 替换成 Oxlint，提升代码检查性能

---

## [0.0.3] - 2026-02-25

### ✨ 新功能

- **国际化支持**：添加完整的国际化配置
- **路由优化**：将模型页面改成使用路由来跳转
- **404 页面**：添加 404 兜底页面

### 🐛 Bug 修复

- 补充遗留的未国际化硬编码文案

### 🎨 其他变更

- 调整侧边栏按钮的样式

---

## [0.0.2] - 2026-02-24

### ✨ 新功能

- 添加聊天页面滚动到底部的按钮
- 添加开发环境代理服务器，方便开发时进行调试

### 🐛 Bug 修复

- 修复编辑聊天名称时误编辑其他项的问题

### 🔧 重构

- 优化模型服务商的代码

---

## [0.0.1] - 2026-02-20

### 🎉 首次发布

- 基于 Tauri + React + TypeScript 的桌面应用程序
- 支持多模型供应商（DeepSeek、Kimi、智谱等）
- 基础聊天功能
- 模型配置和管理

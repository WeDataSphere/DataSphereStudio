---
versionName: 1.26.0
taskName: "dompurify-upgrade"
reqIndex: 4
reqPrefix: "REQ-03"
source: "attached"
dpmsStoryId: 563869
currentStage: "1"
stageHistory: ["1"]
attachedBaseline:
  storyTitle: "【低风险】【系统优化】【DSS】【安全漏洞】【前端需求】dompurify组件升级"
  dpmsRef: "DPMS story 563869（原文以平台为准，本系统不落重写副本）"
  attachedAt: "2026-11-25T19:50:00+08:00"
skipDecisions:
  stage0: "ATTACHED_EXISTING"
  stage1: "ATTACHED_EXISTING"
---

# REQ-03 dompurify组件升级（挂接既有 DPMS 需求）

## 需求摘要（来自平台原文，未重写）

- **需求ID**: 563869
- **产品**: BDP_DSS (ID: 100199)
- **需求地址**: http://dpms.weoa.com/#/product/100199/story/detail/563869
- **发布计划**: 181933（远端已关联）
- **子系统版本**: DSS-IDE 5425 / 1.26.0（2026-11-25 关联成功）

## 需求详情（平台原文摘录）

> 一、需求背景：dompurify升级到3.2.4
> 二、需求描述：（空）
> 三、产品设计 / 四、前端技术设计 / 五、后台技术设计 / 六、测试关注点 / 七、竞品分析 / 八、人力分配情况：（平台均为空）

## 代码现状核查（2026-11-25）

- 本地仓库与对照仓库（`C:\GitProject\bdp\wedatasphere-dataspherestudio`，release_v1.26.1 分支）**均未发现 dompurify 依赖或引用**：
  - `web/package.json`、`next-web/**/package.json`、根 `package-lock.json` 无 dompurify 条目
  - 全仓源码（排除 node_modules/.claude）无 `dompurify|purify` 命中
  - `web/packages/dss/module/footer/guide.vue`、`libraryDetail.vue` 存在 `v-html/innerHTML` 用点，但未引入 sanitize 库
- **待澄清**：dompurify 可能位于未拉取的前端子仓库、或需求预期是**新增引入**该组件。需用户确认目标仓库与升级基线。

### 补充核查（2026-11-25，安全扫描线索）

- **扫描报告线索**：仓库 `pace:Internal/wedatasphere-dataspherestudio`，检测编号 `2026112018051524798347012`（2026-11-20 18:05），版本 `origin/release_v1.26.1`，组件 `dompurify-2.3.1`（引用版本，严重级）。
- **本地复现实测**（`C:\GitProject\bdp\wedatasphere-dataspherestudio`，remote=git@code.weoa.com:Internal/wedatasphere-dataspherestudio.git，fetch --prune 后）：
  - 本地 release_v1.26.1 与 origin/release_v1.26.1 同指针（6e3a28ae，2026-11-20 12:13 提交，早于扫描时点）；
  - release_v1.26.1 tip 全树 `git grep -iI dompurify`：**0 命中**；
  - **全历史 pickaxe**（`git log --all -S dompurify`，fetch 后全 refs）：**0 命中**（任何提交都未引入/删除过 dompurify）；
  - **305 个 origin 分支 tip** 的 package.json / package-lock.json / yarn.lock 逐一 grep：**0 命中**。
- **结论**：当前 `code.weoa.com:Internal/wedatasphere-dataspherestudio` 仓库任何分支任何历史提交中均不存在 dompurify 依赖或源码引用；扫描报告与仓库实测**不一致**。
- **可能原因（待扫描平台侧核实）**：① 扫描时点（11-20 18:05）所扫分支快照与当前不同（扫描后 force-push/合并清除）；② 扫描对象为构建产物/部署镜像（打包机 node_modules 注入）而非纯仓库源码；③ 扫描平台对该库解析的是传递依赖清单或同名异库误报；④ `pace:Internal` 与 `code.weoa.com:Internal` 镜像不同步。
- **解锁条件**：需要扫描平台按检测编号提供 dompurify 2.3.1 的**具体引入位置**（文件路径 / 依赖来源 / 扫描 commit SHA），方可精确定位升级面并推进 REQ-03 的 Stage 1 文档。

## 编号说明

reqIndex=4（reqIndex=3 已被并行 directMode 链路 REQ-05/hibernate-validator 占用；前缀 REQ-03 保持唯一；nextReqIndex 跳至 6 防前缀 REQ-05 冲突）。

## 挂接状态

| 动作 | 状态 |
|------|------|
| DPMS 关联发布计划（A4-1，远端既有） | success（远端已关联，未重复执行） |
| DPMS 关联子系统版本（A4-2） | success（5425 / 1.26.0） |
| versions.json requirements 登记 | success（REQ-03, reqIndex=3） |
| version-context.md requirementContextIndex + dpmsAttachLog | success |
| 本地 context.md 最小集 | success（本文档） |

## 待办（下次继续开发时）

1. Stage 1 补齐需求文档面（挂接需求走轻量需求档案链）→ Stage 1.1 hook 置位 → Stage 2 可达
2. ⛔ **当前阻断**：安全扫描（检测编号 2026112018051524798347012）报告 origin/release_v1.26.1 存在 dompurify-2.3.1 严重漏洞，但仓库全量实测（305 分支 manifest + 全历史 pickaxe + release_v1.26.1 全树）**0 命中**——需扫描平台提供该组件的具体引入位置/扫描 commit SHA 后才能闭合「升级基线在哪个文件」；在此之前 Stage 1 文档只能按「扫描声称存在、仓库实测不存在」的双证据矛盾态留痕，无法推进到 Stage 2
3. 已确认事实（用户澄清 2026-11-25）：目标仓库 = C:\GitProject\bdp\wedatasphere-dataspherestudio；3.2.4 与现有构建（Vue2/webpack/openssl-legacy）兼容性评估待升级面确定后进行

## 移除记录（2026-12-07）

用户已在 DPMS 发布计划 181933 删除该需求（story 563869 dompurify组件升级），本地同步处理：
- versions.json requirements 中 REQ-03 登记项已移除
- version-context.md requirementContextIndex.REQ-03 已移除，dpmsAttachLog 补 removedAt 留痕
- 本 context 目录保留作为历史留痕，不再推进任何阶段
